# 14 — Project Management

**Phase 3** · Complexity: **Medium** · Depends on: [11 Organizations](11-organizations.md) · Blocks: [15 Tasks](15-tasks.md)

## Goal

Give work a container with a boundary. A project groups tasks, owns a human-readable key (`NEX`), and — through `visibility` — is the mechanism by which an organization keeps some work private from its own members.

That last part is the reason this module is more than a folder. `visibility = 'private'` is a real access-control boundary that even the OWNER does not bypass ([05](05-permissions.md#tasks)), and it is what makes the product usable by agencies running client work alongside internal work.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Member | Create a project with a short key | Tasks get readable IDs like `NEX-142` |
| 2 | Admin | Make a project private | Sensitive work isn't org-visible |
| 3 | Lead | Manage my project's members | The right people have access |
| 4 | Member | See all projects I can access | I can find my work |
| 5 | Admin | Archive a completed project | It leaves active views without being destroyed |
| 6 | Admin | Delete a project | Mistakes are removable |
| 7 | Member | Set a project lead, dates, description | Context lives with the work |
| 8 | Member | See project progress at a glance | I know where we are |

## Acceptance criteria

### Creation
- **MUST** require `name`; derive `key` if absent.
- **MUST** enforce `key` unique per org among non-deleted projects, matching `^[A-Z][A-Z0-9]{1,9}$`.
- **MUST** auto-derive the key from the name (`"NexusFlow Core"` → `NEX`), deduplicating with a numeric suffix (`NEX2`).
- **MUST** default `visibility = 'org'` and `status = 'active'`.
- **MUST** add the creator to `project_members` as `lead` when `visibility = 'private'`. Otherwise a private project is created that its own creator cannot see.
- **MUST** enforce the plan's project limit.
- **MUST** initialise `task_counter = 0`.

### Visibility
- `visibility = 'org'` → every active member reads it at their org role.
- `visibility = 'private'` → only `project_members` rows, **including for OWNER and ADMIN**.
- **MUST** exclude private non-member projects from lists, search, analytics, activity, and counts.
- **MUST** return 404 (not 403) on direct access by a non-member ([04](04-api.md#the-404-vs-403-rule)).
- Changing `org` → `private` **MUST** snapshot current viewers into `project_members`. See [Edge cases](#edge-cases).
- Changing `private` → `org` **MUST** warn that all members gain access, and require confirmation.

### Members
- **MUST** support `lead` / `contributor` / `viewer` at project scope.
- Project role **MUST NOT** exceed the user's org role in effect — a project `lead` who is an org VIEWER is still read-only.
- **MUST** be manageable by OWNER, ADMIN, and the project lead.
- **MUST** reject adding a non-member of the org.

### Archive and delete
- Archive sets `archived_at`, hides from default lists, and **keeps tasks readable but not writable**.
- Archive **MUST** be reversible with no data loss.
- Delete is a soft delete cascading (logically) to tasks, restorable for 30 days.
- Delete **MUST** free the key immediately.
- **MUST** require typing the key to confirm.

### Progress
- **MUST** expose open/total task counts and completion percentage.
- **MUST** compute counts from indexed queries, not by loading tasks.

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `GET` | `/projects` | `project.read` | List accessible |
| `POST` | `/projects` | `project.create` | Create |
| `GET` | `/projects/:id` | `project.read` | Detail |
| `PATCH` | `/projects/:id` | `project.update` | Update |
| `DELETE` | `/projects/:id` | `project.delete` | Soft-delete |
| `POST` | `/projects/:id/restore` | `project.delete` | Restore |
| `POST` | `/projects/:id/archive` | `project.archive` | Archive |
| `POST` | `/projects/:id/unarchive` | `project.archive` | Unarchive |
| `GET` | `/projects/:id/members` | `project.read` | List |
| `POST` | `/projects/:id/members` | `project.members.manage` | Add |
| `PATCH` | `/projects/:id/members/:userId` | `project.members.manage` | Change role |
| `DELETE` | `/projects/:id/members/:userId` | `project.members.manage` | Remove |
| `GET` | `/projects/:id/stats` | `project.read` | Progress |

### `POST /projects`

```json
{
  "name": "NexusFlow Core",
  "key": "NEX",
  "description": "The main product.",
  "visibility": "org",
  "leadUserId": "018f…",
  "targetDate": "2026-12-31"
}
```

```http
HTTP/1.1 201 Created
{
  "data": {
    "id": "018f…", "key": "NEX", "name": "NexusFlow Core",
    "description": "The main product.",
    "status": "active", "visibility": "org",
    "lead": { "id": "018f…", "name": "Ada Lovelace", "avatarUrl": null },
    "startDate": null, "targetDate": "2026-12-31",
    "taskCount": 0, "openTaskCount": 0, "completionPercent": 0,
    "archivedAt": null, "createdAt": "2026-07-16T14:30:00.000Z"
  }
}
```

Key collision:

```http
HTTP/1.1 409 Conflict
{
  "code": "ALREADY_EXISTS",
  "title": "Project key in use",
  "detail": "The key NEX is already used by another project.",
  "meta": { "suggestion": "NEX2" }
}
```

`meta.suggestion` means the client can offer one-click resolution instead of making the user invent an alternative.

### `GET /projects`

```http
GET /api/v1/projects?status=active&includeArchived=false&sort=-updatedAt&limit=20
```

Archived projects are excluded by default. Explicit opt-in via `includeArchived=true` — the point of archiving is to get things out of the way, and a default that ignores that makes the feature useless.

## Database tables

`projects`, `project_members`. DDL in [03](03-database.md#projects-and-tasks).

`task_counter` on `projects` is worth explaining because it looks like denormalisation and is not. It is a **sequence**, incremented by the `assign_task_number` trigger under a row lock ([03](03-database.md#triggers)) to produce `NEX-142`. The alternatives:

- `SELECT max(number) + 1` — a race. Two concurrent inserts read the same max and collide on `tasks_project_number_uk`.
- A Postgres `SEQUENCE` per project — thousands of sequence objects, created and dropped with projects, and sequences are not transactional (a rollback burns the number, leaving gaps).
- The counter column — one row lock, gapless, transactional, and the lock is on the project row that the insert already touches.

Gaplessness matters: `NEX-1, NEX-2, NEX-4` prompts "what happened to NEX-3?" every time someone notices.

## Validation rules

| Field | Rule |
|---|---|
| `name` | 1–100 chars, trimmed |
| `key` | `^[A-Z][A-Z0-9]{1,9}$`, unique per org among non-deleted |
| `description` | ≤5000 chars, Markdown, sanitised on render |
| `visibility` | `org` \| `private` |
| `status` | `active` \| `paused` \| `completed` |
| `leadUserId` | Active member of the org; for private projects, also a project member |
| `startDate`, `targetDate` | ISO dates; `start ≤ target` (DB `CHECK`) |
| Project member `role` | `lead` \| `contributor` \| `viewer` |

Key derivation: uppercase the name, strip non-alphanumerics, take the first 3 chars; if taken, append `2`, `3`, … until free. `"Q4 Marketing Push"` → `Q4M`. Sensible defaults with an override beat making everyone invent a key.

## Error handling

| Condition | Status | Code |
|---|---|---|
| Key taken | 409 | `ALREADY_EXISTS` + suggestion |
| Invalid key format | 422 | `VALIDATION_FAILED` |
| Project limit | 402 | `PLAN_LIMIT_REACHED` |
| Private, not a member | 404 | `NOT_FOUND` |
| Lead is not an org member | 422 | `VALIDATION_FAILED` |
| Add non-org-member | 422 | `VALIDATION_FAILED` |
| Write to archived project | 409 | `STATE_CONFLICT` |
| `targetDate` before `startDate` | 422 | `VALIDATION_FAILED` |
| VIEWER creates | 403 | `FORBIDDEN` |

## UI flow

```mermaid
stateDiagram-v2
    [*] --> ProjectList
    ProjectList --> CreateModal: New project
    CreateModal --> ProjectDetail: created
    ProjectList --> ProjectDetail: click card
    ProjectList --> ProjectList: filter / toggle archived

    ProjectDetail --> Board
    ProjectDetail --> ListView
    ProjectDetail --> ProjectSettings

    ProjectSettings --> General
    ProjectSettings --> Members
    ProjectSettings --> Danger

    General --> VisibilityChange
    VisibilityChange --> ConfirmExposure: private → org
    ConfirmExposure --> General

    Danger --> ArchiveConfirm
    Danger --> DeleteConfirm
    DeleteConfirm --> TypeKey
    TypeKey --> ProjectList
```

### Project list

```
┌──────────────────────────────────────────────────────────┐
│  Projects                    [Archived ▾]  [+ New]       │
├──────────────────────────────────────────────────────────┤
│  ┌────────────────────┐  ┌────────────────────┐          │
│  │ NEX  🔓            │  │ CLI  🔒 Private    │          │
│  │ NexusFlow Core     │  │ Client Alpha       │          │
│  │ ████████░░░ 68%    │  │ ███░░░░░░░░ 24%    │          │
│  │ 23 open · 72 total │  │ 19 open · 25 total │          │
│  │ (AL)(GH)(AT) +3    │  │ (AL)(GH)           │          │
│  │ Due Dec 31         │  │ Due Aug 15  ⚠      │          │
│  └────────────────────┘  └────────────────────┘          │
└──────────────────────────────────────────────────────────┘
```

Screen notes:

- **Cards, not a table.** A project is a thing with a shape — progress, people, a deadline. A table row flattens all of that into columns nobody scans.
- **Lock icon on private projects**, with a tooltip listing who has access. Ambient awareness that a boundary exists.
- **Progress bar** from `completionPercent`. Colour-coded against `targetDate`: green on track, amber within 7 days, red overdue. Colour is never the only signal — the `⚠` and the date carry it too ([40](40-uiux.md#accessibility)).
- **Avatar stack**, max 4 + overflow count.

### Create modal

Name first, key auto-derived and shown as an editable chip so the user sees `NEX` appear as they type "NexusFlow" and can correct it. Visibility is a segmented control with a one-line explanation under each option — not a checkbox labelled "Private", which tells a first-time user nothing about what changes.

### Archived treatment

Archived projects render at 60% opacity with an "Archived" badge, tasks read-only, and an "Unarchive to edit" banner. Visibly present but inert — the state is legible without a legend.

## Edge cases

### Changing `org` → `private` on a project with existing tasks

The dangerous transition. Members who could see it a second ago now cannot, and any who were mid-edit lose access.

**Resolution:** snapshot before flipping. Everyone who *currently* has access — via org role — is written into `project_members` as `contributor` in the same transaction. Nobody loses access at the moment of the change; the lead then prunes the list deliberately.

The alternative (flip and let access evaporate) means the lead has to remember every person who was working on it, and anyone omitted is silently locked out of their own in-progress work. Snapshotting makes the change additive-then-subtractive, which is reviewable.

### Changing `private` → `org`

Every org member gains access at once. Irreversible in practice — you cannot un-see. The confirm dialog names the count ("This will give 14 members access to 25 tasks") and requires explicit confirmation. `project_members` rows are kept, so a revert restores the prior list exactly.

### Deleting a project with 500 tasks

Soft-delete the project row only. Tasks are **not** individually stamped — a cascade `UPDATE` of 500 rows in the request path is a long transaction holding locks on the hottest table.

Instead, task visibility is derived: the query joins `projects` and filters `projects.deleted_at IS NULL`. One extra join on an already-joined table, and delete stays O(1).

The 30-day purge job then hard-deletes tasks in batches, off the request path where a long transaction is fine.

### Project lead removed from the org

`lead_user_id` is `ON DELETE SET NULL`, but removal from an *org* is a `memberships` delete, not a `users` delete — so the FK does not fire. The membership-removal handler explicitly nulls `lead_user_id` on any project they led and notifies the org admins. A project pointing at a lead who is no longer in the org is a dangling reference that surfaces as a broken avatar and a confusing "assign to lead" action.

### Two projects want the same key after one is deleted

The partial unique index (`WHERE deleted_at IS NULL`) frees `NEX` on delete. A new `NEX` can be created immediately. A restore then collides — the restore endpoint returns 409 and requires a new key, exactly as with org slugs ([11](11-organizations.md#edge-cases)).

Consequence to be aware of: existing tasks in the restored project keep their old `NEX-*` display keys until the project's key changes, at which point they all re-render under the new key. Task *numbers* never change; only the prefix.

### Archived project with an active task assigned to someone

The task appears in "my tasks" with an "Archived" badge and is read-only. Hiding it entirely would make work vanish from someone's list with no explanation. Showing it as editable would contradict the archive.

### Org member removed while a project member

Cascade: removing the membership deletes their `project_members` rows in the same transaction. Otherwise a removed user retains a project-scope grant, and if they are ever re-invited they silently regain access to a private project nobody re-approved.

## Permissions

See [05](05-permissions.md#projects).

The one rule worth restating because it is counter-intuitive: **a private project is invisible to the OWNER unless they are a project member.** Not a bug. Owners can add themselves — which writes an `audit_logs` row that the project members can see. Access with a trace, rather than silent access. Silent owner access would make `private` a lie, and the agency segment would be right not to trust it.

## Future improvements

| Improvement | Trigger |
|---|---|
| Project templates | Repeated identical setup |
| Custom task statuses per project | Teams with non-standard workflows |
| Milestones | Requests for intra-project grouping |
| Cross-project dependencies | Post-v1; large scope ([00](00-overview.md#explicitly-out-of-scope-for-v1)) |
| Project-level custom fields | Enterprise |
| Duplicate project | Template-adjacent; cheaper to build |
| Project health from analytics | After [21](21-analytics.md) |
