# Configuration

All secrets and feature switches live in `deploy/.env`. The template is
`deploy/.env.example`. Git **never** commits this file. See `.gitignore`. The backend
loads the file with `pydantic-settings` in `app/settings.py`. Variable names are
case-insensitive.

## Required Secrets

The API does not start without these three secrets. Each needs at least 16 characters.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | The async connection string for the app (`postgresql+asyncpg://…`) |
| `SESSION_SECRET` | Signs the server session cookies |
| `MAGIC_LINK_SECRET` | The HMAC pepper for magic-link token hashes |

## Feature Switches

Several features turn on automatically when you set their values. If a value is
missing, the feature stays off. The app does not crash.

- **OIDC** — Active when you set `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`,
  and `OIDC_REDIRECT_URL`. Otherwise `/api/auth/login|callback` returns 503.
- **SMTP/Mail** — Active when you set `SMTP_HOST`. Otherwise the app logs and discards
  mail instead of sending it.
- **MinIO/Attachments** — Active when you set `MINIO_ENDPOINT`. Otherwise file upload is
  off (`POST /attachments` returns 503).
- **ClamAV** — Active when you set `CLAMAV_HOST`. Otherwise uploads stay in quarantine
  (`scanned=false`) and download is not possible.
- **Altcha** — Active when you set `ALTCHA_HMAC_SECRET`. Otherwise captcha verification
  is off.

## Variables by Area

### Basics and Operations

| Variable | Default | Note |
|---|---|---|
| `APP_NAME` | `Antragsplattform API` | |
| `APP_VERSION` | `0.0.2` | |
| `ENVIRONMENT` | `development` | |
| `LOG_LEVEL` | `INFO` | |
| `PUBLIC_BASE_URL` | `http://localhost` | The public base URL for redirects and mail links |

### Database

| Variable | Default | Note |
|---|---|---|
| `DATABASE_URL` | — | **Required** |
| `DB_MIGRATION_URL` | = `DATABASE_URL` | A dedicated migration user. Optional |
| `AUDIT_DB_ROLE` | — | A database role with only INSERT and SELECT rights on `audit_entry` |

### Redis and Object Storage

| Variable | Default | Note |
|---|---|---|
| `REDIS_URL` | `redis://redis:6379/0` | |
| `MINIO_ENDPOINT` | — | Turns on file upload |
| `MINIO_ACCESS_KEY` | — | |
| `MINIO_SECRET_KEY` | — | |
| `MINIO_BUCKET` | `attachments` | |
| `MINIO_SECURE` | `false` | TLS for the MinIO API |

### File Upload (Attachments)

| Variable | Default | Note |
|---|---|---|
| `ATTACHMENT_MAX_BYTES` | 10485760 (10 MiB) | The upload size limit |
| `ATTACHMENT_URL_TTL_SECONDS` | 300 | The lifetime of signed download URLs |

### ClamAV (Virus Scan)

| Variable | Default | Note |
|---|---|---|
| `CLAMAV_HOST` | — | Turns on the scan. Uploads stay in quarantine without a host. |
| `CLAMAV_PORT` | 3310 | |
| `CLAMAV_TIMEOUT_SECONDS` | 60 | The scan timeout |
| `SCAN_MAX_TRIES` | 5 | Worker retry: maximum tries |
| `SCAN_RETRY_BACKOFF_SECONDS` | 30 | Worker retry: backoff base, in seconds |

### Proxy and CORS

| Variable | Default | Note |
|---|---|---|
| `FORWARDED_ALLOW_IPS` | `127.0.0.1` | The IP address or network of the reverse proxy. **Never** use `*` in production (security.md §3). |
| `CORS_ALLOW_ORIGINS` | empty | CORS is off by default |

### CSRF (Double Submit)

| Variable | Default | Note |
|---|---|---|
| `CSRF_ENABLED` | `true` | Protects cookie-authenticated write requests |
| `CSRF_COOKIE_NAME` | `XSRF-TOKEN` | The cookie name. This is the Angular default. |
| `CSRF_HEADER_NAME` | `X-XSRF-TOKEN` | The header name. This is the Angular default. |

### OIDC / Keycloak

