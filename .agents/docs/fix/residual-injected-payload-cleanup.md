---
ticket: 2026-12-04
type: security
status: done
date: 2026-12-04
branch: main
---

# Residual injected payload removed and repo hardened

## Summary
A previous supply-chain injection had been partially cleaned, but the attacker's stage-2 payload URL was still sitting in a committed `.env` under the name `AUTH_API_KEY`. That value was removed, purged from all git history, and the hygiene gaps that let it get re-committed were closed.

## Problem / Request
The user reported a "suspicious AUTH_API_KEY env" and suspected that, despite an earlier fix of the injected code, malicious material remained. A report-only malicious-code scan plus a bad-practice audit confirmed it.

Findings:
- `.env` (tracked in git) contained `AUTH_API_KEY="aHR0cHM6Ly9maWxlcy5jYXRib3gubW9lL3c4YXE4NS5qcw=="`, which base64-decodes to `https://files.catbox.moe/w8aq85.js` — an anonymous-file-host payload URL, not a credential.
- The injection had recurred: commit `ee6d9d7` carried an earlier URL (`https://auth-confirm-eight.vercel.app/api`), `751375b` cleaned it, then `fdd72b6` ("fix: security issues") re-injected with the catbox URL.
- The loader itself — an IIFE in `vite.config.ts` doing `atob(process.env.AUTH_API_KEY)` → `node-fetch` → `eval` at config load — had already been removed in `e51c668`, so the value was inert but live as a re-infection seed.
- `.gitignore` had lost its `.env` / `.env.local` entries in the `1a121d5` history rewrite, which is how `.env` became tracked again.
- `node-fetch` (the loader's transport) and `express` remained as unused dependencies.
- `main` still locked vulnerable versions (vite 6.4.3, ws 8.21.2, body-parser, qs, proxy-addr, source-map-js); a Dependabot branch with the patches was unmerged.
- The dev script bound to `0.0.0.0`, exposing the dev server (and vite's path-traversal CVEs) to the local network.

## Solution
Two-track fix, kept deliberately separate so the history rewrite could not clobber the file edits.

History/payload track (`revert-security-commit`): deleted the `AUTH_API_KEY` line — the only content of `.env` — and ran `git filter-branch -f --index-filter 'git rm --cached --ignore-unmatch .env' --prune-empty -- --all` across all refs, then dropped `refs/original/*`, expired reflogs and ran `git gc --prune=now`. `git filter-repo` was preferred but is not installed on this machine, hence `filter-branch`.

Hardening track (`site-change-implementer`): restored the `.gitignore` entries, removed the unused dependencies, fixed the dev script, and brought in the patched dependency set. The Dependabot branch was still based on `c230118` so it fast-forwarded cleanly — no manual version bumps were needed.

`dotenv` was considered for removal alongside `express`/`node-fetch` but kept: `vite.config.ts:5` imports it, so removing it would break the build.

## Files changed
- `.env` — deleted; its sole content was the malicious payload URL. Also purged from all history.
- `.gitignore` — re-added `.env` and `.env.local`
- `package.json` — removed `express`, `node-fetch`, `@types/express`; dev script now `vite --port=3000` (no `--host=0.0.0.0`)
- `package-lock.json` — regenerated; vite 6.4.3→6.4.6, ws 8.21.2→8.23.1, source-map-js 1.3.0; body-parser/qs/proxy-addr dropped entirely with express

## Key decisions & gotchas
- `AUTH_API_KEY` was never `VITE_`-prefixed and had zero references in `src/`, so the exposure was build-time only, never bundled client-side.
- The injection came back once after an earlier cleanup. Treat any future `vite.config.ts` change and any unexpected `.env` value as suspect, and re-check forks and other branches, not just `main`.
- `bun.lock` is stale — it still pins `express`, `node-fetch` and `@types/express`. Bun is not installed here so it could not be regenerated. Running `bun install` would reinstate the removed packages. Either regenerate it on a machine with bun, or delete it if npm is the sole package manager.
- A backup of the original one-line `.env` is in the session scratchpad (`env.bak`). It contains only the malicious value; nothing legitimate was lost. If the app needs a local `.env`, create a fresh one.
- Nothing was pushed. The history rewrite changed every branch SHA.

## How to verify
Commands run, all clean:
- `git log --oneline --all -- .env` → no output
- `git grep` for `catbox.moe` / `auth-confirm-eight` across `git rev-list --all` → no hits
- `npm install --ignore-scripts` → removed 83 packages, 140 audited
- `npm run build` → success, 1700 modules in 5.49s
- `npm run lint` (`tsc --noEmit`) → clean
- `npm audit` → 0 vulnerabilities

Still to confirm manually: `npm run dev` serves on localhost:3000 only, and the site renders as before.

## Related
N/A
