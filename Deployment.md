# Deployment

Ein Compose-Stack auf einer VM, hinter einem **externen** Nginx Proxy Manager.

## Topologie

Einziger Host-Port ist `web` auf `127.0.0.1:8080`. Alle anderen Container hängen nur am
internen Netz — kein Internet-Ingress. Egress bleibt offen (Worker: SMTP/WebDAV/Webhooks,
pytex: tectonic-Bundle offline, api: OIDC).

| Service | Rolle |
|---|---|
| `web` | nginx; serviert die gebaute SPA, routet `/api` → `api` |
| `migrate` | One-Shot: `alembic upgrade head`, dann Exit |
| `api` | FastAPI (uvicorn `--proxy-headers`) |
| `worker` | arq (Mail, nächtlicher Budget-Rollup, Webhooks) |
| `postgres` | PostgreSQL 16 |
| `redis` | Redis 7 (arq-Broker, Rate-Limit, Altcha-Replay) |
| `minio` | S3-Objektspeicher |
| `clamav` | Virenscan |
| `pytex` | interner Markdown→PDF-Renderer (egress-isolated) |
| `altcha` | ALTCHA Sentinel (Captcha-Verifier) |
| `backup` | Tägliches verschlüsseltes Backup (prod-Profil) |

Netze: `internal` (bridge, keine Ports, Egress erlaubt), `pytex_net` (egress-isoliert, `internal: true`, nur für Rendering) und `proxy` (in prod das vom Nginx Proxy Manager verwaltete Netz — dort `external: true` setzen und referenzieren).

## Web-Image

`deploy/web/Dockerfile` baut zweistufig vom Repo-Root: Stage 1 baut mit Node 22 das
Angular-Frontend (via `npm ci` + `npm run build` mit `defaultConfiguration: production`), 
Stage 2 serviert das Ergebnis per nginx 1.27-alpine. `web/nginx.conf` ist ins Image gebacken
**und** zusätzlich gemountet — prod-Edits (z. B. `real_ip`-CIDR des Proxy Managers) gehen damit ohne Rebuild.

### nginx-Routing und Security-Header

Die Konfiguration in `deploy/web/nginx.conf` definiert:

- **real_ip**: erkennt die echte Client-IP vom Proxy-Manager über `X-Forwarded-For`.
- **Datei-Uploads**: zwei regex-locations mit erhöhten Body-Size-Limits (11 MB):
  - `/api/applications/[^/]+/attachments` — Anhänge (primäres Limit am Edge, Defense-in-Depth mit App-Caps)
  - `/api/invoices/(parse|file)` — Rechnungs-Upload (ZUGFeRD/PDF; oft > 1 MB)
  - Allgemeines `/api/` — 1 MB (fängt auch `Transfer-Encoding: chunked` ohne `Content-Length`)
- **WebSocket-Upgrade** für Live-Vote unter `/api/ws/` (3600s read-timeout).
- **OAuth2-Discovery** (RFC 8414/9728): `/\.well-known/oauth-(authorization-server|protected-resource)` für MCP-Clients.
- **Security-Header** (alle mit `always`):
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `X-Frame-Options: DENY`
  - `Content-Security-Policy: default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; font-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'`

## Backend-Image (api + worker)

`backend/Dockerfile` baut auf Python 3.13-slim. Beide `api` und `worker` teilen sich dieses Image;
der Unterschied liegt im `command` (uvicorn vs. arq). Wichtige Features:

- **Non-root Benutzer**: `appuser` (UID 10001) — Defense-in-Depth gegen Container-Escape.
- **Alembic-Migrationen**: liegen im Image (`migrations/`, `alembic.ini`), damit fresh-DB-Init
  möglich ist.
- **MCP-Paket**: `api` mountet `/opt/mcp:ro` aus dem Repo-Root, um `GET /api/mcp/package`
  zu bedienen (Build-Context ist nur `../backend`).
- **libmagic1**: für MIME-Sniffing (python-magic, T-13).
- **Health-Check**: `python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/api/health')"`

## Migrationen

`migrate` läuft als One-Shot **vor** `api`/`worker`; beide haben
`depends_on: migrate: service_completed_successfully` und starten erst nach Erfolg.
`alembic upgrade head` ist idempotent — schon eingespielte Revisionen werden übersprungen.
Daher gilt auch beim Update:

```bash
cd deploy
docker compose up -d --build   # zieht neue Images, migrate spielt offene Revisionen ein
```

Optional läuft `migrate` unter einem eigenen DB-User (`DB_MIGRATION_URL`), getrennt vom
Laufzeit-User der App. Der migrate-Container nutzt dasselbe Backend-Image und `restart: "no"`.