| Variable | Default | Note |
|---|---|---|
| `OIDC_ISSUER` | — | Turns on OIDC, together with the client secret and redirect URL |
| `OIDC_CLIENT_ID` | — | |
| `OIDC_CLIENT_SECRET` | — | At least 16 characters |
| `OIDC_REDIRECT_URL` | — | |
| `OIDC_SCOPES` | `openid email profile` | |
| `OIDC_GROUPS_CLAIM` | `groups` | The OIDC claim name for roles and groups |
| `OIDC_POST_LOGOUT_REDIRECT_URL` | — | Optional. The target after logout. |
| `BOOTSTRAP_ADMIN_SUBJECTS` | empty | A comma-separated list of OIDC `sub` values. Each gets the `admin` role at startup. |
| `BOOTSTRAP_ADMIN_EMAILS` | empty | A comma-separated list of email addresses. Each gets the `admin` role at login. |

### OAuth2 / MCP Clients

| Variable | Default | Note |
|---|---|---|
| `OAUTH_MCP_CLIENT_ID` | `antragsplattform-mcp` | A public client that uses PKCE. Active only with OIDC. |
| `OAUTH_TX_COOKIE_NAME` | `ap_oauth_tx` | The cookie for OAuth2 transaction state |
| `OAUTH_CODE_TTL_SECONDS` | 300 | Authorization code lifetime: 5 minutes |
| `OAUTH_ACCESS_TTL_SECONDS` | 3600 | Access token lifetime: 1 hour |
| `OAUTH_REFRESH_TTL_SECONDS` | 2592000 | Refresh token lifetime: 30 days |
| `MCP_PACKAGE_DIR` | — | The source directory of the MCP package. `None` means relative to the repository root. |

### Session and Applicant Cookies

| Variable | Default | Note |
|---|---|---|
| `SESSION_COOKIE_NAME` | `ap_session` | |
| `APPLICANT_COOKIE_NAME` | `ap_applicant` | For unverified applicants |
| `OIDC_TX_COOKIE_NAME` | `ap_oidc_tx` | For OIDC transaction state |
| `SESSION_TTL_HOURS` | 12 | |
| `COOKIE_SECURE` | `true` | The `Secure` flag. Set this to `true` in production. |

### Magic Links

| Variable | Default | Note |
|---|---|---|
| `MAGIC_LINK_EDIT_TTL_DAYS` | 7 | The validity period of edit links |
| `MAGIC_LINK_ACTION_TTL_MINUTES` | 15 | The validity period of action links, for example verify links |

### SMTP / Mail

| Variable | Default | Note |
|---|---|---|
| `SMTP_HOST` | — | Turns on real delivery. When empty, the app logs mail instead. |
| `SMTP_PORT` | 587 | |
| `SMTP_USER` | — | |
| `SMTP_PASSWORD` | — | A secret. The app **never** logs this value. |
| `SMTP_STARTTLS` | `true` | STARTTLS on port 587 |
| `SMTP_SSL` | `false` | Implicit TLS on port 465 |
| `SMTP_TIMEOUT_SECONDS` | 30 | |
| `MAIL_FROM` | `noreply@antragsplattform.local` | |
| `MAIL_FROM_NAME` | `Antragsplattform` | |
| `MAIL_DEFAULT_LANG` | `de` | The default language for templates |
| `MAIL_MAX_TRIES` | 5 | Worker retry: maximum tries |
| `MAIL_RETRY_BACKOFF_SECONDS` | 30 | Worker retry: backoff base |

### Anti-Abuse and Rate Limiting

| Variable | Default | Note |
|---|---|---|
| `RATE_LIMIT_ENABLED` | `true` | The global on/off switch |
| `RL_MAGIC_LINK_IP_PER_HOUR` | 5 | Magic-link requests per IP, per hour |
| `RL_MAGIC_LINK_MAIL_PER_HOUR` | 3 | Magic-link requests per email address, per hour |
| `RL_MAGIC_LINK_VERIFY_IP_PER_HOUR` | 20 | Verify calls, meaning token checks, per IP, per hour |
| `RL_APPLICATIONS_IP_PER_HOUR` | 10 | Application creation calls per IP, per hour |
| `RL_ATTACHMENTS_PER_HOUR` | 30 | File uploads per applicant, per hour |
| `RL_DEFAULT_WRITE_PER_HOUR` | 100 | The default limit on all write endpoints, keyed by IP |
| `MAX_APPLICATION_PAYLOAD_BYTES` | 65536 | The body size cap for `POST /applications` |
| `MAX_AUTH_PAYLOAD_BYTES` | 8192 | The body size cap for auth POST calls, such as magic-link and verify |

