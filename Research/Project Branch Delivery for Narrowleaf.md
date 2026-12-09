---
description: Research on fast project-branch integration and owner-reviewed releases, with what Narrowleaf adopted in 0040 and what the first pilot showed.
created: 2026-12-09T07:14:35-06:00
modified: 2026-12-09T21:49:41+00:00
type: research
---

# Project Branch Delivery for Narrowleaf

Could we merge a project's issue pull requests into a project branch with bot review and lightweight CI, then require human review and the full suite for merges to main?

Yes. GitHub can apply different merge requirements by target branch. For Narrowleaf, the proposal is to let agents integrate issue pull requests into a branch such as `project/steel-thread`, then have Steve review and personally merge the pull request into `main`. GitHub can enforce the pull request and CI requirements. The owner handoff depends on the shared agent instructions because Steve and the agents use the same GitHub account. 

## Update, December 9, 2026

The proposal is adopted. [Decision 0040](https://github.com/stevekinney/narrowleaf/blob/93e746c96049a2ff3ed04caff399c74519a11e94/documentation/decisions/0040-agents-merge-into-project-branches-and-the-owner-merges-main.md) and [the delivery workflow](https://github.com/stevekinney/narrowleaf/blob/93e746c96049a2ff3ed04caff399c74519a11e94/documentation/delivery-workflow.md) record it. The sections below are the original research, kept as written. Where they differ, the repository is current. Differences:

- **Rulesets exist.** GitHub now has two active rulesets, kept in `.github/rulesets/`. `main` and `project/**` each require a pull request and the `checks` status check. `project/**` also blocks force pushes. The earlier "main is unprotected" finding no longer holds. `checks.yml` runs on pull requests into `main` and `project/**`.
- **No Peanut Gallery merge guard and no bot-review gate.** The agent merges into a project branch only through `scripts/merge-into-project-branch.ts`, which turns on auto-merge. `.claude/settings.json` denies `gh pr merge` and the other merge routes. Codex has no equivalent deny rules. Instead of bot reviews, the `stickler` agent checks each issue's diff against its acceptance criteria before the pull request opens. Fast-path issues skip it.
- **Owner merges everything into `main`.** Issue pull requests squash. The project pull request uses a merge commit.
- **Linear.** An issue in a project is Done when it merges into the project branch. Issue comments are a work log, and project status updates mark milestones.
- **Skills.** `deliver-issue`, `deliver-project`, `review-issue` and `retrospective` carry the workflow.

First pilot: `project/capture-to-focus`. Its pull request #51 into `main` (four commits, 45 files) merged at 21:48 UTC as `93e746c`. The branch needed `main` merged in at least twice: #49 merged, #52 closed unmerged, and #54 was still open after #51 landed. Decision 0040 reopens when a project branch needs `main` merged in more than once, so this trips it.

## What we verified

- On December 9, 2026, GitHub reported `main` as unprotected, with no active rules or repository rulesets. The 12 merged pull requests sampled, #22 through #33, showed only the GitHub Actions `checks` check on their head commits. That sample establishes the observed checks, and we still need to identify the bot and verify its output before making it required. [Narrowleaf pull requests](https://github.com/stevekinney/narrowleaf/pulls?q=is%3Apr+is%3Amerged)
- The inspected `main` revision was `9b37599b9e32b8b9934148f787b6f5fcfbc37728`. The checks workflow targets pull requests into `main` and runs formatting, lint, typecheck, Vitest, and Playwright. The production workflow triggers on pushes to `main` and calls the same checks before deploying. [Checks workflow](https://github.com/stevekinney/narrowleaf/blob/9b37599b9e32b8b9934148f787b6f5fcfbc37728/.github/workflows/checks.yml) · [Deploy workflow](https://github.com/stevekinney/narrowleaf/blob/9b37599b9e32b8b9934148f787b6f5fcfbc37728/.github/workflows/deploy.yml)

## Proposed GitHub workflow

| Pull request target | Before merge | Who merges |
| --- | --- | --- |
| `project/*` | Require a pull request, formatting, lint, typecheck, relevant Vitest tests, passing configured bot reviews on the latest revision, and resolved review threads. Require zero human approvals. | Agent |
| `main` | Require a pull request, the full suite including Playwright against the current base, resolved review threads, and Steve's recorded sign-off on the reviewed revision. | Steve |

Use rulesets and CI triggers scoped to the target branch. A bot that publishes a check can be required by name and expected GitHub App. If a bot publishes a structured comment, Peanut Gallery can verify the expected author, completion state, and commit. Verify how the chosen bot reruns after a push and whether it reviews pull requests targeting project branches. [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · [Required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)

GitHub prohibits pull request authors from approving their own pull requests. Agent-authored pull requests opened under Steve's account have the same author as a pull request Steve opens himself. Under the proposed workflow, Steve records approval of the exact revision and merges personally. The agents stop at handoff and renew it if the reviewed diff changes. GitHub sees the same account in either case, so repository instructions and skill behavior carry the owner-only merge rule. A native required approval would need a second eligible human account. [GitHub approving pull requests](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews)

## Codex, Claude Code, and Linear

- **Repository instructions.** Both `AGENTS.md` and `CLAUDE.md` currently tell agents to branch from `origin/main` and let the Steel Thread's production authorization carry through to the merge. Replace those rules together. Agents fetch the project branch named in Linear, create issue branches from that tip, and explicitly target it. They stop if the target is missing or conflicts with the issue. Standalone work can target `main` and follows the same owner handoff as project releases. The handoff includes the pull request, exact head commit, and verification results. [Codex instructions](https://github.com/stevekinney/narrowleaf/blob/9b37599b9e32b8b9934148f787b6f5fcfbc37728/AGENTS.md#L115) · [Claude Code instructions](https://github.com/stevekinney/narrowleaf/blob/9b37599b9e32b8b9934148f787b6f5fcfbc37728/CLAUDE.md#L107)
- **Shared planning and readiness skills.** Update `plan-work` to record the integration branch and release criteria on the project. Update `groom-backlog`, `check-readiness`, the readiness definition, Linear templates, and decision 0025 to record the delivery branch and its commit and check for drift against that branch. Keep decision 0032's sequence. Steve merges the shared contract to `main` before the project branch is cut from a commit that contains it. The existing `origin/main` contract check still proves that the contract landed. Revise decision 0022 to spell out CI at each boundary while keeping its regression requirements. [Shared Narrowleaf skills](https://github.com/stevekinney/narrowleaf/tree/9b37599b9e32b8b9934148f787b6f5fcfbc37728/.agents/skills) · [Decision records](https://github.com/stevekinney/narrowleaf/tree/9b37599b9e32b8b9934148f787b6f5fcfbc37728/documentation/decisions)
- **Peanut Gallery delivery.** The installed Codex and Claude Code copies of 0.16.1 have identical delivery instructions and merge guard scripts. The guard reads `.peanut-gallery.json` from the target branch's base commit and accepts one `baseBranch` with required checks and bots. Seed the project branch's configuration before the first issue pull request. The proposed delivery instructions use `--check` and `--merge` for project pull requests and `--check` for `main`. The current guard has no owner-only merge mode. Sources in Peanut Gallery 0.16.1 are `skills/delivery/references/guarded-merge.md` and `skills/delivery/scripts/merge-guard.ts`.
- **Linear closeout.** Link each issue to its own pull request and give the project a release issue linked to the final pull request. An implementation issue can finish at project integration and unblock the next issue. Work that needs production depends on the release issue, which closes after live verification. Linear supports automation by pull request target branch. Check the team's actual rules before changing any status automation. [Linear GitHub integration](https://linear.app/docs/github-integration) · [Steel Thread project](https://linear.app/lost-gradient/project/steel-thread-a61b84fdb7f6)

## Pilot and open questions

Pick one project whose cumulative diff fits a single review session. The trade-off is fewer interruptions and repeated full CI runs in exchange for a larger final review and more chances for the branch to drift from `main`.

Run these checks with both agents before adopting the workflow:

- A passing issue pull request can merge into the registered project branch, and Linear records completion at the integration boundary.
- A missing or stale bot result or an unresolved review thread blocks the project merge.
- A green pull request into `main` yields an owner handoff. When the reviewed diff changes, the handoff is renewed. The release stays open until the matching production deployment is verified.

The project, bot, and exact lightweight test commands are still to be chosen. The pilot also needs to confirm how the integration branch is seeded and kept current with `main`, and which Linear events should update issue status.
