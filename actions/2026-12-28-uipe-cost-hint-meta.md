---
date: 2026-12-28
classification: build-plan
action: Read BurnGuard's PreToolUse deny logic, then add one cost_hint field (estimated tokens/ms) to a single UIPE tool response
source_brief: briefs/2026-12-28.md
---

## TL;DR
Do it, with two changes. First, the cost data belongs in the result's `_meta` field, not in the text. Text the model reads costs tokens and lands inside the untrusted envelope. `_meta` is the slot MCP reserves for machine-readable metadata, and it costs the model nothing. Second, put it on `get_scene`, not `navigate`. Scene size is the number the Dec 20 dossier couldn't measure, and it is the one an orchestrator would budget on. The BurnGuard reading takes about 5 minutes: there are two projects with that name, and the deny logic in each is just a threshold check that returns `permissionDecision: "deny"` plus a reason.

## Key findings
- **Two BurnGuards.** The brief's tool (cache-miss storms, $3/min warning, $8/min hard stop) is a landing page with no linked repo: https://burnguard.app.workbuddy.host (HN 51080138, 3 points). The readable code is `cuongbm/burnguard`, which only counts subagents. (source: HN Algolia; https://github.com/cuongbm/burnguard)
- **The deny logic is about 15 lines.** In `scripts/guard-agent-spawn.js`, PreToolUse matches `Agent|Task`. If `subagentCount >= blockThreshold` (default 5), it returns `deny` with a reason that tells the agent how to override (`burnguard allow-once`). Above a lower nudge threshold it only adds `additionalContext`. (source: https://github.com/cuongbm/burnguard/blob/HEAD/scripts/guard-agent-spawn.js)
- **Design ideas worth copying for UIPE receipts:**
  - Fail open by default.
  - Label every dollar figure as an estimate.
  - Parse transcripts incrementally from a byte-offset cache.

  (source: workbuddy landing page)
- **MCP reserves `_meta` for this.** Keys can use a dotted prefix plus a slash, e.g. `uipe.dev/cost`. Values at those keys aren't protocol-defined, so you control the shape. (source: https://modelcontextprotocol.io/specification/2025-11-25/basic/index)
- **UIPE has no timing or cost fields yet.** The only `durationMs` is in `stop_watch`. Every handler returns `{ content: [{ type: 'text', text }] }`, so the `get_scene` change is one object literal. (`packages/core/src/mcp/server.ts:136`, `:144`)
- **Watch the cached path.** Non-visual `get_scene` returns `tracker.getLatest()` with no capture, so the ms will be about 0. Report `captured: false` so nobody mistakes that for fast perception. The `visual=true` path is the real capture cost. (`server.ts:126-144`)

## Existing players / prior art
- cuongbm/burnguard — Claude Code plugin, subagent-count gate — https://github.com/cuongbm/burnguard
- apexhive-hq/burnguard — loopback SDK proxy, meters API spend and trips a circuit, ships an MCP server — https://github.com/apexhive-hq/burnguard
- BurnGuard (workbuddy) — transcript detectors plus a PreToolUse hard stop — https://burnguard.app.workbuddy.host

## Concrete next steps for Dirk
1. **(5 min)** Skim `guard-agent-spawn.js` at the link above. That covers the "read BurnGuard" part.
2. **(10 min, RED)** In `packages/core/tests/unit/` add a test that calls the `get_scene` handler and asserts this field exists with numeric values:
   ```
   result._meta["uipe.dev/cost"] = { est_tokens, ms, chars, captured }
   ```
3. **(10 min, GREEN)** In the `get_scene` handler:
   - Take `const t0 = performance.now()` at the top.
   - Return `{ content, _meta: { 'uipe.dev/cost': { est_tokens: Math.ceil(text.length / 4), ms: Math.round(performance.now() - t0), chars: text.length, captured: includeVisual } } }`.

   Mark chars/4 with a `ponytail:` comment as a heuristic; swap in the `count_tokens` API if receipts become billing.
4. **(5 min)** Run `pnpm exec vitest run` and `pnpm exec tsc --noEmit`. SDK 1.27.1 should accept `_meta` on CallToolResult. If tsc rejects it, that's the signal to check the SDK types.
5. **First PR:** "feat(mcp): cost receipt in get_scene _meta". Covers one tool only; wait until it is used before extending to other tools.

## Open questions
- Does Claude Code pass a tool result's `_meta` on to hooks or the transcript? If not, only programmatic orchestrators would see the receipt, and a one-line text suffix might be needed for LLM-driven budgeting.
- Is chars/4 close enough for scene trees, which are dense in symbols? Check one real scene against `count_tokens` before quoting the numbers anywhere.
