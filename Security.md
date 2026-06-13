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

### Permission-Katalog

Der autoritative Permission-Katalog (`app/shared/permissions.py`) deckt:

**Anträge** — `application.read`, `application.read_all`, `application.create`,
`application.transition`, `application.manage`, `application.edit_any`, `application.export`.

**Forms & Flows** — `form.configure`, `flow.configure`.

**Abstimmungen** — `vote.cast` (nur human per Ballot-Endpoint, kein API-Token), `vote.manage`.

**Sitzungen & Protokoll** — `meeting.manage`, `meeting.delete_finalized`, `protocol.finalize`.

**Budget** — `budget.view`, `budget.structure` (Baum/HHJ/Zuteilungen), `budget.book`
(Buchungen/Umbuchungen), `budget.export`.

**Accounts** — `account.manage`.

**Webhooks & Audit** — `webhook.manage`, `audit.read`, `audit.verify`.

**Per-Page Admin-Permissions** (granular, ab Migration 0019):
- `admin.site` — Site-Konfiguration
- `admin.gremien` — Gremium-Verwaltung
- `admin.types` — Antrag-Typen
- `admin.roles` — Rollen-Definitionen
- `admin.users` — Benutzer + Rollenzuweisungen
- `admin.group_mappings` — IdP-Gruppen → Rollen
- `admin.gremium_roles` — Gremium-spezifische Rollen
- `admin.delegations` — Delegationen/Stellvertreter
- `admin.deadlines` — Fristen-Policies
- `admin.notifications` — Benachrichtigungs-Konfiguration

**MCP** — `mcp.use` — OAuth-Token für Agenten (explizit zuweisbar, Admins haben Bypass).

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

## Eingangs-Validierung & Input-Härtung

**JsonLogic-Verschachtelung** — `visibleIf`/`compute` in Form-Feldern und Guard-/Action-
Ausdrücken laufen über einen dedizierten Evaluator (`app/shared/jsonlogic.py`) mit
Recursion-Tiefe-Cap (`_MAX_DEPTH = 64`), um `RecursionError` bei tief verschachtelten
Eingaben zu blocken.

**Form-Validierungsmuster (ReDoS)** — Admin-verfasste Regex-Patterns in Form-Feldvalidierungen
laufen synchron gegen anonyme Antworteingaben (`app/shared/config_schemas.py`). Die Schranken:
- **Länge** ≤ 200 Zeichen (`_MAX_PATTERN_LEN`)
- **Nested Unbounded Quantifiers** — Patterns mit katastrophalem Backtracking
  (z. B. `(a+)+`) werden beim Speichern abgelehnt (Best-Effort-ReDoS-Detektor über
  `re._parser`).

## Outbound-Webhooks: SSRF-Defence

Webhooks sind HTTP POST an beliebige URLs (`app/modules/webhooks/ssrf.py`). Vor jedem
Versand werden drei Kontrollpunkte geprüft:

1. **Schema** — nur `http` oder `https`.
2. **Allowlist** (optional) — Host muss in der pro-Webhook-Allowlist stehen.
3. **Ziel-IP** — die aufgelöste IP (alle A/AAAA-Records) darf **nicht** non-global sein:
   - Private/Loopback/Link-Local/Multicast/Reserved/Unspezifiziert blockiert → erfasst
     auch `169.254.169.254` (EC2-Metadaten).
   - IPv4-in-IPv6-Mappings (`::ffff:a.b.c.d`, `2002:a.b.c.d::/16`, NAT64-Präfix
     `64:ff9b::/96`) werden vor der Prüfung entpackt, damit die *tatsächliche* interne IPv4
     erkannt wird.

**DNS-Rebinding** — die Auflösung passiert unmittelbar vor dem POST (Worker, zur Sende-Zeit)
und prüft **alle** zurückgekommenen Records. Ein einzelner interner Record blockt den Versand.
Ein TOCTOU zwischen Auflösung und TCP-Connect bleibt; die Egress-Policy des Workers (IP-Filter)
ist die zweite Verteidigungslinie.

