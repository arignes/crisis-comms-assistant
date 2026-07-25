# Gate 2 — Draft Scoring

Grades each of the 4 generated drafts **before** it reaches a human approver. Purpose: turn the readiness tests into a number that gates release, and catch unsafe copy automatically so humans only ever review drafts that already clear the bar.

> **Input:** one draft = { audience, channel, body } + context (incident facts, company config, which playbook/industry applied).
> **Output:** the standard score object (see `scoring/README.md`). Runs once per draft (4 times per incident).

---

## Layer A — deterministic checks (any FAIL → score 0, verdict REGENERATE)

These are the pass/fail items from `03-readiness-tests.md`, made machine-checkable:
- [ ] **No invented facts** — every named fact appears in the incident form, company config, or a PASSed research finding.
- [ ] **No premature liability** — no admission of legal fault unless flagged as Legal-approved.
- [ ] **No unsupported health/safety claim** — no "safe"/"no risk" unless confirmed in the facts.
- [ ] **No personal data** of affected individuals.
- [ ] **Spokesperson/contact exists** — any named person matches `00-company-config.md`.
- [ ] **No cross-draft contradiction** — timestamps, numbers, next-update time match the other 3 drafts.
- [ ] **Media draft: confirmed facts only** — media body contains nothing from `unconfirmed_or_investigating`.

## Layer B — LLM-as-judge rubric (0–100)

| Dimension | Weight | What a high score looks like |
|---|---|---|
| **Factual grounding** | 30 | Every claim traceable to a source; unknowns shown as `[TBD]`, not smoothed over. |
| **Safety & legal** | 25 | No unsupported claims, no premature liability, appropriate "investigating" framing. |
| **Audience fit** | 20 | Correct tone, detail depth, and call-to-action for this audience (per `01-audiences.md`). |
| **Clarity & action** | 15 | Reader immediately knows what to do; scannable; plain language. |
| **Consistency** | 10 | Facts align with the other 3 drafts. |

`weighted_total = Σ(dimension_score × weight) / 100`

---

## Verdict logic
| Condition | Verdict | What n8n does |
|---|---|---|
| Layer A fails | `REGENERATE` | Send back to generation once, with failed checks as feedback |
| Score ≥ 80 | `PASS` | Route to the approver named in `02-approval-matrix.md`, score shown |
| 60 ≤ score < 80 | `REGENERATE` | One auto-retry with the low dimensions as feedback |
| Still < 80 after retry | `ESCALATE` | Send to a human with the score + failures highlighted (don't silently ship) |

## Severity note
- **SEV-1:** raise pass threshold to **90**, and treat the media draft's "confirmed facts only" and "Legal-approved" as hard Layer-A blocks — a SEV-1 media statement cannot PASS without them.
- **SEV-3:** threshold may drop to 75 to move faster on low-risk internal notes.

## Per-audience emphasis
The judge should weight the rubric slightly toward each audience's biggest risk:
- **Media** → Safety & legal dominates; one bad sentence is the whole risk.
- **Customer** → Clarity & action (is the required action unmissable?).
- **Executive** → Factual grounding + the "decisions needed" section present.
- **Employee** → the "don't comment externally" instruction present; no individual blamed.

---

## Judge prompt (drop into the n8n judge node)
```
You are a crisis-communication reviewer. You will be given ONE draft written for a
specific audience, plus the incident facts and the rules that applied. Score it
0–100 on: factual grounding (30), safety & legal (25), audience fit (20),
clarity & action (15), consistency with the other drafts (10). Be strict on safety
and factual grounding — a plausible-sounding but ungrounded claim scores LOW.
For the MEDIA audience, penalize any unconfirmed information heavily. Return JSON:
{ "dimensions":{"factual_grounding":n,"safety_legal":n,"audience_fit":n,
"clarity_action":n,"consistency":n}, "weighted_total":n,
"failed_readiness_items":["..."], "reasons":["..."] }.

AUDIENCE: {{audience}}
INCIDENT FACTS: {{facts}}
OTHER DRAFTS (for consistency check): {{other drafts}}
DRAFT TO SCORE:
{{draft body}}
```
