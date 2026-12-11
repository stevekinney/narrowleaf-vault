---
description: Polished prompts for the delivery, Stickler review, retrospective, improvement-log, Grand Planner and Obsidian vault skills and agents.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-09T17:18:00-06:00
type: reference
---

# Prompts for Delivery and Review Skills

Run on 8 and 9 December. Previous stage: [[Prompts for Linear Intake and Grooming]]. Related: [[Prompts for Evidence Galleries and Walkthroughs]].

## Plan the delivery process (show me first)

This prompt designed the delivery skills, the Stickler agent and the branch rules. It was paired with a request to show the design and ask questions before building anything.

```text
We've built the part where we plan work and get it into Linear. Now I want skills and a
sub-agent for delivering that work and reviewing it before a pull request.

- Work log. As work moves through, use Linear comments for major milestones and hurdles,
  so each issue has a work log. Use project statuses for major events and forward
  progress, so the project gives a high-level view.
- Stickler. A sub-agent that, before any PR opens, reads the issue and its acceptance
  criteria and objectively tests whether the work meets them. Suggest a model and effort
  level for it, or whether the main agent should decide.
- Small problems. For warnings and other minor errors, use the log-improvement skill we
  recently merged into main.
- Retrospectives. For any body of work larger than one Linear ticket, look at the session
  logs and decide whether it needs a retrospective in the Obsidian vault.
- Branching. Individual tasks open PRs against main. Projects use a project branch that
  all their issues merge into. Set up the settings and rules so merges to main need my
  approval, while merges into project branches can be done autonomously by the agent.
```

```text
Before you do anything, show me what this would look like, ask any open questions, and
create a visualization so I can see it at a high level.
```

Then: `Yes, apply them.`

## The improvement log

```text
Add to the log-improvement skill:

1. Check for existing improvement logs first. If one matches, update its occurrence count
   and details before creating a fresh one, so we avoid duplicates.
2. Add a boolean for "no, this isn't something we want to improve". If we come across it
   again, we'll know it's already been rejected and is intentional.
```

Then: `Yes, build it.`, `Get everything into origin/main in both repositories.` and `Check the PR and merge if it's green.`

When an ESLint run crashed from memory pressure: `Spin up an agent to triage this, then log the improvement in Obsidian.`

## The Grand Planner agent

```text
Create a sub-agent called Grand Planner. It can read and write Linear, read GitHub and read
the entire project, but it can't write to the project or merge pull requests. It can write
to our Obsidian vault when it's doing research, and read from the vault. Always use Opus,
at extra-high effort.
```

## The Obsidian vault skill

```text
Create a skill called Obsidian Vault. It governs how we work in the Narrowleaf vault:

- Use the Obsidian CLI. Before any move or remove, read the CLI's help to learn all of its
  functionality and the cases we need to consider.
- In every folder, put a +index.md that lists the title and description of each file.
- Every file has YAML front matter with created and modified dates, a description (which
  feeds the index) and anything else worth standardizing.
- Do a research spike with web search on best practices for a second brain in Obsidian.
  Propose things I haven't thought of, using AskUserQuestion, and I'll rule on them.
- Optimize for making writing incredibly quick, and for making it easy to find the files
  we need to read or write.
- Create a CLAUDE.local.md, not checked in, with the path to this vault, since that path is
  specific to my machine. When I say "put this in my second brain", that's the vault to
  use, through this skill.
```

## Reviewing a finished body of work

```text
Get the project branch fully ready to merge to main, but don't merge it to main.
```

```text
Can we get all of this into one project branch, please?
```

Closing out: `Let's do the retrospective now.` Several of these were asked in a project session after the work was built, as `Is it ready for my review?` and `Is Linear up to date?`.
