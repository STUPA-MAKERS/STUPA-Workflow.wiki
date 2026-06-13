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
pytest                                    # Unit-Suite (kein Docker, 1474 Tests)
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
npm run lint                # ESLint
npx tsc --noEmit           # TypeScript-Check
npm test -- --coverage     # Jest + Coverage (Gate 80 %)
npm run build              # Angular-Build
npx playwright test        # E2E-Tests (gegen echten Stack)
```

## Coverage-Gates

- **Backend gesamt ≥ 85 %** (Lines + Branches) — `[tool.coverage.report] fail_under`,
  bricht bereits im `be-unit`-Job.
- **Frontend gesamt ≥ 80 %** — `jest.config.js` (statements 80, branches 70, functions 75,
  lines 80).
- **100 % Branch** für kritische Module — `auth`, `voting`, `flow`, `budget`,
  `webhooks`, `audit`. Eigenes Gate via `scripts/coverage_critical.py`; greift
  automatisch, sobald ein Modulpfad existiert (`webhooks` daher noch inaktiv).

## Test-Strategie

### Backend (1474 Unit-Tests + Integration-Suite)

- **Unit-Suite (Default)**: `pytest --cov` lädt die App + Datenbank-URL aus `.env`, nutzt aber echte Sqlite/Postgres-URLs nur zur Settings-Validierung. Keine testcontainers, keine Docker — läuft überall. Markiert mit `pytest -m 'not integration and not e2e'` (Standardverhalten via `pyproject.toml` `addopts`).

- **Integration-Suite** (`pytest -m integration`): testcontainers starten Docker-Container (Postgres-16, Redis-7). Fixtures in `backend/tests/integration/conftest.py`:
  - `_pg_urls`: Postgres-Container + Alembic-Migration auf `head` 
  - `migrated`: liefert `(sync_url, async_url)` für Test-Engine + async-App
  - `engine`: Sync-SQLAlchemy-Engine mit Truncate-Cleanup pro Test
  - Redis-Container (redis-7-alpine) via `redis_url()` Fixture

Beide Suiten sind unabhängig: Unit läuft schnell & überall (CI `be-unit`-Job), Integration braucht Docker (CI `be-integration`-Job, nach `be-unit`).

### Frontend (Jest + Playwright)

- **Jest** (`npm test --coverage`): Unit- + Komponenten-Tests (`.spec.ts`), angelegt mit `@testing-library/angular`. Gate 80 % (statements/lines), 70 % (branches), 75 % (functions). Bootstrap-/Routen-Wiring-Dateien (Composition Root) ausgenommen — über Build + E2E abgedeckt.

- **ESLint** (`npm run lint`): Code-Stil + TS-Errors (`@angular-eslint/eslint-plugin`).

- **TypeScript-Check** (`tsc --noEmit`): Typprüfung (tsconfig.app.json).

- **Angular-Build** (`npm run build`): Proof-of-Build; würde strukturelle Fehler (Template-Typ, fehlende Importe) fangen.

- **Playwright E2E** (`npx playwright test`): Deterministische Journeys gegen den **echten Compose-Stack** (kein Mock, seit #101 AUS). `scripts/e2e.sh` fährt den Stack hoch, seedet, läuft Playwright, räumt ab. Config:
  - `workers: 1`, `fullyParallel: false` (serielle Ausführung, shared seeded application-type + admin session)
  - `retries: 1` in CI, `0` lokal
  - Locale: de-DE (erzwingt deutsche i18n-Strings)
  - Screenshot/Video/Trace bei Fehler
  - Timeout: 60s pro Test, 15s pro Expect
  - Browser: Chromium (Desktop)

Offene Szenarien (async Voting, Live-Vote-WS, Protokoll→PDF, OIDC) sind als Follow-up-Issues in `e2e/README.md` ausgelagert — NICHT als Stubs.

## CI-Pipeline (`.github/workflows/ci.yml`)

Schnelle Stages zuerst, ein rotes PR blockiert (Branch-Protection). Jobs:

| Job | Was |
|---|---|
| `detect` | erkennt, ob `frontend/package.json` existiert (gated FE-Jobs) |
| `be-lint` | `ruff check` |
| `be-typecheck` | `basedpyright` |
| `be-unit` | `pytest --cov --cov-report=xml` (Gate 85 %), Coverage-XML als Artefakt |
| `be-integration` | `pytest -m integration` (testcontainers PG/Redis) |
| `be-contract` | Schemathesis gegen laufende App + echte Postgres + Migrationen |
| `be-deps-audit` | `pip-audit` gegen aufgelöste Dependencies (CVE-Scan) |
| `fe-unit` | ESLint, `tsc --noEmit`, Jest+Coverage (Gate 80 %), `npm run build` |
| `e2e` | Playwright gegen echten Compose-Stack |
| `coverage-gate` | kritische Module 100 % Branch (`coverage_critical.py`) |
| `image-build-smoke` | Backend-Image bauen, Container-Smoke gegen `/api/health` |
| `pytex` | ruff + basedpyright + pytest für `pytex/` (Standalone) |
| `compose` | `docker compose config -q` validiert die Topologie |
| `restore-smoke` | **opt-in**: Backup→Wipe→Restore→Verify (Label, Dispatch, Var) |
| `real-stack-smoke` | **opt-in**: voller Stack + HTTP/WS-Kernflüsse (Label, Dispatch, Var) |

### Contract-Test

Schemathesis läuft `--checks all`, aber mit zwei bewussten Ausnahmen:
- `unsupported_method`: gehört in den Error-Contract-Handler (T-02), nicht hierher
- `positive_data_acceptance`: schema-valide ≠ semantisch gültig — ein wohlgeformter, aber nicht existierender Magic-Link-Token liefert korrekt 410, ein zufälliger OIDC-`code` 400/404.

Determinismus: `--seed 1337` + pinned Versionen (`schemathesis==4.21.1`, `hypothesis==6.155.2`) garantieren, dass der Lauf reproduzierbar bleibt (Seed-Pin verhindert Nichtdeterminismus durch Tool-Updates).

### E2E

Der `e2e`-Job läuft auf jeden PR gegen die deterministischen Specs. `scripts/e2e.sh`:
- Startet echten Compose-Stack (COMPOSE_PROJECT_NAME eindeutig, `down -v` nach Abbruch)
- Seedet Admin + Antragstyp (Fixture-State)
- Läuft Playwright (serielle Worker=1)
- Räumt auf (Down + Logs)

Playwright-Report wird als Artefakt hochgeladen (Beweis >0 Tests).

### Opt-In Jobs

`restore-smoke` + `real-stack-smoke` sind teuer (voller Build, ClamAV-Load) und daher **opt-in**:
- Manuell: Actions → Run workflow (workflow_dispatch)
- Pro PR: Label `run-restore-smoke` / `run-real-stack-smoke` setzen
- Dauerhaft: Repo-Variable `RUN_RESTORE_SMOKE` / `RUN_REAL_STACK_SMOKE` = `true`

Standardlauf (PR): beide erscheinen als *skipped* (neutral), blockieren nicht.

## Pre-Commit

```bash
pip install pre-commit && pre-commit install
```

Läuft vor jedem Commit (`.pre-commit-config.yaml`):
- **ruff** (Lint + Format, Backend): `ruff check . --fix` + `ruff-format`
- **basedpyright** (TypeCheck, Backend): Typen checken
- Standard-Hooks: trailing-whitespace, end-of-file-fixer, check-yaml, etc.

Die Hooks sind Backend-only (`files: ^backend/`). Frontend (ESLint/tsc) läuft nur im `fe-unit`-Job + lokal via `npm run lint` / `npx tsc`.

## Branch-Protection (`main`)

Pflicht-Checks: `be-lint`, `be-typecheck`, `be-unit`, `be-integration`, `be-contract`,
`be-deps-audit`, `coverage-gate`, `image-build-smoke`, `pytex`, `compose`, plus `fe-unit`
und `e2e` (wenn Frontend existiert). Review erforderlich, kein Force-Push, kein Bypass — auch für Admins.
