# Claude Code entry point

@AGENTS.md

## Claude Code specifics

`AGENTS.md` above is the single instruction source shared with Codex. Rules, architecture and design live in
`AGENTS.md`, `ARCHITECTURE.md` and `DESIGN.md`; do not copy them into this file or `.claude/`. This file covers
Claude Code tool differences only. Record project facts and decisions in repository docs, not in Claude's auto
memory, which Codex cannot read.

### Navigation

- Read `ARCHITECTURE.md` (FSD boundaries) and `DESIGN.md` (design system) before changing UI or structure.
- Backend contract: `../../context/openapi/core-api.yaml` first; Core controllers and DTOs under `../../api/refinvest`
  are read-only references. Never call Compute directly from Web.
- Next.js 16 differs from training data: check `node_modules/next/dist/docs/` before using a Next.js API (see the
  managed block at the end of `AGENTS.md`).

### Commands

- Package manager is pnpm: `pnpm lint`, `pnpm typecheck`, `pnpm build`, `pnpm test:e2e` (Playwright, needs a running stack).
- Run long builds and E2E in the background and read the result.
- `next dev` maintains the Next.js block in `AGENTS.md`; leave that block as written.

### Shared procedures (skills)

`.agents/skills/<name>/SKILL.md` is the procedure source shared with Codex; `.claude/skills/<name>/` holds thin wrappers.

- `/verify-change`: run lint, typecheck, build, contract sync and doc link checks; report pass/fail/not run separately.
- `/project-status`: summarize recent merges and Web feature coverage against the backend contract.

### Windows shell

- Docs are UTF-8 without BOM. Windows PowerShell 5.1 `Get-Content`/`Set-Content` defaults garble Korean text;
  use the Read/Grep tools or Bash, or pass `-Encoding utf8`.
- The working tree uses CRLF and the index LF (`core.autocrlf=true`). Do not produce line-ending-only diffs.
