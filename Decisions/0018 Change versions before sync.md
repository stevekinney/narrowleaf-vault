---
description: "Every write bumps a per-person version, so pages notice changes from elsewhere before sync exists."
created: 2026-12-08T12:27:01-06:00
modified: 2026-12-11T11:38:45-07:00
type: reference
id: "0018"
status: superseded
decided-on: 2026-12-08
supercedes: []
superceded-by: ["[[0036 Refresh the open inbox after remote capture]]"]
---

# Every write bumps a per-person version, so pages notice changes from elsewhere before sync exists

## Choice

- **One counter per person.** Each `OwnerStore` keeps a `version` integer in a one-row `metadata` table. Every write increments it in the same transaction as the write.
- **A version on each task.** Each task carries a `version` column, set to the counter's value at its last write.
- **`getVersion()`** returns the counter. It's one indexed read.
- **`changesSince(version)`** (not in the steel thread; it arrives with the remote-changes banner) returns tasks whose `version` is greater than the one given. It powers "3 new tasks from another device" and "completed from Claude".
- **When pages check** (not in the steel thread, which builds only the counter, the task versions and `getVersion()`). A page records the version it rendered at. It checks again when the tab becomes visible or regains focus, and on a slow timer of about 60 seconds. If the version moved, it shows the change without moving rows under the reader, and revalidates when they choose to.

Amended 2026-12-08: `changesSince` leaves the steel thread and arrives with the remote-changes banner. Every `OwnerStore` method that writes bumps the counter, including profile, passkey, session and write-limit writes.

Every source of writes bumps the same counter: routes, MCP tools ([[0010 Design for a remote mcp server|0010]]), and later email capture.

## Why

Tasks will change while a page is open, from Claude now and from other devices later. A version counter is the cheapest way to notice that without WebSockets.

It's also the base that sync needs. Later, a hibernatable WebSocket on the same object pushes the new version, and the client calls `changesSince` instead of polling. Nothing here has to be replaced when that happens.

## Costs

- Every write touches one extra row.
- Polling wakes the person's object, which is cheap at one check per minute per open tab.
- Deletions, when they arrive, need a tombstone so `changesSince` can report them. Add one then.

## Where it applies

`OwnerStore` write methods and their schema, the list pages' revalidation, and later the MCP tools and sync.

## Reopen when

Sync needs ordering finer than one counter per person, such as several devices editing the same task offline. That calls for a real change log.
