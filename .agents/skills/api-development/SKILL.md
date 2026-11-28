---
name: api-development
description: >-
  Use this skill when specifying contracts in API-specification.md or
  implementing, validating, and testing API endpoints in src/backend/.
---

# API Development

Generic procedure for contract-first API design, boundary validation, and endpoint testing.

## Steps

1. **Specify Contract (`docs/04-architecture/API-specification.md`):** Define method/path, versioning, auth, request/response schemas, status codes, pagination, and error format.
2. **Validate Boundaries:** Enforce strict schema validation on params, query, headers, and body; apply authn/authz middleware before business logic.
3. **Implement Handlers (`src/backend/`):** Delegate execution to `src/services/` and return documented status codes and error envelopes.
4. **Verify Contracts:** Write integration tests in `tests/integration/` covering success, validation errors, auth failures, and conflict/not-found paths.

## Verification

- Endpoint behavior matches `API-specification.md` and all positive/negative integration tests pass.

<!-- Project-Specific Extensions: Add API style (REST/GraphQL/gRPC) and OpenAPI tooling below -->
