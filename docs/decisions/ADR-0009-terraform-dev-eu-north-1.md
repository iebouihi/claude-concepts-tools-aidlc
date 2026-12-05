# ADR-0009: Terraform, one dev environment in eu-north-1

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Senior Dev
- **Issue:** #1
- **Applies to:** infra

## Context

The team asked for a minimal `dev` demo with Terraform `plan`, `apply` and `destroy` run from GitHub Actions
using AWS access keys stored as repo secrets. The team chose region `eu-north-1` (Stockholm).

## Options considered

1. **One root module `infra/envs/dev`, shared modules in `infra/modules`, state in S3 with Terraform's native
   lock file, created once by `infra/bootstrap`.**
2. Several environments (dev, staging, prod) from the start.
3. Terraform Cloud for state.

## Decision

Option 1, region `eu-north-1`, AWS provider pinned at a version that supports ECS Express Mode (6.23+).
All resources carry `project=atelier` and `env=dev` tags. An AWS Budgets alert is part of the environment.

## Consequences

- Positive: smallest setup that still shows real IaC with plan review and gated apply.
- Negative: Stockholm adds network latency for users in Morocco compared with a closer region; acceptable for
  a demo. Personal data hosted outside Morocco is subject to Moroccan law 09-08 rules on transfers; `dev` uses
  synthetic data only.
- Follow-ups: CI IAM user limited to the resources this project creates; keys rotated.

## How it is enforced

`ci-infra.yml` runs `fmt`, `validate`, `tflint`, `checkov` and `plan` on PRs; `deploy-dev.yml` and
`destroy-dev.yml` need a GitHub Environment approval; agents are denied `terraform apply|destroy`.
