---
trigger: always_on
---

# Architecture Rules

Generic structural boundaries. Expand with stack-specific modules and patterns per project.

- **Separation of Concerns:** Keep presentation (`src/frontend/`, `src/components/`), transport/API (`src/backend/`), business logic (`src/services/`), and pure utilities (`src/utils/`) decoupled.
- **Inward Dependencies:** Flow dependencies from outer layers (`frontend`/`backend`) -> `services` -> data access -> `utils`. Avoid circular imports.
- **Contract-First Integration:** Communicate across boundaries strictly via documented specs (`docs/04-architecture/API-specification.md`).
- **Adapter Isolation:** Wrap external APIs/providers behind service interfaces so they can be mocked or swapped without changing business logic.
- **Schema Governance:** Track all data model changes via versioned migrations synced with `database-schema.md` and `ERD.md`.
- **Change Control:** Update `HLD.md` and get human/architect approval before adding datastores, queues, or major architectural patterns.

<!-- Project-Specific Extensions: Add project architecture rules below -->