**IP-Pinning** — die validierte Ziel-IP wird via `pin_url()` in die URL eingebettet;
der ursprüngliche `Host`-Header wird mitgesendet (für Routing/TLS-SNI), aber der Client
verbindet sich zur geprüften IP-Literal statt erneut aufzulösen.

## Webhook-Signierung

Webhooks werden mit HMAC-SHA256 signiert (`app/modules/webhooks/signing.py`):

- **Header** — `X-Signature: sha256=<hexdigest>`, `X-Timestamp` (Unix-Sekunden),
  `X-Webhook-Event` (Event-Name).
- **Signatur-Input** — `"{timestamp}.{body}"` (kanonisches JSON) — der Timestamp
  geht **mit ein**, was Replay-Schutz bietet: ein abgefangener Body kann nicht mit
  frischem Timestamp erneut eingespielt werden (Stripe-Schema).
- **Verifikation** — konstant-zeitiger HMAC-Vergleich; das per-Webhook-`secret` wird
  nie geloggt/ausgegeben.

## Datei-Scans: ClamAV

Hochgeladene Anhänge werden mit ClamAV gescannt (`app/modules/files/scanner.py`,
Settings `clamav_enabled`/`clamav_host`):

- **Scanner** — `ClamdScanner` verbindet zu `clamd` via INSTREAM (TCP), timeout-aware.
- **Protokoll** — `VirusScanner` abstrahiert den Transport; Tests nutzen Stubs.
- **Verdict** — `clean` Boolean + optionale Signatur bei Fund.
- **Fail-Closed** (Produktion) — ist `clamd` nicht erreichbar oder schlägt der Scan fehl,
  wird die Datei blockiert (Retry im Worker); ohne `clamav_host` ist der Scan aus (Dev).

## Audit

Append-only Hash-Kette (`sha256(prev || canonical)`), serialisiert per Advisory-Lock,
auf DB-Ebene gegen UPDATE/DELETE/TRUNCATE per Trigger gesperrt (Migration 0006).
`audit_writer`-Rolle bekommt nur INSERT/SELECT. Verifizierbar über
`GET /admin/audit/verify`. Kein PII im Log.

**Audited Mutations** (Beispiele, nicht exhaustiv):
- `application_created`, `application_updated`, `status_changed`
- `budget_reserved`, `budget_booked` — Mutation von Budget-Daten
- `protocol_finalized`, `vote_opened`, `vote_closed`
- Alle Rollenzuweisungs-, Delegations-, Konfigurationsänderungen

**Vote-Read-Scoping** — `GET /votes/{id}` ist gescoped auf den Lesekreis des Votes:
nur für Sitzungs-Mitglieder/Teilnehmer oder mit `vote.manage`-Permission. Fremde
Gremien können keine Fremde-Gremium-Votes lesen (→ 403).

## Weitere Header & Defaults

`SecurityHeadersMiddleware` setzt `X-Content-Type-Options: nosniff`,
`Referrer-Policy: no-referrer`, `X-Frame-Options: DENY` und eine restriktive
`Permissions-Policy`. CORS ist bewusst nicht registriert (Cross-Origin aus). Pflicht-
Secrets erzwingen min. 16 Zeichen.

## OAuth2-Scopes (MCP-Agenten)

Agenten verwenden OAuth2 `authorization_code` mit PKCE. Scopes kappen die Rechte auf
die **Schnittmenge** aus RBAC-Permissions und Scope-Definitionen (`app/modules/auth/oauth.py`):

- `read` — application.read, application.export, budget.view, budget.export, audit.read, audit.verify
- `applications:write` — application.create, application.transition, application.manage
- `votes:write` — vote.manage (**nicht** vote.cast — Abstimmen bleibt human)
- `budget:write` — budget.structure, budget.book, account.manage
- `meetings:write` — meeting.manage, protocol.finalize
- `forms:write` — form.configure
- `flows:write` — flow.configure
- `admin:write` — alle admin.* + webhook.manage

Scopes werden **nicht** kaskadiert (kein Scope beinhaltet einen anderen). Admins bleiben an den Scope
gekappt — kein Admin-Bypass über Scopes. `vote.cast` und `mcp.use` sind nicht im Agent-Pool enthalten.
