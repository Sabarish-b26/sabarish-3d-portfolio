# Contributing to Sabarish 3D Portfolio

Thanks for checking out the project! Follow these guidelines when making changes.

## Local Setup

```bash
npm ci
npm run dev
```

Use Node.js **22.22+** or **24.x** LTS to match the engine requirements in `package-lock.json` (`vite`, `vitest`, `eslint`, `jsdom`).

## Code Conventions

- Keep profile copy, projects, skills, and education data centralized in `src/data/portfolio.ts` with matching types in `src/types/portfolio.ts`.
- Follow `.editorconfig` formatting defaults (UTF-8, LF, 2 spaces, trailing newline).
- Ensure interactive components preserve keyboard navigation, `aria-*` states, and `prefers-reduced-motion` support.
- Avoid committing `.env*`, `dist/`, `test-results/`, or `*.tsbuildinfo` files (ignored via `.gitignore`).

## Verification Before Opening a PR

Run the same checks enforced by `.github/workflows/ci.yml`:

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

For browser and WebGL visual verification, run `npm run test:e2e` locally (uses local `chrome`/`msedge` channels).
