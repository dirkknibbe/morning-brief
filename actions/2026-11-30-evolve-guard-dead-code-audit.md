---
date: 2026-11-30
classification: research
action: Read evolve-guard's trick table and run its dead_code_reason check on the last 10 factory/action-research merges; count how many would be flagged
source_brief: briefs/2026-11-30.md
---

## TL;DR
The action can't run as written: evolve-guard is Python-only static analysis and this repo is 100% TypeScript (73 `.ts`, 0 `.py`). I ran a manual TS analog of `dead_code_reason` instead (new top-level definition with no non-test use at that commit) over the last 10 code commits on `origin/main`: **0 of 10 flagged, 135 new definitions checked**. Action-research merges are markdown only, so there is nothing for the check to inspect. The sample shows no sign of the hole the lead describes; these commits landed through numbered PRs, not a self-merging loop (I did not verify who reviewed each). Skip adopting the tool; the useful part is the lesson list.

## Key findings
- evolve-guard is "pure static analysis on a git working tree… standard library only (Python 3.9+)" and its checks are "heuristics over Python source". No TS support. (source: https://github.com/onlychaos420/Evolve-guardian)
- The repo is 1 star, 0 forks, 3 commits, posted to HN at 3 points and 0 comments. Not installed: an unvetted package from a 3-commit repo is a poor trade for a 30-minute check. (source: same; https://news.ycombinator.com/item?id=50691099)
- Their numbers: 1,616 attempts, 565 passed all gates, 330 auto-merged, 277 re-checked, 177 flagged, 45 touched a live function body, 13 suspicious, 1 live harm. Most flags were harmless dead code. (source: same README)
- Their best fix was not a smarter gate: "a small pinning test for every live behaviour we found broken". Second: run static checks before the test suite (milliseconds vs minutes). (source: same README)
- Local audit, `origin/main`, last 10 non-merge commits touching `src/*.ts` or `scripts/*.ts` (b09e077 back to 9090b14, 2026-05-31 to 2026-08-22): 135 new functions/consts/classes, 0 with zero non-test uses. Sanity check: the heuristic does see single-file names (e.g. `backoffDelay`, uses=2, files=1 in 83c0f45), so it is not blind.
- Limit of my check: it is a word-count grep, not an AST. It catches trick 1 (dead helper) only. Tricks 2-8 (self-vouching docstring, fake call site, dead parameter, hardening cold code) would pass it.
- No code has merged to `main` since 2026-08-22, so "last 10 merges" is a three-month-old sample.

## Existing players / prior art
- evolve-guard — 13 Python checks born from one home-PC self-improvement loop — https://github.com/onlychaos420/Evolve-guardian
- knip — the mature TS equivalent of trick 1 (unused exports, files, dependencies) — https://knip.dev
- ts-prune — older unused-export finder, in maintenance mode — https://github.com/nadeesha/ts-prune

## Concrete next steps for Dirk
1. Drop the "evolve-guard as a GitHub Action" spark for this repo. Python-only tool, and knip already covers the TS half for free.
2. If the factory ever auto-merges into a repo without your review, add `knip` as a pre-test step there (about 15 minutes). Until then the PR step is the gate.
3. Copy two lessons into `triggers/factory.md` (about 10 minutes): feedback prompts must say what *not* to do ("don't add a call just to make code look used"), and refuse dead code instead of asking the model to wire it in.
4. Separately: `src/parse-action.ts` returned the Opportunity Sparks text today, not the "Action today (30 min)" line. I used the real action from `briefs/2026-11-30.md:40`. The parser has uncommitted edits in `src/parse-ideas.ts` on `rehearsal`; check those first.

## Open questions
- Do factory builds in *other* repos (the per-idea repos `/build` creates) merge without review? That is where this hole would live, and I did not audit them.
- Would a real AST pass (knip) flag anything my grep missed? Unverified.
