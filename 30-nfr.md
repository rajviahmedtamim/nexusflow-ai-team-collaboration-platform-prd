# 30 — Non-Functional Requirements

Every requirement here is **measurable and enforced in CI or by an alert**. A requirement nobody measures is a wish, and this document has none of those.

## Performance

### Targets

| Metric | Target | Measured | Enforced by |
|---|---|---|---|
| First Contentful Paint | < 1.5s p75 | Real users, 4G | Lighthouse CI |
| Largest Contentful Paint | < 2.0s p75 | Real users | Lighthouse CI + `web-vitals` |
| Interaction to Next Paint | < 200ms p75 | Real users | `web-vitals` |
| Cumulative Layout Shift | < 0.1 | Real users | Lighthouse CI |
| Time to Interactive | < 3.0s p75 | Lab | Lighthouse CI |
| API latency | < 300ms mean, < 800ms p95 | Prometheus | Alert |
| DB query | < 50ms p95 | `pg_stat_statements` | Alert |
| Search | < 300ms p95 | Prometheus | Alert |
| Dashboard render | < 1.0s p95 | Prometheus | Alert |
| WebSocket delivery | < 500ms p95 | Client telemetry | Dashboard |
| Lighthouse score | > 90 all categories | CI, per PR | **Blocks merge** |

The brief asked for "First Load <2 seconds" — this document uses LCP < 2.0s p75, which is the measurable version of that intent. "First load" is ambiguous (first byte? first paint? interactive?); LCP is defined, tooled, and correlates with what a user means by "it loaded".

