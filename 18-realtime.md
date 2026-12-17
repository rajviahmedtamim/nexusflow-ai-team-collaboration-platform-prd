# 18 — Realtime

**Phase 4** · Complexity: **Medium–High** · Depends on: [15 Tasks](15-tasks.md) · Blocks: [19 Notifications](19-notifications.md)

Implements [ADR-003](01-decisions.md#adr-003-realtime-is-a-first-class-module) — the module the source brief omitted.

## Goal

Make the app feel alive: when Grace moves a card, Ada's board updates within a second, without a refresh and without polling.

The design constraint that keeps this simple: **server → client only**. Clients never mutate through the socket. One write path, one validation path, one audit path.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Member | See a teammate's board change live | We don't collide |
| 2 | Member | See new comments appear | Discussion feels like conversation |
| 3 | Member | See notification badges update | I don't refresh to check |
| 4 | Member | See who else is viewing a task | I know I'm not alone in here |
| 5 | Member | Have the app work when the socket dies | A flaky network isn't a broken app |
| 6 | Member | Not miss events while my laptop slept | Reconnecting resyncs |

## Acceptance criteria

### Connection
- **MUST** authenticate via access token in the handshake.
- **MUST** reject unauthenticated connections with a code the client can act on.
- **MUST** join `org:{id}` on connect, after verifying active membership.
- **MUST** disconnect with `TOKEN_EXPIRED` when the token expires; the client refreshes and reconnects.
- **MUST** use the Redis adapter so any instance serves any socket ([ADR-003](01-decisions.md#adr-003-realtime-is-a-first-class-module)).
- **MUST** support WebSocket with long-polling fallback.
- **MUST** cap 5 concurrent sockets per user (5 tabs); the oldest is evicted beyond that.

### Events
- **MUST** emit **after commit**, never inside the transaction ([02](02-architecture.md#write-with-realtime-fan-out)).
- **MUST** scope every event to a room the recipient is authorised for.
- **MUST NOT** include data the recipient cannot read. See [Authorisation](#authorisation).
- **MUST** carry a monotonic `seq` per room for gap detection.
- **MUST** be idempotent — a client applying the same event twice is a no-op.

### Rooms
- `org:{orgId}` — joined on connect.
- `project:{projectId}` — joined on subscribe; membership verified.
- `user:{userId}` — joined on connect; personal notifications.
- **MUST** verify authorisation on every join, not just the first.

### Degradation
- **MUST** function fully without a socket. See [Degradation](#degradation).
- **MUST** fall back to 60s polling after 3 failed reconnects.
- **MUST** resync on reconnect. See [Missed events](#missed-events).

### Presence
- **SHOULD** show who is viewing a task.
- **MUST** expire presence after 30s without a heartbeat.
- **MUST** be best-effort — presence loss is cosmetic.

## Event catalogue

| Event | Room | Payload | Emitted by |
|---|---|---|---|
| `task.created` | `project:{id}` | Full task | [15](15-tasks.md) |
| `task.updated` | `project:{id}` | Task + `changedFields[]` | [15](15-tasks.md) |
| `task.moved` | `project:{id}` | `{id, status, position, prevStatus}` | [15](15-tasks.md) |
| `task.deleted` | `project:{id}` | `{id}` | [15](15-tasks.md) |
| `comment.created` | `project:{id}` | Comment + author | [15](15-tasks.md) |
| `comment.updated` | `project:{id}` | Comment | [15](15-tasks.md) |
| `comment.deleted` | `project:{id}` | `{id, taskId}` | [15](15-tasks.md) |
| `notification.created` | `user:{id}` | Notification | [19](19-notifications.md) |
| `notification.read` | `user:{id}` | `{id}` or `{all: true}` | [19](19-notifications.md) |
| `file.scanned` | `project:{id}` | `{fileId, scanStatus}` | [16](16-files.md) |
| `project.updated` | `org:{id}` | Project | [14](14-projects.md) |
| `project.deleted` | `org:{id}` | `{id}` | [14](14-projects.md) |
| `member.joined` | `org:{id}` | Public user shape | [11](11-organizations.md) |
| `member.removed` | `org:{id}` | `{userId}` | [11](11-organizations.md) |
| `member.role_changed` | `org:{id}` | `{userId, role}` | [11](11-organizations.md) |
| `presence.updated` | `project:{id}` | `{taskId, users[]}` | This module |

Server → client only. There is no client-emitted event in the catalogue, and that is the design.

## Authorisation

The subtle failure: **events leak data that the REST API would have refused.**

`task.updated` broadcast to `org:{id}` would deliver a private project's task to every member of the org. RLS does not apply — this is a Redis publish, not a query. There is no database to say no.

Three rules:

1. **Project events go to `project:{id}`, never `org:{id}`.** Room membership is the access check, verified at join.
2. **Joining `project:{id}` re-verifies authorisation.** For a private project: an active `project_members` row. Verified at join time and re-verified on reconnect — because access may have been revoked while the socket was open.
3. **Payloads carry only what a room member may read.** No cross-referenced data that a project member might not have org-level rights to.

Revocation is the case that bites. Ada is removed from a private project while her socket is open — she is already in the room and would keep receiving events. So:

- `member.removed` and `project_members` deletion **force-leave** the affected sockets server-side.
- Room membership is re-verified every 5 minutes for open sockets.

The force-leave is the real mechanism; the re-verification is the backstop for a force-leave that failed to fire.

## Missed events

The socket drops. A laptop sleeps. A train enters a tunnel. Events emitted meanwhile are **gone** — Socket.IO has no replay, and building one means an event store, ordering guarantees, and retention policy. That is a real system, and it is not warranted here.

**Solution: sequence numbers plus refetch on gap.**

1. Every room has a monotonic counter in Redis (`INCR seq:project:{id}`).
2. Every event carries its `seq`.
3. The client tracks the last `seq` per room.
4. On reconnect, the client sends its last-known `seq`.
5. If the server's current `seq` is more than 1 ahead → a gap → the server tells the client to **refetch**, rather than trying to replay.
6. The client refetches the affected queries via TanStack Query and resumes.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Socket.IO
    participant R as Redis

    C->>S: connect (token, lastSeq: {project:018f: 42})
    S->>S: verify token + memberships
    S->>R: GET seq:project:018f
    R-->>S: 47
    Note over S: 47 > 42+1 → gap of 4
    S-->>C: resync {rooms:["project:018f"]}
    C->>C: invalidate queries → refetch
    S-->>C: joined, seq: 47
    Note over C: back in sync
```

Refetch beats replay: it is one round trip regardless of gap size, it needs no event store, and it self-corrects any drift the client accumulated. The socket is an *optimisation over* the REST API, and treating it that way keeps the REST API the single source of truth.

## Degradation

**The application must be fully functional with no socket at all.** This is not aspirational — Redis is a single dependency and it will have a bad day ([02](02-architecture.md#failure-modes)).

| Condition | Behaviour |
|---|---|
| Socket connected | Live updates. No polling. |
| Reconnecting (1–3 attempts) | Exponential backoff: 1s, 2s, 4s. UI unchanged — a brief blip must not flash a banner. |
| Failed 3× | Fall back to 60s polling. Subtle "Reconnecting…" indicator. |
| Redis down | No sockets at all. Everyone polls. App works. |
| Back online | Reconnect, resync, stop polling. |

The client never depends on an event for correctness. Every event is a **cache patch** on data the REST API already owns. A missed event costs staleness until the next poll or refetch — never a wrong state that persists.

This is what makes the "Redis down" row in the failure table survivable rather than an outage.

## Gateway design

```ts
@WebSocketGateway({
  path: '/socket.io',
  cors: { origin: env.WEB_ORIGIN, credentials: true },
  transports: ['websocket', 'polling'],
})
export class RealtimeGateway
  implements OnGatewayConnection, OnGatewayDisconnect {

  async handleConnection(socket: Socket) {
    const token = socket.handshake.auth.token;
    const payload = await this.verifyOrDisconnect(socket, token);

    const memberships = await this.memberships.forUser(payload.sub);
    socket.data.userId = payload.sub;
    socket.data.orgs = memberships.map(m => m.organizationId);

    for (const m of memberships) socket.join(`org:${m.organizationId}`);
    socket.join(`user:${payload.sub}`);

    // Disconnect at token expiry — a socket must not outlive its auth.
    const ttl = payload.exp * 1000 - Date.now();
    socket.data.expiryTimer = setTimeout(
      () => socket.disconnect(true), Math.max(ttl, 0),
    );
  }
}
```

Two details that matter:

**The expiry timer.** Without it, a socket authenticated once at 09:00 keeps receiving events at 17:00 — the access token expired seven hours ago and nothing noticed. A long-lived socket silently becomes an authentication bypass. The timer makes the socket's lifetime bounded by its token's, and the client's reconnect-after-refresh makes that invisible to the user.

**Memberships are read at connect, not from the token.** Consistent with [10](10-auth.md#why-the-token-carries-no-org): the token proves identity only. A role change mid-session takes effect on the next reconnect, at most 15 minutes away.

## Scaling

The Redis adapter is what makes [ADR-004](01-decisions.md#adr-004-design-for-100k-deploy-for-100)'s scale-out a config change:

```
Instance A ──┐
Instance B ──┼── Redis pub/sub ── every instance ── every socket
Instance C ──┘
```

Without it, an event emitted on instance A reaches only sockets held by A, and users mysteriously see updates only when they happen to share an instance with the actor. That bug is intermittent, unreproducible locally (one instance), and appears the day you scale — which is why the adapter is in from day one even at a single node.

**No sticky sessions required.** Any instance serves any socket. Sticky sessions would work and are a trap: they make deploys drop connections unevenly and make one instance's failure disproportionately visible.

## Database tables

None. Redis only:

| Key | Purpose | TTL |
|---|---|---|
| `seq:project:{id}` | Room sequence | — |
| `seq:org:{id}` | Room sequence | — |
| `presence:task:{id}` | Sorted set of `userId` → last heartbeat | 30s eviction |
| `socket:user:{id}` | Set of socket IDs | Connection lifetime |

All reconstructible. Redis loss costs realtime, never data ([02](02-architecture.md#caching)).

## Validation rules

| Input | Rule |
|---|---|
| `auth.token` | Valid, unexpired access JWT |
| Room name | `^(org|project|user):[0-9a-f-]{36}$` |
| `subscribe` project | Actor can read it |
| `lastSeq` | Non-negative integer per room |
| Presence heartbeat | ≤1 per 10s per socket |

## Error handling

| Condition | Close code | Client |
|---|---|---|
| No token | 4001 `UNAUTHENTICATED` | Redirect to login |
| Invalid token | 4001 | Redirect to login |
| Expired token | 4002 `TOKEN_EXPIRED` | Refresh, reconnect |
| Not a member | 4003 `FORBIDDEN` | Leave room, refetch memberships |
| Too many sockets | 4004 `TOO_MANY_CONNECTIONS` | Show "open in another tab" |
| Server shutting down | 4005 `GOING_AWAY` | Reconnect with backoff |
| Redis down | — | Connect fails; poll |

Distinct codes matter. A client that cannot tell "your token expired" (refresh and retry) from "you're not a member" (stop trying) either hammers the server forever or logs the user out for a recoverable blip.

## UI flow

```mermaid
stateDiagram-v2
    [*] --> Connecting
    Connecting --> Connected: handshake ok
    Connecting --> Failed: error
    Connected --> Syncing: reconnect w/ gap
    Syncing --> Connected: refetched
    Connected --> Reconnecting: drop
    Reconnecting --> Connected: ok
    Reconnecting --> Polling: 3 failures
    Polling --> Connecting: retry every 30s
    Failed --> Login: 4001
    Connected --> [*]: logout
```

Presentation rules:

- **Connected** — no indicator. Working software says nothing.
- **Reconnecting (<3 attempts)** — nothing. A 2-second blip must not flash a banner; that is noise about a problem that already fixed itself.
- **Polling** — a small dot in the top bar with "Updates may be delayed" on hover. Present, not alarming.
- **Live changes** — brief highlight on the changed card (400ms fade). Enough to notice, not enough to distract.
- **Presence** — avatar stack on the task detail header. `prefers-reduced-motion` disables the fade ([40](40-uiux.md#accessibility)).

## Edge cases

### Two tabs, same user

Both get sockets, both join the same rooms, both receive events. Events are idempotent cache patches — applying the same patch in two tabs is fine. The 5-socket cap covers the person with 30 tabs open.

### The actor receives their own event

Grace moves a card; she gets `task.moved` for the move she just made. Her UI already applied it optimistically ([15](15-tasks.md#ui-flow)).

Do **not** filter events by actor. The client compares the incoming state to its own; identical means no-op. The alternative — server-side "don't send to the originator" — breaks the multi-tab case: Grace's *other* tab needs that event, and the server cannot distinguish her tabs from her.

Filtering by socket ID rather than user ID would work, and adds a special case to every emit to solve a problem idempotency already solves.

### Event arrives for a task the client has not loaded

Ignore it. The client patches caches it holds; a patch for absent data is a no-op. It will fetch fresh data when it navigates there.

### Clock skew makes token expiry wrong

The client refreshes at 80% of TTL (12 min of 15) rather than on expiry, absorbing a couple of minutes of skew. If the socket still closes with 4002, reconnect-after-refresh recovers within a second.

### User removed from a private project with an open socket

Force-leave on `project_members` delete, plus 5-minute re-verification as backstop. Covered in [Authorisation](#authorisation).

### Presence with a hard-closed tab

No disconnect event fires when a laptop lid closes. Presence is a sorted set scored by heartbeat timestamp; entries older than 30s are swept. A ghost lingers up to 30 seconds, which for a cosmetic feature is fine.

### Deploy with 500 sockets connected

Close with 4005 `GOING_AWAY` on `SIGTERM`, with a jittered delay (0–5s) so 500 clients do not reconnect in the same instant and thundering-herd the new instance. They reconnect and resync. Users see a momentary "Reconnecting" at most.

### Very high-frequency updates

A bulk edit of 100 tasks would emit 100 events. Instead, bulk operations emit **one** `task.bulk_updated` carrying the ID list, and the client invalidates rather than patching 100 times. Per-event emission for a bulk operation is a self-inflicted denial of service on every connected client.

## Permissions

Room membership *is* the permission check. See [Authorisation](#authorisation) and [05](05-permissions.md).

## Future improvements

| Improvement | Trigger |
|---|---|
| Typing indicators on comments | Cheap; likely early |
| Cursor presence on the board | Fun; needs throttling |
| Event replay via Redis Streams | If refetch-on-gap proves too coarse |
| Collaborative description editing (CRDT) | Post-v1 ([00](00-overview.md#explicitly-out-of-scope-for-v1)) |
| Per-user event filters | If chatty orgs cause client load |
| WebTransport | When support is broad |