### Altcha (Proof-of-Work Captcha)

| Variable | Default | Note |
|---|---|---|
| `ALTCHA_HMAC_SECRET` | — | Turns on captcha verification. Use at least 16 characters. |
| `ALTCHA_MAX_NUMBER` | 100000 | The proof-of-work difficulty, meaning the search space |
| `ALTCHA_CHALLENGE_TTL_SECONDS` | 300 | The challenge validity period and replay window |

> The `altcha` container, which runs ALTCHA Sentinel, has its own environment values:
> `ALTCHA_ROOT_PASSWORD` and `ALTCHA_HMAC_SECRET`. The HMAC secret must match the
> backend value. This match lets the backend verify challenges. The first login uses
> `root` and `<ALTCHA_ROOT_PASSWORD>`. Change these before production.

### PDF Rendering (pytex)

| Variable | Default | Note |
|---|---|---|
| `PYTEX_URL` | `http://pytex:8099` | The URL of the pytex service |
| `PYTEX_TRUST` | `trusted` | The trust level. `trusted` unlocks the full bundle. |
| `PYTEX_TIMEOUT_SECONDS` | 120 | The request timeout |
| `PDF_MAX_TRIES` | 4 | Worker retry: maximum tries |
| `PDF_RETRY_BACKOFF_SECONDS` | 30 | Worker retry: backoff base |
| `PDF_URL_TTL_SECONDS` | 300 | The lifetime of signed result URLs |

### Webhooks (Roadmap Integration)

| Variable | Default | Note |
|---|---|---|
| `WEBHOOK_TIMEOUT_SECONDS` | 10.0 | |
| `WEBHOOK_MAX_TRIES` | 5 | Retry: maximum tries |
| `WEBHOOK_RETRY_BACKOFF_SECONDS` | 30 | Retry: backoff base |
| `WEBHOOK_HOST_ALLOWLIST` | empty | An optional host allowlist, in addition to the SSRF guard |

### Delegation

| Variable | Default | Note |
|---|---|---|
| `DELEGATION_VOTING_ENABLED` | `false` | Turns on vote delegation. Check your bylaws before you enable this. |
| `LOCAL_TIMEZONE` | `Europe/Berlin` | The time zone for meeting dates and deadline calculations |

### Deadlines / Cron Tasks

| Variable | Default | Note |
|---|---|---|
| `DEADLINE_REMINDER_LEAD_MINUTES` | 1440 (24 h) | The lead time for `deadline_approaching` reminders |

### Nextcloud (WebDAV Export)

| Variable | Default | Note |
|---|---|---|
| `NEXTCLOUD_WEBDAV_URL` | — | The WebDAV endpoint, for example `https://cloud.example/remote.php/dav/files/user/` |
| `NEXTCLOUD_USER` | — | |
| `NEXTCLOUD_APP_PASSWORD` | — | A secret. The app **never** logs this value. |
| `NEXTCLOUD_BASE_PATH` | — | The base directory, for example `Antraege/` |

### Backup and Restore (Optional)

| Variable | Default | Note |
|---|---|---|
| `BACKUP_AGE_RECIPIENT` | — | The age public key. When empty, the backup service does not start. |
| `BACKUP_RETENTION_DAYS` | 14 | The service deletes older artifacts after this period |
| `BACKUP_CRON` | `17 2 * * *` | A busybox cron expression. This runs daily at 02:17. |
| `BACKUP_AGE_IDENTITY` | `/secrets/age.key` | The private age key, mounted read-only in the container |
| `BACKUP_OFFHOST_RSYNC_TARGET` | — | Optional. The rsync target for off-host push. |
