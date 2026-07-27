# Deployment

A compose stack runs on one VM, behind an **external** Nginx Proxy Manager.

## Topology

The `web` container publishes the only port reachable from the internet, at
`127.0.0.1:8080`. The `postgres` container also publishes a port, `127.0.0.1:5433`, bound
to the loopback interface only, for the `admin-cli` tool. All other containers connect
only to the internal network. This blocks all internet ingress. Egress stays open for
these cases. The worker container uses it for SMTP, WebDAV, and webhooks. The pytex
container needs no live network, because it caches the tectonic bundle. The api container
uses egress for OIDC.

| Service | Role |
|---|---|
| `web` | Runs nginx. Serves the built SPA and routes `/api` requests to `api`. |
| `migrate` | One-time job. Runs `alembic upgrade head`, then exits. |
| `api` | FastAPI app, served by uvicorn with the `--proxy-headers` flag. |
| `worker` | arq worker for mail, the nightly budget rollup, and webhooks. |
| `postgres` | PostgreSQL 16 |
| `redis` | Redis 7. Used as the arq broker, for rate limits, and for ALTCHA replay checks. |
| `minio` | S3 object storage |
| `clamav` | Virus scanner |
| `pytex` | Internal Markdown to PDF renderer, egress isolated |
| `altcha` | ALTCHA Sentinel, the captcha verifier |
| `backup` | Daily encrypted backup job, part of the prod profile |

The stack uses three networks. The `internal` network is a bridge network. It has no
published ports and it allows egress. The `pytex_net` network is egress isolated. It
sets `internal: true` and it serves only the renderer. The `proxy` network is the
network that Nginx Proxy Manager manages in production. Set `external: true` for it and
reference it there.

## Web Image

`deploy/web/Dockerfile` builds the image in two stages from the repository root. Stage 1
uses Node 22 to build the Angular frontend. It runs `npm ci` and then `npm run build`
with `defaultConfiguration: production`. Stage 2 serves the result with nginx
1.27-alpine. The image bakes in `web/nginx.conf` **and** also mounts it. This lets you
edit production values, for example the proxy manager's `real_ip` CIDR, without a
rebuild.

### nginx Routing and Security Headers

The configuration in `deploy/web/nginx.conf` sets:

- **real_ip**: Finds the real client IP from the proxy manager through
  `X-Forwarded-For`.
- **File uploads**: Two regex locations with a higher body size limit of 11 MB:
  - `/api/applications/[^/]+/attachments`: attachments. This is the primary limit at
    the edge. It works together with the app-level caps, for defense in depth.
  - `/api/invoices/(parse|file)`: invoice uploads (ZUGFeRD or PDF files). These files
    are often larger than 1 MB.
  - General `/api/`: 1 MB. This limit also catches `Transfer-Encoding: chunked`
    requests that have no `Content-Length`.
- **WebSocket upgrade** for live voting at `/api/ws/`, with a 3600-second read timeout.
- **OAuth2 discovery** (RFC 8414 and RFC 9728):
  `/\.well-known/oauth-(authorization-server|protected-resource)` for MCP clients.
- **Security headers** (all set with `always`):
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `X-Frame-Options: DENY`
  - `Content-Security-Policy: default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; font-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'`

## Backend Image (api + worker)

`backend/Dockerfile` builds on Python 3.13-slim. The `api` and `worker` services share
this image. The difference is the `command`. It runs uvicorn for `api` and arq for
`worker`. Key features:

- **Non-root user**: `appuser` (UID 10001). This gives defense in depth against
  container escape.
- **Alembic migrations**: The image includes `migrations/` and `alembic.ini`. This lets
  you initialize a fresh database.
- **MCP package**: `api` mounts `/opt/mcp:ro` from the repository root. This serves
  `GET /api/mcp/package`. The build context is only `../backend`.
- **libmagic1**: Used for MIME sniffing (python-magic, ticket T-13).
- **Health check**: `python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/api/health')"`

## Migrations

`migrate` runs once, **before** `api` and `worker`. Both services set
`depends_on: migrate: service_completed_successfully`. They start only after `migrate`
succeeds. `alembic upgrade head` is idempotent. It skips revisions that are already
applied. This rule also applies at update time:

```bash
cd deploy
docker compose up -d --build   # pulls new images, migrate applies open revisions
```

