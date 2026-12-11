---
description: Polished prompts for building the Narrowleaf mockups, stress-testing them with failure states and accessibility, and the comments that steered the design.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-11T11:09:11-07:00
type: reference
---

# Prompts for Mockups and Design Review

Run on 8 December in a separate session from the architecture work, with the two sessions talking to each other. Previous stage: [[Prompts for Architecture and Setup]]. Next: [[Prompts for Conventions and Agent Instructions]].

## Build the mockups from the spec

Paste the steel-thread spec (see [[Prompts for Architecture and Setup]]) under this line.

```text
Take the spec below and build a set of mockups for what the first version might look like:
desktop and phone screens for sign-up, sign-in, the Inbox and Done.
```

The first pass came back desktop-only:

```text
Neat, but let's build out the responsive views as well.
```

## Apply a theme

The theme came from a generated brief. Keep the brief in the prompt so the canvas and the code share one set of roles.

```text
Use shadcn/ui Nova components and the existing Tailwind setup. Apply app.css for the
complete theme, and use semantic roles for surfaces, text, states and focus.

Brand: #180ab8. Base radius: 1.325rem. Spacing unit: 0.25rem. Type starts at 1rem with a
1.2 scale ratio.
Fonts: Space Grotesk for body, Source Serif 4 for headings, and the system monospace stack
for code.

Define light and dark values for background, foreground, card, popover, primary, secondary,
muted, accent, destructive, border, input, ring, the five chart colors, the sidebar roles,
and success, warning and info (each with a foreground). Every required contrast check must
pass in both modes.
```

The full table of OKLCH values is in the repository's stylesheet, not repeated here.

## Stress-test the design

```text
This looks great with four to-do items. Now imagine it with pathological amounts of data.
Show me how we handle pagination and empty states. Show me error states: what happens if
we're offline when the page loads, if there's a 500, if the auth token expires midway
through, and every other thing that can go wrong.

Make those changes to the design. Then give me a list of everything that could go wrong
in this application, or any state we haven't accounted for, and put initial versions of
those in place as we go.
```

Follow-ups:

```text
Communicate these edge cases back to the architecture thread so the architecture handles
all of them too.
```

```text
Also consider keyboard navigation and other accessibility concerns. Audit the design
against every accessibility requirement we need to meet.
```

## Add a screen

```text
Take this artifact [link to the mockup canvas] and add a user profile page.
```

## Comments that steered the mockups

These were pinned to specific spots on the canvas. Each one turned into a rule the code later followed.

| Where | Comment |
| --- | --- |
| The "Newest first" control | It's very unclear that this is a sort dropdown. |
| The capture field label | Make it screen-reader-only. |
| The capture button | Make the button look like it's inside the input. |
| The "Inbox / Done" switch | Navigation will have many more items, so it shouldn't toggle between complete and incomplete. |
| Sign out | Put it in a dropdown, since it's destructive. |
| The count caption | Cut the extra prose. |
| Profile, signed-in sessions | Not needed for the MVP, but make sure we can support it later. |
| Profile, cards | Stop putting everything inside cards. No cards inside cards, and no tables inside cards. |

## Check the design against the roadmap

```text
Talk to the architecture session to get a sense of the longer-term roadmap, and make sure
our designs accommodate it without painting us into a corner.
```

## Hand the prompts to someone else

```text
Talk to the architecture session and the mockups session, and write the prompts we used to
a file on my Desktop that I can send to a colleague.
```

Then: `Yes, draft them.`
