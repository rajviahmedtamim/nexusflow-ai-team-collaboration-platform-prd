# 21 — Analytics

**Phase 8** · Complexity: **Medium** · Depends on: [15 Tasks](15-tasks.md) · Blocks: nothing

## Goal

Show a team whether they are getting better or worse, using numbers they can act on.

Two constraints shape the whole module. First: **never `COUNT(*)` the base tables.** A dashboard that scans a year of `tasks` gets slower every day the product succeeds, and the org that most needs analytics is the one it fails first. Everything reads pre-aggregated rollups.

Second: **do not build a surveillance tool.** The metrics here describe *work*, not *workers* — see [What we deliberately do not measure](#what-we-deliberately-do-not-measure).

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Lead | See tasks completed per week | I know if we're speeding up |
| 2 | Lead | See cycle time | I know how long work takes |
| 3 | Lead | See a burn-down against a target date | I know if we'll make it |
| 4 | Admin | See where work piles up | I unblock the bottleneck |
| 5 | Admin | See org-wide activity trends | I spot problems early |
| 6 | Owner | See AI spend over time | It doesn't surprise me |
| 7 | Admin | Export to CSV | I put it in a board deck |
| 8 | Member | See my own project's stats | I have context |

## Metrics

| Metric | Definition | Why it's actionable |
|---|---|---|
| **Throughput** | Tasks completed per day/week | The output signal. Trend matters, absolute doesn't. |
| **Cycle time** | Median hours `in_progress` → `done` | How long work actually takes once started |
| **Lead time** | Median hours `created` → `done` | Includes queue time — the gap from cycle time *is* the backlog problem |
| **Work in progress** | Tasks `in_progress` at end of day | Rising WIP with flat throughput = too many things at once |
| **Open vs closed** | Created vs completed per day | Crossing lines = the backlog is growing |
| **Age of open tasks** | Distribution of days open | Finds forgotten work |
| **Bottleneck** | Median time per status | Which column things die in |
| **Active contributors** | Distinct users writing per week | Team engagement, not individual output |
| **AI cost** | `ai_usage` rollup | Spend visibility |

**Median, not mean, on every duration.** One task left open over Christmas turns a mean cycle time of 2 days into 40. The mean is then wrong in a way that makes the whole dashboard untrustworthy — and people stop looking. P50 with P85 alongside tells the real story: typical, and the tail.

## What we deliberately do not measure

Naming these prevents an agent from helpfully adding them, and prevents a well-meaning admin from asking.

| Not measured | Why |
|---|---|
| Tasks completed **per person** | Turns a work tracker into a performance-management tool. People respond by gaming task granularity — splitting one task into five — and the data becomes worthless *and* the tool becomes hostile. |
| Comment counts per person | Measures talking, not contributing |
| Time-of-day activity | Surveillance. Tells you when someone works, which is not your business unless they say it is. |
| Individual cycle time | Same problem as per-person completion, with added noise |
| "Idle time" | The most destructive metric in this class. Punishes thinking. |

`active_contributors` is a **count of distinct people**, never a per-person breakdown. The distinction is the whole point: "6 people were active this week" is a team-health signal; "Ada: 12, Grace: 3" is a stick.

This is a product decision, not an oversight. If a customer demands per-person metrics, that is a conversation about what they are trying to achieve — usually the real question is "is this project on track", which the metrics above answer better.

## Acceptance criteria

- **MUST** read from `analytics_daily`, never from base tables ([Rollups](#rollups)).
- **MUST** refresh rollups every 15 minutes.
- **MUST** support ranges: 7d, 30d, 90d, custom (≤365d).
- **MUST** scope to accessible projects only — private projects excluded from org rollups for non-members.
- **MUST** render in <1s p95 at 100k tasks.
- **MUST** show empty states for orgs with insufficient data.
- **MUST** export CSV via a queued job.
- **MUST** use median for durations.
- **MUST NOT** expose per-person productivity.

## Rollups

The heart of the module.

```mermaid
graph LR
    A["tasks<br/>audit_logs<br/>ai_usage"] -->|"every 15m"| B["analytics-rollup<br/>worker"]
    B --> C[("analytics_daily<br/>pre-aggregated")]
    C -->|"cached 15m"| D["Redis"]
    D --> E["Dashboard<br/>&lt;100ms"]
    C -.->|"cache miss"| E
```

The job is **incremental**: it recomputes only today and yesterday, not history.

```sql
INSERT INTO analytics_daily (organization_id, project_id, day,
                             tasks_created, tasks_completed, tasks_open_eod, avg_cycle_hours)
SELECT
  t.organization_id, t.project_id, d.day,
  count(*) FILTER (WHERE t.created_at::date = d.day),
  count(*) FILTER (WHERE t.completed_at::date = d.day),
  count(*) FILTER (WHERE t.created_at::date <= d.day
                     AND (t.completed_at IS NULL OR t.completed_at::date > d.day)),
  percentile_cont(0.5) WITHIN GROUP (
    ORDER BY extract(epoch FROM t.completed_at - t.created_at) / 3600
  ) FILTER (WHERE t.completed_at::date = d.day)
FROM tasks t
CROSS JOIN generate_series(current_date - 1, current_date, '1 day') AS d(day)
WHERE t.deleted_at IS NULL
GROUP BY t.organization_id, t.project_id, d.day
ON CONFLICT (organization_id, project_id, day) DO UPDATE SET
  tasks_created   = EXCLUDED.tasks_created,
  tasks_completed = EXCLUDED.tasks_completed,
  tasks_open_eod  = EXCLUDED.tasks_open_eod,
  avg_cycle_hours = EXCLUDED.avg_cycle_hours,
  updated_at      = now();
```

Why this shape:

- **Two days, not all history.** Yesterday is re-computed because a task completed at 23:58 may not have been rolled up before midnight. Three days would be belt-and-braces; two is enough given a 15-minute cadence.
- **`ON CONFLICT DO UPDATE`.** The job is idempotent — a required property of every job ([02](02-architecture.md#background-jobs)). Running it twice produces the same row.
- **`generate_series` cross join.** Produces a row for days with zero activity. Without it, a quiet Tuesday is *missing* rather than zero, and every chart has to distinguish "no data" from "no work" — which no chart library does correctly by default.

This job runs as `nexusflow_admin` (`BYPASSRLS`) because it aggregates across every tenant in one pass. It is one of the few sanctioned bypasses ([ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security)), and it writes tenant-scoped rows — so the *read* path is still fully RLS-protected.

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `GET` | `/analytics/overview` | `analytics.read` | Headline metrics |
| `GET` | `/analytics/throughput` | `analytics.read` | Time series |
| `GET` | `/analytics/cycle-time` | `analytics.read` | Distribution |
| `GET` | `/analytics/burndown` | `analytics.read` | Project burn-down |
| `GET` | `/analytics/bottlenecks` | `analytics.read` | Time per status |
| `GET` | `/analytics/ai-cost` | `ai.usage.read` | AI spend |
| `POST` | `/analytics/export` | `analytics.export` | Queue CSV (202) |

### `GET /analytics/overview`

```http
GET /api/v1/analytics/overview?range=30d&projectId=018f…
```

```json
{
  "data": {
    "range": { "from": "2026-06-16", "to": "2026-07-16", "days": 30 },
    "throughput": { "total": 87, "perWeek": 20.3, "change": 0.14, "trend": "up" },
    "cycleTime": { "medianHours": 31.5, "p85Hours": 96.2, "change": -0.08, "trend": "down" },
    "leadTime":  { "medianHours": 112.0, "p85Hours": 340.5 },
    "wip": { "current": 12, "avg": 9.4, "change": 0.28, "trend": "up" },
    "openVsClosed": { "created": 94, "completed": 87, "net": 7 },
    "activeContributors": { "count": 6, "change": 0.0 },
    "insufficientData": false
  }
}
```

`change` is fractional vs the previous equal-length period. `trend` is `up`/`down`/`flat` — and the client must not colour it: **rising throughput is good, rising cycle time is bad, rising WIP is usually bad.** The semantics live in the client's per-metric config, not in the API. An API that returned `"good": true` would be encoding product judgement in a data endpoint.

`insufficientData: true` when the org has under 14 days of history or fewer than 10 completed tasks — the client then shows an explanation instead of a chart of noise.

### `GET /analytics/burndown`

```json
{
  "data": {
    "project": { "id": "018f…", "key": "NEX", "name": "NexusFlow Core",
                 "targetDate": "2026-12-31" },
    "series": [
      { "day": "2026-07-14", "remaining": 26, "ideal": 24.1 },
      { "day": "2026-07-15", "remaining": 24, "ideal": 23.2 },
      { "day": "2026-07-16", "remaining": 23, "ideal": 22.3 }
    ],
    "projection": {
      "completionDate": "2027-01-18",
      "confidence": "low",
      "onTrack": false,
      "basis": "Median throughput over the last 30 days."
    }
  }
}
```

`projection.basis` states the method in plain language. A projected date with no stated basis is a number people plan around without knowing it is a linear extrapolation of the last 30 days. `confidence: "low"` on volatile throughput is the honest label.

## Database tables

`analytics_daily` ([03](03-database.md#audit-and-analytics)). Reads `tasks`, `audit_logs`, `ai_usage` in the rollup job only.

Bottleneck analysis needs status-transition history, which lives in `audit_logs`:

```sql
CREATE INDEX audit_logs_status_transitions_idx
  ON audit_logs (organization_id, entity_id, created_at)
  WHERE entity_type = 'task' AND action = 'task.status_changed';
```

A partial index on one action keeps it small — status changes are a fraction of the audit log, and this index would otherwise cover every row of the highest-volume table in the system.

## Validation rules

| Param | Rule |
|---|---|
| `range` | `7d` \| `30d` \| `90d` \| `custom` |
| `from`/`to` | ISO dates, `from ≤ to`, span ≤365 days |
| `projectId` | Accessible to the actor |
| `granularity` | `day` \| `week` — auto from range |

365-day cap: a 5-year range is 1,825 points, which no chart renders legibly and which nobody reads. If someone genuinely needs multi-year, they need an export, not a chart.

## Error handling

| Condition | Status | Code | Behaviour |
|---|---|---|---|
| Range >365d | 422 | `VALIDATION_FAILED` | — |
| `from` after `to` | 422 | `VALIDATION_FAILED` | — |
| Inaccessible project | 404 | `NOT_FOUND` | — |
| MEMBER on org-wide | 403 | `FORBIDDEN` | Project scope only ([05](05-permissions.md#analytics-and-billing)) |
| VIEWER | 403 | `FORBIDDEN` | — |
| Rollup never ran | 200 | — | Zeros + `stale: true` |
| Rollup stale >1h | 200 | — | Data + `staleSince` |
| Export rate limit | 429 | `RATE_LIMITED` | 5/hour |

Never 500 on missing rollup data. A brand-new org genuinely has no data; that is a legitimate state with an empty-state UI, not an error.

## UI flow

```mermaid
stateDiagram-v2
    [*] --> Overview
    Overview --> RangePicker
    RangePicker --> Overview: applied
    Overview --> ProjectFilter
    ProjectFilter --> Overview
    Overview --> Throughput: drill in
    Overview --> CycleTime: drill in
    Overview --> Burndown: drill in
    Overview --> Bottlenecks: drill in
    Throughput --> TaskList: click a point
    Overview --> ExportModal
    ExportModal --> Queued: 202
    Queued --> Ready: notification
```

### Layout

```
┌──────────────────────────────────────────────────────────────┐
│  Analytics          [All projects ▾]  [30 days ▾]  [Export]  │
├──────────────────────────────────────────────────────────────┤
│ ┌────────────┬────────────┬────────────┬────────────┐        │
│ │ Throughput │ Cycle time │ WIP        │ Active     │        │
│ │    87      │   31.5h    │    12      │     6      │        │
│ │  ↑ 14%     │   ↓ 8%     │   ↑ 28%    │   → 0%     │        │
│ │  20/week   │ p85 96h    │  avg 9.4   │ this week  │        │
│ └────────────┴────────────┴────────────┴────────────┘        │
│                                                              │
│  Open vs completed                                           │
│  100┤                                    ╭──── created       │
│     │                          ╭─────────╯                   │
│   50┤              ╭───────────╯   ╭──────────── completed   │
│     │    ╭─────────╯       ╭───────╯                         │
│    0┼────┴─────────────────┴─────────────────────────────    │
│     Jun 16          Jul 1              Jul 16                │
│                                                              │
│  Where work waits (median time in status)                    │
│  In review   ████████████████████  38h                       │
│  In progress ████████             16h                        │
│  To do       ████                  7h                        │
└──────────────────────────────────────────────────────────────┘
```

Presentation rules:

- **Four stat tiles, not twelve.** Twelve numbers is a wall nobody reads. Four is a glance. Everything else is a click away.
- **Every tile carries a trend** vs the previous period. An absolute number without a trend is not actionable — 87 tasks means nothing without knowing it was 76.
- **Direction is per-metric.** WIP `↑ 28%` renders amber; throughput `↑ 14%` renders green. Encoded in the client's metric config.
- **Bottleneck chart first among the detail views.** "In review: 38h" is the most actionable number on the page — it names a specific thing to fix on Monday.
- **Charts are clickable** — a point on the throughput line opens the task list for that day, filtered. Analytics that dead-ends at a number makes you go find the tasks yourself.
- **Colour is never the only signal.** Arrows plus numbers carry the meaning ([40](40-uiux.md#accessibility)).

### States

| State | Treatment |
|---|---|
| <14 days of data | "Come back in a week — we need more data for trends." Show raw totals meanwhile. |
| <10 completed tasks | Hide cycle time. A median of 3 samples is noise dressed as insight. |
| No project selected + MEMBER | Project picker, no org-wide view |
| Stale rollup | Data + "Updated 2h ago" |
| Loading | Skeleton charts at final dimensions — no layout shift |

Hiding cycle time under 10 samples is worth the effort. A median of three tasks is a number that looks authoritative and is meaningless, and a team that plans around it is worse off than a team with no number at all.

## Edge cases

### Task completed, then reopened, then completed

`completed_at` is set, nulled, and set again — the `tasks_completed_consistency` constraint enforces the pairing ([03](03-database.md#projects-and-tasks)). The rollup counts by `completed_at::date`, so it counts once, on the final completion date. The first completion vanishes from history.

Acceptable: it never really completed. Cycle time then measures create→final-completion, which is the honest number — the work was not done the first time.

### Task moved between projects

Rolls up under its **current** project. History does not follow it. This means a project's past throughput can change retroactively, which is surprising but correct — the alternative (snapshotting project per day per task) triples the rollup's cost to serve a rare case.

### Cycle time for a task created `done`

Cycle time is ~0. Included, and it is real: some work is already finished when logged. It drags the median down slightly, which is why P85 is shown alongside — the tail tells you about the work that took real time.

### Private project in org-wide rollups

Excluded for non-members. The org-wide query joins `accessible_projects` exactly as search does ([20](20-search.md#the-query)). An admin seeing org throughput of 87 when the true number is 94 is correct behaviour — the extra 7 are in a project they cannot see, and revealing them via a total would leak the project's existence and size.

### Timezone and day boundaries

Rollups use **UTC days**. A team in Auckland has their day split across two UTC rollup days.

Accepted for v1, and honestly labelled: the UI says "days are UTC". The alternative — rolling up per org timezone — means a timezone change retroactively rewrites every historical row, and an org with members in three timezones has no single correct answer anyway.

### Rollup job fails for 3 hours

Data is stale, not wrong. The UI shows "Updated 3h ago". On recovery the job recomputes today and yesterday, which self-heals a gap of up to ~24h. A longer outage needs a manual backfill — a documented runbook command, not an automatic behaviour, because a backfill over 90 days is expensive and should be a decision.

### Org with 500k tasks

The rollup groups by `(org, project, day)` over two days — a bounded scan on `tasks_org_created_idx`, not a full scan. Reads hit `analytics_daily`, which has at most `projects × 365` rows per org. A 20-project org has 7,300 rows per year. Trivially fast, forever.

This is the entire payoff of the rollup design: the read path's cost is independent of task volume.

## Permissions

See [05](05-permissions.md#analytics-and-billing).

- **OWNER / ADMIN** — org-wide + all accessible projects
- **MEMBER** — accessible projects only, **no org-wide view**
- **VIEWER** — none

A member seeing org-wide velocity can infer headcount trends, team performance, and whether the company is in trouble. That is a leadership conversation, not a dashboard.

## Future improvements

| Improvement | Trigger |
|---|---|
| Cumulative flow diagram | Requests; the best WIP visualisation there is |
| Monte Carlo completion forecast | When linear projection proves misleading — it will |
| Custom dashboards | Enterprise |
| Scheduled email reports | "Send me this weekly" requests |
| Anomaly alerts ("cycle time doubled") | High value; needs a baseline |
| Cross-project comparison | Multi-project orgs |
| AI narrative summary | After [17](17-ai-assistant.md); "throughput is up but WIP is rising — you're starting more than you finish" |
| Per-org timezone rollups | Enough non-UTC complaints to justify the recompute cost |
