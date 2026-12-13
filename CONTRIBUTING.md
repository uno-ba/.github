# Working with Git

Applies to every repository in the [uno-ba](https://github.com/uno-ba) organization.

While one developer works on the platform, **changes go straight to `main`** in small commits. `main`
stays green: each repository's quick check runs before the commit, and CI checks everything after the push.
A red CI is fixed by the next commit. A pull request is opened only for a risky change (e.g. a framework
upgrade). When a second developer joins or production starts, the branch-and-pull-request flow returns.

## Setup (once per clone)

```sh
git config core.hooksPath .githooks   # commit message format
git config pull.rebase true           # pull rebases instead of making merge commits
```

## Daily flow

```sh
git pull                    # start from the latest main
# ... change, run the repository's check (platform: cargo xtask check), commit ...
git pull && git push        # rebase onto what another computer pushed, then push
```

- **Two computers:** one module or document at a time on one computer. Unfinished work that has to move
  to the other computer goes to a branch `wip/<topic>` (no pull request), and is rebased onto `main` there.
- **Never rewrite `main`.** No force push to `main`; force-pushing a `wip/` branch is fine.

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/): `type(scope): summary`

```text
feat(permits): submit an application
fix(payments): round fees half-up
docs(architecture): add ADR 0006 message broker
```

Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
Scope = cell, module or docs area. A pull request, when there is one, is squash-merged: its title follows the
same format.

## Releases

Releases are tags on `main`: `vMAJOR.MINOR.PATCH`. A fix for a released version that `main` cannot ship yet
goes on a `release/vX.Y` branch cut from the tag, and the fix is merged to `main` first, then cherry-picked.

## What protects `main`

| Protection | Where |
|---|---|
| Linear history, no force push, no deletion (an admin may push directly) | Organization ruleset `protect-default-branch`, on every repository |
| Commit message format | `.githooks/commit-msg` (local) |
| Each repository's build and tests, after the push | GitHub Actions |