You can run `migrate` under its own database user, set by `DB_MIGRATION_URL`. This user
differs from the app's runtime user. The migrate container uses the same backend image
and it sets `restart: "no"`.

## pytex: Egress-Isolated Renderer

The `pytex/` service is an internal renderer. It is a FastAPI wrapper around
`pytex_api.render_blob`.

- **Network**: Only on `pytex_net`, with `internal: true`. This blocks all egress, so
  the container has no internet access at runtime, not even to fetch the tectonic
  bundle.
- **Cache warmup**: The build stage loads the tectonic bundle into `/cache-seed`. The
  network is available at build time. The entrypoint script seeds the `pytex_cache`
  volume from `/cache-seed`. The runtime container is then offline (ticket #sec-audit).
  This design blocks shell-escape exfiltration.
- **tectonic v0.15.0**: The image uses deterministic, sha256-verified GitHub release
  binaries (static musl). It does not download anything per request.
- **Endpoints**: `POST /render` converts Markdown and front matter into a PDF or `.tex`
  file. `GET /health` serves the health check.
- **Non-root**: The `pytex` user (UID 10001) has full access to `/cache`, for the seed
  copy.
- **Trust level**: The default is `trusted`. It runs with full toolchain access. It
  **must never** get a host port. Only `api` and `worker` can reach it, through
  `pytex_net`.

## Backup & Restore (T-42)

The `backup` service runs only in the **prod profile** (`--profile prod`). It saves a
daily **encrypted** backup, using age encryption, with:

- **PostgreSQL**: `pg_dump --format=custom`. This gives compression and lets you
  restore selected data.
- **MinIO**: `mc mirror` copies the bucket. This includes attachments and PDFs.
- **Output format**: one `antrag-<UTC-Zeitstempel>.tar.age` file in the `backups`
  volume.
- **Cron**: `BACKUP_CRON` in `.env`. The default is `17 2 * * *`, which runs daily at
  02:17 UTC.
- **Retention**: `BACKUP_RETENTION_DAYS`, default 14 days. The service prunes artifacts
  older than this.
- **Off-host copy**: Optional, through `BACKUP_OFFHOST_RSYNC_TARGET`. This pushes the
  backup with rsync as the transport.

### Encryption

- **Public key** (encrypt only): Set in `BACKUP_AGE_RECIPIENT`, in `.env`. If you do not
  set it, the service does not start.
- **Private key**: Store it **off host**, in a secure place. Never store it in the
  repository or permanently in the stack.
- Restore needs the private key, at `deploy/backup/secrets/age.key`. This path is
  gitignored and mounted read-only.

### Operation

Manual run, for example before an update:
```bash
docker compose --profile backup run --rm backup backup.sh
```

Restore (destructive: it overwrites the database and MinIO, and it asks for
confirmation unless you set `FORCE=1`):
```bash
docker compose stop api worker                    # pause the app
docker compose --profile backup run --rm backup \
  restore.sh /backups/antrag-<ZEITSTEMPEL>.tar.age
docker compose up -d                               # start the app again
```

Full test (seed, backup, destroy, restore, check):
```bash
scripts/restore-smoke.sh
```

## Secrets

All secrets live in `deploy/.env`. Use `.env.example` as the template. Never commit
secrets to the repository. These variables are required: `DATABASE_URL`,
`SESSION_SECRET`, and `MAGIC_LINK_SECRET`. OIDC, SMTP, ALTCHA, and backup features turn
on automatically once you set their values. See [Configuration](Configuration) for the
full reference.

## Proxy Manager

The external Nginx Proxy Manager ends TLS and proxies requests to `web`, either at
`127.0.0.1:8080` or through the `proxy` network. The app trusts `X-Forwarded-*` headers
only from `FORWARDED_ALLOW_IPS`. Enter the proxy manager's IP address or network there.
**Never** enter `*`.

## Operational Notes

- ClamAV loads its virus signatures for several minutes on first start. It sets a long
  `start_period: 300s` value. This is a known timing point during startup.
- `worker` waits only until `clamav` has started, not until it is healthy. This avoids
  a block on the signature reload. Scan tasks retry until clamd is ready.
- Liveness checks: `/healthz` for web (nginx), `/api/health` for api, `/health` for
  pytex, and `arq --check` for worker.
- Smoke test: `scripts/smoke.sh` starts the stack and waits until all services are
  healthy.
