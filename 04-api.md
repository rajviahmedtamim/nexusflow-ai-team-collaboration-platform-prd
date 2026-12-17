# 04 — API Conventions

Every module's endpoint list assumes this document. These rules are not restated per module; they apply everywhere.

## Base

| Property | Value |
|---|---|
| Base URL | `https://api.nexusflow.app/api/v1` |
| Content type | `application/json; charset=utf-8` |
| Auth | `Authorization: Bearer <access_token>` |
| Docs | Swagger/OpenAPI 3.1 at `/api/docs`, generated from decorators + Zod |
| Versioning | URI-versioned. v1 is the only version; v2 ships when a breaking change is unavoidable, and both run in parallel for ≥6 months |

## Envelope

Every successful response has this shape. There are no bare arrays and no bare scalars at the top level — a top-level array cannot be extended with pagination or metadata later without breaking every client.

```json
{
  "data": { },
  "meta": { }
}
```

Collections:

```json
{
  "data": [ { }, { } ],
  "meta": {
    "cursor": { "next": "eyJpZCI6IjAxOGYuLi4ifQ", "hasMore": true },
    "total": 1284
  }
}
```

`meta.total` is **optional and best-effort**. Counting matched rows on a large filtered set costs as much as the query itself. It is returned when cheap (an indexed count under 10k), and omitted otherwise. Clients MUST render correctly without it — "1–20 of many", not a crash.

## Errors

RFC 9457 (Problem Details), extended with a machine-readable `code`.

```json
{
  "type": "https://nexusflow.app/errors/validation-failed",
  "title": "Validation failed",
  "status": 422,
  "code": "VALIDATION_FAILED",
  "detail": "The request body did not match the expected schema.",
  "instance": "/api/v1/tasks",
  "requestId": "01hq3k5m8n9p2q4r6s8t0v2w4x",
  "errors": [
    { "path": "title", "code": "too_long", "message": "Must be at most 200 characters." },
    { "path": "dueAt", "code": "invalid_type", "message": "Expected ISO 8601 datetime." }
  ]
}
```

Clients branch on `code`, never on `detail`. `detail` is prose for humans and may be reworded at any time; `code` is a contract.

### Status codes

| Code | Used when | Not used when |
|---|---|---|
| 200 | Successful GET/PATCH/PUT | — |
| 201 | Resource created. `Location` header set. | — |
| 202 | Accepted, work queued (exports, scans) | The work is done synchronously |
| 204 | Successful DELETE, no body | You want to return a body — use 200 |
| 400 | Malformed syntax, unparseable JSON | Semantically invalid but well-formed — that is 422 |
| 401 | Absent, expired, or invalid credentials | Valid credentials lacking permission — that is 403 |
| 403 | Authenticated, not permitted | The resource does not exist — see the 404/403 rule below |
| 404 | Not found, **or** found but the actor may not know it exists | — |
| 409 | State conflict (duplicate slug, already a member) | Validation failure — that is 422 |
| 410 | Gone (consumed invite, expired reset token) | — |
| 413 | Body too large | — |
| 422 | Well-formed but semantically invalid | — |
| 429 | Rate limited. `Retry-After` set. | — |
| 500 | Unhandled. Never leaks internals. | An expected error you failed to model |
| 503 | Dependency unavailable (R2, Anthropic, Stripe) | — |

### The 404-vs-403 rule

This is a security decision, not a style preference.

**If the actor lacks permission to know a resource exists, return 404 — not 403.** A 403 confirms existence. An attacker enumerating `/tasks/{uuid}` learns which UUIDs are real, and across tenants that is a disclosure: it reveals that another organization has a task with that ID.

Return **403** only when the actor can already see the resource but may not perform this action on it. A VIEWER attempting `DELETE /tasks/:id` on a task they can read gets 403 — they already know it exists, so there is nothing left to conceal, and 404 would be actively confusing.

The rule in one line: **403 leaks existence; use it only when existence is already known.**

### Error codes

