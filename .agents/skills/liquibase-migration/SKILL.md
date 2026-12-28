---
name: liquibase-migration
description: Create or review a PostgreSQL schema change for products, categories, images, or product-import tables managed by Liquibase.
---

# Liquibase migration workflow

1. Inspect the master changelog and nearby versioned changesets to follow their include order, identifiers, constraints, and rollback style.
2. Add a uniquely identified new changeset. Never modify or repurpose an already-applied changeset.
3. Align entity relationships and database constraints with repository behavior. Consider existing catalog/import data before adding non-null or unique constraints; add indexes where query patterns justify them.
4. Include a safe rollback where practical and call out data-destructive or irreversible steps.
5. Update related entities, repositories, and tests only as required. Verify migration startup against PostgreSQL Testcontainers when Docker is available.
6. Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report results and environment limits.
