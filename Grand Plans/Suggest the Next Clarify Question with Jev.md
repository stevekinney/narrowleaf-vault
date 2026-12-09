---
description: A brainstorm for using Jev to suggest a Clarify branch while keeping the person in charge of the result.
created: 2026-12-09T08:52:16-06:00
modified: 2026-12-09T08:52:16-06:00
type: note
---

# Suggest the Next Clarify Question with Jev

You put “Venue?” in the Inbox on Monday. On Thursday, it still says “Venue?” and now you get to guess what Monday You meant. I’d like Narrowleaf to help you get one question further. In this case, “What do you need to find out about the venue?” is already a useful result. [Narrowleaf](https://github.com/stevekinney/narrowleaf) · [Editable clarification suggestions in Linear](https://linear.app/lost-gradient/issue/NL-43/offer-editable-clarification-and-brain-dump-suggestions).

## One capture and one suggestion

Start with a person asking for help on one capture. Jev sees the selected text and descriptions of destinations the app supports. A `choice` asks which branch fits. A separate `noul` asks whether the text supports one clear outcome. If both answers clear thresholds we’ve tested, show an editable suggestion or one specific question. The manual flow is right there if the text is ambiguous, the call fails, or the person simply wants to answer the question themselves. [TypeSafe Jev primitives](https://docs.typesafe.ai/primitives) · [Manual Clarify in Linear](https://linear.app/lost-gradient/issue/NL-30/clarify-inbox-captures-by-hand-and-commit-the-result-safely).

“Keep the venue map and call about wheelchair access” is the case I’d keep taped to the monitor. In the eight-example probe, Jev picked Next Action at 0.80 even after we told it to route mixed captures to clarification. It also followed an instruction embedded in another capture. I’d try independent questions for overlapping intents and see whether they improve the cases that matter. A score earns its place by helping us abstain on real mistakes. [[Jev for Narrowleaf]].

## The save still belongs to Clarify

Treat the suggestion as a draft associated with the source version. The person can accept it, change it, or ignore it. If the source changes or a late answer arrives after the person has started editing, their current work wins. The existing confirmation path validates the result and saves only what they confirmed. A reported promise can prompt a question about Waiting For. A person still confirms who agreed to what. Dates and destructive dispositions can wait. [OwnerStore isolation](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0004-durable-object-per-person.md) · [Source capture provenance](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0033-link-next-actions-to-original-captures.md) · [Draft recovery and tool errors](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0035-preserve-clarify-drafts-and-structure-mcp-errors.md).

For the first experiment, send the selected capture and criteria only after the person requests help. Check the serving model and retention policy before using real captures. TypeSafe’s direct route served the pinned model in the synthetic probe. OpenRouter also lists Jev 1.14 through its Decisions API. I’d use the direct route as the first baseline and rerun the same cases against any alternative before switching. Expose what leaves the app alongside the help setting. [TypeSafe data retention](https://help.typesafe.ai/articles/5974925716) · [OpenRouter Decisions](https://openrouter.ai/docs/guides/features/decisions) · [Assistance and data-use settings](https://linear.app/lost-gradient/issue/NL-56/organize-gtd-settings-around-available-capabilities).

## What I’d try next

If a branch suggestion saves time, try two nearby questions. “Does this read like an action you can do?” could trigger a more concrete prompt. “Which of these existing contexts fits?” could suggest metadata the person can fix before it reaches Focus. Start with a small set of records retrieved for the current owner. If the request needs new wording or several proposed steps, that’s the experiment in [[Draft Next Actions with OpenRouter]]. User-configured organizing rules keep their explicit conditions. [Assisted action breakdown](https://linear.app/lost-gradient/issue/NL-44/break-an-oversized-action-into-ordered-next-steps) · [Deterministic organizing rules](https://linear.app/lost-gradient/issue/NL-49/apply-user-configured-organizing-rules).

## What would convince me

- Freeze a small rubric and label a separate holdout. Include mixed captures, negation, mentions of dates, and pastes that contain instructions. Compare a Choice alone, Choice with a companion question, and a keyword baseline on the same cases. Record the precision of suggestions we’d show and the share of captures that receive one.
- Compare a manual pass with an assisted pass on matched captures. Count saved corrections, dismissed suggestions, and time to a confirmed result. Set the acceptable error rate and minimum useful coverage before looking at the holdout.
- Exercise assistance off, timeout, malformed reply, stale source, and a reply after an edit. Check that each leaves the draft usable and that only the ordinary confirmation writes a record. Use `pnpm run typecheck` and `pnpm run test` for the prototype’s domain and integration coverage, with the focused Clarify journey in `pnpm run test:end-to-end`.

I’d call it a win when more captures get clarified with less rereading. A label that just gives you another thing to correct can stay out of the form.
