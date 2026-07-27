# Modules

Backend modules live under `backend/app/modules/`. Each module has its own router,
mounted under `/api`, plus service logic, Pydantic schemas, and SQLAlchemy models.
The endpoint paths below are exact. They omit the repeated `/api` prefix, because the
router prefix already adds it.

## Auth

The platform supports OIDC/Keycloak **and** magic links, plus RBAC. See
[Security](Security) for details.

- `GET /auth/login`, `GET /auth/callback` — OIDC login (Authorization Code + PKCE)
- `POST /auth/logout` — Ends the session and returns the RP-initiated logout URL
- `GET /auth/me` — Returns the current principal with resolved roles and permissions
- `POST /auth/magic-link`, `POST /auth/magic-link/verify` — Log in as an applicant

## Forms

A form is a versioned JSON configuration of field definitions: type, label,
validation, `visibleIf`, and compute. `validation.py` checks the definition on save.
It checks for duplicates and for valid regex or JsonLogic. It also checks submitted
answers at runtime: required fields, visibility, type, range or length, and options.
Both checks collect every error instead of stopping at the first one.

- `GET /application-types/{type_id}/form` — Returns the effective form (public)
- `POST /admin/application-types/{type_id}/form-versions` — Creates and activates a
  form version

## Application Types

An application type has an i18n name, a Gremium binding, and a pointer to the active
form and flow version. A type without an active form version is not submittable.

- `GET /application-types` — Lists application types. The public view shows only
  active types. Principals also see inactive types.

## Applications

This module covers the application lifecycle. Any user can create an application
without logging in. The endpoint is hardened with ALTCHA, a rate limit, and a
payload cap. The module stores PII, such as name and email, in a separate
`applicant` table. Each change creates a new version with a diff. `diff.py`
reports added, removed, and changed fields.

- `POST /applications` — Creates an application (public). Returns 201 and queues a
  magic link.
- `GET /applications` — Lists applications with filters and pagination
  (`application.read`)
- `GET /applications/{id}` — Reads an application. An applicant can read only their
  own application. PII is visible only to principals.
- `PATCH /applications/{id}` — Changes application data. It creates a new version
  with a diff. Returns 409 when the state blocks changes.
- `GET /applications/{id}/timeline` — Returns status events
- `GET /applications/{id}/versions` — Returns every version and diff (principals
  only)
- `POST /applications/{id}/comments`, `GET /applications/{id}/comments` — Creates
  and lists internal comments. Only principals can see them.

## Flow

Flow is a declarative state machine. The platform has exactly **one** global flow,
added in migration 0006. The flow holds `State` objects, each with a category of
open, running, or closed. It also holds `Transition` objects that link a from-state
to a to-state. The guard evaluator decides whether a transition is allowed. It lives
in `app/shared/guards.py`, uses a whitelist, and never calls `eval`. After a
transition commits, the `ActionDispatcher` fires actions: `notify`, `webhook`,
`exportPdf`, `budgetReserve`, `budgetBook`, `openVote`, and `requeue`. Each action is
idempotent through an `idempotency_key`.

- `GET /applications/{application_id}/transitions` — Lists the transitions
  available to the current principal
- `POST /applications/{application_id}/transition` — Fires a transition. Returns
  409 when a guard fails.

## Voting

The `VoteConfig` JSONB field configures each vote:

- **Quorum** — `count` (an absolute number) or `percent`
- **Majority** — `simple` (yes votes outnumber no votes), `absolute` (yes votes
  times two exceed the votes cast), or `two_thirds`
- **Tie break** — `passed`, `rejected`, or `tie`
- **Abstentions** — Count toward quorum only when configured. They never count
  toward the majority.
- **Secret vote** — `secret=true` separates the identity of the voter
  (`voted_marker`) from the ballot content. The ballot stays anonymous and carries
  no timestamp, to block correlation.

The tally uses integer arithmetic. A percent quorum uses `Decimal` instead. When a
vote does not reach quorum, the result is **rejected**. This is a fail-closed
default. Closing a vote is atomic: the tally and the fired follow-up transition
happen in one commit.

- `POST /applications/{application_id}/votes` — Creates a vote as a draft
  (`vote.manage`)
