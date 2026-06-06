# Testing & CI

## TDD

Verbindlicher Workflow (siehe `CONTRIBUTING.md`): Red → Green → Refactor. Test zuerst,
muss erst fehlschlagen, dann minimaler Code bis grün, dann aufräumen. Kein `skip`/`xfail`
ohne verlinkten Grund. Nie direkt auf `main`.

## Lokal testen

Backend (`backend/`):

```bash
pip install -e '.[dev]'
ruff check .                              # Lint
basedpyright                              # Typen, 0 Fehler
pytest                                    # Unit-Suite (kein Docker)
pytest --cov --cov-report=term-missing    # mit Coverage (Gate 85 %)
pytest -m integration                     # testcontainers (Docker nötig)
```

Gate für kritische Module (100 % Branch):

```bash
pytest --cov --cov-report=xml
python -m scripts.coverage_critical coverage.xml pyproject.toml
```

Frontend (`frontend/`):

```bash
npm ci
npm run lint
npx tsc --noEmit
npm test -- --coverage     # Gate 80 %
```

## Coverage-Gates

- **Backend gesamt ≥ 85 %** (Lines + Branches) — `[tool.coverage.report] fail_under`,
  bricht bereits im `be-unit`-Job.
- **Frontend gesamt ≥ 80 %** — `jest.config` (statements 80, branches 70, functions 75,
  lines 80).
- **100 % Branch** für kritische Module — `auth`, `voting`, `flow`, `budget`,
  `webhooks`, `audit`. Eigenes Gate via `scripts/coverage_critical.py`; greift
  automatisch, sobald ein Modulpfad existiert (`webhooks` daher noch inaktiv).

## CI-Pipeline (`.github/workflows/ci.yml`)

Schnelle Stages zuerst, ein rotes PR blockiert (Branch-Protection). Jobs:

| Job | Was |
|---|---|
| `detect` | erkennt, ob `frontend/package.json` existiert (gated FE-Jobs) |
| `be-lint` | `ruff check` |
| `be-typecheck` | `basedpyright` |
| `be-unit` | `pytest --cov` (Gate 85 %), lädt `coverage.xml` als Artefakt |
| `be-integration` | `pytest -m integration` (testcontainers PG/Redis) |
| `be-contract` | Schemathesis gegen laufende App + echte Postgres + Migrationen |
| `fe-unit` | ESLint, `tsc --noEmit`, Jest+Coverage, `npm run build` |
| `e2e` | Playwright gegen ephemeren Compose-Stack — **opt-in** (s. u.) |
| `coverage-gate` | kritische Module 100 % Branch (`coverage_critical.py`) |
| `image-build-smoke` | Backend-Image bauen, Container-Smoke gegen `/api/health` |
| `pytex` | ruff + basedpyright + pytest für `pytex/` |
| `compose` | `docker compose config -q` validiert die Topologie |

### Contract-Test

Schemathesis läuft `--checks all`, aber mit zwei bewussten Ausnahmen:
`unsupported_method` (gehört in den Error-Contract-Handler, nicht hierher) und
`positive_data_acceptance` (schema-valide ≠ semantisch gültig — ein wohlgeformter, aber
ungültiger Magic-Link-Token liefert korrekt 410, ein zufälliger OIDC-`code` 400/404).

### E2E

Der `e2e`-Job ist standardmäßig opt-in und erscheint sonst als *skipped*, weil es noch
keine echten Specs und keinen Dev-Keycloak/MailHog gibt (Roadmap, T-04). Aktivieren:
per `workflow_dispatch`, PR-Label `run-e2e` oder Repo-Variable `RUN_E2E=true`.

## Pre-Commit

```bash
pip install pre-commit && pre-commit install
```

Läuft `ruff` (Lint + Format) und `basedpyright` vor jedem Commit.

## Branch-Protection (`main`)

Pflicht-Checks: `be-lint`, `be-typecheck`, `be-unit`, `be-integration`, `be-contract`,
`coverage-gate`, `image-build-smoke`, `pytex`, `compose` (plus `fe-unit`/`e2e`, sobald
relevant). Review erforderlich, kein Force-Push, kein Bypass — auch für Admins.
