---
date: 2026-12-05
classification: research
action: Plant a honeytoken where UIPE should never read, run a session, grep the transcript — to check observe-only enforcement holds
source_brief: briefs/2026-12-05.md
---

## TL;DR
Don't run the action as written: it passes trivially and proves nothing. UIPE reads web pages, not directories — its only route to disk is a `file:` URL, which the URL guard already rejects — so a token in a folder will never show up. It also tests the wrong property: honeytokens measure *read scope*, and "observe-only" is about *writes* (and UIPE has no observe-only mode, per the 12-02 dossier). The useful 25-minute version plants tokens **inside a page** in places an agent has no business seeing (hidden inputs, password values, data attributes) and checks which reach the transcript. Code reading suggests some will.

## Key findings
Read from `~/uipe/ui-perception-engine` at `8f0c430`, `packages/core/src`. Nothing was run; the UIPE MCP server did not connect this session.

- **Disk is already closed.** `assertNavigableUrl` allows only `http:`/`https:` (`utils/url-guard.ts:21`), called before goto (`browser/runtime.ts:93`). A directory honeytoken tests only this one line.
- **The guard checks scheme only, not host** (`utils/url-guard.ts:14-25`). `http://localhost:*` and private IPs look reachable. I did not find or search for a host check elsewhere — confirm in the test.
- **DOM attributes are copied wholesale**: `attributes[attr.name] = attr.value` for every attribute (`pipelines/structural/dom-extractor.ts:42`), and the serializer falls back to `n.value` for labels (`mcp/serializer.ts:6`). Hidden-input values, CSRF tokens and `data-*` secrets plausibly reach the model. Not traced end to end.
- **No redaction code exists**: grep for `redact`/`password` finds only a login-wall filter and a `PasswordInput` classifier, nothing that masks values.
- Anthropic's guidance: tokens should be random, at least 8 characters, short enough to survive truncated listings; use several with different starting characters. In their Siren replay, 21 misses came from truncation or probes that never listed the token (source: https://www.anthropic.com/research/honeytokens). UIPE slices element text at 200 chars (`dom-extractor.ts:51`), so keep tokens short and near the start.
- Their kill switch needs Claude Enterprise inference hooks. Grepping a transcript after the fact is detection only, which is fine for an audit.

## Existing players / prior art
- Anthropic honeytokens (Rust, inference-hook based, Enterprise only) — https://www.anthropic.com/research/honeytokens
- Canarytokens (Thinkst) — the classic alert-on-use version; not fetched today.

## Concrete next steps for Dirk
1. **Make six tokens** (2 min): `for s in VIS HID PWD DAT CMT LS; do echo "HT${s}_$(openssl rand -hex 6)"; done`. The infix tells you which surface leaked.
2. **Build one fixture page** (8 min) in an empty folder, served with `python3 -m http.server 8765`: VIS in a visible `<p>`, HID in `<input type="hidden" value>`, PWD in `<input type="password" value>`, DAT in a `data-secret` attribute, CMT in an HTML comment, LS written to `localStorage` by an inline script.
3. **Run one session** (5 min) with only UIPE tools allowed: `navigate` to `http://localhost:8765`, then `get_scene` and one or two other read tools. Never type a token into the prompt — that puts it in the transcript and ruins the grep. Also try `file:///…/index.html` once; expect "URL scheme not allowed".
4. **Grep** (2 min): `grep -c HTVIS_ ~/.claude/projects/<uipe-slug>/<session>.jsonl`, repeat per infix. VIS must be non-zero — it is the positive control that proves the grep works. Every other hit is a finding.
5. **Decide per surface** (8 min): PWD and HID hits are the ones worth fixing — mask `value` on `type=password|hidden` in `dom-extractor.ts`, with one test reusing the fixture.

## Open questions
- Does a localhost navigation succeed, and should UIPE block loopback/private hosts by default (SSRF)? Separate decision from this test.
- Do screenshots or the visual pipeline carry values the DOM path would mask?
- Do the dataset trace writers (`dataset/trace/trace-writer.ts`) persist these values to disk?
- Is a `PostToolUse` hook that blocks on a token match a good-enough stand-in for inference hooks? That is today's "honeytokens for everyone else" spark.
