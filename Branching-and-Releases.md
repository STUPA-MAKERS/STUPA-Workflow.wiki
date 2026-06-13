# Branching & Releases

Bewusst leichtgewichtig: **trunk-basiert** mit geschütztem `main` und **tag-basierter
Auslieferung**. Kein langlebiger `develop`-Branch, kein GitFlow — der Overhead lohnt
sich für ein Single-VM-`docker compose`-Deployment nicht.

## Branches

| Branch | Zweck | Regeln |
|---|---|---|
| `main` | immer grün, immer deploybar | **protected**: PR + grünes CI + 1 Review, kein direkter Push, lineare History |
| `feat/*` | neue Funktion | kurzlebig, ab `main`, Squash-Merge, nach Merge löschen |
| `fix/*` | Bugfix | wie `feat/*` |
| `chore/*`, `docs/*` | Wartung, Doku, CI | wie `feat/*` |
| `hotfix/*` | dringender Prod-Fix | ab dem laufenden Release-**Tag**, PR → `main`, danach Patch-Tag |

Arbeitszweige sind **kurzlebig** (Tage, nicht Wochen) und werden regelmäßig auf `main`
rebased/gemerged, damit Konflikte klein bleiben.

## Releases (SemVer-Tags)

Produktion läuft auf einem **Tag**, nicht auf `main`-HEAD. Versionen nach
[SemVer](https://semver.org/lang/de/): `vMAJOR.MINOR.PATCH`.

- **MAJOR** — inkompatible API-/Datenmodell-Brüche.
- **MINOR** — neue, abwärtskompatible Funktion.
- **PATCH** — abwärtskompatible Bugfixes/Hotfixes.

Ablauf:

```
feat/x ──PR──▶ main ──tag v1.2.0──▶ CI baut Images, taggt sie, deployt
                 ▲
hotfix/y ──PR────┘   (ab v1.2.0)   ──tag v1.2.1──▶ Deploy
```

1. Änderungen landen via PR auf `main` (CI grün, Review).
2. Release = annotiertes Tag auf `main`: `git tag -a v1.2.0 -m "…" && git push --tags`.
3. CI baut die Container-Images, markiert sie mit dem Tag und deployt den Stand.
4. **Rollback** = Re-Deploy des Vorgänger-Tags (die Images sind unveränderlich getaggt).

So ist jederzeit reproduzierbar, welcher Commit produktiv ist.

## Hotfixes

1. `git switch -c hotfix/<kurz> v1.2.0` (ab dem laufenden Release-Tag).
2. Fix + Test, PR → `main`.
3. Neues Patch-Tag `v1.2.1` auf `main`, deployen.

(Solange `main` nah am Release ist — der Normalfall bei kurzlebigen Branches — kann der
Hotfix auch direkt ab `main` entstehen; der Tag-ab-Release-Weg ist die Absicherung,
wenn `main` dem Release schon vorausgeeilt ist.)

## Datenbank-Migrationen

Migrationen sind Teil des Releases und müssen **rollback-fähig** bleiben:

- **Additiv/abwärtskompatibel** bevorzugen: erst Spalte/Tabelle hinzufügen und
  doppelt schreiben/lesen, Altlast erst in einem späteren Release entfernen — so
  scheitert ein App-Rollback nicht an einem bereits migrierten Schema.
- Jede Migration hat ein `downgrade()`.
- Alembic-Revisions-IDs **≤ 32 Zeichen** (`alembic_version` ist `varchar(32)`; längere
  IDs brechen erst beim Deploy).
- Der `migrate`-One-Shot-Service spielt `alembic upgrade head` vor `api`/`worker` ein
  (siehe [Deployment](Deployment)).

## Empfohlene Branch-Protection für `main`

- **Require a pull request before merging** — 1 Approval.
- **Require status checks to pass** — CI-Gate: `ruff` + `basedpyright` + `pytest`
  (inkl. Critical-Coverage-Gate) sowie `ng build` + `eslint` + `jest`.
- **Require linear history** (Squash- oder Rebase-Merge).
- **Require branches to be up to date before merging.**
- **Do not allow bypassing** (auch Admins) — Ausnahmen bewusst und dokumentiert.

Secrets gehören ausschließlich in `deploy/.env` (per `.gitignore` geblockt) — nie in
einen Branch committen.