| Code | Status |
|---|---|
| `UNAUTHENTICATED` | 401 |
| `TOKEN_EXPIRED` | 401 |
| `TOKEN_REUSE_DETECTED` | 401 |
| `MFA_REQUIRED` | 401 |
| `EMAIL_NOT_VERIFIED` | 403 |
| `FORBIDDEN` | 403 |
| `NOT_FOUND` | 404 |
| `ALREADY_EXISTS` | 409 |
| `STATE_CONFLICT` | 409 |
| `GONE` | 410 |
| `VALIDATION_FAILED` | 422 |
| `RATE_LIMITED` | 429 |
| `QUOTA_EXCEEDED` | 429 |
| `PLAN_LIMIT_REACHED` | 402 |
| `UPSTREAM_UNAVAILABLE` | 503 |
| `INTERNAL_ERROR` | 500 |

`PLAN_LIMIT_REACHED` is 402 Payment Required — the one status code that is exactly right and almost never used. It lets the client show an upgrade prompt without string-matching an error message.

## Tenancy in requests

Every tenant-scoped endpoint resolves the organization from **`X-Organization-Id`**, validated against the actor's memberships on every request.

Two things this is not:

- **It is not a path parameter.** `/orgs/:orgId/projects/:id` invites the class of bug where a handler reads `:id` and forgets `:orgId`. A header consumed by one guard, in one place, cannot be forgotten by a handler author.
- **It is not trusted.** The guard verifies an active membership exists for `(actor, header)` and rejects with 404 otherwise. The header selects among the actor's organizations; it never grants access to one.

The resolved org is then written to `AsyncLocalStorage` and to the Postgres session variable that activates RLS. Handlers never read the header directly.

## Pagination

