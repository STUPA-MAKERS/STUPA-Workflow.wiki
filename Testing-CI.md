# Testing and CI

## TDD

The project follows a mandatory Red-Green-Refactor workflow (see `CONTRIBUTING.md`).
Write the test first. The test must fail before you write any code. Then write the
smallest amount of code that makes the test pass. Then clean up the code. Do not use
`skip` or `xfail` without a linked reason. Never commit directly to `main`.

## Local Testing

Backend (`backend/`):

```bash
pip install -e '.[dev]'
ruff check .                              # Lint
basedpyright                              # Types, 0 errors
pytest                                    # Unit suite (no Docker, 3409 tests)
pytest --cov --cov-report=term-missing    # with coverage (gate 97%)
pytest -m integration                     # testcontainers (needs Docker)
```

Gate for critical modules (100% branch coverage):

```bash
pytest --cov --cov-report=xml
python -m scripts.coverage_critical coverage.xml pyproject.toml
```

Frontend (`frontend/`):

```bash
npm ci
npm run lint                # ESLint
npx tsc --noEmit           # TypeScript check
npm test -- --coverage     # Jest and coverage (gates 98/96/98/99%)
npm run build              # Angular build
npx playwright test        # E2E tests (against the real stack)
```

## Coverage Gates

- **Backend total ≥ 97%** (lines and branches), enforced by
  `[tool.coverage.report] fail_under`. This gate already fails the `be-unit` job.
- **Frontend coverage**, set in `jest.config.js`: statements 98%, branches 96%,
  functions 98%, and lines 99%.
- **100% branch coverage** for critical modules: `auth`, `voting`, `flow`, `budget`,
  `webhooks`, and `audit`. The `scripts/coverage_critical.py` script enforces a separate
  gate. It activates automatically once a module path exists. All six module paths exist
  today, so the gate applies to every one of them.

## Test Strategy

### Backend (3409 unit tests and an integration suite)

- **Unit suite (default)**: `pytest --cov` loads the app and the database URL from
  `.env`. It uses real SQLite or Postgres URLs only to validate settings. It needs no
  testcontainers and no Docker, so it runs anywhere. The marker
  `pytest -m 'not integration and not e2e'` selects it by default, through the `addopts`
  setting in `pyproject.toml`.

- **Integration suite** (`pytest -m integration`): testcontainers start Docker containers
  for Postgres 16 and Redis 7. Fixtures live in `backend/tests/integration/conftest.py`:
  - `_pg_urls`: starts a Postgres container and runs the Alembic migration to `head`.
  - `migrated`: returns `(sync_url, async_url)` for the test engine and the async app.
  - `engine`: a sync SQLAlchemy engine that truncates tables after each test.
  - A Redis container (`redis-7-alpine`), provided by the `redis_url()` fixture.

Both suites are independent. The unit suite runs fast and works everywhere, in the
`be-unit` CI job. The integration suite needs Docker, in the `be-integration` CI job,
which runs after `be-unit`.

### Frontend (Jest and Playwright)

- **Jest** (`npm test --coverage`): unit and component tests (`.spec.ts`), written with
  `@testing-library/angular`. The gate is 98% for statements, 96% for branches, 98% for
  functions, and 99% for lines. Bootstrap and route-wiring files (the composition root)
  are exempt. The build and the E2E suite cover them instead.

- **ESLint** (`npm run lint`): checks code style and TypeScript errors
  (`@angular-eslint/eslint-plugin`).

- **TypeScript check** (`tsc --noEmit`): checks types against `tsconfig.app.json`.

- **Angular build** (`npm run build`): proves the app builds. It catches structural
  errors, such as a template type error or a missing import.

- **Playwright E2E** (`npx playwright test`): runs deterministic journeys against the
  **real compose stack**. It uses no mock, since pull request #101 removed it.
  `scripts/e2e.sh` starts the stack, seeds data, runs Playwright, and tears down the
  stack. Configuration:
  - `workers: 1`, `fullyParallel: false`: serial execution, with a shared seeded
    application type and a shared admin session.
  - `retries: 1` in CI, `0` locally.
  - Locale: `de-DE`, which forces German i18n strings.
  - A screenshot, video, and trace on failure.
  - Timeout: 60 seconds per test, 15 seconds per expect.
  - Browser: Chromium (desktop).

The team tracks open scenarios, such as async voting, the live-vote WebSocket,
protocol-to-PDF, and OIDC, as follow-up issues in `e2e/README.md`. These are not stub
tests.

