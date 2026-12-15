---
paths:
  - "src/**"
  - "tests/**"
---

# Working on frontend code

The rules live in AGENTS.md, `ARCHITECTURE.md` and `DESIGN.md`; do not copy them here.

- Layers and dependency boundaries: `ARCHITECTURE.md`, AGENTS.md 3-5
- API and server state: AGENTS.md 6-7. Inspect the backend contract first and never invent endpoints or fields.
- Components and design system: AGENTS.md 8, 11-12 and `DESIGN.md`
- Next.js APIs: check `node_modules/next/dist/docs/` first (managed block at the end of AGENTS.md)
- After editing: `/verify-change` (lint, typecheck, build)
