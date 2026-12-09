---
date: 2026-12-09
classification: build-plan
action: Point UIPE at Walmart's and Amazon's product → cart path, capture where each blocks or allows an agent (first Agent-Friendliness Index data point + demo screenshot)
source_brief: briefs/2026-12-09.md
---

## TL;DR
Do Walmart live, but not Amazon. Amazon's answer is already public, and driving its cart with automation means stepping into an active lawsuit. Amazon's robots.txt disallows `/gp/cart` for *every* user agent and blanket-disallows a long list of named agent UAs, including `GoogleAgent-Shopping`, `GoogleAgent-Mariner`, `ClaudeBot`, `Copilot` and `meta-externalagent`. Amazon is also in court with Perplexity over the Comet shopping agent; the injunction appeal was argued June 2026. Walmart's robots.txt doesn't touch product (`/ip/`) or cart paths, only `/search` and `/account/`. So the first index row should record **policy signals** for both merchants plus a **live UIPE run on Walmart only**, starting from a product URL instead of search.

## Key findings
- Amazon `User-agent: *` → `Disallow: /gp/cart`. The cart is off-limits to any bot by Amazon's own stated policy (source: https://www.amazon.com/robots.txt)
- Amazon names agent UAs with `Disallow: /`: GoogleAgent-Shopping, GoogleAgent-Mariner, Gemini-Deep-Research, ClaudeBot, Copilot/CopilotNative, MistralAI-User, Devin, meta-externalagent. That list *is* an index column: "explicit agent denylist: yes" (source: same)
- Amazon returned 403 to our plain fetcher on its Conditions of Use page. Even reading the ToS is bot-walled (source: amazon.com/gp/help/...nodeId=508088)
- Walmart `User-agent: *` disallows `/search*` and `/account/` but not `/ip/` or cart. It has no named-agent denylist, which fits Walmart shipping cart+checkout inside Meta Muse (source: https://www.walmart.com/robots.txt; brief 2026-12-09)
- Amazon v. Perplexity (Comet): Amazon sent a legal threat in Nov 2025 and an injunction appeal was argued June 2026. Automating Amazon's cart puts you on the wrong side of a live legal fight (sources: https://www.cnbc.com/2025/11/04/perplexity-ai-amazon-bullying-comet-browser.html, https://www.youtube.com/watch?v=O0e3vJP63FE)

## Existing players / prior art
- browser-use: sells "90.5% through bot walls". Its pitch is evasion, so an *honest* index (allowed vs. blocked) is a different product — https://github.com/browser-use/browser-use
- Meta Muse × Walmart: the sanctioned path, where the merchant opts in to agent checkout (brief 2026-12-09)
- Perplexity Comet: the unsanctioned path, now being litigated (CNBC link above)

## Concrete next steps for Dirk
1. **Write an index schema first (~20 min):** `merchant, robots_cart_disallowed, named_agent_denylist[], tos_fetchable, product_page (allow/challenge/block), add_to_cart (allow/challenge/block), sanctioned_agent_channel`. Fill the Amazon row from this dossier with zero automation: cart = blocked-by-policy, sanctioned channel = none.
2. **Run UIPE on Walmart (~45 min):** start at a fixed `/ip/<id>` URL (search is robots-disallowed), click Add to cart, and stop at the cart page with no login or checkout. Capture the UIPE perception snapshot and screenshot at each step, plus any PerimeterX/"press & hold" challenge.
3. **Amazon (~5 min, optional):** a *single* human-paced UIPE load of one product page, no cart click, just to record whether a bot wall fires on view. Skip it if you'd rather keep a clean line.
4. **Demo screenshot:** a two-column card showing the Walmart run (live, per-step result) next to Amazon (robots.txt excerpt + "agents denied by policy"). That contrast is the pitch.
5. **Next index rows:** a policy-only scan (robots + named UAs) of ~20 merchants is a Bun script against public files. It's legal and cheap, and it gives you breadth before you do live runs.

## Open questions
- Outcome of the Perplexity appeal: was the injunction upheld? That decides whether "blocked by policy" is also "blocked by law."
- Does Walmart's bot wall (PerimeterX/HUMAN) fire on headless UIPE at add-to-cart even though robots allows it?
- Does UIPE identify itself with a distinct UA? An honest index should run as a declared agent, not a disguised one.
- The ui-perception-engine MCP failed to connect in this session (CONNECTION_CLOSED). Check it before the Walmart run.
