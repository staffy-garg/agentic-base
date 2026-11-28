# Deployment Plan

> **Phase:** 06 – Deployment  
> **Owner Agent:** `orchestrator`  
> **Skill:** `.agents/skills/deployment/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Environments

| Environment | Purpose | URL / Host | Deployment Trigger | Approval Required |
| :--- | :--- | :--- | :--- | :--- |
| Local | Developer & agent verification | `localhost` | Manual | No |
| Staging | Pre-production integration & QA | `<TBD>` | Merge to main | No |
| Production | Live user traffic | `<TBD>` | Tagged release / manual gate | **Yes (Human)** |

## 2. CI/CD Pipeline Stages

1. Lint & Format Check
2. Static Type Check
3. Unit & Integration Tests
4. Dependency & Security Scan
5. Build Artifact / Container
6. Database Migration (staging -> verified -> production)
7. Deploy & Post-Deploy Smoke Tests

## 3. Pre-Deployment Checklist

- [ ] All release-gate tests pass (`docs/06-deployment/testing-report.md`)
- [ ] Security review signed off (`Critical`/`High` = 0)
- [ ] Production environment variables & secrets verified
- [ ] Database backup taken prior to schema migrations
- [ ] Human release approval granted

## 4. Rollback Procedure

1. `<Revert traffic / redeploy previous known-good release tag>`
2. `<Execute tested downward migration or restore pre-deploy snapshot if schema changed>`
3. `<Verify health checks and notify stakeholders>`
