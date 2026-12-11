---
description: Polished prompts for provisioning worktrees with Worktrunk and portless, delivering the MCP server and live Inbox, and trying the MCP tools by hand.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-09T17:18:00-06:00
type: reference
---

# Prompts for Worktrees and the MCP Server

Run on 9 December. Related: [[Prompts for Shipping and Status Checks]] and [[Prompts for Architecture and Setup]] (which planned for both worktrees and MCP from the start).

## Provision worktrees

```text
Set up the ability to provision worktrees with Worktrunk, and use Vercel's portless to
handle ports. When the dev server starts, it should be served at <branch-name>.localhost.
Run pnpm install when we create the branch. Make sure Playwright runs its tests against the
correct portless .localhost URL, so we never have port collisions.

What else am I not thinking about that would make it convenient to work on several
worktrees on this computer at the same time?
```

The agent asked how to name the hostnames; the answer was `Use branch names.` The follow-ups kept it small:

```text
Skip grooming on these; they're for the workshop. Put it all in one PR.
```

Then the visualization and the follow-through, sent while the work was running:

```text
Create a visualization that helps us understand this, and put it on the Narrowleaf Worktree
Delivery project in Linear.
```

```text
Complete the Narrowleaf Worktree Delivery project and get it ready for my review. In the
meantime, create a visual of what the end state will be.
```

## Deliver the MCP server and live Inbox

Two Linear issues, one for the MCP server and one for the live Inbox, ran in separate worktrees and sessions.

```text
Get me a working version of the entire body of work locally. Fast track this. I want a
local version where I can take the MCP server for a spin.
```

```text
When it merges, tell the "Narrowleaf MCP and Live Inbox" session.
```

```text
Tell me the moment the live-Inbox builder finishes.
```

When the live updates didn't show up as expected: `What happened to my WebSocket updates?`

## Try the MCP tools by hand

The easiest smoke test was a plain conversation with the tools connected:

```text
What can we do with the Narrowleaf MCP?
```

```text
Capture this to my inbox: Watch this course.
```

```text
List what's in my inbox.
```

Variations that worked as natural-language capture: `Add another task`, `Add the task to go to Twin Town Guitars`, `Just add it to Narrowleaf.` and `Capture "Renew my passport" to my inbox`.
