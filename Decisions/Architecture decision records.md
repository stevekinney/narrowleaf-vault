---
description: "Read the status, scope and authorship guidance for every architecture decision."
created: 2026-12-08T12:27:01-06:00
modified: 2026-12-09T05:38:27-06:00
type: reference
---

# Architecture decision records

One file per decision. A record says what we chose, why, what it costs, and what would make us look again. Records are short on purpose: if a record needs a design document, link to one.

## Check these before you plan

Before you plan, scope or start new work:

1. Read the index below and open every record whose "Where it applies" touches the work.
2. If the plan fits the accepted records, say which ones it relies on.
3. If the plan conflicts with an accepted record, stop and say so. Either change the plan, or write a new record that supersedes the old one, and get it accepted before the work starts.
4. If the work makes a new choice that someone would otherwise have to rediscover (a library, a boundary, a storage shape, a testing rule), add a record in this vault as part of the same body of work.

A record's "Reopen when" line is a tripwire. If the work you're planning trips one, raise it before building.

## Index

![[Decisions.base]]

For a text list, run `obsidian vault=Narrowleaf base:query path=Decisions.base view="All decisions" format=paths`.

## Settled from the old open list

- Sessions are hand-written: [[0027 Hand written sessions|0027]].
- Account recovery is a second passkey in Profile: [[0029 Recovery is a second passkey|0029]].
- Sign-up needs an invite code: [[0028 Sign up needs an invite code|0028]].
- No service worker yet; offline is a banner: [[0030 No service worker yet|0030]].

## Writing a record

Copy [[Decision record format]] and put the next available four-digit number in the filename and `id`. Store `id` as text so leading zeros survive. Start with `status: proposed`. Use `accepted`, `superseded` or `rejected` as the record changes, and set `decided-on` when the owner accepts or rejects it.

When a new record replaces an earlier one, link the earlier record in `supercedes` and the replacement in the earlier record’s `superceded-by`. Mark the earlier record `superseded` and keep its original decision date. The Base reads the status and links directly from each note.
