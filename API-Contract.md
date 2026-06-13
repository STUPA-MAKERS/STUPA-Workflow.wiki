# API Contract

Alle Endpunkte hängen unter `/api`. OpenAPI-Schema: `/api/openapi.json`, Swagger-UI
`/docs`, ReDoc `/redoc`.

## Fehler — RFC 9457 (problem+json)

Fehler kommen als `application/problem+json` mit dem Modell `ProblemDetail`
(`app/shared/errors.py`):

```json
{
  "type": "app://error/validation_error",
  "title": "Unprocessable Entity",
  "status": 422,
  "code": "validation_error",
  "detail": "…",
  "errors": [{ "field": "applicantEmail", "msg": "invalid email" }],
  "traceId": "…"
}
```

- `type` ist `app://error/{code}`, `code` ist stabil und aus dem Status abgeleitet:
  `bad_request`, `unauthorized`, `forbidden`, `not_found`, `conflict`, `gone`,
  `payload_too_large`, `unsupported_media_type`, `validation_error`, `rate_limited`,
  `service_unavailable`, `internal_error`.
- `errors[]` listet Feldfehler (z. B. aus der Formular-/Request-Validierung).
- `traceId` stammt aus der Request-Context-Middleware und steht auch im
  `X-Trace-Id`-Response-Header.
- 500er leaken keinen Stacktrace.

`use_problem_json_contract(app)` schreibt das OpenAPI-Schema so um, dass alle
4xx/5xx-Antworten auf `application/problem+json` + `ProblemDetail` zeigen.

## camelCase

Request- und Response-Bodies sind camelCase. Umgesetzt nicht über einen globalen
Alias-Generator, sondern per Feld: snake_case-Felder mit explizitem
`Field(alias="camelCase")`. Basismodell in `app/shared/config_schemas.py` setzt
`populate_by_name=True` und `extra="forbid"` — unbekannte Felder werden abgelehnt.

## Authentifizierung & Autorisierung

### Principal (Session/OAuth-Bearer)

- **Session-Cookie**: `[settings.session_cookie_name]` (HttpOnly, Secure, SameSite=Lax).
  Standard für Browser-Clients (OAuth2 OIDC-Login, Keycloak).
- **OAuth-Access-Token**: `Authorization: Bearer apat_…` (Bearer-Schema, Scope-Token).
  Nutzbar für MCP/API-Clients; Permissions werden auf den Token-Scope reduziert
  (`scope_permissions`, `app/deps.py`).

**Abhängigkeiten**:

- `get_current_principal()` → `Principal | None` — versucht erst OAuth-Bearer, dann
  Session-Cookie. Nutzen für optionale Auth.
- `require_principal(*perms)` → `Principal` — 401 ohne Auth, 403 ohne Permissions
  (ALL-of-Prüfung). `Depends(require_principal("application.read", "admin.gremien"))`.
- `require_any_permission(*perms)` → `Principal` — 403 wenn KEINE der Permissions
  vorliegt (ANY-of-Prüfung), z. B. für shared Lesezugriffe auf mehrere Admin-Bereiche.
- `require_group(group)` → `Principal` — 403 wenn Principal nicht in der Gremium-Gruppe.

### Applicant (Magic-Link-Scope)

Anonyme oder tempore-authentifizierte Antragsautor:innen via Magic-Link-Token
(signed JWT, nicht-Bearer-Format; landen als HttpOnly-Cookie oder direkt im Body/Header).

- Scope: `"view"` (read-only auf eigenen Antrag) oder `"edit"` (Antragsbearbeitung).
- `get_current_applicant()` → `Applicant | None` — lädt aus Bearer-Token oder
  `[settings.applicant_cookie_name]`-Cookie.
- `require_applicant(scope="view")` → `Applicant` — 401 ohne Token, 403 wenn Scope
  nicht ausreicht.

### Öffentliche Endpunkte

- `POST /applications` — Antrag anlegen (Altcha-Reserve für anonyme Einreichung,
  Altcha-Befreiung für eingeloggte Nutzer:innen).
- `GET /altcha/challenge` — Altcha-Challenge (CAPTCHA-Reserve).
- `GET /site-config` — öffentliche Branding/Site-Config.

## Pagination

Offset-basiertes Paging für List-Endpunkte (`app/shared/paging.py`):

```json
GET /api/…?limit=50&offset=0
```

**Query-Parameter** (`PageParams`):
- `limit` (default: 50, max: 200)
- `offset` (default: 0)

**Response-Schema** (`Page[T]`):
```json
{
  "items": […],
  "total": 999,
  "limit": 50,
  "offset": 0
}
```

Cursor-Paging kann später modulweise ergänzt werden.

## Status-Konventionen

Gewollte Antworten, die kein Fehler im engeren Sinn sind:

- `POST /auth/magic-link` antwortet immer **202**, auch für unbekannte Adressen
  (Anti-Enumeration).
- `POST /auth/magic-link/verify` liefert **410** für abgelaufene/verbrauchte Token.
- Bei aktiver, aber nicht konfigurierter OIDC antworten `/auth/login|callback` mit
  **404** statt 5xx.
- Rate-Limit → **429** mit `Retry-After`-Header. Body-Cap → **413**.

## Rate-Limiting & Payloads

- **Default-Write-Rate-Limit** (`DefaultWriteRateLimitMiddleware`): großzügiges
  Limit auf allen schreibenden Endpunkten (POST/PATCH/DELETE); strengere,
  endpunktspezifische Limits überschreiben es.
- **Modul-spezifische Rate-Limits**: z. B. `rate_limit_magic_link`,
  `rate_limit_applications`, `rate_limit_magic_link_verify` (`app/shared/antiabuse.py`).
- **Payload-Caps**: `enforce_application_payload_limit`, `enforce_auth_payload_limit`
  (Content-Length + gekapptes Lesen). Body-Validierung erfolgt auch nach dem Parsen.

> Diese 4xx sind im Contract-Test (Schemathesis) bewusst erlaubt: die Checks
> `unsupported_method` und `positive_data_acceptance` sind ausgenommen, weil
> schema-valide ≠ semantisch gültig (siehe [Testing & CI](Testing-CI)).

## Bearer-Token-Format

**Principal-Token** (OAuth-Access-Token): `apat_…` (Präfix-Kennzeichnung).
Zeichenreihe in `Authorization: Bearer`-Header.

**Applicant-Token** (Magic-Link): Signierter JWT (HMAC-SHA256, `session_secret`).
Kommt als `Authorization: Bearer` oder als `[applicant_cookie_name]`-Cookie; **nicht**
mehr als Query-Parameter (`?t=…`), da Query-Token über Referer/History/Logs lecken
(security.md §1).

## OpenAPI & Dokumentation

- **OpenAPI-Schema**: `/api/openapi.json` (via `fastapi.openapi_schema`).
- **Swagger-UI**: `/docs`.
- **ReDoc**: `/redoc`.
- Alle Fehler-Status werden einheitlich als `ProblemDetail`-Responses dokumentiert;
  der Hook `use_problem_json_contract` schreibt 4xx/5xx auf `application/problem+json`
  um.
