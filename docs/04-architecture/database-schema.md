# Database Schema

> **Phase:** 04 – Technical Architecture  
> **Owner Agent:** `database-engineer`  
> **Skill:** `.agents/skills/database-design/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Storage Engine & Conventions

- **Database Engine:** `<PostgreSQL / MySQL / SQLite / MongoDB / etc.>`
- **Naming & Audit Conventions:** `<snake_case, UUID/ULID/bigint PKs, created_at/updated_at, soft-delete policy>`

## 2. Tables / Collections

### `<table_name>`
| Column | Type | Nullable | Default | Constraints / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `<uuid / bigint>` | No | `<gen>` | `PRIMARY KEY` |
| `created_at` | `<timestamp>` | No | `now()` | Audit timestamp |
| `updated_at` | `<timestamp>` | No | `now()` | Audit timestamp |

## 3. Indexes & Query Patterns

| Table | Index Name | Columns / Expression | Purpose / Query Supported |
| :--- | :--- | :--- | :--- |
| `<table_name>` | `<idx_...>` | `<col_a, col_b>` | `<Lookup / sort query>` |

## 4. Migration & Retention Policy

- `<Migration tool, rollback strategy, backup/retention rules, PII handling>`
