---
name: requirements-analysis
description: >-
  Use this skill when performing project discovery or authoring and updating
  BRD, PRD, FRD, user stories, and use cases in docs/01-discovery/ and
  docs/02-requirements/.
---

# Requirements Analysis

Generic procedure for turning an idea into testable requirements before design and architecture.

## Steps

1. **Discovery (`docs/01-discovery/project-discovery.md`):** Define problem, solution, target users, business goals, core features, and MVP scope (in vs. out).
2. **Business & Product Specs (`BRD.md`, `PRD.md`):** Capture objectives, KPIs, stakeholders, feature priorities (`P0`/`P1`/`P2`), and measurable NFRs.
3. **Functional Spec (`FRD.md`):** Assign `FR-001...` IDs with inputs, validations, business rules, state transitions, and error handling.
4. **Stories & Use Cases (`user-stories.md`, `use-cases.md`):** Write `Given / When / Then` acceptance criteria and main/alternate/exception flows mapped to `FR-*` IDs.
5. **Approval Gate:** Flag unknowns as `ASSUMPTION` and get human sign-off before UI/UX and architecture.

## Verification

- Every MVP feature maps to `FR-*`, user stories, and use cases with measurable criteria.

<!-- Project-Specific Extensions: Add domain compliance or stakeholder workflows below -->
