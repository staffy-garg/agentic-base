---
trigger: always_on
---

# Security Rules

Generic baseline security controls. Expand with compliance and domain-specific requirements per project.

- **Secrets:** Never commit secrets, keys, tokens, or `.env` files. Document only variable names/placeholders in `.env.example` and never log sensitive data.
- **AuthN & AuthZ:** Deny by default; enforce authentication and resource-level authorization server-side on every protected endpoint.
- **Input & Injection Safety:** Validate all untrusted inputs at boundaries; use parameterized queries/ORMs and output encoding to prevent SQLi, XSS, SSRF, and command injection.
- **Crypto & Transport:** Use vetted libraries for hashing/encryption and enforce TLS, strict CORS, CSRF protection, and secure cookies/headers where applicable.
- **Supply Chain & Least Privilege:** Pin dependencies via lockfiles, audit for CVEs, and grant minimal permissions to runtime roles and tokens.
- **Security Gate:** Require `security-reviewer` sign-off on auth, permissions, payments, and sensitive data changes.

<!-- Project-Specific Extensions: Add project security/compliance rules below -->
