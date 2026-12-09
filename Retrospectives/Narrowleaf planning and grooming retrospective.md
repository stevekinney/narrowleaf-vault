---
description: "What slowed the first steel-thread planning and grooming pass, what changed, and what to measure next."
created: 2026-12-08T17:00:13-06:00
modified: 2026-12-09T05:40:06-06:00
type: reference
held-on: 2026-12-08
scope: Steel-thread planning and grooming
decisions:
  - "[[0026 Junior engineer review gates ready]]"
  - "[[0032 Contract before issues]]"
follow-ups:
  - https://github.com/stevekinney/narrowleaf/pull/4
  - https://github.com/stevekinney/narrowleaf/pull/9
  - https://github.com/stevekinney/narrowleaf/pull/11
review-on:
---

# Where our workflow had friction, and what we changed

Written 2026-12-08, after the first day of parallel sessions on Narrowleaf: Conventions, Architecture Stack, MVP Prototype, steel-thread planning, Grooming, Implementation and the screenshot skills.

The findings led to changes in [[0026 Junior engineer review gates ready|decision 0026]] and [[0032 Contract before issues|decision 0032]]. The operating rules live in the repository instructions and skills.

## How we found the friction

We didn't guess. Three things, in order:

1. **We asked every session the same three questions.** What did you have to work out, or hear more than once? What in `CLAUDE.md` is wrong or out of date? What belongs only on this machine? Eight sessions answered. Asking them the same questions made the answers comparable, and a problem that two sessions named separately stood out.
2. **We read the grooming ledger.** The status notes, the review files and the cross-cutting decisions file in `tmp/tickets/` hold every junior-engineer round. We counted rounds per issue and questions per round from them, and the Grooming session added its own account of where the churn came from.
3. **We checked each claim against `main`.** Several suggestions were already out of date. "Nothing is scaffolded yet" had stopped being true. "Every root dependency uses `catalog:`" was never true. A claim that didn't match the repository didn't go into the instructions.

The counts below are approximate. They come from status notes and the tail of each review file, not from a log built for the purpose. We didn't measure time or tokens, so none of the costs below are in hours.

## The friction

### Grooming took six or seven review rounds per issue

**What happened.** The first nine groomed issues each took three or four junior-engineer rounds, then two to four more with a fresh reviewer. The first round raised 13 to 28 questions per issue. Later rounds raised two to eight.

**Why it was slow.** Several causes stacked:

- **No shared contract at the start.** Issues invented names for the same things (functions, routes, context keys), and reviewers asked which name was right. This was the largest cause.
- **Contract edits reopened passed issues.** Once a contract existed, an issue that needed a new name edited it. That reopened issues that had already passed. Examples were `allowedActionOrigins`, the logging fields and the theme's test files. Signatures such as `completeSignIn` and `linkIdentity` changed after other issues had passed.
- **Splits came late.** H, L1, L2, M and I were each split after one to three rounds on the combined issue. Every split rewrote headers and relations in three to six neighbouring drafts.
- **One answer, many issues.** The same question came up in two or three issues before anyone answered it everywhere. Who owns `uuidPattern`? Who builds `addPasskey`? Who provides the `data-slot` hooks that N and M rely on?
- **Library behaviour.** About a third of the questions were about how a pinned library behaves, such as how React Router 8.5.3 treats `.data` URLs. Each needed a source read or a probe, then a rewrite. These were good questions. They were just answered one issue at a time.
- **The fresh reviewer's pass.** It mostly re-asked for precision the first reviewer had accepted, and it added two to four rounds per issue. The owner waived it partway through.
- **Size.** E ran to 767 lines, and H, L2 and J to over 250. Big issues drew more rounds, and their revisers drifted.

Questions that a record already answered were not a big source: about 5 to 10 percent. They showed up when the reviewer hadn't been given the record.

**What we changed.**

- **Contract first.** [[0032 Contract before issues|0032]]: `plan-work` writes and merges a project's contract before any issue is drafted. It holds every shared name, each with the issue that creates it, and the stack facts, each checked against the pinned package. Issues cite its commit, start with a `git grep` against `origin/main`, and never edit it. A missing name goes into a new contract commit that lists the issues it reopens.
- **Split before review.** A draft over about 250 lines, or one that builds more than two screens, is split while planning.
- **One answer, every issue.** `groom-backlog` records a cross-cutting answer once and writes it into every affected draft before any goes back for review.
- **Better questions.** The `junior-engineer` agent now reads the contract and the cited records. It tags each question `answered`, `missing` or `decision`, and only the last two block a pass. It doesn't re-ask a question the draft now answers.
- **A shorter loop.** The fresh second reviewer is now only for issues that touch authorization or isolation ([[0026 Junior engineer review gates ready|0026]], amended).
- **Checks a script can run.** `check-readiness` now runs mechanical checks instead of judging by eye: the contract grep, a merged "Groomed against" commit, no `tmp/` paths, relations that match, and Linear's copy against the draft. Checks that don't apply to an issue (the fast path, or a project without a contract) are reported as not applicable.

