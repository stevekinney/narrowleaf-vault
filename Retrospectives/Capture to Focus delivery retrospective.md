---
description: "What slowed delivering the Capture to Focus project (NL-54 and NL-58) through a project branch, what we changed, and what we propose."
created: 2026-12-09T15:30:00-06:00
modified: 2026-12-09T15:33:00-06:00
type: reference
held-on: 2026-12-09
scope: Capture to Focus delivery (NL-54, NL-58, project pull request #51)
decisions:
  - "[[0017 Additive transactional schema migrations]]"
  - "[[0026 Junior engineer review gates ready]]"
  - "[[0032 Contract before issues]]"
follow-ups:
review-on:
---

# Where delivering Capture to Focus had friction

Written 2026-12-09, while the project pull request ([#51](https://github.com/stevekinney/narrowleaf/pull/51)) was open and not yet merged. It covers the first project run under [decision 0040](https://github.com/stevekinney/narrowleaf/blob/main/documentation/decisions/0040-agents-merge-into-project-branches-and-the-owner-merges-main.md) (agents merge into `project/**`, the owner merges `main`). That decision and 0039 live only in the repository; the vault keeps copies up to 0032.

Nothing here has changed a skill or a record yet. Every "What we changed" below says what was done for this project only, and each finding ends with a proposal for the owner.

## How we found the friction

1. **Linear.** Every comment on NL-54 and NL-58 and the project's three status updates, read in time order.
2. **GitHub.** The event timeline of [#46](https://github.com/stevekinney/narrowleaf/pull/46), the list of project pull requests, and the review comments on #48, #51 and #52.
3. **This session's transcript**, for what the builders and reviewers did between those events (`~/.claude/projects/-Users-stevekinney--agent-worktrees-claude-narrowleaf-unruffled-herschel-820e7f/16a69528-89be-4ae1-9ab9-c8e30f740400.jsonl`).

Counts are approximate and come from comment and event timestamps, not from a log built for the purpose. We measured no time or tokens. All times are UTC (Linear's comment timestamps and GitHub's event log).

## The friction

### The release path changed four times in about three hours

**What happened.** NL-54 started with an owner exception to 0040: its pull request would go to `main`, be deployed and tagged `first-upgrade`, and only then would the project branch exist ([Started, 18:17 UTC](https://linear.app/lost-gradient/issue/NL-54)). The owner then chose one project branch, and #46 was closed as superseded at 18:48 UTC (PR event log). The NL-54 description was rewritten to say it ships inside the project pull request (the 18:48 and 19:52 UTC "Decision" comments). At 19:53 UTC the owner reopened #46, enabled auto-squash at 19:54 and merged it at 20:00. NL-54's description was rewritten again (the 20:32 UTC "Update"), and at 21:07 UTC the `first-upgrade` tag was waived by the owner and NL-54 moved to Done.

**Why.** Two sessions held related state: one owned NL-54 and its Cloudflare steps, this one owned the project. The owner's decisions came in chat, to whichever session was listening, and each session recorded them in its own comments. The project's "Owner decisions" list, which should have been the one source, wasn't updated for any of it. `deliver-project` also assumes the agent controls when the project branch is created and merged, which stopped being true once the owner merged #46 directly.

**What it cost.** About five conflicting comments on NL-54, two description rewrites, a pull request closed and then merged, an extra `main`-into-project merge ([#49](https://github.com/stevekinney/narrowleaf/pull/49)) once `main` had moved, and a requirement (`first-upgrade`) that ended as a waiver rather than a pass.

**What we changed.** For this project only: the Release path in NL-54 was corrected to match what happened, and the waiver is recorded as a waiver in its own comment, not as a pass.

**Proposed.**
- Record a release-path exception in the project's "Owner decisions", with the date, as the single source, and have every issue comment link to it instead of restating it.
- When another session already owns an issue in the project, `deliver-project` should stop and ask before changing that issue's Linear text. Our first patch to NL-54 failed atomically because the other session had edited it; that was the first sign.

**Where it would live.** `deliver-project` (step 1 and the gotchas) and `documentation/delivery-workflow.md`.

### The project branch couldn't be created from `main`

**What happened.** `deliver-project` step 2 says to push `origin/main:refs/heads/project/<slug>`. GitHub rejected it: "Required status check 'checks' is expected" (GH013). The ruleset on `project/**` requires a check named `checks` on the pushed commit, and `main`'s commit carries `checks / checks`. Only NL-54's branch head had a status named `checks`. We created the branch at that head instead and said so in the Started status update.

**Why.** The project-branch ruleset has `do_not_enforce_on_create: false`, and the check name on `main` comes from a reusable workflow, so the two never match.

**What it cost.** A rejected push, an inspection of both rulesets and a check-run listing, and a branch that starts two commits ahead of `main`. That was harmless here only because those two commits were NL-54's and were about to ship.

**What we changed.** Nothing yet.

**Proposed.** Either set `do_not_enforce_on_create` to true on the project-branch ruleset, or have the skill create the branch from a commit that has `checks`. This needs the owner, since it is a ruleset change.

**Where it would live.** The ruleset "project branches need a pull request and passing checks", and `deliver-project` step 2.

### Stickler caught a real bug after every local check passed

**What happened.** The NL-58 build passed typecheck, lint, format, build, 783 Vitest tests and the full Playwright suite (384 passed). Stickler round 1 on `c464dfb` still found seven departures ([comment, 19:22](https://linear.app/lost-gradient/issue/NL-58)). One was a real behaviour bug: a JavaScript save that hit a server 500 showed the retry form instead of the error page. One was missing proof for the no-JavaScript 503 and the 500 error page. Round 2 on `455c21d` found none.

Three of the seven were differences between the issue's wording and the builder's choices: an `aria-label` where the issue said screen-reader-only text, a `list` prop where it said a target and a label, and skip-link text the issue never mentioned. We kept the code and edited the issue. A fourth was a curly apostrophe: the issue text has `Couldn’t`, I typed the contract file by hand and straightened it, and the builder then "fixed" the code to match my copy.

**Why.** The builder had the issue but not the Stickler contract's checklist, so it wrote tests for the happy path and the failures it thought of. The seven-round grooming had produced about twenty implementation-level bullets ("Details settled in grooming"), and three of them didn't survive contact with the code. And the contract file was transcribed by hand because nothing writes `get_issue`'s description to disk verbatim.

**What it cost.** One extra build round (about fifteen minutes by timestamps, 19:22 to 19:36 UTC for the fix and rerun) and two Stickler runs. Cheap against shipping the 500 bug, but all of it was avoidable by earlier checking.

**What we changed.** For this issue, the three kept choices were written into the issue and recorded as a Decision comment so the next reader isn't surprised.

**Proposed.**
- Write the contract file from the issue by script, verbatim, so wording can't drift in transcription.
- Give the builder the contract file and have it list, per acceptance criterion, the test that proves it before the first push.
- Keep grooming details at the level of behaviour, and leave names and props to the builder.

**Where it would live.** `review-issue` (step 2), `deliver-issue` (step 6), and the grooming template.

### Both issues were stale by the time they were picked up

**What happened.** Both issues were groomed against `8abd99e` and marked Ready around 13:56 UTC. By 18:17 UTC, NL-54's Started comment records it as stale: the deploy script was renamed, a production env block was added, and records 0039 and 0040 landed. NL-58 was stale for the same reasons. NL-54 was re-groomed in three junior-engineer rounds and NL-58 in seven, including a fresh reviewer because it touches isolation ("Junior engineer: passed, 7 rounds, 2026-12-09").

**Why.** Between grooming and pickup `main` took #41, #42, #44 and the delivery-workflow commit `5f4108a`; #43, #45, #47 and #50 landed later. The staleness check works as designed, and a path change makes an issue stale.

**What it cost.** Two re-grooms, ten junior-engineer rounds in total, and, earlier in this session's transcript, the reviewer read a stale draft file twice and the draft had to be re-sent. We didn't count time.

**What we changed.** Nothing structural. The re-groom followed `groom-backlog`.

**Proposed.** Measure before changing anything: how often a Ready issue goes stale between Ready and pickup, and how many of those paths were only touched by unrelated work. If most are, a staleness check that distinguishes "a path I depend on changed" from "a file near mine changed" would save the re-grooms.

**Where it would live.** `check-readiness`, the staleness section.

### Review comments on code the pull request didn't write

**What happened.** Codex flagged the same loader-outage gap on #48 (P2) and on #51 (P1). We filed it as [NL-90](https://linear.app/lost-gradient/issue/NL-90) instead of fixing it in the pull request, at the owner's choice. On #52, which only merges `main` into the project branch, Codex flagged `scripts/grand-planner-guard.sh`, which came in through #43.

**Why.** The review bot reads every pull request against its base, so a pure merge pull request is reviewed for everything it brings in. The first finding was real and applies to the Inbox capture form too, so the right fix was one level above either route.

**What it cost.** Three findings and no code change for any of them. Two got a reply on the thread; the reply to the third (on #52) was blocked by a permission denial and is still unposted.

**What we changed.** Filed NL-90 and replied on the threads where we could, instead of editing unrelated code.

**Proposed.** If merge-only pull requests keep drawing findings about code from other pull requests, exclude `main`-into-project pull requests from the review trigger. One more occurrence would justify it.

## Opportunities for future improvements

- **A project's first pull request should come from `main` plus the first issue.** Doing the first issue before the branch exists is what caused the release-path flip. If `first-upgrade`-style tags are going to be required, say so in the project's "Owner decisions" before the first issue starts.
- **Record the owner's chat decisions in one place the moment they're made.** Four of the five release-path comments were corrections to earlier comments.
- **Try the gallery and video forks again.** They worked: 14 annotated shots (one retaken for a callout over a button) and 8 ElevenLabs-narrated videos. Narration was aligned per step for two of eight; the rest were placed by estimate. Aligning every video per step would remove the main weakness.

## Running this again

1. Read the Linear comments in time order and mark every comment that corrects an earlier one. Count them per issue.
2. Pull the pull request event timeline for each pull request (`gh api repos/<repo>/issues/<n>/events`), because the reopen and merge times don't appear anywhere else.
3. Keep the owner's chat decisions in the project's "Owner decisions" so the next retrospective can compare them to what happened.
4. Say what changed, what is proposed, and where each would live. A proposal with no place to land is not done.
