---
description: Polished prompts for setting naming and lint rules, Lefthook, pnpm, CLAUDE.md, and the documentation of the workflow itself.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-11T11:09:11-07:00
type: reference
---

# Prompts for Conventions and Agent Instructions

Run on 8 December, mostly in a "Conventions" session and a "CLAUDE.md work instructions" session. Previous stage: [[Prompts for Mockups and Design Review]]. Next: [[Prompts for Linear Intake and Grooming]].

## Set the ground rules

```text
Let's define the ground rules and conventions for this codebase, and then work out which
ESLint rules and other checks we need to catch an agent that deviates from them.

My pet peeves:
- File names are kebab-case.
- Full words, not abbreviations. "documentation" and "application", never "docs" or "app".

Ask me about any other rule that fits this theme.
```

## Lint limits that keep code readable

```text
More rules to set up:

- An ESLint rule that files can't exceed 600 lines of code, not counting blank lines and
  comments. Warn at 400.
- A rule that stops an agent from naming files with -2, -legacy, -old or anything like
  that. Replace the file instead.
- Cyclomatic complexity can't be higher than 10.
- Any other rule that keeps this code from becoming hard to read.

Spec these out. If you have ideas for additional rules on this theme that we haven't
considered, ask me with AskUserQuestion.
```

## Enforce it on every commit

```text
Set up Lefthook for our Git hooks, so that linting, Prettier and formatting all run on
every commit.
```

Followed by:

```text
Install ESLint now. Check every rule against throwaway files that break it on purpose,
then delete them.
```

## Write the agent instructions

Run in a session that could read the architecture, conventions and mockup sessions.

```text
Coordinate across the Conventions, Architecture Stack and MVP Prototype sessions, and the
preferences I expressed in each of them, to write a set of instructions in CLAUDE.md that
defines how we work going forward. Keep AGENTS.md in step.

If you notice anything we haven't covered, ask me with AskUserQuestion and give a
recommendation. Add a standing order that says the same thing: when something isn't
settled, ask instead of guessing.
```

Two corrections that came back as comments on the first draft:

```text
Change app/ to application/ in the decision records that mention it.
```

```text
Write records for the source layout, for pnpm with exact version pins, and for the testing
rule. We use pnpm, and we pin every dependency.
```

Then `Yes, switch to pnpm.` When pnpm itself broke on the machine, the fix was a one-line prompt: `pnpm failed because the pnpm 12 binary under ~/Library/pnpm/.tools is missing or broken. Let's fix pnpm.`

## Ask every session what the instructions are missing

```text
Ask every open session whether there's anything we need in CLAUDE.md and CLAUDE.local.md
to better support their work. Then make a commit and get it into origin/main.

Review the logs from our initial grooming and junior-engineer review pass, and suggest how
to streamline that process with less churn. Check in with the Grooming session.

Make sure CLAUDE.local.md and ./tmp are in .gitignore.

If we need additional skills, or changes to existing ones, propose them now.

Tag the commit improved-instructions and push the tag.
```

## Write down how the workflow was fixed

```text
Add a document to ./documentation about how we found the friction in our workflow: what
the friction was, how it was slowing us down, and what we did to fix it.
```

## Collect the prompts themselves

```text
Work across all of the open sessions on this project. Have each tell you every prompt we
used to reach our initial setup. Add a documentation/prompts directory and put generalized
versions of all of these example prompts in it. Include the prompt that generated this
one too.
```

```text
Include this prompt too.
```

Each session was asked for its prompts verbatim and in order, with one line on what each produced and the questions it asked along the way. Then the prompts were generalized: project names, versions and paths replaced with placeholders, keeping the shape of the request.

Then: `Get this into main with the tag initial-infrastructure.`

## Decide what's next

```text
We're building our version of Narrowleaf as part of the agentic engineering course.
Given the current state of this codebase, what should we tackle next?
```
