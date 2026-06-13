# Configuration

Alle Secrets und Schalter liegen in `deploy/.env` (Vorlage: `deploy/.env.example`). Die
Datei wird **nie** committet (`.gitignore`). Das Backend lädt sie über
`pydantic-settings` (`app/settings.py`), Variablennamen sind case-insensitive.

## Pflicht-Secrets

Ohne diese drei startet die API nicht (jeweils min. 16 Zeichen):

| Variable | Zweck |
|---|---|
| `DATABASE_URL` | async-Verbindung der App (`postgresql+asyncpg://…`) |
| `SESSION_SECRET` | Signierung der Server-Session-Cookies |
| `MAGIC_LINK_SECRET` | HMAC-Pepper für Magic-Link-Token-Hashes |

## Feature-Schalter

Mehrere Funktionsbereiche aktivieren sich automatisch, sobald ihre Werte gesetzt sind —
fehlen sie, bleibt die Funktion sauber aus (kein Crash):

- **OIDC** — aktiv, wenn `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` und
  `OIDC_REDIRECT_URL` gesetzt sind. Sonst antworten `/api/auth/login|callback` mit 503.
- **SMTP/Mail** — aktiv mit gesetztem `SMTP_HOST`. Sonst werden Mails geloggt und
  verworfen, nicht versendet.
- **MinIO/Attachments** — aktiv mit gesetztem `MINIO_ENDPOINT`. Sonst ist File-Upload
  deaktiviert (POST /attachments → 503).
- **ClamAV** — aktiv mit gesetztem `CLAMAV_HOST`. Sonst bleiben Uploads in Quarantäne
  (`scanned=false`), kein Download.
- **Altcha** — aktiv mit gesetztem `ALTCHA_HMAC_SECRET`. Sonst ist die Captcha-Verifikation
  deaktiviert.

## Variablen nach Bereich

### Basis & Betrieb

| Variable | Default | Anmerkung |
|---|---|---|
| `APP_NAME` | `Antragsplattform API` | |
| `APP_VERSION` | `0.0.2` | |
| `ENVIRONMENT` | `development` | |
| `LOG_LEVEL` | `INFO` | |
| `PUBLIC_BASE_URL` | `http://localhost` | öffentliche Basis-URL (Redirects, Mail-Links) |

### Datenbank

| Variable | Default | Anmerkung |
|---|---|---|
| `DATABASE_URL` | — | **Pflicht** |
| `DB_MIGRATION_URL` | = `DATABASE_URL` | dedizierter Migrator-User (optional) |
| `AUDIT_DB_ROLE` | — | DB-Rolle mit nur INSERT/SELECT auf `audit_entry` |

### Redis & Object-Storage

| Variable | Default | Anmerkung |
|---|---|---|
| `REDIS_URL` | `redis://redis:6379/0` | |
| `MINIO_ENDPOINT` | — | aktiviert File-Upload |
| `MINIO_ACCESS_KEY` | — | |
| `MINIO_SECRET_KEY` | — | |
| `MINIO_BUCKET` | `attachments` | |
| `MINIO_SECURE` | `false` | TLS zur MinIO-API |

### File-Upload (Attachments)

| Variable | Default | Anmerkung |
|---|---|---|
| `ATTACHMENT_MAX_BYTES` | 10485760 (10 MiB) | Upload-Größenlimit |
| `ATTACHMENT_URL_TTL_SECONDS` | 300 | Lebensdauer signierter Download-URLs |

### ClamAV (Virus-Scan)

| Variable | Default | Anmerkung |
|---|---|---|
| `CLAMAV_HOST` | — | aktiviert den Scan; ohne Host bleiben Uploads in Quarantäne |
| `CLAMAV_PORT` | 3310 | |
| `CLAMAV_TIMEOUT_SECONDS` | 60 | Scan-Timeout |
| `SCAN_MAX_TRIES` | 5 | Worker-Retry: max. Versuche |
| `SCAN_RETRY_BACKOFF_SECONDS` | 30 | Worker-Retry: Backoff-Basis (Sekunden) |

### Proxy & CORS

| Variable | Default | Anmerkung |
|---|---|---|
| `FORWARDED_ALLOW_IPS` | `127.0.0.1` | IP/Netz des Reverse-Proxy; **nie** `*` in prod (security.md §3) |
| `CORS_ALLOW_ORIGINS` | leer | CORS standardmäßig aus |

### CSRF (Double-Submit)

| Variable | Default | Anmerkung |
|---|---|---|
| `CSRF_ENABLED` | `true` | Schützt cookie-authentifizierte schreibende Requests |
| `CSRF_COOKIE_NAME` | `XSRF-TOKEN` | Cookie-Name; Angular-Standard |
| `CSRF_HEADER_NAME` | `X-XSRF-TOKEN` | Header-Name; Angular-Standard |

