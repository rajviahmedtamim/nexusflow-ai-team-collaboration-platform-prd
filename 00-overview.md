# 00 — Overview

## Summary

NexusFlow is a multi-tenant SaaS collaboration platform. A user signs up, creates an organization, invites teammates, and from there the organization is the container for everything: projects, tasks, uploaded documents, AI conversations, notifications, and analytics.

The product has two goals that pull in different directions, and this document resolves the tension rather than pretending it doesn't exist:

1. **Learning production-grade architecture.** The person building this wants to encounter the real problems — tenancy isolation, background jobs, cache invalidation, webhook idempotency, deployment, observability.
2. **A credible SaaS portfolio project.** It should look and behave like something a real team would pay for.

These goals conflict at exactly one point: **scale**. The brief asks for 100,000 users, read replicas, horizontal scaling, and multiple app servers. Building that on day one buries the learning goal under infrastructure that serves no traffic. The resolution is in [ADR-004](01-decisions.md#adr-004-design-for-100k-deploy-for-100): design every schema and query so it *can* scale to 100k, deploy a single-node topology, and document the scale-out path with concrete trigger points. Nothing in the data model blocks the scale-out; nothing in the deployment pays for it before it is needed.

## Target users

| Segment | Primary job to be done | What they need first | What they will not tolerate |
|---|---|---|---|
| **Individual developers** | Track personal projects without ceremony | Fast task capture, keyboard-first | Mandatory team setup, seat pricing |
| **Startups (3–15)** | Keep engineering and docs in one place | Projects, tasks, file attachments, AI summaries | Slow page loads, heavy process |
| **Small companies (15–75)** | Internal collaboration across teams | Roles, permissions, org-wide search, analytics | Weak permissions, no audit trail |
| **Agencies** | Manage client work in isolated spaces | Multiple orgs, guest/viewer access, billing per client | Client data leaking across orgs |

The agency segment is why tenant isolation is treated as a correctness property with database-level enforcement rather than a query convention. A cross-tenant leak is not a bug for that segment — it is the end of the business.

## Product goals

| Goal | How it is realised | Where specified |
|---|---|---|
| Enterprise authentication | Email/password + OAuth, verified email, rotating refresh tokens, TOTP MFA, session revocation | [10](10-auth.md) |
| Multi-tenant architecture | Shared schema, `organization_id` on every tenant table, Postgres RLS as a backstop | [ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security), [03](03-database.md) |
| Role-based permissions | Four org roles + project-level overrides, compiled permission matrix | [05](05-permissions.md) |
| AI integration | Chat over org context, task/document summarisation, semantic search | [17](17-ai-assistant.md) |
| Background jobs | BullMQ queues for email, AI, embeddings, exports, scans, digests | [02](02-architecture.md#background-jobs) |
| Realtime updates | WebSocket gateway, Redis pub/sub fan-out, per-org rooms | [18](18-realtime.md) |
| File storage | Direct-to-R2 presigned uploads, never proxied through the API | [16](16-files.md) |
| Analytics | Pre-aggregated rollups, not live `COUNT(*)` over the task table | [21](21-analytics.md) |
| Monitoring | Sentry for errors, Prometheus + Grafana for metrics, structured JSON logs | [50](50-devops.md) |
| Scalable architecture | Stateless API, externalised session state, documented scale-out triggers | [ADR-004](01-decisions.md#adr-004-design-for-100k-deploy-for-100) |

## Scope

### In scope for v1 (phases 1–10)

Authentication, organizations and invitations, user profiles, dashboard, projects, tasks with comments and labels, file upload and attachment, AI assistant with semantic search, realtime updates, notifications (in-app + email), global search, analytics, an internal admin panel, and Stripe billing.

### Explicitly out of scope for v1

Naming these prevents an agent from helpfully inventing them.

| Not building | Why | Revisit |
|---|---|---|
| SAML / SCIM / enterprise SSO | No enterprise buyers at launch; large surface area | When an org asks and will pay |
| Custom roles / fine-grained ACLs | Four roles cover the target segments; the schema allows it later | Post-v1 |
| Mobile apps | Responsive web covers the use case | Post-v1 |
| Gantt / dependency graphs / sprint planning | Competes with Jira on Jira's turf | Post-v1 |
| Public API + API keys for third parties | Internal API only in v1; no versioning commitment yet | Phase 11 |
| Real-time collaborative document editing (CRDT) | Enormous scope; documents are files, not editors, in v1 | Post-v1 |
| Self-hosted / on-prem distribution | Contradicts the SaaS billing model | No |
| Multi-region / data residency | Single region (EU) at launch | When required by a customer |
| Time tracking, invoicing clients | Adjacent product, not this one | No |

### Deferred within v1

- **Email deliverability warm-up** — Resend handles it; revisit at >10k emails/day.
- **Task import from Jira/Linear/CSV** — phase 11. Ships after the data model has settled.

## Success metrics

The product is not "done" when features exist; it is done when these hold in production.

| Metric | Target | Measured by |
|---|---|---|
| Signup → first task created | < 3 minutes, median | Analytics funnel ([21](21-analytics.md)) |
| First contentful paint, dashboard | < 2s p75 on 4G | Lighthouse CI in the pipeline ([50](50-devops.md)) |
| API latency | < 300ms mean, < 800ms p95 | Prometheus histogram |
| Uptime | 99.5% monthly | Uptime probe |
| Cross-tenant data leaks | **0. Non-negotiable.** | RLS + the tenancy test suite ([80](80-testing.md#tenancy-isolation-tests)) |
| AI cost per active org | < $2/month | `ai_usage` rollup ([17](17-ai-assistant.md#cost-control)) |
| Error rate | < 0.1% of requests 5xx | Sentry + Prometheus |

## Glossary

Terms are used precisely throughout this document. Where two words could mean the same thing, only one of them does.

| Term | Means |
|---|---|
| **Organization** (org) | The tenant boundary. Every piece of user data belongs to exactly one. |
| **Membership** | The join between a user and an organization, carrying the org role. |
| **Member** | A user with an active membership. Also the name of one specific role — context disambiguates, and role names are always capitalised (`MEMBER`). |
| **Project** | A container for tasks inside an organization. |
| **Task** | The unit of work. Has a project, a status, and an optional assignee. |
| **File** | An uploaded blob in R2 plus its database row. |
| **Attachment** | The link between a file and the thing it is attached to (task, comment). A file may be attached more than once. |
| **Actor** | The authenticated user performing a request. Distinct from the *subject* being acted upon. |
| **Tenant-scoped** | Carries an `organization_id` and is subject to RLS. |
