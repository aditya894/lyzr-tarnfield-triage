# Tarnfield Triage — Lyzr Product Builder Challenge

Commercial insurance submission intake & underwriting triage for **Tarnfield** (fictional client in brief).

## Problem
Brokers send messy submissions. Underwriters spend first hours extracting fields, checking appetite, chasing missing docs — before any judgment. Slow first response = lost bindable business; inconsistent triage = appetite leakage.

## Product
Agent does the **first read**, human makes the **decision**:
1. **Intake** — queue + paste-a-broker-email parser (demo regex; production: Lyzr agent + document extraction for ACORD/SOV/loss runs)
2. **Agent first-read** — fit score /100, recommendation (Quote indicative / Decline / Refer / Request info), reasons, appetite flags, draft broker questions, indicative premium, confidence
3. **Human decision** — Quote / Decline / Refer / Request info, premium, **rationale required** (overrides explained)
4. **Audit record** — every intake, review, decision timestamped, exportable JSON; agent recommendation preserved next to human decision (override tracking)

## Run / deploy
Static, no build, no keys:
```bash
cd lyzr-product-builder && python3 -m http.server 8080  # http://localhost:8080
```
Deploy: drag folder to Netlify Drop / Vercel (`vercel --prod`) / GitHub Pages. Single `index.html`.

## Assumptions (explicit)
- Appetite is **invented demo appetite**: core = logistics, light manufacturing, professional services; out = cannabis/heavy chemical; refer = revenue >$100M, Tier-1 FL wind >$10M limit, single loss >$250k. Real Tarnfield appetite plugs in as config/rules.
- Indicative premium = toy formula (revenue + limit based, score-adjusted) — **not rating**. Human confirms.
- Missing docs never auto-decline → Request info (broker experience).
- Synthetic submissions only (5 seeded: quote-ready, out-of-appetite, package, wind refer, clean PL).
- localStorage persistence; production = auth, RBAC, DB, immutable audit, PII controls, document store.
- LLM-ready: `agentFirstRead(submission)` is the seam — replace/augment rule engine with Lyzr Agent Studio agent returning same JSON schema `{score, rec, reasons, flags, questions, premium, confidence, summary}`, with field-level citations.

## Why this design
- **Human-in-the-loop:** agent recommends, UW decides — regulatory/audit safe, no auto-bind/decline.
- **Explainable:** reasons + flags, not black-box score.
- **Override learning:** audit captures agent-vs-human delta → tune appetite/score.
- **Speed:** quote-ready sorted first; broker questions drafted instantly.

## Roadmap
Lyzr agent extraction (ACORD/SOV/loss runs PDF), appetite config UI, broker email reply draft/send, CRM/AMS integration, portfolio concentration checks, eval set with golden submissions.
