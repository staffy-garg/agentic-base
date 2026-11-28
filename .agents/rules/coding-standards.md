---
trigger: always_on
---

# Coding Standards

Generic coding standards for any stack. Expand with language-specific tooling and style rules per project.

- **Clarity:** Use descriptive names, small single-purpose functions, shallow nesting, and early returns.
- **No Duplication:** Extract shared logic into reusable modules/helpers; handle variants via data/tables rather than repeated branches.
- **Type & Boundary Safety:** Use strict typing where supported and validate all external inputs (requests, files, CLI args, env vars) at system boundaries.
- **Error Handling:** Never swallow errors silently; catch explicitly, preserve context, and fail cleanly.
- **Documentation:** Add concise docstrings to public APIs; comment the non-obvious *why*, not the *what*. Preserve unrelated comments.
- **Config & Tooling:** Keep config in validated env vars (documented in `.env.example`) and pass the project's formatter and linter with zero warnings.

<!-- Project-Specific Extensions: Add language/framework rules below -->
