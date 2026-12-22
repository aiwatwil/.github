# Contributing

This organization belongs to **aiwatwil**, a small studio. Most repositories are private and maintained by the team; external contributions are welcome wherever a repository is public.

## How we work

- Work through a **feature branch** and open a **pull request** — do not push directly to `main`.
- Branch prefix: `bart/…`, `sven/…` or `agent/<topic>`.
- **English** commits and PR descriptions, and the entire code layer is in English; only end-user-facing site content stays in Dutch.
- Keep changes small and reviewable.

## Quality & security

- **Never** commit secrets (`.env`, `.dev.vars`, tokens, keys, credentials). Our code repositories run `gitleaks` as a pre-commit hook and in CI — a leak fails the build.
- Accidentally committed a secret? **Rotate or revoke it.** Removing the line is not enough: git remembers the history.
- **Mock-first:** nothing against real customer endpoints before sign-off.

Also see the repository-specific `AGENTS.md` (ground rules) and `docs/status.md` (latest state) where present.
