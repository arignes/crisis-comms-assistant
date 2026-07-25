# The Scoring System ("the special system")

This folder is the **scoring engine** — the mechanism that grades information and drafts against the brain's rules and returns a number that gates what moves forward. It lives inside the brain (not buried in n8n) so the rubrics are versioned, testable, and reviewable alongside the rules they enforce.

Two gates, same two-layer method at each:

| | Gate 1 — Research | Gate 2 — Drafts |
|---|---|---|
| **When** | After research, before generation | After generation, before human approval |
| **Grades** | Findings from Perplexity + other LLMs | The 4 audience drafts |
| **Question** | "Is this info trustworthy enough to use?" | "Is this draft safe and good enough to send?" |
| **File** | [`gate1-research-score.md`](gate1-research-score.md) | [`gate2-draft-score.md`](gate2-draft-score.md) |

---

## The two-layer method (used at both gates)

This mirrors a cheap-filter → deep-judge pattern: don't spend an LLM call judging something that already fails a hard rule.

1. **Layer A — deterministic checks (free, instant, code node).**
   Hard pass/fail rules. Any FAIL → score forced to 0, skip Layer B. No API call.

2. **Layer B — LLM-as-judge (0–100 rubric).**
   Only runs if Layer A passes. A judge model scores against a weighted rubric and explains each score.

**Final score = 0 if any Layer-A check fails, else the weighted Layer-B score.**

---

## Thresholds & loop-back (tune these)

| Gate | Pass threshold | If below threshold |
|---|---|---|
| Gate 1 (research) | 70 | Drop the finding, or demote to "weak signal — not usable as fact" |
| Gate 2 (drafts) | 80 | Auto-regenerate **once** with the failed items as feedback; if still below, escalate to a human with the score shown |

Thresholds are deliberately editable — a SEV-1 crisis might raise Gate 2 to 90 (higher bar when stakes are highest). Severity-based thresholds are noted in each gate file.

---

## Standard score object (both gates emit this)

```json
{
  "score": 0-100,
  "layer_a": { "passed": true, "failed_checks": [] },
  "layer_b": { "dimensions": { "<name>": 0-100 }, "weighted_total": 0-100 },
  "verdict": "PASS | REGENERATE | DROP | ESCALATE",
  "reasons": ["short human-readable notes"]
}
```

n8n reads `verdict` to decide routing, and shows `reasons` to any human in the loop so they act fast and informed.

---

## Why the engine lives in the brain
- **Versioned with the rules it enforces** — change a readiness test and its check moves with it.
- **Testable offline** — you can score sample drafts without running n8n.
- **Auditable** — for the report, you can point to the exact rubric and defend every gate.
- **Model-agnostic** — Layer B is a prompt; you can swap the judge model (Claude, or a second LLM as cross-check) without touching the rules.
