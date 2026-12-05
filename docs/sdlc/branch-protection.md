# Branch protection for `main`

Set in **Settings → Branches → Add rule** (or Rulesets) for `main`. Only a repo admin can do this.

## Now (after Phase 0 merges)

- [x] Require a pull request before merging
  - Required approvals: **0** in demo mode (GitHub does not count a self-approval; see ADR-0010)
  - Dismiss stale approvals when new commits are pushed
- [x] Require conversation resolution before merging
- [x] Do not allow force pushes
- [x] Do not allow deletions

## Add as each check appears

| Phase | Required status checks |
| --- | --- |
| 1 | `ci-api`, `ci-web`, `ci-infra` (path-filtered), `gitleaks` |
| 2 | `role-signoff`, `traceability-check`, `adr-index-check` |

## Team mode (four accounts)

- Required approvals: **1**
- Require review from Code Owners (uncomment `.github/CODEOWNERS`)
- Restrict who can push to `main`: nobody; merges only through PRs

## GitHub Environment `dev` (Phase 1)

Settings → Environments → `dev`: required reviewer = you. `deploy-dev.yml` and `destroy-dev.yml` wait for this
approval before touching AWS.