### OIDC / Keycloak

| Variable | Default | Anmerkung |
|---|---|---|
| `OIDC_ISSUER` | — | aktiviert OIDC (mit Client-Secret und Redirect-URL) |
| `OIDC_CLIENT_ID` | — | |
| `OIDC_CLIENT_SECRET` | — | min. 16 Zeichen |
| `OIDC_REDIRECT_URL` | — | |
| `OIDC_SCOPES` | `openid email profile` | |
| `OIDC_GROUPS_CLAIM` | `groups` | OIDC-Claim-Name für Rollen/Gruppen |
| `OIDC_POST_LOGOUT_REDIRECT_URL` | — | optional; Ziel nach Logout |
| `BOOTSTRAP_ADMIN_SUBJECTS` | leer | OIDC-`sub`s (kommagetrennt); erhalten `admin`-Rolle beim Startup |
| `BOOTSTRAP_ADMIN_EMAILS` | leer | E-Mails (kommagetrennt); erhalten `admin`-Rolle beim Login |

### OAuth2 / MCP-Clients

| Variable | Default | Anmerkung |
|---|---|---|
| `OAUTH_MCP_CLIENT_ID` | `antragsplattform-mcp` | Öffentlicher Client (PKCE); nur mit OIDC aktiv |
| `OAUTH_TX_COOKIE_NAME` | `ap_oauth_tx` | Cookie für OAuth2-Transaktionsstate |
| `OAUTH_CODE_TTL_SECONDS` | 300 | Authorization-Code: 5 min |
| `OAUTH_ACCESS_TTL_SECONDS` | 3600 | Access-Token: 1 h |
| `OAUTH_REFRESH_TTL_SECONDS` | 2592000 | Refresh-Token: 30 d |
| `MCP_PACKAGE_DIR` | — | Quellverzeichnis des MCP-Pakets; `None` = relativ zur Repo-Wurzel |

### Session- & Applicant-Cookies

| Variable | Default | Anmerkung |
|---|---|---|
| `SESSION_COOKIE_NAME` | `ap_session` | |
| `APPLICANT_COOKIE_NAME` | `ap_applicant` | für unverifizierte Applicants |
| `OIDC_TX_COOKIE_NAME` | `ap_oidc_tx` | für OIDC-Transaktionsstate |
| `SESSION_TTL_HOURS` | 12 | |
| `COOKIE_SECURE` | `true` | `Secure`-Flag; sollte in prod `true` sein |

### Magic-Links

| Variable | Default | Anmerkung |
|---|---|---|
| `MAGIC_LINK_EDIT_TTL_DAYS` | 7 | Gültigkeit von Edit-Links |
| `MAGIC_LINK_ACTION_TTL_MINUTES` | 15 | Gültigkeit von Action-Links (Verify) |

### SMTP / Mail

| Variable | Default | Anmerkung |
|---|---|---|
| `SMTP_HOST` | — | aktiviert echten Versand; leer = Mails werden geloggt |
| `SMTP_PORT` | 587 | |
| `SMTP_USER` | — | |
| `SMTP_PASSWORD` | — | Secret; wird **nie** geloggt |
| `SMTP_STARTTLS` | `true` | STARTTLS auf Port 587 |
| `SMTP_SSL` | `false` | implizites TLS auf Port 465 |
| `SMTP_TIMEOUT_SECONDS` | 30 | |
| `MAIL_FROM` | `noreply@antragsplattform.local` | |
| `MAIL_FROM_NAME` | `Antragsplattform` | |
| `MAIL_DEFAULT_LANG` | `de` | Standardsprache für Templates |
| `MAIL_MAX_TRIES` | 5 | Worker-Retry: max. Versuche |
| `MAIL_RETRY_BACKOFF_SECONDS` | 30 | Worker-Retry: Backoff-Basis |

### Anti-Abuse & Rate-Limiting

| Variable | Default | Anmerkung |
|---|---|---|
| `RATE_LIMIT_ENABLED` | `true` | global an/aus |
| `RL_MAGIC_LINK_IP_PER_HOUR` | 5 | Magic-Link-Anfragen pro IP/h |
| `RL_MAGIC_LINK_MAIL_PER_HOUR` | 3 | Magic-Link-Anfragen pro Mail/h |
| `RL_MAGIC_LINK_VERIFY_IP_PER_HOUR` | 20 | Verify (Token-Validierung) pro IP/h |
| `RL_APPLICATIONS_IP_PER_HOUR` | 10 | Antrags-Erstellung pro IP/h |
| `RL_ATTACHMENTS_PER_HOUR` | 30 | File-Upload pro Applicant/h |
| `RL_DEFAULT_WRITE_PER_HOUR` | 100 | Standard-Limit auf allen schreibenden Endpunkten (IP-keyed) |
| `MAX_APPLICATION_PAYLOAD_BYTES` | 65536 | Body-Cap POST /applications |
| `MAX_AUTH_PAYLOAD_BYTES` | 8192 | Body-Cap Auth-POSTs (magic-link/verify) |

