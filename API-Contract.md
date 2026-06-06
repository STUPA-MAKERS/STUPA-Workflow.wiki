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
  `payload_too_large`, `validation_error`, `rate_limited`, `internal_error`.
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

## Status-Konventionen

Gewollte Antworten, die kein Fehler im engeren Sinn sind:

- `POST /auth/magic-link` antwortet immer **202**, auch für unbekannte Adressen
  (Anti-Enumeration).
- `POST /auth/magic-link/verify` liefert **410** für abgelaufene/verbrauchte Token.
- Bei aktiver, aber nicht konfigurierter OIDC antworten `/auth/login|callback` mit
  **404** statt 5xx.
- Rate-Limit → **429** mit `Retry-After`-Header. Body-Cap → **413**.

> Diese 4xx sind im Contract-Test (Schemathesis) bewusst erlaubt: die Checks
> `unsupported_method` und `positive_data_acceptance` sind ausgenommen, weil
> schema-valide ≠ semantisch gültig (siehe [Testing & CI](Testing-CI)).
