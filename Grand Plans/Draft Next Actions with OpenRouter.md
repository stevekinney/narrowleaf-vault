---
description: A brainstorm for testing generative assistance through OpenRouter, starting with an editable breakdown of one oversized action.
created: 2026-12-09T08:52:16-06:00
modified: 2026-12-09T08:52:16-06:00
type: note
---

# Draft Next Actions with OpenRouter

“Organize the meetup” looks perfectly reasonable until you sit down to do it. Then you spend the next twenty minutes deciding what “organize” means. I’d try an optional draft of a few steps you can edit before any of them become your work. [Narrowleaf](https://github.com/stevekinney/narrowleaf) · [Ordered action breakdown in Linear](https://linear.app/lost-gradient/issue/NL-44/break-an-oversized-action-into-ordered-next-steps).

## One draft with a clear stopping point

Start from one selected action and ask for a short ordered list grounded in the text the person supplied. “Write down how many people we expect” is a plausible step. “Book the library for Thursday” assumes a venue and a date we don’t have. A useful draft can say what’s missing and still give you something to do. Keep the original visible and let the person edit, drop, or reorder each step before confirming. Confirm through the existing action and project operations so links and availability retain their ordinary meaning. [Source capture provenance](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0033-link-next-actions-to-original-captures.md) · [Editable suggestions in Linear](https://linear.app/lost-gradient/issue/NL-43/offer-editable-clarification-and-brain-dump-suggestions).

OpenRouter gives us a common inference API for trying candidate models. I’d send one bounded server-side request using Chat Completions with `response_format` set to `json_schema`. The application checks the returned fields, lengths, and number of steps again. The schema gives us a predictable shape. The preview gives the person a chance to catch an invented detail (a beautifully formed objectionable Thursday is still an objectionable Thursday). [OpenRouter API](https://openrouter.ai/docs/api_reference/overview) · [Structured outputs](https://openrouter.ai/docs/guides/features/structured-outputs).

## The route is part of the experiment

Start with one explicit model ID and an approved provider route. Use the provider allowlist, disable fallback for the first comparison, and require support for the request parameters. For an approved private-text pilot, set `zdr: true` and `data_collection: "deny"`. Check separate gateway logging settings and the actual upstream endpoint policy. If the route is unavailable, preserve the draft and let the person continue manually. Keep the key in a Worker secret, send only the snippets shown in the preview, and keep prompts and completions out of routine logs. [Provider routing](https://openrouter.ai/docs/guides/routing/provider-selection) · [Zero data retention](https://openrouter.ai/docs/guides/features/zdr) · [Cloudflare Workers secrets](https://developers.cloudflare.com/workers/configuration/secrets/) · [One Worker and ordinary form actions](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0002-react-router-on-one-cloudflare-worker.md) · [OwnerStore isolation](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0004-durable-object-per-person.md) · [Draft recovery and tool errors](https://github.com/stevekinney/narrowleaf/blob/cfc2cbf7e10706e7688744d95a7aef75ce4eab82/documentation/decisions/0035-preserve-clarify-drafts-and-structure-mcp-errors.md).

Cap input and output and start with a dedicated credit-limited key for the experiment. Record serving model, provider where reported, token usage, estimated or reported charge, latency, and outcome. A provider credit limit bounds spending for the experiment key. A per-person cap needs its own application accounting before a broader pilot. Review the full cost per usable draft, including retries and discarded responses. [OpenRouter usage and caps](https://openrouter.ai/blog/tutorials/llm-cost-per-customer/).

## Other drafts we could try

- Rewrite a rough capture into a concrete next action after the person answers a clarification question. The branch suggestion in [[Suggest the Next Clarify Question with Jev]] can be useful on its own. A generative call is useful when we actually need new wording. [NL-43](https://linear.app/lost-gradient/issue/NL-43/offer-editable-clarification-and-brain-dump-suggestions).
- Turn a selected brain dump into editable candidate captures, with the original beside them so you can spot a missing line. Keep generation, preview, and saving as distinct actions. [NL-43](https://linear.app/lost-gradient/issue/NL-43/offer-editable-clarification-and-brain-dump-suggestions).
- Synthesize sources for a research report only after the person approves a public brief. The research feature would own source retrieval, citations, spending limits, and cancellation. The generated result returns to the Inbox for clarification. That’s a separate experiment with a different data boundary. [Approved public research in Linear](https://linear.app/lost-gradient/issue/NL-45/run-approved-public-research-and-return-reports-to-inbox).

## What would convince me

Compare manual breakdown and two explicitly routed candidates on the same held-out examples. Fix the maximum acceptable latency, cost, and rate of significant user corrections before the comparison. Count actionable steps a person kept, invented facts they removed, and time through confirmation. Test schema failure, an unavailable approved route, stale source, and duplicate confirmation against the same draft and write paths. Use `pnpm run typecheck` and `pnpm run test` for the prototype, and run the focused breakdown journey through `pnpm run test:end-to-end`.

I’d start with the meetup. If you can glance at the draft, adjust two verbs, and get back to work, we have a much better reason to try the brain dump.
