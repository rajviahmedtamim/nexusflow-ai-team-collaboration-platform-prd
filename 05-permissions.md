# 05 — Permissions

The single source of truth for authorisation. Every module's **Permissions** section refers here rather than restating the rules — a matrix duplicated across fourteen documents is a matrix that disagrees with itself within a month.

## Model

Authorisation is answered in three steps, in order. Each is a hard gate; failing any one ends the request.

```mermaid
graph LR
    A["1 · Membership<br/>Is the actor an active<br/>member of this org?"] -->|no| X404["404"]
    A -->|yes| B["2 · Org role<br/>Does the role grant<br/>this permission?"]
    B -->|no| X403["403"]
    B -->|yes| C["3 · Project scope<br/>If the project is private,<br/>is the actor a member?"]
    C -->|no| X404b["404"]
    C -->|yes| OK["Allow"]
```

Step 1 fails to **404**, not 403 — a non-member must not learn the organization exists ([04](04-api.md#the-404-vs-403-rule)). Step 2 fails to 403 because the actor demonstrably knows the org exists. Step 3 fails to 404 again, for the same reason as step 1.

## Roles

Four org roles, ranked. Rank determines who may act on whom — a role may only modify a **strictly lower** rank.

| Role | Rank | For | One-line summary |
|---|---|---|---|
| `OWNER` | 40 | Founder, org creator | Everything, including billing and deletion. Exactly one per org. |
| `ADMIN` | 30 | Team lead, ops | Everything except billing, ownership transfer, and org deletion. |
| `MEMBER` | 20 | The default | Create and edit work; cannot manage people or settings. |
| `VIEWER` | 10 | Client, stakeholder, auditor | Read-only. Cannot comment. |

Design notes an implementer should not have to re-derive:

- **Exactly one OWNER.** Not a set. Two owners means either can remove the other, which is a race with no correct resolution. Ownership transfer is atomic: promote target to OWNER and demote self to ADMIN in one transaction ([11](11-organizations.md#ownership-transfer)).
- **OWNER cannot be invited** — enforced by a database constraint ([03](03-database.md#tenancy-and-rbac)). It is only ever reached by creating an org or receiving a transfer.
- **VIEWER cannot comment.** Commenting is a write and it generates notifications. An agency client with VIEWER access should not be able to notify the whole team. If a viewer needs to speak, they need MEMBER.
- **No custom roles in v1** ([00](00-overview.md#explicitly-out-of-scope-for-v1)). The `roles`/`permissions` tables make it possible later without a migration of the enforcement model.

## The matrix

`✓` allowed · `—` denied · `self` only on own resources · `*` conditional, see notes.

### Organization

| Permission | OWNER | ADMIN | MEMBER | VIEWER |
|---|:--:|:--:|:--:|:--:|
| `org.read` | ✓ | ✓ | ✓ | ✓ |
| `org.update` | ✓ | ✓ | — | — |
| `org.delete` | ✓ | — | — | — |
| `org.transfer_ownership` | ✓ | — | — | — |
| `org.settings.manage` | ✓ | ✓ | — | — |
| `org.audit.read` | ✓ | ✓ | — | — |
| `org.export` | ✓ | ✓ | — | — |

### Members and invitations

| Permission | OWNER | ADMIN | MEMBER | VIEWER |
|---|:--:|:--:|:--:|:--:|
| `member.list` | ✓ | ✓ | ✓ | ✓ |
| `member.invite` | ✓ | ✓ | — | — |
| `member.remove` | ✓ | ✓* | — | — |
| `member.role.update` | ✓ | ✓* | — | — |
| `member.suspend` | ✓ | ✓* | — | — |
| `invitation.list` | ✓ | ✓ | — | — |
| `invitation.revoke` | ✓ | ✓ | — | — |
| `member.leave` | —* | self | self | self |

**`*` on ADMIN rows:** an ADMIN may only act on ranks strictly below their own — MEMBER and VIEWER. An ADMIN cannot remove, suspend, demote, or promote another ADMIN, and certainly not the OWNER. Without the strict-inequality rule, two admins can remove each other simultaneously and the org is left with none.

**`*` on `member.leave`:** the OWNER **cannot leave**. Leaving would orphan the organization — no one could then manage billing or transfer ownership. They must transfer ownership first, or delete the org. The API returns 409 `STATE_CONFLICT` with a `detail` naming the two options.

### Projects

| Permission | OWNER | ADMIN | MEMBER | VIEWER |
|---|:--:|:--:|:--:|:--:|
| `project.create` | ✓ | ✓ | ✓ | — |
| `project.read` | ✓* | ✓* | ✓* | ✓* |
| `project.update` | ✓ | ✓ | ✓* | — |
| `project.archive` | ✓ | ✓ | — | — |
| `project.delete` | ✓ | ✓ | — | — |
| `project.members.manage` | ✓ | ✓ | ✓* | — |

**`*` on `project.read`:** gated by visibility. `visibility = 'org'` means every active member reads it. `visibility = 'private'` means only rows in `project_members`. A private project is invisible to non-members — it does not appear in lists, search, or analytics, and direct access returns 404.

**`*` on MEMBER's `project.update` / `project.members.manage`:** only where the MEMBER is the project `lead_user_id` or has `project_members.role = 'lead'`. This is what lets a team lead run their project without org-wide admin.

### Tasks

| Permission | OWNER | ADMIN | MEMBER | VIEWER |
|---|:--:|:--:|:--:|:--:|
| `task.read` | ✓ | ✓ | ✓ | ✓ |
| `task.create` | ✓ | ✓ | ✓ | — |
| `task.update` | ✓ | ✓ | ✓ | — |
| `task.assign` | ✓ | ✓ | ✓ | — |
| `task.delete` | ✓ | ✓ | self* | — |
| `task.reorder` | ✓ | ✓ | ✓ | — |

**`*` on MEMBER's `task.delete`:** a MEMBER may delete only tasks they reported (`reporter_user_id = actor`), and only while `status IN ('backlog','todo')`. Once work has started, others' context depends on the task existing; deletion becomes an ADMIN action. Everything is a soft delete and restorable for 30 days ([ADR-008](01-decisions.md#adr-008-soft-deletes-on-user-facing-entities-only)).

Task permissions inherit project visibility. A task in a private project is only reachable by that project's members regardless of org role — including the OWNER. This is intentional: private means private, and an owner who needs access can add themselves, which leaves an audit-log entry. Silent owner access to a private project would make the feature worthless to the agency segment.

### Comments

| Permission | OWNER | ADMIN | MEMBER | VIEWER |
|---|:--:|:--:|:--:|:--:|
| `comment.read` | ✓ | ✓ | ✓ | ✓ |
| `comment.create` | ✓ | ✓ | ✓ | — |
| `comment.update` | self | self | self | — |
| `comment.delete` | ✓ | ✓ | self | — |

Nobody edits another person's words — `comment.update` is `self` even for the OWNER. Admins may *delete* (moderation) but never *rewrite*. An owner who could silently edit an employee's comment turns the audit trail into fiction.

### Files

| Permission | OWNER | ADMIN | MEMBER | VIEWER |
|---|:--:|:--:|:--:|:--:|
| `file.read` | ✓ | ✓ | ✓ | ✓ |
| `file.upload` | ✓ | ✓ | ✓ | — |
| `file.delete` | ✓ | ✓ | self | — |
| `file.attach` | ✓ | ✓ | ✓ | — |

### AI

| Permission | OWNER | ADMIN | MEMBER | VIEWER |
|---|:--:|:--:|:--:|:--:|
| `ai.chat` | ✓ | ✓ | ✓ | — |
| `ai.summarize` | ✓ | ✓ | ✓ | — |
| `ai.conversation.read` | self | self | self | — |
| `ai.usage.read` | ✓ | ✓ | — | — |

`ai.conversation.read` is `self` **even for the OWNER**. Conversations frequently contain half-formed thinking, and an org where the boss can read everyone's AI chats is an org where nobody uses the AI. Aggregate usage and cost are visible to admins via `ai.usage.read`; message content is not visible to anyone but its author.

VIEWER has no AI access at all — each call costs real money and a read-only stakeholder has no need to spend it.

### Analytics and billing

| Permission | OWNER | ADMIN | MEMBER | VIEWER |
|---|:--:|:--:|:--:|:--:|
| `analytics.read` | ✓ | ✓ | ✓* | — |
| `analytics.export` | ✓ | ✓ | — | — |
| `billing.read` | ✓ | ✓ | — | — |
| `billing.manage` | ✓ | — | — | — |
| `billing.invoices.read` | ✓ | ✓ | — | — |

**`*` on MEMBER's `analytics.read`:** scoped to projects they can see. Org-wide rollups are admin-only — a member should not infer company-wide velocity or headcount trends from a dashboard.

`billing.manage` is OWNER-only. An ADMIN can *see* the bill (useful) but cannot cancel the subscription or change the card (dangerous).

## Enforcement

### Where it happens

A single `@RequirePermission('task.delete')` decorator on the controller method, backed by a guard. Never an `if (user.role === 'admin')` inside a service — role checks scattered through business logic are unauditable and drift.

```ts
@Delete(':id')
@RequirePermission('task.delete')
async remove(@Param('id') id: string, @Actor() actor: ActorContext) { … }
```

The guard resolves: membership → role → matrix lookup → conditional predicate (`self`, `*`). Conditionals that need the resource (is the actor the reporter?) run in the service, because the guard cannot know the row. Those are the only permission checks outside the guard, and each has a dedicated test.

### The matrix is compiled

`role_permissions` in the database is documentation and future-proofing. The **runtime** matrix is a frozen object compiled into the bundle from the same TypeScript source that generates the seed:

```ts
export const MATRIX = {
  owner:  new Set(['org.read', 'org.update', 'org.delete', …]),
  admin:  new Set([…]),
  member: new Set([…]),
  viewer: new Set(['org.read', 'member.list', 'project.read', 'task.read', …]),
} as const;
```

A permission check is a `Set.has` — no query, no cache, no network. A CI test asserts the seeded rows equal the compiled matrix, so the two cannot diverge; if someone edits one, the build fails.

### Deny by default

An unknown permission key throws at startup, not at request time. A route with no `@RequirePermission` and no explicit `@Public()` **fails closed** — a global guard rejects it. Forgetting to annotate a new endpoint yields a 403 in development, which someone notices in seconds. The opposite default yields an unprotected endpoint in production, which nobody notices until it matters.

## Escalation rules

Collected here because they are the rules most likely to be got wrong, and each has a specific failure mode.

| Rule | Why |
|---|---|
| A role may only assign a role of **strictly lower** rank. | Prevents privilege escalation. An ADMIN promoting another ADMIN then getting demoted by them is a coup with no resolution. |
| Nobody may change their own role. | Otherwise an ADMIN promotes themselves to OWNER and the rank system is theatre. |
| Ownership transfer is atomic and OWNER-initiated only. | Prevents both "zero owners" and "two owners". |
| The last OWNER cannot leave or self-demote. | An org with no owner cannot be billed, transferred, or deleted. Unrecoverable without staff intervention. |
| An invitation cannot grant OWNER. | DB constraint. Ownership is transferred deliberately, never handed out in an email. |
| A suspended member has **no** permissions, whatever their role. | Suspension is the fast lever during an incident; it must beat everything, including OWNER. |

That last one deserves emphasis: `status = 'suspended'` short-circuits the matrix entirely, before role lookup. A compromised owner account must be stoppable by another means than "hope they log out".

## Testing

These are non-negotiable and specified in [80](80-testing.md#authorization-tests):

1. **Every role × every permission.** A generated table test asserting the matrix. It fails when someone widens a role without meaning to.
2. **Cross-tenant.** For every endpoint, an actor from org A acting on a resource in org B gets 404. Generated from the route table so a new endpoint is covered the day it lands.
3. **Escalation.** Each rule above has a test proving the attempt fails.
4. **404-vs-403.** Non-member gets 404; permitted-but-forbidden gets 403. Asserted per endpoint, because getting this backwards is a silent information leak that no functional test catches.
