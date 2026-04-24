# Deploy Decision Log — PRISM quote-preview v1

**Date**: 2026-04-24
**Task**: Deploy quote-preview to live public URL for Sunday 2026-04-26 Unconference
**ANVIL**: ⚙️

---

## Platform Decision: GitHub Pages

### Options considered

| Platform | Pros | Cons | Decision |
|----------|------|------|----------|
| **GitHub Pages** | No external signup, free, integrated with existing repo, fast setup | Requires `base` path in vite.config (one line) | ✅ **Chosen** |
| Cloudflare Pages | Better DX, preview URLs, no base path needed | External account signup required | Deferred to v2 |
| Vercel | Excellent Svelte support, preview URLs per PR | External account signup required | Deferred to v2 |
| Netlify | Mature, preview URLs | External account signup required | Deferred to v2 |

### Rationale

T-2 days to Sunday. Subtraction principle: fastest path with least friction. GitHub Pages required zero new accounts — Palm already has GitHub authenticated. The one tradeoff (adding `base` to vite.config) is a 1-line conditional change that doesn't affect dev workflow.

Alternative platforms (CF Pages / Vercel) offer better DX for v2 when preview-per-PR matters. Not Sunday's constraint.

---

## What ships in v1

**PR**: https://github.com/brightverse-solution/prism-oracle/pull/1
**Live URL** (after merge): https://brightverse-solution.github.io/prism-oracle/
**Pages enabled**: 2026-04-24 via `build_type: workflow` (GitHub Actions)

### Files changed in prism-oracle

1. `.github/workflows/deploy.yml` — new file
   - On PR to main: build + typecheck + test (no deploy)
   - On push to main: build + deploy to GitHub Pages

2. `tools/quote-preview/vite.config.ts` — 1 line added
   - `base: process.env.GITHUB_ACTIONS ? '/prism-oracle/' : '/'`
   - Dev: unchanged. CI: correct sub-path for Pages.

### Why the base change was necessary

GitHub Pages serves from `https://brightverse-solution.github.io/prism-oracle/` (not origin root). Without `base: '/prism-oracle/'`, Vite bundles asset URLs as `/assets/...` — browser resolves against origin root → CSS/JS 404.

---

## Deferred (Name + Scope)

**ExcelJS bundle size**: ~300 kB gzipped (Vite warning: chunk > 500 kB)
- **Scope**: v2 — dynamic import() for ExcelJS, lazy-load on first file drop
- **Defer**: Not Sunday's problem. Page loads fine. Flagged in letter to PRISM.

**Platform upgrade**: Cloudflare Pages or Vercel for preview-per-PR workflow
- **Scope**: v2 — when the team needs per-branch preview URLs
- **Defer**: After Sunday demo validates the URL approach

---

## Workflow design notes

Minimal jobs:
- `build` job: `contents: read` permission only
- `deploy` job: `pages: write` + `id-token: write` — only runs on main push

Concurrency: `cancel-in-progress: true` — avoids stale deploys stacking up on rapid pushes.

`--frozen-lockfile` on install: ensures reproducible builds from `bun.lock`.
