# User Flows

> **Phase:** 03 – Design  
> **Owner Agent:** `ui-ux-designer`  
> **Skill:** `.agents/skills/ui-ux-design/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Flow Index

| Flow ID | Flow Name | Trigger / Entry Point | Linked Use Case |
| :--- | :--- | :--- | :--- |
| `UF-01` | `<Primary Onboarding / Action Flow>` | `<Entry route or CTA>` | `UC-001` |

## 2. `UF-01`: `<Primary Flow Name>`

```mermaid
flowchart TD
    Start(["Entry Point"]) --> CheckAuth{"Authenticated?"}
    CheckAuth -- No --> Login["Login Screen"]
    CheckAuth -- Yes --> Form["Action Form"]
    Form --> Submit["Submit Request"]
    Submit --> Valid{"Valid?"}
    Valid -- No --> ErrorState["Inline Validation Errors"]
    ErrorState --> Form
    Valid -- Yes --> Success(["Confirmation & Redirect"])
```

### Flow Notes & Edge Cases
- `<Describe session timeout, network failure retry, cancel/unsaved-changes prompt, etc.>`
