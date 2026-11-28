# Security Architecture

> **Phase:** 04 – Technical Architecture  
> **Owner Agent:** `security-reviewer`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Threat Model & Trust Boundaries

- **Assets to Protect:** `<User credentials, PII, financial records, API keys, tenant data>`
- **Trust Boundaries:** `<Public Internet -> Edge/API Gateway -> Backend Services -> Database / External APIs>`
- **Top Threats (STRIDE):** `<Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege>`

## 2. Authentication & Authorization Design

- **Authentication:** `<Password hashing (Argon2/bcrypt), MFA, OAuth/OIDC, token TTL & rotation>`
- **Authorization:** `<RBAC / ABAC model, tenant isolation, server-side ownership checks>`

## 3. Data Protection & Secrets Management

- **In Transit:** `<TLS 1.2+/1.3, HSTS>`
- **At Rest:** `<Encrypted storage, sensitive field encryption/hashing, backup encryption>`
- **Secrets:** `<Managed secret store / env injection, zero secrets in VCS or logs>`

## 4. Application & Infrastructure Controls

- `<Input validation, rate limiting, CORS/CSRF/CSP policies, dependency scanning, audit logging>`

## 5. Sign-Off

- [ ] Approved by Security Reviewer & Human Lead
