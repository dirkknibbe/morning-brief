---
date: 2026-12-06
classification: research
action: List VisualCI's MCP tools from its demo build and write down 3 things UIPE's temporal view answers that a base/head/diff image can't
source_brief: briefs/2026-12-06.md
---

## TL;DR
The tool list is public in `llms.txt`, so half the action is already done (below). "No sign-in" is only true for the web demo: the MCP server needs OAuth even for `visualci/demo`. The three temporal answers are real and grounded in UIPE's `get_timeline`, but the brief's "temporal diff is the part they don't have" overstates it: UIPE doesn't have it either. UIPE records one live session; it has no baseline and no base-vs-head comparison. VisualCI is a review workflow, not a rival. The cheap experiment is to upload a UIPE timeline to VisualCI as a JSON snapshot and let their differ do the comparing.

## Key findings
- **MCP tools** (source: https://visualci.com/llms.txt). Builds: `list_builds`, `get_build`, `get_snapshot`, `contact_sheet`, `snapshot_history`. Reviews: `review`, `review_page`. Comparison: `create_build`, `upload_snapshots`, `finalize_build`. Org/project: `whoami`, `list_organizations`, `get_organization`, `create_organization`, `update_organization`, `create_project`, `get_project`, `update_project`, `create_project_token`, plus a delete tool (name truncated in my fetch). Also `support_send`.
- **`get_snapshot` returns** base, head and diff images, changed regions, a text diff; for JSON/HTML, changes by JSON path. Every answer is about an end state.
- **Sign-in:** the web demo at https://app.visualci.com/visualci/demo is public and read-only. Over MCP, `get_build`/`get_snapshot` work on the demo "for anyone signed in" (GitHub OAuth creates an account). I did not sign in or call the tools.
- **Their fix for motion is to suppress it:** install.md recommends `threshold: 0.1` for browser screenshots plus ignore rules for values that change every run (source: https://visualci.com/install.md).
- **Demand is unproven:** Show HN had 3 points and 2 comments, both from the founder, who describes cold outreach to OSS repos. The lead pitch is PDF diffing (founder runs DocSpring), not UI (source: https://news.ycombinator.com/item?id=50781361).
- **Pricing:** Apache-2.0, self-hostable, free for open source, paid from $29/mo for 1M credits; 10 credits per image diff, 5 per text diff (same sources).
- **UIPE side** (read from `~/uipe/ui-perception-engine` at `8f0c430`, nothing run; the UIPE MCP server did not connect): `get_timeline` returns input, mutation, network-request/response, animation-start/end and phash-change events on one clock (`packages/core/src/mcp/tools/get-timeline.ts:24`). Animation verifiers exist for keyframes, interpolation and deviation.

## Three things the temporal view answers
1. **What caused the change.** Click at t=120 → request → mutation → animation, in order. A diff image shows that pixels moved, never why.
2. **Whether the path was right when the end state is identical.** A broken transition, a layout shift that settles, or an error state that flashes and clears all produce a zero diff. Timeline events and the animation verifiers catch them.
3. **When it settled.** What loaded late and how long until the last phash-change. This also explains flaky screenshots (captured mid-animation), which VisualCI can only threshold away.

## Existing players / prior art
- VisualCI — snapshot review for agents over MCP — https://visualci.com
- Percy, Chromatic, Argos — incumbent static screenshot diffing; not fetched today.

## Concrete next steps for Dirk
1. **Open the web demo** (2 min): https://app.visualci.com/visualci/demo. Look at one screenshot diff and the JSON diff.
2. **Capture one timeline** (10 min): `start_perception` on a page with a transition, click once, `get_timeline`, save the JSON. That file is the evidence for the three points above.
3. **Check it diffs** (8 min): record the same flow twice and diff the two JSON files by hand. If timestamps make every line differ, a temporal diff needs normalisation (event order and types, not ms) before it is a product.
4. **Only if step 3 looks clean:** sign in to VisualCI (free for OSS) and `upload_snapshots` both timelines as `format: json` with an ignore rule on timestamp paths. That gives base/head review for timelines with zero new UIPE code. Untested.

## Open questions
- Does VisualCI freeze animations before capture, or leave that to the test runner?
- Is a UIPE timeline deterministic enough across runs to diff at all? Step 3 answers this.
- Would a snapshot-review user pay for timeline diffs, or is this only interesting to UIPE?
