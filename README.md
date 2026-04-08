# Lab 10.2 — Deployment Setup (Vercel) + CI

**Student Name:** ____________________  
**Student ID:** ______________________  
**Date:** 03.04.2026  

## Run locally
```bash
npm install
npm test -- --coverage
npm run build
```

## Production build (Vite)
- `vite.config.ts` creates production build into `dist/` and optimizes vendor chunk.
- Environment: `.env.production`
- Ignored files: `.gitignore` includes `.env*` and `coverage/`.

## Vercel config
- `vercel.json` points Vercel to build `dist/` and uses SPA rewrite to `index.html`.

Deployment commands from the assignment (optional, run manually):
```bash
vercel login
vercel
```

## GitHub Actions CI
- Workflow: `.github/workflows/ci.yml`
- It runs `npm test -- --coverage` and then `npm run build`.

## Live URL
- Provide your deployed app URL here: `https://...`

