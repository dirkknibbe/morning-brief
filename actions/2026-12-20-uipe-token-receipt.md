---
date: 2026-12-20
classification: build-plan
action: Run one UI task with UIPE and once with a plain screenshot loop, record tokens and tool calls, put both numbers at the top of the UIPE README
source_brief: briefs/2026-12-20.md
---

## TL;DR
Do the run, but don't promise the README line yet. Two things surfaced. First, your registered UIPE MCP server is broken: `~/.claude.json` points at a stale May build that crashes on start, so nothing can be measured until that path is fixed. Second, UIPE may lose on raw tokens: a 1920x1080 screenshot costs only ~1,560 tokens (2,691 on Claude 4.7+), and a scene graph of a real page can exceed that. The honest pitch is probably fewer tool calls and a higher success rate, so record success too, run each arm 3 times, and publish whatever comes out.

## Key findings
- **UIPE MCP is down locally.** `~/.claude.json` launches `dist/src/mcp/index.js` (834 bytes, dated May 17). Starting it gives `ERR_MODULE_NOT_FOUND: @modelcontextprotocol/sdk`. A build exists at the post-monorepo path `packages/core/dist/src/mcp/index.js`; I did not start that one. (source: direct probe today; this session also logged `ui-perception-engine: Connection closed`)
- **Screenshots are cheap per look.** 1920x1080 is downsized to 1456x819 = 1,560 tokens on the standard tier, or kept at full size = 2,691 tokens on Claude 4.7+. The cap is 4,784 per image. (source: https://platform.claude.com/docs/en/build-with-claude/vision)
- **Text trees are not automatically cheaper.** Playwright MCP's own README says CLI workflows beat MCP because they "avoid loading large tool schemas and verbose accessibility trees into the model context". UIPE has 12 tool schemas plus scene output, the same exposure. (source: https://github.com/microsoft/playwright-mcp)
- **A fair baseline needs no second tool.** `act` already accepts `x`/`y` for click and hover (`packages/core/src/mcp/act-schema.ts:14`). Arm B can be the same server limited to `get_screenshot` + `act`. Same browser and same action code, so only perception differs.
- **Claude Code reports the numbers.** `claude -p --output-format json` returns usage metadata, `total_cost_usd` and a per-model cost breakdown. (source: https://code.claude.com/docs/en/headless)
- **Not covered by existing work.** The Dec 7 motion benchmark design scores vision models on clips. Its intro and goals list no token or tool-call measurement.

## Existing players / prior art
- SpannerCG (Google) — "up to 50% fewer tokens, 65% fewer tool calls", the framing to copy — today's brief, no link
- Playwright MCP — accessibility-snapshot default, `--caps vision` for screenshot mode — https://github.com/microsoft/playwright-mcp

## Concrete next steps for Dirk
1. **(5 min)** Point the server entry in `~/.claude.json` at `packages/core/dist/src/mcp/index.js`, rebuild, and confirm `/mcp` shows it connected.
2. **(10 min)** Pick one task with a checkable end state, 4-8 actions long. Suggestion: on a public demo store, add a named item to the cart and report the cart total. Write the prompt once and use it for both arms.
3. **(30 min)** Run each arm 3 times with `claude -p "<prompt>" --output-format json`, restricting tools per arm. Arm A: `navigate`, `get_scene`, `get_affordances`, `act`. Arm B: `get_screenshot`, `act` (plus one `act` navigate). Check the tool-restriction flag names with `claude --help`; count tool calls from the stream-json output.
4. **(15 min)** Per run, record: input + output tokens, cache-read tokens, tool-call count, pass/fail. Report the median of 3.
5. **First PR:** `docs/benchmarks/2026-12-token-receipt.md` with prompt, commands and raw table, plus one README line linking to it. If UIPE loses on tokens, lead with tool calls or success rate and still show the token row.

## Open questions
- How many tokens does `get_scene` return on a real store page? This decides the result and I could not measure it with the server down.
- Is one task enough? SpannerCG's claim says "up to", which usually means the best case of many.
