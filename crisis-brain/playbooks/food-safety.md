# Playbook — Food Safety / Contamination

## When this applies
Suspected or confirmed contamination, allergen mislabeling, foodborne illness, or any food-safety event.

## Default severity & who it pulls in
SEV-1 by default when there is any potential health risk — health trumps everything. Mandatory: Legal + the food-safety authority/QA lead named in the config. Often runs alongside `product-recall`.

## The core risk to manage
Health claims. This is the highest-stakes copy in the whole system: an over-reassuring statement ("the food is safe") that turns out wrong can cause real harm and enormous liability. **No safety claim unless an authority confirmed it.**

## Per-audience emphasis
- **Employees (esp. frontline/retail):** which products/batches, stop-sale instructions, symptoms to be aware of, and to direct any affected person to seek medical advice and route press to Comms.
- **Customers:** the protective action first — *do not consume product X, batch Y; return it; if you feel unwell, seek medical advice*. Clear identification of affected units. Empathy.
- **Executives:** health-risk level, affected scope, regulator status, recall decision, medical/legal exposure, decisions needed now.
- **Media:** confirmed facts, protective action for the public, empathy, and that health authorities are involved. Zero speculation on contamination source or illness counts.

## Must-include facts (from the form)
`safety_risk`, `scale` (batches/dates/regions), `customer_action_required` (do not consume / return), `confirmed_facts`. `spokesperson` should be senior for SEV-1.

## Language to avoid
- "Safe to eat" / "no risk" unless a health authority confirmed it.
- Guessing the contaminant or illness numbers.
- Downplaying ("just a precaution") if health risk is real.

## Regulatory clock (if any)
Food-safety authorities typically require prompt notification and may mandate the recall (e.g. FDA/USDA in the US, food-safety agencies in the EU). If health risk is confirmed and `regulator_notified = false`, this is the top item in the executive brief. See the food-beverage industry overlay.
