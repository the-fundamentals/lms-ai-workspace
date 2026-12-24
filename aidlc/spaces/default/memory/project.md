# Project-Level Rules

> Project-specific specialisation and corrections. Loaded after `org.md` and
> `team.md` as strict-additive guidance; contradictions with broader policy
> are rejected. Populated by practices-discovery and the self-learning loop.
>
> Use sparingly: most teams don't need a project layer. Reach for it
> only when this specific project needs stable, durable guidance beyond the
> team practice (for example, package-specific release checks or an additional
> regression suite for a legacy component).

## Way of Working

- This workspace is a multi-repo layout: the root repo tracks only AI-DLC records; each child repo (`lms-core-api`, `lms-web-management`, `lms-terraform-iac`, `lms-bootstrap-iac`, `lms-serverless-functions`) has its own git history and `origin` under the `the-fundamentals` GitHub org. `repos.json` is the source of truth for the list.
- Cross-repo changes (for example an API deploy change plus the Terraform change it depends on) are made on matching branches and merged together.
- Commits stay scoped: tooling or IDE files are never mixed into a feature commit.

## Walking Skeleton

<!-- Project-specific specialisation. Example: -->
<!-- The walking skeleton must exercise the legacy service adapter as well -->
<!-- as the new service boundary. -->

## Testing Posture

- `lms-web-management`: Vitest (`bun run test`; never bare `bun test`).
- `lms-core-api`: JUnit via Gradle.
- Terraform repos: `terraform fmt -check -recursive`, `terraform init -backend=false -input=false` and `terraform validate` must pass.

## Guard Policy

<!-- Project-specific. Mode: strict, relaxed, or off. Strict here holds for every intent, whatever one person asks in chat; relaxed or off here applies to every intent whose policy came from its scope, unless the person sets another; changing this line changes it. A section under the retired Change Control heading, written by an earlier release, is still read. -->

## Deployment

- Target is AWS. `lms-core-api` is built into a Docker image by GitHub Actions and run on EC2 (`docker run --env-file /etc/lms/app.env`, plus `/etc/lms/db.env` for DB credentials).
- DB secrets live in SSM Parameter Store, not in repo files or workflow YAML.
- Infrastructure is Terraform: `lms-bootstrap-iac` for the account bootstrap, `lms-terraform-iac` for the LMS stack.

## Code Style

- Java (`lms-core-api`): Spotless with google-java-format 1.35.0.
- TypeScript (`lms-web-management`): Biome plus ESLint (`bun run lint`).
- Terraform: `terraform fmt`.
- Every repo runs `lefthook` with a `betterleaks` secret scan on pre-commit (versions pinned in each `mise.toml`).

## Tech Stack

- **Backend** (`lms-core-api`): Java 25 (Temurin), Spring Boot 4.1, Gradle (Kotlin DSL), OpenAPI-first (`openapi/openapi.yml`, generated with openapi-generator), Postgres.
- **Frontend** (`lms-web-management`): React 19, TypeScript 6, Vite 8, Tailwind CSS 4, Vitest, Bun as package manager. API client generated from `openapi.yml` (openapi-ts).
- **Infrastructure**: AWS, Terraform, EC2 with Docker, SSM Parameter Store for secrets.
- **Tooling**: mise for tool versions, lefthook for git hooks, betterleaks for secret scanning.

## Decided

<!-- Decisions made in earlier stages that should not be re-asked. -->
<!-- Format: DECIDED: [decision] (Stage [slug], [date]) -->

## Scope Overrides

<!-- Custom scope rules for this project. -->

## Forbidden

<!-- Populated by practices-discovery affirmation gate. -->
<!-- Format: NEVER [behavior] (affirmed [date]) -->
<!-- Example: NEVER throw exceptions across service layer boundaries (affirmed 2026-05-17) -->

## Mandated

<!-- Populated by practices-discovery affirmation gate. -->
<!-- Format: ALWAYS [behavior] (affirmed [date]) -->
<!-- Example: ALWAYS use Result<T,E> for fallible operations in service layer (affirmed 2026-05-17) -->

## Corrections

<!-- Project-specific corrections from human feedback. -->
<!-- Format: NEVER/ALWAYS [behavior] (learned [date]) -->
