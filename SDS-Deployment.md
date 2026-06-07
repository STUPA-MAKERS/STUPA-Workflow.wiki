> **Spezifikation** · Stand 2026-06-07 (inkl. Change Requests 2026-06). Quelle: Planungs-Repo.
> Nav: [SRS](SRS) · [SDS-Overview](SDS-Overview) · [SDS-Data-Model](SDS-Data-Model) · [SDS-API](SDS-API) · [SDS-Flows](SDS-Flows) · [SDS-Security](SDS-Security) · [SDS-Deployment](SDS-Deployment) · [SDS-Testing](SDS-Testing) · [Architecture](Architecture)

# SDS — Deployment-Detail

docker-compose, **eine VM**, plain HTTP intern hinter **externem Nginx Proxy
Manager** (TLS). Kein TLS/Cert/Keycloak im Stack. Tägliches verschlüsseltes
Backup. Referenziert [Architecture](Architecture) §9a/§10 + [SDS-Security](SDS-Security).

## 1. Services (compose)

| Service | Image | Ports | Netze | Zweck |
|---|---|---|---|---|
| `web` | nginx (custom conf) | **nur** an Proxy-Netz / `127.0.0.1:8080` | proxy, internal | SPA-Static + Routing `/api`→api; einziger NPM-Upstream |
| `api` | eigenes (backend) | kein Host-Port (nur internal) | internal | FastAPI (uvicorn `--proxy-headers`) |
| `worker` | eigenes (backend) | — | internal | arq Worker + Cron |
| `postgres` | postgres:16 | — | internal | DB (pgcrypto, citext) |
| `redis` | redis:7 | — | internal | PubSub/Queue/RateLimit/Locks |
| `minio` | minio | — | internal | Anhänge + PDFs |
| `clamav` | clamav/clamav | — | internal | Upload-Scan |
| `pytex` | eigenes (pytex v1.0.0 + FastAPI-Wrapper) | — | internal | `/render` md→pdf (render_blob) |
| `altcha` | altcha-server | — | internal | Captcha-Verifier |

**Extern (nicht im Stack):** Nginx Proxy Manager (TLS-Edge), Keycloak (bestehend),
Org-SMTP, Nextcloud (WebDAV).

### Netz-Topologie
- `internal` (kein Internet-Ingress); nur `web` zusätzlich im `proxy`-Netz
  (gemeinsam mit externem NPM) **oder** `web` an `127.0.0.1:8080`, NPM proxyt
  dorthin. Kein anderer Service published Host-Ports.
- Egress: `worker` braucht Internet/Intranet (SMTP, Nextcloud, Webhooks);
  `pytex` braucht Internet für tectonic-Bundle (einmalig, dann Cache-Volume).
- `api`→`pytex` nur `/render`; `api`→Keycloak (OIDC) raus.

## 2. `web` nginx (Auszug-Logik, kein TLS)

- `set_real_ip_from <proxy-netz>; real_ip_header X-Forwarded-For;`
- `location /api/ { proxy_pass http://api:8000; proxy_set_header Host $host;
  proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto; ...; }`
- WS-Upgrade-Header für `/api/ws/` durchreichen.
- SPA-Fallback `try_files $uri /index.html;`
- Security-Header (CSP/nosniff/Referrer-Policy/frame-ancestors) hier setzen.

## 3. Env-/Secrets-Layout (`.env`, `deploy/.env.example`)

