---
name: spring-boot-feature
description: Implement or extend a product, category, or import feature in this Spring Boot MVC service.
---

# Product service feature workflow

1. Trace the behavior through the relevant `product`, `category`, or `batch` controller, DTO, service, repository, and tests. Identify the smallest affected layers.
2. Define route, request/response DTO, validation, status, and error behavior before implementation. Keep JPA entities out of API responses and preserve existing contracts.
3. Put business rules in services, HTTP concerns in controllers, and persistence queries in repositories. Follow existing mapping and exception conventions.
4. Check catalog visibility, import/batch consistency, authorization, and sensitive data where relevant. Do not assume cache or external infrastructure is available without evidence.
5. Add unit/controller/integration tests for the affected behavior, including validation and persistence failures. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`).
