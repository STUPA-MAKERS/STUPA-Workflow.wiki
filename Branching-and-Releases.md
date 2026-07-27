# Branching & Releases

This project uses a deliberately light branch model: **trunk-based** development with a protected
`main` branch and **tag-based releases**. There is no long-lived `develop` branch and no GitFlow.
The overhead does not pay off for a single-VM `docker compose` deployment.

## Branches

| Branch | Purpose | Rules |
|---|---|---|
| `main` | always green, always deployable | **protected**: PR plus green CI plus 1 review, no direct push, linear history |
| `feat/*` | new feature | short-lived, branches from `main`, squash merge, delete after merge |
| `fix/*` | bug fix | same as `feat/*` |
| `chore/*`, `docs/*` | maintenance, docs, CI | same as `feat/*` |
| `hotfix/*` | urgent production fix | branches from the current release **tag**, PR to `main`, then a patch tag |

Working branches are **short-lived**, lasting days and not weeks. The team rebases or merges them
onto `main` often, so conflicts stay small.

## Releases (SemVer Tags)

Production runs on a **tag**, not on the `main` HEAD. Versions follow [SemVer](https://semver.org/):
`vMAJOR.MINOR.PATCH`.

- **MAJOR** — incompatible breaks in the API or the data model.
- **MINOR** — a new, backward-compatible feature.
- **PATCH** — backward-compatible bug fixes or hotfixes.

Sequence:

```
feat/x ──PR──▶ main ──tag v1.2.0──▶ CI builds images, tags them, deploys
                 ▲
hotfix/y ──PR────┘   (from v1.2.0)  ──tag v1.2.1──▶ Deploy
```

1. Changes land on `main` through a PR, with green CI and a review.
2. A release is an annotated tag on `main`: `git tag -a v1.2.0 -m "…" && git push --tags`.
3. CI builds the container images, tags them with the release tag, and deploys that state.
4. **Rollback** means CI redeploys the previous tag. The images carry immutable tags.

This makes the production commit reproducible at any time.

## Hotfixes

1. Run `git switch -c hotfix/<kurz> v1.2.0`, from the current release tag.
2. Fix the issue, add a test, and open a PR to `main`.
3. Tag a new patch release `v1.2.1` on `main`, then deploy it.

(When `main` stays close to the release, which is the normal case with short-lived branches, the
hotfix can also start directly from `main`. The tag-based approach is a safeguard for when `main`
has already moved ahead of the release.)

## Database Migrations

Migrations are part of the release. They must stay **rollback-capable**.

- Prefer **additive, backward-compatible** changes. Add a column or table first, and read and
  write both the old and new forms. Remove the old form only in a later release. This way, an app
  rollback never fails against an already-migrated schema.
- Every migration has a `downgrade()`.
- Alembic revision IDs stay **at or under 32 characters**. The `alembic_version` column is
  `varchar(32)`, and a longer ID breaks only at deploy time.
- The `migrate` one-shot service runs `alembic upgrade head` before `api` and `worker` start. See
  [Deployment](Deployment).

## Recommended Branch Protection for `main`

- **Require a pull request before merging** — 1 approval.
- **Require status checks to pass** — The CI gate runs `ruff`, `basedpyright`, and `pytest`,
  including the critical coverage gate, plus `ng build`, `eslint`, and `jest`.
- **Require linear history**, using squash or rebase merges.
- **Require branches to be up to date before merging.**
- **Do not allow bypassing**, including for admins. Document every exception on purpose.

Secrets belong only in `deploy/.env`, which `.gitignore` blocks from commits. Never commit a
secret to a branch.
