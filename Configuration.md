# Configuration

Alle Secrets und Schalter liegen in `deploy/.env` (Vorlage: `deploy/.env.example`). Die
Datei wird **nie** committet (`.gitignore`). Das Backend lädt sie über
`pydantic-settings` (`app/settings.py`), Variablennamen sind case-insensitive.

## Pflichtwerte

Ohne diese drei startet die API nicht (jeweils min. 16 Zeichen):

| Variable | Zweck |
|---|---|
| `DATABASE_URL` | async-Verbindung der App (`postgresql+asyncpg://…`) |
| `SESSION_SECRET` | Signierung der Server-Session-Cookies |
| `MAGIC_LINK_SECRET` | HMAC-Pepper für Magic-Link-Token-Hashes |

## Feature-Schalter

Drei Funktionsbereiche aktivieren sich automatisch, sobald ihre Werte gesetzt sind —
fehlen sie, bleibt die Funktion sauber aus (kein Crash):

- **OIDC** — aktiv, wenn `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` und
  `OIDC_REDIRECT_URL` gesetzt sind. Sonst antworten `/api/auth/login|callback` mit 404.
- **SMTP/Mail** — aktiv mit gesetztem `SMTP_HOST`. Sonst werden Mails geloggt und
  verworfen, nicht versendet.
- **Altcha** — aktiv mit gesetztem `ALTCHA_HMAC_SECRET`. Sonst liefert
  `/api/altcha/challenge` 404 und die Verifikation ist deaktiviert.

## Variablen

### Datenbank

| Variable | Default | Anmerkung |
|---|---|---|
| `DATABASE_URL` | — | Pflicht |
| `DB_MIGRATION_URL` | = `DATABASE_URL` | eigener Migrator-User (optional) |
| `AUDIT_DB_ROLE` | — | DB-Rolle mit nur INSERT/SELECT auf `audit_entry` |

### Redis / Storage

| Variable | Default |
|---|---|
| `REDIS_URL` | `redis://redis:6379/0` |
| `MINIO_ENDPOINT` / `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` / `MINIO_BUCKET` | — |

### Proxy

| Variable | Default | Anmerkung |
|---|---|---|
| `FORWARDED_ALLOW_IPS` | `127.0.0.1` | IP/Netz des Proxy Managers; **nie** `*` in prod |
| `PUBLIC_BASE_URL` | — | öffentliche Basis-URL (Redirects, Mail-Links) |
| `CORS_ALLOW_ORIGINS` | leer | CORS standardmäßig aus |

### OIDC / Keycloak

`OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URL`,
`OIDC_SCOPES`, `OIDC_GROUPS_CLAIM`, `OIDC_POST_LOGOUT_REDIRECT_URL`.

### Cookies / Sessions

`SESSION_COOKIE_NAME`, `APPLICANT_COOKIE_NAME`, `OIDC_TX_COOKIE_NAME`,
`SESSION_TTL_HOURS`, `COOKIE_SECURE`. Magic-Link-TTLs: `MAGIC_LINK_EDIT_TTL_DAYS`,
`MAGIC_LINK_ACTION_TTL_MINUTES`.

### Mail

`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_STARTTLS`/`SMTP_SSL`,
`SMTP_TIMEOUT_SECONDS`, `MAIL_FROM`, `MAIL_FROM_NAME`, `MAIL_DEFAULT_LANG`,
`MAIL_MAX_TRIES`, `MAIL_RETRY_BACKOFF_SECONDS`.

### Anti-Abuse

| Variable | Default | Anmerkung |
|---|---|---|
| `ALTCHA_HMAC_SECRET` | — | aktiviert Captcha-Verifikation |
| `ALTCHA_MAX_NUMBER`, `ALTCHA_CHALLENGE_TTL_SECONDS` | | PoW-Schwierigkeit / -Gültigkeit |
| `RATE_LIMIT_ENABLED` | true | global an/aus |
| `RL_MAGIC_LINK_IP_PER_HOUR` | 5 | Magic-Link-Anfragen pro IP |
| `RL_MAGIC_LINK_MAIL_PER_HOUR` | 3 | … pro Mail-Adresse |
| `RL_MAGIC_LINK_VERIFY_IP_PER_HOUR` | 100 | Verify pro IP |
| `RL_APPLICATIONS_IP_PER_HOUR` | 10 | Antrags-Erstellung pro IP |
| `MAX_APPLICATION_PAYLOAD_BYTES` | 65536 | Body-Cap Antrag |
| `MAX_AUTH_PAYLOAD_BYTES` | 8192 | Body-Cap Auth |

> Der `altcha`-Container (ALTCHA Sentinel) hat seine eigenen Env-Werte
> (`ALTCHA_ROOT_PASSWORD`, `ALTCHA_HMAC_SECRET`). Das HMAC-Secret muss mit dem des
> Backends übereinstimmen, damit Challenges verifizierbar sind. Erst-Login `root` /
> `<ALTCHA_ROOT_PASSWORD>` — vor prod ändern.

### pytex

`PYTEX_URL` (`http://pytex:8099`), `PYTEX_TRUST` (`trusted`), optional
`PYTEX_DEFAULT_OUTPUT`, `PYTEX_DEFAULT_TRUST`, `PYTEX_MAX_BODY_BYTES` (4 MiB).

### Webhooks (Roadmap-Anbindung)

`WEBHOOK_HMAC_KEY`, `WEBHOOK_ALLOWLIST`, Nextcloud-WebDAV (`NEXTCLOUD_*`) — in der
`.env`-Vorlage vorbereitet; die Consumer-Seite ist teils noch Roadmap.
