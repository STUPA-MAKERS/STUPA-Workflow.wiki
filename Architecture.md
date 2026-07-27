# Architecture

## Components

The stack runs as `docker compose` on one VM. The `web` container publishes the only port
reachable from the internet, at `127.0.0.1:8080`. An **external** Nginx Proxy Manager sits in
front of it and terminates TLS. The `postgres` container also publishes a port,
`127.0.0.1:5433`, bound to the loopback interface only, for the `admin-cli` tool. All other
containers connect only to the internal network.

```
Internet ──TLS──> Nginx Proxy Manager ──HTTP──> web (nginx)
                                                  ├── /        SPA (Angular, static)
                                                  └── /api ───> api (FastAPI)
                                                                 ├── postgres
                                                                 ├── redis
                                                                 ├── minio
                                                                 ├── clamav
                                                                 ├── altcha
                                                                 ├── worker (arq)
                                                                 └── pytex (→ pdf)
                                                                     livevote (WebSocket)
```

- **api** — FastAPI on Python 3.13. Uvicorn serves it with `--proxy-headers`. All routes live
  under `/api`. It registers these modules: auth, OAuth2, forms, applications, application_types,
  flow, voting, livevote, protocol, notifications, budget, calendar, files, pdf, audit,
  config_revision, admin, deadlines, delegations, privacy, and antiabuse.
- **worker** — Runs on arq. It sends mail and delivers webhooks. It scans attachments with
  ClamAV. It renders PDFs through pytex. It refreshes the budget rollup views
  (`refresh_budget_stats`) on a cron job at 03:00. A status change or a vote close triggers the
  same job.
- **postgres** — The source of truth. It stores configuration and application data as JSONB. The
  `migrate` container runs migration T-01 through alembic before api and worker start.
- **redis** — The arq broker. It also handles rate-limit counters, Altcha replay protection, and
  live-vote pub/sub.
- **minio** — S3-compatible attachment storage. The backend connection is active (T-13).
- **clamav** — Antivirus scanning for uploads through the ClamAV daemon. The backend connection is
  active (T-13).
- **pytex** — The internal Markdown-to-PDF renderer, built with tectonic and FastAPI. It runs on
  an egress-free network (`pytex_net`, `internal: true`), so compile-time execution cannot
  exfiltrate data (#sec-audit). See [Deployment](Deployment).
- **altcha** — The ALTCHA Sentinel. It verifies proof-of-work captchas. The real connection is
  active.
- **livevote** — The WebSocket for live votes. The server endpoint exists (T-16).

## Two Core Ideas

**Config as versioned JSON.** Forms, application types, and flows are not hard-wired logic. They
are versioned JSON configuration in Postgres. The system pins a form version when someone creates
an application, and that version never changes afterward. This means an old application always
stays valid against the exact schema it used at creation. The system also versions submitted
answers. Each change creates a new version together with a diff.

**Declarative guard evaluator and a JsonLogic subset, never `eval`.** The engine evaluates flow
transitions and form visibility or compute rules as JSON trees of whitelisted operators. It never
runs them as executable code.

- `app/shared/guards.py` — Flow guards. **Conditions** (automatic and manual): `deadlinePassed`,
  `applicantRoleIs`, `applicantCommitteeIs`, `budgetIs`, `budgetFitsApplication`, `hasField`, and
  `compare`, which runs a typed comparison over one field. **Actor gates** (manual only):
  `roleIs`, `isInCommittee`, `actorIsApplicant`. **Combinators**: `and`, `or`, `not`. An unknown
  operator raises a `GuardError` when someone saves the config, not later at runtime.
- `app/shared/jsonlogic.py` — JsonLogic for form `visibleIf` and `compute` rules. It supports
  comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`), `and`, `or`, `not`, arithmetic (`+`, `-`, `*`,
  `/`), `var` for a dot path, and `in`. It also validates the rules when someone saves them.

## App Structure

`create_app()` in `app/main.py` loads settings and configures logging. It adds four middlewares:
security headers, trace ID, CSRF, and a default write rate limit. CORS stays off by design. It
registers the problem+json error handlers and mounts every module router under `/api`. Models
register themselves in `Base.metadata`, and Alembic derives migrations from this metadata. The
lifespan hook sets up the arq pool, object storage, the live-vote broker, and magic-link bootstrap
admin management.

**Angular frontend**: SPA components use separate `.html` and `.scss` files through `templateUrl`
and `styleUrl`, not inline templates. All of them live under `frontend/src/app/`.

## Roadmap

- E2E tests: Dev-profile services for MailHog and a dev Keycloak mock (`profiles: [dev]`). No
  consumer uses them yet.
