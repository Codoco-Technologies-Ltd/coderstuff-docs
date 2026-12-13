# Contributing

These rules apply to every `coderstuff-*` repository.

## Branches
- `main` is always deployable. No direct pushes once a repository has code.
- One short-lived branch per task: `feat/T012-tenant-resolution`, `fix/...`, `chore/...`.
- Merge through a pull request, squash merge, delete the branch.

The GitHub Free plan does not enforce these on private repositories; follow them by agreement until the plan is upgraded.

## Commits and pull requests
- Commit subject: `type(scope): what changed`, for example `feat(payroll): add deduction tiers`.
- A pull request names its task ID, says how it was checked, and stays small.
- Review required. CI (lint, types, tests, build, secret and dependency scan) must pass.

## Always
- No secrets in Git. Keep them in `.env`; document each variable in `.env.example`.
- Tests are required for tenancy, permissions, money and payroll changes.
- Database changes go through reversible migrations.
- A change to an API or event updates its contract here first.
