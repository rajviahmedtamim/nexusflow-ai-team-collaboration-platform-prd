# 23 — Billing

**Phase 9** · Complexity: **High** · Depends on: [11 Organizations](11-organizations.md) · Blocks: nothing

Implements [ADR-009](01-decisions.md#adr-009-stripe-checkout-and-the-customer-portal-not-a-custom-billing-ui).

## Goal

Take money reliably, grant exactly what was paid for, and never — under any circumstance — bill someone incorrectly or lock a paying customer out of their own data.

Billing bugs are the worst class of bug in a SaaS product. A broken board is annoying; a wrong charge is a chargeback, a support escalation, a refund, and a customer who tells other people. The design here is deliberately conservative: Stripe owns the money, we own a read-only projection, and a reconciliation job assumes we got it wrong.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Owner | Upgrade to a paid plan | I get more seats and features |
| 2 | Owner | See what I'll be charged before I pay | No surprises |
| 3 | Owner | Update my card | Payment doesn't fail |
| 4 | Owner | Cancel | I'm not trapped |
| 5 | Owner | Download invoices | Accounting needs them |
| 6 | Admin | See the plan and limits | I know why I can't invite people |
| 7 | Owner | Not lose data if payment fails | A failed card isn't a catastrophe |
| 8 | Owner | Add seats mid-cycle and pay pro rata | Fairness |
| 9 | Operator | Never double-charge on a duplicate webhook | Obviously |

## Plans

| | Free | Pro | Business |
|---|---|---|---|
| **Price** | $0 | $12/user/mo | $24/user/mo |
| Members | 5 | 25 | Unlimited |
| Projects | 3 | Unlimited | Unlimited |
| Tasks | 500 | Unlimited | Unlimited |
| Storage | 1 GB | 50 GB | 500 GB |
| AI cap | $2/mo | $25/mo | $100/mo |
| Private projects | — | ✓ | ✓ |
| Analytics | Project only | Full | Full |
| Audit log | 7 days | 90 days | Unlimited |
| Export | — | ✓ | ✓ |
| Support | Community | Email | Priority |

Per-seat, monthly, billed in arrears on usage. Annual billing is [a future improvement](#future-improvements).

**Free is genuinely usable**, not a crippled trial. An individual developer ([00](00-overview.md#target-users)) should be able to run their projects on it forever. Free users are the top of the funnel and the source of word-of-mouth; a Free tier designed to be annoying converts nobody and generates hostility.

## Entitlements

The read path for every limit check in the product.

**Entitlements read our `subscriptions` table, never Stripe's API** ([ADR-009](01-decisions.md#adr-009-stripe-checkout-and-the-customer-portal-not-a-custom-billing-ui)).

```ts
const PLAN_LIMITS = {
  free:     { members: 5,   projects: 3,        tasks: 500,      storageBytes: 1_073_741_824,   aiCapMicros: 2_000_000 },
  pro:      { members: 25,  projects: Infinity, tasks: Infinity, storageBytes: 53_687_091_200,  aiCapMicros: 25_000_000 },
  business: { members: Infinity, projects: Infinity, tasks: Infinity, storageBytes: 536_870_912_000, aiCapMicros: 100_000_000 },
} as const;
```

Cached 5 minutes in Redis, invalidated on any `subscriptions` write.

Calling Stripe per request would add a third-party network hop to every invite, upload, and AI call — coupling our availability to theirs, and turning a Stripe outage into a total product outage. Our table is a projection of Stripe's state, kept honest by webhooks and by the [reconciliation job](#reconciliation).

### Status → access

| Stripe status | Access |
|---|---|
| `trialing` | Full plan |
| `active` | Full plan |
| `past_due` | **Full plan.** See [Dunning](#dunning). |
| `unpaid` | Read-only |
| `canceled` | Free tier limits |
| `incomplete` | Free tier limits |

`past_due` keeping full access is deliberate and it is the most important row in this table. See [Dunning](#dunning).

## Webhooks

The critical path. If webhooks break, entitlements drift from reality and someone pays for something they cannot use — or uses something they did not pay for.

### Idempotency

**Stripe will deliver duplicates.** Not "might" — at-least-once delivery is their documented contract, and a network blip during our response guarantees a redelivery of an event we already processed.

The mechanism is a unique constraint, not a check ([03](03-database.md#billing)):

```ts
async handleWebhook(rawBody: Buffer, signature: string) {
  const event = stripe.webhooks.constructEvent(rawBody, signature, secret);

  try {
    await db.webhookEvents.create({
      data: { provider: 'stripe', externalId: event.id, type: event.type, payload: event },
    });
  } catch (e) {
    if (isUniqueViolation(e)) return { received: true };   // already seen — stop
    throw e;
  }

  await this.process(event);
  await db.webhookEvents.update({
    where: { provider_externalId: { provider: 'stripe', externalId: event.id } },
    data: { processedAt: new Date() },
  });
  return { received: true };
}
```

The insert **is** the lock. A `SELECT`-then-`INSERT` is a time-of-check-to-time-of-use race: two concurrent deliveries both find nothing and both process. The unique constraint is atomic and has no window — one insert wins, the other raises, and the raise is the signal.

### Signature verification

`constructEvent` verifies the signature against the **raw body**. This requires disabling body parsing on the webhook route specifically:

```ts
// main.ts — MUST come before the global JSON parser
app.use('/api/v1/webhooks/stripe', express.raw({ type: 'application/json' }));
```

Getting this wrong produces a signature failure on every event that looks like a misconfigured secret and is actually a parsed-then-restringified body with different bytes. It costs an afternoon, every time.

Without verification, the endpoint is a public API for granting yourself a Business plan.

### Events handled

| Event | Action |
|---|---|
| `checkout.session.completed` | Create/update subscription; grant plan |
| `customer.subscription.created` | Sync |
| `customer.subscription.updated` | Sync plan, seats, status, period |
| `customer.subscription.deleted` | Revert to free |
| `invoice.paid` | Record; clear `past_due` |
| `invoice.payment_failed` | Mark `past_due`; start dunning |
| `invoice.finalized` | Record for the invoice list |
| `customer.subscription.trial_will_end` | Notify owner (3 days out) |

Unknown events return 200 without processing. Returning 4xx on an event we do not handle makes Stripe retry it forever and eventually disable the endpoint — taking the events we *do* handle with it.

### Ordering

Webhooks arrive **out of order**. `customer.subscription.updated` for a change at 10:00 can land after one for 10:05.

Guard on Stripe's own timestamp:

```sql
UPDATE subscriptions
SET plan = $1, status = $2, seats = $3, updated_at = to_timestamp($4)
WHERE stripe_subscription_id = $5
  AND updated_at < to_timestamp($4);   -- ignore stale events
```

Without the guard, a late-arriving old event overwrites newer state — and a customer who upgraded then added seats silently loses the seats.

## Dunning

The most consequential product decision in this module.

When a card fails, the temptation is to cut access immediately. **Do not.** Most failures are expired cards, a bank's fraud filter, or a full balance — not deadbeats. Cutting off a paying customer over a card that expired is how you lose a customer who wanted to pay you.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> PastDue: payment_failed
    PastDue --> Active: invoice.paid

    state PastDue {
        [*] --> Day0: full access
        Day0 --> Day3: email + banner
        Day3 --> Day7: email + banner
        Day7 --> Day14: email + banner
        Day14 --> [*]
    }

    PastDue --> Unpaid: 14 days elapsed
    Unpaid --> Active: paid
    Unpaid --> Canceled: 30 more days

    note right of PastDue
        Full access for 14 days.
        Stripe retries on its
        smart schedule.
    end note

    note right of Unpaid
        Read-only. Data intact.
        Never deleted.
    end note
```

| Day | Access | Action |
|---|---|---|
| 0 | Full | Email owner. In-app banner. Stripe retries. |
| 3 | Full | Second email. Banner escalates. |
| 7 | Full | Third email, to owner **and** admins. |
| 14 | **Read-only** | Final email. Prominent banner. |
| 44 | Read-only | Subscription cancels. Data retained. |
| — | — | **Data is never deleted for non-payment.** |

Read-only, not locked out. A customer who cannot export their own data is a customer writing an angry post about it, and rightly. Read-only creates urgency without hostage-taking.

That last row is a commitment: **non-payment never destroys data.** If they come back in six months, it is all there. The cost of storing a dead org's rows is a rounding error against the reputational cost of "they deleted our data because a card expired."

## Reconciliation

Webhooks fail. An endpoint is down, a deploy drops one, a bug swallows an exception. When that happens, entitlements silently drift — and nobody notices, because nothing errors.

The daily `stripe-sync` job assumes this has happened:

```mermaid
sequenceDiagram
    participant Cron
    participant J as stripe-sync
    participant DB
    participant S as Stripe

    Cron->>J: daily 03:00 UTC
    J->>S: list all subscriptions
    J->>DB: SELECT * FROM subscriptions
    loop each
        alt Stripe has it, we don't
            J->>DB: INSERT (missed webhook)
            J->>J: alert
        else state differs
            J->>DB: UPDATE to Stripe's truth
            J->>J: alert
        else we have it, Stripe doesn't
            J->>DB: mark canceled
            J->>J: alert
        end
    end
    J->>J: report drift count
```

**Every discrepancy alerts.** Reconciliation is not a routine correction step — it is a *detector*. A silent auto-fix would mask a broken webhook handler for months while the job quietly patched it up nightly. Drift is a bug report; the fix is a side effect.

Stripe is always the winner. It has the money.

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `GET` | `/billing` | `billing.read` | Plan, usage, status |
| `POST` | `/billing/checkout` | `billing.manage` | Checkout session |
| `POST` | `/billing/portal` | `billing.manage` | Portal session |
| `GET` | `/billing/invoices` | `billing.invoices.read` | Invoice list |
| `GET` | `/billing/preview` | `billing.manage` | Proration preview |
| `POST` | `/webhooks/stripe` | — (signature) | Webhook receiver |

Six endpoints. There is no "change plan", "cancel", or "update card" — Stripe's Portal owns all of it ([ADR-009](01-decisions.md#adr-009-stripe-checkout-and-the-customer-portal-not-a-custom-billing-ui)). Rebuilding those flows means owning SCA, 3DS, and every card edge case, to produce a worse version of a page Stripe maintains.

### `GET /billing`

```json
{
  "data": {
    "plan": "pro",
    "status": "active",
    "seats": 9,
    "pricePerSeatMicros": 12000000,
    "currency": "usd",
    "currentPeriodEnd": "2026-08-15T09:00:00.000Z",
    "cancelAtPeriodEnd": false,
    "trialEndsAt": null,
    "usage": {
      "members":  { "used": 9,          "limit": 25 },
      "projects": { "used": 4,          "limit": null },
      "tasks":    { "used": 312,        "limit": null },
      "storage":  { "usedBytes": 2147483648, "limitBytes": 53687091200 },
      "ai":       { "usedMicros": 1840000,   "capMicros": 25000000 }
    },
    "nextInvoice": { "amountMicros": 108000000, "date": "2026-08-15T09:00:00.000Z" }
  }
}
```

`limit: null` means unlimited. Not `-1` (a magic number someone will render as "-1 projects remaining"), not `Infinity` (not valid JSON — it serialises to `null` anyway, so make that explicit rather than accidental).

### `POST /billing/checkout`

```json
{ "plan": "pro", "seats": 9 }
```

```json
{ "data": { "url": "https://checkout.stripe.com/c/pay/cs_…", "expiresAt": "2026-07-16T15:30:00.000Z" } }
```

Client redirects. Stripe handles payment. The user returns to `/settings/billing?session_id=…`, which shows a pending state until `checkout.session.completed` lands — **the redirect is not proof of payment**, the webhook is. Granting the plan on the return URL means anyone who can construct that URL gets a free upgrade.

### `GET /billing/preview`

```http
GET /api/v1/billing/preview?plan=business&seats=12
```

```json
{
  "data": {
    "immediateChargeMicros": 84000000,
    "nextInvoiceMicros": 288000000,
    "prorationDate": "2026-07-16T14:30:00.000Z",
    "lines": [
      { "description": "Unused time on Pro (9 seats)",  "amountMicros": -36000000 },
      { "description": "Remaining time on Business (12 seats)", "amountMicros": 120000000 }
    ]
  }
}
```

From Stripe's upcoming-invoice API — not computed by us. Proration maths is where billing bugs live: partial months, mid-cycle seat changes, plan changes on the day of renewal. Stripe already solved it; reimplementing it means owning the arithmetic that decides what someone is charged.

Showing the number before the click is what "no surprises" means.

## Seats

Seats = **active members**, counted at change time.

| Event | Action |
|---|---|
| Member joins | `subscriptions.seats++`, update Stripe, prorate |
| Member removed | `seats--`, update Stripe, credit next invoice |
| Member suspended | **No change.** See below. |
| Invite sent | No change — seats count members, not invites |
| Invite accepted | `seats++` |

Suspended members still occupy a seat. Suspension is a temporary security measure ([05](05-permissions.md#escalation-rules)), often for hours; billing churn on a temporary state creates proration noise on the invoice and invites gaming (suspend everyone on the 1st, unsuspend on the 2nd).

Seat limits are enforced at **invite time**, not acceptance ([11](11-organizations.md)) — telling someone their invite failed after they clicked the link is a bad experience for a person who has done nothing wrong.

## Database tables

`subscriptions`, `invoices`, `webhook_events`. DDL in [03](03-database.md#billing).

`webhook_events.payload` stores the full event. When billing goes wrong at 2am, the raw event is the only ground truth about what Stripe actually told us — as opposed to what we think it told us. Storage is trivial; the debugging value is not.

## Validation rules

| Field | Rule |
|---|---|
| `plan` | `pro` \| `business` (never `free` — that's a cancellation, via the Portal) |
| `seats` | ≥ current active member count, ≤ 1000 |
| `sessionId` | Stripe format, belongs to this org |
| Webhook signature | Valid against the raw body |

## Error handling

| Condition | Status | Code | Behaviour |
|---|---|---|---|
| Non-owner attempts manage | 403 | `FORBIDDEN` | `billing.manage` is OWNER-only |
| Stripe down (checkout) | 503 | `UPSTREAM_UNAVAILABLE` | **Existing entitlements unaffected** |
| Bad webhook signature | 400 | — | Log + alert. Possible attack. |
| Duplicate webhook | 200 | — | Short-circuit on unique violation |
| Unknown webhook type | 200 | — | Ignore. Never 4xx — it triggers endless retries. |
| Webhook processing throws | 500 | — | Stripe retries on its schedule |
| Seats below current members | 422 | `VALIDATION_FAILED` | — |
| Downgrade below usage | 200 | — | Grace period ([11](11-organizations.md#edge-cases)) |
| Checkout expired | 410 | `GONE` | Start again |

The Stripe-down row is the payoff of reading entitlements from our own table: Stripe having a bad day means nobody can *buy*, and everybody who already bought keeps working.

## UI flow

```mermaid
stateDiagram-v2
    [*] --> BillingPage
    BillingPage --> PlanCompare: upgrade
    PlanCompare --> Preview: select
    Preview --> Checkout: confirm
    Checkout --> Pending: return
    Pending --> BillingPage: webhook lands
    Pending --> Timeout: >60s
    Timeout --> Support

    BillingPage --> Portal: manage
    Portal --> BillingPage: return

    BillingPage --> Invoices
    Invoices --> StripeHosted: view

    [*] --> PastDueBanner: payment failed
    PastDueBanner --> Portal: update card
```

### Billing page

```
┌───────────────────────────────────────────────────────────┐
│  Billing                                                  │
├───────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐  │
│  │  Pro · 9 seats                    $108.00 / month   │  │
│  │  Renews Aug 15, 2026                                │  │
│  │  [Manage subscription]  [Compare plans]             │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                           │
│  Usage this period                                        │
│    Members    ████████░░░░░░░░░░░░  9 / 25                │
│    Storage    █░░░░░░░░░░░░░░░░░░░  2.0 GB / 50 GB        │
│    AI         █░░░░░░░░░░░░░░░░░░░  $1.84 / $25.00        │
│    Projects   4 · unlimited                               │
│                                                           │
│  Invoices                                                 │
│    Jul 15  $108.00  Paid   [PDF]                          │
│    Jun 15  $ 96.00  Paid   [PDF]                          │
└───────────────────────────────────────────────────────────┘
```

### Past-due banner

```
┌───────────────────────────────────────────────────────────┐
│ ⚠ Your payment didn't go through. Update your card by     │
│   Jul 30 to keep full access.        [Update card →]      │
└───────────────────────────────────────────────────────────┘
```

Tone matters here more than anywhere else in the product. This is almost always an expired card, not a refusal to pay. "Your payment didn't go through" is a neutral fact; "Your account is delinquent" reads as an accusation aimed at someone who did nothing wrong and will fix it in thirty seconds.

The date is concrete. "Soon" makes people guess.

### Pending state

After returning from Checkout, poll `GET /billing` every 2s for up to 60s. Almost always the webhook lands in <3s.

If it does not, show: "Payment received — we're activating your plan. This usually takes a few seconds." **Never** an error. The customer's money left their account; telling them something failed is wrong and terrifying. If 60s passes, show a support link and alert us — because at that point *we* have a problem, not them.

## Edge cases

### Webhook arrives before the Checkout redirect

Common — Stripe's webhook often beats the browser redirect. The subscription is already active when the user lands. The pending state resolves on the first poll. Handle it by making the return page read state rather than transition state.

### Customer pays, webhook never arrives

Reconciliation catches it within 24h and alerts. Meanwhile the customer is on the old plan having paid for the new one — which is why the 60s timeout alerts immediately rather than waiting for the nightly job. This is the worst-feeling failure in the module and it gets the loudest alarm.

### Downgrade below current usage

12 members downgrading to Free (limit 5). Do not auto-remove 7 people ([11](11-organizations.md#edge-cases)) — 7-day grace, read-only, banner. After 7 days without action, revert to Pro and bill, with the warning given at day 0.

### Card fails at renewal for an org that is actively working

`past_due` → **full access for 14 days**. Stripe's smart retries recover most of these without anyone noticing. See [Dunning](#dunning).

### Two owners? Two checkouts?

There is exactly one OWNER ([05](05-permissions.md)) and only they can manage billing. Two concurrent checkout sessions from the same person are handled by Stripe — the second supersedes the first; only one subscription results.

### Subscription cancelled in the Stripe dashboard directly

`customer.subscription.deleted` fires, we revert to free. The dashboard and the API are the same system, so manual actions flow through the same webhooks. This is a reason to prefer Stripe's own tooling over a custom admin UI for refunds ([22](22-admin.md#future-improvements)).

### Refund

Issued in Stripe. `charge.refunded` is not handled in v1 — refunds are rare, manual, and staff-initiated, so the operator knows to adjust the subscription if needed. Automating a path used twice a year is how you get an untested code path in the billing system.

### Org deleted with an active subscription

Cancel at period end, not immediately ([11](11-organizations.md#edge-cases)). They paid through the period, and restore-within-30-days must not require re-purchase.

### Seats change during a failed payment

Seat updates still push to Stripe while `past_due`. The next invoice reflects reality. Freezing seats during dunning means a customer who fixes their card gets billed for a headcount that is weeks stale.

## Testing

Billing gets the most rigorous testing in the product ([80](80-testing.md)) because its bugs cost money and trust:

1. **Every webhook type**, using Stripe's fixture events.
2. **Duplicate delivery** — send the same event twice, assert exactly one effect.
3. **Out-of-order delivery** — send a newer event then an older one, assert the older is ignored.
4. **Signature failure** — assert 400 and an alert.
5. **Full dunning timeline** — clock-advanced through day 0 → 44, asserting access at each step.
6. **Reconciliation drift** — corrupt our table, run the job, assert repair *and* alert.
7. **Proration** — against Stripe's test mode, not our arithmetic.

Test mode end-to-end in CI. Never hit live Stripe from a test.

## Permissions

See [05](05-permissions.md#analytics-and-billing).

`billing.manage` is **OWNER-only**. `billing.read` extends to ADMIN — an admin should see why invites are blocked without being able to cancel the company's subscription.

## Future improvements

| Improvement | Trigger |
|---|---|
| Annual billing (2 months free) | Cash-flow value; standard expectation |
| Usage-based AI billing above the cap | If AI caps block real work |
| Coupons / promo codes | Marketing |
| Tax handling (Stripe Tax) | Before EU B2C sales — a legal requirement, not a feature |
| Multi-currency | Non-USD demand |
| Invoicing / purchase orders | Enterprise; they will not use a card |
| `charge.refunded` handling | If refunds stop being rare |
| Self-serve seat management outside the Portal | If the Portal proves confusing |
