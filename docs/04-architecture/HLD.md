# High-Level Design (HLD)

> **Phase:** 04 – Technical Architecture  
> **Owner Agent:** `solution-architect`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Architecture Overview & Goals

`<Summarize system context, architectural style (monolith, modular monolith, microservices, serverless), and key quality attributes.>`

## 2. System Context Diagram

```mermaid
flowchart LR
    User["User / Client"] --> App["Frontend / Client App"]
    App --> API["Backend API"]
    API --> Services["Domain Services"]
    Services --> DB[("Database")]
    Services --> Ext["External Integrations"]
```

## 3. Technology Stack

| Layer | Choice | Rationale | Alternatives Considered |
| :--- | :--- | :--- | :--- |
| Frontend | `<TBD>` | `<Why>` | `<Alt>` |
| Backend | `<TBD>` | `<Why>` | `<Alt>` |
| Database | `<TBD>` | `<Why>` | `<Alt>` |
| Infrastructure / CI | `<TBD>` | `<Why>` | `<Alt>` |

## 4. Major Components & Data Flow

- `<Component 1: responsibilities and interactions>`
- `<Component 2: responsibilities and interactions>`

## 5. Scalability, Reliability & Observability

- `<Caching, async processing, rate limiting, backups, health checks, logging/metrics>`

## 6. Sign-Off

- [ ] Approved by Solution Architect & Human Lead
