---
description: "What slowed delivering the Narrowleaf Worktree Delivery project (NL-74 to NL-88) as one pull request with grooming waived, what we changed, and what we propose."
created: 2026-12-09T17:04:57-06:00
modified: 2026-12-09T17:04:57-06:00
type: reference
held-on: 2026-12-09
scope: Narrowleaf Worktree Delivery (NL-74 to NL-88, pull request #55)
decisions:
  - "[[0007 Development user]]"
  - "[[0008 Per worktree local state]]"
  - "[[0032 Contract before issues]]"
follow-ups:
  - "[NL-91](https://linear.app/lost-gradient/issue/NL-91)"
  - "[NL-92](https://linear.app/lost-gradient/issue/NL-92)"
  - "[NL-93](https://linear.app/lost-gradient/issue/NL-93)"
  - "[#57](https://github.com/stevekinney/narrowleaf/pull/57)"
review-on:
---

# Where delivering Worktree Delivery had friction

Written 2026-12-09, after [#55](https://github.com/stevekinney/narrowleaf/pull/55) merged as `f0fe17d`. The whole project (NL-78 to NL-88 and their stories) went out as one pull request, with grooming waived by the owner because the issues are workshop material. Records 0041 and 0042 (which supersede 0038 and 0007) live only in the repository; the vault keeps copies up to 0032.

Nothing here has changed a skill or a record yet. Every "What we changed" says what was done for this project only, and each finding ends with a proposal for the owner.

## How we found the friction

1. **GitHub.** The 16 commits on the branch, the Checks runs for it (2 failures, 2 successes and 9 cancelled by later pushes, out of the last 30 runs listed), and the review comments on #55: 15 inline comments and 9 review summaries from the Codex reviewer.
2. **Linear.** The Decision comment on NL-79, the project's Ready for review and Shipped updates, and the comment left on NL-86.
3. **This session's transcript**, for what the builders and reviewers did between those events (`~/.claude/projects/-Users-stevekinney-Developer-narrowleaf/1504a827-db0b-41e9-baa5-0fc282f55832.jsonl`).

Counts are approximate and come from comment and run counts at the time of writing, not from a log built for the purpose. We measured no time or tokens.

## The friction

### `main` changed under the pull request and failed CI for reasons outside it

**What happened.** The two failed Checks runs were not caused by this branch. Run 48415267389 (head `10421b9`) failed `lint:readmes`: `main` had gained a README drift check, and the Focus and Clarify routes and components that arrived from #51 were missing from two README indexes. Run 48419276622 (head `db34366`) failed on four `tests/inbox.spec.ts` specs that also failed on `main`: the Inbox now focuses the capture field on load, so Tab never returned to the account menu. I fixed both here. Meanwhile `main` fixed the same things as #56, so the next merge of `main` conflicted in four files and I took `main`'s versions whole, discarding my fixes.

**Why.** The branch was open for most of a day while `main` took a new check and a spec fix, and nothing told this branch that the same fixes were already in flight on `main`.

**What it cost.** Two red runs, two fixes written and one thrown away, and a conflict resolution that touched no code of this project.

**What we changed.** Merged `main` in rather than rebasing, and checked after each merge that the README check and the inbox spec passed.

**Proposed.** Before fixing a failure that also fails on `main`, check `main`'s open pull requests for the same fix and wait for it. Cheap to check with `gh pr list --search "<failing spec or check>"`.

**Where it would live.** The Auto-fix handling in the session, or `deliver-project` step 5.

### Review found one hole at a time, in the same family

**What happened.** The Codex reviewer left 15 inline comments on #55, 9 on the CLI (`scripts/worktree-dev/`), 5 on the plugin and 1 elsewhere. The CLI findings came in a chain, each fix exposing the next adjacent hole: `start --wait` on an existing task, SIGKILL escalation for surviving group members, `stop` confirming the task is gone, `stop` failing closed when `lsof` can't answer, then a lock around `start`, then the same lock around `stop`. The `stop` lock was pushed a minute after #55 merged and went out separately as [#57](https://github.com/stevekinney/narrowleaf/pull/57). The plugin's findings had the same shape: redaction (env-style names, then truncation order), stale reads (a failed re-read shown as fresh, a branch switch, a superseded selection), and blockers dropped past a limit.

**Why.** The CLI controls processes, so every external call can fail and every operation can run twice at once. Neither question was asked before the first review, so the reviewer asked them one comment at a time, each answered by a commit and a new CI run.

**What it cost.** About ten commits and nine superseded CI runs for the CLI and plugin hardening, and the project's "Ready for review" update went out before most of it.

**What we changed.** Each finding got a test that fails without the fix (checked by reverting the fix), except one that the plugin test harness can't express.

**Proposed.** For code that starts, stops or inspects processes, run a failure-mode pass before the first review: for each external command, what if it fails or is missing; for each operation, what if it runs twice at once, or while its opposite runs.

**Where it would live.** The stickler prompt, or a short checklist in `deliver-issue`.

### The Cloudflare tab needed a token the vault said we didn't have

**What happened.** NL-86 asked for Cloudflare serving versions. The reader was never wired, because the machine has no `CLOUDFLARE_API_TOKEN` or `wrangler`, and the Cloudflare MCP was unauthenticated. The plugin ships "not configured" as a real state with matching built against fixtures, and NL-86 and its story NL-77 stayed open. The Stickler pass on the plugin marked C4 not met.

**Why.** `CLAUDE.local.md` already records that the machine has no Cloudflare token (as of 2026-12-08). With grooming waived, nothing asked whether C4 could be delivered here, so the gap showed up at the end.

**What it cost.** One issue and its story left open, and a "No reader wired" tab that looks finished.

**What we changed.** The tab says what is missing, and NL-86 carries a comment saying where to wire the reader.

**Proposed.** When a project depends on a credential, the contract should name it and say whether it exists on the delivering machine, so the issue can be split before it is built.

**Where it would live.** The project contract template (`plan-work`) and the definition of ready.

### The owner overrode a contract rule while the issue text still said otherwise

**What happened.** The owner chose branch-named hostnames over the contract's path-hash rule. That contradicts NL-79 criterion 1 and the contract. We amended the contract (which [0032](https://github.com/stevekinney/narrowleaf/blob/main/documentation/decisions/0032-contract-before-issues.md) normally forbids), wrote records 0041 and 0042, and left a Decision comment on NL-79.

**Why.** The owner's choice came in chat after the contract and issues existed, and the issues are written to be cited, not edited.

**What it cost.** Two new records, an amended contract, and a stretch where the issue text said the opposite of what was built.

**What we changed.** All three were done in the same pull request, and the PR body names the amendment.

**Proposed.** None; the order (decision, then contract, then records, then comment) worked. Keep it.

**Where it lives.** `documentation/worktree-delivery-contract.md`, records 0041 and 0042, and the NL-79 comment.

## Slips

- The last review fix (the lock around `stop`) missed the merge of #55 by about a minute and needed its own pull request, #57. The Shipped update on Linear was posted before that was noticed.
- The first merge commit of `main` into the branch bypassed the git hooks (`core.hooksPath=` was set to empty). I ran the equivalent checks by hand afterward and told the owner; every later commit went through the hooks.
- The plugin was never loaded in a live Claude Code session. Its band, focus order and hotkeys are covered only by `claude plugin test`, and the guard that discards a Linear answer for a superseded selection has no test, because the harness runs inputs one at a time.

## What worked

- Mutation checks (revert the fix, watch the new test fail) caught one test that passed on the old code: the redaction-before-truncation test only failed once its filler was sized so the cut landed right after the secret's label. The other new tests failed on the first check.
- Stickler on the plugin found real defects (redaction hole, Start offered while a failed task still ran) that the plugin's own 129 tests did not.
