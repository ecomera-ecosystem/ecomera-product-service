# Ecomera Product Service

## Project context

This Java 17 / Spring Boot 3.5.11 MVC service owns the product catalog, categories, product images, and product import/batch functionality. It uses Spring Data JPA and PostgreSQL with Liquibase; Redis/cache, Spring Cloud Config and Eureka clients, Vault integration, Actuator, and Brave/Zipkin tracing dependencies are also configured. Code lives under `src/main/java/com/ecomera/product` (`product`, `category`, `batch`, and `shared`); API DTOs and configuration are in their domain/shared packages. Tests and test configuration are under `src/test`. Liquibase changelogs are in `src/main/resources/db/changelog`.

External databases, Redis, Config Server, Eureka, Vault, and Zipkin are not guaranteed to be running merely because the repository contains integration code or configuration.

## Engineering conventions

- Preserve the domain package structure and controller/service/repository separation. Keep HTTP mapping in controllers, use cases in services, and persistence in repositories.
- Keep API DTOs separate from JPA entities; follow existing mapping and validation conventions. Preserve route, response, and error contracts unless the task requires a compatible change.
- Use constructor injection, existing exception types and `GlobalExceptionHandler`, and focused changes. Do not add dependencies or abstractions without a concrete need.
- Use Liquibase for schema evolution. Add a new changeset; never edit a changeset that may already be applied. Include constraints/indexes and rollback considerations consistent with nearby migrations.
- Treat PostgreSQL, Redis, Config Server, Eureka, Vault, and Zipkin as integrations whose availability must be verified in the target environment.

## Testing and workflow

- Tests use JUnit 5/Spring Boot test support, with Testcontainers and H2 dependencies present. Follow the existing test setup; use real PostgreSQL semantics for database-specific behavior when the container environment is available.
- Cover business rules, request validation, persistence constraints, and dependency failures relevant to the change.
- Inspect affected layers, configuration, changelogs, and tests before editing. Plan cross-layer or schema/API changes; avoid unrelated refactoring.
- Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report actual results and inspect the complete diff.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- Acceptance criteria are met and existing product API behavior remains compatible.
- Relevant success and failure paths are tested and verification results are reported.
- Schema work uses new Liquibase changesets; applied changesets remain unchanged.
- The reviewed diff is focused and contains no secrets or unrelated changes.
