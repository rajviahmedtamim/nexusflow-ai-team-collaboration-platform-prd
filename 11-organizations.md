# 11 — Organization Management

**Phase 2** · Complexity: **Medium–High** · Depends on: [10 Auth](10-auth.md) · Blocks: everything tenant-scoped

## Goal

Create the tenant boundary and populate it with people. This module owns the invariant that every other module relies on: **every piece of data belongs to exactly one organization, and only its members can reach it.**

It also owns the rules that keep an org governable — one owner, always; ranks that cannot be escalated; a membership change that cannot leave the org ungoverned.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | New user | Create an organization | I have somewhere to work |
| 2 | Owner | Invite people by email with a role | My team can join |
| 3 | Invitee | Accept an invite, with or without an account | I can join without friction |
| 4 | Admin | See everyone and their roles | I know who has access |
| 5 | Admin | Change someone's role | Access matches their job |
| 6 | Admin | Remove someone | Leavers lose access immediately |
| 7 | Admin | Suspend someone | I can respond to an incident without destroying data |
| 8 | Owner | Transfer ownership | I can hand over or leave |
| 9 | Member | Belong to several orgs and switch | I work with more than one team |
| 10 | Owner | Delete the org | I can leave the product entirely |
| 11 | Admin | Read the audit log | I can see who did what |
| 12 | Owner | Export all our data | I'm not locked in |

## Acceptance criteria

### Creation
- **MUST** require a verified email ([10](10-auth.md)).
- **MUST** create org + OWNER membership + free `subscriptions` row in **one transaction**.
- **MUST** auto-generate a slug from the name, deduplicating with a numeric suffix.
- **MUST** enforce slug uniqueness among non-deleted orgs.
- **MUST** cap free-plan users at 3 orgs owned.
- **MUST** reject reserved slugs (`api`, `www`, `admin`, `app`, `help`, `status`, `blog`, `mail`, `static`, `cdn`, `support`, `billing`, `docs`, `settings`, `login`, `signup`, `new`, `about`, `legal`).

### Invitations
- **MUST** accept email + role; role **MUST NOT** be `owner` (DB-enforced).
- **MUST** require the inviter's role to strictly outrank the invited role ([05](05-permissions.md#escalation-rules)).
- **MUST** generate a single-use token, hashed at rest, valid 7 days.
- **MUST** allow exactly one pending invite per (org, email).
- **MUST** send email via the queue; a send failure **MUST NOT** fail the request.
- **MUST** be revocable while pending.
- **MUST** reject inviting an existing active member with 409 `ALREADY_EXISTS`.
- **MUST** enforce the plan's seat limit at invite time, not just acceptance.

### Acceptance
- **MUST** work for signed-in and signed-out users.
- If signed out → sign-up/sign-in, carrying the invite through, then auto-accept.
- **MUST** require the accepting user's email to match the invite address, case-insensitively.
- **MUST** create the membership and mark `accepted_at` in one transaction.
- **MUST** return 410 `GONE` for expired, revoked, or consumed invites.
- **MUST** mark the user's email verified on acceptance — receiving the token proves mailbox control.

### Members
- **MUST** list with role, join date, last activity, status.
- **MUST** enforce strict-rank on every role change and removal.
- **MUST** reject self-role-change with 403.
- **MUST** revoke the removed user's sessions **for that org** on removal.
- Suspension **MUST** deny all permissions regardless of role, checked before the matrix.
- **MUST** decrement the Stripe seat count on removal ([23](23-billing.md)).

### Ownership transfer
- **MUST** be initiated only by the current OWNER.
- **MUST** target an existing active member.
- **MUST** promote target to OWNER and demote self to ADMIN **atomically**.
- **MUST** require password (or MFA) re-authentication.
- **MUST** notify both parties by email.