### Altcha (Proof-of-Work Captcha)

| Variable | Default | Anmerkung |
|---|---|---|
| `ALTCHA_HMAC_SECRET` | — | aktiviert Captcha-Verifikation; min. 16 Zeichen |
| `ALTCHA_MAX_NUMBER` | 100000 | PoW-Schwierigkeit (Suchraum) |
| `ALTCHA_CHALLENGE_TTL_SECONDS` | 300 | Challenge-Gültigkeit + Replay-Fenster |

> Der `altcha`-Container (ALTCHA Sentinel) hat seine eigenen Env-Werte
> (`ALTCHA_ROOT_PASSWORD`, `ALTCHA_HMAC_SECRET`). Das HMAC-Secret muss mit dem des
> Backends übereinstimmen, damit Challenges verifizierbar sind. Erst-Login `root` /
> `<ALTCHA_ROOT_PASSWORD>` — vor prod ändern.

### PDF-Rendering (pytex)

| Variable | Default | Anmerkung |
|---|---|---|
| `PYTEX_URL` | `http://pytex:8099` | URL des pytex-Service |
| `PYTEX_TRUST` | `trusted` | Trust-Level; `trusted` = Bundle freigeschaltet |
| `PYTEX_TIMEOUT_SECONDS` | 120 | Request-Timeout |
| `PDF_MAX_TRIES` | 4 | Worker-Retry: max. Versuche |
| `PDF_RETRY_BACKOFF_SECONDS` | 30 | Worker-Retry: Backoff-Basis |
| `PDF_URL_TTL_SECONDS` | 300 | Lebensdauer signierter Ergebnis-URLs |

### Webhooks (Roadmap-Anbindung)

| Variable | Default | Anmerkung |
|---|---|---|
| `WEBHOOK_TIMEOUT_SECONDS` | 10.0 | |
| `WEBHOOK_MAX_TRIES` | 5 | Retry: max. Versuche |
| `WEBHOOK_RETRY_BACKOFF_SECONDS` | 30 | Retry: Backoff-Basis |
| `WEBHOOK_HOST_ALLOWLIST` | leer | optionale Host-Allowlist (zusätzlich zu SSRF-Guard) |

### Delegation (Vertretung)

| Variable | Default | Anmerkung |
|---|---|---|
| `DELEGATION_VOTING_ENABLED` | `false` | Stimmrecht-Delegation aktivieren (satzungsrechtlicher Vorbehalt) |
| `LOCAL_TIMEZONE` | `Europe/Berlin` | Zeitzone für Sitzungstermine und Deadline-Berechnungen |

### Deadlines / Cron-Tasks

| Variable | Default | Anmerkung |
|---|---|---|
| `DEADLINE_REMINDER_LEAD_MINUTES` | 1440 (24 h) | Vorlauf für `deadline_approaching`-Erinnerungen |

### Nextcloud (WebDAV-Export)

| Variable | Default | Anmerkung |
|---|---|---|
| `NEXTCLOUD_WEBDAV_URL` | — | WebDAV-Endpunkt (z.B. `https://cloud.example/remote.php/dav/files/user/`) |
| `NEXTCLOUD_USER` | — | |
| `NEXTCLOUD_APP_PASSWORD` | — | Secret; wird **nie** geloggt |
| `NEXTCLOUD_BASE_PATH` | — | Basis-Verzeichnis (z.B. `Antraege/`) |

### Backup & Restore (optional)

| Variable | Default | Anmerkung |
|---|---|---|
| `BACKUP_AGE_RECIPIENT` | — | age-Public-Key; leer = Backup-Service startet nicht |
| `BACKUP_RETENTION_DAYS` | 14 | ältere Artefakte werden gelöscht |
| `BACKUP_CRON` | `17 2 * * *` | busybox-cron-Spezifikation (täglich 02:17) |
| `BACKUP_AGE_IDENTITY` | `/secrets/age.key` | private age-Key (read-only Container-Mount) |
| `BACKUP_OFFHOST_RSYNC_TARGET` | — | optional; rsync-Ziel für Off-Host-Push |
