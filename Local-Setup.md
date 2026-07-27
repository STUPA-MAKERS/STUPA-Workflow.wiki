# Local Setup

## Start the Stack

Prerequisite: Docker and Docker Compose v2.

```bash
git clone https://github.com/frederikbeimgraben/antragsplattform.git
cd antragsplattform/deploy
cp .env.example .env        # fill in values, see Configuration
docker compose config -q    # validate the topology (optional)
docker compose up -d --build
```

Migrations run automatically. The one-shot service `migrate` runs `alembic upgrade head` and then
exits. The services `api` and `worker` start only after `migrate` finishes successfully, through
`depends_on: service_completed_successfully`. No step needs a manual migration.

After that:

- SPA — <http://127.0.0.1:8080/>, the only port reachable from the internet
- Liveness — `/healthz` (web), `/api/health` (api)
- OpenAPI — `/api/openapi.json`. The Swagger UI is at `/docs`.

> On the first start, ClamAV downloads signatures for several minutes. The long `start_period` is
> intentional, not a hang.

### Smoke Test

```bash
scripts/smoke.sh        # start and wait until all services are healthy
scripts/smoke.sh down   # remove the stack, including volumes
```

## Backend Without Compose

For fast backend iteration, a local Postgres is enough.

```bash
cd backend
pip install -e '.[dev]'

export DATABASE_URL=postgresql+asyncpg://app:pw@localhost/antrag
export SESSION_SECRET=<at least 16 characters>
export MAGIC_LINK_SECRET=<at least 16 characters>

alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Without their env values, OIDC, SMTP, and Altcha stay disabled. The app still starts.

## Frontend Without Backend

```bash
cd frontend
npm ci
npm start            # http://localhost:4200
```

You can turn on the mock interceptor (`USE_MOCK_API`, default `false`) for in-memory responses.
This lets the SPA run without an API. By default, the SPA calls the real backend at `/api`.

## Tests

See [Testing & CI](Testing-CI) for the full list of gates. Short version:

```bash
# Backend
cd backend && ruff check . && basedpyright && pytest

# Frontend
cd frontend && npm run lint && npm run typecheck && npm test
```
