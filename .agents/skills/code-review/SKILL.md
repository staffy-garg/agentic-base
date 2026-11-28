---
name: code-review
description: >-
  Use this skill when reviewing diffs, completed tasks, or pull requests for
  correctness, architecture compliance, security, tests, and doc sync.
---

# Code Review

Generic checklist for reviewing changes before tasks or milestones are marked complete.

## Steps

1. **Correctness & Edge Cases:** Verify task acceptance criteria, null/empty/boundary handling, error propagation, and concurrency safety.
2. **Architecture & Cleanliness:** Confirm layer boundaries, no duplicated logic, clear naming, and strict input validation.
3. **Security Check:** Audit for hardcoded secrets, missing authn/authz, injection risks, and sensitive data in logs.
4. **Tests & Docs:** Confirm automated tests cover new/negative paths, pass locally, and `docs/` / `.env.example` stay synchronized.
5. **Report Findings:** List issues by severity (`Blocker`, `Major`, `Minor`, `Nit`) with file paths, line numbers, rationale, and fix.

## Verification

- All `Blocker` and `Major` items are resolved and checks re-pass after the final edit.

<!-- Project-Specific Extensions: Add team PR checklist or compliance gates below -->
