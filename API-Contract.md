# API Contract

All endpoints live under `/api`. The OpenAPI schema is at `/api/openapi.json`. Swagger UI
is at `/docs`. ReDoc is at `/redoc`.

## Errors — RFC 9457 (problem+json)

Errors arrive as `application/problem+json` with the `ProblemDetail` model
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

- The `type` field is `app://error/{code}`. The `code` value is stable and comes from the
  status. Possible values are `bad_request`, `unauthorized`, `forbidden`, `not_found`,
  `conflict`, `gone`, `payload_too_large`, `unsupported_media_type`, `validation_error`,
  `rate_limited`, `service_unavailable`, and `internal_error`.
- The `errors[]` array lists field errors, for example from form or request validation.
- The `traceId` value comes from the request-context middleware. It also appears in the
  `X-Trace-Id` response header.
- A 500 response never leaks a stack trace.

The `use_problem_json_contract(app)` function rewrites the OpenAPI schema. All 4xx and
5xx responses then point to `application/problem+json` and `ProblemDetail`.

## camelCase

Request and response bodies use camelCase. The code does not use a global alias
generator. Each snake_case field instead gets an explicit `Field(alias="camelCase")`. The
base model in `app/shared/config_schemas.py` sets `populate_by_name=True` and
`extra="forbid"`. The API rejects unknown fields.

## Authentication and Authorization

### Principal (session or OAuth bearer)

- **Session cookie**: `[settings.session_cookie_name]` (HttpOnly, Secure, SameSite=Lax).
  This is the default for browser clients that use OAuth2 OIDC login through Keycloak.
- **OAuth access token**: `Authorization: Bearer apat_…` (Bearer scheme, scoped token).
  MCP and API clients can use this token. The token scope limits the permissions
  (`scope_permissions`, `app/deps.py`).

**Dependencies**:

- `get_current_principal()` → `Principal | None`. It tries the OAuth bearer token first,
  then falls back to the session cookie. Use this dependency for optional authentication.
- `require_principal(*perms)` → `Principal`. It returns 401 without authentication and 403
  without the required permissions (an ALL-of check). Example:
  `Depends(require_principal("application.read", "admin.gremien"))`.
- `require_any_permission(*perms)` → `Principal`. It returns 403 when none of the
  permissions match (an ANY-of check). Use it for shared read access across several admin
  areas.
- `require_group(group)` → `Principal`. It returns 403 when the principal is not a member
  of the Gremium group.

### Applicant (magic link scope)

Anonymous or temporarily authenticated application authors use a magic-link token, a
signed JWT and not the Bearer format. The token arrives as an HttpOnly cookie or directly
in the body or header.

- Scope: `"view"` for read-only access to the applicant's own application, or `"edit"` for
  editing the application.
- `get_current_applicant()` → `Applicant | None`. It loads the applicant from the bearer
  token or the `[settings.applicant_cookie_name]` cookie.
- `require_applicant(scope="view")` → `Applicant`. It returns 401 without a token and 403
  when the scope is not enough.

### Public endpoints

- `POST /applications`: create an application. An anonymous applicant needs an ALTCHA
  check. A logged-in user skips the ALTCHA check.
- `GET /altcha/challenge`: get an ALTCHA challenge for the CAPTCHA check.
- `GET /site-config`: get the public branding and site configuration.

## Pagination

List endpoints use offset-based paging (`app/shared/paging.py`):

```json
GET /api/…?limit=50&offset=0
```

**Query parameters** (`PageParams`):
- `limit` (default: 50, max: 200)
- `offset` (default: 0)

**Response schema** (`Page[T]`):
```json
{
  "items": […],
  "total": 999,
  "limit": 50,
  "offset": 0
}
```

A future update may add cursor paging on a per-module basis.

## Status Conventions

These responses are intentional. They are not errors in the strict sense.

- `POST /auth/magic-link` always answers **202**, even for an unknown address. This
  prevents address enumeration.
- `POST /auth/magic-link/verify` returns **410** for an expired or used token.
- When OIDC is active but not configured, `/auth/login` and `/auth/callback` return
  **404** instead of a 5xx status.
- A rate limit returns **429** with a `Retry-After` header. A body-size cap returns
  **413**.

## Rate Limiting and Payloads

- **Default write rate limit** (`DefaultWriteRateLimitMiddleware`): a generous limit
  applies to all write endpoints (POST, PATCH, DELETE). A stricter, endpoint-specific
  limit can override it.
- **Module-specific rate limits**: for example `rate_limit_magic_link`,
  `rate_limit_applications`, and `rate_limit_magic_link_verify`
  (`app/shared/antiabuse.py`).
- **Payload caps**: `enforce_application_payload_limit` and `enforce_auth_payload_limit`
  check the `Content-Length` header and cap the read size. Body validation also runs
  after parsing.

> The contract test (Schemathesis) allows these 4xx responses on purpose. It excludes the
> `unsupported_method` and `positive_data_acceptance` checks, because a schema-valid
> request is not always semantically valid. See [Testing and CI](Testing-CI).

## Bearer Token Format

**Principal token** (OAuth access token): `apat_…`. This prefix marks the token type. The
client sends the token as a plain string in the `Authorization: Bearer` header.

**Applicant token** (magic link): a signed JWT (HMAC-SHA256, `session_secret`). It arrives
as `Authorization: Bearer` or as the `[applicant_cookie_name]` cookie. It no longer
arrives as a query parameter (`?t=…`), because a query token can leak through the referer
header, the browser history, or logs (security.md §1).

## OpenAPI and Documentation

- **OpenAPI schema**: `/api/openapi.json` (via `fastapi.openapi_schema`).
- **Swagger UI**: `/docs`.
- **ReDoc**: `/redoc`.
- All error statuses are documented consistently as `ProblemDetail` responses. The
  `use_problem_json_contract` hook rewrites 4xx and 5xx responses to
  `application/problem+json`.
