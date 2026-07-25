# Gate 1 — Research Scoring

Grades each finding that Perplexity + other LLMs return, **before** it's allowed to inform a draft. Purpose: keep untrustworthy or stale external info out of a system whose whole job is not broadcasting nonsense.

> **Input:** one research finding = { claim, source(s), source_type, published_date, retrieved_for (incident_type + market), model_confidence }.
> **Output:** the standard score object (see `scoring/README.md`).

---

## Layer A — deterministic checks (any FAIL → score 0, verdict DROP)
- [ ] Has at least one **citable source** (URL / named publication). No source → DROP.
- [ ] Is **on-topic** for the incident type and market it was retrieved for.
- [ ] Is **not self-referential** (not sourced from our own unverified drafts or the model's own prior guess).
- [ ] Does **not** contain personal data of affected individuals.

## Layer B — LLM-as-judge rubric (0–100)

| Dimension | Weight | What a high score looks like |
|---|---|---|
| **Source credibility** | 30 | Primary/official source — regulator, government, the affected company, established news. Low: anonymous blog, forum, rumor. |
| **Corroboration** | 25 | Confirmed by ≥2 independent credible sources. Low: single source, or sources that all trace to one origin. |
| **Recency** | 20 | Reflects the current rule/version as of the incident date. Low: outdated regulation, superseded figures. |
| **Relevance** | 15 | Directly answers the question for *this* incident type + market. Low: adjacent but not applicable. |
| **Confidence calibration** | 10 | The model stated appropriate certainty and didn't hedge on something it should know, or assert something it shouldn't. |

`weighted_total = Σ(dimension_score × weight) / 100`

---

## Verdict logic
| Condition | Verdict | What n8n does |
|---|---|---|
| Layer A fails | `DROP` | Discard the finding entirely |
| Score ≥ 70 | `PASS` | Finding usable — but still tagged **"investigating," never "confirmed fact,"** until a human promotes it |
| 40 ≤ score < 70 | `DROP` (default) | Discard, or optionally keep as "weak signal" flagged for the executive brief only |
| Score < 40 | `DROP` | Discard |

**Non-negotiable:** even a PASS finding is `unconfirmed_or_investigating`. Gate 1 decides *whether info is good enough to consider* — only a human approver can move something into `confirmed_facts` (the wall from `04-incident-form-schema.md`).

## Severity note
For SEV-1, raise the pass threshold to 80 and require corroboration ≥ 2 sources as a Layer-A hard check — the highest-stakes moments demand the strongest evidence.

---

## Judge prompt (drop into the n8n judge node)
```
You are a research-quality auditor for a crisis-communication system. You will be
given ONE research finding retrieved for a crisis (incident type + market shown).
Score it 0–100 on these weighted dimensions: source credibility (30), corroboration
(25), recency (20), relevance (15), confidence calibration (10). Be skeptical:
default to LOW when a source is anonymous, single, or outdated. Return JSON:
{ "dimensions": {"source_credibility":n,"corroboration":n,"recency":n,
"relevance":n,"confidence_calibration":n}, "weighted_total":n,
"reasons":["..."] }. Do not reward confident wording; reward verifiable sourcing.

FINDING:
{{finding JSON}}
```
