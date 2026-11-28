---
trigger: always_on
---

# Project Rules

Generic baseline rules for all agents. Expand with project-specific policies as needed.

- **Docs Before Code:** Complete and get human approval on `docs/01-discovery/` through `docs/04-architecture/` before writing production code.
- **Sync Docs:** Update affected files in `docs/` whenever scope, APIs, schemas, or architecture change.
- **Approval Gates:** Require human sign-off for MVP scope, HLD/LLD/schema baselines, new dependencies, destructive migrations, and production deployments.
- **Role Discipline:** Stay within your agent's ownership in `.agents/agents/` and follow `.agents/skills/` workflows.
- **Traceability & Honesty:** Link work to `docs/05-planning/task-breakdown.md`, mark unconfirmed items as `ASSUMPTION`, and report only verified command/test output.
- **Git Hygiene:** Use atomic commits, clear messages, and never commit secrets or generated artifacts.

<!-- Project-Specific Extensions: Add repo-specific rules below -->
