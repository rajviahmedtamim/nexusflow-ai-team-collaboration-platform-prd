# 22 — Admin Panel

**Phase 8** · Complexity: **Medium** · Depends on: [11 Organizations](11-organizations.md) · Blocks: nothing

## Goal

Let *us* — the operators of NexusFlow — support customers and keep the platform healthy, without that capability becoming the biggest security hole in the product.

This is the only module that crosses the tenancy boundary. Everything else in this document is built to make cross-tenant access impossible; this module deliberately punches a hole in it. **The entire design is about making that hole small, loud, and accountable.**

Read [The threat model](#the-threat-model) before implementing anything here.

## Scope

**This is an internal staff tool.** It is not "org admin" — that is [11](11-organizations.md), where an org OWNER manages their own organization. This panel is for NexusFlow employees supporting customers.

Different users, different auth, different domain, different threat model.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Support | Find an org by name, slug, or member email | I can help someone who wrote in |
| 2 | Support | See an org's plan, usage, and status | I can answer "why can't I invite anyone?" |
| 3 | Support | See a user's orgs and last activity | I can diagnose "I can't log in" |
| 4 | Support | Resend a verification email | I unblock the most common ticket |
| 5 | Ops | Suspend an org for abuse | I stop harm quickly |
| 6 | Ops | See platform health | I know if we're up |
| 7 | Ops | Retry or drain a failed queue | I fix stuck jobs |
| 8 | Compliance | Execute a GDPR erasure | We meet our legal obligation |
| 9 | Anyone | Know every staff action is logged | The tool can't be abused quietly |

## The threat model

The admin panel is the highest-value target in the system. It reaches every tenant's data. If it is compromised, everything is.

| Threat | Control |
|---|---|
| Stolen staff credential | Mandatory MFA. No exceptions, no "temporarily disabled". |
| Compromised staff session | 30-minute idle timeout. Re-auth for any destructive action. |
| Malicious insider | Every action logged to an append-only store the actor cannot edit. Alerts on unusual volume. |
| Curiosity ("let's read that startup's tasks") | **No content access at all.** See [What admins cannot do](#what-admins-cannot-do). |
| Panel exposed to the internet | Separate subdomain, IP-allowlisted at Cloudflare, not linked from the product. |
| Privilege creep | Two roles only, quarterly access review. |
| Accidental cross-tenant write | The panel is read-mostly; every write is explicit, confirmed, and logged. |

### What admins cannot do

This list is the module's most important design decision, and it is a **product** decision more than a technical one.

| Cannot | Why |
|---|---|
| Read task titles, descriptions, or comments | Customer content. Support does not need it; "your task NEX-142 has status X" is enough to debug. |
| Read AI conversations | Private even from the org's own owner ([05](05-permissions.md#ai)). Staff have strictly less right. |
| Download customer files | Same. Metadata (name, size, scan status) suffices for support. |
| Log in as a user (impersonation) | See below. |
| Change a user's password | Account takeover with extra steps. Trigger a reset to the user's own mailbox instead. |
| Read message bodies of any kind | Blanket rule. If it is something a customer wrote, staff do not read it. |

**No impersonation in v1.** It is the single most requested support feature and it is a loaded gun: it produces actions in the audit log attributed to the *customer*, meaning the log can no longer distinguish what the customer did from what we did. That destroys the evidentiary value of the entire audit trail.

If it is added later ([future improvements](#future-improvements)), it needs: explicit customer consent per session, a hard time limit, a persistent banner in the impersonated session, and every action dual-attributed (`actor_user_id` = customer, `impersonator_id` = staff). That is a real project, not a checkbox.

The read restrictions are worth defending. Support engineers will ask for content access, and every ticket will feel like the exception. But the moment staff can read customer tasks, "can NexusFlow employees read our work?" has an answer no agency wants to hear — and that segment is a target user ([00](00-overview.md#target-users)).

## Roles

Two. Not a matrix.

| Role | Can | Cannot |
|---|---|---|
| `SUPPORT` | Read org/user metadata, resend verification, unlock accounts, view queue health | Suspend, delete, refund, erase |
| `PLATFORM_ADMIN` | Everything support can, plus suspend, GDPR erasure, queue management, feature flags | Read customer content (nobody can) |

Two roles because a finer-grained matrix for a five-person staff is unmanaged complexity — it will not be maintained, and an unmaintained permission model defaults to everyone having everything.

Staff accounts are **separate from customer accounts**, in a distinct table, with mandatory MFA. A NexusFlow employee who also uses the product has two accounts. Sharing one would mean a compromised customer session grants staff powers.

## Acceptance criteria

### Access
- **MUST** be served on `admin.nexusflow.app`, separate from the product.
- **MUST** be IP-allowlisted at Cloudflare (office + VPN).
- **MUST** require MFA — no bypass, no grace period.
- **MUST** time out after 30 minutes idle.
- **MUST** require re-auth for destructive actions.
- **MUST NOT** be linked from the product or appear in any sitemap.

### Auditing
- **MUST** log every action — including reads — to `admin_audit_logs`.
- **MUST** be append-only; the panel's DB role has no `UPDATE`/`DELETE`.
- **MUST** record actor, action, target, reason, IP, user agent, timestamp.
- **MUST** require a free-text **reason** for every destructive action.
- **MUST** alert on >50 reads by one admin in an hour.

### Data access
- **MUST** use the `nexusflow_admin` role (`BYPASSRLS`) — one of the few sanctioned bypasses ([ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security)).
- **MUST** query only whitelisted columns. See [Column allowlisting](#column-allowlisting).
- **MUST NOT** expose any content column, ever.

### Operations
- **MUST** show queue depth, failure rate, DLQ size.
- **MUST** allow retrying and draining DLQ jobs.
- **MUST** show DB and Redis health.
- **MUST** allow suspending an org (blocks all access, preserves data).

## Column allowlisting

`BYPASSRLS` means the only thing preventing a staff member from reading every customer task is application code. That is not a boundary to leave to discipline.

Every admin query goes through a repository with an **explicit column allowlist**:

```ts
const ORG_ADMIN_COLUMNS = [
  'id', 'name', 'slug', 'plan', 'created_at', 'deleted_at', 'owner_user_id',
] as const;   // 'settings' is absent — it may contain customer configuration

const TASK_ADMIN_COLUMNS = [
  'id', 'organization_id', 'project_id', 'number', 'status',
  'created_at', 'completed_at',
] as const;   // 'title' and 'description' are absent. Deliberately.
```

`SELECT *` is banned in this module, enforced by lint rule. The allowlist is the control; a wildcard silently defeats it the day someone adds a column.

The panel can therefore say "org has 84 open tasks, 3 overdue, oldest created 6 weeks ago" — everything support needs to diagnose — without ever reading what any of them say.

## API endpoints

Separate app (`apps/admin-api`), separate auth. Never mounted on the customer API — a routing mistake there would expose admin endpoints to customer tokens.

| Method | Path | Role | Purpose |
|---|---|---|---|
| `POST` | `/admin/auth/login` | — | Staff login (MFA required) |
| `GET` | `/admin/orgs` | SUPPORT | Search orgs |
| `GET` | `/admin/orgs/:id` | SUPPORT | Metadata + usage |
| `POST` | `/admin/orgs/:id/suspend` | PLATFORM_ADMIN | Suspend (reason required) |
| `POST` | `/admin/orgs/:id/unsuspend` | PLATFORM_ADMIN | Restore |
| `GET` | `/admin/users` | SUPPORT | Search users |
| `GET` | `/admin/users/:id` | SUPPORT | Orgs, last login, status |
| `POST` | `/admin/users/:id/resend-verification` | SUPPORT | Resend |
| `POST` | `/admin/users/:id/unlock` | SUPPORT | Clear rate-limit lockout |
| `POST` | `/admin/users/:id/erase` | PLATFORM_ADMIN | GDPR erasure (reason required) |
| `GET` | `/admin/health` | SUPPORT | Platform health |
| `GET` | `/admin/queues` | SUPPORT | Queue stats |
| `POST` | `/admin/queues/:name/retry` | PLATFORM_ADMIN | Retry DLQ |
| `POST` | `/admin/queues/:name/drain` | PLATFORM_ADMIN | Drain DLQ (reason required) |
| `GET` | `/admin/audit` | PLATFORM_ADMIN | Staff audit log |
| `GET` | `/admin/flags` | SUPPORT | Feature flags |
| `PUT` | `/admin/flags/:key` | PLATFORM_ADMIN | Set flag |

### `GET /admin/orgs/:id`

```json
{
  "data": {
    "id": "018f…", "name": "Acme Inc", "slug": "acme",
    "plan": "pro", "status": "active",
    "createdAt": "2026-01-15T09:00:00.000Z",
    "owner": { "id": "018f…", "name": "Ada Lovelace", "email": "ada@acme.com" },
    "usage": {
      "members": 9, "projects": 4,
      "tasks": { "total": 312, "open": 84 },
      "storageBytes": 2147483648,
      "aiCostMicrosThisMonth": 1840000
    },
    "subscription": {
      "status": "active", "seats": 9,
      "currentPeriodEnd": "2026-08-15T09:00:00.000Z",
      "stripeCustomerId": "cus_…"
    },
    "health": { "lastActivityAt": "2026-07-16T13:45:00.000Z", "activeUsers7d": 6 }
  }
}
```

Counts, sizes, and dates. **No titles, no descriptions, no file names, no comment bodies.** Everything support needs to answer "why can't they invite anyone?" (seats full) or "why is their bill high?" (AI usage) with nothing they do not.

### `POST /admin/orgs/:id/suspend`

```json
{ "reason": "Abuse report #482 — phishing content in public project links.", "notifyOwner": true }
```

`reason` is **required, minimum 20 characters**, and stored in the audit log. Requiring prose forces a moment of thought before an irreversible-feeling action, and produces a record that means something six months later when someone asks why.

A 20-character minimum specifically prevents "test", "asdf", and "n/a".

## Database tables

```sql
CREATE TABLE admin_users (
  id                   uuid PRIMARY KEY,
  email                citext NOT NULL UNIQUE,
  name                 text NOT NULL,
  password_hash        text NOT NULL,
  role                 text NOT NULL CHECK (role IN ('support','platform_admin')),
  mfa_secret_encrypted text NOT NULL,          -- NOT NULL: MFA is mandatory
  mfa_enabled_at       timestamptz NOT NULL,   -- NOT NULL: no un-enrolled staff
  last_login_at        timestamptz,
  disabled_at          timestamptz,
  created_at           timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE admin_audit_logs (
  id             uuid PRIMARY KEY,
  admin_user_id  uuid NOT NULL REFERENCES admin_users(id) ON DELETE RESTRICT,
  action         text NOT NULL,
  target_type    text,
  target_id      uuid,
  reason         text,
  metadata       jsonb NOT NULL DEFAULT '{}',
  ip             inet NOT NULL,
  user_agent     text,
  created_at     timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX admin_audit_admin_idx  ON admin_audit_logs (admin_user_id, created_at DESC);
CREATE INDEX admin_audit_target_idx ON admin_audit_logs (target_type, target_id, created_at DESC);
CREATE INDEX admin_audit_action_idx ON admin_audit_logs (action, created_at DESC);

CREATE TABLE feature_flags (
  key             text PRIMARY KEY,
  enabled         boolean NOT NULL DEFAULT false,
  organization_ids uuid[] NOT NULL DEFAULT '{}',   -- empty = global
  description     text NOT NULL,
  updated_by      uuid REFERENCES admin_users(id),
  updated_at      timestamptz NOT NULL DEFAULT now()
);

ALTER TABLE organizations
  ADD COLUMN suspended_at     timestamptz,
  ADD COLUMN suspended_reason text;
```

Three deliberate details:

**`mfa_secret_encrypted` and `mfa_enabled_at` are `NOT NULL`.** A staff account without MFA cannot exist — not by policy, by schema. Policies get exceptions during incidents; `NOT NULL` does not.

**`admin_user_id` is `ON DELETE RESTRICT`.** A departing employee's account is disabled, never deleted, because deleting it would orphan their audit trail. The log outlives the employment.

**`admin_audit_logs` has no `organization_id`** and therefore no RLS. It is a platform table, not a tenant table — the whole point is that it spans tenants.

## Validation rules

| Field | Rule |
|---|---|
| `reason` | 20–500 chars, required on every destructive action |
| `email` (search) | Valid format or a prefix ≥3 chars |
| `q` (org search) | ≥2 chars |
| `flagKey` | `^[a-z][a-z0-9_]{2,63}$` |
| `organizationIds` (flag) | ≤100 valid UUIDs |

## Error handling

| Condition | Status | Code |
|---|---|---|
| IP not allowlisted | 403 | — (Cloudflare, before the app) |
| No MFA on the account | 403 | `MFA_REQUIRED` — cannot proceed, must enrol |
| Session idle >30m | 401 | `TOKEN_EXPIRED` |
| SUPPORT attempts a PLATFORM_ADMIN action | 403 | `FORBIDDEN` |
| Missing/short reason | 422 | `VALIDATION_FAILED` |
| Suspend an already-suspended org | 409 | `STATE_CONFLICT` |
| Erase a user who owns orgs | 409 | `STATE_CONFLICT` |
| Target not found | 404 | `NOT_FOUND` |

Note the 404: even for staff, a nonexistent org is a 404, not a 500 or an empty 200. Consistency with [04](04-api.md) — and the panel is not exempt from good error design just because its users are employees.

## UI flow

```mermaid
stateDiagram-v2
    [*] --> Login
    Login --> MFA
    MFA --> Home
    Home --> OrgSearch
    Home --> UserSearch
    Home --> Health
    Home --> Queues
    Home --> AuditLog: platform_admin

    OrgSearch --> OrgDetail
    OrgDetail --> SuspendModal: platform_admin
    SuspendModal --> ReasonRequired
    ReasonRequired --> Reauth
    Reauth --> OrgDetail: suspended

    UserSearch --> UserDetail
    UserDetail --> ResendVerify
    UserDetail --> EraseModal: platform_admin
    EraseModal --> ReasonRequired

    Queues --> DLQ
    DLQ --> RetryConfirm
    DLQ --> DrainConfirm
```

### Org detail

```
┌───────────────────────────────────────────────────────────┐
│  ← Orgs        Acme Inc  (acme)              [Suspend]    │
├───────────────────────────────────────────────────────────┤
│  Plan      Pro · 9 seats · renews Aug 15                  │
│  Owner     Ada Lovelace <ada@acme.com>                    │
│  Created   Jan 15, 2026 (6 months ago)                    │
│  Status    ● Active · last activity 15m ago               │
├───────────────────────────────────────────────────────────┤
│  Usage                                                    │
│    Members     9 / 25                                     │
│    Projects    4                                          │
│    Tasks       312 total · 84 open                        │
│    Storage     2.0 GB / 50 GB                             │
│    AI          $1.84 / $25.00 this month                  │
├───────────────────────────────────────────────────────────┤
│  ⓘ Task and file contents are not accessible from this    │
│    panel. See the support runbook for what you can share. │
├───────────────────────────────────────────────────────────┤
│  Recent staff actions on this org                         │
│    Jul 02  sam@nexusflow  resent verification (ada@…)     │
└───────────────────────────────────────────────────────────┘
```

Design notes:

- **Visually distinct from the product.** Different colour, an "INTERNAL" badge in the header. A staff member should never be momentarily unsure which app they are in — that confusion is how a support action gets taken against the wrong org.
- **The content notice is permanent**, not a tooltip. It sets expectations before someone goes looking, and answers "where are the tasks?" without a support ticket to the support team.
- **Staff actions on this org are shown inline.** Transparency starts with the panel showing its own history — an admin considering something questionable sees that the last person's action is right there.
- **Destructive buttons are red, confirmed, reason-gated, and re-auth-gated.** Four steps. Slow on purpose.

## Edge cases

### Suspending an org with active users

Sessions are not killed — the tenant guard starts returning 403 `ORG_SUSPENDED` on the next request. Users see a full-page explanation with a support link, not a 404 or a crash.

Not a 404: the org exists, they know it exists, and pretending otherwise turns a resolvable billing or abuse issue into a mystery ([04](04-api.md#the-404-vs-403-rule) — existence is already known).

### GDPR erasure of a user who owns an org

Blocked, 409. Ownership must transfer first ([12](12-profile.md#account-deletion)). If the user is unreachable and legally requires erasure, the org owner is a business relationship that needs resolving before the personal one — a conversation, not a button.

### Two admins suspend the same org simultaneously

Second gets 409 `STATE_CONFLICT` — `suspended_at` is already set. Both actions are in the audit log; only one took effect.

### Admin searches for their own org

They see it, like any other. Their staff account is separate from their customer account ([Roles](#roles)), so there is no self-elevation path: the staff account has no membership anywhere, and the customer account has no admin powers.

### Draining a DLQ with 5,000 jobs

Requires a reason and a typed confirmation of the count. Draining is destructive — the jobs are gone. The confirm dialog states exactly what is lost ("5,000 email jobs will be permanently discarded").

### Admin account compromised

Every action is in `admin_audit_logs`, which the panel's role cannot modify. Disable the account (`disabled_at`), review the log, notify affected orgs.

This is why the log is append-only at the **grant** level rather than by convention: an attacker with the panel's database credentials still cannot erase their tracks.

### Read-volume alert fires

>50 org reads in an hour by one admin pages the on-call. Usually a busy support day; occasionally not. The alert is deliberately noisy-but-cheap — a false positive costs a Slack message, and a false negative costs a breach nobody noticed.

## Permissions

Entirely separate from the customer permission model ([05](05-permissions.md)). Staff roles are `SUPPORT` and `PLATFORM_ADMIN`; org roles do not exist here and staff accounts hold no memberships.

## Future improvements

| Improvement | Trigger |
|---|---|
| Consented, time-boxed, dual-attributed impersonation | Support pain — with the full design named in [What admins cannot do](#what-admins-cannot-do), not a shortcut |
| Refunds / credits from the panel | Currently done in Stripe directly |
| Bulk org operations | Scale |
| Runbook automation ("diagnose this org") | Repeated manual sequences |
| SIEM export of `admin_audit_logs` | Compliance |
| Break-glass access with dual approval | If content access is ever genuinely required — two people, time-boxed, customer notified |
| SSO for staff accounts | Team growth |
