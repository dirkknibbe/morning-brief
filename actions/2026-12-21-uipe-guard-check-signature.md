---
date: 2026-12-21
classification: build-plan
action: Write the UIPE guard-check tool signature (inputs, allow/deny, receipt fields) on one page, using Monzo's "check before run" flow as the reference
source_brief: briefs/2026-12-21.md
---

## TL;DR
Write the page, but change one word: the guard check must not be a *tool*. Monzo's check "runs separately from the agent to ensure that the agent cannot change how it operates". A check the agent chooses to call is one it can skip. Make it an internal function that wraps every `registerTool` handler, with three outcomes (allow, deny with reason, stop), not two. A draft signature is below; edit it rather than start blank. About 30 minutes.

## Key findings
- **Monzo has three outcomes.** "Approve it, reject it and explain why so the agent can try a safer approach, or stop the test entirely." Stop is the kill switch missing from the Dec 19 audit. (source: https://monzo.com/blog/using-ai-agents-to-test-our-banks-security)
- **Two layers, cheap one first.** Deterministic rules approve, block, and enforce run-time and token-spend limits. AI reviewers run after and read the test history, so benign steps cannot add up to a risky one. UIPE v1 needs only the deterministic layer; the input carries history counters so a reviewer can be added later. (same source)
- **Denied calls are logged too.** "Every proposed action and decision is recorded in an audit log." UIPE logs navigations and `act` failures only. (same source)
- **Claude Code's PreToolUse hook has the same shape:** `permissionDecision` (allow/deny/ask/defer) plus `permissionDecisionReason`; the deny reason is shown to the model. (source: https://code.claude.com/docs/en/hooks)
- **Receipts would leak secrets.** `act:type` accepts `text` up to 10,000 chars (`packages/core/src/mcp/act-schema.ts:17`), which can be a password. Store a hash of args, never raw args.
- **UIPE has no session id or audit concept** in `packages/core/src` (grep at `27a4d85`). Both are new.

## Draft signature (the one page)
```ts
// Internal. Called by a wrapper around every registerTool handler,
// and by the context.route() handler with tool: 'network'.
type GuardInput = {
  callId: string;              // uuid per proposed call
  sessionId: string;           // one per MCP connection
  tool: string;                // 'act', 'navigate', 'network', ...
  actionType?: string;         // act.type: 'click', 'type', ...
  args: unknown;               // after zod parse
  pageOrigin: string | null;   // where the browser is now
  targetOrigin: string | null; // where this call would go, if known
  history: { calls: number; denies: number; elapsedMs: number; visionCalls: number };
};

type GuardDecision =
  | { decision: 'allow' }
  | { decision: 'deny'; rule: string; reason: string }  // returned to agent, isError: true
  | { decision: 'stop'; rule: string; reason: string }; // session closed, later calls refused

type Receipt = Omit<GuardInput, 'args' | 'history'> & {
  ts: string;
  argsHash: string;            // sha256, no raw args
  decision: 'allow' | 'deny' | 'stop';
  rule?: string; reason?: string;
  policyVersion: string;       // hash of the config in force
  outcome: 'ok' | 'error' | 'timeout' | 'not_run';
  durationMs: number;
};
```
v1 rules, all deterministic: origin allowlist, read-only, per-call timeout, session caps on calls, elapsed time and vision calls. Three denies in a row returns `stop`.

## Existing players / prior art
- Monzo agent pentest platform — independent pre-action safety system — https://monzo.com/blog/using-ai-agents-to-test-our-banks-security
- Claude Code PreToolUse hooks — allow/deny/ask with reason, outside the model — https://code.claude.com/docs/en/hooks

## Concrete next steps for Dirk
1. **(15 min)** Paste the draft into a UIPE design doc. Cut any field you cannot name a reader for.
2. **(10 min)** Decide where receipts go. A JSONL file per session is enough for stdio.
3. **(5 min)** Decide if `stop` ends the process or only the session.
4. **First PR (TDD, ~1 hour):** `packages/core/src/mcp/guard.ts` with the three types, a pure `checkAction(input, policy)`, and `withGuard(handler)`. Tests: deny off-allowlist navigate, deny `act:type` in read-only, receipt written on deny, `stop` after three denies.

## Open questions
- Does UIPE need `ask` (human approval)? I did not verify what MCP offers as a channel to the user.
- Is the receipt something agent-commerce buyers want (the brief's Walmart spend caps), or only an internal log? That decides whether it gets signed.