AI streaming is **exempt** from the API budget. It is a multi-second operation by nature, tracked as its own metric ([02](02-architecture.md#ai-chat-with-streaming)).

### Budgets, enforced

| Budget | Limit | Enforcement |
|---|---|---|
| Initial JS bundle | 180 KB gzipped | `size-limit` — **fails the build** |
| Per-route JS | 60 KB gzipped | `size-limit` |
| Queries per request | ≤10 | Test harness — **fails the build** |
| Dashboard queries | ≤4 | Test harness ([13](13-dashboard.md#query-budget)) |
| N+1 queries | **0** | Test harness |
| Image payload per page | 500 KB | Lighthouse CI |

Budgets that fail the build are the only kind that hold. A budget in a wiki is a number that gets exceeded on a busy Tuesday and never comes back.

### Techniques

**Frontend:** RSC by default; `"use client"` only where interactivity demands it. Route-level code splitting. `next/image` with WebP/AVIF. `next/font` self-hosted (no render-blocking third-party fetch). TanStack Query with `staleTime` tuned per resource. Virtualised lists past 50 rows. Optimistic mutations on every user-initiated write.

**Backend:** Cursor pagination everywhere ([04](04-api.md#pagination)). DataLoader for every batched read. Redis on hot paths. `FILTER` aggregates over multiple `COUNT` queries. Pre-aggregated analytics ([21](21-analytics.md#rollups)). Connection pool sized to `(cores × 2) + effective_spindle_count` — not 100, which just moves the queue from the app to the database and makes it invisible.

**Database:** Every tenant composite index leads with `organization_id`. Partial indexes for the common filter. `EXPLAIN ANALYZE` on every query in a PR that touches SQL. No `SELECT *` in application code.

### The N+1 test

The single highest-leverage performance test in the suite:

```ts
it('lists 50 tasks with assignees in a bounded number of queries', async () => {
  await seedTasks(50, { distinctAssignees: 12 });
  const { queryCount } = await withQueryCounter(() =>
    request(app).get('/api/v1/tasks?limit=50&expand=assignee,labels'),
  );
  expect(queryCount).toBeLessThanOrEqual(4);   // tasks + assignees + labels + count
});
```

`distinctAssignees: 12` is the point. With one assignee, a naive per-row loader and a batched loader are indistinguishable — both look fine. Twelve distinct assignees makes the difference between 4 queries and 51 immediate, and the assertion catches it before it reaches production.

## Security

### Requirements

| Area | Requirement | Verified by |
|---|---|---|
| Transport | TLS 1.3, HSTS preload | SSL Labs A+ |
| Auth | Argon2id, rotating refresh + reuse detection, optional TOTP | [10](10-auth.md), pen test |
| Tenancy | RLS + app scoping, **zero** cross-tenant leaks | [80](80-testing.md#tenancy-isolation-tests) |
| Authz | Deny-by-default, compiled matrix | [05](05-permissions.md), generated tests |
| Rate limiting | Per IP, user, org | [04](04-api.md#rate-limiting) |
| CSRF | SameSite + path scope + double-submit | [04](04-api.md#csrf) |
| XSS | CSP, sanitised Markdown, no `dangerouslySetInnerHTML` on user content | CSP report-only → enforce |
| SQL injection | Parameterised only; no string interpolation | Lint rule + review |
| Input validation | Zod on every endpoint | Contract package |
| File upload | Allowlist, AV scan, isolated origin | [16](16-files.md#serving-untrusted-files) |
| Secrets | Never in code; env only; rotated quarterly | `gitleaks` in CI |
| Dependencies | No known criticals | Dependabot + `npm audit` in CI |
| Headers | Full set | [04](04-api.md#security-headers) |
| PII in logs | **Never** | Redaction middleware + tests |

### OWASP Top 10 (2021)

| # | Risk | Control |
|---|---|---|
| A01 | Broken access control | RLS + compiled matrix + deny-by-default + 404-not-403 + generated cross-tenant tests |
| A02 | Cryptographic failures | TLS 1.3, Argon2id, AES-256-GCM at rest, hashed tokens |
| A03 | Injection | Parameterised SQL, Zod validation, sanitised Markdown, `websearch_to_tsquery` |
| A04 | Insecure design | Threat models per module; this document |
| A05 | Misconfiguration | IaC, no defaults in prod, CSP, security headers |
| A06 | Vulnerable components | Dependabot, `npm audit` blocking on critical |
| A07 | Auth failures | Rate limiting, MFA, reuse detection, no enumeration |
| A08 | Integrity failures | Signed webhooks, SRI, lockfile committed |
| A09 | Logging failures | Structured logs, append-only audit, Sentry, alerts |
| A10 | SSRF | No user-supplied URLs are fetched server-side. Not applicable by design. |

A10 is worth noting: the easiest way to be safe from SSRF is not to have the feature. Nothing in NexusFlow fetches a URL a user provides. If link previews are ever added, this row changes from "not applicable" to a real control with an allowlist and an internal-IP block.

### PII redaction

```ts
const REDACT = [
  'password', 'passwordHash', 'token', 'accessToken', 'refreshToken',
  'authorization', 'cookie', 'mfaSecret', 'secret', 'apiKey',
  'cardNumber', 'cvc', 'email',
];
```

`email` is on the list. It is PII under GDPR, it appears in nearly every request body, and it ends up in log aggregation, Sentry, and any vendor with log access. Redacting it costs a hash in the rare case you need to correlate; not redacting it means every logging vendor holds your customer list.

Enforced by a test that fires a request with a password and asserts no log line contains it. A redaction list that nobody tests drifts the moment someone adds a field.

## Scalability

Design commitments and their triggers are in [ADR-004](01-decisions.md#adr-004-design-for-100k-deploy-for-100). The measurable claims:

| Claim | Verified by |
|---|---|
| 100k users, 1M tasks without redesign | Load test against seeded data at scale |
| API scales horizontally | Statelessness test — kill an instance mid-request, assert recovery |
| Sockets scale horizontally | Redis adapter test — emit on A, assert receipt on B |
| Workers scale horizontally | Idempotency tests |
| Reads can move to a replica | Config change only; no code change |

### Load test

Run before each phase's release, against production-shaped seed data:

| Scenario | Load | Pass |
|---|---|---|
| Dashboard | 100 concurrent | p95 < 1s, 0 errors |
| Task list, 100k tasks | 50 concurrent | p95 < 500ms |
| Board drag | 20 concurrent, same project | p95 < 300ms, no deadlocks |
| Search | 50 concurrent | p95 < 300ms |
| Socket fan-out | 500 sockets, 10 events/s | delivery p95 < 500ms |
| Bulk edit | 100 tasks × 10 concurrent | no timeouts |

"Board drag, 20 concurrent on the same project" is the one that would catch a regression from fractional indexing back to integer positions ([15](15-tasks.md#reordering)) — the deadlocks appear only under concurrency on a shared column.

## Availability

| Metric | Target |
|---|---|
| Uptime | 99.5% monthly (~3.6h/month) |
| RPO | 5 minutes (PITR) |
| RTO | 1 hour |
| Deploy downtime | 0 (rolling) |
| Planned maintenance | 0 |

99.5%, not 99.99%. Four nines needs multi-region, automated failover, and on-call rotation — a different project with a different budget. Committing to a number you cannot hold is worse than committing to an honest one.

Degradation behaviour per dependency is in [02](02-architecture.md#failure-modes). The property that matters: **only Postgres is a single point of failure.** Everything else degrades to a smaller product.

## Accessibility

**WCAG 2.1 Level AA.** Not a nice-to-have; a merge blocker.

| Requirement | Verified by |
|---|---|
| Contrast ≥ 4.5:1 text, 3:1 UI | axe-core in CI |
| Full keyboard operation | Playwright keyboard-only tests |
| Visible focus, ≥3:1 against adjacent | axe + manual |
| Semantic HTML, ARIA only where needed | axe + review |
| Every form input labelled | axe |
| Live regions for async | Manual + screen reader |
| `prefers-reduced-motion` honoured | Manual |
| Text resizable to 200% | Manual |
| Colour never the only signal | Review |
| Screen-reader tested | NVDA + VoiceOver, per phase |

### The board is the hard part

Drag-and-drop is where this class of product fails accessibility, every time.

The board **must** be fully operable by keyboard:

| Key | Action |
|---|---|
| `Tab` | Move between cards |
| `Space` | Lift / drop |
| `←→` | Move between columns while lifted |
| `↑↓` | Move within a column while lifted |
| `Esc` | Cancel |

With live-region announcements at each step: "NEX-142 lifted, position 3 of 8 in To Do" → "moved to In Progress, position 1 of 3" → "NEX-142 dropped in In Progress".

This is not a nice-to-have bolted on later. A board that only responds to a mouse is unusable for anyone with a motor impairment, anyone using a screen reader, and anyone whose trackpad broke. It is also the single most-used surface in the product. `@dnd-kit` is chosen over alternatives specifically because it ships keyboard sensors and live-region support rather than requiring them to be rebuilt.

### Colour is never the only signal

| Meaning | Colour | Plus |
|---|---|---|
| Overdue | Red | `⚠` icon + the date |
| Priority | Colour | Text label |
| Status | Colour | Text label |
| Unread | Blue dot | Bold + background tint |
| Trend up/down | Green/red | `↑`/`↓` + number |
| Scan status | Colour | `✓`/`⏳`/`⚠` + text |

~4% of men have a colour-vision deficiency. A red/green distinction is invisible to them, and a board where priority is only colour is a board they cannot read.

## SEO

Applies to **public pages only**: landing, pricing, blog, docs, changelog, legal. The app itself is behind auth and `noindex`.

| Requirement | How |
|---|---|
| SSR/SSG | Next.js static generation |
| Meta + OG + Twitter cards | Per-page metadata API |
| `sitemap.xml`, `robots.txt` | Generated at build |
| JSON-LD (`SoftwareApplication`, `Organization`) | Static |
| Canonical URLs | Per page |
| Semantic headings | Review |
| Core Web Vitals green | Lighthouse CI |
| `noindex` on `/app/*` | Middleware |

The `noindex` is not optional. An app route that indexes leaks org names and page titles into Google's index — and Google's cache outlives your fix.

## Compliance

| Requirement | Status |
|---|---|
| GDPR — right to access | Data export ([11](11-organizations.md#data-export), [12](12-profile.md)) |
| GDPR — right to erasure | Account deletion ([12](12-profile.md#account-deletion)) |
| GDPR — data portability | JSON export |
| GDPR — breach notification (72h) | Incident runbook ([50](50-devops.md)) |
| GDPR — lawful basis | Contract (service) + legitimate interest (audit) |
| GDPR — DPA with sub-processors | Anthropic, OpenAI, Stripe, Resend, Cloudflare, DigitalOcean, Sentry |
| PCI DSS | SAQ-A — Stripe hosted; no card data touches us ([ADR-009](01-decisions.md#adr-009-stripe-checkout-and-the-customer-portal-not-a-custom-billing-ui)) |
| SOC 2 | Not v1. Audit-log foundations are in place for later. |
| Data residency | EU (Frankfurt). Single region ([00](00-overview.md#explicitly-out-of-scope-for-v1)). |

### Retention

| Data | Retention |
|---|---|
| Active org data | Life of the account |
| Soft-deleted | 30 days → hard delete |
| Deleted account | 30-day grace → anonymise + hard delete |
| Audit logs | Per plan (7d / 90d / unlimited) |
| Admin audit logs | 7 years |
| Notifications | 90d read / 180d unread |
| `webhook_events` | 90 days |
| Application logs | 30 days |
| Backups | 30 days |
| `ai_usage` | 7 years (financial record) |

`admin_audit_logs` at 7 years while customer audit logs are plan-limited: the staff log is our own compliance and liability record, not a customer feature. It is also the only defence against an insider claiming an action was not theirs.

## Browser support

| Browser | Version |
|---|---|
| Chrome / Edge | Last 2 |
| Firefox | Last 2 |
| Safari | Last 2 |
| iOS Safari | Last 2 |
| Chrome Android | Last 2 |

No IE11, no legacy Edge. Browserslist drives the build target. Supporting a dead browser costs a polyfill payload paid by every user on a modern one.

## Operational

| Requirement | Detail |
|---|---|
| Structured logs | JSON, `requestId` on every line, propagated into jobs |
| Metrics | `/metrics` on API and workers |
| Health checks | `/health` (liveness) and `/ready` (readiness) — **separate** ([02](02-architecture.md#observability)) |
| Graceful shutdown | `SIGTERM` → drain, finish in-flight, close sockets with 4005 |
| Zero-downtime deploy | Rolling, health-gated |
| Rollback | One command, <5 minutes ([50](50-devops.md)) |
| Alerts | Page on: error rate >1%, p95 >2s, DLQ growth, DB >80% CPU, cert <7 days |
| Runbooks | One per alert. **An alert with no runbook is deleted.** |

That last rule is the one that keeps alerting useful. An alert nobody knows how to action is an alert people learn to ignore, and once they ignore one they ignore the next — including the real one.
