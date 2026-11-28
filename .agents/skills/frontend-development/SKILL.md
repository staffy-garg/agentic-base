---
name: frontend-development
description: >-
  Use this skill when implementing UI screens, reusable components, client
  state, and API integration in src/frontend/ and src/components/.
---

# Frontend Development

Generic procedure for building accessible, responsive interfaces aligned with design and API specs.

## Steps

1. **Organize Modules:** Put reusable UI primitives in `src/components/`, views/routes/state in `src/frontend/`, and typed API clients in `src/services/`.
2. **Build Components & Screens:** Follow tokens, variants, and interactive states from `docs/03-design/`.
3. **Integrate Contracts:** Consume backend endpoints strictly per `docs/04-architecture/API-specification.md`; validate inputs for UX while trusting server authority.
4. **Verify Quality:** Confirm responsive layout, keyboard/ARIA accessibility, XSS safety, and loading/empty/error states.
5. **Test:** Add component/unit tests (`tests/unit/`) and critical flow tests (`tests/e2e/`).

## Verification

- Linter, type-checker, and frontend tests pass with zero warnings and no bundled secrets.

<!-- Project-Specific Extensions: Add framework/styling commands and conventions below -->