```
# DB
POSTGRES_DB=antrag  POSTGRES_USER=app  POSTGRES_PASSWORD=…
DATABASE_URL=postgresql+asyncpg://app:…@postgres/antrag
DB_MIGRATION_URL=postgresql+psycopg://migrator:…@postgres/antrag   # eigener User
AUDIT_DB_ROLE=audit_writer                                         # nur INSERT/SELECT
# Redis / MinIO
REDIS_URL=redis://redis:6379/0
MINIO_ENDPOINT=minio:9000  MINIO_ACCESS_KEY=…  MINIO_SECRET_KEY=…  MINIO_BUCKET=attachments
# Auth
OIDC_ISSUER=https://keycloak.example/realms/<realm>
OIDC_CLIENT_ID=antrag  OIDC_CLIENT_SECRET=…  OIDC_REDIRECT_URL=https://antrag.example/api/auth/callback
SESSION_SECRET=…           # Server-Session-Signing
MAGIC_LINK_SECRET=…        # zusätzlicher HMAC-Pepper für Token-Hash
# Admin-Bootstrap (CR #70) — erster Admin ohne Mock
BOOTSTRAP_ADMIN_SUBJECTS=  # CSV OIDC-sub; immer wirksam
BOOTSTRAP_ADMIN_EMAILS=    # CSV; nur bei email_verified=true
# Break-Glass via API POST /api/admin/break-glass (CR Memory; SPA /admin = UI) — leer = AUS (kein Default-Backdoor); ≥64 Zeichen sonst Start-Fehler
ADMIN_BREAK_GLASS_SECRET=
# CSRF (Angular-Default, CR #83)
CSRF_COOKIE=XSRF-TOKEN  CSRF_HEADER=X-XSRF-TOKEN
# Frontend-Verdrahtung (CR #67) — Mock standardmäßig AUS
USE_MOCK_API=false
# Proxy
FORWARDED_ALLOW_IPS=<NPM-IP/Netz>
PUBLIC_BASE_URL=https://antrag.example
# Mail
SMTP_HOST=…  SMTP_PORT=587  SMTP_USER=…  SMTP_PASSWORD=…  SMTP_FROM=…  SMTP_TLS=starttls
# Nextcloud (WebDAV)
NEXTCLOUD_WEBDAV_URL=https://cloud.example/remote.php/dav/files/<user>/
NEXTCLOUD_USER=…  NEXTCLOUD_APP_PASSWORD=…  NEXTCLOUD_BASE_PATH=Antraege/
# Webhooks / Captcha / pytex
WEBHOOK_HMAC_KEY=…  WEBHOOK_ALLOWLIST=host1,host2     # optional zusätzlich zu IP-Block
ALTCHA_HMAC_KEY=…
PYTEX_URL=http://pytex:8099  PYTEX_TRUST=trusted
```
Alle Secrets nur hier; `.env.example` ohne Werte committen. Rotierbar.

## 4. Volumes & Backup

- Volumes: `pg_data`, `minio_data`, `redis_data`, `clamav_data`, `pytex_cache`
  (tectonic), `backups`.
- **Backup (täglich, verschlüsselt)**: `pg_dump` (custom format) + MinIO-Spiegel
  (`mc mirror`) → `backups`-Volume → off-host (rsync/Restic, GPG/age-verschlüsselt).
  Cron im `worker` oder separater Backup-Job.
- **Restore-Test**: dokumentierte Prozedur, periodisch geübt (Restore in
  Wegwerf-Stack + Smoke-E2E).
- Keine `caddy_data`/Cert-Volumes (TLS extern). Kein Keycloak-Volume.

## 5. Healthchecks & Betrieb

- `api`/`web`/`pytex`: HTTP `/health`. `postgres`/`redis`/`minio`/`clamav`:
  jeweilige Healthchecks. `depends_on: condition: service_healthy`.
- Strukturierte JSON-Logs (kein PII/Token), Log-Level via env.
- Metriken optional (Prometheus-Exporter `/metrics`), nicht v1-kritisch.
- Migrations: separater One-Shot-Container/Command (`alembic upgrade head`) mit
  `DB_MIGRATION_URL` (eigener User), läuft vor `api`-Start.

## 6. Profile

- **dev**: optional `keycloak`-Dev-Container + `mailhog`; `web` published
  `localhost:8080`; plain HTTP direkt; self-signed nicht nötig. `USE_MOCK_API`
  darf hier `true` sein (nur Dev/Tests).
- **prod**: hinter NPM; externe Keycloak/SMTP/Nextcloud; Backups aktiv; ClamAV
  aktiv; keine Host-Ports außer `web`↔Proxy. **`USE_MOCK_API=false`** [CR #67];
  WS über echten Pfad erreichbar [CR #87]; Bootstrap-Admin gesetzt, bevor Mock
  aus.

## 7. Deployment-Diagramm

```mermaid
flowchart TB
  npm[NPM TLS-Edge EXTERN]
  kc[Keycloak EXTERN]:::ext
  smtp[Org-SMTP EXTERN]:::ext
  nc[Nextcloud EXTERN]:::ext
  subgraph vm[eine VM: docker-compose - plain HTTP]
    web --> api
    api --- postgres
    api --- redis
    api --- minio
    api --- clamav
    api --- pytex
    api --- altcha
    worker --- redis
    worker --- postgres
    worker --- minio
    worker --- pytex
    backup[(backups vol)]
  end
  npm -->|http proxy-netz| web
  api -->|OIDC| kc
  worker -->|SMTP| smtp
  worker -->|WebDAV| nc
  postgres -. dump .-> backup
  minio -. mirror .-> backup
  classDef ext stroke-dasharray:4
```
