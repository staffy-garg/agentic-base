# Use Cases

> **Phase:** 02 – Requirements  
> **Owner Agent:** `business-analyst`  
> **Skill:** `.agents/skills/requirements-analysis/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## `UC-001`: `<Use Case Title>`

- **Linked Requirements:** `FR-001`, `US-001`
- **Primary Actor:** `<User / Admin / External System>`
- **Preconditions:** `<System and actor state required before starting>`
- **Postconditions:** `<Guaranteed state after successful completion>`

### Main Success Flow
1. `<Actor initiates action>`
2. `<System validates input and permissions>`
3. `<System updates state and returns confirmation>`

### Alternate Flows
- **A1 (`<Condition>`):** `<Step-by-step alternate branch>`

### Exception Flows
- **E1 (`<Validation Failure>`):** `<System rejects request with clear error and leaves state unchanged>`
- **E2 (`<Unauthorized>`):** `<System denies access and logs security event>`
