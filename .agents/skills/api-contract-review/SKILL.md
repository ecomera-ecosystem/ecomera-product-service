---
name: api-contract-review
description: Design or review product, category, or import REST endpoints, DTOs, validation, status codes, and error responses.
---

# Product API contract review

1. Inspect the affected controller, request/response DTOs, validation, `GlobalExceptionHandler`, and existing endpoint tests.
2. Verify method/path, field names and types, validation rules, authorization, status codes, and error shape.
3. Keep persistence entities and internal import state out of responses. Assess compatibility for frontend and service consumers; identify breaking changes explicitly.
4. Add/update controller tests for valid, invalid, missing-resource, and relevant authorization cases. Run tests and report actual results.
