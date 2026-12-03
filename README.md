# uno-ba/.github

Defaults shared by every repository in the **uno-ba** organization. GitHub uses a file from here whenever a
repository does not have its own.

| File | What it is |
|---|---|
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How we work with Git: branches, commits, pull requests, releases |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Pull request description |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Task and bug templates |

Templates for new repositories (copy into each new repository; GitHub does not inherit these):

| Path | What it is |
|---|---|
| [`.githooks/`](.githooks/) | Local hooks: no direct push to `main`, Conventional Commit messages |
| [`.github/workflows/pr-title.yml`](.github/workflows/pr-title.yml) | CI check that the PR title follows Conventional Commits |
| `.editorconfig`, `.gitattributes` | Editor and line-ending defaults |

This repository is **public** so GitHub can apply the defaults to private repositories. It holds process
documents only: no code, no architecture, no secrets.
