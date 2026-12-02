---
date: 2026-12-02
classification: research
action: List every UIPE tool that can change page state and confirm any observe-only mode is enforced at the browser-context level, not by filtering tool arguments
source_brief: briefs/2026-12-02.md
---

## TL;DR
UIPE has **no observe-only mode at all** — no env flag, no tool annotations, no gating — so there is nothing to confirm and nothing broken in the "read-only the code didn't keep" sense. Of 17 MCP tools, 2 change page state on purpose (`navigate`, `act`); there is no arbitrary-`evaluate` tool. Don't add an argument filter. If you ever want an observe-only mode, build it as two layers: don't register `act`, and abort non-GET requests on the browser context. Until UIPE attaches to a logged-in session, that mode is YAGNI — the cheap win today is honest labelling.

## Key findings
Audited `~/uipe/ui-perception-engine` at `8f0c430` (branch `feat/animation-taste-dataset`), `packages/core/src`.

- **17 tools registered** (`mcp/server.ts:31-47`). State-changing by design:
  - `navigate` (`server.ts:92`) → `page.goto`
  - `act` (`server.ts:173`, dispatch in `browser/actions.ts:12-52`): `click`, `clickSelector`, `type` (fill / keyboard), `scroll`, `hover`, `navigate`, `back`, `pressKey`, `setViewport`. Only `wait` is passive.
- **No `evaluate` tool is exposed.** Every `page.evaluate` runs fixed, UIPE-authored code; the agent cannot pass script text.
- **The other 15 tools read, but are not zero-footprint.** The input and mutation collectors install listeners and `window.__uipe*` flags in the page's main world (`pipelines/temporal/collectors/input.ts:65`, `mutation.ts:61`), attached on `navigate`. A page can detect it is being observed. Not a write to the site, but not invisible.
- **No `readOnlyHint` / `annotations` anywhere in `src`** — clients can't tell `get_scene` from `act`.
- **Blast radius is already small:** each launch is `chromium.launch` + a fresh `newContext` (`browser/runtime.ts:45-46`) — no persistent profile, no cookies. `file:`/`data:`/`javascript:` URLs are rejected on both goto paths (`runtime.ts:93`, `actions.ts:42`).- MCP spec: clients MUST treat tool annotations as untrusted — hints are labelling, not enforcement (source: https://modelcontextprotocol.io/specification/2025-06-18/server/tools).
- Playwright `context.route()` does not see requests handled by a service worker unless the context sets `serviceWorkers: 'block'` (source: https://playwright.dev/docs/network). UIPE is on `playwright ^1.51`, which has `routeWebSocket`.

## Existing players / prior art
- Playwright MCP — marks each tool "Read-only: true/false" and gates tool groups with `--caps`; states its origin allow/block lists "do not serve as a security boundary" — https://github.com/microsoft/playwright-mcp
- bot2botlabs audit (today's brief, not re-fetched) — read-only modes that held were enforced at DB role / credential, not by inspecting text.

## Concrete next steps for Dirk
1. **(10 min) Label honestly.** Add `annotations: { readOnlyHint: true }` to the 15 read tools and `readOnlyHint: false` to `navigate` and `act`. Add one README line: "UIPE has no read-only mode."
2. **Decide if observe-only is a real need.** It becomes one the day UIPE attaches to a logged-in browser (`connectOverCDP` / persistent profile). Not before.
3. **If yes, spec it as two layers — neither is an argument filter:**
   - Capability: `UIPE_OBSERVE_ONLY=1` → `act` is never registered.
   - Browser context: `newContext({ serviceWorkers: 'block' })` + `context.route('**/*', …)` aborting everything except GET/HEAD, + `routeWebSocket` to close sockets.
   - One integration test: in observe-only mode, a form POST on a fixture page never reaches the server.
4. **Define the claim precisely:** "no non-GET request leaves the context" — not "page state never changes." `navigate` to a GET URL with side effects (logout links) still gets through; say so in the docs.

## Open questions
- Does `watch` / `start_perception` add further page-side footprint beyond the two collectors? (`FrameCapture.start` and `frame-loop.ts:229` not traced end to end.)
- Should the main-world observers move to an isolated world so pages can't detect or tamper with them?
- For the brief's "agent-checkout readiness test" idea, UIPE must act — is observe-only then a per-session flag rather than per-server?
