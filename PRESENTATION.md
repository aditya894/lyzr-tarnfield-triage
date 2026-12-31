# Presentation script (5 min video)

**0:00 Hook** — "Underwriters don't lose deals on judgment. They lose them on first response. Tarnfield Triage gives every submission an agent first-read in seconds — and keeps the human decision where it belongs."

**0:30 Problem** — messy broker emails, missing SOV/loss runs, appetite checked from memory, no audit of why declined/referred.

**1:00 Demo — queue** — 5 submissions, KPIs, quote-ready vs refer at a glance. Open Northgate Logistics: score, why (core appetite, complete pack, manageable loss), indicative premium.

**2:00 Demo — flags** — Verdant Cannabis: outside appetite → Decline rec. Coastal Resorts: FL wind + $310k loss → Refer, missing mitigation report → draft broker questions auto-written.

**2:45 Demo — intake** — paste a new broker email live, agent parses + scores instantly.

**3:15 Human decision** — record Quote with rationale; show audit preserving agent rec vs human decision. Override = explained, learnable.

**3:45 Architecture** — static demo, `agentFirstRead()` seam → Lyzr Agent Studio for extraction/reasoning, rules for appetite guardrails, human-in-loop, immutable audit in prod.

**4:15 Assumptions & limits** — demo appetite/premium are placeholders, synthetic data, no auto-bind. Say it plainly.

**4:40 Close** — "Faster first response, consistent appetite, auditable decisions. That's the product." + deploy link.

## Q&A prep
- Why not auto-quote? Regulation, trust, appetite leakage — assist first, automate proven slices later.
- Hallucination? Rules guardrail + citations + confidence + missing-doc handling; eval golden set.
- Integration? Email inbox, ACORD forms, AMS/CRM APIs, SSO/RBAC.
