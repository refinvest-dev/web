---
name: project-status
description: Summarize web progress from recent merges, the FSD structure under src/, and the Core contract snapshot, flagging screens or API operations that are missing or out of sync. Use for progress questions or before choosing the next Web task.
---

# Project status

## 1. Git evidence

```sh
git fetch -q origin
git log origin/main --merges --date=short --format='%ad %s' -20
git status --short
```

## 2. Sources

- `ARCHITECTURE.md`: current FSD layers and boundaries
- `src/` pages, widgets, features and entities: implemented screens and operations
- `docs/api/`: Core contract snapshot used by Web; compare with `../../context/openapi/core-api.yaml`
- Product policy adoption: `../../context/AGENTS.md` policy index

## 3. Report

| Area / screen | Implemented in Web | Backend contract available | Acceptance evidence | Gaps |
|---|---|---|---|---|

Separate implemented UI from verified browser acceptance. Do not count files as progress.
