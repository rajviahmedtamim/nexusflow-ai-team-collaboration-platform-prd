# 16 — File Management

**Phase 5** · Complexity: **Medium–High** · Depends on: [15 Tasks](15-tasks.md) · Blocks: [17 AI Assistant](17-ai-assistant.md)

Implements [ADR-010](01-decisions.md#adr-010-direct-to-r2-uploads-with-presigned-urls).

## Goal

Let people attach evidence to work — screenshots, specs, logs, designs — without the API ever touching a byte of it, and without an uploaded file becoming an attack on the organization that received it.

Two hard problems: **the API must not proxy bytes** (or the stateless-API commitment in [ADR-004](01-decisions.md#adr-004-design-for-100k-deploy-for-100) dies on the first 100MB upload), and **an uploaded file is untrusted input** that will be downloaded and opened by colleagues.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Member | Drag a file onto a task | Evidence lives with the work |
| 2 | Member | Paste a screenshot into a comment | Bug reports take seconds |
| 3 | Member | Preview images and PDFs inline | I don't download to look |
| 4 | Member | See upload progress and cancel | Big files aren't a black box |
| 5 | Member | Delete a file I uploaded | Mistakes are removable |
| 6 | Admin | See storage used vs the plan limit | I know when to upgrade |
| 7 | Anyone | Not be served a malicious file | The tool isn't a delivery mechanism |

## Acceptance criteria

### Upload
- **MUST** use the three-step presign → PUT → complete flow ([ADR-010](01-decisions.md#adr-010-direct-to-r2-uploads-with-presigned-urls)). The API **MUST NOT** receive file bytes.
- **MUST** authorise before presigning: plan quota, MIME allowlist, size cap.
- **MUST** issue presigned URLs valid ≤5 minutes.
- **MUST** create `files` with `status = 'pending'` at presign.
- **MUST** verify at `complete`: object exists, actual size matches declared. **This is what makes the declared size trustworthy** — without it a client declares 1KB and uploads 5GB.
- **MUST** flip to `status = 'ready'` only after verification.
- **MUST** enqueue a scan job on completion.
- **MUST** enforce ≤100MB (DB `CHECK`) and the plan's per-file limit.
- **MUST** generate a random `bucket_key`. See [Bucket keys](#bucket-keys).

### Download
- **MUST** issue presigned `GET` URLs valid ≤5 minutes.
- **MUST** verify the actor can read the attached entity before signing.
- **MUST** set `Content-Disposition: attachment` for everything except images and PDFs.
- **MUST NOT** serve any file from an origin that shares cookies with the app. See [Serving untrusted files](#serving-untrusted-files).
- **MUST** refuse download of `scan_status = 'infected'` (403).

### Attachments
- **MUST** attach to tasks and comments.
- **MUST** allow one file attached to several entities without re-upload.
- **MUST** cascade attachment removal on entity delete; the file survives.
- **MUST** cap 20 attachments per entity.

### Quotas
- **MUST** enforce per-org storage by plan: Free 1GB, Pro 50GB, Business 500GB.
- **MUST** reject presign at 402 when over quota.
- **MUST** count only `status = 'ready'` and non-deleted files.

### Scanning
- **MUST** scan async post-upload (ClamAV in a worker).
- Files are `ready` + `scan_status = 'pending'` until cleared — downloadable-but-warned, not blocked. See [Edge cases](#edge-cases).
- **MUST** quarantine on infection: `scan_status = 'infected'`, block download, notify uploader and org admins.
- **MUST** skip scanning above 50MB (`scan_status = 'skipped'`), with a UI warning.

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `POST` | `/files/presign` | `file.upload` | Get an upload URL |
| `POST` | `/files/:id/complete` | `file.upload` | Verify and finalise |
| `GET` | `/files/:id` | `file.read` | Metadata |
| `GET` | `/files/:id/download` | `file.read` | Presigned GET (302) |
| `DELETE` | `/files/:id` | `file.delete` | Soft-delete |
| `GET` | `/files` | `file.read` | List org files |
| `POST` | `/attachments` | `file.attach` | Attach to entity |
| `DELETE` | `/attachments/:id` | `file.attach` | Detach |
| `GET` | `/storage/usage` | `org.read` | Usage vs quota |

### `POST /files/presign`

```http
POST /api/v1/files/presign
X-Organization-Id: 018f…
Idempotency-Key: 018f…

{ "filename": "login-bug.png", "mimeType": "image/png", "sizeBytes": 248301 }
```

```http
HTTP/1.1 201 Created
{
  "data": {
    "fileId": "018f…",
    "uploadUrl": "https://r2.nexusflow.app/…?X-Amz-Signature=…",
    "expiresAt": "2026-07-16T14:35:00.000Z",
    "requiredHeaders": { "Content-Type": "image/png" }
  }
}
```

`requiredHeaders` must be echoed on the `PUT` — they are part of the signature. Omitting `Content-Type` yields a 403 from R2 that looks like an auth failure and is really a signature mismatch. Returning them explicitly saves an implementer that debugging session.

Quota exceeded:

```http
HTTP/1.1 402 Payment Required
{
  "code": "PLAN_LIMIT_REACHED",
  "title": "Storage limit reached",
  "detail": "Your Free plan includes 1 GB. You're using 1.02 GB.",
  "meta": { "plan": "free", "limitBytes": 1073741824, "usedBytes": 1095216660,
            "upgradeUrl": "/settings/billing" }
}
```

### `POST /files/:id/complete`

```json
{ "checksumSha256": "e3b0c44298fc1c149afbf4c8996fb924…" }
```

The server `HEAD`s the object and compares size. Mismatch:

```http
HTTP/1.1 422 Unprocessable Content
{
  "code": "VALIDATION_FAILED",
  "title": "Upload verification failed",
  "detail": "The uploaded object doesn't match the declared size.",
  "meta": { "declaredBytes": 248301, "actualBytes": 5242880 }
}
```

The `files` row is deleted and the R2 object removed. This is the enforcement point for the entire quota system.

### `GET /files/:id/download`

302 to a presigned URL rather than JSON containing one. A redirect works in an `<img src>`, an `<a href>`, and a `fetch` without the client having to unwrap a response first.

## Database tables

`files`, `attachments`. DDL in [03](03-database.md#files).

`files_pending_idx (created_at) WHERE status = 'pending'` exists solely for the orphan sweeper. It is tiny — pending files number in the dozens — and keeps a scan of the whole table off an hourly job.

## Bucket keys

```
{organizationId}/{yyyy}/{mm}/{fileId}/{sanitizedFilename}
018f2a4c-…/2026/07/018f6e80-…/login-bug.png
```

Four properties, each deliberate:

1. **Org-prefixed** — a bulk export or per-tenant deletion is a prefix operation. Without it, extracting one org's blobs means enumerating the bucket.
2. **Date-partitioned** — R2 lists lexicographically; without dates, a listing of a large org is one enormous prefix.
3. **File-ID directory** — two people uploading `screenshot.png` never collide, and the original filename is preserved for the download.
4. **Sanitised filename** — strip path separators, control characters, leading dots, and Windows reserved names (`CON`, `NUL`, `PRN`, `LPT1`). Unsanitised, a filename of `../../../etc/passwd` is a path-traversal attempt against whatever eventually unpacks it.

The key is **not guessable** because it contains two UUIDv7s, but the bucket is private regardless. Unguessable-URL-as-security is not security ([ADR-010](01-decisions.md#adr-010-direct-to-r2-uploads-with-presigned-urls)); this is defence in depth, not the defence.

## Serving untrusted files

An uploaded file is code someone else wrote. Serving it wrong turns the product into a malware and XSS delivery mechanism against its own users.

**Rule 1 — a separate origin.** Files are served from `files.nexusflow.app`, never `app.nexusflow.app`. An uploaded `evil.html` containing a script executes in its origin. On the app origin it would read `localStorage`, read cookies, and call the API as the victim. On a cookieless, isolated origin it can do nothing but talk to itself.

This is why the CSP `connect-src` in [04](04-api.md#security-headers) does not include the files origin, and why the files origin sets no cookies at all.

**Rule 2 — force download for everything except a tiny allowlist.**

| MIME | Disposition |
|---|---|
| `image/png`, `image/jpeg`, `image/gif`, `image/webp` | `inline` |
| `application/pdf` | `inline` |
| Everything else | `attachment` |

`inline` on `text/html` or `image/svg+xml` is stored XSS. **SVG is an image that executes JavaScript** — the single most common mistake in this area. It is on the upload allowlist but always served `attachment`, never `inline`, and never rendered in an `<img>`.

**Rule 3 — `X-Content-Type-Options: nosniff`** on every file response. Without it, a browser that disagrees with our `Content-Type` sniffs the bytes and may execute a `.txt` full of HTML.

**Rule 4 — never trust the client's MIME.** `mimeType` in the presign request is a *claim*. The scan worker reads magic bytes and corrects the stored value. A `.png` whose bytes are a PE executable gets its true type recorded and its disposition forced to `attachment`.

## Validation rules

| Field | Rule |
|---|---|
| `filename` | 1–255 chars, sanitised, extension preserved |
| `mimeType` | On the allowlist (below) |
| `sizeBytes` | 1 – 104,857,600 (DB `CHECK`); plan cap may be lower |
| `checksumSha256` | 64 hex chars, optional |
| `entityType` | `task` \| `comment` |
| `entityId` | Exists, same org, actor can write it |

### MIME allowlist

| Category | Types |
|---|---|
| Images | `png`, `jpeg`, `gif`, `webp`, `svg+xml`*, `heic` |
| Documents | `pdf`, `msword`, `openxmlformats-*` (docx/xlsx/pptx), `oasis.*`, `csv`, `plain`, `markdown` |
| Archives | `zip`, `gzip`, `x-tar` |
| Media | `mp4`, `quicktime`, `mpeg`, `wav` |
| Code | `json`, `xml`, `yaml`, `x-sh`†, `x-python`† |

`*` SVG: allowed to upload, **always** served `attachment`.
`†` Scripts: allowed (people share them legitimately), **always** `attachment`.

Explicitly rejected: `application/x-msdownload` (`.exe`), `application/x-msdos-program`, `application/vnd.microsoft.portable-executable`, `application/x-executable`, `application/x-mach-binary`. There is no legitimate reason to attach a Windows binary to a task, and every reason not to accept one.

An allowlist, not a blocklist. A blocklist is a list of things you thought of.

## Error handling

| Condition | Status | Code |
|---|---|---|
| Over quota | 402 | `PLAN_LIMIT_REACHED` |
| Over per-file limit | 413 | — |
| Disallowed MIME | 422 | `VALIDATION_FAILED` |
| Size mismatch at complete | 422 | `VALIDATION_FAILED` |
| Complete before upload | 409 | `STATE_CONFLICT` |
| Complete an already-ready file | 200 | — (idempotent) |
| Download an infected file | 403 | `FORBIDDEN` |
| Download a pending file | 200 | — with `scanStatus: "pending"` |
| R2 unreachable | 503 | `UPSTREAM_UNAVAILABLE` |
| Presign rate limit | 429 | `RATE_LIMITED` |
| Attach limit (20) | 422 | `VALIDATION_FAILED` |
| VIEWER uploads | 403 | `FORBIDDEN` |

## UI flow

```mermaid
sequenceDiagram
    actor U as User
    participant C as Client
    participant API
    participant R2
    participant W as Scan worker

    U->>C: drop file
    C->>C: validate size/type locally (fail fast)
    C->>API: POST /files/presign
    API->>API: quota + MIME + plan
    API->>API: INSERT files (pending)
    API-->>C: uploadUrl + fileId
    C->>R2: PUT bytes (progress events)
    R2-->>C: 200
    C->>API: POST /files/:id/complete
    API->>R2: HEAD — verify size
    API->>API: status → ready
    API->>W: enqueue scan
    API-->>C: 200 file
    C->>API: POST /attachments
    API-->>C: 201
    W->>R2: GET bytes
    W->>W: ClamAV + magic bytes
    W->>API: scan_status → clean | infected
    Note over C: realtime file.scanned → badge updates
```

Client-side validation before presign is not security — it is latency. Rejecting a 200MB file locally saves a round trip and tells the user instantly. The server re-checks everything.

### Upload UI

```
┌──────────────────────────────────────────────┐
│  Attachments (3)                    [+ Add]  │
├──────────────────────────────────────────────┤
│  ┌────┐ login-bug.png          242 KB   ⋯    │
│  │ 🖼 │ Ada · 2h ago            ✓ Scanned    │
│  └────┘                                      │
│  ┌────┐ spec-v2.pdf            1.4 MB   ⋯    │
│  │ 📄 │ Grace · 1d ago          ✓ Scanned    │
│  └────┘                                      │
│  ┌────┐ trace.zip              12 MB    ⋯    │
│  │ 📦 │ Alan · uploading…       ⏳ 68%       │
│  │    │ ████████████░░░░░  [Cancel]          │
│  └────┘                                      │
└──────────────────────────────────────────────┘
```

- **Drop anywhere** on the task detail, not just a small zone. The whole panel is a target with a highlighted overlay on drag-enter.
- **Paste** — `⌘V` a screenshot into the comment box uploads and inserts a reference. This is the single highest-value interaction in the module; a bug report with a screenshot takes four seconds.
- **Per-file progress** from `XMLHttpRequest.upload.onprogress` — `fetch()` has no upload progress events, which is the one reason to prefer XHR here.
- **Cancel** aborts the XHR; the `pending` row is swept later.
- **Scan badge** — `⏳ Scanning` → `✓ Scanned` or `⚠ Infected`. Updates live via realtime.
- **Thumbnails** for images, generated by the scan worker into a `-thumb` key.

### Preview

Images and PDFs open in a lightbox. PDFs render in an `<iframe>` pointed at the files origin — sandboxed by origin, not by trust in the PDF renderer.

Everything else downloads. No "preview" for `.docx` in v1; a document viewer is its own project.

## Edge cases

### Upload abandoned between presign and complete

A `pending` row exists; R2 may or may not have bytes. The hourly sweeper deletes `pending` rows older than 24h and any matching R2 object. Neither counts toward quota.

24 hours, not 5 minutes (the presign TTL): a client may complete late after a retry, and the row must still be there. Cheap to keep, expensive to have wrongly deleted.

### Same file uploaded twice

Two `files` rows, two objects, two quota charges. **No deduplication in v1.**

Content-addressed dedup by checksum sounds free and is not: two orgs uploading the same PDF would share an object, so one org deleting it must not break the other — requiring reference counting, and reference counting across a tenant boundary is a cross-tenant coupling that [ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security) exists to prevent. Storage is cheap; the coupling is not.

### File attached to a deleted task

`attachments` cascades on task delete; the `files` row survives and stays in the org's file list. Deleting a task should not destroy the spec someone attached to it — the file may be attached elsewhere, and is org property.

### Scan finds a virus in an already-downloaded file

Set `infected`, block further downloads, and **notify everyone who downloaded it** — read from `audit_logs`, which records `file.downloaded`. We cannot recall the file; we can tell people to check their machine. The gap between upload-ready and scan-complete is the reason this notification path exists.

### File over 50MB

Skip the scan (`scan_status = 'skipped'`) and warn in the UI: "Too large to scan automatically." ClamAV on a 100MB file takes minutes and pins a worker; blocking large uploads entirely would break the legitimate use (a trace, a video). Honest labelling beats both.

### R2 down during presign

503 `UPSTREAM_UNAVAILABLE`. Presigning is actually local (an HMAC — no network call), so this only fires on a health-check failure. Uploads fail at the client's `PUT`, which retries with backoff. The rest of the app is unaffected ([02](02-architecture.md#failure-modes)).

### Zip bomb

We do not decompress archives. ClamAV has its own bomb limits and reports one as infected. Since nothing unpacks a `.zip` server-side, the attack surface is the *downloader's* machine — hence the scan and the forced `attachment` disposition.

### Filename with a path traversal

`../../../etc/passwd` sanitises to `etcpasswd` for the bucket key. The original is preserved in `files.filename` for display only, HTML-escaped on render. Display and storage have different escaping needs and are handled separately.

### Quota exceeded mid-multi-upload

Presign is per file, so file 1 and 2 succeed and file 3 gets 402. The client reports per-file status. Checking the whole batch up front would be a nicety; the per-file 402 is correct and the UI already handles partial success.

## Permissions

See [05](05-permissions.md#files).

`file.read` is gated on the **attached entity**, not on the file. A file attached to a task in a private project is unreachable by non-members of that project — the download endpoint resolves attachments and checks entity access before signing. An unattached file is readable by any member of its org.

## Future improvements

| Improvement | Trigger |
|---|---|
| Multipart upload for >100MB | Demand for large media |
| Content-addressed dedup **within one org** | Storage costs (avoids the cross-tenant coupling above) |
| Document preview (docx, xlsx) | Requests; needs a renderer service |
| Image optimisation / responsive variants | Bandwidth |
| Versioning | "Replace this file" requests |
| Folders | If the flat list gets unusable |
| Retention policies | Enterprise/compliance |
| Direct Google Drive / Dropbox links | Integration demand |
