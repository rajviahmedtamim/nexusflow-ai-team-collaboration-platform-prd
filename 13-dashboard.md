# 13 — Dashboard

**Phase 3** · Complexity: **Low–Medium** · Depends on: [11 Organizations](11-organizations.md), [14 Projects](14-projects.md), [15 Tasks](15-tasks.md) · Blocks: nothing

## Goal

Answer one question in under two seconds: **what should I do next?**

The dashboard is not an analytics page ([21](21-analytics.md) is) and not a project list ([14](14-projects.md) is). It is a personal, opinionated starting point that surfaces the small number of things needing this person's attention today.

The failure mode to avoid is the dashboard that shows everything, which is the same as showing nothing. Every widget here has to earn its place by changing what the user does next.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Member | See tasks assigned to me, most urgent first | I know what to work on |
| 2 | Member | See what's overdue | I fix the problem before someone asks |
| 3 | Member | See recent activity on my work | I keep up without opening every task |
| 4 | Member | Jump to my active projects | I get where I'm going in one click |
| 5 | Admin | See org-wide health at a glance | I spot trouble early |
| 6 | Member | Create a task from anywhere | Capture is frictionless |
| 7 | New member | See a useful empty state | I know what to do first |

## Acceptance criteria

- **MUST** render server-side (RSC) with data fetched on the server — no client-side loading waterfall on the primary screen.
- **MUST** achieve FCP < 1.5s and LCP < 2.0s at p75 on 4G ([30](30-nfr.md)).
- **MUST** show, for the selected org: my open tasks (≤10, sorted), overdue count, due-today count, recent activity (≤15), and my active projects (≤6).
- **MUST** show an admin strip (org totals, active members this week, tasks completed this week) to OWNER/ADMIN only.
- **MUST** be entirely scoped to the selected org — nothing from another org appears, ever.
- **MUST** exclude private projects the actor is not a member of, from every widget including counts.
- **MUST** update live via realtime ([18](18-realtime.md)) when a relevant task changes.
- **MUST** render a purposeful empty state for a brand-new org.
- **MUST** serve the whole page from **≤4 queries**. See [Query budget](#query-budget).
- **SHOULD** offer a global quick-create (`C`) and command palette (`⌘K`).

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `GET` | `/dashboard` | `org.read` | Everything, one call |
| `GET` | `/dashboard/activity` | `org.read` | Paged activity feed |

One aggregate endpoint rather than five. The dashboard is a screen, not a resource — five parallel calls means five auth checks, five RLS setups, five connection checkouts, and a p95 equal to the *slowest* of them. One call is one round trip and one transaction.

This is a deliberate departure from strict REST resource modelling, and it is the right call for a composite screen. It is explicitly **not** licence to build aggregate endpoints elsewhere; `/dashboard` is a view, and views may be endpoints when the alternative measurably harms the user.

### `GET /dashboard`

```http
GET /api/v1/dashboard
X-Organization-Id: 018f…
```

```json
{
  "data": {
    "myTasks": [
      {
        "id": "018f…", "key": "NEX-142", "title": "Fix login redirect loop",
        "status": "in_progress", "priority": "high",
        "dueAt": "2026-07-17T17:00:00.000Z", "isOverdue": false,
        "project": { "id": "018f…", "key": "NEX", "name": "NexusFlow Core" }
      }
    ],
    "counts": {
      "assignedOpen": 7,
      "overdue": 2,
      "dueToday": 3,
      "inReview": 1
    },
    "activity": [
      {
        "id": "018f…", "type": "task.completed",
        "actor": { "id": "018f…", "name": "Grace Hopper", "avatarUrl": null },
        "entity": { "type": "task", "id": "018f…", "key": "NEX-138",
                    "title": "Add rate limiting" },
        "createdAt": "2026-07-16T13:02:00.000Z"
      }
    ],
    "projects": [
      { "id": "018f…", "key": "NEX", "name": "NexusFlow Core",
        "openTaskCount": 23, "myOpenTaskCount": 4, "status": "active" }
    ],
    "adminSummary": {
      "totalOpenTasks": 84,
      "completedThisWeek": 31,
      "activeMembersThisWeek": 6,
      "memberCount": 9
    }
  }
}
```

`adminSummary` is **absent** — not null — for MEMBER and VIEWER. An absent key cannot be accidentally rendered; a null key invites `data.adminSummary?.memberCount ?? 0`, which displays "0 members" to a member and looks like a bug.

`isOverdue` is computed server-side. Client-side `new Date(dueAt) < new Date()` uses the *device* clock, which is wrong on any machine with clock skew and produces two users disagreeing about whether a task is late.

## Database tables

Reads only: `tasks`, `projects`, `memberships`, `audit_logs` (activity), `analytics_daily` (admin strip). No tables of its own.

The indexes this module depends on, all defined in [03](03-database.md):

| Query | Index |
|---|---|
| My tasks | `tasks_org_assignee_idx (organization_id, assignee_user_id, status)` |
| Overdue / due today | `tasks_org_due_idx (organization_id, due_at) WHERE …` |
| Activity | `audit_logs_org_created_idx (organization_id, created_at DESC)` |
| Projects | `projects_org_status_idx (organization_id, status)` |

Every one leads with `organization_id` ([03](03-database.md#principles)) so the planner narrows to the tenant before doing anything else.

## Query budget

**≤4 queries per dashboard render.** This is a hard limit with a test that fails the build ([80](80-testing.md#performance-tests)).

1. My tasks + counts — one query, `FILTER`-aggregated:
   ```sql
   SELECT
     count(*) FILTER (WHERE status NOT IN ('done','cancelled'))             AS assigned_open,
     count(*) FILTER (WHERE due_at < now() AND status NOT IN ('done','cancelled')) AS overdue,
     count(*) FILTER (WHERE due_at::date = current_date AND status NOT IN ('done','cancelled')) AS due_today,
     count(*) FILTER (WHERE status = 'in_review')                            AS in_review
   FROM tasks
   WHERE organization_id = $1 AND assignee_user_id = $2 AND deleted_at IS NULL;
   ```
2. The task rows themselves (limit 10, with project joined).
3. Activity (limit 15, actors joined).
4. Projects with counts.

The admin strip reads `analytics_daily`, which is pre-aggregated ([21](21-analytics.md)) and cached 15 minutes in Redis — so it costs 0 database queries on a cache hit and 1 on a miss.

Counting with `FILTER` in a single pass rather than four `COUNT` queries is the difference between one index scan and four. At 10 rows it is irrelevant; at an org with 200k tasks it is the whole latency budget.

## Validation rules

| Param | Rule |
|---|---|
| `X-Organization-Id` | Valid UUID, actor has an active membership |
| `limit` (activity) | 1–50, default 15 |
| `cursor` (activity) | Opaque, base64 |

## Error handling

| Condition | Status | Code |
|---|---|---|
| No `X-Organization-Id` | 400 | `VALIDATION_FAILED` |
| Not a member | 404 | `NOT_FOUND` |
| Suspended member | 403 | `FORBIDDEN` |
| Org soft-deleted | 404 | `NOT_FOUND` |
| Redis down (admin strip) | 200 | — falls through to Postgres |

If the analytics cache is cold and the rollup has never run, `adminSummary` is returned with zeros and a `stale: true` flag rather than omitted. A brand-new org genuinely has zero of everything, and a missing panel would look broken.

## UI flow

```mermaid
graph TB
    subgraph shell["App shell"]
        NAV["Sidebar<br/>org switcher · nav · quick create"]
        TOP["Top bar<br/>search · notifications · avatar"]
    end
    subgraph dash["Dashboard"]
        HERO["Greeting + counts<br/>7 open · 2 overdue · 3 today"]
        TASKS["My tasks<br/>≤10, urgency-sorted"]
        PROJ["My projects<br/>≤6 cards"]
        ACT["Activity<br/>≤15, infinite scroll"]
        ADMIN["Admin strip<br/>owner/admin only"]
    end
    NAV --> dash
    TOP --> dash
    HERO --> TASKS
    TASKS --> PROJ
    PROJ --> ACT
    ADMIN -.-> HERO
```

### Layout (desktop ≥1024px)

```
┌────────────┬──────────────────────────────────────────────────┐
│ ⬢ Acme Inc │  Search…              🔔 3    ⚙    (AL)          │
│            ├──────────────────────────────────────────────────┤
│ ⌂ Dashboard│  Good morning, Ada                               │
│ ▣ Projects │  ┌─────────┬─────────┬─────────┬─────────┐       │
│ ☑ My tasks │  │ 7 open  │2 overdue│3 today  │1 review │       │
│ ⌕ Search   │  └─────────┴─────────┴─────────┴─────────┘       │
│ ▤ Analytics│                                                  │
│ ✦ AI       │  My tasks                          View all →    │
│            │  ┌──────────────────────────────────────────┐    │
│ ─────────  │  │ ⚠ NEX-142  Fix login redirect  High  1d  │    │
│ + New task │  │   NEX-139  Add rate limiting   Med   3d  │    │
│            │  │   NEX-151  Update docs         Low   —   │    │
│            │  └──────────────────────────────────────────┘    │
│            │                                                  │
│            │  My projects                                     │
│            │  ┌────────────┬────────────┬────────────┐        │
│            │  │ NexusFlow  │ Marketing  │ Infra      │        │
│            │  │ 23 open    │ 8 open     │ 12 open    │        │
│            │  │ 4 mine     │ 1 mine     │ 2 mine     │        │
│            │  └────────────┴────────────┴────────────┘        │
│            │                                                  │
│ (AL) Ada   │  Recent activity                                 │
│            │  ● Grace completed NEX-138        2h ago         │
│            │  ● Alan commented on NEX-142      3h ago         │
└────────────┴──────────────────────────────────────────────────┘
```

### Responsive

| Breakpoint | Behaviour |
|---|---|
| <640px | Sidebar → bottom tab bar. Single column. Counts as a 2×2 grid. Projects horizontally scrollable. Activity collapsed behind a tab. |
| 640–1023px | Sidebar collapses to icons. Two-column. |
| ≥1024px | Full layout as drawn. |
| ≥1536px | Max content width 1400px, centred. Wider lines hurt scanning more than the space helps. |

### Sorting "my tasks"

Not `createdAt`. Urgency, composed:

1. Overdue, most overdue first
2. Due today
3. `in_review` (someone is blocked on you)
4. `in_progress`
5. Due within 7 days
6. Priority desc, then `createdAt` asc

Sorting the primary widget by creation date would bury the overdue task under three fresh ones — which is exactly backwards for a screen whose entire job is "what should I do next?"

### States

| State | Treatment |
|---|---|
| Loading | Server-rendered — no spinner on first paint. Skeletons only for client-side org switches. |
| Empty (new org) | "Create your first project" CTA + a 3-step checklist. Not a shrug emoji. |
| Empty (no assigned tasks) | "Nothing assigned to you. Browse the backlog →" — a door, not a dead end. |
| Error | Per-widget failure. A broken activity feed must not blank the task list. |
| Offline | Cached last render + an offline banner. |

Per-widget error boundaries matter here specifically because the dashboard composes five independent things. One aggregate endpoint means one failure would take all five — so the endpoint returns partial data with a per-section `error` flag rather than a 500, and each section renders its own retry.

## Edge cases

### User has no organizations

The dashboard is unreachable — the router sends them to onboarding ([11](11-organizations.md)). No empty dashboard, ever: a dashboard for no org is a screen with no meaning.

### User is a VIEWER

No quick-create, no "New task" button. The counts widget shows org totals rather than "assigned to me" — a viewer has no assignments by definition, and four zeroes is a broken-looking screen. Same layout, different content.

### Org has one project and three tasks

The layout must not look empty. Widgets size to content; the projects grid uses `auto-fill` with a min width so one card does not stretch to full bleed.

### Task assigned while the dashboard is open

Realtime pushes `task.assigned` → the client patches the TanStack Query cache → counts and list update without a refetch. If the socket is down, a 60s poll covers it ([18](18-realtime.md#degradation)).

### Activity references a deleted task

The feed reads `audit_logs`, which outlives its subject. Render the title from `audit_logs.before`/`after` — the log captured it — and disable the link. "Grace deleted NEX-138 · Add rate limiting" is useful; a dead link to a 404 is not.

### Private project in the activity feed

Filtered out at query time for non-members, including in counts. A member seeing "Ada completed SECRET-12" in a private project they cannot open leaks both the project's existence and its content. The filter is a join against `project_members` for `visibility = 'private'`, not a post-query filter in the application — post-filtering would already have loaded the data, and would break pagination.

### Clock skew across users

All timestamps are UTC on the wire; the client formats in the user's timezone. `isOverdue` is server-computed. Relative times ("2h ago") are client-rendered from an absolute timestamp with a `<time datetime="…">` element, so a skewed device shows a slightly wrong relative label but never a wrong *state*.

## Permissions

| Widget | Who |
|---|---|
| Counts, my tasks | Any active member |
| Projects | Any active member, filtered by visibility |
| Activity | Any active member, filtered by visibility |
| Admin strip | OWNER, ADMIN (`analytics.read` at org scope) |
| Quick create | `task.create` — hidden for VIEWER |

See [05](05-permissions.md).

## Future improvements

| Improvement | Trigger |
|---|---|
| Customisable widget layout | Requests for reordering |
| Saved views / filters | Power-user demand |
| AI daily brief ("3 things need you today") | After [17](17-ai-assistant.md); high-value, uses the existing summarise path |
| Team dashboards | With teams in [11](11-organizations.md) |
| Calendar widget | Only with a calendar integration; a due-date calendar alone is thin |
| Mentions widget | If `@` mentions get heavy use |
