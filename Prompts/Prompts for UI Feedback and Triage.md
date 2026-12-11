---
description: Polished prompts for riffing on UI problems in a running app, keeping a list, then turning it into a quick PR and Linear tickets.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-09T17:18:00-06:00
type: reference
---

# Prompts for UI Feedback and Triage

Run on 9 December after the first slice shipped locally and I clicked around the real app. A pattern worth keeping: select the element in the preview, say what's wrong, and have the agent keep a list instead of acting. Related: [[Prompt for the First Slice Lead]].

## Collect the list first

```text
I'm going to riff about a bunch of small UI issues. Don't do anything yet; just keep track
of them.
```

What followed, each with the element selected in the preview:

- The sign-out item has dead space that I can't click but should be able to.
- The capture field should be focused as soon as the page loads.
- The "Display name" label can be screen-reader-only.
- I don't like the borders between the Profile sections. Just the section dividers: drop them all.
- When I add a task in two browsers, the second one doesn't see it immediately. (Answer: refetch when the tab regains focus.)

```text
Where on the roadmap is WebSocket support?
```

## Turn the complaints into a summary

```text
Write a summary of all of the complaints I just made, and what we need to do to address
each one.
```

The agent returned a table with the finding, the proposed fix and any open question. Two of the questions were worth keeping: whether focus on load should apply to phones (the keyboard opens at once and screen-reader focus moves past the skip link), and whether to keep the Profile helper text.

## Fix the small ones fast

```text
Let's knock these four out in one quick PR and skip the whole process. Just spin up a
worktree.
```

## Put the big one in Linear

```text
Put the cross-browser refresh into Linear as a ticket with the Improvement label.
```

The ticket text came from the table: refetch when the tab regains focus, gated on the change version so it only updates when something changed; keep the capture draft, focus and any open menu; apply it to Inbox, Done and probably Profile.

## Log the leftovers

Visual findings from the tire-kick went into Linear in one batch:

```text
Log all of this in Linear: the L2 pending badge count and the interim 401 message are
unresolved; there's a gap in the phone mockup banner; board and issue typography differ on
Done; at 390 px the checkbox is 22 px wide, though the label around it is a larger tap
target; the sign-in page background is lighter than the rest; the sign-out notice is green
but uses an "!" icon; Profile has a large gap under its subtitle; and the oklab notice fill
is unresolved.
```
