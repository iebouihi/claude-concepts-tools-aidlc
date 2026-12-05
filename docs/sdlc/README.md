# How work flows in this repo

Based on Anthropic's [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook):
each stage commits an artifact, and that commit starts the next stage. Humans own every gate.

## The loop (same at every stage)

1. **Propose** — the stage owner opens an issue from the stage template.
2. **Draft and challenge** — the persona agent replies in the issue with the draft (requirement IDs,
   acceptance criteria) and a **Challenges** checklist: gaps, contradictions with ADRs, risks, unverified
   assumptions.
3. **Discuss** — the human answers each challenge in the thread; `@claude` revises the draft.
4. **Approve** — the human adds the `approved` label. The challenge gate removes it again if any challenge is
   unticked.
5. **Condense** — the agent opens a PR with the stage artifact and, when something was decided, an ADR.
6. **Merge** — a human merges. The merge closes the issue and opens the next stage's issue.

Steps 2–6 are automated in Phase 2. Until then, they are done by hand in the same order.

## Stages, owners and artifacts

| Stage | Human with the final word | Claude persona | Challenges on | Artifact |
| --- | --- | --- | --- | --- |
| Plan | PO | `po-assistant` | Value, user, scope, success metric, Moroccan market fit | `intent.md` |
| Design | Designer (PO accepts) | `ux-assistant` | Flows, states, accessibility, fr/en copy | `spec.md`, `design.md` |
| Build | Senior Dev | `dev-lead` + `backend-dev`, `frontend-dev`, `infra-dev` | Feasibility, security, data model, ADR conflicts | `plan.md`, code |
| Test | QA | `qa-assistant` + `verifier` | Coverage per requirement, edge cases, evals | `test-plan.md`, tests, evals |
| Release | Senior Dev + QA | `reviewer` | `REVIEW.md`, `terraform plan`, rollback | Release PR, deploy to `dev` |
| Maintain | Whole team | `triage` (scheduled) | Drift from ADRs, failing evals, vulnerable dependencies | New Plan issue |

Feature artifacts live in `docs/features/F-NNN-<slug>/`. Decisions live in [`docs/decisions/`](../decisions/INDEX.md).

## Requirement IDs

`REQ-F<feature>-<nn>`, for example `REQ-F001-03`. Defined in `spec.md`, cited by tests and PRs.

## Labels

| Group | Labels | Meaning |
| --- | --- | --- |
| Stage | `stage:plan` … `stage:maintain` | Which stage the issue belongs to |
| Status | `status:drafting` → `status:in-discussion` → `approved` → `status:in-pr` | Where it is in the loop |
| Role | `role:po`, `role:designer`, `role:dev`, `role:qa` | Who has the final word |
| Other | `phase:*`, `type:decision`, `bug` | Foundation phases, decisions, defects |

## Demo mode and team mode

One human plays all four roles for the demo; the repo is ready for four accounts. See
[ADR-0010](../decisions/ADR-0010-approval-model.md) and [branch-protection.md](branch-protection.md).

## Related

- [Guardrails and governance](guardrails.md)
- [Metrics](metrics.md)
- [Review policy](../../REVIEW.md)
