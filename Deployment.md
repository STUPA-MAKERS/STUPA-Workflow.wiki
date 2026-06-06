# Deployment

Ein Compose-Stack auf einer VM, hinter einem **externen** Nginx Proxy Manager.

## Topologie

Einziger Host-Port ist `web` auf `127.0.0.1:8080`. Alle anderen Container hängen nur am
internen Netz — kein Internet-Ingress. Egress bleibt offen (Worker: SMTP/WebDAV/Webhooks,
pytex: tectonic-Bundle, api: OIDC).

| Service | Rolle |
|---|---|
| `web` | nginx; serviert die gebaute SPA, routet `/api` → `api` |
| `migrate` | One-Shot: `alembic upgrade head`, dann Exit |
| `api` | FastAPI (uvicorn `--proxy-headers`) |
| `worker` | arq (Mail, nächtlicher Budget-Rollup) |
| `postgres` | PostgreSQL 16 |
| `redis` | Redis 7 (arq-Broker, Rate-Limit, Altcha-Replay) |
| `minio` | S3-Objektspeicher |
| `clamav` | Virenscan |
| `pytex` | interner Markdown→PDF-Renderer |
| `altcha` | ALTCHA Sentinel (Captcha-Verifier) |

Netze: `internal` (bridge, keine Ports) und `proxy` (in prod das vom Nginx Proxy Manager
verwaltete Netz — dort `external: true` setzen und referenzieren).

## Web-Image

`deploy/web/Dockerfile` baut zweistufig vom Repo-Root: Stage 1 baut mit Node das
Angular-Frontend, Stage 2 serviert das Ergebnis per nginx. `web/nginx.conf` ist ins
Image gebacken **und** zusätzlich gemountet — prod-Edits (z. B. `real_ip`-CIDR des Proxy
Managers) gehen damit ohne Rebuild.

## Migrationen

`migrate` läuft einmalig vor `api`/`worker`; beide haben
`depends_on: migrate: service_completed_successfully` und starten erst nach Erfolg.
`alembic upgrade head` ist idempotent — schon eingespielte Revisionen werden
übersprungen. Daher gilt auch beim Update:

```bash
cd deploy
docker compose up -d --build   # zieht neue Images, migrate spielt offene Revisionen ein
```

Optional läuft `migrate` unter einem eigenen DB-User (`DB_MIGRATION_URL`), getrennt vom
Laufzeit-User der App.

## Secrets

Alle in `deploy/.env` (Vorlage `.env.example`), nie im Repo. Pflicht: `DATABASE_URL`,
`SESSION_SECRET`, `MAGIC_LINK_SECRET`. OIDC/SMTP/Altcha schalten sich frei, sobald ihre
Werte gesetzt sind. Volle Referenz: [Configuration](Configuration).

## Proxy Manager

Der externe NPM terminiert TLS und proxyt auf `web` (`127.0.0.1:8080` bzw. über das
`proxy`-Netz). Die App vertraut `X-Forwarded-*` nur von `FORWARDED_ALLOW_IPS` — dort die
IP/das Netz des Proxy Managers eintragen, **nie** `*`.

## pytex

Interner Renderer (`pytex/`), FastAPI um `pytex_api.render_blob`. `POST /render` nimmt
Markdown (YAML-Frontmatter wählt die Variante) und liefert PDF oder `.tex`; `GET /health`
für den Healthcheck. tectonic-Bundle wird lazy in ein Cache-Volume geladen (danach
offline). Trust-Level Default `trusted` — der Service läuft mit vollem Toolchain-Zugriff
und **darf nie** einen Host-Port bekommen; erreichbar nur intern über `api`.

## Betriebshinweise

- ClamAV lädt beim ersten Start mehrere Minuten Signaturen (langes `start_period`) —
  das ist der bekannte Timing-Punkt beim Hochfahren.
- Liveness: `/healthz` (web), `/api/health` (api), `/health` (pytex).
- Smoke: `scripts/smoke.sh` fährt hoch und wartet bis healthy.
