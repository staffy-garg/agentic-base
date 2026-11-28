# User Stories

> **Phase:** 02 – Requirements  
> **Owner Agent:** `business-analyst`  
> **Skill:** `.agents/skills/requirements-analysis/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## Story Format

Each story includes a unique ID, priority, linked `FR-*` IDs, and testable `Given / When / Then` acceptance criteria.

---

## Epic 1: `<Epic Name>`

### `US-001`: `<Story Title>`
- **Priority:** `P0`
- **Linked Requirements:** `FR-001`
- **Story:** As a `<role>`, I want `<capability>`, so that `<business value>`.

**Acceptance Criteria:**
1. **Happy Path**
   - **Given** `<initial context>`
   - **When** `<user action>`
   - **Then** `<observable outcome>`
2. **Validation / Error Path**
   - **Given** `<invalid state or unauthorized user>`
   - **When** `<action attempted>`
   - **Then** `<expected rejection and user feedback>`
