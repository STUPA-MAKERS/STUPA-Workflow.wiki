# Security

Kurz und ehrlich: was tatsächlich implementiert ist. TLS terminiert ausschließlich der
externe Nginx Proxy Manager — die App spricht intern plain HTTP und vertraut den
`X-Forwarded-*`-Headern nur von `FORWARDED_ALLOW_IPS` (Default `127.0.0.1`, nie `*`).

## Authentifizierung

Zwei Identitätstypen, beide über `app/modules/auth/`.

**OIDC/Keycloak (Mitglieder).** Authorization Code + PKCE (S256). `/auth/login` erzeugt
`code_verifier`, `state` und `nonce` und legt sie in einem signierten, 10-Minuten-TTL
Transaktions-Cookie ab. `/auth/callback` prüft `state` gegen das Cookie, tauscht den
Code, verifiziert das `id_token` per RS256 über JWKS (mit Cache und Refresh bei
unbekannter `kid`) inkl. `aud`/`iss`/`exp`/`nonce`, legt eine Server-Session an und
setzt das Session-Cookie. Logout ist RP-Initiated (mit `id_token_hint`).

**Magic-Link (Antragstellende).** Token aus `secrets.token_urlsafe(32)`, in der DB nur
als `HMAC-SHA256(MAGIC_LINK_SECRET, token)` gespeichert — nie im Klartext. Verifikation
mit `hmac.compare_digest` (konstante Zeit). Single-Use über atomares
`WHERE used_at IS NULL`. Token sind an genau eine `application_id` + Scope (`edit`/`view`)
gebunden; das Token reist im URL-Fragment, das Frontend postet es an
`/auth/magic-link/verify` und bekommt ein HttpOnly-Cookie.

## Sessions

Signierte Cookies über `itsdangerous` (`URLSafeTimedSerializer`, konstante-Zeit-Prüfung
beim Laden):

- **Principal-Session** (OIDC) — opaker Server-Side-SID in der `auth_session`-Tabelle,
  Cookie trägt nur den signierten SID. HttpOnly, `Secure` (wenn `COOKIE_SECURE`),
  `SameSite=Lax`. TTL `SESSION_TTL_HOURS`.
- **Applicant-Token** (Magic-Link) — signiert, an App-ID + Scope gebunden.
- **OIDC-Transaktion** — ephemer, nur signiertes Cookie, 10 Min.

## RBAC

Rollen, Permissions und zeitlich begrenzte Zuweisungen leben in der DB (`role`,
`role_permission`, `role_assignment`, `group_mapping`). `resolve_principal()` sammelt
gültige Zuweisungen (Zeitfenster `valid_from ≤ now < valid_until`), optional erweitert um
OIDC-Gruppen→Rollen-Mappings, und aggregiert die Permissions. Default-Rollen
(Migration 0003): **admin, member, manager, protocol, finance**.

Durchgesetzt wird über FastAPI-Dependencies, nicht Decorators:

- `require_principal(*perms)` — 401 ohne Principal, 403 ohne Permission
- `require_group(group)` — Gruppenzugehörigkeit
- `require_applicant(scope)` — Magic-Link-Scope (`edit`/`view`)

## Öffentliche Endpunkte härten

`POST /applications` und die Magic-Link-Endpunkte sind die einzigen ungeschützten
Eingänge und entsprechend gehärtet (`app/modules/antiabuse/`):

- **Altcha (PoW).** `GET /altcha/challenge` liefert eine HMAC-SHA256-signierte
  Challenge; `require_altcha()` verifiziert die Lösung in konstanter Zeit inkl.
  Replay-Schutz (`SET NX` in Redis, In-Memory-Fallback). Echtes HMAC, kein Stub.
- **Rate-Limit (Redis).** Pro IP und pro Mail-Adresse, konfigurierbar — z. B.
  Magic-Link 5/h/IP + 3/h/Mail, Antrag 10/h/IP. 429 mit `Retry-After`.
- **Body-Cap.** Content-Length-Prüfung vor dem Handler → 413 (zusätzlich zu nginx
  `client_max_body_size`).

## Audit

Append-only Hash-Kette (`sha256(prev || canonical)`), serialisiert per Advisory-Lock,
auf DB-Ebene gegen UPDATE/DELETE/TRUNCATE per Trigger gesperrt (Migration 0006).
`audit_writer`-Rolle bekommt nur INSERT/SELECT. Verifizierbar über
`GET /admin/audit/verify`. Kein PII im Log.

## Weitere Header & Defaults

`SecurityHeadersMiddleware` setzt `X-Content-Type-Options: nosniff`,
`Referrer-Policy: no-referrer`, `X-Frame-Options: DENY` und eine restriktive
`Permissions-Policy`. CORS ist bewusst nicht registriert (Cross-Origin aus). Pflicht-
Secrets erzwingen min. 16 Zeichen.

## Roadmap

- Webhook-Signierung (`WEBHOOK_HMAC_KEY`) — Schlüssel in `.env` vorbereitet,
  Dispatch-Handler teils Roadmap.
- ClamAV-Scan der Anhänge im Backend-Code.
