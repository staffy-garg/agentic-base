# Entity Relationship Diagram (ERD)

> **Phase:** 04 – Technical Architecture  
> **Owner Agent:** `database-engineer`  
> **Skill:** `.agents/skills/database-design/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Domain Entity Diagram

```mermaid
erDiagram
    USER ||--o{ RESOURCE : owns
    USER {
        string id PK
        string email UK
        datetime created_at
    }
    RESOURCE {
        string id PK
        string owner_id FK
        string status
        datetime created_at
    }
```

## 2. Relationship Notes

- `<Explain ownership rules, cascade behaviors (ON DELETE RESTRICT/CASCADE), and many-to-many join entities.>`
