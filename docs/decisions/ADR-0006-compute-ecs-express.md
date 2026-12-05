# ADR-0006: Run api and web on Amazon ECS Express Mode

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Senior Dev
- **Issue:** #1
- **Applies to:** infra

## Context

The team asked for App Runner in `dev`. AWS stopped accepting new App Runner customers on 30 April 2026 and
recommends Amazon ECS Express Mode instead
([AWS notice](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)).
Express Mode deploys a container image as a Fargate service with a load balancer, HTTPS URL and
autoscaling, costs nothing beyond the resources it creates, and is managed in Terraform with
`aws_ecs_express_gateway_service` (AWS provider 6.23+)
([AWS docs](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-overview.html)).

## Options considered

1. **ECS Express Mode** for `api` and `web`, images in ECR.
2. App Runner — not available to new accounts.
3. ECS on Fargate with a hand-built load balancer — more Terraform to maintain.

## Decision

Option 1, one Express service each for `api` and `web`, smallest task size, minimum one task.

## Consequences

- Positive: closest equivalent to App Runner's simplicity; standard ECS resources we can extend later.
- Negative: an Application Load Balancer per service is a fixed hourly cost even when idle; `destroy-dev`
  should run when the demo is not in use.
- Follow-ups: confirm the exact Terraform arguments against the provider docs when writing `infra/` (Phase 1).

## How it is enforced

Terraform in `infra/envs/dev`; `terraform plan` reviewed on every infra PR.
