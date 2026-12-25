# DMedina559 Shared GitHub Automation

Shared reusable GitHub Actions workflows, composite actions, and repository defaults used across the **Bedrock Server Manager (BSM)** ecosystem and related repositories.

## Reusable Workflows

Callers reference these workflows on `@main`:

| Workflow | Purpose |
| --- | --- |
| [`.github/workflows/reusable-sync-contracts.yml`](.github/workflows/reusable-sync-contracts.yml) | Exports the OpenAPI contract from `bedrock-server-manager`, regenerates downstream models/types/docs, runs verification, and opens a PR only when tracked changes remain |
| [`.github/workflows/reusable-python-lint.yml`](.github/workflows/reusable-python-lint.yml) | Standardized Python formatting, linting, and static typing (`black`, `isort`, `flake8`, `mypy`) |
| [`.github/workflows/reusable-auto-labeler.yml`](.github/workflows/reusable-auto-labeler.yml) | Applies labels automatically from Conventional Commit PR titles |

## Composite Actions

| Action | Purpose |
| --- | --- |
| [`actions/get-sync-token`](actions/get-sync-token/action.yml) | Mints a scoped GitHub App installation token (with `CROSS_REPO_TOKEN` fallback) and resolves bot `author` / `committer` git identities |
| [`actions/setup-python-env`](actions/setup-python-env/action.yml) | Sets up Python with dependency caching |
| [`actions/setup-node-env`](actions/setup-node-env/action.yml) | Sets up Node.js with npm caching |

## Dedicated Bot Identity for Automated PRs

To have automated sync PRs and commits appear under their own bot account (instead of a personal account):

1. Create a GitHub App (for example `bsm-sync-bot`) installed on the target repositories with **Contents: Read & Write** and **Pull Requests: Read & Write** permissions.
2. Add the app's ID and private key as repository secrets:
   - `SYNC_APP_ID`
   - `SYNC_APP_PRIVATE_KEY`
3. `actions/get-sync-token` automatically mints an installation token and outputs the app's `author` and `committer` (`<app-slug>[bot] <id+<app-slug>[bot]@users.noreply.github.com>`). When App credentials are not set, it falls back to `CROSS_REPO_TOKEN` for API auth and `github-actions[bot]` for git commit metadata.
