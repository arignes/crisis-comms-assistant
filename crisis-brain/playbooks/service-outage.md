# Playbook — Service Outage / Downtime

## When this applies
A product, platform, or service is degraded or unavailable to customers.

## Default severity & who it pulls in
SEV-3 for short/partial; SEV-2 for major or prolonged; SEV-1 if it affects safety-critical services or a large customer base. Comms owns it; Legal only if there are SLA/contractual or data implications.

## The core risk to manage
Silence and vagueness. For outages, *frequency and honesty of updates* matter more than polish. Customers forgive downtime; they don't forgive being left in the dark or being told "all systems normal" when they aren't.

## Per-audience emphasis
- **Employees (esp. support/sales):** what's down, what's the workaround, the current ETA honesty ("we don't have an ETA yet" is fine), and consistent language to give customers.
- **Customers:** what's affected, whether their data/work is safe, any workaround, and — most importantly — a real update cadence ("update every 30 min on the status page").
- **Executives:** scope, affected customers/revenue, root-cause status, SLA/credit exposure, decisions on comms cadence and customer credits.
- **Media (only if large/public):** brief acknowledgment, that we're working on restoration, and where to follow updates. Rarely needs a full press release.

## Must-include facts (from the form)
`scale` (which services/regions), `is_ongoing`, `actions_taken`, `next_update_time` (the cadence is the product here).

## Language to avoid
- Fake or over-optimistic ETAs.
- "Minor issue" if customers are fully blocked.
- "Resolved" before it's verified stable.

## Regulatory clock (if any)
Usually none — unless the outage exposes data or breaches a regulated SLA (e.g. financial or healthcare services). Check the industry overlay.
