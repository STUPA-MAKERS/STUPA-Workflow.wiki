# STUPA-Workflow

STUPA-Workflow is a web platform for application, meeting, and budget work in a student Gremium
(StuPa/AStA). Applicants submit through a public form. Gremium members process applications. They
run meetings with live votes and a protocol. They also manage cost center budgets and invoices.
The system versions configuration and application data. Every relevant action goes into a
tamper-proof audit log.

> Repository: `STUPA-MAKERS/STUPA-Workflow`. Internally, the packages still use the name
> `antragsplattform-*`. The former repository was `frederikbeimgraben/antragsplattform`.

The platform runs on one VM using `docker compose`. Internal traffic uses plain HTTP behind an
external Nginx Proxy Manager, which terminates TLS. The stack itself does not manage certificates
or run Keycloak.

## Getting Started

- **[Architecture](Architecture)** — Components, data flow, and the two core ideas: config as
  versioned JSON, and a declarative guard evaluator.
- **[Local Setup](Local-Setup)** — From clone to a running stack.
- **[Configuration](Configuration)** — All `.env` values and feature flags.
- **[Modules](Modules)** — What each backend module does.
- **[API Contract](API-Contract)** — problem+json, camelCase, and OpenAPI.
- **[Security](Security)** — Auth, sessions, RBAC, public endpoint hardening, and audit.
- **[Branching & Releases](Branching-and-Releases)** — Branch model, SemVer tags, and hotfixes.
- **[Testing & CI](Testing-CI)** — TDD workflow, CI gates, and local testing.
- **[Deployment](Deployment)** — Behind the Proxy Manager, migrations, and secrets.

## Status

The backend works across all core modules. The team has implemented and tested the following:

- **Auth** — OIDC/Keycloak with Authorization Code plus PKCE and server sessions. Magic links for
  applicants use HMAC-hashed single-use tokens. RBAC uses roles, permissions, and time-limited
  assignments.
- **Forms** — Versioned JSON with schema validation, including `visibleIf` and compute rules
  through JsonLogic.
- **Applications** — The public form creates an application with captcha and rate limits. Editing
  produces a version diff, a timeline entry, and comments. The system also supports anonymization.
- **Flow** — A declarative state machine with a guard evaluator that uses whitelisted operators
  and **never calls `eval`**. Transition actions include notify, webhook, exportPdf, budget, and
  openVote.
- **Voting** — Quorum by count or percent. Majority rules: simple, absolute, or two-thirds. The
  system supports a tie-break rule. A secret ballot keeps the vote separate from the voter
  identity. Live voting runs over WebSocket.
- **Meetings and Protocol** — Meetings, agenda items, votes, protocol rendering from Markdown to
  PDF, and finalization.
- **Delegations** — Meeting-bound delegations with an optional voting right, plus a substitute
  pool.
- **Budget** — A hierarchical cost center tree with fiscal years. Top-down allocation runs through
  BudgetAllocation. Commitment stages move from requested to reserved to approved to paid. Expense
  bookings can link to an invoice. The system imports ZUGFeRD and Factur-X files.
- **Invoices** — Standalone invoices, optionally imported, that can reference bookings.
- **Notifications** — Mail templates in Jinja2, sandboxed, in German and English. Events trigger
  delivery through the arq worker. Each account has fine-grained notification preferences.
- **Audit** — An append-only hash chain using `sha256(prev || canonical)`. A database trigger
  blocks UPDATE and DELETE. The system can verify the chain.
- **Admin** — Site configuration as versioned JSON, role management, Gremium management, deadlines,
  notification settings, and webhooks.
- **Webhooks** — Event dispatch with SSRF protection and HMAC signing.
- **Files** — Attachments in MinIO with optional ClamAV integration.

The frontend delivers the public apply wizard, status timeline, and dashboard. The team has also
implemented the detail screens. All functional change requests for Q2 2026 are complete.

The team also built a Playwright E2E suite for deterministic core journeys. See
[Testing & CI](Testing-CI). It runs opt-in in CI today, not on every pull request.
