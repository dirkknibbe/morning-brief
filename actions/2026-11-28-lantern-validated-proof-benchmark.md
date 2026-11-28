---
date: 2026-11-28
classification: research
action: Install Lantern Promos in Claude, run one checkout query, and record what its "validated" proof actually shows — benchmark for a non-developer UIPE receipt
source_brief: briefs/2026-11-28.md
---

## TL;DR
The MCP needs no auth, so I skipped the install, called it over raw JSON-RPC, and ran one real query (allbirds.com). Lantern's "validated" proof is **a state label plus a timestamp**: `state: "verified"` and `lastCheckedAt`. No screenshot, no cart contents, no before/after total, no way to replay the check. Of 49 Allbirds offers, **1 was verified and 48 unverified**. The product works as a receipt only because the assistant repeats "a real cart accepted it" and the shopper clicks the link. That sets a low bar for UIPE, and UIPE can clear it: a receipt that shows *what was seen* (cart before/after plus a screenshot hash) beats a bare label. Treat this as a benchmark for wording, not for what counts as evidence.

## Key findings
- **Proof = enum + time.** Offer states are `verified` (a real cart accepted it, with `lastCheckedAt`), `conditional` (worked on some carts, with `conditionText`), and `unverified`. The verified Allbirds code: `FLOCKFRIDAY`, checked `2026-11-28T05:02:45Z`, `checkedNow: false`, so the result was cached about an hour earlier. (source: `tools/call find_store_coupons` on https://mcp.lanternpromos.com/mcp)
- **Live check is a separate, slower tier.** `get_apply_link` with `items` (variantId + qty) "contacts the store live… up to ~45s" and returns `code`, `discountMinor`, `currency`, `checkedAt`, plus a failure `reason` enum (`no_code_applied | not_checked | no_codes | no_apply_link`). That is the closest thing to a real receipt: a saving amount on a specific cart. (source: `tools/list`)
- **Negative results are first-class.** It has explicit reasons for "tested, nothing took" vs "never tried", and the server instructions tell the assistant to say "I checked Lantern Promos" even when nothing turns up. UIPE should copy this. (source: server `instructions` in `initialize`)
- **The trust language sits in the tool descriptions, not the data.** "Marked by whether a real cart accepted them" is written into the description so that the LLM repeats it. To a non-developer, the proof is a sentence the assistant says. (source: https://lanternpromos.com/)
- **Apply link = plain redirect.** `lantern.is/api/coupons/go/allbirds.com/FLOCKFRIDAY` returns 302 → `allbirds.com/discount/FLOCKFRIDAY`, Shopify's native discount URL. I saw no affiliate tag on this hop; the redirect is a click-counter ("counted link"). (source: curl redirect check)
- **HN launch signal is weak.** The post has 10 points, and the comments are all one-line praise ("Saved $120!") from new-looking accounts. Don't read it as organic demand. (source: https://news.ycombinator.com/item?id=50669286)

## Existing players / prior art
- Lantern Promos — cart-validated coupon MCP for consumer assistants — https://lanternpromos.com/
- Lantern Perplexity plugin (public repo) — https://github.com/lanterninc/lantern-promos-plugin
- Honey / Capital One Shopping — browser extensions that also try codes on a cart; no agent channel

## Concrete next steps for Dirk
1. **(5 min, optional)** Add it at claude.ai/customize/connectors → Custom → Web → `https://mcp.lanternpromos.com/mcp`, then ask "any working codes for allbirds?" The only thing left to see is how Claude *phrases* "verified" to you. The data shape is above.
2. Write the UIPE receipt spec as Lantern's 3 states plus evidence: `{state, checkedAt, checkedNow, observed: {before, after}, screenshotHash, reason}`. Keep the `reason` enum for negative results.
3. Add a non-developer sentence template to the spec, e.g. "UIPE saw the form submit at 09:14; confirmation page attached." That sentence is the product Lantern is really selling.
4. Fold this into the existing `actions/2026-11-23-uipe-verify-ui-outcome-spec.md` rather than starting a new doc.

## Open questions
- How often are "verified" codes re-checked? This single sample is ~1h stale, and the ratio was 1 verified of 49.
- How does Lantern make money? It says it's free, and the redirect showed no affiliate tag. It may use merchant deals or a later SKU.
- Does the live `get_apply_link` check leave any artifact a user could inspect, or only `discountMinor`?
