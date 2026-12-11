---
description: "pnpm run lint crashes with a heap out-of-memory error on a machine with many agent worktrees, because eslint . lints their checkouts."
created: 2026-12-09T11:55:18-06:00
modified: 2026-12-09T12:35:24-06:00
type: note
status: open
category: tooling
area: local-development
impact: low
intentional: false
occurrences: 2
first-seen: 2026-12-09
last-seen: 2026-12-09
signature: "FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory"
found-in: delivery-workflow
follow-ups: []
resolved-on:
---

# ESLint on the whole repository runs out of memory when agent worktrees exist

## Symptom

`pnpm run lint` (which runs `eslint .`) aborts with exit code 134 and a V8 `JavaScript heap out of memory` error, even with `NODE_OPTIONS=--max-old-space-size=8192`. Linting only the tracked directories passes.

## Evidence

- `pnpm exec eslint .` on the main checkout: heap at about 8 GB, then `Ineffective mark-compacts near heap limit`.
- `pnpm exec eslint scripts applications packages tests linting eslint.config.ts`: 0 errors, 6 `max-lines` warnings in `tests/*.spec.ts`.
- `.claude/worktrees` holds 22 checkouts, 746 MB. `globalIgnores` in `eslint.config.ts` lists build output, `.wrangler/` and `tmp/`, but not `.claude/worktrees/`.

## Suspected cause and possible fix

Confirmed by a triage run on 2026-12-09. `eslint .` descends into `.claude/worktrees/`, which holds 22 real git worktrees (746 MB). ESLint doesn't read `.gitignore`, and typescript-eslint's `projectService` loads all 22 checkouts into one process. A single worktree lints alone in 3.4 s at 4 GB, so no one of them is at fault.

Fix, not yet applied: add `".claude/worktrees/"` to `globalIgnores` in `eslint.config.ts`, next to `"tmp/"`. With the pattern passed on the command line instead, `eslint .` exits 0 in 11 s with 6 warnings and no extra heap.

Not affected: the pre-commit hook lints only staged files, and CI has no worktrees. On this machine, though, `pnpm run lint` can't pass, so the "lint passes locally" gate in `CLAUDE.md` can't be met until this is fixed.

## Log

- 2026-12-09: First seen on `delivery-workflow` while running `pnpm run lint`.
- 2026-12-09: Triaged. The cause is confirmed and the fix is proposed in **Suspected cause and possible fix**. `eslint . --ignore-pattern ".claude/worktrees/**"` passes in 11 s.
- 2026-12-09: Seen again on `nl-54-next-actions-migration` (NL-54) with `pnpm run lint`. Linted tracked files with `git ls-files | xargs eslint` instead: 0 errors, 6 existing `max-lines` warnings.
