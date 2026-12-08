---
date: 2026-12-08
classification: research
action: Force a failing tool call against UIPE and check the response carries isError true, not error text in a normal result
source_brief: briefs/2026-12-08.md
---

## TL;DR
UIPE **passes check 1 for thrown errors, but fails it for precondition errors.** Any handler that throws (bad URL in `navigate`, invalid args, Playwright timeout) is caught by the MCP SDK and returned with `isError: true`. But 6 "call X first" paths return plain text with no `isError`. That is the exact anti-pattern from the SQL probe: the agent reads "No scene captured yet" as a successful result. The fix is about 6 one-line edits. Done as a static audit of `ui-perception-engine@27a4d85`. No live call was made because the UIPE MCP server failed to connect in this session.

## Key findings
- **Thrown errors → `isError: true` (pass).** SDK 1.27.1 `McpServer` wraps every handler exception in `createToolError(error.message)` → `{content:[text], isError:true}`. Only `UrlElicitationRequired` is re-thrown. (source: `packages/core/node_modules/@modelcontextprotocol/sdk/dist/esm/server/mcp.js:135-161`)
- **`act` sets `isError: true` explicitly** and runs the message through `sanitizeToolError` (mcp-4). It is the only handler that does. (source: `packages/core/src/mcp/server.ts:191-194`)
- **Precondition failures have no `isError` (fail).** All of these return a normal result: `server.ts:141`, `:162` ("No scene captured yet. Call navigate first."), `:212`, `:260`, `:382` ("No browser session. Call navigate first."), `:436` ("Not currently watching. Call watch first."). The tool did not do its job, so per the spec these are tool execution errors.
- **Side finding: the SDK wrapper bypasses mcp-4.** Errors thrown from `navigate` and the other non-`act` tools reach the client as raw `error.message`, not sanitized. Playwright messages carry URLs and call logs, and can carry host paths. The host-path guarantee only holds for `act`.
- **Spec basis:** the MCP spec separates protocol errors (JSON-RPC) from tool execution errors, which are "reported in tool results with `isError: true`", including API failures and invalid input. (source: https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
- **Legitimately not errors:** "No elements detected", "No console messages captured", "No failed network requests captured" are valid empty results. Leave them as they are.

## Existing players / prior art
- mcp-sql-probe: 13-check probe for SQL MCP servers. `isError` is check 1. (from today's brief; not fetched)
- MCP TypeScript SDK `createToolError`: the default wrapping UIPE already relies on.

## Concrete next steps for Dirk
1. **Confirm live (2 min):** with no prior `navigate`, call `get_scene` through any MCP client. Expect `isError` to be missing, which confirms the fail. Then `navigate("http://localhost:1")` should return `isError: true` with an unsanitized `net::ERR_CONNECTION_REFUSED` message.
2. **Fix (15 min, one PR):** add a `preconditionError(msg)` helper returning `{content:[{type:'text',text:msg}], isError:true}`. Use it at the 6 lines above.
3. **Same PR:** wrap the non-`act` handlers (or just `navigate`) in a try/catch that calls `sanitizeToolError`, so mcp-4 holds everywhere, not only for `act`.
4. **Lock it in:** add one unit test that calls `get_scene` before `navigate` and asserts `isError === true`. This is UIPE's first "promise probe" check, and it is reusable if the probe-as-a-service idea goes anywhere.

## Open questions
- Do Claude Code and other hosts actually change behavior on `isError` for "call navigate first"? Or do models recover from the text alone, which would make this cosmetic?
- Should "Not currently watching" count as an error, or as an idempotent no-op?
