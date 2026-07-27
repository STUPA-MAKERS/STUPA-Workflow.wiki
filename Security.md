# Security

This page describes only the security controls already in place. It does not
describe planned work. The external Nginx Proxy Manager terminates TLS. The app
speaks plain HTTP internally. The app trusts `X-Forwarded-*` headers only from
`FORWARDED_ALLOW_IPS`. The default value is `127.0.0.1`. Never set this value to
`*`.

## Authentication

The platform supports two identity types. Both use `app/modules/auth/`.

**OIDC/Keycloak (members).** The platform uses the Authorization Code flow with
PKCE (S256). The `/auth/login` route creates `code_verifier`, `state`, and
`nonce` values. It stores these values in a signed transaction cookie with a
10-minute TTL. The `/auth/callback` route checks `state` against the cookie
value. It then exchanges the code and verifies the `id_token` with RS256 over
JWKS. The verification checks `aud`, `iss`, `exp`, and `nonce`. The JWKS client
caches keys and refreshes them when it sees an unknown `kid`. The route then
creates a server session and sets the session cookie. Logout uses the
RP-initiated flow with `id_token_hint`.

**Magic link (applicants).** The system generates the token with
`secrets.token_urlsafe(32)`. The database stores only
`HMAC-SHA256(MAGIC_LINK_SECRET, token)`, never the plain token. Verification
uses `hmac.compare_digest` for a constant-time check. Each token is single-use
through an atomic `WHERE used_at IS NULL` check. A token binds to exactly one
`application_id` and one scope, either `edit` or `view`. The token travels in
the URL fragment. The frontend posts the token to `/auth/magic-link/verify` and
receives an HttpOnly cookie in return.

## Sessions

The platform signs cookies with `itsdangerous` (`URLSafeTimedSerializer`). The
check on load runs in constant time.

- **Principal session** (OIDC) — An opaque server-side SID lives in the
  `auth_session` table. The cookie holds only the signed SID. The cookie is
  HttpOnly. It is `Secure` when `COOKIE_SECURE` is set. It uses `SameSite=Lax`.
  The TTL is `SESSION_TTL_HOURS`.
- **Applicant token** (magic link) — The token is signed. It binds to an
  application ID and a scope.
- **OIDC transaction** — The session is ephemeral. It uses only a signed
  cookie, with a 10-minute TTL.

## RBAC

Roles, permissions, and time-bound assignments live in the database, in the
`role`, `role_permission`, `role_assignment`, and `group_mapping` tables. The
`resolve_principal()` function collects valid assignments within the time
window `valid_from ≤ now < valid_until`. It can also add roles from OIDC
group-to-role mappings. It then aggregates the permissions. Migration 0002
defines the default roles: admin, member, manager, protocol, and finance.

The platform enforces RBAC with FastAPI dependencies, not decorators:

- `require_principal(*perms)` — returns 401 without a principal, and 403
  without the permission
- `require_group(group)` — checks group membership
- `require_applicant(scope)` — checks the magic link scope, either `edit` or
  `view`

### Permission Catalog

The `app/shared/permissions.py` file holds the authoritative permission
catalog. It covers these areas.

**Applications** — `application.read`, `application.read_all`,
`application.create`, `application.transition`,
`application.force_status` (moves an application into any state directly and
bypasses the flow guards, an action the audit log always records),
`application.manage`, `application.edit_any`, `application.export`.

**Forms and flows** — `form.configure`, `flow.configure`.

**Votes** — `vote.cast` (only a human uses this, through the ballot endpoint,
never an API token), `vote.manage`.

**Meetings and protocols** — `meeting.manage`,
`meeting.view_all` (a global read-only permission across every Gremium),
`meeting.delete_finalized`, `protocol.finalize`.

**Budget** — `budget.view`, `budget.structure` (tree, fiscal year,
allocations), `budget.book` (bookings, transfers),
`budget.reconcile_ignore` (ignores a staged bank statement line), `budget.export`.

**Accounts** — `account.manage`.

