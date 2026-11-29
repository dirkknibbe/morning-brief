---
date: 2026-11-29
classification: research
action: grep UIPE for cache_control usage and measure the cache-hit rate on one real session; if 0%, use it as a leanprompt-style case study and the first cache-audit demo
source_brief: briefs/2026-11-29.md
---

## TL;DR
UIPE has **zero `cache_control`** across all 5 Anthropic call sites, so the cache-hit rate is 0% by construction. No live run was needed to prove that, and a paid run is outside this agent's scope. Only one call site can benefit: the explorer loop in `dataset/explorer/model.ts`, which has a stable ~1.5k-token prefix (tools + system) and runs on Sonnet 5.5, where the minimum cacheable length is 512 tokens. That is worth about **$4 per 1,000 explorer steps**. It is real, but it is not a headline number. Ship the 2-line fix, and use UIPE as the *"why 4 of 5 call sites can't be cached"* half of the case study, not as the dollar hook.

## Key findings
- `grep cache_control` → 0 hits in `packages/` (UIPE @ `8f0c430`). The SDK call sites are `dataset/explorer/model.ts:84`, `pipelines/visual/claude-vision.ts:43,61,105`, and `pipelines/component-index/vlm-classifier.ts:36`.
- **Explorer (cacheable):** each step re-sends `TOOLS` (≈1,163 tok) + `EXPLORER_SYSTEM_PROMPT` (≈332 tok) unchanged. Only `renderTurn()` changes. Savings: 1.5k × $3/MTok × 0.9 ≈ $0.004/step.
- **Vision + classifier (not cacheable):** the image block comes *first* and differs on every call, so there is no stable prefix. The text prompts are also far below the model minimums: Opus 4.6 = 4,096 tok, Opus 4.7 = 2,048 tok (source: https://docs.claude.com/en/docs/build-with-claude/prompt-caching).
- Prompts below the minimum are silently left uncached, with no error. The only signal is `cache_creation_input_tokens` = `cache_read_input_tokens` = 0 (same source). A linter could flag this statically.
- A new top-level `cache_control` ("automatic caching") moves the breakpoint to the *last* block. In the explorer, that would write the per-step `renderTurn` text at 1.25× every call. An explicit breakpoint on `system` is the better fit.
- **Budget rail gotcha:** `costUsd()` (`model.ts:22`) prices every `input_tokens` at $3 and ignores cache fields. After the fix, `usage.input_tokens` excludes cached tokens, so spend will be *under*-counted unless cache reads (0.1×) and writes (1.25×) are added.
- Real explorer runs currently go through `FileBridgeExplorerModel` (`dataset/cli/run.ts:48`). That path is Claude Code / Max-billed, not the API. The API path (`run-site.ts:223`) is only the default when no model is injected, so today's actual API bill from this code may be near zero.

## Existing players / prior art
- leanprompt (LM Warden): static audit of 33 OSS LLM apps, publishes findings, files upstream issues. From today's brief.
- Anthropic automatic caching: one top-level field. This shrinks the "you forgot cache_control" market, since the fix is now trivial. The value moves to *where* the breakpoint should go and *whether the prefix clears the minimum*.

## Concrete next steps for Dirk
1. In `model.ts:87`, change `system` to `[{ type: 'text', text: EXPLORER_SYSTEM_PROMPT, cache_control: { type: 'ephemeral' } }]`. That caches tools + system (~10 min).
2. Update `costUsd()` to take `cache_read_input_tokens` / `cache_creation_input_tokens` and add a unit test. Otherwise the budget rail drifts (~20 min).
3. Run one small API-path explorer session yourself and log `usage`. Expect ~0% on step 1 and >90% prefix reads from step 2 on. That gives you the measured number the action asked for.
4. For the cache-audit idea, make the linter's core check **"stable prefix ≥ model minimum, and variable content after it"** rather than "cache_control missing". UIPE shows that the missing marker alone gives false positives on 4 of 5 sites.

## Open questions
- What is the real ratio of API-path to bridge-path explorer runs? If it is mostly bridge, the dollar savings are moot.
- Does `TOOLS` serialization stay byte-identical across steps? Key order or rail-injected fields could silently break the prefix.
- Is ~$4 per 1k steps enough to headline a public case study, or does the case study need a high-traffic OSS target?
