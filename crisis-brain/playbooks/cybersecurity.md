# Playbook — Cybersecurity Incident / Data Breach

## When this applies
Unauthorized access, data breach, ransomware, or any security event affecting systems or personal data.

## Default severity & who it pulls in
SEV-2 minimum; SEV-1 if personal data is confirmed exposed or systems are down. Mandatory: Legal + Security/ops lead on all external copy. Privacy Officer if the industry overlay requires one.

## The core risk to manage
Saying too much too early. Early breach details are almost always wrong, and premature specifics (numbers, "we've contained it") come back to haunt you. Balance transparency against not misstating facts that will change.

## Per-audience emphasis
- **Employees:** what systems are affected, what they must do *now* (reset passwords, don't click X, report phishing), and to route all external/media questions to Comms.
- **Customers:** whether their data is affected, what to do (reset credentials, watch for phishing, monitor accounts), and what protection we're offering. Be honest about what's still unknown.
- **Executives:** breach scope, data types involved, containment status, regulatory notification clock, legal exposure, decisions on customer remediation.
- **Media:** confirmed facts only, that we're investigating with experts, and what affected people should do. Never confirm attacker identity or attack vector while investigating.

## Must-include facts (from the form)
`data_exposed` status, `who_is_affected`, `actions_taken` (containment), `customer_action_required`. The `confirmed_facts` vs `investigating` split is critical here.

## Language to avoid
- "Fully contained" / "no data was accessed" before forensics confirm it.
- Naming the attacker or attack method while investigating.
- Exact record counts unless confirmed.
- "Your data is safe" — say what you actually know.

## Regulatory clock (if any)
Data-protection law often mandates breach notification within a fixed window (e.g. **GDPR: 72 hours** to the supervisory authority for personal-data breaches). If `data_exposed = confirmed`, start the clock and surface the deadline in the executive brief. Exact obligations live in the industry/market overlay.
