---
description: "Scope MCP grants to read and capture and enforce revocation in OwnerStore."
created: 2026-12-11T11:38:37-07:00
modified: 2026-12-11T11:38:37-07:00
type: reference
id: "0034"
status: accepted
decided-on: 2026-12-09
supercedes: ["[[0010 Design for a remote mcp server]]"]
superceded-by: []
---

# Scope MCP grants to read and capture and enforce revocation in OwnerStore

This supersedes [[0010 Design for a remote mcp server|0010]].

## Choice

The same Worker uses Cloudflare's OAuth provider and the Agents stateless Streamable HTTP handler for `/mcp`. React Router owns the passkey consent page. The provider validates OAuth tokens and supplies authenticated grant properties. The application derives the owner from those properties and enforces permissions against that owner's Durable Object.

`mcp:read` allows listing the Inbox. `mcp:capture` allows creating an Inbox task with the normal validation, write limits and idempotency rules. Each permission can be granted independently. Every approval is independent, including approvals issued to the same registered client. App grants are stored in OwnerStore. The grant check and task operation occur in the same call, without an asynchronous gap between authorization and the operation.

Disconnect durably revokes just the selected grant. Once the durable revocation completes, the next call for it is denied even while a provider token remains valid. Provider cleanup is best effort after that point. Show `Disconnected` and log cleanup failures without revealing credential material or reactivating the grant. Other grants are unaffected.

## Why

The workshop only needs Inbox read and capture. Provider storage uses eventually consistent Workers KV, so the app grant enforces revocation at the same boundary that owns the task data.

## Costs

Authorization adds a grant lookup for MCP calls. Profile gains connected-app management and the Worker needs separate OAuth storage configuration for each environment.

## Where it applies

The Worker entry, OAuth consent, the MCP handler, Profile, OwnerStore and isolation tests. The grant table follows the [[0033 Link next actions to original captures|first upgrade]]. The workshop implementation is tracked in NL-40.

## Reopen when

An MCP tool needs to change existing records or act across owners.
