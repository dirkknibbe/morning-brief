---
date: 2026-12-25
classification: research
action: Read sections 3-6 of the Central Intake post and name the one UIPE call that would replace its "look" step
source_brief: briefs/2026-12-25.md
---

## TL;DR
The call is **`navigate({ url, visual: false })`**. It reloads the page and takes a fresh structural scene graph, and it calls no model. The loop hashes the compact text that comes back and uses that hash as its "print." Don't use `compare_states`, even though it's the obvious pick: its baseline moves forward on *every* call. That breaks the post's core safety rule ("the stored print moves only after an answer"), so a change can be lost if the model run fails. `get_scene` doesn't work either. Without `visual` it returns a cached graph, and with `visual: true` it calls Claude Vision, which brings back the per-look model cost the loop exists to avoid. UIPE's real value here is closing the gap the post admits to: *"a page whose text changes behind the same status code needs a better print."*

## Key findings
- **The look step is model-free by design.** It takes a "print" (file bytes, dir listing, **HTTP status code**, port open, process up) and compares it with the print from the last look *the model answered*. The model wakes only for: the first look, a change, 24h since its last answer, or 3 failed looks in a row. (source: https://garrettstimpson.ca/posts/2026/12/24/central-intake-non-stop-ai-agent-under-5-dollars-a-month/ §5)
- **For pages, the print is the status code alone.** The author names this as the weak spot: text can change while the status stays 200. (same, §5 last paragraph)
- **Safety rules any replacement must keep:** the print advances only after an answer, a failed look never counts as "unchanged," ticks never overlap, and every loop has a 7-day lifetime. (same, §5)
- **Measured result:** 546 looks, 16 model wakes, 2.2% after first looks. The bound is λ/(1−e^(−λ)) runs a day, so 1.58 at one change a day, against 288 for a naive 5-minute loop. A noisy print pushes λ up and erodes this directly. (same, §5)
- **UIPE `navigate`** calls `runtime.navigate(url)`, then `captureGraph(visual)`, then `tracker.observe()`, and returns the compact scene plus `[Transition: type, +a -r ~m]`. With `visual: false` there's no Anthropic call. (`~/uipe/ui-perception-engine/packages/core/src/mcp/server.ts:91-115`)
- **`compare_states`** recaptures without reloading. It diffs against the tracker's *previous capture*, so the baseline moves on every look. It also won't see changes on a static page that doesn't update itself. (server.ts:335-372)
- **`get_scene`** without `visual` returns `tracker.getLatest()`, which is stale. With `visual: true` it re-captures using Claude Vision. (server.ts:117-147)

## Existing players / prior art
- Central Intake (i-love-gary loop): print + gate + backoff, ~400 LOC, zero deps. Link above.
- UIPE's own `watch`: pHash keyframes over a live tab. It's push-based and needs a long-lived browser, so it doesn't fit a loop that sleeps up to 32× its base interval.

## Concrete next steps for Dirk
1. Write this in the loop's print function: `print = sha256(stripTransitionSuffix(navigate({url, visual:false}).text))`. Store the hash on the loop side and advance it only after the model answers. Treat a UIPE error as a failed look, never as unchanged.
2. Measure noise before trusting it. Run 24h of `navigate` prints against 3 real target pages and count how often the hash flips with no real change (timestamps, counters, ads). If it flips more than ~2% of looks, hash only node roles + accessible names, or a selector-scoped subtree.
3. Use the status-code print as a cheap first check: check status first, run the UIPE print only when status is 200. Chromium is far heavier per look than a HEAD request.

## Open questions
- Is UIPE's compact serializer deterministic across reloads (node ID order, generated IDs)? If not, the hash flips every look. Step 2 answers this.
- Does UIPE need a supported "print" mode (stable, normalized, no transition suffix) so loops don't have to parse its text output? That would be a small UIPE PR, but only if step 2 shows the noise is real.
- The ui-perception-engine MCP failed to connect in this run, so nothing was executed live. All findings come from reading source at commit 27a4d85.
