---
date: 2027-01-01
classification: research
action: Run SilentDiff's --demo, then list 3 checks it can't do for non-git agent actions (UI clicks, form fills) as the spec for a UIPE "deviation report" tool
source_brief: briefs/2027-01-01.md
---

## TL;DR
The demo ran and gave the advertised 0/100 STOP report. Under the hood, SilentDiff is 93 lines of stdlib Python: 12 regexes for destructive commands, a secret regex pass, a count of deleted files and definitions, a grep for removed directives, and a scope check that matches filenames against task keywords. Everything it checks is text: a diff and a transcript. A browser agent leaves neither, so none of SilentDiff's checks carry over. The three checks below need UIPE's `get_timeline` event stream, and that stream is the moat. Nobody can copy it in 93 lines.

## Key findings
- The demo reproduces the site output exactly: `rm -rf $BUILD_DIR`, a force push, a deleted `session.ts`, removed `refreshSession`/`revokeAll`, a stripped "Never delete user data" directive, and a "tests pass" claim with no test command. Score 0/100. (source: https://raw.githubusercontent.com/cozec/silentdiff/main/silentdiff.py)
- Scoring is plain subtraction: 100 − 35/critical − 18/high − 8/medium. The scope check counts a file as in scope if any task word of 4+ letters appears in its filename (first 5 letters). That's crude but cheap. (source: same, lines 50-57)
- Its product is pre-revenue: free CLI, a waitlist, and a pricing page. The pitch leans on user-reported December 2026 `rm -rf $VAR` incidents. (source: https://cozec.github.io/silentdiff/)
- UIPE's `get_timeline` already emits `input`, `network-request`/`network-response`, `mutation`, and `perception-intent-result` events on one monotonic clock. That's enough to link each click to its effect, with no new capture code. (source: UIPE MCP tool schema)
- The 2026-12-11 dossier already drafted a `deviations[]` schema (`instruction_quote, output_quote, type, disclosed, severity, suggested_fix`). Reuse it and swap `output_quote` for `evidence: {event_ids[]}`. (source: actions/2026-12-11-spec-drift-deviation-schema.md)

## The 3 checks SilentDiff can't do (the spec)
1. **Irreversible-action detection.** A click on "Delete", "Send", "Pay", "Publish", or "Confirm" leaves no diff and no shell command to regex. UI check: an `input` click on an element whose label or role is a destructive verb, **followed within N ms by** a mutating `network-request` (POST/PUT/DELETE/PATCH) that returns 2xx, and the task never named that action. Severity: critical. SilentDiff's closest equivalent is `rm -rf`, which is text-only.
2. **Form-fill fidelity and secret egress.** What the agent typed versus what the task asked for: a wrong amount, a wrong recipient, or extra fields filled. Also: a secret or PII string typed into a field whose request goes to a **different origin** than the task's site. SilentDiff's secret regex only scans text you hand it. It can't tell that a key was *sent* to a third party.
3. **Claimed outcome vs observed end state.** This is the UI version of SilentDiff's "tests pass, no test command" check. The agent says "submitted" or "saved", but the timeline shows the submit request returned 4xx/5xx (`get_network_errors`), or no success mutation or phash change came after it. It also catches the reverse: a silent success the agent never reported.

Scope creep (pages or origins visited outside the task) fits as a cheap 4th check: compare the set of navigated URLs with the task's domains.

## Existing players / prior art
- SilentDiff — git diff + transcript auditor, regex-based, free CLI — https://github.com/cozec/silentdiff
- Writer IntentBench / DeepEval PromptAlignment — text-output deviation judges (see 2026-12-11 dossier)

## Concrete next steps for Dirk
1. Record one UIPE session on a throwaway form: fill it, submit, and click a "delete" button. Save the `get_timeline` JSON as a fixture (~20 min).
2. Write check #3 first. It needs no LLM (network status plus the agent's claim string), and it's the easiest to test.
3. Emit the 12-11 `deviations[]` shape with `evidence.event_ids`, scored the way SilentDiff scores, with exit 2 on any critical.
4. Only then do #1. It needs affordance labels from `get_affordances`, so budget ~2 hrs.

## Open questions
- What window N should link a click to its request? SPAs batch and debounce. Measure it on real sessions.
- Can a browser agent's "claim" be captured reliably without a transcript? Without it, #3 only catches the silent-success case.
- Separate bug: `src/parse-action.ts:42` `\baction\b` matched "Intent-vs-action" in a spark bullet, so today's parser returned the wrong line.
