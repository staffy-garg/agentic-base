# API Specification

> **Phase:** 04 – Technical Architecture  
> **Owner Agent:** `solution-architect`  
> **Skill:** `.agents/skills/api-development/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Conventions

- **Base URL & Versioning:** `/api/v1`
- **Auth Mechanism:** `<Bearer JWT / Session Cookie / API Key>`
- **Pagination & Filtering:** `<cursor or page/limit conventions>`
- **Standard Error Envelope:**
  ```json
  {
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Human-readable error summary",
      "details": []
    }
  }
  ```

## 2. Endpoint Index

| Method | Path | Auth | Purpose | Linked FR |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/healthz` | Public | Liveness probe | `NFR-05` |
| `<POST>` | `</api/v1/resource>` | `<Authenticated>` | `<Create resource>` | `FR-001` |

## 3. Endpoint Contracts

### `<METHOD> <PATH>`
- **Description:** `<What this endpoint does>`
- **Authorization:** `<Required role or ownership check>`
- **Request Schema:** `<Params, query, JSON body>`
- **Responses:**
  - `200` / `201`: `<Success payload>`
  - `400` / `422`: `<Validation error>`
  - `401` / `403`: `<Auth failure>`
  - `404` / `409`: `<Missing or conflicting state>`
