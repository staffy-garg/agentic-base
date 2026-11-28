---
name: database-design
description: >-
  Use this skill when modeling entities in ERD.md and database-schema.md,
  designing indexes and constraints, or authoring reversible migrations.
---

# Database Design

Generic procedure for modeling persistent data, integrity constraints, and safe schema evolution.

## Steps

1. **Model Entities (`docs/04-architecture/ERD.md`):** Identify entities, keys, ownership, and cardinalities (`1:1`, `1:N`, `M:N`).
2. **Specify Schema (`docs/04-architecture/database-schema.md`):** Define columns, types, nullability, defaults, PK/FK/unique/check constraints, audit timestamps, and PII controls.
3. **Plan Indexes:** Match hot read/write queries from `FRD.md` and `API-specification.md` to appropriate indexes.
4. **Author Migrations:** Create reversible forward/rollback migrations (expand-and-contract for live breaking changes).
5. **Approval Gate:** Obtain architect/human approval before running destructive or production migrations.

## Verification

- `ERD.md`, `database-schema.md`, and migrations match 1:1 and pass up/down tests on a clean database.

<!-- Project-Specific Extensions: Add DB engine and migration tool commands below -->
