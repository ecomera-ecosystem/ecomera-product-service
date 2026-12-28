---
name: microservice-code-review
description: Review product service changes for domain boundaries, API compatibility, security, database consistency, batch behavior, and regressions.
---

# Product service code review

Review the diff and report actionable findings by severity; do not rewrite code unless asked.

- Check product, category, batch, and shared layer responsibilities and service/repository boundaries.
- Check DTO validation, error mapping, authorization, and compatibility of product/category/import APIs.
- Check JPA constraints, transaction boundaries, Liquibase ordering, and whether an existing changeset was edited.
- Check import failure behavior, query efficiency, and cache assumptions where relevant.
- Check tests for edge cases and report unverified external infrastructure assumptions.
