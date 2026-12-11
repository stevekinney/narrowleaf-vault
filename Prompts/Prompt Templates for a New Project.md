---
description: Project-neutral templates for the ten setup stages of a new project, mirrored from the repository's documentation/prompts folder.
created: 2026-12-11T11:09:38-07:00
modified: 2026-12-11T11:09:38-07:00
type: reference
---

# Prompt Templates for a New Project

The generalized versions of the setup prompts, mirrored from [`documentation/prompts/`](https://github.com/stevekinney/narrowleaf/tree/main/documentation/prompts) in the Narrowleaf repository. Replace anything in `<angle brackets>`. The repository copy is the source: when it changes, update this note. The Narrowleaf-specific versions, with the actual wording used, are in [[Prompts/+index|Prompts]], starting with [[Prompts for Architecture and Setup]].

They're in the order they ran. Several ran at the same time in separate sessions, and later stages lean on what earlier ones produced. Stage 11, the first-slice lead, is specific to Narrowleaf and lives in [[Prompt for the First Slice Lead]].


## 01. Sketch the architecture

Start from the decisions you've already made and ask for a picture of the moving pieces before any code exists.

### Sketch the smallest slice

```text
Let's start thinking about the architecture for <project>, a <one-line description>.
Pull in <reference material: PDFs, docs, links> for the domain.

Some decisions are already made: we're using <framework and router>, deploying to
<platform>, and styling with <CSS and component libraries>. Keep the platform's
constraints in mind as you go. Eventually we'll build a steel thread, which we'll
discuss later.

Create an artifact that helps me see the moving pieces in the stack for the smallest
version: people can sign in, save <the core record>, have it persist, and only ever
see their own data. Show the full authorization piece, the data model and the open
decisions.
```

### Review it with comments

Leave short comments on the artifact where something looks heavy or undecided, then send them to the agent. For example:

```text
Do we really need <library> here? Does it add much value for this application?
```

```text
Let's start with <sign-in method> until it hurts, but design the system so we can
switch to <other provider> or another one without much work.
```

```text
Let's go with <option> for <open decision>.
```

### Add the constraints that shape the design

```text
More things the architecture has to account for:

- In local development I don't want to go through a full sign-in flow. Adopt a
  development user automatically, but keep the data multi-user, with the same
  authorization, so one person can never change another person's data.
- I'll run several worktrees at once. Each needs its own data, so one worktree
  changing its database never affects another's test suite.
- Later I'll want <future capability, e.g. a remote MCP server people sign in to with
  OAuth>. Keep that in mind now.
```

## 02. Set up decision records

Turn what the architecture sketch settled into records that every later session checks before it plans.

```text
Let's set up a few things in this repository:

- A documentation folder with architecture decision records, and instructions so
  agents check those records before they plan or scope new work.
- A tmp folder that Git ignores, so each worktree can hold its own scratch notes and
  checklists.
- The test stack: <end-to-end tool> for end-to-end tests, and <build tool and unit
  test runner> for builds and unit tests, unless they conflict with <platform tooling>.
```

Then, once you've read the result:

```text
Commit the working tree changes with a sensible message.
```

## 03. Write the steel thread

Have the agent that holds the architecture write the prompt for the first version. That prompt then starts the mockups and, later, the build.

### Ask for it

```text
Give me a prompt that summarizes the steel thread version of this application and the
features it has. It should be the very first version we can take all the way to
production.
```

### What the steel thread prompt should hold

The prompt that came back had this shape. Use it to check the agent's version, or fill it in yourself.

```text
# Build the <project> steel thread: the first version, all the way to production

<Project> is <one-line description>. The steel thread is the thinnest version that
touches every layer, from <sign-in> to <storage> to a production deploy. Each layer is
real and minimal. Later features widen this path; they don't replace it.

Before planning, read <decision record index> and every record it lists. The plan
must name the records it relies on. If anything below conflicts with a record, stop
and say so.

## Confirm before scaffolding
- <Each choice that isn't settled yet: show me the option and get my OK, then record
  it as a decision.>

## What a person can do
1. <Create an account>
2. <Sign in and sign out>
3. <The one core action, e.g. capture a task>
4. <See their data after a reload>
5. <The second core action, e.g. mark it done, and where it goes>
6. <What happens when signed out>
Nothing else: <the features this version deliberately leaves out>.

## How it's built
- <One line per decision record: the choice and the record number.>
- <The authorization rule, stated so it can be tested.>

## Local development and worktrees
- <Development user, per-worktree ports and data, seed and reset scripts.>

## Environments and production
- <Environments, where production deploys, what CI runs, which secrets I add myself.>

## Tests that prove the thread
- Unit: <the storage operations, the middleware cases, migrations, guards>.
- End to end: <the main journey>, <the isolation check between two people>,
  <real sign-in>.
- Prove the isolation test can fail: break the check on purpose, confirm the test
  fails, report it, then revert.

## Done means
- The checks pass locally and in CI.
- It's deployed, and I can <do the main journey> at the live URL.
- A second account can't see the first account's data.
- New decision records exist for anything chosen along the way.
- Report the live URL, the CI run, the commits, and anything you couldn't verify.
```

## 04. Mock up the first version

Design every screen of the steel thread on a canvas before building it, then push the design through data volume, failure and accessibility.

### Start the mockups

```text
Let's take the spec below and build a set of mockups for what the first version
might look like.

<paste the steel thread prompt from stage 03>
```

```text
Neat, but let's build out the responsive views as well.
```

### Apply the theme

```text
<paste a theme brief>
```

The brief names the component library, the brand color, the base radius, the spacing unit, the type scale, the body, heading and code fonts, and a table of semantic color roles (`background`, `foreground`, `primary`, `muted`, `destructive`, `border`, `ring`, `success`, `warning` and the rest) for light and dark mode, with a note that every contrast check passes.

### Review it with comments

Comment on the exact element that bothers you. The comments that shaped this project's interface became rules in `CLAUDE.md`:

```text
This doesn't read as a sort control at all.
```

```text
This label can be screen-reader-only.
```

```text
Can we put the button inside the input?
```

```text
The navigation will hold many more items, so it shouldn't be used to switch between
<two filters of one list>.
```

```text
Can we put this in a menu, since it's destructive?
```

```text
We don't need this extra prose.
```

```text
We don't need this for the first version, but make sure we can support it later.
```

```text
Get rid of the pattern of putting everything inside cards, with cards and tables
inside cards.
```

### Check it against the roadmap

```text
Talk to the <architecture session> to get a sense of the longer-term roadmap, and make
sure our designs accommodate it without painting us into a corner.
```

### Design every state, not just the happy path

```text
This looks great with <a handful of> items. Now imagine it with pathological amounts
of data. How do we handle pagination and empty states? I want to see error states,
what happens if we're offline when it loads, a 500, a session that expires midway
through, and everything else that can go wrong.

Make those changes to the design, then give me a list of every failure or state we
haven't accounted for, and put initial versions in place as we go.
```

```text
Take all of these edge cases back to the <architecture session>, so the architecture
is set up to handle them too.
```

### Audit accessibility

```text
Consider keyboard navigation and other accessibility concerns, and audit the design
to make sure it meets <accessibility target, e.g. WCAG 2.2 AA>.
```

## 05. Set conventions and checks

Write down your pet peeves as rules, then make the tooling catch an agent that drifts from them.

### Name the conventions

```text
Let's define the ground rules and conventions for this codebase, then work out which
ESLint rules and other checks we need so we catch it if an agent ever drifts from
them. For example:

- <naming rule, e.g. every file name is kebab-case>
- <wording rule, e.g. full words, not abbreviations: "documentation", not "docs";
  "application", not "app">
```

### Add readability limits

```text
More rules to set up as lint rules:

- Files can't be over <N> lines of code, not counting blank lines and comments.
  Warn at <M>.
- No versioned file names: no -2, -old, -legacy or anything like them.
- Cyclomatic complexity no higher than <N>.
- Anything else that would make this code hard to read.

Spec these out. Use AskUserQuestion for any other lint rules on this theme that we
haven't considered.
```

### Enforce them on every commit

```text
Set up <hook runner, e.g. Lefthook> for our Git hooks, so linting and formatting run on
every commit.
```

```text
Install ESLint now. Check every rule against throwaway files that break it on purpose,
then delete them.
```

## 06. Choose the workspace layout

Pick the package manager and repository shape with the long-term roadmap in mind, and see where the codebase is heading before it exists.

```text
Looking at the longer-term roadmap and the eventual structure of this application
(<platform pieces, e.g. Workers and Durable Objects>, plus a full <frontend> app),
let's evaluate <package manager> so we can share its cache across worktrees.

Also think about whether this should be a monorepo with <package manager> workspaces,
and what that layout would be.

Use AskUserQuestion for any questions that come up. Then create an artifact that shows
what the codebase might look like a week and a month from now.
```

When this conflicts with a layout another session already recorded, the agent should ask which one wins and write a record that supersedes the other.

## 07. Write agent instructions

Once the architecture, design and conventions sessions have each settled something, pull it all into the instruction file every later session reads.

```text
Coordinate across the <conventions session> and the <architecture session>, and the
preferences we expressed in the <mockup session>, to write a set of instructions in
CLAUDE.md that we can use to define work from here on. Keep AGENTS.md in step.
```

```text
Ask any questions with AskUserQuestion, with recommendations, if you notice anything
we didn't cover. Also add a standing order to do the same: when something isn't
settled, ask rather than guess.
```

Answer the summary that comes back by quoting the lines you want to act on:

```text
> <a line from the agent's summary>

Do it.

> <another line>

We want <the choice you'd rather make> instead.
```

## 08. Set up issue tracking

```text
Let's create a team in <issue tracker> to keep track of all this work. Put it under
<parent team>. We'll use it to create issues, which stay in the backlog until they're
ready to work on.
```

If the tracker's API can't create teams, the agent can do it in the browser. Have it save the team's key somewhere later sessions will find it.

## 09. Define ready

Decide what an issue needs before anyone works on it, then give agents skills that apply that definition.

### Define ready

```text
Let's work out what it means for an issue, and for a project, to be ready to work on:
the definition of ready we'll use. New issues start in Backlog. When we believe one is
ready, it moves to Ready.

An issue is ready when it has:

- a concrete user story we can fully test in <end-to-end tool>;
- the requirements and acceptance criteria that must be met for it to be done;
- a link or screenshot of any prototype that informed it;
- its blocking and blocked-by relationships.

When we groom an issue, record the commit on main that the research was based on, and
the date. When we pick it up, look at the commits since then to see whether the
research still holds. If files it relies on have changed or moved, re-evaluate it.

While grooming, use AskUserQuestion to settle everything as we go. If I've missed
anything in this definition, use AskUserQuestion to settle that too.
```

### Build skills around it

```text
Now let's set up skills:

- one that breaks a body of work into <issue tracker> issues;
- one that checks whether a given issue is ready;
- one that goes through every ungroomed issue and grooms it until it's ready.

For a project, define what we're trying to achieve, why it matters and where it falls
in the sequence. Use milestones, and set blocking and blocked-by relationships when we
define the issues.
```

## 10. Collect the prompts

Once the setup is done, have one session gather the prompts from all the others and save them, so the next project can start from them.

```text
Work across all of the open sessions on this project, and have each one tell you
every prompt we used to get to our initial setup. Add a <documentation>/prompts
directory and put generalized versions of all of these prompts in it.
```

```text
Include this prompt too.
```

Ask each session for its prompts verbatim and in order, with one line on what each produced and the questions it asked along the way. Then generalize: drop the project's names, versions and paths in favor of placeholders, and keep the shape of the request.

## Habits that made these work


- **Ask, don't guess.** Most prompts end by asking the agent to raise open questions with `AskUserQuestion`, with a recommendation first. The answers then go into a decision record or the issue, so nobody asks twice.
- **Talk across sessions.** Separate sessions owned the architecture, the mockups and the conventions. When one stage affected another, the prompt told the agent to message the other session rather than guess what it had decided.
- **Review artifacts with comments.** Much of the steering happened in short comments pinned to one spot on an artifact, such as "Do we really need an ORM here?" Those are listed with each stage.
- **Send corrections mid-flight.** Follow-ups often arrived while the agent was still working. They're written here as separate prompts.
