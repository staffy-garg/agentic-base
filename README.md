# Antigravity – Agentic Coding Base

A reusable, documentation-first AI software development starter built for **Google Antigravity**. Copy or clone this base setup to bootstrap new projects with structured rules, skills, specialized agents, and lifecycle documentation.

> **Note:** All rules (`.agents/rules/`), skills (`.agents/skills/`), and agents (`.agents/agents/`) are intentionally concise and stack-agnostic. Expand them per project as you select your tech stack and domain requirements. The `src/` layout and `package.json` serve as starter placeholders—adapt them freely to your chosen stack.

---

## Directory Structure

```text
agentic-base/
├── .agents/
│   ├── rules/        # Always-on Antigravity rules (generic baseline)
│   ├── skills/       # Reusable SKILL.md workflows per SDLC activity
│   └── agents/       # Specialized Antigravity subagent definitions
├── docs/
│   ├── 01-discovery/     # Problem, personas, goals, MVP scope
│   ├── 02-requirements/  # BRD, PRD, FRD, user stories, use cases
│   ├── 03-design/        # User flows, UI/UX wireframes, design system
│   ├── 04-architecture/  # HLD, LLD, DB schema, ERD, API spec, security
│   ├── 05-planning/      # Roadmap, milestones, task breakdown
│   └── 06-deployment/    # Deployment plan, testing report, maintenance plan
├── src/
│   ├── frontend/
│   ├── backend/
│   ├── components/
│   ├── services/
│   └── utils/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## Complete Workflow

```mermaid
flowchart TD
    S1["1. Project Discovery"] --> S2["2. Requirements (BRD, PRD, FRD)"]
    S2 --> S3["3. UI/UX Design"]
    S3 --> S4["4. Technical Architecture"]
    S4 --> S5["5. Project Rules"]
    S5 --> S6["6. Agent Skills"]
    S6 --> S7["7. Specialized Agents"]
    S7 --> S8["8. Planning & Task Breakdown"]
    S8 --> S9["9. Development & Testing"]
    S9 --> S10["10. Deployment & Maintenance"]
```

### Workflow Stages & Deliverables

| Step | Activity | Primary Agent(s) | Main Deliverable |
| :--- | :--- | :--- | :--- |
| 1 | Project Discovery | `product-manager` | `docs/01-discovery/project-discovery.md` |
| 2 | Requirements | `product-manager`, `business-analyst` | `docs/02-requirements/` (`BRD`, `PRD`, `FRD`, stories, use cases) |
| 3 | UI/UX Design | `ui-ux-designer` | `docs/03-design/` (`UI-UX`, `user-flows`, `design-system`) |
| 4 | Technical Architecture | `solution-architect`, `database-engineer`, `security-reviewer` | `docs/04-architecture/` (`HLD`, `LLD`, schema, `ERD`, APIs, security) |
| 5 | Project Rules | All | `.agents/rules/*.md` (extend for project stack) |
| 6 | Agent Skills | All | `.agents/skills/*/SKILL.md` (extend for project tooling) |
| 7 | Specialized Agents | `orchestrator` | `.agents/agents/*.md` |
| 8 | Planning | `orchestrator` | `docs/05-planning/` (`roadmap`, `milestones`, `task-breakdown`) |
| 9 | Development & Testing | `frontend-developer`, `backend-developer`, `database-engineer`, `qa-engineer`, `security-reviewer` | `src/`, `tests/`, `docs/06-deployment/testing-report.md` |
| 10 | Deployment & Maintenance | `orchestrator`, `security-reviewer` | `docs/06-deployment/` (`deployment-plan`, `maintenance-plan`) |

---

## Quick Start for a New Project

1. **Copy this template** into a new project repository and initialize Git (`git init`).
2. **Start with Step 1 (`product-manager`):** Fill out `docs/01-discovery/project-discovery.md` and approve MVP scope.
3. **Complete Docs (`02`–`04`):** Finalize requirements, design, and architecture with human approval before coding.
4. **Customize Rules & Skills:** Append project-specific language, framework, and compliance details under the extension comment in `.agents/rules/*.md` and `.agents/skills/*/SKILL.md`.
5. **Plan & Build:** Populate `docs/05-planning/` and execute tasks via the specialized agents with automated tests and code/security reviews.