### Deletion
- **MUST** be OWNER-only.
- **MUST** require typing the org slug to confirm.
- **MUST** soft-delete, freeing the slug immediately.
- **MUST** cancel the Stripe subscription.
- **MUST** be restorable for 30 days, after which a purge job hard-deletes everything including R2 objects.
- **MUST** email every member.

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `POST` | `/organizations` | authenticated + verified | Create |
| `GET` | `/organizations` | authenticated | List mine |
| `GET` | `/organizations/:id` | `org.read` | Detail |
| `PATCH` | `/organizations/:id` | `org.update` | Update |
| `DELETE` | `/organizations/:id` | `org.delete` | Soft-delete |
| `POST` | `/organizations/:id/restore` | `org.delete` | Restore within 30d |
| `POST` | `/organizations/:id/transfer` | `org.transfer_ownership` | Transfer |
| `GET` | `/organizations/:id/export` | `org.export` | Queue export (202) |
| `GET` | `/members` | `member.list` | List |
| `PATCH` | `/members/:userId` | `member.role.update` | Change role/status |
| `DELETE` | `/members/:userId` | `member.remove` | Remove |
| `POST` | `/members/leave` | `member.leave` | Leave |
| `GET` | `/invitations` | `invitation.list` | List pending |
| `POST` | `/invitations` | `member.invite` | Invite |
| `DELETE` | `/invitations/:id` | `invitation.revoke` | Revoke |
| `POST` | `/invitations/:id/resend` | `member.invite` | Resend |
| `GET` | `/invitations/token/:token` | — | Preview (public) |
| `POST` | `/invitations/accept` | authenticated | Accept |
| `GET` | `/audit-logs` | `org.audit.read` | Paged audit |

`GET /invitations/token/:token` is **public by necessity** — a signed-out invitee must see what they are joining before deciding to sign up. It returns only org name, logo, inviter name, and role. Never the member list, never the invitee's email (the recipient already knows it; an attacker with a guessed token should not learn it).

### `POST /organizations`

```json
{ "name": "Acme Inc" }
```

```http
HTTP/1.1 201 Created
{
  "data": {
    "id": "018f…", "name": "Acme Inc", "slug": "acme-inc",
    "plan": "free", "logoUrl": null, "role": "owner",
    "createdAt": "2026-07-16T14:30:00.000Z"
  }
}
```

### `POST /invitations`

```http
POST /api/v1/invitations
X-Organization-Id: 018f…
Idempotency-Key: 018f…
{ "email": "grace@example.com", "role": "member" }
```

```http
HTTP/1.1 201 Created
{
  "data": {
    "id": "018f…", "email": "grace@example.com", "role": "member",
    "expiresAt": "2026-07-23T14:30:00.000Z",
    "invitedBy": { "id": "018f…", "name": "Ada Lovelace" }
  }
}
```

Seat limit hit:

```http
HTTP/1.1 402 Payment Required
{
  "code": "PLAN_LIMIT_REACHED",
  "title": "Seat limit reached",
  "detail": "Your Free plan includes 5 members. Upgrade to invite more.",
  "meta": { "plan": "free", "limit": 5, "current": 5, "upgradeUrl": "/settings/billing" }
}
```

The `meta` block lets the client render a real upgrade prompt without parsing prose.

### `PATCH /members/:userId`

```json
{ "role": "admin" }
```

Escalation attempt:

```http
HTTP/1.1 403 Forbidden
{
  "code": "FORBIDDEN",
  "title": "Insufficient rank",
  "detail": "You can only assign roles below your own."
}
```

## Database tables

