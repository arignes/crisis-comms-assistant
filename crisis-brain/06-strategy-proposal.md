# Crisis Response Strategy & Proposal (+ Internal Criteria = Gate S)

Between analysis and content, the brain produces **one strategic proposal** for how to resolve the crisis. Everything downstream (the content plan and every material) must ladder up to it. This is what makes the outputs coherent instead of a pile of disconnected posts.

> **Input:** the extracted incident form + surviving research findings.
> **Output:** the Proposal object below. Then **Gate S** scores it; only a passing proposal proceeds to content.

---

## What the proposal must contain

```json
{
  "severity": "SEV-1 | SEV-2 | SEV-3",
  "posture": "full-transparency | holding-pattern | correction | reassurance | apology-and-remedy",
  "posture_rationale": "why this posture fits the facts and severity",
  "key_messages": [
    "3–5 core messages EVERY material must ladder to — the single source of narrative truth"
  ],
  "do": ["specific things to say / do"],
  "dont": ["specific things to avoid — the traps for this crisis"],
  "stakeholder_priority": ["ordered: who we reach first and why"],
  "timeline": [
    {"when": "0–2h", "action": "..."},
    {"when": "2–24h", "action": "..."},
    {"when": "24–72h", "action": "..."}
  ],
  "open_facts": ["[TBD] items that must be resolved before external release"],
  "regulatory_actions": ["notifications/deadlines from research, if any"]
}
```

### The posture options (pick one, justify it)
| Posture | Use when |
|---|---|
| **Full transparency** | Facts are known, we're at fault or responsible — own it fully. |
| **Holding pattern** | Facts still emerging — acknowledge, commit to updates, don't speculate. |
| **Correction** | False/misleading info is spreading — correct the record with evidence. |
| **Reassurance** | Real concern but limited actual impact — calm with proof, don't dismiss. |
| **Apology & remedy** | Clear harm caused — apologize (as Legal permits) + concrete remedy. |

The **key_messages** are the spine: the PR article, the TikTok, and the email all say the *same* 3–5 things in their own format. That's how you get consistency across a dozen materials under pressure.

---

## Gate S — Internal Criteria (does the strategy pass?)

Same two-layer method as the other gates (`scoring/README.md`).

### Layer A — deterministic (any FAIL → REVISE strategy)
- [ ] Posture is one of the allowed options and has a rationale.
- [ ] 3–5 key messages present, each traceable to a confirmed fact or an explicit "investigating" framing.
- [ ] `dont` list is non-empty (a strategy with no traps identified is under-thought).
- [ ] Severity matches the facts (e.g. confirmed safety/data harm ⇒ not SEV-3).
- [ ] Any regulatory deadline from research is reflected in the timeline.

### Layer B — LLM-as-judge rubric (0–100)
| Dimension | Weight | High score |
|---|---|---|
| **Factual grounding** | 25 | Strategy rests on confirmed facts; speculation is labeled. |
| **Posture fit** | 20 | The chosen posture genuinely fits severity + facts (not over/under-reacting). |
| **Legal & safety soundness** | 25 | No posture or message creates liability or unsupported claims. |
| **Message consistency** | 15 | Key messages don't contradict each other or the facts. |
| **Proportionality & completeness** | 15 | Response scaled to severity; covers the right stakeholders + timeline. |

`weighted_total = Σ(dimension × weight)/100`

### Verdict
| Condition | Verdict | n8n action |
|---|---|---|
| Layer A fails | `REVISE` | Regenerate the strategy once with the failed items |
| Score ≥ 80 (≥ 90 for SEV-1) | `PASS` | Proceed to the content plan |
| Below threshold after one retry | `ESCALATE` | Human strategist reviews before any content is made |

> **Why gate the strategy, not just the content:** if the *approach* is wrong, perfectly-written materials just spread the wrong approach faster. Catching it here is cheaper and safer than catching it 12 drafts later.

---

## Judge prompt (n8n)
```
You are a senior crisis strategist reviewing a proposed response strategy before
any content is created. Score it 0–100 on: factual grounding (25), posture fit (20),
legal & safety soundness (25), message consistency (15), proportionality &
completeness (15). Be skeptical of over-reaction and of any posture that admits
fault or makes claims the facts don't support. Return JSON with per-dimension
scores, weighted_total, failed_criteria[], and reasons[].

INCIDENT FACTS: {{extracted form}}
RESEARCH (scored, investigating-only): {{surviving findings}}
PROPOSED STRATEGY: {{proposal JSON}}
```
