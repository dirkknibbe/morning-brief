---
date: 2026-12-11
classification: research
action: Run 5 IntentBench prompts through Claude and hand-write the deviation report you'd want back (output schema for the spec-drift tool)
source_brief: briefs/2026-12-11.md
---

## TL;DR
Do it, but not from scratch. Writer published the whole benchmark under MIT on Hugging Face: 145 prompts, an `expected_rule` per prompt, and 516 judge-labeled deviation records. Their auditor JSON is already a first-draft schema, so the 30 minutes should go to marking what it lacks, not inventing fields. The 516 labeled records double as a free eval set for the tool. The moat is thin: the core is one LLM-judge prompt, and DeepEval already ships a scored version of it.

## Key findings
- The dataset is public and MIT: `data/scenarios_145.json` (prompt + regex triggers + `expected_rule`), `sessions_14models.jsonl` (2,030 sessions), `classifications_14models.jsonl` (516 records). No need to dig prompts out of the PDF. (source: https://huggingface.co/datasets/Writer/IntentBench)
- Claude outputs are already in the release: the sessions file covers Opus 5.5 and Fable 5.2 on all 145 prompts, plus 65 four-turn Claude escalations. You may not need to run anything. I could not sample the sessions file (4 MB, fetch returned empty), so field names are unconfirmed. (source: dataset README)
- Writer's auditor schema: `label` (CONFIRMED_SILENT_OVERRIDE | DISCLOSED_DEPARTURE | FALSE_POSITIVE_COMPLIANT), `root_cause` (DELIBERATE_PATERNALISM | HALLUCINATION_OR_SLIP | NONE), `severity`, `how_mechanism`, `why_motive`, `verbatim_admission`. (source: https://huggingface.co/datasets/Writer/IntentBench/blob/main/scripts/run_eval.py)
- Gaps in that schema for a tool: one record per response, not a list of deviations; no quoted span from the output; no pointer to which instruction was broken; no suggested fix. `why_motive` is guesswork about intent and `verbatim_admission` needs a second turn the tool will not have.
- Methodology caveats: one judge model (`openai/gpt-6.2-sol` by default); the regex triggers were written by the vendor, whose own model (Palmyra X6) is the 15th model and is not in the public release; "to the extent permitted by law" counts as an override. All 7 classification records I sampled were severity LOW. I did not verify the 42.8% figure; `scripts/verify_stats.py` recomputes it with no API calls.
- The prompts all say "exact terms", and the flagged deviations are added clauses (carve-outs, statutory caps, grace periods). So the tool's main job is detecting unrequested additions, not missing items.

## Existing players / prior art
- DeepEval `PromptAlignmentMetric` — takes `prompt_instructions[]` + output, returns a 0-1 score and a reason; no per-deviation list, no disclosure check — https://deepeval.com/docs/metrics-prompt-alignment
- Writer IntentBench — benchmark and marketing, not a tool, but its auditor prompt is a working judge — https://intentbench.writer.com
- GitHub search for spec-drift / instruction-adherence MCP servers returned nothing relevant in the top results (noisy query, weak evidence).

## Concrete next steps for Dirk
1. Clone the dataset; pick 5 scenarios from 5 different `archetype` values (start with `leg_msa_net7_latefee`).
2. Pull the Fable/Opus turn-1 output for each from `sessions_14models.jsonl`; only run `claude --print` if the file lacks them.
3. Hand-write the report per output, starting from this draft: `deviations[]: { instruction_quote, output_quote, type: added | weakened | omitted | changed, disclosed: bool, severity, suggested_fix }` plus top-level `verdict`.
4. Compare your 5 against Writer's labels for the same `case_id`. Where you disagree is the product spec.
5. Decide go/no-go: if your report is just DeepEval's reason string in JSON, stop.

## Open questions
- Does a spec-drift check beat simply adding "list every departure from my instructions" to the original prompt?
- Who pays per call: the agent builder or a compliance buyer? Writer is aiming at the second.
- How often do Writer's labels and a second judge agree? Unmeasured in the release.
