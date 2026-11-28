---
name: backend-development
description: >-
  Use this skill when implementing server routes, domain services, auth
  middleware, background jobs, and persistence logic in src/backend/ and
  src/services/.
---

# Backend Development

Generic procedure for building layered, secure backend services and server-side workflows.

## Steps

1. **Layer Cleanly:** Keep handlers/routes thin in `src/backend/`, business rules/transactions in `src/services/`, and pure helpers in `src/utils/`.
2. **Enforce Security:** Validate config/env at startup (update `.env.example`), enforce server-side authn/authz, and use structured logging without secrets or PII.
3. **Integrate Data & External APIs:** Use parameterized persistence per `database-schema.md` and wrap external providers behind service adapters with timeouts/retries.
4. **Standardize Errors:** Map domain errors to consistent responses per `API-specification.md`.
5. **Test:** Add unit tests (`tests/unit/`) and API/DB integration tests (`tests/integration/`).

## Verification

- Linter, type-checker, unit, and integration tests pass, including auth failure cases.

<!-- Project-Specific Extensions: Add runtime, ORM, or queue conventions below -->