**Webhooks and audit** — `webhook.manage`, `audit.read`, `audit.verify`,
`audit.revert` (reverts a config change from the audit log, a destructive
action that is admin-only by default).

**Privacy** — `privacy.manage`: GDPR erasure requests, principal and
application deletion, the subject-access export, and the retention setting.

**Per-page admin permissions** (granular, since migration 0026):
- `admin.site` — site configuration
- `admin.gremien` — Gremium management
- `admin.types` — application types
- `admin.types_delete` — deletes an application type (separate from
  `admin.types`, because a form and a flow hang on the type)
- `admin.roles` — role definitions
- `admin.users` — users and role assignments
- `admin.group_mappings` — IdP groups to roles
- `admin.gremium_roles` — Gremium-specific roles
- `admin.delegations` — delegations and substitutes
- `admin.deadlines` — deadline policies
- `admin.notifications` — notification configuration

**MCP** — `mcp.use`: OAuth token for agents. An admin can assign this
permission directly. Admins also bypass this check.

## Public Endpoint Hardening

`POST /applications` and the magic link routes are the only unprotected entry
points. The `app/modules/antiabuse/` module hardens both.

- **ALTCHA (proof of work).** `GET /altcha/challenge` returns a challenge
  signed with HMAC-SHA256. The `require_altcha()` function verifies the
  solution in constant time. It also blocks replay with `SET NX` in Redis,
  with an in-memory fallback. The platform uses real HMAC signing, not a stub.
- **Rate limit (Redis).** The limit applies per IP address and per email
  address, and an admin can configure it. For example, the magic link limit is
  5 per hour per IP and 3 per hour per email address. The application limit is
  10 per hour per IP. A blocked request gets a 429 status with a
  `Retry-After` header.
- **Body cap.** The platform checks `Content-Length` before it runs the
  handler and returns 413 when the body is too large. This check adds to the
  nginx `client_max_body_size` limit.

## Input Validation and Hardening

**JsonLogic nesting.** The `visibleIf` and `compute` expressions in form
fields, and in guard and action expressions, run through a dedicated evaluator
in `app/shared/jsonlogic.py`. This evaluator caps recursion depth at
`_MAX_DEPTH = 64`. The cap blocks a `RecursionError` from a deeply nested
input.

**Form validation patterns (ReDoS).** An admin can write regex patterns for
form field validation. These patterns run synchronously against anonymous
answer input, in `app/shared/config_schemas.py`. The platform applies these
limits:
- **Length.** The pattern must not exceed 200 characters (`_MAX_PATTERN_LEN`).
- **Nested unbounded quantifiers.** The platform rejects a pattern with
  catastrophic backtracking, for example `(a+)+`, at save time. A best-effort
  ReDoS detector checks this with `re._parser`.

## Outbound Webhooks: SSRF Defense

A webhook is an HTTP POST call to any URL, handled in
`app/modules/webhooks/ssrf.py`. Before each send, the platform checks three
control points.

1. **Scheme** — The platform allows only `http` or `https`.
2. **Allowlist** (optional) — The host must appear in the per-webhook
   allowlist.
3. **Target IP** — The resolved IP, across all A and AAAA records, must not be
   a non-global address.
   - The platform blocks private, loopback, link-local, multicast, reserved,
     and unspecified addresses. This also blocks `169.254.169.254`, the EC2
     metadata address.
   - The platform unwraps IPv4-in-IPv6 mappings before this check. This covers
     `::ffff:a.b.c.d`, the `2002:a.b.c.d::/16` range, and the NAT64 prefix
     `64:ff9b::/96`. Unwrapping lets the check find the real internal IPv4
     address.

**DNS rebinding** — The worker resolves the host name right before it sends
the POST request, at send time. It checks every record it gets back. A single
internal record blocks the send. A TOCTOU gap remains between resolution and
the TCP connect step. The worker egress policy, an IP filter, forms the second
line of defense.

