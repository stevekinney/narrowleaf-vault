---
description: "Queries are plain SQL on Durable Object storage, with no ORM."
created: 2026-12-08T12:27:01-06:00
modified: 2026-12-09T05:37:40-06:00
type: reference
id: "0006"
status: accepted
decided-on: 2026-12-08
supercedes: []
superceded-by: []
---

# Queries are plain SQL on Durable Object storage, with no ORM

## Choice

Each object's RPC methods run `this.ctx.storage.sql.exec()` and map results to small typed row interfaces. Schema changes are an ordered list of SQL statements per object class. Each object applies the pending ones in its constructor under `blockConcurrencyWhile`, tracked by a version row.

## Why

The first slice has six tables and a handful of queries. Drizzle would add typed results and generated migrations, at the cost of a dependency, its own configuration file, a second migration story, and query builders that hide the SQL. Plain SQL keeps every query readable in review.

## Costs

Row types are written by hand and can drift from the schema; tests catch that.

## Where it applies

`packages/storage/source/owner-store.ts`, `packages/storage/source/directory.ts`, `packages/storage/source/migrations.ts`.

## Reopen when

Projects, contexts, waiting-for and their joins multiply the queries enough that hand-written row types become a regular source of bugs. Drizzle has a Durable Object SQLite driver if we get there.
