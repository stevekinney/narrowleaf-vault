---
description: The short, repeatable prompts used to commit, merge, check readiness and hand off work, with the situations where each fits.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-09T17:18:00-06:00
type: reference
---

# Prompts for Shipping and Status Checks

Most of the sessions ended with the same handful of one-liners. They work because the repository's instructions already say how to commit, branch and merge. Related: [[Prompts for Worktrees and the MCP Server]].

## Commit and merge

| Situation | Prompt |
| --- | --- |
| Save work in progress | `Commit the working tree changes with a sensible message.` |
| Ship a small change | `Get this into origin/main.` |
| Ship with a clear history | `Get this into origin/main. I want each commit to have a decent message explaining what the issue is.` |
| Ship a pull request when it's green | `Check the PR and merge if it's green.` / `Get this merged into origin/main as soon as it's ready.` |
| Skip the process for a small fix | `Let's fast track this into main.` |
| Hand it off to run unattended | `Drive this into origin/main autonomously.` |
| Several repositories at once | `Get everything into origin/main in both repositories.` |
| Tag a milestone | `Get this into main with the tag initial-infrastructure.`, then `Push the tag.` |
| Merge by number | `Merge #46.` (Ask `What is #46?` first if you've lost track.) |

## Check where things stand

| Situation | Prompt |
| --- | --- |
| Ready for me | `Is this ready for my review?` |
| Tracker accuracy | `Is Linear up to date?` |
| Did it all land | `Did we get all of this into main?` |
| Is it local too | `Is this in main locally too?` |
| What to do next | `Given the current state of this codebase, what should we tackle next?` |
| See the process | `Make a visualization of our intake, grooming, delivery and review process.` |

## Steer a running agent

| Situation | Prompt |
| --- | --- |
| Stop asking me | `Run autonomously.` / `Just go with your recommendations.` |
| Cut the noise | `Skip all that noise.` |
| Wait for a worker | `Tell me the moment the builder finishes.` |
| Show me first | `Before you do anything, show me what this would look like, ask any open questions, and create a visualization so I can see it at a high level.` |
| Don't act yet | `Don't do anything yet; just keep track of these.` |
| Quick fix, no ceremony | `Let's knock these out in one quick PR. We can skip the whole process. Just spin up a worktree.` |

## Ask other sessions

Sessions can be mentioned by name, and the agent reads or messages them:

```text
Talk to the Architecture Stack and MVP Prototype sessions, and write the prompts we used to
a file on my Desktop that I can send to a colleague.
```

```text
Ask every open session whether there's anything we need in CLAUDE.md and CLAUDE.local.md to
support their work. Then make a commit and get it into origin/main.
```
