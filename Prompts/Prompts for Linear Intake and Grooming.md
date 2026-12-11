---
description: Polished prompts for the Linear team, the definition of ready, the junior-engineer reviewer, grooming skills, the small-issue fast path and choosing the smallest first slice.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-09T17:18:00-06:00
type: reference
---

# Prompts for Linear Intake and Grooming

Run on 8 and 9 December, mostly in the "Grooming" and "Steel thread" sessions. Previous stage: [[Prompts for Conventions and Agent Instructions]]. Next: [[Prompts for Delivery and Review Skills]].

## Create the team

```text
Create a team in Linear to track all of this work, under the Engineering team. We'll use
it to create tickets that stay in Backlog until they're ready.
```

## Define ready

```text
Let's work out what it means for an issue, and for a project, to be ready to work on. New
issues start in Backlog. When we believe one is ready, it moves to Ready.

An issue is ready when it has:
- a concrete user story that Playwright can fully test;
- requirements and acceptance criteria that must be met for it to count as done;
- a link or screenshot of any prototype that informed it;
- its blocking and blocked-by relationships.

When we groom an issue, record the commit on main that the research was based on, and the
date. When we pick it up, look at the commits since then to see whether the research still
holds. If files it relies on have changed or moved, do a quick re-evaluation.

While grooming, use AskUserQuestion to settle everything as we go. If I've missed anything
in this definition, use AskUserQuestion to settle that too.
```

Then: `Yes, accept it.`

## Create the junior-engineer reviewer

```text
Define a sub-agent called junior-engineer. It takes a draft ticket that the grooming agent
believes is ready and asks every question about anything unclear, or anything the builder
would have to figure out alone.

The test is whether a builder could effectively one-shot the ticket with only what's
written: confident that everything is laid out and defined, even using a smaller model
such as Sonnet or Haiku, without referring back or asking more questions.

Build the grooming skill so it loops with junior-engineer and stays blocked until it says
the issue (1) meets our definition of ready and (2) has all the information it would need.

If other decisions or questions come up, work through them with AskUserQuestion. When
you're done, create another visualization showing the ticket review flow and what it takes
to get into Linear.
```

## Skills for planning, checking and grooming

```text
Set up skills for the following:

1. Breaking a body of work into Linear tickets.
2. Evaluating whether a given ticket is ready.
3. Going through all the ungroomed tickets and grooming them until they're ready.

For a project, define the high-level thing it achieves, why it matters and where it falls
in the sequence. Use milestones, and set blocking and blocked-by relationships when you
define the tickets.
```

## Groom everything

```text
Go through the MVP Prototype, Architecture Stack and Conventions sessions, and groom all
the tickets into Ready in Linear. Use AskUserQuestion, with recommendations, for any
decision you need from me. junior-engineer has to approve each one.
```

Follow-ups while it ran: `Just go with your recommendations.` and `Get the 12 that are ready into Linear.`

## Let small issues skip the full process

```text
In the grooming skill, add a quick classification using Jev: is this just a copy change,
a dependency addition or some other small tweak? If so, it shouldn't go through the full
definition-of-ready process. Working with junior-engineer, put an approval stamp on the
issue saying it was small enough to skip that process, and then skip the whole thing.
```

A second pass the next day:

```text
Look at our grooming and intake skills and agents. We have a fast track for small issues
after the Jev classification. Let's also support a fast-track label in Linear that we can
apply during grooming, so we can check it programmatically and skip the longer review
process on the way in.
```

The TypeSafe skill that provides Jev was installed first:

```text
Install the TypeSafe skill. In Claude Code, run
`claude plugin marketplace add typesafe-ai/skills`, then
`claude plugin install typesafe@typesafe-ai`. Use one installation method. Then use the
TypeSafe skill when working on this project.
```

## Find the smallest useful slice

```text
Looking at the Steel thread project in Linear, what is the smallest body of work we need
to ship to see something meaningful on the screen?
```

```text
Create a prompt that takes the steel-thread project and the smallest number of tickets
needed to get something useful on screen. We should be able to send it to production and
kick the tires on it. The prompt should orchestrate a team of sub-agents, parallelize as
much of the work as possible, and start dependent tickets as their blockers resolve, until
the first body of work is done.
```

That prompt is the first-slice lead: [[Prompt for the First Slice Lead]].

```text
Make me a visualization of the dependency graph of these tickets, so I can see how the
work will ship.
```
