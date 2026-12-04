---
date: 2026-12-04
classification: research
action: Count UIPE's MCP tools, measure each description's length, flag any over 2,048 chars or any duplicate-job tools
source_brief: briefs/2026-12-04.md
---

## TL;DR
UIPE registers 17 tools and none is near the cap: the longest description is 392 chars (`get_affordances`), the total is 4,091. The truncation fix list is empty. The duplicate-job fix list is not: `watch`/`start_perception` share a copy-pasted startup block, and there are four overlapping ways to trigger vision. The audit also surfaced two tools that return page-derived text without the `<untrusted_page_content>` wrapper, which matters more than either original check.

Measured statically from `packages/core/src/mcp/` on branch `feat/animation-taste-dataset` @ `8f0c430`, not from a live `tools/list` (the UIPE MCP server failed to connect in this session: "Connection closed").

## Key findings
- **Lengths (chars):** get_affordances 392, analyze_visual 361, get_component_index 314, get_scene 305, get_network_errors 282, stop_perception 280, get_timeline 277, get_console_logs 276, act 251, navigate 238, start_perception 215, get_perception_session 215, get_screenshot 199, detect_elements 155, watch 140, compare_states 117, stop_watch 74. Max is 19% of 2,048. (source: `packages/core/src/mcp/server.ts:91-613`, `tools/perception.ts`, `tools/get-timeline.ts`, `tools/get-component-index.ts`)
- **The cap claim checks out, and is historical.** Metabase: "From March to October 2026, Claude Code cut every MCP tool description at 2,048 characters by default." (source: https://www.metabase.com/blog/mcp-tool-design-lessons)
- **Boilerplate is ~21% of all description text.** The same ~125-char untrusted-content sentence is repeated in 7 tools. Harmless at this size; move it to the server `instructions` field only if descriptions grow.
- **Overlap 1, watch vs start_perception.** `start_perception` auto-starts watch through a ~30-line copy of the `watch` handler (`server.ts:387-420` vs `server.ts:530-559`). `stop_perception` deliberately leaves watch running, so a clean shutdown takes two calls (`stop_perception`, then `stop_watch`) and neither description says so.
- **Overlap 2, four vision entry points.** `navigate(visual=true)`, `get_scene(visual=true)`, `detect_elements`, `analyze_visual`. `detect_elements(url)` also duplicates `navigate`. A model has no stated rule for choosing between them.
- **Overlap 3, minor.** `stop_perception` with no running session returns the last summary, which is exactly `get_perception_session`.
- **Unwrapped page-derived output.** `compare_states` prints node field values (`from` → `to`) raw (`server.ts:361`); `detect_elements` returns OCR'd labels/text as raw JSON (`server.ts:307`). Neither calls `wrapUntrusted`, and neither description carries the warning. `get_timeline` and `get_component_index` are also unwrapped; what page-controlled strings they carry was not checked.
- **Stale description.** `get_timeline` lists clicks/mutations/network/animations/pHash, but its schema enum also accepts optical-flow and perception event types (`server.ts:475-491`).

## Existing players / prior art
- Metabase MCP — one `get_content` for 11 kinds, method-param write tools, short-form results by default — https://www.metabase.com/blog/mcp-tool-design-lessons

## Concrete next steps for Dirk
1. Wrap `compare_states` and `detect_elements` output in `wrapUntrusted` and add the warning sentence (about 15 minutes, with a test per tool). This is the only item with a security consequence.
2. Extract the duplicated FrameCapture startup into one `startWatch()` used by both handlers (about 20 minutes; pure refactor, existing tests should cover it).
3. Add one sentence each to `stop_perception` ("call stop_watch to end capture") and to the vision tools saying when to pick which. Update `get_timeline` to mention the newer event types.
4. Skip merging tools for now. 17 is a reasonable count and the jobs are mostly distinct; drop `detect_elements`' `url` param if anything.
5. Add a test asserting every description is under 1,024 chars, so growth gets caught at CI instead of at a client's cap.

## Open questions
- Is the 2,048 cap still in current Claude Code, or configurable? The Claude Code MCP docs fetch returned nothing matching; Metabase says the default ended in October 2026.
- Do other clients (Cursor, ChatGPT) cap lower? Unchecked.
- Do `get_timeline` events include page-controlled strings (URLs, mutation text)? If yes, it joins step 1.
- Why did the UIPE MCP server fail to connect today ("Connection closed")?