**Cursor-based. `OFFSET` appears nowhere in the codebase** ([ADR-004](01-decisions.md#adr-004-design-for-100k-deploy-for-100)).

```http
GET /tasks?limit=20&cursor=eyJpZCI6IjAxOGYuLi4ifQ
```

| Param | Default | Max |
|---|---|---|
| `limit` | 20 | 100 |
| `cursor` | — | opaque, base64 |

The cursor is base64 of `{"id": "<last uuid>", "sort": "<last sort value>"}`. Opaque by contract: clients MUST NOT decode or construct one. Its internal shape may change without a version bump.

Why not `OFFSET`:
1. `OFFSET 10000` makes Postgres fetch and discard 10,000 rows. Page 500 is 500× the cost of page 1.
2. It is **wrong** under concurrent writes. A row inserted before your offset while you page shifts everything down one, so you see a row twice and miss another. Cursor pagination is stable against inserts because it seeks a position rather than counting from the start.

Point 2 is the real reason. Point 1 is just performance.

## Filtering, sorting, expansion

```http
GET /tasks?status=todo,in_progress&assigneeId=018f...&priority=high&sort=-createdAt&expand=assignee,labels
```

| Convention | Rule |
|---|---|
| Equality | `?status=todo` |
| Multi-value (OR) | `?status=todo,in_progress` |
| Sort | `?sort=-createdAt` — `-` prefix descending; only whitelisted columns |
| Expand | `?expand=assignee,labels` — whitelisted relations only |
| Date range | `?dueAt.gte=2026-01-01&dueAt.lt=2026-02-01` |
| Search | `?q=login+bug` |

Sort and expand are **whitelists per endpoint**, never reflection over the model. A sort on an unindexed column is a sequential scan a client can trigger at will; an expand on an arbitrary relation is a data-disclosure bug and an N+1 in one. Both whitelists are declared in the contract package and validated by the pipe.

`expand` is capped at 3 relations per request, and every expansion uses a batched loader — never a per-row query.

## Idempotency

Every `POST` that creates a resource or has an external side effect accepts:

```http
Idempotency-Key: 018f2a4c-...
```

Behaviour: the first request with a given key processes normally and its response is stored for 24h in Redis. A repeat with the same key returns the stored response without re-executing. A repeat with the same key but a *different body* returns 409 `STATE_CONFLICT` — that indicates a client bug, and silently returning the first response would hide it.

Required on: invite creation, file presign/complete, checkout session creation, AI generation requests. Recommended everywhere else.

This exists because clients retry. A user double-clicks; a mobile connection drops after the server committed but before the response arrived; a fetch wrapper retries a 502 that actually succeeded. Without idempotency keys, each of those is a duplicate.

## Rate limiting

Sliding window in Redis. Headers on every response:

```http
RateLimit-Limit: 100
RateLimit-Remaining: 87
RateLimit-Reset: 42
```

| Scope | Limit | Rationale |
|---|---|---|
| Unauthenticated by IP | 20/min | Signup, login, reset |
| `POST /auth/login` by IP+email | 5 per 15min | Credential stuffing |
| `POST /auth/register` by IP | 3/hour | Signup spam |
| `POST /auth/password/reset` by email | 3/hour | Mailbox flooding |
| Authenticated by user | 300/min | Normal use is far below this |
| AI endpoints by org | 60/hour (free), 600/hour (pro/business) | Cost |
| Presign by user | 60/hour | Storage abuse |
| Webhooks | Unlimited | Stripe is authenticated by signature; limiting it drops events |

On limit: 429 + `Retry-After`. **Rate limiting fails open** — if Redis is unavailable the request proceeds. A rate limiter that takes the whole API down when its cache dies is a worse outage than the abuse it prevents.

Login limits are keyed on **IP + email**, not IP alone. IP-only lets an attacker on a botnet spread attempts across addresses; email-only lets an attacker lock a known user out of their own account by deliberately failing their login. Both together bound each attacker and each account without either becoming a denial-of-service vector.

## Timestamps, IDs, money

- Timestamps: ISO 8601 with explicit offset — `2026-07-16T14:30:00.000Z`. Always UTC on the wire. Never Unix epochs (ambiguous units), never naive datetimes (ambiguous zone).
- IDs: UUIDv7 as a string.
- Money: integer micros plus an explicit currency. `{"amountMicros": 29000000, "currency": "usd"}` is $29.00. **Never a float** — `0.1 + 0.2 !== 0.3`, and that is someone's invoice.
- Durations: seconds, integer.

## Field naming

`camelCase` on the wire, `snake_case` in the database. Prisma maps between them via `@map`. One convention per layer, mechanically translated, never mixed within a layer.

## The public user shape

Users appear in many responses (assignee, author, actor). There is exactly **one** projection, and no endpoint may widen it:

```json
{
  "id": "018f...",
  "name": "Ada Lovelace",
  "avatarUrl": "https://...",
  "email": "ada@example.com"
}
```

`email` is included **only** when the requesting actor shares an active organization with that user. Outside that, it is omitted — not nulled, omitted.

This matters more than it looks. `users` is the one table without RLS ([03](03-database.md#identity)), because a user legitimately spans organizations. That means the database will not stop a handler from returning another tenant's user record. The single shared projection, applied by a serializer rather than by each handler, is the control that replaces RLS here. An endpoint that hand-builds a user object is a bug even if it happens to return the right fields today.

Never exposed under any circumstances: `passwordHash`, `mfaSecret`, `deletedAt`, raw tokens.

## Request/response examples

### Create a task

```http
POST /api/v1/tasks
Authorization: Bearer eyJhbGc...
X-Organization-Id: 018f2a4c-1234-7890-abcd-ef0123456789
Idempotency-Key: 018f3b5d-...
Content-Type: application/json

{
  "projectId": "018f2b3c-...",
  "title": "Fix login redirect loop",
  "description": "Users with expired sessions bounce between /login and /dashboard.",
  "status": "todo",
  "priority": "high",
  "assigneeId": "018f4c6e-...",
  "dueAt": "2026-07-25T17:00:00.000Z",
  "labelIds": ["018f5d7f-..."]
}
```

```http
HTTP/1.1 201 Created
Location: /api/v1/tasks/018f6e80-...
RateLimit-Remaining: 297

{
  "data": {
    "id": "018f6e80-...",
    "number": 142,
    "key": "NEX-142",
    "projectId": "018f2b3c-...",
    "title": "Fix login redirect loop",
    "description": "Users with expired sessions bounce between /login and /dashboard.",
    "status": "todo",
    "priority": "high",
    "assignee": {
      "id": "018f4c6e-...",
      "name": "Ada Lovelace",
      "avatarUrl": "https://cdn.nexusflow.app/a/018f4c6e.webp",
      "email": "ada@example.com"
    },
    "reporter": { "id": "018f7f91-...", "name": "Grace Hopper", "avatarUrl": null },
    "labels": [{ "id": "018f5d7f-...", "name": "bug", "color": "#d64545" }],
    "dueAt": "2026-07-25T17:00:00.000Z",
    "completedAt": null,
    "createdAt": "2026-07-16T14:30:00.000Z",
    "updatedAt": "2026-07-16T14:30:00.000Z"
  }
}
```

Note `key: "NEX-142"` is computed server-side from the project key and task number. The client never assembles it — that would duplicate the formatting rule in two codebases.

### Validation failure

```http
HTTP/1.1 422 Unprocessable Content

{
  "type": "https://nexusflow.app/errors/validation-failed",
  "title": "Validation failed",
  "status": 422,
  "code": "VALIDATION_FAILED",
  "detail": "The request body did not match the expected schema.",
  "instance": "/api/v1/tasks",
  "requestId": "01hq3k5m8n9p2q4r6s8t0v2w4x",
  "errors": [
    { "path": "title", "code": "too_small", "message": "Title is required." },
    { "path": "projectId", "code": "invalid_uuid", "message": "Must be a UUID." }
  ]
}
```

### Cross-tenant access attempt

```http
GET /api/v1/tasks/018f9999-...
X-Organization-Id: 018f2a4c-...     ← actor's org; the task belongs to another
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://nexusflow.app/errors/not-found",
  "title": "Not found",
  "status": 404,
  "code": "NOT_FOUND",
  "detail": "No task with that identifier.",
  "requestId": "01hq3k5m8n9p2q4r6s8t0v2w4y"
}
```

404, not 403. The response is byte-identical to a genuinely nonexistent ID, so the actor cannot distinguish "exists elsewhere" from "does not exist". RLS makes this the natural outcome rather than something a handler must remember: the row simply is not visible, so the ordinary not-found path runs.

## Security headers

Set by Nginx and Helmet:

```
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
Content-Security-Policy: default-src 'self'; img-src 'self' data: https://cdn.nexusflow.app;
  connect-src 'self' https://api.nexusflow.app wss://api.nexusflow.app;
  frame-ancestors 'none'; base-uri 'self'; form-action 'self'
```

CORS: `Access-Control-Allow-Origin` is an exact allowlist (`https://nexusflow.app`), never `*`, and `Access-Control-Allow-Credentials: true`. The two are incompatible by spec anyway — browsers reject wildcard origins on credentialed requests — but the allowlist is deliberate rather than incidental.

## CSRF

Access tokens live in memory and travel in an `Authorization` header, so the main API surface is not CSRF-able — a cross-site form cannot set that header.

The refresh cookie **is** a CSRF target, and it is defended in three layers:
1. `SameSite=Lax` — blocks cross-site POSTs.
2. `Path=/api/v1/auth` — the cookie is not attached to any other endpoint.
3. Double-submit token on `/auth/refresh` — a CSRF token in a JS-readable cookie must match an `X-CSRF-Token` header. Only same-origin JS can read the cookie to echo it.

Layer 1 alone would very nearly suffice. Layers 2 and 3 exist because `SameSite` behaviour has varied across browser versions, and the cost of being wrong here is total account compromise.

## Deprecation

When an endpoint or field is deprecated:

```http
Deprecation: Sun, 01 Nov 2026 00:00:00 GMT
Sunset: Sun, 01 May 2027 00:00:00 GMT
Link: <https://docs.nexusflow.app/migrations/v2-tasks>; rel="deprecation"
```

Minimum 6 months between `Deprecation` and `Sunset`. Deprecated fields are logged with the caller so we know whether anyone still reads them before removal.
