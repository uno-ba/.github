# Security policy

This applies to every repository in the uno-ba organization.

## Reporting a vulnerability

**Do not report it in an issue, pull request or commit message.** Tell the security office directly and
privately (team `@uno-ba/security-office`). Include what is affected, how to reproduce it, and the impact you
expect.

## Never commit secrets

Credentials, keys and tokens come from the vault. If one reaches a repository, treat it as leaked: report it
as above and rotate it, even after the commit is removed.
