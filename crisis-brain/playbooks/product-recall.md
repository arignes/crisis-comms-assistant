# Playbook — Product Recall

## When this applies
A product must be pulled from the market for safety, quality, or defect reasons — voluntary or regulator-mandated.

## Default severity & who it pulls in
SEV-2 minimum; SEV-1 if there's a confirmed safety risk. Mandatory: Legal on all external copy; if safety risk, add the safety authority named in the config.

## The core risk to manage
Under-warning vs. over-scaring. The copy must make the required action unmissable (stop using / return the product) without triggering panic or implying more risk than confirmed.

## Per-audience emphasis
- **Employees:** what the affected product is, how to answer customer questions, and the exact return/refund process. Don't let staff freelance safety advice.
- **Customers:** the single most important thing first — *stop using product X, here's how to return it and get a refund*. Batch numbers / how to identify affected units.
- **Executives:** scope (units, regions, revenue), regulatory status, refund/replacement cost exposure, decisions needed on recall breadth.
- **Media:** confirmed scope + the action consumers should take + empathy. Never speculate on defect cause.

## Must-include facts (from the form)
`scale` (which products/batches/regions), `customer_action_required` (return process), `safety_risk`, `confirmed_facts` only for public copy.

## Language to avoid
- "Isolated incident" before it's confirmed isolated.
- "Completely safe" for unaffected products unless verified.
- Any defect cause while investigating.

## Regulatory clock (if any)
Consumer-safety regulators often require notification within a set window (varies by market — see the industry overlay). If `regulator_notified = false` and safety risk is confirmed, flag it prominently in the executive brief.
