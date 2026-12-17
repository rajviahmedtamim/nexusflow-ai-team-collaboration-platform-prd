# 19 — Notification System

**Phase 7** · Complexity: **Medium** · Depends on: [15 Tasks](15-tasks.md), [18 Realtime](18-realtime.md) · Blocks: nothing

## Goal

Tell people the things they need to know, and nothing else.

The failure mode is not "we missed a notification" — it is **notification fatigue**. A product that emails you about everything trains you to ignore all of it, and then the one that mattered is ignored too. Every design decision here optimises for signal, and the most important feature in the module is the [digest](#digests), which exists to *send fewer emails*.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Member | Be told when a task is assigned to me | I know I have work |
| 2 | Member | Be told when I'm `@mentioned` | I don't miss being asked |
| 3 | Member | Be told about my tasks' comments | I follow my work |
| 4 | Member | See a badge without refreshing | I notice in-app |
| 5 | Member | Choose what emails me | I control my inbox |
| 6 | Member | Get one digest, not 40 emails | I'm not buried |
| 7 | Member | Unsubscribe in one click | I'm not trapped |
| 8 | Member | Not be notified about my own actions | I know what I did |

## Notification catalogue

| Type | Trigger | Recipients | In-app | Email |
|---|---|---|:--:|:--:|
| `task.assigned` | Assignee set to you | Assignee | ✓ | ✓ |
| `task.unassigned` | Removed from you | Previous assignee | ✓ | — |
| `task.mentioned` | `@you` in a description | Mentioned | ✓ | ✓ |
| `task.status_changed` | Status changed | Assignee, reporter, watchers | ✓ | — |
| `task.due_soon` | 24h before due | Assignee | ✓ | ✓ |
| `task.overdue` | Passed due | Assignee, reporter | ✓ | ✓ |
| `comment.created` | New comment | Assignee, reporter, thread participants | ✓ | digest |
| `comment.mentioned` | `@you` in a comment | Mentioned | ✓ | ✓ |
| `comment.replied` | Reply to your comment | Parent author | ✓ | digest |
| `member.invited` | Invited to an org | Invitee | — | ✓ |
| `member.joined` | Someone joined | Admins | ✓ | — |
| `member.role_changed` | Your role changed | Subject | ✓ | ✓ |
| `project.assigned_lead` | Made project lead | Lead | ✓ | ✓ |
| `file.infected` | Scan found a virus | Uploader, admins | ✓ | ✓ |
| `ai.summary_ready` | Summary done | Requester | ✓ | — |
| `ai.quota_warning` | 80% of AI cap | Owner, admins | ✓ | ✓ |
| `billing.payment_failed` | Stripe failure | Owner | ✓ | ✓ |
| `billing.trial_ending` | 3 days left | Owner | ✓ | ✓ |
| `export.ready` | Export done | Requester | ✓ | ✓ |

The email column is the deliberate part. Only **11 of 19** types email by default, and `comment.created` — by far the highest-volume type — goes to the digest rather than sending immediately. Emailing every comment is how you get a product people filter to a folder they never open.

## Acceptance criteria

### Delivery
- **MUST** create in-app notifications synchronously with the triggering write, in the same transaction.
- **MUST** enqueue email delivery — never send inline ([02](02-architecture.md#background-jobs)).
- **MUST** emit `notification.created` to `user:{id}` ([18](18-realtime.md)).
- **MUST NOT** notify the actor about their own action. See [Edge cases](#edge-cases).
- **MUST** deduplicate. See [Deduplication](#deduplication).
- **MUST** respect preferences per user per org ([12](12-profile.md)).
- **MUST** honour a global email pause.

### Preferences
- **MUST** default to enabled; a missing row means on ([03](03-database.md#notifications)).
- **MUST** be per type, per channel, per org.
- **MUST** apply at **send** time, not at creation. See [Edge cases](#edge-cases).

### Digests
- **MUST** batch `comment.created` and `comment.replied` into an hourly digest.
- **MUST** send at most one digest per user per org per hour.
- **MUST** skip entirely when there is nothing new. No "you have 0 notifications" emails.
- **MUST** respect the user's timezone for daily digests.

### Email
- **MUST** include a one-click unsubscribe (RFC 8058 `List-Unsubscribe-Post`).
- **MUST** set `List-Unsubscribe`.
- **MUST** render plain-text and HTML.
- **MUST** deep-link to the entity.
- **MUST NOT** include content the recipient cannot see. See [Edge cases](#edge-cases).

### Reading
- **MUST** support mark-one, mark-all, and mark-on-view.
- **MUST** emit `notification.read`.
- **MUST** paginate by cursor.

## Deduplication

Ada is assigned `NEX-142`. Grace unassigns her and reassigns her two minutes later while fixing a mistake. Ada gets three notifications about one task and learns nothing from any of them.

Three mechanisms:

**1. Collapse within a window.** The same `(user_id, type, entity_id)` within 5 minutes updates the existing notification's `created_at` and payload rather than inserting a new row. One notification, refreshed.

**2. Suppress inverse pairs.** `task.assigned` followed by `task.unassigned` for the same user within the window deletes both. Nothing happened, from Ada's perspective; telling her about it twice is worse than silence.

**3. Suppress if already seen.** If Ada is actively viewing `NEX-142` (presence, [18](18-realtime.md)), skip the in-app notification. She is looking at it. The email still queues, because she may close the tab.

Mechanism 2 is the one people forget, and it is the one that produces the most annoying possible notification: being told about a change that was immediately reverted.

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `GET` | `/notifications` | authenticated | Paged, current org |
| `GET` | `/notifications/unread-count` | authenticated | Badge |
| `POST` | `/notifications/:id/read` | authenticated | Mark read |
| `POST` | `/notifications/read-all` | authenticated | Mark all |
| `DELETE` | `/notifications/:id` | authenticated | Dismiss |
| `GET` | `/notifications/preferences` | authenticated | Get |
| `PUT` | `/notifications/preferences` | authenticated | Set |
| `POST` | `/notifications/pause` | authenticated | Pause email |
| `GET` | `/unsubscribe/:token` | — | One-click (public) |
| `POST` | `/unsubscribe/:token` | — | RFC 8058 POST |

### `GET /notifications`

```json
{
  "data": [
    {
      "id": "018f…",
      "type": "comment.mentioned",
      "readAt": null,
      "actor": { "id": "018f…", "name": "Grace Hopper", "avatarUrl": null },
      "entity": { "type": "task", "id": "018f…", "key": "NEX-142",
                  "title": "Fix login redirect loop" },
      "payload": { "excerpt": "@ada can you take a look at the redirect chain?" },
      "createdAt": "2026-07-16T14:02:00.000Z"
    }
  ],
  "meta": { "cursor": { "next": "eyJ…", "hasMore": true }, "unreadCount": 4 }
}
```

`unreadCount` rides along in `meta` so the badge updates from the same call that fetches the list — no second request for a number the server already knows.

### `GET /unsubscribe/:token`

Public, token-authenticated. Token is an HMAC of `(userId, orgId, type)` — no session required. Clicking a link in an email must work when you are not signed in, from a mail client that will not have your cookies.

`POST` is required by RFC 8058 for Gmail/Yahoo one-click. `GET` renders a confirmation page for humans; `POST` acts immediately for the mail client. Both must exist.

## Digests

The most valuable feature here, because its purpose is to send **fewer** emails.

```mermaid
sequenceDiagram
    participant Cron
    participant W as digest worker
    participant DB
    participant R as Resend

    Cron->>W: hourly tick
    W->>DB: users with unread digest-eligible notifications
    loop per (user, org)
        W->>DB: fetch unread since last digest
        alt nothing new
            W->>W: skip — no empty emails
        else
            W->>W: group by task, order by recency
            W->>R: one email, N updates
            W->>DB: mark digest_sent_at
        end
    end
```

```
Subject: 6 updates in Acme Inc

NEX-142 · Fix login redirect loop                      3 comments
  Grace: "the redirect chain loops on expired refresh…"
  Alan:  "reproduced on Safari 17"
  Grace: "fix pushed, needs review"

NEX-139 · Add rate limiting                            2 comments
  Ada:   "should this be per-IP or per-user?"
  Alan:  "both — see the ADR"

NEX-151 · Update docs                                  1 comment
  Grace: "started this, ~2h left"

                                   [ Open Acme Inc → ]

You're getting this because you're involved in these tasks.
Change what you receive · Unsubscribe
```

Grouped by task, not chronological. Six chronological lines force the reader to reconstruct which thread each belongs to. Grouped, they read three threads at a glance and know which one needs them.

## Database tables

`notifications`, `notification_preferences`. DDL in [03](03-database.md#notifications).

```sql
ALTER TABLE notification_preferences
  ADD COLUMN digest_sent_at timestamptz,
  ADD COLUMN paused_until   timestamptz;
```

`notifications_user_unread_idx (user_id, created_at DESC) WHERE read_at IS NULL` is the hot index — the badge queries it on every page load. Partial on unread keeps it small: a user with 10,000 read notifications and 3 unread has an index of 3 entries.

### Retention

Notifications are ephemeral. A sweeper deletes read ones older than 90 days and unread ones older than 180 days. Without it the table grows forever and the badge query gets slower every month.

180 days for unread is generous — anything unread for six months was never going to be read.

## Validation rules

| Field | Rule |
|---|---|
| `type` | In the catalogue |
| `preferences` | Object of `{ type: { inApp: bool, email: bool } }`; unknown types **rejected** |
| `pauseUntil` | Future ISO 8601, ≤90 days out |
| `unsubscribe token` | Valid HMAC, not expired (90d) |
| `limit` | 1–50, default 20 |

## Error handling

| Condition | Status | Code | Behaviour |
|---|---|---|---|
| Read another's notification | 404 | `NOT_FOUND` | Not 403 — existence is not disclosed |
| Unknown preference type | 422 | `VALIDATION_FAILED` | Reject; a typo must not silently disable |
| Bad unsubscribe token | 410 | `GONE` | Explain, link to settings |
| Resend fails | — | — | Retry 5× exp backoff, then DLQ. **In-app already delivered.** |
| Resend hard-bounces | — | — | Mark address undeliverable, stop emailing, flag in-app |
| Digest with 0 items | — | — | Skip. No email. |

The Resend-failure row is why in-app and email are separate channels with separate delivery. In-app is transactional with the write and cannot fail independently; email is a queued side effect that may fail without anyone losing information.

## UI flow

```mermaid
stateDiagram-v2
    [*] --> Badge
    Badge --> Panel: click bell
    Panel --> Entity: click notification
    Entity --> Panel: back
    Panel --> Settings: preferences
    Panel --> Panel: mark all read
    Settings --> Panel: saved

    [*] --> Email
    Email --> Entity: click deep link
    Email --> Unsubscribe: one-click
    Unsubscribe --> Confirmation
```

### Panel

```
┌────────────────────────────────────────┐
│ Notifications              Mark all ✓  │
├────────────────────────────────────────┤
│ ● (GH) Grace mentioned you             │
│      NEX-142 Fix login redirect        │
│      "@ada can you look at the         │
│       redirect chain?"                 │
│      2m ago                            │
├────────────────────────────────────────┤
│ ● (AT) Alan assigned you a task        │
│      NEX-151 Update docs               │
│      1h ago                            │
├────────────────────────────────────────┤
│   (GH) Grace completed NEX-138         │
│      3h ago                            │
├────────────────────────────────────────┤
│           Notification settings         │
└────────────────────────────────────────┘
```

- **Dropdown from the bell**, 400px, max-height 600px, scrollable. Not a page — checking notifications should not lose your place.
- **Unread dot** (`●`) plus a subtle background tint. Two signals, because colour alone fails for ~4% of men ([40](40-uiux.md#accessibility)).
- **Mark-on-view after 2s.** Instant marking means a glance clears the badge and you lose the thing you were about to click; never marking means an unread count nobody trusts.
- **Excerpt for mentions**, so you can often act without opening.
- **Badge caps at "9+"**. A badge reading 247 is not information, it is a reproach.

### Preferences

A matrix — rows are types, columns are In-app / Email — one panel per org, with column bulk toggles and a "Pause all email" with a duration picker.

## Edge cases

### Actor notified about their own action

Never. Every creation path filters `recipient_id !== actor_id`.

Sounds obvious; it is the most common bug in this class of feature, because the notification is usually created in a generic fan-out that computes "everyone involved with this task" — and the actor is, definitionally, involved.

The one exception: `member.role_changed` when an admin changes *their own* role — which cannot happen ([05](05-permissions.md#escalation-rules)). So the rule is absolute.

### Preferences changed between creation and send

Apply at **send** time, not creation. Ada disables comment emails at 14:00; a comment at 13:59 has a queued job that runs at 14:01. It must check preferences when it runs.

Checking at creation means the setting she just changed does not take effect for whatever is already queued — and she experiences that as the setting being broken.

### Mentioned in a task you cannot see

Grace `@mentions` Ada in a private project Ada is not a member of. The mention picker only lists people with access — but a hand-typed one, or a mention that predates Ada's removal, can reach this state.

**The notification is not created.** A notification saying "Grace mentioned you in SECRET-12" leaks the existence, key, and title of a project Ada cannot open. Grace sees an inline warning that Ada will not be notified because she lacks access — the honest outcome, and it prompts Grace to grant access if that was the intent.

### Email contains content the recipient loses access to

Ada is emailed a comment excerpt; she is removed from the project two minutes later. The email is already in her inbox — unrecallable.

Accepted and bounded: excerpts are capped at 200 characters, and the deep link enforces authorisation on click (she gets a 404 if she opens it). We cannot un-send an email; we can ensure it carries little and leads nowhere.

This is a genuine trade-off, not a solved problem. The alternative — never putting content in emails — would make every notification "something happened, click to find out", which is a worse product for a threat model (a removed member reading a 200-char excerpt) that is mostly benign.

### 200 people in one org, one `@here`

There is no `@here` in v1, specifically to avoid this. Mentions are individual. An org-wide announcement is not a notification feature; it is a different feature and would need its own rate limits.

### Digest sent while the user reads in-app

The digest only includes **unread** notifications at the moment it runs. Read ones are excluded. A user who cleared the panel at 14:59 gets no 15:00 digest — nothing was unread.

### Notification for a deleted task

The panel renders from the notification's own `payload`, which snapshots the title. Clicking a dead one shows "This task was deleted" rather than a 404. Snapshotting is what lets the notification survive its subject.

### Undeliverable address

Resend's hard-bounce webhook marks the address undeliverable and stops emailing. In-app continues. A banner tells the user their email is bouncing and offers to update it — otherwise their notifications silently stop and they never learn why.

## Permissions

Notifications are self-scoped: a user reads only their own. Reading another's returns 404, not 403 — existence is not disclosed ([04](04-api.md#the-404-vs-403-rule)).

Creation is internal. There is no public "create notification" endpoint; notifications are a consequence of domain events, never a thing a client asks for. An endpoint that lets a client create a notification is an endpoint that lets a client spam.

## Future improvements

| Improvement | Trigger |
|---|---|
| Slack / Teams delivery | Frequently requested; high value |
| Web push | Mobile web engagement |
| Watch/unwatch a task explicitly | Implicit rules prove too coarse |
| `@here` / `@team` with rate limits | Only with a plan for the 200-person case |
| Daily digest as an alternative to hourly | Volume complaints |
| Quiet hours from the profile timezone | With working hours in [12](12-profile.md) |
| Smart digests (AI-prioritised) | After [17](17-ai-assistant.md); "3 things need you today" |
