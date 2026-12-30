---
date: 2026-12-30
classification: build-plan
action: Run `npx -p anr-standard anr-audit` on UIPE's landing/docs, fix the top 2 failing checks, get UIPE listed in the ANR registry
source_brief: briefs/2026-12-30.md
---

## TL;DR
The action can't run as written. UIPE has no public URL. `landing/` is a Next.js app that was never deployed (BACKLOG still lists "before wiring production"), and `dirkknibbe/uipe` doesn't resolve via `gh`, so the repo is private or renamed. ANR's rubric also scores **SaaS APIs**: signup, API keys, free tier, pricing. A local OSS MCP server fails roughly 11 of its 19 checks by design. So the score would be noise. The cheap, real win is the 6 Tier-1 discovery checks: deploy the landing, add `/llms.txt`, and get UIPE into the **Official MCP Registry**. ANR pulls from that registry, so the listing is close to free once UIPE is in it.

## Key findings
- The CLI calls `agentnativeregistry.com/api/audit?url=…` by default, so the URL you audit gets sent to ANR. `--offline` runs only the local Tier-1 probes: `has_llms_txt`, `has_openapi_spec`, `has_mcp_server`, `docs_public`, `has_changelog`, `has_status_page` (source: anr-standard@2.1.0 tarball, `bin/anr-audit.mjs:37-93`, read statically, not executed).
- Full rubric (`rubrics/software-api.json`) has three sections. Discovery has 8 checks, including `mcp_in_registry` and `docs_code_examples`. Auth has 6: `api_key_auth`, `no_captcha`, and so on. Pricing has 5: `has_free_tier`, `usage_based_pricing`, and so on. Most of Auth and Pricing don't apply to a self-hosted tool (source: same tarball).
- ANR scores come from "live HTTP probes, the Official MCP Registry, and cited public docs". It claims 1,480+ tools and 1,300+ MCP servers. Listing updates go by email (alex@agentnativeregistry.com). I found no self-serve submit form (source: https://agentnativeregistry.com).
- The package is 2 weeks old (published 2026-12-16) and has a single npm maintainer, `wonderstorms`. The repo is `cushmachine/anr-standard`. It has zero dependencies, so `npx` risk is low, but run it pinned (`anr-standard@2.1.0`) (source: https://registry.npmjs.org/anr-standard).
- UIPE landing lives at `~/uipe/ui-perception-engine/landing/` with `app/` and no `public/`, so no `llms.txt` or `robots.txt`. It still uses the deprecated `@vercel/kv` (source: `landing/BACKLOG.md:35`).

## Existing players / prior art
- Agent Native Registry: 0–100 agent-readiness directory plus a zero-auth MCP server. https://agentnativeregistry.com
- Official MCP Registry: ANR's upstream for `has_mcp_server` and `mcp_in_registry`. Publishing to it is the leverage point.
- llms.txt convention: a single static file. It is the cheapest Discovery check to pass.

## Concrete next steps for Dirk
1. **Decide public vs. private** (5 min). If UIPE's repo stays private, stop here. ANR has nothing to probe.
2. **Deploy `landing/` to Vercel** (about 1 hr, including the `@vercel/kv` → Upstash swap or stubbing the waitlist API). Add `public/llms.txt` that points at `docs/mcp-tools.md` content, plus a `/changelog` page.
3. **Run `npx -p anr-standard@2.1.0 anr-audit <url> --offline --md`** to see Tier-1 without sending the URL to ANR. Target 4/6: `llms_txt`, `mcp_server`, `docs_public`, `changelog`. Skip OpenAPI and status page because UIPE has no HTTP API.
4. **Publish UIPE to the Official MCP Registry** (needs a `server.json` and an npm or OCI package). That covers `has_mcp_server` and `mcp_in_registry`, and it's how ANR discovers servers.
5. **Then email ANR** to request a listing under 🛠️ Dev tools. Draft: "UIPE: open-source MCP server giving agents structured UI perception (scene graph, affordances, timeline). Listed in the Official MCP Registry as <name>. Site: <url>, llms.txt: <url>/llms.txt. Self-hosted, no signup, so Auth/Pricing checks don't apply. Happy to supply evidence URLs."

## Open questions
- Does ANR score self-hosted, no-account tools as N/A, or as failures on Auth and Pricing? This decides whether a listing helps or hurts UIPE's look.
- Is UIPE meant to be public yet? The landing BACKLOG suggests it's still pre-launch.
- The brief's idea of a UIPE agent-readiness probe for the web-UI half of ANR may be a better use of this than getting listed. It deserves its own brainstorm.
