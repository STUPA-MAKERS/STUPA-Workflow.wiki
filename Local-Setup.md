# Local Setup

## Stack hochfahren

Voraussetzung: Docker + Docker Compose v2.

```bash
git clone https://github.com/frederikbeimgraben/antragsplattform.git
cd antragsplattform/deploy
cp .env.example .env        # Werte einsetzen — siehe Configuration
docker compose config -q    # Topologie validieren (optional)
docker compose up -d --build
```

Migrationen laufen automatisch: der One-Shot-Service `migrate` spielt `alembic upgrade
head` ein und beendet sich; `api` und `worker` starten erst, wenn er erfolgreich durch
ist (`depends_on: service_completed_successfully`). Kein manueller Migrationsschritt.

Danach:

- SPA — <http://127.0.0.1:8080/> (einziger Host-Port)
- Liveness — `/healthz` (web), `/api/health` (api)
- OpenAPI — `/api/openapi.json`, Swagger-UI unter `/docs`

> Beim ersten Start lädt ClamAV mehrere Minuten lang Signaturen. Das lange
> `start_period` ist Absicht, kein Hänger.

### Smoke-Test

```bash
scripts/smoke.sh        # up + warten bis alle Services healthy
scripts/smoke.sh down   # Stack inkl. Volumes abräumen
```

## Backend ohne Compose

Für schnelle Iteration am Backend reicht eine lokale Postgres:

```bash
cd backend
pip install -e '.[dev]'

export DATABASE_URL=postgresql+asyncpg://app:pw@localhost/antrag
export SESSION_SECRET=<≥16 Zeichen>
export MAGIC_LINK_SECRET=<≥16 Zeichen>

alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

OIDC, SMTP und Altcha bleiben ohne ihre Env-Werte abgeschaltet — die App startet
trotzdem.

## Frontend ohne Backend

```bash
cd frontend
npm ci
npm start            # http://localhost:4200
```

Der Mock-Interceptor (`USE_MOCK_API`, Default `false`) kann für In-Memory-Antworten
aktiviert werden, die SPA läuft also auch ohne API. Für echte Aufrufe (Default): die
SPA spricht das echte Backend unter `/api` an.

## Tests

Siehe [Testing & CI](Testing-CI) für die volle Gate-Liste. Kurz:

```bash
# Backend
cd backend && ruff check . && basedpyright && pytest

# Frontend
cd frontend && npm run lint && npm run typecheck && npm test
```
