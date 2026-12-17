# 15 — Task Management

**Phase 4** · Complexity: **High** · Depends on: [14 Projects](14-projects.md) · Blocks: [16](16-files.md), [17](17-ai-assistant.md), [18](18-realtime.md), [19](19-notifications.md), [20](20-search.md), [21](21-analytics.md)

The hub of the product. More modules depend on this one than on any other ([02](02-architecture.md#module-dependency-graph)), and `tasks` is the highest-traffic table in the system. Decisions here are expensive to revisit.

## Goal

Capture a unit of work, move it through a workflow, and let people talk about it — fast enough that capture never feels like overhead.

Two things make this harder than "CRUD with a status column": **concurrent editing** (two people changing the same task) and **concurrent reordering** (two people dragging on the same board). Both are solved below rather than left to chance.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Member | Create a task with a title in one keystroke | Capture doesn't interrupt thinking |
| 2 | Member | Assign, prioritise, set a due date | The team knows what matters |
| 3 | Member | Drag a task across a board | Status reflects reality |
| 4 | Member | Comment and `@mention` | Discussion lives with the work |
| 5 | Member | Break a task into subtasks | Big things are tractable |
| 6 | Member | Label tasks | I can slice the backlog |
| 7 | Member | Filter and sort | I find things |
| 8 | Member | See who changed what | I have context |
| 9 | Member | Attach files | Evidence lives with the task |
| 10 | Member | Bulk-edit | I'm not clicking 40 times |
| 11 | Anyone | Not silently overwrite a colleague's edit | Work isn't lost |

## Acceptance criteria

### Creation
- **MUST** require only `title` and `projectId`.
- **MUST** assign `number` via the trigger — gapless, per project, race-free ([03](03-database.md#triggers)).
- **MUST** default `status = 'backlog'`, `priority = 'none'`, reporter = actor.
- **MUST** compute `position` as last-in-column.
- **MUST** emit `task.created` after commit ([02](02-architecture.md#write-with-realtime-fan-out)).
- **MUST** enqueue an embedding job ([17](17-ai-assistant.md)).
- **MUST** enforce the plan's task limit.
- **MUST** reject creation in an archived or deleted project (409).

### Update
- **MUST** support partial update.
- **MUST** use optimistic concurrency via `If-Match` / ETag. See [Concurrent editing](#concurrent-editing).
- **MUST** set `completed_at` when `status → 'done'` and null it on any move away — DB `CHECK` enforces the pair ([03](03-database.md#projects-and-tasks)).
- **MUST** write an `audit_logs` row with before/after for every field change.
- **MUST** emit `task.updated` with the changed field list.
- **MUST** re-enqueue embedding when `title` or `description` changes — and only then.

### Reordering
- **MUST** use fractional indexing — **one row written per move** ([Reordering](#reordering)).
- **MUST** support cross-column drags (reorder + status change atomically).
- **MUST** converge without a lock under concurrent drags.

### Comments
- **MUST** support Markdown, sanitised on render.
- **MUST** parse `@mentions` into `comments.mentions` and notify.
- **MUST** support one level of threading. Not arbitrary depth — see [Edge cases](#edge-cases).
- **MUST** allow editing own comments, stamping `edited_at`.
- **MUST** allow admins to delete any comment, authors to delete their own; never to edit another's ([05](05-permissions.md#comments)).

### Subtasks
- **MUST** support exactly one level. A subtask cannot have subtasks.
- **MUST** reject cycles (DB `CHECK` blocks self-parent; the service blocks longer cycles).
- **MUST** show parent progress ("3 of 5 done").
- Completing a parent **MUST NOT** auto-complete subtasks — see [Edge cases](#edge-cases).

### Bulk
- **MUST** support bulk status, assignee, priority, label, and delete for ≤100 ids.
- **MUST** be transactional per batch and report per-id failures without failing the batch.

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `GET` | `/tasks` | `task.read` | List, filtered |
| `POST` | `/tasks` | `task.create` | Create |
| `GET` | `/tasks/:id` | `task.read` | Detail |
| `PATCH` | `/tasks/:id` | `task.update` | Update (needs `If-Match`) |
| `DELETE` | `/tasks/:id` | `task.delete` | Soft-delete |
| `POST` | `/tasks/:id/restore` | `task.delete` | Restore |
| `POST` | `/tasks/:id/move` | `task.reorder` | Reposition / change status |
| `POST` | `/tasks/bulk` | `task.update` | Bulk edit |
| `GET` | `/tasks/:id/comments` | `comment.read` | List |
| `POST` | `/tasks/:id/comments` | `comment.create` | Create |
| `PATCH` | `/comments/:id` | `comment.update` | Edit own |
| `DELETE` | `/comments/:id` | `comment.delete` | Delete |
| `GET` | `/tasks/:id/activity` | `task.read` | Audit trail |
| `GET` | `/tasks/:id/subtasks` | `task.read` | List children |
| `GET` | `/labels` | `task.read` | List |
| `POST` | `/labels` | `task.update` | Create |
| `PATCH` | `/labels/:id` | `task.update` | Update |
| `DELETE` | `/labels/:id` | `task.update` | Delete |

### `GET /tasks`

```http
GET /api/v1/tasks
  ?projectId=018f…
  &status=todo,in_progress
  &assigneeId=018f…
  &priority=high,urgent
  &labelId=018f…
  &dueAt.lt=2026-08-01T00:00:00Z
  &q=login
  &sort=-priority,dueAt
  &expand=assignee,labels
  &limit=50
```

`expand` and `sort` are whitelisted per [04](04-api.md#filtering-sorting-expansion). `expand=assignee` uses a batched DataLoader — 50 tasks with 12 distinct assignees is **one** extra query, not 50.

### `PATCH /tasks/:id`

```http
PATCH /api/v1/tasks/018f…
If-Match: "W/aG7x2k9"
{ "status": "in_review", "assigneeId": "018f…" }
```

```http
HTTP/1.1 200 OK
ETag: "W/bH8y3l0"
{ "data": { … } }
```

Conflict:

```http
HTTP/1.1 409 Conflict
{
  "code": "STATE_CONFLICT",
  "title": "Task was modified",
  "detail": "Grace Hopper changed this task while you were editing.",
  "meta": {
    "currentVersion": "W/cI9z4m1",
    "conflictingFields": ["status"],
    "theirs": { "status": "done" },
    "yours":  { "status": "in_review" },
    "modifiedBy": { "id": "018f…", "name": "Grace Hopper" },
    "modifiedAt": "2026-07-16T14:29:58.000Z"
  }
}
```

The `meta` block is what lets the UI render a real merge prompt — "Grace set this to Done; you set it to In Review. Keep yours / take theirs" — instead of "something went wrong, please refresh", which discards the user's work and teaches them to distrust the app.

### `POST /tasks/:id/move`

```json
{ "status": "in_progress", "beforeId": "018f…", "afterId": "018f…" }
```

Neighbours, not an index. The client says "put it between these two"; the server computes a position between theirs. The client never computes positions — see [Reordering](#reordering).

## Database tables

`tasks`, `comments`, `labels`, `task_labels`. DDL in [03](03-database.md#projects-and-tasks).

The indexes that matter, and what each serves:

| Index | Query |
|---|---|
| `tasks_project_status_position_idx` | The board. `WHERE project_id=? AND status=? ORDER BY position` — index-only, no sort. |
| `tasks_org_assignee_idx` | "My tasks" ([13](13-dashboard.md)) |
| `tasks_org_due_idx` (partial) | Overdue digest; excludes done/cancelled so the index stays small |
| `tasks_search_idx` (GIN) | Full-text ([20](20-search.md)) |
| `tasks_project_number_uk` | `NEX-142` lookup |

## Concurrent editing

Two people open `NEX-142`. Ada sets status to `in_review`; Grace, three seconds later, sets it to `done`. Last-write-wins silently discards Ada's change and she never learns.

The fix is **optimistic concurrency with ETags**:

1. `GET /tasks/:id` returns `ETag: "W/aG7x2k9"` — a hash of `(id, updated_at)`.
2. `PATCH` **must** send `If-Match`. Absent → 428 `Precondition Required`.
3. The `UPDATE` includes the guard:
   ```sql
   UPDATE tasks SET status = $1, updated_at = now()
   WHERE id = $2 AND updated_at = $3
   RETURNING *;
   ```
4. Zero rows updated → someone else got there first → 409 with the diff.

Why the guard is in the `WHERE` clause and not a prior `SELECT`: a read-then-compare-then-write is a **time-of-check-to-time-of-use race**. Between the check and the write, another transaction commits. Putting `updated_at = $3` in the `UPDATE` makes check and write a single atomic statement — the row is either still what you read, or you get zero rows. There is no window.

Why optimistic rather than pessimistic locking: conflicts are rare (two people editing the same task within seconds is unusual), and a lock would make the common case pay for the rare one — plus row locks held across a user's think-time is how you get a stalled application.

The **weak** ETag (`W/`) is correct here: it asserts semantic equivalence, not byte-identical representation. Two responses may differ in expanded fields while representing the same task version.

## Reordering

A board drag is the highest-frequency write in the product and the easiest to get quadratically wrong.

**The naive approach** — integer `position`, renumber on move:

```sql
UPDATE tasks SET position = position + 1
WHERE project_id = $1 AND status = $2 AND position >= $3;   -- writes N rows
```

Dragging to the top of a 200-task column writes 200 rows, holds 200 row locks, emits 200 realtime events, and two simultaneous drags deadlock.

**Fractional indexing** — `position` is a lexicographically-ordered string ([03](03-database.md#projects-and-tasks)):

```
a0        a0V       a1        a2
 └─ insert between a0 and a1 → "a0V"  (one row written)
```

Move = generate a key strictly between the two neighbours' keys. **One row.** No renumbering, no lock convoy, and two concurrent drags to different places never touch the same row.

Concurrent drags to the *same* place produce identical keys. Ties break by `id` (UUIDv7, so deterministic and stable) — both clients converge on the same order, which is the property that matters. Nobody's card jumps.

Keys grow ~1 char per repeated insert at the same point. A rebalancing job normalises a column once any key exceeds 50 chars — in practice, months of heavy use.

This is the same technique Figma and Linear use, for the same reason.

## Validation rules

| Field | Rule |
|---|---|
| `title` | 1–200 chars, trimmed, no control chars |
| `description` | ≤50,000 chars, Markdown, sanitised on render |
| `status` | One of the six; transitions unrestricted (see below) |
| `priority` | One of the five |
| `assigneeId` | Active org member; project member if private |
| `dueAt` | ISO 8601. Past dates **allowed** — see [Edge cases](#edge-cases) |
| `estimateHours` | 0–9999.99, 2dp |
| `parentTaskId` | Same project; target has no parent; not self |
| `labelIds` | ≤10 per task, all same org |
| `body` (comment) | 1–10,000 chars |

**Status transitions are unrestricted.** Any status to any status. A workflow state machine (`todo → in_progress → in_review → done`, no skipping) sounds disciplined and is a trap: real work goes `in_review → in_progress` (rejected), `done → todo` (regression), `backlog → done` (already fixed). Every constraint we could add is a case someone legitimately needs, and they will work around it by deleting and recreating the task — losing the history the constraint was meant to protect.

`audit_logs` records every transition, so the *history* is enforced even though the *transition* is not.

## Error handling

| Condition | Status | Code |
|---|---|---|
| Missing `If-Match` | 428 | `PRECONDITION_REQUIRED` |
| Stale `If-Match` | 409 | `STATE_CONFLICT` + diff |
| Task not found / other tenant | 404 | `NOT_FOUND` |
| Private project, not a member | 404 | `NOT_FOUND` |
| VIEWER writes | 403 | `FORBIDDEN` |
| MEMBER deletes another's started task | 403 | `FORBIDDEN` |
| Archived project | 409 | `STATE_CONFLICT` |
| Assignee not a member | 422 | `VALIDATION_FAILED` |
| Subtask depth > 1 | 422 | `VALIDATION_FAILED` |
| Parent cycle | 422 | `VALIDATION_FAILED` |
| Task limit | 402 | `PLAN_LIMIT_REACHED` |
| Bulk > 100 | 422 | `VALIDATION_FAILED` |
| Move with bad neighbours | 422 | `VALIDATION_FAILED` |

## UI flow

```mermaid
stateDiagram-v2
    [*] --> Board
    Board --> ListView: toggle
    ListView --> Board: toggle

    Board --> QuickCreate: press C
    QuickCreate --> Board: enter (optimistic)

    Board --> TaskDetail: click card
    ListView --> TaskDetail: click row
    TaskDetail --> Board: esc

    Board --> Dragging: mousedown
    Dragging --> Board: drop (optimistic)
    Dragging --> Board: revert on 409

    TaskDetail --> Editing
    Editing --> ConflictDialog: 409
    ConflictDialog --> TaskDetail: keep mine / take theirs
    Editing --> TaskDetail: saved

    TaskDetail --> CommentBox
    CommentBox --> MentionPicker: type @
    MentionPicker --> CommentBox: select

    ListView --> BulkBar: select rows
    BulkBar --> ListView: applied
```

### Board

```
┌───────────────────────────────────────────────────────────────┐
│ NEX  NexusFlow Core        [Board|List]  [Filter▾]  [+ Task]  │
├──────────┬──────────┬──────────┬──────────┬──────────┬────────┤
│ Backlog  │ To Do    │ Progress │ Review   │ Done     │        │
│   12     │    8     │    3     │    2     │   47     │        │
├──────────┼──────────┼──────────┼──────────┼──────────┤        │
│┌────────┐│┌────────┐│┌────────┐│┌────────┐│┌────────┐│        │
││NEX-151 │││NEX-142 │││NEX-139 │││NEX-138 │││NEX-133 ││        │
││Update  │││Fix     │││Add rate│││Refactor│││Bump    ││        │
││docs    │││login   │││limiting│││guards  │││deps    ││        │
││        │││⚠ Jul 17│││        │││        │││        ││        │
││ Low    │││ High   │││ Med    │││ Med    │││ Low    ││        │
││   (AL) │││   (GH) │││   (AT) │││   (AL) │││   (GH) ││        │
│└────────┘│└────────┘│└────────┘│└────────┘│└────────┘│        │
│┌────────┐│┌────────┐│          │          │          │        │
││NEX-150 │││NEX-147 ││          │          │          │        │
│└────────┘│└────────┘│          │          │          │        │
│ + Add    │ + Add    │ + Add    │ + Add    │          │        │
└──────────┴──────────┴──────────┴──────────┴──────────┴────────┘
```

Notes:

- **Optimistic drag.** The card moves instantly; the request follows. On failure it animates back with a toast. Waiting 200ms for a server round trip before the card moves makes the board feel broken — drag is a direct-manipulation gesture and must respond at input latency.
- **Virtualised columns.** `@tanstack/react-virtual` past 50 cards. A 500-card column renders ~15 DOM nodes.
- **Keyboard-accessible drag.** `Space` to lift, arrows to move, `Space` to drop, `Esc` to cancel, with live-region announcements. Drag-and-drop is the most common accessibility failure in this class of product and it is not optional ([40](40-uiux.md#accessibility)).
- **WIP counts** per column header.
- **Done column** collapses to a count past 20 cards. Nobody scrolls a done column.

### Task detail

Slide-over panel, not a route change. Preserves board context, `Esc` closes, deep-linkable via `?task=NEX-142`. Full-screen on mobile.

- Title inline-editable on click.
- Description Markdown with a preview toggle.
- Right rail: status, assignee, priority, due date, labels, estimate.
- Below: subtasks with progress, attachments, comments, activity.
- Activity and comments interleave chronologically in one feed — separate tabs force people to reconstruct the timeline in their head.

### Quick create

`C` from anywhere. One input, `Enter` creates. Everything else is optional and set later. The whole design is one keystroke to capture, because capture friction is why tasks end up in a notes app instead.

## Edge cases

### Two people drag the same card simultaneously

Both compute a position between the same neighbours → identical keys → ties break by `id`. Both clients receive both events and converge on the same order. No lock, no conflict, no jumping card. This is the property fractional indexing buys.

### Due date in the past

**Allowed.** A validator rejecting past dates is wrong: people log work that was due last week, and import historical data. The UI shows it in red and counts it overdue — which is the information the user wanted. Blocking it just makes them type tomorrow's date and lie.

### Completing a parent with open subtasks

Allowed, with a warning. Do **not** auto-complete subtasks and do **not** block.

Auto-completing marks work done that isn't — analytics then report completions that never happened. Blocking is wrong because "close enough, the rest are noise" is a real and reasonable state. So: warn, let the human decide, and record the decision in the audit log.

### Deleting a parent with subtasks

Subtasks are **orphaned, not deleted** — `parent_task_id` is set to `NULL` and they surface in the backlog with a toast: "3 subtasks moved to the backlog."

Cascading the delete would destroy work that a person deliberately created and that may be independently valuable. Deleting the container should not delete the contents when the contents are first-class objects. (Contrast [14](14-projects.md): deleting a project *does* logically remove its tasks — because a task without a project has nowhere to live, whereas a subtask without a parent is just a task.)

### Comment thread depth

One level. Reply-to-reply flattens onto the parent thread with an "@Ada" prefix.

Arbitrary nesting produces the Reddit failure mode: a 12-deep thread indented off the right edge, unreadable on mobile, where nobody can find the reply that matters. One level captures "I'm responding to that specific point" — which is all threading needs to do in a task tracker.

### `@mention` of a non-member

The picker only lists org members. A hand-typed `@grace` for a non-member renders as plain text, notifies nobody, and shows an inline hint: "grace isn't in this organization. Invite them?" — with a link. The mistake becomes a path to the thing they wanted.

### Task moved to a project in another org

Impossible. RLS blocks it; the service validates the target project is same-org. Cross-org moves would need a copy-and-delete with new IDs and numbers — deliberately not supported ([00](00-overview.md#explicitly-out-of-scope-for-v1)).

### Bulk edit where 3 of 50 fail

Per-item results, HTTP 207-style within a 200:

```json
{
  "data": {
    "succeeded": 47,
    "failed": [
      { "id": "018f…", "code": "FORBIDDEN", "message": "You can't delete a started task you didn't report." }
    ]
  }
}
```

All-or-nothing on a bulk edit means one permission failure discards 47 legitimate changes and the user has no idea which one broke it.

### Assignee removed from the org

`assignee_user_id` → `NULL` via the membership-removal handler. The task returns to the pool and the project lead is notified. `ON DELETE SET NULL` on the FK covers user deletion; membership removal is handled explicitly, since the user still exists.

### Label deleted while in use

`task_labels` cascades. The label vanishes from every task. Confirm dialog names the count: "Remove 'bug' from 23 tasks?"

## Permissions

See [05](05-permissions.md#tasks) and [05](05-permissions.md#comments).

Restating the two easily-missed rules:
- **A MEMBER may delete only tasks they reported, and only in `backlog`/`todo`.** Once work starts, others depend on it existing.
- **Nobody edits another's comment**, including the OWNER. Admins may delete (moderation), never rewrite.

## Future improvements

| Improvement | Trigger |
|---|---|
| Recurring tasks | Frequently requested |
| Task dependencies | Post-v1 ([00](00-overview.md#explicitly-out-of-scope-for-v1)) |
| Custom fields | Enterprise |
| Time tracking | Adjacent product; likely never |
| Task templates | Repeated identical tasks |
| Rich text (tables, embeds) | Markdown proves limiting |
| Reactions on comments | Cheap; likely early |
| Saved filters / views | Power users |
| Jira/Linear/CSV import | Phase 11 — after the model settles |
| Realtime collaborative description editing | Post-v1; needs CRDTs |
