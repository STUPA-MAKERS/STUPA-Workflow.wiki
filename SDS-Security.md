> **Spezifikation** · Stand 2026-06-07 (inkl. Change Requests 2026-06). Quelle: Planungs-Repo.
> Nav: [SRS](SRS) · [SDS-Overview](SDS-Overview) · [SDS-Data-Model](SDS-Data-Model) · [SDS-API](SDS-API) · [SDS-Flows](SDS-Flows) · [SDS-Security](SDS-Security) · [SDS-Deployment](SDS-Deployment) · [SDS-Testing](SDS-Testing) · [Architecture](Architecture)

# SDS — Security-Design

Konkretisiert [Architecture](Architecture) §9/§9a (Threat-Model). „So sicher wie möglich"
= Defense-in-Depth + Least-Privilege. Secrets nur in `.env`/Secret-Store.

## 1. Magic-Link (Antragsteller)

- **Token**: 32 Byte CSPRNG (`secrets.token_urlsafe(32)`), nur im Mail-Link im
  Klartext. DB speichert **nur** `sha256(token)` (`magic_link.token_hash bytea`).
- **Scope**: an genau eine `application_id` + `edit|view` gebunden. Verify gibt
  Applicant-Session nur für diese App.
- **Expiry**: `edit` Default 7 Tage (konfigurierbar), sensible Einmal-Aktionen
  15 min + `single_use` (nach `used_at` ungültig → 410).
- **Verify**: konstantzeitiger Hash-Vergleich; Ablauf/used prüfen; bei
  Statuswechsel zu read-only (`state.editAllowed=false`) wird Edit-Scope wirkungslos.
- **Rotation**: neuer Link invalidiert alte für dieselbe Scope/App (optional).
- **Anti-Enumeration**: `POST /auth/magic-link` antwortet immer 202 (keine
  Auskunft, ob Mail existiert); Versand nur wenn Antrag/Mail passt.
- **Kein Token in Logs/Referrer**: Token nur im Body/Query beim Verify, sofort
  gegen Session getauscht; `Referrer-Policy: no-referrer`.

## 2. OIDC / Keycloak (Mitglieder/Admin)

- **Flow**: Authorization Code + **PKCE**, Confidential Client (Secret in `.env`).
- **Externe Keycloak-Instanz**; App registriert eigenen Realm-Client + neue
  App-Gruppen. Redirect-URIs = **öffentliche HTTPS-Domain** (vom NPM), nicht
  interne Ports.
- **Token-Handling**: id/access-Token serverseitig getauscht; an Browser nur
  **HttpOnly+Secure+SameSite=Lax** Session-Cookie (Server-Session, kein JWT im JS).
  Refresh serverseitig. Logout beendet Session + optional Keycloak-Logout.
- **Autorisierung**: app-seitiges RBAC ist Wahrheit (role_assignment), Keycloak
  liefert Identität; optionales `group_mapping` als Komfort. Jede Route prüft
  Permission **serverseitig** (`require_principal`), nie nur FE.
- **MFA**: in Keycloak konfigurierbar (Q6 offen) — App-agnostisch.

## 3. Reverse-Proxy / X-Forwarded (Edge = externer NPM)

- App nur **plain HTTP** intern; App-Port **nicht** öffentlich binden (nur
  Proxy-Netz, [SDS-Deployment](SDS-Deployment)).
- uvicorn `--proxy-headers --forwarded-allow-ips=<NPM-IP/Netz>` (nicht `*`);
  interner `web`-nginx `set_real_ip_from <proxy-netz>; real_ip_header
  X-Forwarded-For;`. Header von anderen Quellen verworfen.
- Echtes Schema aus `X-Forwarded-Proto` → korrekte absolute URLs (Magic-Link,
  OIDC-Redirect), Cookie-`Secure`. **HSTS** setzt der NPM.

## 4. Audit-Log (Hash-Kette)

