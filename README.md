# NexusFlow — Product Requirements Document

AI-powered team collaboration platform. Organizations, projects, tasks, documents, AI assistance, notifications, analytics.

This PRD is written to be **executable by an AI coding agent feature-by-feature without making assumptions**. Where the source brief left a decision open, it has been made explicitly and recorded in [Architecture Decision Records](01-decisions.md). If you find yourself about to assume something, it is a defect in this document — file it rather than guessing.

## Reading order

Read these three first. Everything else depends on them.

| # | Document | What it settles |
|---|---|---|
| 00 | [Overview](00-overview.md) | Problem, users, scope, what we are explicitly not building |
| 01 | [Decisions (ADRs)](01-decisions.md) | Multi-tenancy, auth, realtime, scale, AI provider split |
| 02 | [Architecture](02-architecture.md) | Components, request paths, sequence diagrams, deployment |

Then the shared contracts:

| # | Document | What it settles |
|---|---|---|
| 03 | [Database](03-database.md) | Full ERD, schema, indexes, constraints, RLS policies |
| 04 | [API conventions](04-api.md) | REST shape, auth, errors, pagination, filtering, idempotency |
| 05 | [Permissions](05-permissions.md) | Role matrix — the single source of truth for every `Permissions` section |

Then the feature modules. Each follows the same eleven-section template: Goal, User Stories, Acceptance Criteria, API Endpoints, Database Tables, Validation Rules, Error Handling, UI Flow, Edge Cases, Permissions, Future Improvements.

| # | Module | Phase |
|---|---|---|
| 10 | [Authentication](10-auth.md) | 1 |
| 11 | [Organization Management](11-organizations.md) | 2 |
| 12 | [User Profile](12-profile.md) | 2 |
| 13 | [Dashboard](13-dashboard.md) | 3 |
| 14 | [Project Management](14-projects.md) | 3 |
| 15 | [Task Management](15-tasks.md) | 4 |
| 16 | [File Management](16-files.md) | 5 |
| 17 | [AI Assistant](17-ai-assistant.md) | 6 |
| 18 | [Realtime](18-realtime.md) | 4 |
| 19 | [Notification System](19-notifications.md) | 7 |
| 20 | [Search](20-search.md) | 7 |
| 21 | [Analytics](21-analytics.md) | 8 |
| 22 | [Admin Panel](22-admin.md) | 8 |
| 23 | [Billing](23-billing.md) | 9 |

Then the cross-cutting concerns:

| # | Document |
|---|---|
| 30 | [Non-functional requirements](30-nfr.md) |
| 40 | [UI/UX](40-uiux.md) |
| 50 | [DevOps](50-devops.md) |
| 60 | [Folder structure](60-folder-structure.md) |
| 70 | [Development roadmap](70-roadmap.md) |
| 80 | [Testing strategy](80-testing.md) |

## Conventions used throughout

- **MUST / SHOULD / MAY** carry their [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) meanings. MUST is a release blocker; SHOULD is a defect; MAY is optional.
- Every identifier is a **UUIDv7** unless stated otherwise ([ADR-007](01-decisions.md#adr-007-uuidv7-for-all-primary-keys)).
- All timestamps are `timestamptz` stored in UTC. The API emits ISO 8601 with an explicit offset.
- Money is stored as integer **micros** of USD (1 USD = 1,000,000). Never a float.
- `organization_id` appears on every tenant-scoped table. This is load-bearing — see [ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security).

## Status

Draft v1.0. Phases 1–10 specified. No code written yet.
