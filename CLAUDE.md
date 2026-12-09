---
description: How agents write, file and find notes in this vault.
created: 2026-12-08T13:47:09-06:00
modified: 2026-12-09T10:52:00-06:00
type: reference
---

# Narrowleaf vault

Notes for the Narrowleaf project. The full rules are the `obsidian-vault` skill in the Narrowleaf repository, at `.agents/skills/obsidian-vault/SKILL.md`. Read it before changing anything here. In short:

- Every Markdown file opens with `description`, `created`, `modified` and `type`. Archived decision copies retain their original metadata. Timestamps are local date-times with an offset. Bump `modified` on every change.
- Use `Decisions.base` to browse archived copies, `Retrospectives.base` to browse retrospectives and `Improvements.base` to browse the improvement log. Log small recurring problems with the `log-improvement` skill, which updates an existing note before it creates one. The skill’s `build-index.sh` generates the Markdown indexes for other folders.
- Move, rename and delete only through the Obsidian CLI (`obsidian help <command>` first). This overrides the `git mv` note in `~/Vaults/CLAUDE.md`: never `mv`, `rm` or `git mv` here.
- Write and update architecture decisions in the [Narrowleaf code repository](https://github.com/stevekinney/narrowleaf/tree/main/documentation/decisions). Keep working notes in the vault and retrospectives in `Retrospectives/`. File unpolished plans and early ideas in `Grand Plans/`. File other project notes by subject, with `Reference/` as the fallback.
- No tags, inline or in frontmatter. Link with bare `[[Note Title]]`; qualify folder indexes by path.