- `audit_entry` append-only (kein UPDATE/DELETE; DB-Grant entzieht U/D dem
  App-User → nur INSERT/SELECT).
- **Hash-Kette**: `hash = sha256(prev_hash || canonical_json(entry_ohne_hash))`.
  `prev_hash` = Hash des Vorgängers (genidx). `verify_chain()` prüft Lückenfreiheit
  → Manipulation erkennbar.
- Erfasst: Login, Statuswechsel, Stimme, Config-Änderung (Form/Flow/Rollen),
  Export, PII-Zugriff/-Löschung, Webhook-Config.
- Enthält **keine** sensiblen Rohwerte (PII referenziert per id, nicht im Klartext).

## 5. Webhooks (SSRF + Integrität)

- **SSRF-Guard**: vor jedem Dispatch DNS auflösen + Ziel-IP prüfen; **block**
  private/loopback/link-local/metadata-Ranges (10/8, 172.16/12, 192.168/16,
  127/8, 169.254/16, `::1`, fc00::/7). Optional zusätzlich **Allowlist** von
  Hosts (`webhook`-Config). Keine Redirects folgen.
- **Integrität**: `X-Signature: sha256=HMAC(secret, body)` + `X-Timestamp`
  (Replay-Fenster). Secret pro Webhook (`bytea`, in DB verschlüsselt/`.env`-Key).
- **Egress**: Worker-Container darf nur nötige Ziele erreichen (Netzwerk-Policy).
- Retry mit Backoff, Dead-Letter (`webhook_delivery.status=dead`).

## 6. Uploads (files)

- Limit 10 MB (DB-CHECK + API 413). **MIME-Sniffing** (libmagic) statt nur
  Endung; Typ-Allowlist (PDF/Bild/Office).
- **ClamAV-Scan Pflicht**: Upload landet in MinIO `scanned=false`, Worker scannt,
  setzt `scanned=true`/`scan_result`. Download/Anzeige erst nach `scanned=true`
  (Quarantäne bis dahin). Befund → Datei gelöscht + Audit + Hinweis.
- Zugriff nur über **kurzlebige signierte MinIO-URLs**, autorisiert (applicant-
  scope/principal). Kein direkter Bucket-Zugriff.
- Keine Ausführung; `Content-Disposition: attachment`, `X-Content-Type-Options:
  nosniff`.

## 7. Altcha (Captcha)

- Self-host Altcha-Verifier; **Proof-of-Work**-Challenge bei `POST /auth/magic-link`
  und `POST /applications`.
- FE holt Challenge, löst PoW, sendet Solution; Server verifiziert (HMAC, Ablauf,
  Einmal-Nutzung der Challenge) **vor** jeder weiteren Verarbeitung.
- DSGVO-freundlich (kein Drittanbieter, kein Tracking).

## 8. Rate-Limiting

- Redis-basiert (sliding window). Limits s. [SDS-API](SDS-API) §7. Schlüssel: IP (hinter
  korrektem X-Forwarded-For), Mail, applicant, principal.
- 429 + `Retry-After`. Strengere Limits auf öffentlichen/anonymen Endpunkten.

## 9. Datenschutz / PII

- **PII getrennt** (`applicant` + `is_pii`-Felder). Löschung/Anonymisierung **auf
  Anfrage** (kein Auto-Job; `retention_policy` default aus). Beschlussdoku bleibt.
- **Datenauskunft**: Export aller PII zu einer Person/Mail (Self-Service via
  Admin). Audit über Zugriff.
- EU-Hosting (Q3 offen), Verschlüsselung at-rest (DB-Volume/Backup), TLS in
  transit (NPM).

## 10. Querschnitt-Header & Hardening

- **CSP** (strikt, nonce-basiert), `X-Content-Type-Options: nosniff`,
  `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY`/`frame-ancestors 'none'`,
  `Permissions-Policy` minimal. Gesetzt am `web`-nginx und/oder App.
