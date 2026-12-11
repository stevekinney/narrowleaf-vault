---
description: Polished prompts that took Narrowleaf from an idea to an architecture sketch, decision records, a workspace layout and a steel-thread spec.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-11T11:09:11-07:00
type: reference
---

# Prompts for Architecture and Setup

The first stage, from 8 December: an empty repository, a stack in mind and a lot of open questions. The prompts are cleaned up from the originals (dictation errors fixed, intent kept). The repository keeps generalized, project-neutral versions in `documentation/prompts/` (stages 01 to 11). Every one of those prompts is covered across these notes, and the few extra details only the repository copies had are folded in. All the prompt notes are listed in [[Prompts/+index|Prompts]].

## Sketch the architecture

Start with the decisions already made, then ask for an artifact rather than a document, so it can be reviewed with comments.

```text
Let's start planning Narrowleaf, a personal Getting Things Done application. Pull in the
data and PDFs from David Allen's "ultimate GTD app" material, and begin thinking about the
architecture.

Decisions already made:
- React and React Router 8, in TypeScript.
- Deploy to Cloudflare, so design the architecture around that.
- Tailwind and shadcn, on top of Base UI.

We'll define the steel thread (the first MVP that goes all the way to production) in a
moment. For now, create an artifact that helps me see the moving pieces in the stack for
the smallest useful version: people can sign in, save tasks, persist them, and get full
authorization, all in the most basic form. Show the full authorization piece, the data
model and the open decisions.
```

### Comments that steered it

Short comments pinned to one spot in the artifact did most of the steering:

- On the ORM row: "Do we really need Drizzle here? Does it add a lot of value for this application?" The answer was plain SQL with no ORM.
- On sign-in: "Start with passkeys until it hurts, but design the system so we can switch to GitHub or another provider easily." That became the sign-in provider seam.
- On storage: "Let's go with Durable Objects" (one per person, instead of one shared D1 database).

Then: `Yes, update it.`

## Add constraints the sketch missed

Sent while the first sketch was still being refined.

```text
More things to account for in the architecture:

1. Local development. I don't want to go through a real OAuth or passkey flow while
   developing. Adopt a fixed user automatically in development. The database must still
   support many users, with full authorization so one user can never modify another's
   data, but I don't want to deal with that friction locally.
2. Multiple worktrees. I'll have several at once, so each needs its own isolated data. A
   worktree that modifies its database must never affect another worktree's test suite.
3. A remote MCP server. Later I want anyone to add Narrowleaf to their Claude and take
   control of their whole task system. Keep that in mind now: someone will eventually
   sign in to a remote MCP server with OAuth.
```

## Set up the repository

```text
Let's set up a few things in this repo.

- A documentation folder for architecture decision records, so that before we plan or
  scope any new work we check it against those records.
- A tmp folder that's in .gitignore, for per-worktree or per-branch scratch files:
  half-formed ideas, markdown checklists and the like.
- Playwright for end-to-end tests.
- Vite and Vitest for unit tests and development builds, unless that conflicts with
  Wrangler. Tell me if it does.

That feels like enough for now.
```

Followed by `Commit the working tree changes with a sensible message.`

## Choose the workspace layout

```text
Look at the longer-term roadmap and the eventual structure of this application: Cloudflare
Workers and Durable Objects, plus a full React app. Evaluate pnpm as the package manager
so we can share its cache across worktrees. Also think about whether this should be a
monorepo with pnpm workspaces, and what that layout would be.

Use AskUserQuestion for anything that comes up. Then create an artifact that shows what the
codebase might look like a week from now and a month from now.
```

The outcome was a pnpm workspace with exact version pins. It's written down in the repository as decision records 0021 and 0023.

## Describe the steel thread

```text
Give me a prompt that summarizes the steel-thread version of this application and the
features it has. I want the very first MVP, the one we can take all the way to production.
```

The next prompt is the result, saved as a reusable spec. It predates the pnpm decision, so read "Bun" as pnpm and `docs/` as `documentation/`.