## CI Pipeline (`.github/workflows/ci.yml`)

Fast stages run first. A failing pull request check blocks the merge, through branch
protection. Jobs:

| Job | What |
|---|---|
| `detect` | checks whether `frontend/package.json` exists (gates the frontend jobs) |
| `be-lint` | `ruff check` |
| `be-typecheck` | `basedpyright` |
| `be-unit` | `pytest --cov --cov-report=xml` (gate 97%), uploads the coverage XML as an artifact |
| `be-integration` | `pytest -m integration` (testcontainers for Postgres and Redis) |
| `be-contract` | Schemathesis against the running app, a real Postgres, and the migrations |
| `fe-unit` | ESLint, `tsc --noEmit`, Jest with coverage (gates 98/96/98/99%), `npm run build` |
| `e2e` | **opt-in**: Playwright against the real compose stack (label, dispatch, or variable) |
| `coverage-gate` | 100% branch coverage for critical modules (`coverage_critical.py`) |
| `image-build-smoke` | on `main` pushes and manual runs only: builds the backend image, then smoke-tests the container against `/api/health` |
| `pytex` | ruff, basedpyright, and pytest for `pytex/` (standalone) |
| `compose` | `docker compose config -q` checks the topology |
| `restore-smoke` | **opt-in**: backup, wipe, restore, verify (label, dispatch, or variable) |
| `real-stack-smoke` | **opt-in**: full stack, core HTTP and WebSocket flows (label, dispatch, or variable) |

A separate weekly workflow, `deps-audit.yml`, runs the `be-deps-audit` job: `pip-audit`
against the resolved dependencies (CVE scan). It runs on a schedule and on every push to
`main`, not as part of this pull-request gate.

### Contract Test

Schemathesis runs with `--checks all`, but the team excludes two checks on purpose:
- `unsupported_method`: this check belongs in the error-contract handler (T-02), not
  here.
- `positive_data_acceptance`: a schema-valid request is not always semantically valid. A
  well-formed but nonexistent magic-link token correctly returns 410. A random OIDC
  `code` correctly returns 400 or 404.

Determinism: `--seed 1337` plus pinned versions (`schemathesis==4.22.3`,
`hypothesis==6.155.7`) keep the run reproducible. The pinned seed prevents
nondeterminism from tool updates.

### E2E

The `e2e` job is opt-in (see Opt-in Jobs below). When it runs, it plays the
deterministic specs. `scripts/e2e.sh` does the following:
- Starts the real compose stack, with a unique `COMPOSE_PROJECT_NAME` and `down -v`
  after an abort.
- Seeds an admin account and an application type as fixture state.
- Runs Playwright with one serial worker.
- Cleans up, with `down` and logs.

The pipeline uploads the Playwright report as an artifact. This proves the suite ran
more than zero tests.

### Opt-in Jobs

`e2e`, `restore-smoke`, and `real-stack-smoke` are expensive, because of the full build,
the compose stack, and the ClamAV load. All three jobs are **opt-in**:
- Manual: go to Actions, then Run workflow (`workflow_dispatch`).
- Per pull request: set the label `run-e2e`, `run-restore-smoke`, or
  `run-real-stack-smoke`.
- Permanent: set the repository variable `RUN_E2E`, `RUN_RESTORE_SMOKE`, or
  `RUN_REAL_STACK_SMOKE` to `true`.

On a normal pull request run, all three jobs show as *skipped*. This is neutral and does
not block the merge.

## Pre-commit

```bash
pip install pre-commit && pre-commit install
```

These hooks run before every commit (`.pre-commit-config.yaml`):
- **ruff** (lint and format, backend): runs `ruff check . --fix` and `ruff-format`.
- **basedpyright** (type check, backend): checks types.
- Standard hooks: `trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, and others.

The hooks apply only to the backend (`files: ^backend/`). The frontend checks, ESLint
and `tsc`, run only in the `fe-unit` job and locally through `npm run lint` or
`npx tsc`.

## Branch Protection (`main`)

Required checks: `be-lint`, `be-typecheck`, `be-unit`, `be-integration`, `be-contract`,
`coverage-gate`, `image-build-smoke`, `pytex`, and `compose`. It also requires `fe-unit`
and `e2e` when the frontend exists. The branch needs a review. It blocks force-push and
blocks bypass, even for admins.
