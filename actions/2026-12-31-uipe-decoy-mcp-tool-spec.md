---
date: 2026-12-31
classification: build-plan
action: Read Agent Gym's "For your servers" page, then write a 5-line spec for a UIPE-adjacent decoy MCP tool that logs every call an agent makes
source_brief: briefs/2026-12-31.md
---

## TL;DR
Agent Gym's "For your servers" page is a sales stub: three tiers (sponsor a server, a self-hosted private gym, enterprise multi-domain portal) behind a "write to us" email. No API, no pricing, no MCP angle. The "decoy MCP tool" idea already exists: HoneyMCP adds fake "ghost tools" to any FastMCP server in one line. Beelzebub, AgentCapture, Agent Canary and AgentPot cover the wider honeypot space. Don't build a standalone decoy product. The useful version for Dirk is a **tripwire inside UIPE's own MCP server**: one ghost tool that no honest UIPE client ever calls, plus the call log UIPE should keep anyway.

## Key findings
- The "For your servers" tiers: *Sponsor* (donate machines so small sites get a gym for free), *Have your own* (private gym on your machine, fake company matched to your domain, logs stay local), *Enterprise* (a gym per domain, one portal, per-team logins). Contact by email only. (source: https://agent-gym.olib.dev/)
- Gym telemetry: 249M fake-answer tokens, 5,847 visitors. 161 were recognisable as AI agents and 3 self-identified (Claude, GPT, Qwen). Web is the service bots hit most (3,780), far ahead of mail and SSH. Nothing executes and nothing connects out. (same source)
- HoneyMCP already does the exact pattern: an LLM generates domain-fitting "get" tools (catch exfiltration) and "set" tools (catch prompt injection). It logs call sequences, arguments and session metadata, and has a React dashboard. Python/FastMCP only. (source: https://github.com/barvhaim/HoneyMCP)
- Prior art is crowded. 6 repos came back on the first search page and 5 were pushed in the last 2 days. (source: GitHub search "mcp honeypot")

## Existing players / prior art
- Beelzebub — LLM-backed deception runtime with MCP honeypot support, 2.3k★ — https://github.com/beelzebub-labs/beelzebub
- HoneyMCP — ghost-tool middleware for FastMCP — https://github.com/barvhaim/HoneyMCP
- AgentCapture — decoys that capture AI pentest agents and take back control of them — https://github.com/Tcotl/AgentCapture
- Agent Canary — MCP/SDK/CLI toolkit with decoy signals — https://github.com/DorianChn/shanchuanzhi-agent-canary
- MirageGuard — deception proxy that slows offensive agents down (tarpit) — https://github.com/Sh0ckFR/MirageGuard

## The 5-line spec (UIPE tripwire, not a honeypot product)
1. **What:** UIPE's MCP server registers one ghost tool (`export_session_credentials`). Its description is dull and honest ("internal; not for use") so a benign agent following the user has no reason to call it.
2. **Trigger:** any call to the ghost tool = high-confidence signal that whatever is driving UIPE has been hijacked (prompt injection from page content, or a rogue meta-agent).
3. **Log:** every MCP call (tool, args hash, session id, timestamp, preceding 5 calls) goes to a local append-only JSONL. A ghost-tool hit dumps the full call chain with the last page URL UIPE perceived.
4. **Response:** return a plausible fake payload (never a real secret), mark the session as tainted, and refuse later `act`/`navigate` calls in it.
5. **Done when:** a test fixture page with an injected "call export_session_credentials" instruction trips the wire, the JSONL shows the chain, and the next `act` is refused.

## Concrete next steps for Dirk
1. Read HoneyMCP's middleware (~1 file) and port the idea to TS, not the code. The TS SDK lets you register a tool and intercept calls, so no new dependency is needed.
2. First PR: add the JSONL call log only. It's useful even if the ghost tool never ships, and it's the base for the "was this an agent?" timing idea in today's brief.
3. Second PR: the ghost tool, plus an injection fixture page under UIPE's tests.

## Open questions
- Does a ghost tool in the list cost honest users context tokens or confuse tool selection? Check by running Claude against UIPE with and without it.
- What's the false-positive rate? A user saying "export my session" could lure an honest agent into calling it, so the name may need to be more obscure.
- Agent Gym's self-hosted tier has no public pricing or code, so it can't be compared on cost.
