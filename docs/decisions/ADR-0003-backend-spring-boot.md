# ADR-0003: Backend on Spring Boot 4.1, Java 21, modules by feature

- **Status:** Proposed
- **Date:** 2026-12-05
- **Deciders:** Senior Dev
- **Issue:** #1
- **Applies to:** api

## Context

The stack was chosen by the team: Spring Boot backend with PostgreSQL. Spring Boot 4.1 is the current stable
line (4.1.2, October 2026); open-source support for 3.5 ended on 30 June 2026
([spring.io](https://spring.io/blog/2026/10/23/spring-boot-4-1-2-available-now/),
[HeroDevs EOL table](https://www.herodevs.com/blog-posts/spring-boot-versions-eol-dates-and-latest-releases-april-2026)).
The app has clear business areas: projects/clients, files (croquis, images), invoices, deliverables, CAD jobs.

## Options considered

1. **Spring Boot 4.1, Java 21 LTS, Gradle (Kotlin DSL), Flyway, Testcontainers; packages by feature.**
2. Spring Boot 3.5 (out of open-source support).
3. Packages by technical layer (`controller/`, `service/`, `repository/`).

## Decision

Option 1. Top-level packages: `project`, `file`, `invoice`, `deliverable`, `cad`, `auth`, `shared`.
Each feature package holds its own web, domain and persistence classes. Database schema changes only through
Flyway migrations. Integration tests use Testcontainers PostgreSQL.

## Consequences

- Positive: a feature spec maps to one package; agent changes stay local; supported versions.
- Negative: Java 21 rather than the newer LTS keeps tooling friction low but will need an upgrade later.
- Follow-ups: `apps/api/CLAUDE.md` lists commands and package rules (Phase 1).

## How it is enforced

Build file pins versions; an ArchUnit test (Phase 1) checks packages do not reach into each other's internals.
