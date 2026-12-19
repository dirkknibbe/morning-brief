---
date: 2026-12-19
classification: research
action: Read the mysql-mcp-components post and list which of its four guard rules (kill switch, read-only, scope, time limit) UIPE's MCP endpoint has
source_brief: briefs/2026-12-19.md
---

## TL;DR
UIPE has 0 of the 4 rules in full and 2 in part. Scope is a scheme check only (http/https), and time limits cover `act:wait` and page loads but not a whole tool call. There is no kill switch and no read-only mode. For today's stdio-only server that is acceptable: the only caller is you. The post's real lesson is where the check runs. UIPE validates the URL argument inside the MCP process, so a click on a link or a redirect skips it. Move scope to the browser with Playwright `context.route()` before any hosted endpoint ships.

## Key findings
Audited `~/uipe/ui-perception-engine` at `27a4d85` (branch `feat/animation-taste-dataset`), 17 tools.

| Rule | MySQL guard | UIPE | Evidence |
|---|---|---|---|
| Kill switch | `mcp.enabled=OFF` refuses new and live sessions | **No** | No flag in `packages/core/src/config.ts`. Only option: kill the process. |
| Read-only | `mcp.read_only=ON` by default | **No** | `act` (click, type, pressKey, navigate) is always registered: `mcp/server.ts:172` |
| Scope | `allowed_schemas`, `deny_system_schemas` | **Partial** | `assertNavigableUrl` allows only http/https (`utils/url-guard.ts:14`). No host allowlist. The private-IP check is deferred to Phase 4, per the file's own comment. |
| Time limit | `max_execution_time_ms`, session cannot raise it | **Partial** | `act:wait` capped at 30 s (`mcp/act-schema.ts:6`). `goto` sets no timeout (`browser/runtime.ts:95`), so Playwright's default applies. No per-tool-call deadline. Vision calls run up to 120–300 s (`config.ts:8-10`). |

- The guard decides from server events, not SQL text: parsed statement class for read-only, table-access events for scope. So a view over a forbidden table is refused. (source: https://askdba.net/mcp-inside-mysql-mysql-mcp-components-1-0-0-and-mysql-mcp-server-1-9-0/)
- UIPE's scope check runs on tool arguments at two `goto` call sites (`runtime.ts:93`, `actions.ts:42`). A `click` on an `<a href>`, a redirect, or a page-initiated fetch never passes through it. This is the bypass the post describes.
- A fifth rule the brief skipped is audit. The guard writes one row per tool call to `performance_schema.mcp_tool_calls`. UIPE logs navigations and `act` failures only (`runtime.ts:94`, `server.ts:193`).

## Existing players / prior art
- mysql-mcp-components 1.0.0 — policy enforced inside `mysqld` — https://askdba.net/mcp-inside-mysql-mysql-mcp-components-1-0-0-and-mysql-mcp-server-1-9-0/
- Playwright `browserContext.route()` — intercepts the requests the browser makes. It is the browser's equivalent of table-access events.

## Concrete next steps for Dirk
1. **Scope first (~1 hour, TDD):** add `UIPE_ALLOWED_ORIGINS` and enforce it in `context.route('**/*')` inside `BrowserRuntime.launch()` (`runtime.ts:45`). Abort requests to other origins and to private IP ranges. This closes the click and redirect bypass, and it is where the Phase-4 SSRF check belongs.
2. **Read-only (~20 min):** `UIPE_READ_ONLY=1` skips registering `act`. In the same route handler, abort non-GET requests, so read-only holds even if a page script submits a form.
3. **Time limit + audit (~30 min):** wrap `server.registerTool` once. The wrapper races each handler against `UIPE_TOOL_TIMEOUT_MS` and logs one line per call: tool, duration, outcome.
4. **Kill switch: design only.** It matters once there are tokens to revoke. Add "per-token revoke that also ends live sessions" to the MCPAASTA hosted design.

## Open questions
- Does the security-remediation plan's Phase 4 already specify a host allowlist, or only the private-IP check?
- Do `watch` and `start_perception` have a maximum duration? Not checked.
- Does `route()` interception slow the frame-capture loop enough to matter? Measure it, as the post did.