- `POST /votes/{vote_id}/open` / `…/close` — Opens or closes a vote. Closing also
  runs the tally.
- `POST /votes/{vote_id}/ballot` — Casts a ballot. This needs `vote.cast` and group
  membership.
- `GET /votes/{vote_id}` — Returns the status and tally. For a secret vote, it
  returns only numbers, never identity. Read access is scoped.

## Notifications

Mail templates use Jinja2, with `SandboxedEnvironment`, `StrictUndefined`,
autoescape, and German and English text. Rules bind an event to a template and a
recipient. Delivery runs through the arq worker (`ArqMailQueue`). Each job is
idempotent through `job_id = mail:sha256(event|app|template|rcpt)`. When Redis is
unavailable, the worker logs the mail instead of crashing. Users can opt out per
notification. The platform also has a global config for task reminders, with a
threshold and a repeat interval.

- `GET /notifications/preferences` — Returns the current user's notification
  switches
- `PUT /notifications/preferences` — Updates the notification switches in bulk
- `GET/PUT /admin/notification-settings` — Reads or updates the platform
  notification config (`admin.notifications`)
- `GET/POST /admin/mail-templates`, `PATCH /admin/mail-templates/{id}` — Reads,
  creates, or updates mail templates
- `POST /admin/mail-templates/{id}/preview` — Renders a template preview

## Audit

