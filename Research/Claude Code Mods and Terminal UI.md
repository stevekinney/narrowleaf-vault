---
description: How Claude Code Mods load and how to build above-prompt bands and panes with terminal JSX elements.
created: 2026-12-09T08:32:06-06:00
modified: 2026-12-09T08:32:06-06:00
type: research
---

# Claude Code Mods and Terminal UI

A Claude Code mod is a plugin whose JavaScript or TypeScript module registers event handlers. For a compact display directly above the input, return a tree from `ui.render` at `AbovePrompt`. For a larger view that opens on demand, use a `Pane`. Both can be authored in TSX using Claude Code's own JSX elements. Anthropic's documentation and public type declarations were checked December 9, 2026. The example below passed the mod test harness on Claude Code 2.1.340. [Mods overview](https://code.claude.com/docs/en/plugins/mods/overview) · [Interface guide](https://code.claude.com/docs/en/plugins/mods/interface)

## Local skills, plugins, and mods

| What you want | Where it lives | How it loads |
| --- | --- | --- |
| A project skill such as `/review-notes` | `.claude/skills/review-notes/SKILL.md` | Claude Code discovers the skill in the project. |
| A project-local mod | `.claude/skills/prompt-counter/.claude-plugin/plugin.json` plus `hooks/hooks.json` and the module inside `prompt-counter/` | Loads as `prompt-counter@skills-dir` from the trusted session's primary working directory, subject to managed settings. |
| A personal mod across projects | The same plugin layout under `~/.claude/skills/prompt-counter/` | Loads as `prompt-counter@skills-dir`. `claude plugin init prompt-counter` scaffolds the personal location. |
| A mod for just one session | A plugin directory anywhere on disk | Start `claude --plugin-dir ./prompt-counter`. |

A directory under `.claude/skills/` becomes a plugin when it contains `.claude-plugin/plugin.json`. The hooks manifest's `modules` entry makes it a mod. For project discovery, launch from the directory that directly contains `.claude/`. Claude Code searches parents for ordinary skills and only checks the primary working directory for repository plugins. Anthropic also documents that Desktop worktree sessions look in the main checkout's `.claude/skills/`. Use `/plugin` or `claude plugin list` to check what's loaded. [Create plugins](https://code.claude.com/docs/en/plugins/create#make-a-plugin-load-in-every-session) · [Plugin loading and repository trust](https://code.claude.com/docs/en/plugins/loading#plugins-shared-through-a-repository)

To have Claude generate a mod, ask in an interactive session or run `/plugin-authoring`. Claude puts the result under `~/.claude/dev-mods/<session-id>/`. The authoring flow can hot-reload the mod at the end of a turn after changes. Copy the plugin folder to a permanent location when you want to keep it. For team distribution, check it in at the project-local path above or publish it through a plugin marketplace. [Create a mod](https://code.claude.com/docs/en/plugins/mods/create#ask-claude-for-a-mod)

## How a mod draws

`register(on)` registers functions that Claude Code calls on matching events. A hook gets the host API as `$`, the event, and usually `next`. Use `next(event)` to pass the event along, `next({ ...event, props: … })` to change what a built-in site draws when it supports prop changes, or return a tree to supply UI. Keep render work small. Let a lifecycle event update a snapshot, then draw that snapshot in the render hook. Anthropic's Token Weather sample reads context usage on session start and after main turns, then draws a compact usage line and a sparkline with terminal characters. Its README describes older band behavior. Current clients stack one row per mod starting with Claude Code 2.1.323. [Mod events](https://code.claude.com/docs/en/plugins/mods/events) · [Token Weather](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods/token-weather) · [Render sites](https://code.claude.com/docs/en/plugins/mods/interface#pick-where-to-draw)

```text
session event or button press
  → update the mod's state
  → request a redraw
  → ui.render returns the next element tree
  → Claude Code draws it in the active surface
```

### The band and the pane

- **Band**: Register `ui.render` with `{ component: 'AbovePrompt' }`. It is directly above the composer. Keep it short and fit `event.props.bodyColumns`, which accounts for space reserved by the host. Use `maxRows` to reason about height, and yield with `next(event)` if the mod has nothing to show. A band row can contain several controls. The user can collapse the whole band with Ctrl+X then Ctrl+A, so give required decisions a way to be reached elsewhere. [Band sizing and collapse](https://code.claude.com/docs/en/plugins/mods/interface#when-the-user-collapses-the-band) · [Render-site reference](https://code.claude.com/docs/en/plugins/mods/reference#render-sites)
- **Pane**: Call `$.ui.open({ id: 'prompt-counter-details', title: 'Counter', rows: 8, focus: true, closeOnEscape: true })` from a button or command. Register another `ui.render` hook for `Pane` and return your detail tree only when `event.requestId` matches that ID. Claude Code docks a pane beside the transcript in a wide fullscreen terminal and otherwise places it above the input. Read `bodyColumns`, `placement`, and `scroll.bodyRows` to adapt. `$.ui.close({ id: 'prompt-counter-details' })` closes it. [Pane walkthrough](https://code.claude.com/docs/en/plugins/mods/interface#build-a-pane-with-tabs) · [Pane options](https://code.claude.com/docs/en/plugins/mods/interface#open-a-pane-at-the-right-time)

Ctrl+X then Tab moves focus to the mod UI. In fullscreen rendering the user can click it. Tab moves among controls, Enter activates the focused control, and Esc returns focus to the prompt. Button `key` identifies the control for the host and tests. `hotkey` is a separate keyboard shortcut. A request for initial pane focus is granted only when the prompt is empty and nothing else has focus. [Focus and hotkeys](https://code.claude.com/docs/en/plugins/mods/interface#keyboard-focus-and-hotkeys) · [Troubleshooting controls](https://code.claude.com/docs/en/plugins/mods/troubleshoot#a-button-doesnt-respond)

### What the React-looking components are

The terminal renderer uses Ink on the host side. Mod TSX compiles through Claude Code's `h` and `Fragment` factory to an element tree. `$.ui.resolve(event)` hands the hook the constructors for that surface, and Claude Code validates and renders the resulting tree. Use those constructors as JSX tags or call them directly, as in `Text({ children: ['Ready'] })`. The hook authoring API is plain functions and host events. React DOM tags, CSS classes, imported Ink components, and React hooks such as `useState` are outside that contract. Use classic JSX with the generated TypeScript configuration. The version-specific declarations live in `.claude-plugin/types/` after an interactive `--plugin-dir` load. [Public type declarations](https://github.com/anthropics/claude-code/blob/main/mods/types/claude-code.d.ts) · [Generated types](https://code.claude.com/docs/en/plugins/mods/create#get-type-definitions-for-your-version)

| Element | Use it for |
| --- | --- |
| `Box` and `Text` | Flex rows or columns, spacing, borders, labels, and truncation. Size layouts in character cells. |
| `Button`, `Input`, and `Select` | Button presses, text changes or submissions, and selection. Give controls stable keys. `Input` and `Select` require one. |
| `Link`, `Code`, and `Markdown` | URLs, formatted code or diffs, and formatted prose. |
| `Raster` and `Image` | Terminal cell graphics and pictures. Image display depends on terminal support. |
| `Client` | Animation and pointer input in a separate surface module. Send data back through `ui.message`. |
| `Svg` and `Shader` | SVG on Desktop and VS Code, and shader backdrops on Desktop. For a terminal chart, use plain text or `Raster`. |

Terminal, Desktop Code, and supported versions of the VS Code chat extension render the band, with differences in elements and keyboard behavior. Headless `claude -p` and the Agent SDK can run hooks without a drawable UI. [Interface gallery with terminal screenshots](https://code.claude.com/docs/en/plugins/mods/gallery) · [Supported surfaces](https://code.claude.com/docs/en/plugins/mods/overview#where-mods-run)

Start with a variable scoped to `register`. Setting it changes the data, and `$.ui.invalidate('ui.render')` asks the host to redraw. For session state that should survive module reloads, declare `$.state` values. Drawings that read those values redraw when they change. Use `$.store` for settings or history that should survive across sessions. [State and redraws](https://code.claude.com/docs/en/plugins/mods/interface#keep-state)

## Build a small above-prompt mod

Create `prompt-counter/` with these files. Use Claude Code 2.1.323 or later for the stacked-band behavior described here.

### `.claude-plugin/plugin.json`

```json
{
  "name": "prompt-counter",
  "version": "0.1.0",
  "description": "Draws a small counter above the prompt."
}
```

### `hooks/hooks.json`

```json
{
  "modules": ["./register.tsx"]
}
```

### `hooks/register.tsx`

```tsx
import type { Register } from 'claude-code'

export const register: Register = (on) => {
  let count = 0

  on('ui.render', { component: 'AbovePrompt' }, async ($, event, next) => {
    if (event.props.hasSurvey) return next(event)
    const { Box, Text, Button } = $.ui.resolve(event)
    return (
      <Box flexDirection="row" columnGap={1}>
        <Text bold>{'Count: ' + count}</Text>
        <Button
          key="increment"
          label="Add one"
          onPress={() => {
            count += 1
            $.ui.invalidate('ui.render')
          }}
        />
      </Box>
    )
  })
}
```

### `tests/prompt-counter.test.ts`

```ts
import { expect, test } from 'claude-code/testing'

test('the terminal band updates when Add one is pressed', async ($) => {
  const ui = await $.ui.mount({
    plugin: 'prompt-counter',
    surface: 'terminal',
    component: 'AbovePrompt',
    props: {
      hasSurvey: false,
      isCollapsed: false,
      isWorking: false,
      maxRows: 3,
      bodyColumns: 40,
      scroll: { offset: 0, bodyRows: 3 },
      view: {},
    },
  })
  expect(await ui.find({ type: 'Text', text: /^Count: 0$/ })).toBeDefined()
  await ui.press({ key: 'increment' })
  expect(await ui.find({ type: 'Text', text: /^Count: 1$/ })).toBeDefined()
  await ui.unmount()
})
```

From the directory containing `prompt-counter/`, run:

```sh
claude plugin validate ./prompt-counter
claude plugin test ./prompt-counter
claude --plugin-dir ./prompt-counter
```

In the interactive session, check `/plugin` for the active mod. Look for `Count: 0` immediately above the prompt, focus the band, and activate `Add one`. Check that the count becomes 1 and focus can return to the prompt. Resize to a narrow terminal and collapse and expand the band. If it is empty, look for `ui.render hook skipped` in the debug log. It usually names the rejected prop, missing key, or tree limit. [Test a drawing](https://code.claude.com/docs/en/plugins/mods/test#test-a-drawing) · [Troubleshoot a drawing](https://code.claude.com/docs/en/plugins/mods/troubleshoot#a-drawing-doesnt-appear-or-respond)

## Verification and open questions

On December 9, 2026, Claude Code 2.1.340 accepted the TSX module. `claude plugin validate` identified one hook, `ui.render{component=AbovePrompt}`, and two API calls, `$.ui.resolve` and `$.ui.invalidate`. The minimal local manifest generated author, README, license, and icon notices for catalog submission. Standard validation exited successfully. `claude plugin test` passed one test that mounted the terminal element tree, pressed the button, and observed the count change. Actual terminal painting, keyboard focus, Desktop and VS Code rendering, and project-directory auto-loading remain documented behavior here. The harness validates the tree and callbacks without painting a terminal. [Mod test harness](https://code.claude.com/docs/en/plugins/mods/test) · [Plugin validator](https://code.claude.com/docs/en/plugins/mods/create#check-what-claude-code-reads-from-your-mod)