- **CSRF [CR #83]**: Angular-Default-Double-Submit für cookie-authentifizierte
  schreibende Requests — Cookie `XSRF-TOKEN` (nicht HttpOnly, vom Angular-
  Interceptor gelesen) + Header `X-XSRF-TOKEN`; Backend-Settings
  `csrf_cookie`/`csrf_header`. SameSite=Lax als Basis. Bearer-/Magic-Link-Writes
  ohne Cookie sind exempt.
- **Least-Privilege DB**: getrennte DB-User je Service-Rolle; Audit-User ohne
  U/D. Migrations-User getrennt vom Runtime-User.
- **Secrets**: `.env`/Secret-Store; nie im Repo/Logs; rotierbar. Image-Pinning,
  Dependency-Scan in CI.
- **pytex**: trusted nur für **selbst erzeugte** Markdown (App-Worker). User-
  hochgeladenes geht nie als trusted in pytex.

## 11. Threat-Model-Mapping (STRIDE → Maßnahme)

| STRIDE | Maßnahme (§) |
|---|---|
| Spoofing | Magic-Link-Hash/Scope (§1), OIDC+PKCE (§2), Bootstrap email nur verified (§12) |
| Tampering | serverseitige Validierung, Guards serverseitig, HMAC-Webhooks (§5), Audit-Hash (§4) |
| Repudiation | Audit-Kette (§4), Bootstrap/Break-Glass auditiert (§12) |
| Info Disclosure | PII-Trennung (§9), signierte URLs (§6), keine PII in Audit/URL/Log |
| DoS | Altcha (§7), Rate-Limits (§8), Upload-Caps (§6), pytex-Sandbox |
| Elevation | RBAC serverseitig (§2), Least-Privilege-DB (§10), Break-Glass aus-per-Default + timing-safe + Rate-Limit (§12) |
| Edge/Proxy | X-Forwarded-Trust (§3), App-Port privat ([SDS-Deployment](SDS-Deployment)), SSRF (§5) |

## 12. Admin-Bootstrap & Break-Glass [CR #70 / Memory]

Zwei Wege, einen ersten Admin ohne bestehende Rolle zu setzen — beide auditiert,
beide additiv zur normalen OIDC-RBAC.

- **OIDC-Rollen-Bootstrap** [CR #70]: `.env`-Listen `BOOTSTRAP_ADMIN_SUBJECTS`
  (OIDC-`sub`) + `BOOTSTRAP_ADMIN_EMAILS`. Beim Login eines passenden Principals
  wird die Admin-Rolle gesetzt. **`sub`-Match immer; `email`-Match nur wenn der
  OIDC-Claim `email_verified=true`** (sonst E-Mail-Spoofing-Risiko). Grant →
  Audit. Muss greifen, BEVOR Mock abgeschaltet wird (sonst Aussperrung).
- **Break-Glass-Login** [CR Memory] über **API `POST /api/admin/break-glass`**
  mit `.env`-Secret `ADMIN_BREAK_GLASS_SECRET` (die SPA-Route `/admin` ist reine
  UI — klar getrennt, kein Routen-Konflikt):
  - **Aus per Default**: leeres/fehlendes Secret ⇒ Endpoint deaktiviert (kein
    Default-Backdoor). Secret **< 64 Zeichen ⇒ App verweigert Aktivierung**
    (Start-/Config-Check, sichtbarer Fehler).
  - **timing-safe Vergleich** (`hmac.compare_digest`), kein Branch-Timing-Leak.
  - **Rate-Limit** (Redis, strenger als Standard) + **Audit** jeder Nutzung
    (Erfolg und Fehlversuch), inkl. IP (korrektes X-Forwarded-For, §3).
  - Idealerweise nur **begrenzte Bootstrap-Session** zum Admin-Setzen, kein
    Dauerzugang; nach Setzen normaler OIDC-Flow.
  - Secret nie in Logs/Audit-Rohwert; nur „break_glass_used" + Resultat.