`organizations`, `memberships`, `invitations`, `roles`, `permissions`, `role_permissions`, `audit_logs`. DDL in [03](03-database.md#tenancy-and-rbac).

The constraints doing the real work:

| Constraint | Prevents |
|---|---|
| `UNIQUE (organization_id, user_id)` on `memberships` | Duplicate membership |
| `orgs_slug_active_uk` (partial) | Slug collision, while freeing slugs on delete |
| `invitations_role_not_owner` | Ownership handed out by email |
| `invitations_pending_uk` (partial) | Invite spam to the same address |
| `owner_user_id … ON DELETE RESTRICT` | Deleting a user who owns an org |

"Exactly one OWNER" is **not** a database constraint — a partial unique index on `(organization_id) WHERE role = 'owner'` would enforce it, but it makes the transfer transaction deadlock-prone (demote-then-promote transiently violates it; promote-then-demote transiently violates it the other way). Instead the transfer is a single `UPDATE … CASE` statement, and an invariant test asserts no org ever has zero or two owners.

## Validation rules

| Field | Rule |
|---|---|
| `name` | 1–100 chars, trimmed, no control chars |
| `slug` | 3–50 chars, `^[a-z0-9][a-z0-9-]*[a-z0-9]$`, not reserved, not all-numeric |
| `email` (invite) | RFC 5322 subset, ≤254 |
| `role` | `admin` \| `member` \| `viewer` — **never** `owner` |
| `settings` | Whitelisted keys only; unknown keys **rejected**, not ignored |

`slug` not-all-numeric prevents `/orgs/12345` colliding with a future ID-based route. Cheap now, painful later.

`settings` rejecting unknown keys rather than stripping them means a client typo surfaces as an error instead of a silently-ignored setting the user believes they changed.

## Error handling

| Condition | Status | Code |
|---|---|---|
| Slug taken | 409 | `ALREADY_EXISTS` |
| Reserved slug | 422 | `VALIDATION_FAILED` |
| Free-plan org cap | 402 | `PLAN_LIMIT_REACHED` |
| Seat limit | 402 | `PLAN_LIMIT_REACHED` |
| Already a member | 409 | `ALREADY_EXISTS` |
| Pending invite exists | 409 | `ALREADY_EXISTS` |
| Invite expired/revoked/used | 410 | `GONE` |
| Invite email mismatch | 403 | `FORBIDDEN` |
| Rank escalation | 403 | `FORBIDDEN` |
| Self-role change | 403 | `FORBIDDEN` |
| Owner tries to leave | 409 | `STATE_CONFLICT` |
| Transfer to non-member | 422 | `VALIDATION_FAILED` |
| Non-member touches org | 404 | `NOT_FOUND` |

## UI flow

```mermaid
stateDiagram-v2
    [*] --> NoOrg: first login
    NoOrg --> CreateOrg
    NoOrg --> AcceptInvite: arrived via link
    CreateOrg --> Dashboard
    AcceptInvite --> Dashboard

    Dashboard --> Switcher: click org name
    Switcher --> Dashboard: select
    Switcher --> CreateOrg: new org

    Dashboard --> Settings
    Settings --> General
    Settings --> Members
    Settings --> Billing: owner/admin

    Members --> InviteModal
    InviteModal --> Members: sent
    Members --> RoleMenu
    RoleMenu --> ConfirmRemove: remove
    ConfirmRemove --> Members

    General --> TransferModal: owner
    TransferModal --> Reauth
    Reauth --> Dashboard: transferred
    General --> DeleteModal: owner
    DeleteModal --> TypeSlug
    TypeSlug --> Farewell
```

Screen notes:

- **Org switcher** — top-left, showing avatar + name. Command-palette style (`⌘K`) once a user has >5 orgs. Persists the last-selected org in `localStorage` and reconciles against memberships on load (an org you were removed from must vanish, not 404 on every request).
- **Members table** — role as an inline dropdown, disabled with a tooltip where rank forbids it. Disabled-with-reason beats hidden: a user who cannot see the control assumes the product is broken; one who sees it greyed out with "You can only change roles below your own" understands the system.
- **Invite modal** — multi-address input (paste a comma-separated list), one role for the batch. Partial success is reported per address, not as one failure.
- **Transfer modal** — searchable member picker, then re-auth, then a final confirm naming the new owner. Three steps for an irreversible action that hands away control of the account.
- **Delete modal** — type-the-slug confirmation. Not a checkbox: the friction is the feature. States plainly what is destroyed and that 30 days of restore exist.

## Edge cases

### Removing the last ADMIN while the OWNER is inactive

Allowed. The OWNER always exists and always outranks; there is no state where an org has no one who can administer it. This is precisely why "exactly one OWNER, who cannot leave" is enforced.

### Invite sent to an address that later changes

The invite binds to the **address**, not the user. If Grace changes her address before accepting, the invite no longer matches and returns 403. She must be re-invited. Binding to a user ID would be wrong — at invite time there may be no user, and inferring one from an address that has since moved is exactly the confusion that causes wrong-account joins.

### Invite accepted by a different user who controls the mailbox

Working as designed. Mailbox control is the authority the invite is delegated to; that is what "email me a link" means. This is why the invite email states the org name and role — so a recipient can recognise a mis-sent invite and decline.

### User removed while holding a live session

Membership rows are gone, so the next request's tenant guard fails → 404. The access token stays valid for identity, but resolves to no membership in that org, so it grants nothing. Realtime disconnects them from the org room ([18](18-realtime.md)). Other orgs are unaffected — which is the reason removal revokes *scoped* access rather than the whole session.

### Two admins demote each other simultaneously

Impossible: strict-rank means an ADMIN cannot act on an ADMIN at all. The race does not exist because the operation does not exist. This is the payoff of choosing strict inequality over `>=`.

### Org deleted with active subscription

Cancel at period end, not immediately — the org paid through the period, and restore-within-30-days must not require re-purchase. If restored before period end, nothing changed. If the purge runs first, the subscription is already cancelled.

### Slug reused after deletion

Allowed, and deliberate. The partial unique index frees the slug the moment `deleted_at` is set. Consequence: a restore within 30 days can find its slug taken. The restore endpoint then requires a new slug and says so. The alternative — reserving slugs for 30 days after deletion — punishes every other customer to serve a rare restore.

### Free plan drops below the paid seat count on downgrade

Downgrade from a 12-member Pro org to Free (limit 5). We do **not** auto-remove 7 people; picking which is not our decision to make. Instead the org enters a **read-only grace state** for 7 days with a banner: remove members or re-upgrade. After 7 days without action, the subscription reverts to Pro and bills — with a clear notice at day 0 that this will happen.

Silently deleting people's access is the kind of thing that ends a customer relationship. Continuing to bill with warning is recoverable and honest.

### Concurrent invite acceptance

Two tabs accept the same invite. `UNIQUE (organization_id, user_id)` on `memberships` makes the second insert fail; the handler catches the violation and returns success (the user *is* a member — the desired end state holds). `accepted_at` is set once. This is idempotency via constraint rather than via lock, which is both simpler and correct under concurrency.

## Permissions

See [05](05-permissions.md#organization) and [05](05-permissions.md#members-and-invitations). Escalation rules in [05](05-permissions.md#escalation-rules).

## Audit logging

Every state change here writes an `audit_logs` row — this module is the one most likely to be the subject of "who did that, and when". Logged actions:

`org.created` · `org.updated` · `org.deleted` · `org.restored` · `org.ownership_transferred` · `member.invited` · `member.joined` · `member.removed` · `member.left` · `member.role_changed` · `member.suspended` · `member.unsuspended` · `invitation.revoked`

Each records actor, before/after, IP, and user agent. Append-only — the application role has no `UPDATE`/`DELETE` grant on the table ([03](03-database.md#audit-and-analytics)).

## Data export

`GET /organizations/:id/export` returns 202 and queues a job. The job writes a ZIP to R2 (JSON per entity + attached files), then emails a presigned link valid 24h.

Runs on the `export` queue with concurrency 1 — an export of a large org is memory-hungry and must not compete with itself. The link is presigned rather than public because the export contains the org's entire dataset; a leaked URL would be a full breach.

## Future improvements

| Improvement | Trigger |
|---|---|
| Teams / sub-groups within an org | Orgs above ~50 members |
| Custom roles | Enterprise demand; tables already exist |
| Domain capture (auto-join `@acme.com`) | Larger orgs; needs DNS verification |
| Bulk CSV member import | >20-person onboarding requests |
| Org-level SSO enforcement | With SAML |
| Guest accounts (single-project external) | Agency demand; today they use VIEWER |
| Invite links (shareable, capped) | Requested for conferences/hackathons |
