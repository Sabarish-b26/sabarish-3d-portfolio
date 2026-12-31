# Security Policy

## Supported Versions

Only the latest commit on `main` receives security updates.

## Reporting a Vulnerability

Please report security issues privately through **GitHub Security Advisories** under the repository's **Security** tab instead of opening a public issue. Include affected files, reproduction steps, and potential impact.

## Static Portfolio Security Notes

- Never commit `.env*` files, API tokens, or personal credentials (`dist/`, `test-results/`, and `*.tsbuildinfo` are excluded via `.gitignore`).
- If wiring `ContactSection` to a live form service or backend, keep server secrets on the backend and validate inputs server-side.
- Keep dependencies updated via Dependabot PRs and verify CI (`npm run lint`, `npm run typecheck`, `npm test`, `npm run build`).
