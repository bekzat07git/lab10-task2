# AI_REPORT (Lab 10.2)

## Tool used
- Cursor coding agent (edits + local verification).

## Prompts (high level)
- “Сделай Lab 10.2: production build, Vercel config, и GitHub Actions CI для Todo application.”

## What was implemented
- `vite.config.ts` with production build settings.
- `.env.production` (example env vars for the app).
- `vercel.json` (build command + SPA rewrite + cache headers).
- `.github/workflows/ci.yml` (runs tests with coverage, then build).
- Added Jest config files in order to run unit tests.

## Verification
- `npm test -- --coverage` passed.
- `npm run build` passed.

