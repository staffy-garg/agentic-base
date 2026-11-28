# Task Breakdown

> **Phase:** 05 – Planning  
> **Owner Agent:** `orchestrator`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## Task Board

| Task ID | Milestone | Feature / FR Ref | Title & Description | Assigned Agent | Dependencies | Acceptance Criteria | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `T-001` | `M1` | Discovery | Complete `project-discovery.md` | `product-manager` | None | Approved MVP scope | `Todo` |
| `T-002` | `M1` | Requirements | Complete BRD, PRD, FRD, stories, use cases | `business-analyst` | `T-001` | Traceable & approved | `Todo` |
| `T-003` | `M1` | Design | Complete flows, wireframes, design system | `ui-ux-designer` | `T-002` | Covers all MVP stories | `Todo` |
| `T-004` | `M1` | Architecture | Complete HLD, LLD, ERD, Schema, API, Security | `solution-architect` | `T-002`, `T-003` | Approved architecture | `Todo` |
| `T-005` | `M2` | Foundation | Initialize chosen stack, CI, and test harness | `orchestrator` | `T-004` | Lint & test runner green | `Todo` |

## Execution Notes

- Do not start `M2`+ implementation tasks until `M1` human approval is recorded.
- Update task status (`Todo` -> `In Progress` -> `In Review` -> `Done`) as work progresses.
