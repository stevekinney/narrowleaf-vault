---
description: "Refresh the open Inbox after remote capture while preserving reading position."
created: 2026-12-11T11:38:37-07:00
modified: 2026-12-11T11:38:37-07:00
type: reference
id: "0036"
status: accepted
decided-on: 2026-12-09
supercedes: ["[[0018 Change versions before sync]]"]
superceded-by: []
---

# Refresh the open Inbox after remote capture while preserving reading position

This supersedes [[0018 Change versions before sync|0018]]. It carries forward the per-owner counter, transactional version bumps, task versions and version reads.

## Choice

The open Inbox subscribes to owner-scoped version invalidation via an authenticated same-origin WebSocket. The OwnerStore sends a version after a changed MCP capture commits. The browser fetches Inbox data through the usual authenticated read. A reconnect checks the current version and catches up through that same read. The socket sends no task or account data. Revoking the browser session closes its connection, and session expiry stops further delivery.

Refresh the first page automatically and keep the capture draft, selection, focus and reading position. On a cursor page, keep that page and its position. The newest capture appears on the first page when the person returns there. If applying a refresh would remove a focused row or move the rows someone is interacting with, stage the newest result and apply it automatically when doing so preserves their position and focus. Announce a visible Inbox change politely. Keep the last rendered data and pending version during a transient refresh failure.

## Why

The workshop demonstrates a remote capture arriving in a running Inbox. Reusing the ordinary Inbox read keeps task data behind its existing owner authorization. Preserving focus also carries forward [[0024 Accessibility target and checks|0024]].

## Costs

The application maintains an authenticated socket while the Inbox is open and has to handle reconnects, deferred application and temporary refresh failures.

## Where it applies

The Inbox To do route, authenticated browser session and OwnerStore. Broader sync and offline writes remain roadmap work. The workshop implementation is tracked in NL-59.

## Reopen when

The application needs a durable ordered history rather than a single version and a fresh Inbox read.
