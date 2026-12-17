# 12 — User Profile

**Phase 2** · Complexity: **Low–Medium** · Depends on: [10 Auth](10-auth.md), [16 Files](16-files.md) (avatar) · Blocks: nothing

## Goal

Let a person manage their own identity, preferences, and connected accounts — and leave entirely if they choose. This is a small module with one genuinely hard problem inside it: [account deletion](#account-deletion), where GDPR erasure collides with referential integrity and with other people's data.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | User | Update my name and avatar | Teammates recognise me |
| 2 | User | Set my timezone | Due dates and digests land at sensible times |
| 3 | User | Change my email | I can move to a new address |
| 4 | User | Manage notification preferences per org | I'm not drowning in email |
| 5 | User | Link/unlink Google and GitHub | I control my sign-in methods |
| 6 | User | Download my data | I know what you hold on me |
| 7 | User | Delete my account permanently | I can leave |

## Acceptance criteria

### Profile
- **MUST** allow updating `name`, `avatar_url`, `timezone`, `locale`.
- **MUST** validate timezone against the IANA database — not a free-text field.
- **MUST** propagate name/avatar changes everywhere via the public user shape ([04](04-api.md#the-public-user-shape)) — no denormalised copies exist to update.
- **MUST** accept avatars via the standard file pipeline ([16](16-files.md)), then resize to 256×256 WebP in a worker.

### Email change
- **MUST** require the current password (or MFA if enabled).
- **MUST NOT** change the address until the **new** address is verified.
- **MUST** send a confirmation link to the new address and a **notice to the old one**.
- **MUST** expire the change token in 24h.
- **MUST** reject an address already in use — by the same enumeration-safe rule as registration ([10](10-auth.md#edge-cases)): accept the request, and tell the *existing* owner by email.

### Notification preferences
- **MUST** be per user **per organization** — someone may want everything from their startup and nothing from a side project.
- **MUST** default to enabled; a missing row means on ([03](03-database.md#notifications)).
- **MUST** offer a global "pause all email" with an optional expiry (a holiday switch).

### OAuth links
- **MUST** allow linking additional providers to a signed-in account.
- **MUST** refuse to unlink the **last** sign-in method. A user with no password and one OAuth link who unlinks it is locked out permanently — the request is rejected with 409 and an explanation.
- **MUST** require re-authentication to link or unlink.

### Data export
- **MUST** return 202 and queue a job producing JSON of everything associated with the user.
- **MUST** email a presigned link valid 24h.
- **MUST** be rate-limited to 1/day.

### Account deletion
- See [Account deletion](#account-deletion). This is the section to read carefully.

## API endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/me` | Bearer | Profile + memberships |
| `PATCH` | `/me` | Bearer | Update profile |
| `POST` | `/me/avatar` | Bearer | Set avatar from a file ID |
| `DELETE` | `/me/avatar` | Bearer | Remove avatar |
| `POST` | `/me/email/change` | Bearer + re-auth | Begin email change |
| `POST` | `/me/email/confirm` | — | Confirm via token |
| `GET` | `/me/preferences` | Bearer | All orgs' preferences |
| `PUT` | `/me/preferences/:orgId` | Bearer | Set for one org |
| `GET` | `/me/oauth` | Bearer | Linked providers |
| `POST` | `/me/oauth/:provider` | Bearer + re-auth | Link |
| `DELETE` | `/me/oauth/:provider` | Bearer + re-auth | Unlink |
| `GET` | `/me/export` | Bearer | Queue export (202) |
| `DELETE` | `/me` | Bearer + re-auth | Delete account |

### `GET /me`

```json
{
  "data": {
    "id": "018f…",
    "name": "Ada Lovelace",
    "email": "ada@example.com",
    "avatarUrl": "https://cdn.nexusflow.app/a/018f.webp",
    "timezone": "Europe/London",
    "locale": "en",
    "emailVerifiedAt": "2026-07-01T10:00:00.000Z",
    "mfaEnabled": true,
    "createdAt": "2026-07-01T09:55:00.000Z",
    "memberships": [
      { "organizationId": "018f…", "slug": "acme", "name": "Acme Inc",
        "role": "owner", "logoUrl": null }
    ],
    "pendingEmailChange": null
  }
}
```

`mfaEnabled` is a boolean, never the secret. `pendingEmailChange` shows the target address so the UI can render "check grace@newmail.com" and offer a cancel.

### `PATCH /me`

```json
{ "name": "Ada King", "timezone": "America/New_York" }
```

### `DELETE /me`

```json
{ "password": "…", "confirmation": "DELETE" }
```

Blocked by ownership:

```http
HTTP/1.1 409 Conflict
{
  "code": "STATE_CONFLICT",
  "title": "Transfer ownership first",
  "detail": "You own 2 organizations. Transfer or delete them before deleting your account.",
  "meta": {
    "blockingOrganizations": [
      { "id": "018f…", "name": "Acme Inc", "slug": "acme" },
      { "id": "018f…", "name": "Side Project", "slug": "side" }
    ]
  }
}
```

`meta.blockingOrganizations` lets the UI link straight to each transfer screen instead of making the user hunt.

## Database tables

`users`, `oauth_accounts`, `verification_tokens` (`purpose = 'email_change'`), `notification_preferences`. DDL in [03](03-database.md).

The pending address lives in `verification_tokens.payload`, **not** in a `pending_email` column on `users`:

```json
{ "newEmail": "ada@newdomain.com" }
```

Why: the change is a *token-scoped intent*, not user state. Multiple concurrent change attempts are then naturally independent, cancellation is a token delete, and expiry is handled by the same sweeper that expires every other token. A `users.pending_email` column would need its own expiry logic and its own uniqueness question (is a pending address reserved?), both of which are avoidable.

## Validation rules

| Field | Rule |
|---|---|
| `name` | 1–100 chars, trimmed, no control chars |
| `timezone` | Valid IANA identifier (`Intl.supportedValuesOf('timeZone')`) |
| `locale` | BCP 47, from the supported list (`en` only in v1) |
| `avatarFileId` | Existing `files` row, org-accessible, `mime_type` in `image/*`, ≤5MB |
| `email` | RFC 5322 subset, ≤254, not currently in use |
| `confirmation` | Literal `"DELETE"` |

## Error handling

| Condition | Status | Code |
|---|---|---|
| Invalid timezone | 422 | `VALIDATION_FAILED` |
| Email in use | 202 | — (accepted; existing owner notified) |
| Email change token expired | 410 | `GONE` |
| Unlink last auth method | 409 | `STATE_CONFLICT` |
| Delete while owning orgs | 409 | `STATE_CONFLICT` |
| Re-auth failed | 401 | `UNAUTHENTICATED` |
| Export rate limit | 429 | `RATE_LIMITED` |
| Avatar too large | 413 | — |

## UI flow

```mermaid
stateDiagram-v2
    [*] --> Settings
    Settings --> Profile
    Settings --> Account
    Settings --> Notifications
    Settings --> Security

    Profile --> AvatarUpload
    AvatarUpload --> Crop
    Crop --> Profile: saved

    Account --> EmailChange
    EmailChange --> Reauth
    Reauth --> CheckNewInbox
    CheckNewInbox --> Account: confirmed

    Account --> DangerZone
    DangerZone --> DeleteBlocked: owns orgs
    DeleteBlocked --> TransferFlow
    DangerZone --> DeleteConfirm: no orgs owned
    DeleteConfirm --> Farewell

    Security --> MFASetup
    Security --> Sessions
    Security --> OAuthLinks
```

Screen notes:

- **Settings** — left nav (Profile / Account / Notifications / Security), stacked tabs on mobile.
- **Avatar** — drag-and-drop, client-side square crop before upload. Cropping client-side means we upload 40KB instead of 4MB, and the user sees exactly what they get.
- **Notifications** — a matrix: rows = notification types, columns = in-app / email, one panel per org. Bulk toggles per column.
- **Danger zone** — bottom of Account, red-bordered, `DELETE` typed to confirm. If orgs are owned, the button is disabled and each blocking org links to its transfer screen. Blocking with a route out beats blocking with a complaint.

## Edge cases

### Email change to an address that registers meanwhile

Ada requests a change to `x@y.com`. Before she confirms, someone registers `x@y.com`. On confirm, the unique index rejects it → 409 with "That address is no longer available."

Checking at *request* time is insufficient — the gap between request and confirm is up to 24 hours. The database constraint at confirm time is the only real check; the request-time check is a UX nicety that catches the common case early.

### Both change tokens outstanding

Ada requests a change to A, then to B. Both tokens are live. Whichever is confirmed first wins and invalidates the other (all `email_change` tokens for the user are consumed on success). No "last request wins" logic — the mailbox that responds first is the one that proved control.

### Unlinking OAuth from a password-less account

Rejected with 409. The check is `password_hash IS NOT NULL OR count(oauth_accounts) > 1`. The error tells them to set a password first and links to it.

An earlier version of this design let it through and offered a password-reset email as recovery. That fails when the OAuth account *was* the email — unlink Google, and the reset goes to an address you can no longer prove you own.

### Timezone affects existing due dates

It must not. Due dates are `timestamptz` — an absolute instant. Changing timezone changes *rendering*, never data. A task due `2026-07-25T17:00:00Z` displays as 6pm in London and 1pm in New York; it is the same moment.

This is why the column is `timestamptz` and not `timestamp`. With a naive `timestamp` the stored value would be ambiguous, and a timezone change would silently move every deadline.

### Deleting an account that authored comments

Comments must survive — they are other people's context, and a thread full of holes is worse than useless. See [Account deletion](#account-deletion).

### Avatar file deleted from the org that hosts it

Avatars are uploaded to a distinguished system scope, not to an org. Otherwise leaving the org that hosts your avatar would break your face across every other org. `files.organization_id` for an avatar points at a reserved system org.

## Account deletion

The hardest problem in this module, because three requirements are in genuine tension:

1. **GDPR Article 17** — erasure on request, "without undue delay".
2. **Referential integrity** — `tasks.reporter_user_id` is `ON DELETE RESTRICT` ([03](03-database.md#projects-and-tasks)); an authorless task is corrupt.
3. **Other people's data** — Ada's comments are part of Grace's thread. Ada's right to erasure does not extend to deleting Grace's context.

The resolution is **anonymise, then hard-delete the person**:

```mermaid
sequenceDiagram
    actor U as User
    participant API
    participant DB
    participant W as Worker

    U->>API: DELETE /me {password, confirmation}
    API->>API: re-auth
    API->>DB: any orgs owned?
    alt owns orgs
        API-->>U: 409 + blockingOrganizations
    else
        API->>DB: soft-delete user, revoke all tokens
        API->>W: enqueue account-purge (30d delay)
        API-->>U: 204
        Note over U: 30-day window — sign-in restores
    end

    W->>DB: BEGIN
    W->>DB: reassign reporter → deleted-user tombstone
    W->>DB: reassign comment authorship → tombstone
    W->>DB: assignee → NULL, DELETE memberships
    W->>DB: DELETE oauth, tokens, notifications, ai_conversations
    W->>DB: audit_logs.actor_user_id → NULL (log survives)
    W->>DB: DELETE FROM users WHERE id = …
    W->>DB: COMMIT
```

The **tombstone user** is one system row per deployment (`Deleted User`, no email, `deleted_at` set at creation). Comments and tasks reparent to it. A thread reads "Deleted User: we should ship Friday" — the conversation stays coherent, and no personal data remains.

Rules:

- **30-day grace.** Signing in during the window restores the account. Deletion is a decision people regret; a database restore from backup to serve one user is not a workable answer.
- **Hard delete after 30 days.** Not a soft delete — soft deletion is not erasure, and calling it erasure is a compliance failure ([ADR-008](01-decisions.md#adr-008-soft-deletes-on-user-facing-entities-only)).
- **`audit_logs` survive with `actor_user_id = NULL`.** The action, timestamp, and diff remain; the identity is severed. Legitimate interest in an integrity record, satisfied without retaining personal data.
- **Blocked while owning orgs.** An org must have exactly one OWNER ([05](05-permissions.md)); deleting one would orphan it. Transfer or delete first.
- **Immediate erasure on request** (a regulator asking, not the UI flow) skips the grace period. Manual, logged, staff-executed — one of the few `BYPASSRLS` uses ([22](22-admin.md)).

### What is erased vs retained

| Data | Fate | Why |
|---|---|---|
| `users` row | Hard delete | The personal data |
| `oauth_accounts` | Hard delete | Third-party identifiers |
| Tokens, sessions | Hard delete | Credentials |
| `notifications` | Hard delete | Personal, no third-party value |
| `ai_conversations` / `ai_messages` | Hard delete | Private to the user ([05](05-permissions.md#ai)) |
| `memberships` | Hard delete | The relationship ends |
| Avatar in R2 | Hard delete | Biometric-adjacent, personal |
| Comments | **Reassigned to tombstone** | Others' context; body may be redacted on explicit request |
| Tasks reported | **Reassigned to tombstone** | Org's work record |
| Files uploaded | **Reassigned to tombstone** | Org's data, often paid for |
| `audit_logs` | **Retained, actor nulled** | Integrity record; legitimate interest |
| `ai_usage` | **Retained, `user_id` nulled** | Billing record; legal obligation |

The split follows one principle: **data about the person is erased; data the person contributed to the organization is retained, de-identified.** A departing employee cannot delete the company's task history, and the company cannot retain the employee's identity against their wishes.

## Permissions

Everything here is self-scoped. No org role applies. A user may only read and write their own profile — the guard checks `params.userId === actor.id` where relevant, and most endpoints have no ID parameter at all, which removes the question.

## Future improvements

| Improvement | Trigger |
|---|---|
| Profile fields (title, bio, pronouns) | Team-directory requests |
| i18n beyond `en` | Non-English demand |
| Avatar from Gravatar | Low value; only if asked |
| Per-project notification preferences | Preference matrix proves too coarse |
| "Download my data" as a self-serve UI | GDPR request volume |
| Working hours / do-not-disturb | Notification-timing complaints |