```text
# Build the Narrowleaf steel thread: the first MVP, all the way to production

Narrowleaf is a personal Getting Things Done app. The steel thread is the thinnest version
that touches every layer, from passkey sign-in to a per-person Durable Object to a
production deploy. Each layer is real and minimal. Later features widen this path; they
don't replace it.

Before planning, read `documentation/decisions/README.md` and every record it lists. The
plan must name the records it relies on. If anything below conflicts with a record, stop
and say so.

## Confirm before scaffolding

1. Top-level layout. Show me the tree and get my OK, then record it as a decision.
2. Sessions. The recommendation is hand-written sessions, with no auth library. Confirm,
   then record it as a decision.

Use pnpm for installs and scripts. Pin exact versions.

## What a person can do

1. Create an account with a passkey. They enter a display name and register a passkey.
   That creates their user, their `OwnerStore` object and a session, then lands them on
   the Inbox.
2. Sign in with a passkey on a later visit, and sign out, which revokes the session.
3. Capture a task into the Inbox with a single text field. It works without JavaScript
   and shows up immediately.
4. See their Inbox after a reload, newest first, rendered on the server.
5. Mark a task done. It leaves the Inbox. A "Done" view lists completed tasks, newest
   first.
6. Signed out, pages redirect to `/sign-in` and data requests get 401.

Nothing else: no projects, contexts, editing, deleting, search, sync, MCP or email.

## How it's built (from the records)

- React 19 and React Router 8 framework mode, on one Cloudflare Worker with static assets.
- Tailwind 4, with shadcn components on Base UI.
- One SQLite `OwnerStore` per person, holding profile, passkeys, sessions and tasks. One
  `Directory` holds identities and sign-in attempts. The cookie carries the user id and a
  secret, and the person's object checks the secret's hash. Only middleware calls
  `getByName`; routes use the stub from context.
- Passkeys through a `SignInProvider` seam (`start` and `finish`, returning a
  `VerifiedIdentity`), with routes `/auth/:provider/start` and `/auth/:provider/finish`.
  Sign-in accepts a same-origin `return` path.
- Plain SQL on `ctx.storage.sql`, with per-object migrations applied in the constructor.
- Domain operations are `OwnerStore` RPC methods (`captureToInbox`, `listInbox`,
  `completeTask`, `listDone`). Route actions stay thin.
- Writes reject a foreign `Origin` with 403. Another person's task id returns 404.

## Local development and worktrees

- With no session, the dev server adopts `NARROWLEAF_DEV_USER` from `.dev.vars`. A `dev`
  provider, registered only locally, lets you sign in as any name. A deployed Worker that
  finds the variable set answers 503.
- A script derives the ports from the worktree path, and the dev server runs with
  `strictPort`. Local data stays under `.wrangler/` in the checkout, and each Playwright
  run gets a fresh store.
- Commit a `.dev.vars.example`. A seed script adds sample tasks, and a reset script clears
  local state.

## Environments and production

- `wrangler.jsonc` defines local, `preview` (its own Worker) and production. Each has its
  own Durable Objects and its own passkey relying party ID, which is the host name.
- Production deploys to the `workers.dev` host unless I give you a domain. Turn on
  observability.
- GitHub Actions runs on every pull request: typecheck, lint, Vitest and Playwright.
  Merging to `main` deploys to production. Deploy credentials come from repository
  secrets that I add myself; tell me exactly which ones.

## Tests that prove the thread

- Vitest (`@cloudflare/vitest-plugin`, inside workerd): the `OwnerStore` methods; the
  middleware (a valid cookie passes; the wrong secret, an expired or revoked session, or a
  missing cookie get 401); the per-object migration from empty; the production 503 guard.
- Playwright:
  - The journey: as `dev-alex`, capture "Organize a meetup", reload, mark it done, and
    see it under Done.
  - Isolation: as `dev-sam`, the Inbox is empty, and posting to Alex's task id returns
    404.
  - Real passkeys: register, sign out and sign back in with Chromium's virtual
    authenticator.
- Prove the isolation test can fail. Temporarily make middleware trust the cookie's user
  id without checking the secret, and confirm the isolation tests fail. Report the result,
  then revert.

## Done means

- The checks above pass locally and in CI on the pull request.
- The app is deployed to production. I can register a passkey at the live URL, capture a
  task, reload and complete it.
- A second account at the live URL can't see the first account's tasks.
- New decision records exist for anything chosen along the way, and the index is updated.
- Report the live URL, the CI run, the commits, and anything you couldn't verify.
```

Next: [[Prompts for Mockups and Design Review]].
