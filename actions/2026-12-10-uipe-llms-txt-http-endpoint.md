---
date: 2026-12-10
classification: build-plan
action: Add llms.txt + a curl-able HTTP endpoint for one UIPE capability, then log for a week whether agents call it more than the MCP tool
source_brief: briefs/2026-12-10.md
---

## TL;DR
Half of this action is worth doing today. The other half can't work yet. UIPE has **no hosted MCP endpoint**: it runs only over stdio on your Mac, and `mcpaasta.uipe.dev` returns 404. So no outside agent can call either path, and a week of logs would read 0 vs 0. Ship `uipe.dev/llms.txt` today (≈20 min) and log which agents fetch it. That is the one real signal you can measure this week. Design the HTTP endpoint as the core, with MCP as a thin wrapper over it, and deploy them together when the hosted product ships. Don't build the HTTP endpoint just to run the comparison.

## Key findings
- UIPE MCP is stdio only. Claude config runs `node …/dist/src/mcp/index.js`, and the repo has no HTTP listener: no `listen(`, Streamable HTTP or SSE transport in `packages/core/src/mcp/`. Today the only caller is you. (source: `~/.claude.json`, `ui-perception-engine/packages/core/src/mcp/server.ts`)
- `https://uipe.dev` → 200 (the Next.js landing page, "Ships as an MCP server"). `https://uipe.dev/llms.txt` → 404. `https://mcpaasta.uipe.dev` → 404. (source: curl, 2026-12-10)
- The landing app already has an API route (`landing/app/api/waitlist/route.ts`). It's a Next.js app, so `llms.txt` is a single static file in `public/`. No new infra needed.
- llms.txt v2.1: thousands of sites publish one, Anthropic, OpenAI and Gemini all ship one, and Chrome Lighthouse checks for it in its agentic-browsing audits. Format: H1 name, blockquote summary, then H2 sections of markdown links. Each page should also have a `.md` twin at the same URL. (source: https://llmstxt.org)
- The iko.run "97 HTTP / 0 MCP" stat comes from one self-reported post. HN has no story for it (source: https://hn.algolia.com/api/v1/search?query=iko.run). Treat it as a single data point. Its tool was a static host that needs no account, where curl is the obvious path. A headless browser that costs compute is a different shape.
- The same brief says agents drop optional headers after the first call (`X-Agent-Name` fell from 58%→42%). If you log, use User-Agent/IP fingerprinting and don't ask agents to identify themselves.

## Existing players / prior art
- llmstxt.org — the spec, plus parsers in Python/JS — https://llmstxt.org
- Anthropic / OpenAI docs llms.txt — reference examples to copy the structure from — linked from https://llmstxt.org
- iko.run — the HTTP-first agent host behind the lead stat — (source URL not in pipeline data)
- Browserbase / Firecrawl — browser-as-API products that put plain REST first and MCP second. Their API-first pattern supports "MCP wraps HTTP".

## Concrete next steps for Dirk
1. **Today, 20 min:** add `landing/public/llms.txt`. It needs: H1 `UIPE`, a one-line summary, a `## Tools` section listing the 12 MCP tools (`navigate`, `get_scene`, `get_affordances`, `act`, …), each with one line and a link to a `.md` doc, and a `## Status` line: "alpha, self-hosted MCP over stdio; hosted API on waitlist". Deploy it to Vercel.
2. **Same PR:** add Vercel log drain or middleware logging for `/llms.txt` hits, recording User-Agent only (ClaudeBot, GPTBot, PerplexityBot, `curl`, …). That's this week's real experiment: *do agents discover UIPE at all?*
3. **Design doc only (no code):** spec `POST /v1/scene {url}` → `get_scene` JSON as the core API in the MCPAASTA design. The hosted MCP's `get_scene` should call the same handler. It needs bearer auth and per-call metering from day 1, because an open headless-browser endpoint is an SSRF and compute-abuse risk.
4. **When hosted ships:** run the HTTP vs MCP comparison then. Log the transport per request in the shared handler, so the comparison is a single field in your logs.

## Open questions
- Do llms.txt fetches from crawlers (GPTBot etc.) count as agent interest, or only fetches from runtime agents (Claude Code's `WebFetch`, `curl`)? Decide before reading the logs.
- Is `get_scene` the right first capability to expose? Or is `detect_elements` the clearer curl demo, since it's stateless and needs no prior `navigate`?
- Does Vercel's free tier keep enough request logs for a week of UA analysis, or do you need a drain?
