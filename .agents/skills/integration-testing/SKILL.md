---
name: integration-testing
description: Test product service behavior that depends on Spring wiring, HTTP serialization, PostgreSQL, Liquibase, batch processing, or cache integration.
---

# Product integration testing

1. Inspect existing JUnit 5 tests and test configuration. Use Mockito for isolated business rules and Spring Boot tests for HTTP or wiring behavior.
2. Use the configured PostgreSQL Testcontainers setup for database-specific migration, constraint, or query behavior when Docker is available; use H2 only where its semantics are sufficient.
3. For batch/import work, cover valid rows, invalid input, partial/failure behavior, and persistence outcomes defined by the existing contract.
4. Keep tests deterministic and independent of live Config Server, Eureka, Vault, Redis, or Zipkin instances.
5. Run targeted tests, then `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). State any unavailable container dependency.
