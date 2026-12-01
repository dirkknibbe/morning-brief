---
date: 2026-12-01
classification: research
action: Read Cloudflare's Search for Agents docs, curl `/.well-known/search` on a Cloudflare-fronted site, decide whether UIPE should detect and use it before rendering
source_brief: briefs/2026-12-01.md
---

## TL;DR
Yes, detect it, but not "before rendering" and not by probing. The endpoint is advertised in `<meta name="agent:endpoint">` tags that UIPE already sees in any DOM it loads, so detection costs zero extra requests. Treat it as a hint UIPE surfaces ("this site has a search endpoint, here is the URL template"), not as a replacement for perception: it returns retrieved text chunks up to 24-48h stale, with no state, layout, or interaction. Adoption today is near zero outside Cloudflare's own properties (0 of 7 popular sites probed), so this is a 1-2 hour feature, not a roadmap item.

## Key findings
- **Response shape, measured.** `GET /.well-known/search?q=...` returns `200 text/markdown`: `# Search results for: "<q>"`, then one `## <source path> (score: 0.xxx)` section per chunk separated by `---`, or `No results found.`. Scores descend from 1.000. `503` + `Retry-After` means still indexing. (source: https://developers.cloudflare.com/.well-known/search)
- **No `q` returns a self-describing help page** (812 bytes of Markdown with usage and limits: `q` max 8000 chars, `QUERY` body max 64 KiB). Cheap existence check if ever needed. (source: https://blog.cloudflare.com/.well-known/search)
- **Discovery is in the page head.** Four meta tags: `agent:instructions`, `agent:endpoint` (`https://host/.well-known/search?q={query}`), `agent:method`, `agent:documentation`. Confirmed live on blog.cloudflare.com and developers.cloudflare.com. With Markdown for Agents on, the same data arrives as YAML front matter under `agent:`. No `Link` header is used. (source: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/)
- **Responses are large.** One query returned 50 sections, 54 KB, in 1.6s. Docs say the default is 10 chunks, so the limit is per-site configurable. UIPE would need to truncate by score or count before handing results to a model.
- **Retrieval only, and stale by design.** No generated answer. Defaults: hybrid vector + keyword, RRF fusion, 1,024-token chunks, match threshold 0.4, sync every 24h, similarity cache 48h, subdomains off, crawl depth 5 hops. It cannot see logged-in state, client-rendered state, or anything that changed today.
- **Still gated.** Requests remain subject to the site's WAF and AI Crawl Control, so a headless client can be blocked from the endpoint just as it is from the page.
- **Adoption probe.** `/.well-known/search` returned 404 on discord.com, shopify.com, openai.com, news.ycombinator.com, vercel.com, stackoverflow.com, and 403 on npmjs.com. www.cloudflare.com 301s. Beta, opt-in toggle.

## Existing players / prior art
- Cloudflare Markdown for Agents — per-page Markdown via `Accept: text/markdown`; complements search — https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/
- llms.txt — static site-authored index, no query — https://llmstxt.org
- `/.well-known/api-catalog` (RFC 9727) — Cloudflare's blog advertises it in a `Link` header alongside search
- HTTP `QUERY` method — safe, body-carrying alternative to GET; the endpoint accepts both

## Concrete next steps for Dirk
1. In UIPE's page-load path, read `meta[name^="agent:"]` from the DOM it already has and attach `{ endpoint, method, instructions }` to the perception result. No probing of `/.well-known/search` on sites that do not advertise it.
2. Decide the consumer: recommended is to expose the template to the calling agent as a capability and let it choose. Do not auto-query; UIPE does not know the agent's question.
3. If a query helper is added later, cap output (top 5 sections or ~8 KB) and label it "site-provided index, up to 48h stale".
4. One test: fixture HTML with the four meta tags yields the parsed hint; fixture without them yields none.
5. Skip the "agent-readiness probe MCP tool" spark for now. With adoption this low, the probe would return "nothing" almost every time.

## Open questions
- Where UIPE's load path extracts head metadata today was not inspected (the UIPE MCP server failed to connect this run), so the 1-2 hour estimate is unverified.
- Will `agent:*` meta names be adopted beyond Cloudflare, or stay vendor-specific? No standards-body reference was found in the docs.
- Search results are site-controlled text handed straight to a model: same prompt-injection surface as page content, but worth an explicit trust label.
- Free-tier limits and pricing for site owners were not checked; they drive adoption speed.
