# Working with Git

Applies to every repository in the [uno-ba](https://github.com/uno-ba) organization.

One rule above all: **`main` is always releasable, and every change reaches it through a short-lived
branch and a pull request.** No long-lived `develop`, `release` or per-person branches.

## Setup (once per clone)

```sh
git config core.hooksPath .githooks   # local checks: no direct push to main, commit message format
npm ci                                # docs site dependencies
git config pull.rebase true           # pull rebases instead of making merge commits
```

## Daily flow

```sh
git switch main && git pull                  # start from the latest main
git switch -c feat/permits-applications      # one branch per change
# ... commit ...
git fetch origin && git rebase origin/main   # stay current; repeat at least daily
git push                                     # first push sets upstream automatically
# open a pull request → review → "Squash and merge" → the branch is deleted
git switch main && git pull --prune
git branch -D feat/permits-applications      # capital -D: see below
```

> **Why `-D`:** a squash merge puts *one new commit* on `main`, so Git does not see your branch's commits
> as merged and `git branch -d` refuses. Once the PR shows *Merged*, `-D` is safe. Check first if unsure:
> `git diff main feat/permits-applications` prints nothing when everything landed.

- **Keep branches small and short:** merged within 1–3 days. A big feature lands as several PRs; unfinished
  work is hidden behind a feature flag, not kept on a branch.
- **Rebase, never merge `main` into your branch.** If a rebase gets messy, `git rebase --abort` and ask.
- **Never rewrite `main`.** Force-pushing your *own* branch after a rebase is fine:
  `git push --force-with-lease`.

## Branch names

`<type>/<short-description>`, lower case, words joined by `-`:

| Type | For | Example |
|---|---|---|
| `feat/` | New behaviour | `feat/permits-applications` |
| `fix/` | Bug fix | `fix/fee-rounding` |
| `docs/` | Documentation only | `docs/gate-a-criteria` |
| `refactor/` | Code change with no behaviour change | `refactor/kernel-audit-api` |
| `chore/` | Tooling, dependencies, CI | `chore/ci-docs-build` |
| `hotfix/` | Urgent production fix | `hotfix/login-timeout` |

Add the issue or requirement ID when there is one: `feat/PRM-APP-001-submit-application`.

## Commit messages and PR titles

[Conventional Commits](https://www.conventionalcommits.org/): `type(scope): summary`

```text
feat(permits): submit an application
fix(payments): round fees half-up
docs(architecture): add ADR 0006 message broker
```

Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
Scope = cell, module or docs area. Pull requests are **squash-merged**, so the **PR title becomes the commit
on `main`** and must follow this format too (CI checks it).

## Releases

Releases are tags on `main`: `vMAJOR.MINOR.PATCH`. A fix for a released version that `main` cannot ship yet
goes on a `release/vX.Y` branch cut from the tag, and the fix is merged to `main` first, then cherry-picked.

## What protects `main`

| Protection | Where |
|---|---|
| Pull request required, linear history, no force push, no deletion | Organization ruleset `protect-default-branch`, on every repository |
| Squash merge only, branches deleted after merge | Repository settings |
| No direct push to `main`, commit message format | `.githooks/` (local) |
| PR title format (and each repository's own build) | GitHub Actions |