Audit is an append-only hash chain. Each entry hashes `sha256(prev_hash ||
canonical)` over a canonical JSON payload, with sorted keys and no extra
whitespace. `pg_advisory_xact_lock` serializes concurrent appends, so the chain
stays connected. A database trigger also enforces the append-only rule. It raises
an exception on `UPDATE`, `DELETE`, or `TRUNCATE` (see migration 0006). The log
holds no PII, only ID references and hashes. **The audit log covers every budget
money mutation** (#sec-audit).

- `GET /admin/audit` — Lists audit entries with filters and pagination
  (`audit.read`)
- `GET /admin/audit/verify` — Checks the chain. Returns `{valid, checked, brokenAt,
  reason}`.

## Budget

Budget uses a hierarchical cost center structure with fiscal years. **Tree model:**

- `Budget` — A node in the tree. The self-referencing key `parent_id` links a node
  to its parent. `path_key` looks like `VS-800-04`.
- `FiscalYear` — One fiscal year per top-level budget, identified by year.
- `BudgetAllocation` — A top-down allocation for `Budget × FiscalYear`. The
  available sum equals the allocated sum. **There is no roll-up.** Spend is a
  roll-up from approved applications.
- `BudgetExpense` — An expense or an income booking. It can optionally link to an
  application, an account, or an invoice.
- `Account` — A bank account. Accounts are managed freely and do not link to a
  cost center.
- `Invoice` — An invoice, optionally imported from ZUGFeRD or Factur-X. One invoice
  links to many expenses.

A top-level budget gets a Gremium (`gremium_id`), a fiscal year start date
(`fiscal_start_month/day`), and state keys for approved and rejected. An optional
display Gremium (`view_gremium_id`) lets Gremium members view the budget without a
global permission (#budget-scope). `fully_bound` means the allocation is fully
committed. Committed equals allocated, so nothing is available. `hidden_in_budget`
filters the display view only. Roll-ups and exports stay unchanged.

- `GET /budgets` — Returns the tree, with pathKey and allocated, committed, and
  available amounts per fiscal year. Shows the full view for `budget.view`,
  `structure`, or `book`, or a Gremium-scoped view otherwise.
- `POST /budgets` — Creates a node. `PATCH`/`DELETE /budgets/{id}` — Changes or
  deletes a node (`budget.structure`)
- `GET/POST /budgets/{topId}/fiscal-years` · `PATCH
  /budgets/{topId}/fiscal-years/{fyId}` — Reads, creates, or updates a fiscal year
  (`budget.structure`)
- `PUT /budgets/{id}/allocations/{fyId}` — Sets the top-down allocation
  (`budget.structure`)
- `GET /budgets/{id}/expenses`, `GET /budgets/{id}/applications` — Returns a scoped
  read view of expenses or applications for one node
- `POST /expenses` — Books an expense or an income entry. `PATCH`/`DELETE
  /budget-expenses/{id}` — Changes or deletes one (`budget.book`)
- `GET /expenses` — Lists bookings with filters, sorting, and pagination · `GET
  /expenses/export.xlsx` — Exports the list (`budget.export`)
- `POST /budget-transfers` — Transfers funds from a source cost center to a target
  cost center (`budget.book`)
- `GET/POST /invoices`, `GET/PATCH/DELETE /invoices/{id}` — Reads, creates,
  updates, or deletes invoices. Any budget role can read. Writing needs
  `budget.book`.
- `POST /invoices/parse` — Parses a ZUGFeRD or Factur-X PDF · `POST
  /invoices/file` — Stores the receipt · `GET /invoices/{id}/file` — Streams the
  receipt
- `GET /accounts`, `POST /accounts`, `PATCH/DELETE /accounts/{id}` — Manages bank
  accounts (`account.manage`). `GET /accounts/options` also works with
  `budget.book` or `budget.view`.
- `GET /budget/export.xlsx` — Exports the tree (`budget.export`)
- `POST /applications/{id}/assign-budget` · `POST
  /applications/{id}/move-fiscal-year` — Assigns an application to a cost center
  or moves it to a different fiscal year (`application.manage`)

## Anti-Abuse

This module hardens the public endpoints. It verifies ALTCHA with real HMAC and
proof-of-work, not a stub. It also applies a Redis rate limit per IP address or
email, and a body-size cap that returns 413. See [Security](Security) for details.

- `GET /altcha/challenge` — Returns a signed proof-of-work challenge. Returns 404
  when ALTCHA is not configured.

## Files

Files handles multipart file uploads. It scans each file for viruses with ClamAV,
asynchronously, and stores it in MinIO. An upload stays in quarantine until ClamAV
clears it. A scan error or a quarantined file returns 409 or 410. Downloads use
signed URLs with a short TTL, so no client gets direct bucket access.

- `POST /applications/{id}/attachments` — Uploads an attachment of up to 10 MB.
  The scan runs asynchronously.
- `GET /attachments/{id}` — Returns a signed MinIO URL. Returns 409 when the file
  is in quarantine and 410 when it was removed.

## PDF / Rendering

This module generates an application PDF asynchronously, through pytex, and stores
it in MinIO. The client polls the job status.

- `POST /applications/{id}/pdf` — Creates a render job. Returns 202 and a pending
  `JobOut`.
- `GET /jobs/{id}` — Returns the job status. When the job is done, it also returns
  a signed result URL.

## Protocol

Protocol handles the meeting protocol: a Markdown body, an asynchronous PDF
render, and MinIO storage. It has four endpoints. All four need `meeting.manage`,
except finalizing, which needs `protocol.finalize`. Finalizing is atomic. The
worker renders the PDF and sends mail to the Gremium list in one step.

- `POST /meetings/{id}/protocol` — Creates or loads a protocol (idempotent)
- `PATCH /protocols/{id}` — Updates the Markdown body of a draft
- `POST /protocols/{id}/votes` — Embeds votes as snippets
- `POST /protocols/{id}/finalize` — Finalizes the protocol. It renders a PDF
  through pytex, stores it in MinIO, and mails the `MAIL_LIST`.

## LiveVote / Meetings

LiveVote provides REST and WebSocket access for live votes during meetings,
including the agenda, attendance, and voting rights.

**REST:**
- `POST /meetings` — Creates a meeting (`meeting.manage`)
- `GET /meetings/{id}` — Returns the meeting state
- `PATCH /meetings/{id}` — Controls the meeting through `meeting_state`

**WebSocket:**
- `GET /ws/meetings/{id}` — Opens the voter channel, for casting a vote or
  subscribing. It checks the principal, the group, and the voting right.
- `GET /ws/meetings/{id}/beamer` — Opens the read-only beamer stream
  (`meeting.manage`)

**Agenda and attendance (REST):**
- `POST /meetings/{id}/agenda` — Creates an agenda item
- `PATCH /meetings/{id}/agenda/{itemId}` — Updates an agenda item · `DELETE
  /meetings/{id}/agenda/{itemId}` — Removes one
- `POST /meetings/{id}/agenda/order` — Sets the agenda order
- `GET /meetings/{id}/agenda/assignable` — Lists the agenda items you can assign,
  together with every application
- `GET /meetings/{id}/attendance` — Returns the attendance status
- `POST /meetings/{id}/attendance` — Records attendance

Auth is fail-closed. REST returns 401 or 403 through `require_principal`. A
WebSocket connection first sends the `not_eligible` error frame. It then closes
with code `4401` for no session or `4403` for no permission.

## Deadlines

Deadlines are **named policies**, not hardcoded values. The flow references a
policy by its `key`. An admin can update the date, for example once per semester,
**without** creating a new flow version. Deadlines have their own admin page
(#per-page-admin, migration 0026).

- `GET /admin/deadline-policies` — Lists deadline policies. Both `admin.deadlines`
  and `flow.configure` can read the list.
- `POST /admin/deadline-policies` — Creates a policy (`admin.deadlines`)
- `PATCH /admin/deadline-policies/{id}` — Updates a policy
- `DELETE /admin/deadline-policies/{id}` — Deletes a policy

## Delegations

Delegations are bound to one meeting. They are not blanket delegations. A
member can self-serve: `GET` returns their own delegations, `POST` creates one and
checks the deadline against the substitute pool, and `DELETE` revokes one. Admins
with `admin.delegations` can view and revoke every delegation. A Gremium role with
`session.manage` maintains the substitute pool for that Gremium.

- `GET /delegations` — Lists delegations. It returns the caller's own delegations,
  or every delegation with `admin.delegations`. Add `?meetingId=` to filter by
  meeting.
- `POST /delegations` — Creates a delegation and checks the deadline and the chain
  rule. `DELETE /delegations/{id}` — Revokes one.
- `GET /delegations/meetings/{id}/context` — Returns the meeting context: gates,
  deadline, recipients, and the caller's own status
- `GET /delegations/meetings/{id}/recipients` — Returns a type-ahead list of
  recipients
- `GET /delegations/votes/{id}/status` — Returns the delegation view of a vote,
  for the vote banner
- `GET /delegations/substitutes?gremiumId=` — Returns the substitute pool for a
  Gremium
- `POST /delegations/substitutes` — Adds a substitute to the pool
  (`admin.delegations` or Gremium `session.manage`)
- `DELETE /delegations/substitutes/{id}` — Removes a substitute from the pool

## Admin

Admin provides versioned config CRUD for Gremien, application types, flow
versions, RBAC (roles, assignments, group-to-OIDC mapping), webhooks, and site
config (branding). It uses granular permissions (#6, migration 0017):

- `admin.site` — Branding and site config
- `admin.gremien` — Gremien and memberships
- `admin.types` — Application types, forms, and flows, plus deadlines
  (`admin.deadlines`)
- `admin.roles` — Roles and assignments, plus `admin.users`,
  `admin.group_mappings`, `admin.gremium_roles`, and `admin.delegations`, added in
  migration 0026
- `webhook.manage` — Webhooks

A webhook sends a POST request for each event. It uses an SSRF guard to check the
target URL. A support module implements webhooks
(`webhooks/action_dispatcher.py`), not a router.

- `GET /admin/site-config` — Returns the current site config (public)
- `GET/PUT /admin/site-config/draft` — Reads or updates the branding draft
  (`admin.site`)
- `GET/POST /admin/gremien`, `PATCH /admin/gremien/{id}`, `DELETE
  /admin/gremien/{id}` — Provides CRUD for Gremien
- `POST /admin/gremien/{id}/memberships` — Creates a Gremium membership
- `PATCH /admin/gremium-roles/{id}` — Updates a Gremium role
- `GET/POST /admin/application-types`, `PATCH /admin/application-types/{id}`,
  `DELETE /admin/application-types/{id}` — Provides CRUD for application types
- `GET /admin/flow-versions/global` — Reads the active global flow
- `POST /admin/flow-versions/global` — Creates and activates a new global flow
  version
- `GET/POST /admin/roles`, `PATCH /admin/roles/{id}`, `DELETE /admin/roles/{id}` —
  Provides CRUD for roles
- `GET/POST /admin/role-assignments`, `PATCH /admin/role-assignments/{id}`,
  `DELETE /admin/role-assignments/{id}` — Provides CRUD for role assignments
- `GET/POST /admin/group-mappings`, `PATCH /admin/group-mappings/{id}`, `DELETE
  /admin/group-mappings/{id}` — Provides CRUD for OIDC group mappings
- `GET/POST /admin/webhooks`, `PATCH /admin/webhooks/{id}`, `DELETE
  /admin/webhooks/{id}` — Provides CRUD for webhooks
- `GET /admin/config-schemas` — Returns the JSON schema for flow and forms,
  read-only, for frontend validation
- `GET /gremien` — Returns the Gremien dropdown list. It needs authentication but
  no admin permission.

## Webhooks

Webhooks is a support module, not a router. It signs each webhook with
HMAC-SHA256, guards against SSRF on outgoing POST requests, and dispatches
actions for events. See `app.modules.webhooks.{signing,ssrf,action_dispatcher}`
for details.

## Migrations

| Revision | Content |
|---|---|
| 0001 | Baseline. Adds the pgcrypto and citext extensions, the full schema through `create_all`, and the DDL audit trigger. |
| 0002 | Seed data. Adds roles, permissions, Gremien, mail templates, site config, and default budgets. |
| 0003 | Budget. Adds the fiscal year start date (`fiscal_start_month/day`) and stores the fiscal year as a plain year, with no free-text label. |
| 0004 | Budget. Adds a `fully_bound` flag per cost center. |
| 0005 | Adds accounts, a transfer link, and the `account.manage` permission. |
| 0006 | Moves to exactly **one** global flow. It puts every application on this flow, deletes old versions, and checks invariants. |
| 0007 | Adds OAuth2 authorization-server tables for authorization codes and access and refresh tokens. It stores each token only as a hash. |
| 0008 | OAuth tokens. Adds a configurable lifetime (`access_ttl_seconds`) and lets `access_expires_at` be null. |
| 0009 | Transition. Adds an optional color (#flow). |
| 0010 | Application. Adds `email_confirmed_at`, for a 12-hour confirmation window on applications submitted by a guest. |
| 0011 | Protocol. Adds the `rendering` status, for an asynchronous render. The worker produces the PDF and sends mail, or falls back to draft. |
| 0012 | Vote. Adds the `cancelled` status, so a manual transition can cancel a vote. |
| 0013 | Transition. Adds `requires_action`. A task appears only when at least one transition sets this flag to true. |
| 0014 | Adds meeting-bound delegations: `meeting_delegation`, `delegation_substitute`, and a Gremium deadline and external flag. |
| 0015 | Removes the PII and anonymization feature (backlog #3). The platform never implemented it. |
| 0016 | Adds per-user notification switches. `notification_preference` stores only the values that differ from the default. |
| 0017 | Adds more granular global permissions (#6). It splits `admin.config` into `admin.site`, `admin.gremien`, and `admin.types`. It also splits `budget.manage` into `budget.structure` and `budget.book`. |
| 0018 | Adds the platform notification config for task reminders, with a threshold and a repeat interval, plus `task_reminder_log`. |
| 0019 | Removes the last per-type flow fields (closes #28). Only the global flow remains. It drops `application_type.active_flow_version_id`. |
| 0020 | Budget. Adds `hidden_in_budget`, a display filter that does not change roll-ups. |
| 0021 | Meeting. Adds `closed_at` and the `meeting.delete_finalized` permission. |
| 0022 | Budget. Adds `view_gremium_id`, for the Gremium view (#budget-scope). |
| 0023 | Bookings. Adds extra fields: invoice date, payment date, correspondent, note, reference, payment method, and category. |
| 0024 | Bookings. Allows `paypal` as a payment method. |
| 0025 | Invoices. Adds the `invoice` table and `budget_expense.invoice_id`, a one-to-many link, for ZUGFeRD import. |
| 0026 | Adds per-page admin permissions (#per-page-admin). It splits `admin.deadlines` out of `admin.types`. Holders of `admin.roles` also gain extra page permissions. |
