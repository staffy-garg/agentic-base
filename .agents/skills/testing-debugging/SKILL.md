---
name: testing-debugging
description: >-
  Use this skill when writing unit, integration, or E2E tests, debugging
  defects via root-cause analysis, or updating docs/06-deployment/testing-report.md.
---

# Testing and Debugging

Generic procedure for test authoring, systematic debugging, and release test reporting.

## Steps

1. **Match Test Layers:** Unit tests in `tests/unit/`, boundary/DB/API tests in `tests/integration/`, critical user journeys in `tests/e2e/`.
2. **Reproduce First:** For bugs, capture exact reproduction steps and write a failing regression test before editing production code.
3. **Fix Root Cause:** Trace the violated invariant across layers, fix it cleanly, and check for sibling occurrences.
4. **Verify:** Run unit, integration, and E2E suites plus lint/type-checks without skipping or weakening assertions.
5. **Report (`docs/06-deployment/testing-report.md`):** Log exact commands, counts, and open risks.

## Verification

- Regression test fails before the fix, passes after, and all relevant suites pass cleanly.

<!-- Project-Specific Extensions: Add project test runners and coverage thresholds below -->
