# Decision index

Living context for humans and agents. Read this before changing code, infra or process.
Accepted decisions are binding; to change one, write a new ADR that supersedes it.

| ADR | Decision | Status | Applies to |
| --- | --- | --- | --- |
| [0001](ADR-0001-decision-records.md) | Decisions recorded as MADR files in `docs/decisions/`, never edited once accepted | Proposed | all |
| [0002](ADR-0002-monorepo.md) | One monorepo: `apps/`, `services/`, `infra/`, `docs/`, `.claude/` | Proposed | all |
| [0003](ADR-0003-backend-spring-boot.md) | Spring Boot 4.1, Java 21, Gradle, Flyway, Testcontainers; packages by feature | Proposed | api |
| [0004](ADR-0004-api-contract-openapi.md) | OpenAPI from springdoc; generated TypeScript client checked in CI | Proposed | api, web |
| [0005](ADR-0005-frontend-nextjs-i18n.md) | Next.js 16 App Router, `next-intl`, `fr` default + `en` | Proposed | web |
| [0006](ADR-0006-compute-ecs-express.md) | ECS Express Mode for api and web (App Runner closed to new customers) | Proposed | infra |
| [0007](ADR-0007-database-postgres-rds.md) | PostgreSQL 16 on RDS in dev; Docker locally | Proposed | api, infra |
| [0008](ADR-0008-file-storage-s3.md) | Private S3 bucket, presigned URLs, metadata in Postgres | Proposed | api, web, infra |
| [0009](ADR-0009-terraform-dev-eu-north-1.md) | Terraform, one `dev` environment in `eu-north-1`, S3 state | Proposed | infra |
| [0010](ADR-0010-approval-model.md) | Demo mode (role sign-offs) now; `CODEOWNERS` team mode later | Proposed | sdlc |
| [0011](ADR-0011-cad-ai-adapter.md) | CAD AI behind an adapter; mock service + MCP; output is always an AI draft | Proposed | api, services |
| [0012](ADR-0012-agent-runtime.md) | Agents in GitHub Actions; agent teams as local demos | Proposed | sdlc |
| [0013](ADR-0013-mvp-authentication.md) | MVP sign-in: Spring Security local accounts + JWT | Proposed | api, web |

New ADR: copy [`template.md`](template.md), take the next number, add a row here in the same PR.
