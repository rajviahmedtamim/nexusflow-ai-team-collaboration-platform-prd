# 10 — Authentication

**Phase 1** · Complexity: **High** · Depends on: nothing · Blocks: everything

Implements [ADR-002](01-decisions.md#adr-002-self-rolled-authentication-with-passport-and-jwt).

## Goal

Let a person prove who they are, and keep proving it, without the proof being stealable, replayable, or guessable — and without asking them to think about it. Every other module trusts this one's output completely, so a defect here is a defect everywhere.

Concretely: email/password and OAuth sign-in, verified email addresses, optional TOTP MFA, rotating refresh tokens with theft detection, and revocable sessions.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Visitor | Sign up with email and password | I can start using the product |
| 2 | Visitor | Sign up with Google or GitHub | I don't manage another password |
| 3 | New user | Verify my email | I can recover my account and be trusted |
| 4 | User | Stay signed in across days | I'm not re-authenticating constantly |
| 5 | User | Reset a forgotten password | I'm not locked out permanently |
| 6 | Security-conscious user | Enable TOTP MFA | A stolen password isn't enough |
| 7 | User | See and revoke my active sessions | I can kick out a device I lost |
| 8 | User | Sign out everywhere | I can respond to a suspected compromise |
| 9 | Existing password user | Sign in with Google on the same address | I'm not locked out or duplicated |
| 10 | Operator | Have stolen refresh tokens auto-detected | Theft is contained without user action |

## Acceptance criteria

### Registration
- **MUST** accept email, password, name.
- **MUST** reject passwords under 12 characters and any password appearing in the top-10k breached list (bundled, not an API call).
- **MUST** hash with Argon2id (`m=19456, t=2, p=1`).
- **MUST** send a verification email with a token valid for 24h.
- **MUST** return **201 with the identical body and timing** whether or not the address is already registered. See [Edge cases](#edge-cases).
- **MUST NOT** sign the user in before verification.
- **MUST** rate-limit to 3/hour per IP.

### Verification
- **MUST** consume the token atomically — a second use returns 410 `GONE`.
- **MUST** set `email_verified_at` and sign the user in.
- **MUST** allow resending, rate-limited to 3/hour per address, invalidating prior tokens.
- Unverified users **MUST** be blocked from creating orgs, accepting invites, and all writes; reading their own profile is permitted.

### Login
- **MUST** verify with Argon2id in constant time.
- **MUST** return an identical error for unknown email and wrong password — `UNAUTHENTICATED`, "Invalid email or password."
- **MUST** perform a dummy Argon2 verification when the user does not exist, so response timing does not reveal registration status.
- **MUST** return `MFA_REQUIRED` (401) with an `mfaToken` when MFA is on, and issue no session until the code is verified.
- **MUST** rate-limit to 5 per 15 min per IP+email.
- **MUST** update `last_login_at` and record the session.
- **MUST** return 403 `EMAIL_NOT_VERIFIED` for unverified accounts, with a resend affordance.

### Tokens
- **MUST** issue a 15-minute access JWT (HS256) carrying `sub`, `jti`, `iat`, `exp`.
- **MUST** issue a 30-day opaque refresh token in an `httpOnly; Secure; SameSite=Lax; Path=/api/v1/auth` cookie.
- **MUST** store only the SHA-256 hash of the refresh token.
- **MUST** rotate the refresh token on every use — the old one is marked `used_at` and never accepted again.
- **MUST**, on presentation of an already-used token, revoke the entire `family_id` and return 401 `TOKEN_REUSE_DETECTED`.
- **MUST NOT** put `org` or `role` in the access token. See [Why the token carries no org](#why-the-token-carries-no-org).

### MFA
- **MUST** use TOTP (RFC 6238), 30s step, SHA-1, 6 digits — the algorithm every authenticator app actually implements.
- **MUST** encrypt `mfa_secret` at rest (AES-256-GCM, key from env, never in the database).
- **MUST** issue 10 single-use recovery codes at enrolment, displayed exactly once, stored hashed.
- **MUST** require a valid code to *disable* MFA.
- **MUST** accept a ±1 step window (90s total) for clock skew.
- **MUST** reject a code already used within its window — otherwise a code shoulder-surfed or captured in transit is replayable for 90 seconds.

### Sessions
- **MUST** list active sessions with device, IP, approximate location, last-used, and current-session marker.
- **MUST** allow revoking one session or all others.
- Revocation **MUST** take effect within 15 minutes (access-token TTL) and immediately for refresh.
- **SHOULD** add the `jti` to the Redis denylist for immediate access revocation.

### OAuth
- **MUST** support Google and GitHub via Passport.
- **MUST** use PKCE and a signed, single-use `state` parameter.
- **MUST** link to an existing account when the verified provider email matches, and **only** when the provider asserts the email is verified. See [Edge cases](#edge-cases).
- **MUST** mark the account verified when the provider asserts verification.
- **MUST** create the user if no match exists.

## API endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `POST` | `/auth/register` | — | Create account, send verification |
| `POST` | `/auth/login` | — | Authenticate |
| `POST` | `/auth/logout` | Bearer | Revoke current session |
| `POST` | `/auth/refresh` | Cookie + CSRF | Rotate tokens |
| `POST` | `/auth/verify-email` | — | Consume verification token |
| `POST` | `/auth/verify-email/resend` | — | Resend |
| `POST` | `/auth/password/forgot` | — | Send reset link |
| `POST` | `/auth/password/reset` | — | Consume reset token |
| `POST` | `/auth/password/change` | Bearer | Change with current password |
| `POST` | `/auth/mfa/enroll` | Bearer | Begin — returns secret + QR |
| `POST` | `/auth/mfa/confirm` | Bearer | Confirm code, activate, return recovery codes |
| `POST` | `/auth/mfa/verify` | mfaToken | Complete an MFA login |
| `DELETE` | `/auth/mfa` | Bearer | Disable (requires code) |
| `POST` | `/auth/mfa/recovery/regenerate` | Bearer | New recovery codes |
| `GET` | `/auth/sessions` | Bearer | List sessions |
| `DELETE` | `/auth/sessions/:id` | Bearer | Revoke one |
| `DELETE` | `/auth/sessions` | Bearer | Revoke all others |
| `GET` | `/auth/oauth/:provider` | — | Begin OAuth |
| `GET` | `/auth/oauth/:provider/callback` | — | Complete OAuth |
| `GET` | `/auth/me` | Bearer | Current user + memberships |

### `POST /auth/register`

```json
{ "email": "ada@example.com", "password": "correct-horse-battery-staple", "name": "Ada Lovelace" }
```

```http
HTTP/1.1 201 Created
{ "data": { "message": "Check your email to verify your account.", "email": "ada@example.com" } }
```

Identical for a fresh address and an already-registered one. The account holder learns the truth from their inbox — either a verification link or a "someone tried to sign up with your address" notice.

### `POST /auth/login`

```json
{ "email": "ada@example.com", "password": "correct-horse-battery-staple" }
```

```http
HTTP/1.1 200 OK
Set-Cookie: refresh_token=…; HttpOnly; Secure; SameSite=Lax; Path=/api/v1/auth; Max-Age=2592000
Set-Cookie: csrf_token=…; Secure; SameSite=Lax; Path=/api/v1/auth; Max-Age=2592000

{
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs…",
    "expiresIn": 900,
    "user": { "id": "018f…", "name": "Ada Lovelace", "email": "ada@example.com", "avatarUrl": null },
    "memberships": [
      { "organizationId": "018f…", "slug": "acme", "name": "Acme Inc", "role": "admin" }
    ]
  }
}
```

`csrf_token` is deliberately **not** `httpOnly` — same-origin JS must read it to echo it in the `X-CSRF-Token` header. That is the double-submit pattern ([04](04-api.md#csrf)) and it is not a mistake.

MFA required:

```http
HTTP/1.1 401 Unauthorized
{
  "code": "MFA_REQUIRED",
  "title": "Multi-factor authentication required",
  "status": 401,
  "mfaToken": "eyJ…",
  "expiresIn": 300
}
```

`mfaToken` is a short-lived JWT scoped to one purpose (`aud: "mfa"`), useless for anything else. Five minutes to type six digits.

### `POST /auth/refresh`

Cookie only — no body.

```http
POST /api/v1/auth/refresh
Cookie: refresh_token=…; csrf_token=abc123
X-CSRF-Token: abc123
```

```http
HTTP/1.1 200 OK
Set-Cookie: refresh_token=<new>; …
{ "data": { "accessToken": "eyJ…", "expiresIn": 900 } }
```

Reuse detected:

```http
HTTP/1.1 401 Unauthorized
Set-Cookie: refresh_token=; Max-Age=0
{
  "code": "TOKEN_REUSE_DETECTED",
  "title": "Session revoked",
  "detail": "This session was terminated for security. Please sign in again."
}
```

## Database tables

`users`, `oauth_accounts`, `refresh_tokens`, `verification_tokens`, plus `mfa_recovery_codes`. Full DDL in [03](03-database.md#identity).

```sql
CREATE TABLE mfa_recovery_codes (
  id         uuid PRIMARY KEY,
  user_id    uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  code_hash  text NOT NULL,
  used_at    timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX mfa_recovery_codes_user_idx
  ON mfa_recovery_codes (user_id) WHERE used_at IS NULL;
```

Redis:

| Key | Value | TTL |
|---|---|---|
| `denylist:{jti}` | `1` | 900s |
| `mfa:used:{userId}:{code}` | `1` | 90s |
| `ratelimit:login:{ip}:{emailHash}` | counter | 900s |

## Validation rules

| Field | Rule |
|---|---|
| `email` | RFC 5322 subset, ≤254 chars, normalised lowercase, `citext` |
| `password` | 12–128 chars; not in the breached list; not equal to the email local-part |
| `name` | 1–100 chars, trimmed, no control characters |
| `totpCode` | Exactly 6 digits |
| `recoveryCode` | 10 chars, base32, hyphen-separated on display |

Password rules that are deliberately **absent**: no forced uppercase/digit/symbol mix, no forced expiry. Both are [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) anti-patterns — composition rules push people toward `Password1!` and rotation pushes them toward `Password2!`. Length plus a breach check is what actually correlates with resistance to real attacks.

## Error handling

| Condition | Status | Code | Body |
|---|---|---|---|
| Bad credentials | 401 | `UNAUTHENTICATED` | "Invalid email or password." |
| Unverified | 403 | `EMAIL_NOT_VERIFIED` | "Verify your email to continue." |
| MFA needed | 401 | `MFA_REQUIRED` | + `mfaToken` |
| Bad TOTP | 401 | `UNAUTHENTICATED` | "Invalid code." |
| Reused TOTP | 401 | `UNAUTHENTICATED` | "Invalid code." (identical) |
| Expired access | 401 | `TOKEN_EXPIRED` | Client refreshes silently |
| Reused refresh | 401 | `TOKEN_REUSE_DETECTED` | Family revoked |
| Expired/used verify token | 410 | `GONE` | + resend affordance |
| Weak password | 422 | `VALIDATION_FAILED` | Specific reason |
| Login rate limit | 429 | `RATE_LIMITED` | + `Retry-After` |
| Email send fails | 201 | — | Registration **succeeds**; job retries |

The last row is a deliberate decision. Email is a queued side effect ([02](02-architecture.md#background-jobs)); failing registration because Resend is slow would make signup depend on a third party's uptime. The user can resend.

"Reused TOTP" returning the same message as "bad TOTP" is also deliberate — distinguishing them tells an attacker who captured a code that they were *almost* right, and that the code was real.

## UI flow

```mermaid
stateDiagram-v2
    [*] --> Landing
    Landing --> Register
    Landing --> Login
    Landing --> OAuth: Google / GitHub

    Register --> CheckEmail: 201
    CheckEmail --> Verified: link clicked
    Verified --> Onboarding

    Login --> MFAPrompt: MFA_REQUIRED
    Login --> Dashboard: 200
    Login --> ResendPrompt: EMAIL_NOT_VERIFIED
    MFAPrompt --> Dashboard: valid code
    MFAPrompt --> RecoveryPrompt: lost device
    RecoveryPrompt --> Dashboard: valid recovery code

    OAuth --> Consent
    Consent --> Dashboard: linked or created
    Consent --> LinkConflict: unverified email collision
    LinkConflict --> CheckEmail: must verify first

    Login --> Forgot
    Forgot --> CheckEmail
    CheckEmail --> ResetForm: link clicked
    ResetForm --> Login: password set

    Onboarding --> CreateOrg
    Onboarding --> AcceptInvite: arrived via invite
    CreateOrg --> Dashboard
    AcceptInvite --> Dashboard
```

Screen notes:

- **Register / Login** — single card, centred, ≤440px. OAuth buttons **above** the email form: most users take that path, and putting it second makes them scan past what they want. Password field has a reveal toggle and a live strength meter driven by `zxcvbn`, not a regex — a regex meter tells people `P@ssw0rd!` is strong, which it is not.
- **Check email** — dead-end screen with a resend button on a 60s cooldown. Shows the address so a typo is visible.
- **MFA prompt** — six single-character inputs with paste handling (people paste from a password manager), auto-advance, and auto-submit on the sixth. "Use a recovery code" link below.
- **Sessions** — table, current session badged and non-revocable, "Sign out everywhere else" as a destructive-styled button with confirmation.

Loading, empty, and error states per [40](40-uiux.md).

## Edge cases

Each of these is a real failure mode with a specific, non-obvious resolution.

### Registering an existing address

**Do not** return "email already in use". That is a **user enumeration oracle** — an attacker can test any address against your product and learn who your customers are. For a workplace tool that leaks the employer relationship.

Instead: return 201 with the same body, and send the existing account a *different* email — "someone tried to sign up with your address; sign in, or reset your password if that wasn't you." The legitimate owner is informed; the attacker learns nothing.

The response must also match in **timing**. If the existing-user path skips the Argon2 hash, it returns in 5ms while a real signup takes 300ms, and the timing is the oracle. Perform equivalent work on both paths.

### OAuth email collides with an unverified password account

The dangerous one. Ada registers with `ada@example.com` but never verifies. Mallory then signs in with Google for `ada@example.com` — an address Mallory controls at Google but Ada merely typed.

- If we link → Mallory takes over Ada's account.
- If we create a second user → two users, one address, and `citext` unique blocks it anyway.

**Resolution:** link **only** when the provider asserts `email_verified = true` **and** our account is already verified. Otherwise, do not link. Send the address a verification email and hold the OAuth flow at a "verify your email to link this account" screen. Whoever controls the mailbox wins — which is the correct authority.

Note that this rule also means we trust `email_verified` from Google and GitHub. Both are reliable; a provider that does not assert verification (or asserts it loosely) must not be added to the allowlist without revisiting this.

### OAuth email collides with a verified password account

Link them. Ada verified the address, proving control; Google asserts the same address. Both point at the same human. Create an `oauth_accounts` row and log her in. Notify by email that a new sign-in method was added — if it wasn't her, she needs to know now.

### OAuth provider returns no email

GitHub allows private addresses. Request the `user:email` scope and read the primary verified address from the API. If still absent, we cannot identify or contact the user: fail the flow with a message explaining they must make an email public or use another method.

### User forgets password *and* loses MFA device

Password reset **MUST NOT** bypass MFA. If it did, MFA would be decorative — an attacker with mailbox access would simply reset the password and walk in.

The ladder is: recovery codes → (v1 ends here) → support with identity verification. Documented on the MFA setup screen *before* enrolment, so nobody is surprised. Account recovery for a user with neither password nor MFA nor recovery codes is out of scope for v1 and requires manual staff action.

### Refresh during concurrent requests

Five tabs wake up, all see a 401, all refresh at once. Rotation means the first succeeds and the other four present a now-used token — which is indistinguishable from theft, so we revoke the family and log everyone out. Correct security, terrible product.

**Resolution:** a **10-second grace window**. A token used within 10s of its own rotation returns the *same* new token rather than triggering revocation. Beyond that window, reuse is treated as theft.

Ten seconds is not arbitrary: it is far longer than the ~1s in which a legitimate multi-tab race resolves, and far shorter than any realistic exfiltrate-and-replay cycle. It also requires the client to serialise refreshes through a single in-flight promise — the grace window is a backstop for the race the client failed to prevent, not a licence to ignore it.

### Password changed while other sessions are live

Revoke every refresh token except the current one, and denylist their access `jti`s. Changing a password is what a user does when they suspect compromise; leaving other sessions alive defeats the entire point of the action.

### Clock skew on TOTP

Accept ±1 step (90s total). Wider windows meaningfully weaken the factor — at ±5 steps a code is valid for five minutes, which is long enough to phish, relay, and use.

### Deleted user's tokens

`ON DELETE CASCADE` drops the refresh rows, so refresh fails immediately. Access tokens remain cryptographically valid until expiry — the 15-minute blast radius from [ADR-002](01-decisions.md#adr-002-self-rolled-authentication-with-passport-and-jwt). Deletion adds every live `jti` to the denylist to close it now.

### Redis down during login

Rate limiting fails **open** ([04](04-api.md#rate-limiting)) — logins proceed unthrottled. Accepted: brief exposure to brute force beats a total auth outage, and Argon2's cost already makes online brute force impractical.

The `jti` denylist also fails open, which is a real (bounded) window where a revoked token still works for up to 15 minutes. Accepted for the same reason, and it is why the denylist is a *supplement* to short token lifetimes rather than the mechanism.

## Permissions

Public: register, login, refresh, verify, forgot/reset, OAuth.
Authenticated, self only: logout, password change, MFA, sessions, `/auth/me`.

No org role applies — this module runs before tenancy exists. See [05](05-permissions.md).

## Why the token carries no org

Tempting: put `org` and `role` in the JWT and skip the membership lookup per request. Rejected for three reasons, in increasing order of severity:

1. **Multi-org users switch context.** A user in three orgs would need three tokens, or a re-issue per switch.
2. **Role changes wouldn't take effect.** Demote an admin and they keep admin rights for up to 15 minutes — because the claim is in a token we cannot retract. Fifteen minutes of unintended admin during an incident is exactly when it matters.
3. **Revocation wouldn't take effect.** Same window, worse consequence.

So the token proves *identity only*. Organization comes from the `X-Organization-Id` header ([04](04-api.md#tenancy-in-requests)) and role from a membership lookup, cached 5 minutes in Redis with explicit invalidation on membership write. The lookup costs a Redis `GET` on a path that already touches Redis.

## Future improvements

| Improvement | Trigger |
|---|---|
| WebAuthn / passkeys | Once browser support and user familiarity justify it. Phishing-resistant in a way TOTP is not — the correct long-term default. |
| SAML / SCIM | First enterprise buyer |
| Device trust ("remember this device 30 days") | MFA friction complaints |
| Impossible-travel detection | Enough sessions to make geo-IP signal meaningful |
| Passwordless magic links | If signup conversion is poor |
| Argon2 parameter re-tuning on login | Annual; re-hash transparently at next successful login |
| Recovery via a trusted org admin | Support burden from lockouts |
