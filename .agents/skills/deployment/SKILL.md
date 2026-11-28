---
name: deployment
description: >-
  Use this skill when configuring CI/CD, environments, monitoring, and release
  or maintenance plans in docs/06-deployment/.
---

# Deployment

Generic procedure for shipping verified releases and maintaining production reliability.

## Steps

1. **Verify Config & Secrets:** Reconcile `.env.example` with environment variables, secret stores, TLS, and least-privilege permissions.
2. **Plan Release (`docs/06-deployment/deployment-plan.md`):** Define CI/CD stages (lint, type-check, test, scan, build, migrate, deploy, smoke test) and rollback steps.
3. **Set Up Observability:** Ensure health endpoints, structured logging, metrics/alerts, and error tracking are active.
4. **Plan Maintenance (`docs/06-deployment/maintenance-plan.md`):** Document backup/restore cadence, CVE patching, and incident response.
5. **Approval & Smoke Check:** Obtain human approval for production release, deploy, and verify post-deploy smoke checks.

## Verification

- CI/CD pipeline passes end-to-end, rollback steps are documented, and post-deploy health checks pass.

<!-- Project-Specific Extensions: Add cloud provider, container, or CI/CD specifics below -->
