---
description: "Every change ships with the tests that prove it."
created: 2026-12-08T12:27:01-06:00
modified: 2026-12-09T05:37:40-06:00
type: reference
id: "0022"
status: accepted
decided-on: 2026-12-08
supercedes: []
superceded-by: []
---

# Every change ships with the tests that prove it

## Choice

- **Behavior changes** add or update a Vitest test that runs inside workerd against real local Durable Objects ([[0009 Test stack|0009]]).
- **Changes to a user journey** (sign-in, capture, complete, a new screen's main path) add or update its Playwright spec.
- **Changes to authorization or isolation** include a test that fails if one person could reach another's data. Prove the test can fail once, for example by making middleware trust the cookie's user id without checking the secret, then revert. Say in the pull request that you did.
- **Done** means typecheck, lint, the format check, Vitest and Playwright all pass locally. CI runs the same commands on the pull request.

## Why

Most of the code will be written by agents, and a passing build that tests nothing new proves nothing. Isolation is the one property whose failure leaks someone's data, and a test that has never failed may not be testing it ([[0004 Durable object per person|0004]]).

Turned down:

- **Tests for domain code only:** UI journeys are where forms that work without JavaScript, redirects and error states break, and those are core to the steel thread.

## Costs

Small changes take longer, and the Playwright suite grows with every journey, which makes CI slower.

## Where it applies

Every change that alters behavior, `tests/`, the Vitest files beside the code, and CI.

## Reopen when

The Playwright suite gets slow enough that people batch changes to avoid running it, or tests that only repeat the implementation keep breaking on refactors.
