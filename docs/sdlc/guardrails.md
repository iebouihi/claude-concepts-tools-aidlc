# Guardrails and governance

Every rule that must always hold has two layers: a **skill or agent rule** that tells Claude what to do, and
a **hook, CI check or setting** that blocks it when it does not. Skills advise; hooks enforce.
Enforced layers marked *(Phase N)* are built in that phase.

## Anti-hallucination

| Risk | Advisory layer | Enforced layer |
| --- | --- | --- |
| Claims without a source | Every statement cites an issue, file, ADR or URL; unknowns go under **Assumptions** | Reviewer agent flags uncited claims; challenge gate blocks approval while assumptions are open *(Phase 2)* |
| Requirements that never reach code | `requirement-drafting` skill: REQ IDs + testable acceptance criteria | `traceability-check` fails if a REQ has no test or a PR cites none *(Phase 2)* |
| "Done" without proof | `verifier` subagent runs build and tests before reporting | `Stop` hook runs the module's tests *(Phase 2)* |
| Invented libraries or APIs | `researcher` subagent checks official docs first | Dependency changes need an ADR reference *(Phase 2)* |
| Tests bent to pass | Fix tasks change code, not tests | `PreToolUse` hook blocks test edits in fix mode *(Phase 2)* |
| Wrong AI CAD output in the product | Generated files are always "AI draft" | API validation + designer sign-off before delivery; evals *(feature work)* |

## Build-time guardrails *(Phase 2)*

- **Protected paths:** agents cannot edit `.github/workflows/`, `.claude/settings.json`, `infra/bootstrap/` or
  accepted ADRs.
- **No deploys by agents:** `terraform apply|destroy`, `git push --force`, `rm -rf` and arbitrary network
  calls are denied. Only `deploy-dev.yml` and `destroy-dev.yml` apply, after a human approval.
- **Secrets:** agents cannot read `.env*` or key files; writes are scanned; `gitleaks` runs in CI.
- **Formatting:** `PostToolUse` runs Spotless, Prettier or `terraform fmt` on the edited file.

## Governance

- **Separation of duties:** the agent that writes a change never reviews it; agents never approve, merge or
  deploy; PRs are the only path to `main`.
- **Audit trail:** issue threads hold the discussion; git holds the decisions; agent PRs record workflow, run
  ID and model.
- **Prompt injection:** issue and comment text is untrusted. Agent workflows run only for collaborators, with
  a tool allowlist.
- **Least privilege:** minimal `GITHUB_TOKEN` permissions per workflow; AWS keys belong to a CI IAM user
  limited to this project's `dev` resources.
- **Cost:** turn limits and concurrency groups on agent workflows; AWS Budgets alert; `destroy-dev` when idle.
- **Data:** synthetic data only in `dev`; private S3 with presigned URLs.
- **Enterprise controls:** [`managed-settings.example.json`](managed-settings.example.json) shows what an
  organisation admin could lock. It is not applied here.
