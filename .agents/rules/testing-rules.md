---
trigger: always_on
---

# Testing Rules

Generic quality and verification rules. Expand with project coverage targets and test commands per project.

- **Test Pyramid:** Place isolated logic/component tests in `tests/unit/`, boundary/DB/API tests in `tests/integration/`, and critical user journeys in `tests/e2e/`.
- **Acceptance & Regression:** Every task must satisfy its acceptance criteria with tests; every bug fix must include a regression test that failed before the fix.
- **Happy + Failure Paths:** Test valid flows alongside invalid inputs, auth failures, empty states, and boundary conditions.
- **Determinism:** Keep tests fast, order-independent, and isolated from live third-party services.
- **Integrity:** Never skip failing tests, delete assertions, or relax checks to pass a build.
- **Reporting:** Record executed test commands, counts, and known gaps in `docs/06-deployment/testing-report.md`.

<!-- Project-Specific Extensions: Add project coverage thresholds and commands below -->
