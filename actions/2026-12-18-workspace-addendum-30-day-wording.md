---
date: 2026-12-18
classification: research
action: Get the exact wording of Google's 30-day rule and "AI agent" definition from the Nov 24 Workspace post, to decide if the retention kit is real
source_brief: briefs/2026-12-18.md
---

## TL;DR
The retention kit is not a product. The blog post never says "30 days"; the number is in the Workspace AI Tools Addendum, and it applies to "Google Technical Information", a term defined to *exclude* user data while listing embeddings and memory indexes as examples. The tighter rule sits next to it: derived data may be processed only "to fulfill active, user-authorized tasks", and everything must go when the user disconnects. Purging at day 29 is a TTL index; re-deriving at day 29 is background processing that clause forbids. Drop the kit. (My reading, not legal advice.)

## Key findings
- **The post gives no number:** the Addendum "prohibits… storing certain data derived from use of Workspace APIs for extended periods of time". (source: https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)
- **The 30-day rule, verbatim (clause 2b):** "Store any Google Technical Information for more than 30 days". (source: https://workspace.google.com/terms/ai-tools, last modified 2026-11-24)
- **What that covers, verbatim:** "information related to the GWS Service(s) obtained or derived from access to or interaction with the GWS Access Point(s) (including vector embeddings, memory indexes, user profiles, organizational graphs, and findings) or from failure patterns established from calls to GWS Access Points. Google Technical Information does not include any user data." The last sentence fights the examples: an embedding of a user's email could be either.
- **"AI Agents", verbatim:** "goal-oriented artificial intelligence (AI) systems or workflows that perform actions or tasks on your behalf in a supervised or autonomous manner." The MCP rule is wider: any tool that "is or is driven by an AI Agent, an AI Harness or an AI model or service employing an AI model." One LLM call in the loop is enough.
- **The clauses that actually bite a RAG index:** 2a/2c ban processing "for any purpose other than to fulfill active, user-authorized tasks"; 2d bans retaining user data or derived data "after you have disconnected the GWS Access Tool or revoked its access". Neither has a day count.
- **Internal exemption is narrower than the brief said.** It waives the MCP requirement and Scaled-tier billing, not retention: the attestation makes you agree to the Addendum. Needs a Workspace super admin and internal-only OAuth. (source: https://developers.google.com/workspace/guides/quota-dashboard)
- **Docs and terms disagree.** Docs say "Internal agentic use cases aren't required to use MCP"; Addendum clause 1 has no internal carve-out. (source: https://developers.google.com/workspace/tools-safety)

## Existing players / prior art
- Vector-store TTLs (MongoDB TTL indexes, Redis `EXPIRE`) — the purge half of the kit already ships in the databases buyers use
- Earlier dossier — `actions/2026-11-26-workspace-mcp-feb1-audit.md` — its "30-day embedding cap" came from a secondary source; this supersedes it

## Concrete next steps for Dirk
1. **Kill the retention kit spark.** The purge is one TTL index; the re-derive loop is the risky part, not the valuable part.
2. **Correct the brief's framing** (10 min): "30-day cap on embeddings" should read "30-day cap on Google Technical Information; standing indexes are constrained by the active-task clause."
3. **Optional explainer post** (about 2 hours): quote clauses 1, 2a-2d and the GTI definition, show the ambiguity, describe the compliant shape (fetch at query time via MCP, cache under 30 days, delete on disconnect).
4. **Keep the MCP migration checker spark alive instead.** Clause 1's "driven by… an AI model" wording gives it a crisp detection rule.

## Open questions
- Does Google treat an embedding of user content as user data (no day count) or Google Technical Information (30 days)? No FAQ found.
- Does re-embedding reset the 30-day clock, or count as non-task processing?
- Do hobby agents on personal gmail.com count as "external"? Looks so; unconfirmed.