**IP pinning** — The `pin_url()` function embeds the validated target IP in
the URL. The platform still sends the original `Host` header, for routing and
TLS SNI. The client connects to the checked IP literal instead of resolving
the host name again.

## Webhook Signing

The platform signs webhooks with HMAC-SHA256, in
`app/modules/webhooks/signing.py`.

- **Headers** — `X-Signature: sha256=<hexdigest>`, `X-Timestamp` in Unix
  seconds, and `X-Webhook-Event` with the event name.
- **Signature input** — The platform signs `"{timestamp}.{body}"`, with the
  body as canonical JSON. The timestamp is part of the signed input, so this
  design blocks replay. An attacker cannot replay a captured body with a fresh
  timestamp. This follows the Stripe scheme.
- **Verification** — The platform compares the HMAC in constant time. It
  never logs or outputs the per-webhook `secret`.

## File Scans: ClamAV

The platform scans every uploaded attachment with ClamAV, in
`app/modules/files/scanner.py`. This behavior depends on the
`clamav_enabled` and `clamav_host` settings.

- **Scanner** — The `ClamdScanner` class connects to `clamd` over INSTREAM
  (TCP) and respects a timeout.
- **Protocol** — The `VirusScanner` interface abstracts the transport layer.
  Tests use stubs for this interface.
- **Verdict** — The result is a `clean` boolean, plus an optional signature
  name when the scan finds a threat.
- **Fail closed** (production) — When `clamd` is unreachable, or the scan
  fails, the platform blocks the file. The worker retries the scan later. In
  development, without a `clamav_host` value, the scan stays off.

## Audit

The audit log is an append-only hash chain, `sha256(prev || canonical)`. An
advisory lock serializes writes to the chain. A database trigger blocks
UPDATE, DELETE, and TRUNCATE at the database level, since migration 0006. The
`audit_writer` role gets only INSERT and SELECT rights. `GET
/admin/audit/verify` lets an admin verify the chain. The log holds no personal
data.

**Audited mutations** (examples, not a full list):
- `application_created`, `application_updated`, `status_changed`
- `budget_reserved`, `budget_booked` — changes to budget data
- `protocol_finalized`, `vote_opened`, `vote_closed`
- All changes to role assignments, delegations, and configuration

**Vote read scoping** — `GET /votes/{id}` limits reads to the vote read
scope. Only meeting members, meeting participants, or a principal with the
`vote.manage` permission can read a vote. A member of one Gremium cannot read
a vote that belongs to another Gremium, and gets a 403 response.

## Additional Headers and Defaults

The `SecurityHeadersMiddleware` class sets `X-Content-Type-Options: nosniff`,
`Referrer-Policy: no-referrer`, `X-Frame-Options: DENY`, and a restrictive
`Permissions-Policy` header. The platform does not register CORS, by design,
so cross-origin access stays off. Every required secret must have at least 16
characters.

## OAuth2 Scopes (MCP Agents)

An agent uses the OAuth2 `authorization_code` grant with PKCE. A scope caps
the agent rights at the intersection of RBAC permissions and the scope
definition, in `app/modules/auth/oauth.py`:

- `read` — application.read, application.export, budget.view, budget.export,
  audit.read, audit.verify
- `applications:write` — application.create, application.transition,
  application.manage
- `votes:write` — vote.manage. This scope never includes vote.cast. Voting
  stays a human action.
- `budget:write` — budget.structure, budget.book, account.manage
- `meetings:write` — meeting.manage, protocol.finalize
- `forms:write` — form.configure
- `flows:write` — flow.configure
- `admin:write` — admin.site, admin.gremien, admin.types, admin.roles, admin.users,
  admin.group_mappings, admin.gremium_roles, admin.delegations, admin.deadlines, and
  webhook.manage. It does not include admin.notifications, admin.types_delete, or
  privacy.manage.

Scopes never cascade. No scope includes another scope. An admin stays capped
at the granted scope, with no admin bypass through scopes. The agent pool
never includes `vote.cast` or `mcp.use`.