## pytex — Egress-Isolated Renderer

Interner Renderer (`pytex/`), FastAPI um `pytex_api.render_blob`. 

- **Netz**: nur auf `pytex_net` mit `internal: true` — KEIN egress, damit der Container zur Laufzeit
  kein Internet (nicht einmal die Tectonic-Bundle-Fetch) hat.
- **Cache-Warmup**: tectonic-Bundle wird **beim Build** (network verfügbar) ins `/cache-seed`
  geladen. Entrypoint seedet das `pytex_cache`-Volume von dort — der Runtime-Container ist
  dann offline (#sec-audit, verhindert shell-escape Exfiltration).
- **tectonic v0.15.0**: deterministische sha256-verifizierte GitHub-Release-Binaries (static
  musl), keine Download-per-Request.
- **Endpoints**: `POST /render` (Markdown + Frontmatter → PDF/`.tex`), `GET /health` für Healthcheck.
- **Non-root**: `pytex` (UID 10001), mit vollständigem Zugriff auf `/cache` für Seed-Copy.
- **Trust-Level**: Default `trusted` — läuft mit vollem Toolchain-Zugriff, **darf nie** einen
  Host-Port bekommen; erreichbar nur intern über `api` und `worker` via `pytex_net`.

## Backup & Restore (T-42)

Der `backup`-Service läuft nur im **prod-Profil** (`--profile prod`). Es speichert täglich ein
**verschlüsseltes** Backup (age-Kryptographie) mit:

- **PostgreSQL**: `pg_dump --format=custom` (Kompression, selektives Restore)
- **MinIO**: `mc mirror` des Bucket (Anhänge + PDFs)
- **Zielformat**: ein `antrag-<UTC-Zeitstempel>.tar.age` im `backups`-Volume
- **Cron**: `BACKUP_CRON` in `.env` (Default: `17 2 * * *`, 02:17 UTC täglich)
- **Retention**: `BACKUP_RETENTION_DAYS` (Default: 14 Tage); ältere Artefakte werden gepruned
- **Off-host**: optional via `BACKUP_OFFHOST_RSYNC_TARGET` (rsync-Push, Transport-Sache)

### Verschlüsselung

- **Public-Key** (encrypt-only) → `BACKUP_AGE_RECIPIENT` in `.env` — muss gesetzt sein, sonst startet der Service nicht.
- **Private Key** → **off-host** sicher verwahren (nie im Repo, nie dauerhaft im Stack).
- Restore braucht den privaten Key: `deploy/backup/secrets/age.key` (gitignored, ro gemountet).

### Betrieb

Manueller Lauf (z. B. vor einem Update):
```bash
docker compose --profile backup run --rm backup backup.sh
```

Restore (destruktiv — überschreibt DB/MinIO, fragt nach oder `FORCE=1`):
```bash
docker compose stop api worker                    # App pausieren
docker compose --profile backup run --rm backup \
  restore.sh /backups/antrag-<ZEITSTEMPEL>.tar.age
docker compose up -d                               # App wieder starten
```

Volltest (Seed → Backup → Destroy → Restore → Check):
```bash
scripts/restore-smoke.sh
```

## Secrets

Alle in `deploy/.env` (Vorlage `.env.example`), nie im Repo. Pflicht: `DATABASE_URL`,
`SESSION_SECRET`, `MAGIC_LINK_SECRET`. OIDC/SMTP/Altcha/Backup schalten sich frei, sobald ihre
Werte gesetzt sind. Volle Referenz: [Configuration](Configuration).

## Proxy Manager

Der externe NPM terminiert TLS und proxyt auf `web` (`127.0.0.1:8080` oder über das `proxy`-Netz).
Die App vertraut `X-Forwarded-*` nur von `FORWARDED_ALLOW_IPS` — dort die IP/das Netz des Proxy
Managers eintragen, **nie** `*`.

## Betriebshinweise

- ClamAV lädt beim ersten Start mehrere Minuten Signaturen (langes `start_period: 300s`) —
  das ist der bekannte Timing-Punkt beim Hochfahren.
- `worker` wartet nur bis `clamav` gestartet ist (nicht bis healthy), damit nicht auf die
  Signatur-Nachladung blockiert wird — Scan-Tasks retryen, bis clamd bereit ist.
- Liveness: `/healthz` (web, nginx), `/api/health` (api), `/health` (pytex), `arq --check` (worker).
- Smoke: `scripts/smoke.sh` fährt hoch und wartet bis alle Services healthy sind.
