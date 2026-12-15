---
name: verify-change
description: Before finishing a web change, committing or opening a PR, run the AGENTS.md completion checks (lint, typecheck, build, optional Playwright acceptance), the Core contract snapshot check and the doc link check, and report pass, fail and not-run separately.
---

# Verify a change

This is the execution procedure for AGENTS.md "17. Completion Checklist". `package.json` scripts are the source of truth.

## 1. Scope

```sh
git status --short
git diff --stat origin/main...HEAD
```

`PR_BODY.md` is a local draft and is never committed.

## 2. Static checks

```sh
pnpm lint
pnpm typecheck
pnpm build
```

## 3. Contract

If API integration or `docs/api` changed, run in PowerShell:

```powershell
.\scripts\verify-context-contract-sync.ps1
```

For Core-backed browser flows, `..\..\integration\scripts\verify-contract-sync.ps1 -IncludeWeb` is required before E2E.

## 4. Browser acceptance

`pnpm test:e2e` needs a running Core stack prepared by integration. Run it only when requested or when the change
affects those flows; otherwise report it as not run with the reason.

## 5. Doc links

```sh
python -B scripts/check-doc-links.py --changed   # full check without arguments
```

## 6. Report

List each command as pass, fail (key output) or not run (reason). Do not report unrun checks as passing, and
state any missing backend capability explicitly (AGENTS.md 7).
