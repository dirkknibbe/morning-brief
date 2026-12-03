---
date: 2026-12-03
classification: research
action: Read Salt Labs' MCP OAuth post and check UIPE's MCP OAuth flow against it
source_brief: briefs/2026-12-03.md
---

## TL;DR
UIPE is not exposed today, because it has no MCP OAuth authorization server to attack. The only auth code that exists is a static bearer check in the throwaway `uipe-host-spike`; the MCPAASTA spec plans GitHub OAuth **device flow**, where UIPE only verifies a GitHub token. Salt's attack needs open client registration, a redirect URI and a consent step, and UIPE has none of them. The exposure starts when UIPE adds "paste a URL and connect" for Claude.ai / ChatGPT connectors. Do two spec edits now (20 minutes) and use Salt's test list as the acceptance test for that later work.

## Key findings
- The attack: anyone registers an OAuth client with their own `redirect_uri`, sends the victim an authorize link, and receives the victim's code. PKCE does not help, because the attacker started the flow. (source: https://salt.security/blog/registered-is-not-trusted-one-click-account-takeovers-through-mcp-oauth)
- Open registration alone was never enough. Each takeover needed a second flaw: a redirect check that matched a trusted name anywhere in the URL (`https://attacker.com/.acme.com/`), a consent POST that could be submitted cross-site, and consent given to the official client being reused for a different client. (same source)
- UIPE code: no `oauth`, `redirect_uri`, `registration_endpoint` or `code_challenge` in `src/` on any branch. Matches are design docs and landing copy only. (`~/uipe/ui-perception-engine`, `git grep` across all refs)
- UIPE spec: free tier = GitHub device flow, proxy "verifies the token against GitHub's API" (`docs/superpowers/specs/2026-04-14-mcpaasta-design.md:416`). Personal deploy = one static bearer token (`2026-05-31-personal-gpu-deploy-design.md:62`).
- Gap in the spec (my reading; nothing is built): line 416 does not say the token must have been issued to UIPE's own GitHub OAuth app. A plain `GET /user` check accepts any GitHub token, including one issued to another app or a leaked PAT. This is Salt's "validate the audience" rule in device-flow form.
- The 2026-08-11 dossier recommended UIPE delegate the authorization server. That still holds, and it turns Salt's checks into vendor tests. On Cloudflare, `workers-oauth-provider` ships consent helpers that bind the form to the browser, block framing and show the redirect hostname. (source: https://raw.githubusercontent.com/cloudflare/workers-oauth-provider/main/docs/consent-page.md)

## Existing players / prior art
- Salt Labs — the research; a free "attack surface assessment" is their lead magnet — https://salt.security/blog
- cloudflare/workers-oauth-provider — MCP-spec OAuth server library for Workers — https://github.com/cloudflare/workers-oauth-provider
- Prior dossier — `actions/2026-08-11-uipe-mcp-oauth-authorization-server.md` (WorkOS, Stytch, FusionAuth as delegated options)

## Concrete next steps for Dirk
1. Edit `2026-04-14-mcpaasta-design.md:416`: verify tokens with GitHub's check-a-token endpoint (`POST /applications/{client_id}/token`), so only tokens issued to UIPE's app pass. About 10 minutes.
2. Add a "Remote connector auth" note to the same spec: pre-register known clients (Claude, ChatGPT, Cursor) first; open registration only with per-client consent that is never auto-approved. About 10 minutes.
3. Paste Salt's attacker test list into that note as the acceptance test for whichever authorization server is chosen: attacker redirect URI variants, cross-origin consent POST, approve client A then try client B.
4. Skip the "MCP OAuth checker" spark. Salt gives the assessment away free, and the hard cases (CSRF, consent reuse) need a logged-in victim account, which a paste-a-URL scanner does not have.

## Open questions
- Does Stage 3 launch need one-click connector support, or is bearer / device flow enough for the first users? That decides when this work starts.
- Does GitHub's check-a-token endpoint accept device-flow tokens the same way as web-flow tokens? Confirm in GitHub's docs before editing the spec.
