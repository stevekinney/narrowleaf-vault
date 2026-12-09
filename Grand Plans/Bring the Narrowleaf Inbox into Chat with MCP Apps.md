---
description: Research and a future plan for rendering an owner-scoped Narrowleaf Inbox inside a chat client.
created: 2026-12-09T08:52:16-06:00
modified: 2026-12-09T08:52:16-06:00
type: note
---

# Bring the Narrowleaf Inbox into Chat with MCP Apps

Imagine you’re in a chat planning a meetup and want to see what you’ve already captured. A text tool can return your Inbox. An interactive panel can keep those items visible while you talk, give you an explicit refresh, and take you back to the original record. I’d start with that one read-only view. [Narrowleaf](https://github.com/stevekinney/narrowleaf) · [Scoped MCP in Linear](https://linear.app/lost-gradient/issue/NL-40/connect-and-revoke-mcp-clients-for-read-and-capture).

## How an MCP App gets on screen

An **MCP App** is HTML served by a Model Context Protocol server and mounted by the chat client. The server links a tool to a registered `ui://` resource through `_meta.ui.resourceUri` and serves it as `text/html;profile=mcp-app`. A supporting client can advertise `io.modelcontextprotocol/ui` during initialization, fetch the HTML, mount a sandboxed frame, and pass the tool result over the bridge. The frame can ask the host to call a server tool. The host may gate that call. Keep a plain tool result that makes sense if the client displays only text. [MCP Apps specification](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx) · [Bridge overview](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html).

```mermaid
sequenceDiagram
    participant Host as Chat client
    participant Worker as Narrowleaf Worker
    participant Store as OwnerStore
    participant Panel as Inbox panel
    Host->>Worker: Read Inbox with the current grant
    Worker->>Store: Check grant and read the owner's Inbox
    Store-->>Worker: First page
    Worker-->>Host: Return the authorized tool result
    Host->>Worker: Read the static UI resource
    Host->>Panel: Mount the sandbox and deliver the tool result
    Panel->>Host: Request a refresh using the bridge
    Host->>Worker: Repeat the scoped Inbox read
```

ChatGPT and Claude both document the shared app flow. Start with inline rendering and verify it in both intended accounts before relying on side panels or special entry points. Claude documents organization and listing requirements for some advanced capabilities and a Claude-specific format for `ui.domain`. ChatGPT documents its own additions for display modes and metadata. Use the shared bridge first and record which surface, client version, and registration path actually worked. These are documentation findings from December 9, 2026. [ChatGPT UI guide](https://developers.openai.com/plugins/build/chatgpt-ui) · [Claude MCP Apps guide](https://claude.com/docs/connectors/building/mcp-apps/getting-started).

## Start with the Inbox we already know how to read

Build on the planned `/mcp` endpoint once the scoped connector is verified. The accepted design uses a stateless Streamable HTTP handler in the same Worker and enforces the live grant in the owner’s Durable Object. A static HTML resource can carry the panel code. A fresh tool call carries authorized data. I’d use a small first page, a refresh button, and a link back to Narrowleaf for each item where the web route supports it. The web page can check its own signed-in session. The panel needs no account token in its HTML and no direct database access. [MCP grant and revocation contract](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0034-scope-and-revoke-mcp-client-grants.md) · [Cloudflare stateless MCP guide](https://developers.cloudflare.com/agents/model-context-protocol/guides/remote-mcp-server/) · [OwnerStore isolation](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0004-durable-object-per-person.md).

Anything returned in the ordinary tool result deserves a data-use review because it can reach the host's model. If we need view-specific details, use documented view metadata and verify how each host handles it. The host still receives that metadata. For the first panel, stick to the minimum authorized fields, render titles as text, and let the person open the original for more. If a refresh is denied after disconnect, clear the displayed rows and offer the web link. Earlier results may already exist in the conversation. Avoid promising that disconnect erases chat history. [MCP grant and revocation contract](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0034-scope-and-revoke-mcp-client-grants.md) · [Draft recovery and tool errors](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0035-preserve-clarify-drafts-and-structure-mcp-errors.md).

## Where it might go

A capture form could follow once we’ve seen the read panel work. It would use `mcp:capture` and the existing retry-safe capture operation, with a stable identifier for each submission. Verify the capture separately in the signed-in Inbox. The browser’s live Inbox refresh and a chat panel refresh are different paths, so I’d give the panel a refresh button before considering live updates there. [Retry-safe writes](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0015-task-list-contract.md) · [Owner version and live Inbox](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0036-refresh-the-open-inbox-after-remote-capture.md) · [Live Inbox proof](https://linear.app/lost-gradient/issue/NL-59/show-an-authorized-mcp-capture-in-the-open-inbox-without-refreshing).

A Clarify or Weekly Review panel could bring a specific choice into the conversation, with a link to finish it on the web. A panel-only tool is a visibility setting. The server needs independently verifiable authority for edits or completion, and the accepted grant decision explicitly reopens for tools that change existing records. Keep those decisions in the web app under the current scopes. The same applies to committing drafts from [[Draft Next Actions with OpenRouter]] or [[Suggest the Next Clarify Question with Jev]]. [MCP grant and revocation contract](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0034-scope-and-revoke-mcp-client-grants.md).

## The first proof

- Read the registered `ui://` resource and mount it in a reference host using synthetic data. Exercise the text fallback, empty list, denied refresh, and narrow keyboard layout. Confirm the view renders data from an actual tool response and a new bridge read updates it. [Keyboard and accessibility contract](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0024-accessibility-target-and-checks.md).
- On an isolated Worker, connect the same revision in one ChatGPT and one Claude surface. With two disposable owners, compare each panel’s rows to its authorized Inbox. Revoke one grant, check that refresh is denied and clears that panel, then verify the other grant still reads. Record the host, revision, transport, and whether mounting and the real bridge round trip worked.
- Run `pnpm run typecheck` and `pnpm run test` for the server and grant boundaries. Exercise the focused panel browser case with `pnpm run test:end-to-end`. The real host checks still need the deployed preview and actual OAuth consent.

I’d keep the first panel useful enough to leave open during a conversation. If all you do is look at it once and head straight back to the Inbox, the link might be the whole feature.