**Where it lives.** [Pull request #11](https://github.com/stevekinney/narrowleaf/pull/11). The issue template gained a "Before you start" section, a criterion that the diff doesn't touch the contract, and a "Created by blockers" line. A change to a path made by an issue's own blockers is expected, not staleness.

### Sessions collided on shared files and numbers

**What happened.** Two sessions took the same decision-record number (0013, then 0014 and 0020 again), and five records had to be renumbered with their links fixed. Several sessions edited the mockup canvas at once, and publishes collided. Concurrent revisers edited one contract file and risked lost updates.

**What it cost.** Renumbering and relinking, and a final check that every reviser's contract edits had survived.

**What we changed.** Take a record number from a fresh directory listing right before writing the file. Never reuse a number, and never renumber another session's record. For the canvas: re-read before publishing, publish only your own files against the live version, and merge after a conflict. Nothing prevents two sessions picking the same number in the same minute, so these rules lower the odds without removing them.

**Where it lives.** `CLAUDE.md` and `AGENTS.md`, under "Check the decision records" and "Interface".

### Instructions drifted from the repository

**What happened.** `CLAUDE.md` said "Nothing is scaffolded yet" after NL-1 and NL-3 had merged. It didn't say CI would exist only after NL-5. It said npm after we moved to pnpm. Record names still said `app/` after we chose `application/`.

**What it cost.** Each session had to rediscover the real state, and some followed the stale lines.

**What we changed.** Corrected the lines, and listed every check script by name. We now check suggested wording against `main` before adding it.

**Where it lives.** [Pull request #9](https://github.com/stevekinney/narrowleaf/pull/9), tagged `improved-instructions`.

### Parallel worktrees on one machine

**What happened.** The sessions shared one `.git`, one global `~/.gitignore`, one shell and one set of ports. Things that looked local weren't:

- `lefthook install` in a throwaway worktree rewrites the shared `.git/hooks/pre-commit`.
- `pkill -f vite` stopped other worktrees' dev servers.
- Agent worktrees started from whatever the main checkout had checked out, not from `main`.
- A global ignore rule hid `tmp/README.md`.
- A shell alias made a plain `ls` hang, and the global `pnpm` was 10.x, not 12.
- `pnpm deploy` is a built-in command, so a root script with that name never runs.

**What we changed.** One line each, in `CLAUDE.md` for what any contributor needs, and in the untracked `CLAUDE.local.md` for what is only true on this machine. We also recorded the Vite dependency re-optimization flake and its fix, the `minimumReleaseAgeExclude` step for pins that are too new, and where third-party names go in `eslint.config.ts`.

**Where it lives.** `CLAUDE.md` "Tooling", "Tests" and "Git", and `CLAUDE.local.md`.

### The mockup and the records disagreed

**What happened.** "Build to the canvas" met a decision record that said something else. Record 0016 gives "unsupported browser" and "JavaScript off" one shared message. The canvas shows two. A change to a desktop artboard also left its phone artboard behind.

**What we changed.** The record wins until the owner says otherwise, and the mismatch is raised. A desktop change goes into the phone artboard in the same publish. Pull request #4 amended decision 0016 to match the canvas. A browser without passkey support gets a browser-support message. With JavaScript disabled, the page asks the person to enable JavaScript. [Pull request #4](https://github.com/stevekinney/narrowleaf/pull/4)

## Opportunities for future improvements

- **Verify Linear uploads.** Planning reads every issue back and checks Unicode escapes, code spans and links. Grooming can diff the returned description against the local draft. Measure the time and frequency of these repairs before deciding whether a batch uploader earns its upkeep. A future uploader should prove the round trip against representative Markdown and show each changed issue by identifier.
- **Measure the next planning pass.** Record contract review time, first-round question count, rounds per issue, and how many passed issues reopen. Compare those results to the first steel-thread pass. Separate authorization and isolation issues because they still get a fresh review.
- **Watch for concurrent decision numbering.** A fresh listing and exclusive note creation reduce collisions. If two sessions still choose the same number under different titles, record when it happens and revisit how numbers are assigned.

## Follow-through on December 9

Pull request #11 already merged the contract-first workflow, earlier splits, shared answers, reviewer question categories and restricted fresh review. Pull request #9 corrected the shared instructions. Pull request #4 resolved the sign-in copy mismatch. The older records now point to the scaffolded Worker, storage and authentication paths.

The retrospective and architecture decisions now live in the Narrowleaf vault. Planning opens the decision index before drafting. Grooming records the decision numbers and revision timestamps independently of the repository commit, so pickup can still detect changes. Reviewers get the relevant decision text in their context packet when they lack vault access. The repository's shared project contract still records the names and pinned library behavior that issues build against.

## Running this again

1. Ask every active session the same short questions, and have them reply to one place. Ask for exact wording.
2. Count before you theorize: rounds per issue, questions per round, and which files each fix touched. If the ledger doesn't hold the counts, change what the sessions write down.
3. For each friction, name what happened, what it cost and what changed, and say where the change lives. If you can't point to a place, the fix isn't done.
4. Check every suggestion against the repository before it becomes an instruction.
5. Keep what we haven't fixed, and what would tell us a fix failed, in the same document.
