# Architecture — Crisis Response Engine (link → strategy → content plan → materials)

The system takes a **crisis link + a short explanation**, and returns a **full, approved crisis-response content kit** — PR articles, an official statement, platform-specific social posts, push notifications, emails, and SEO moves — but only after the facts, the strategy, and every draft have each passed the brain's internal criteria.

n8n is the wiring. The `crisis-brain/` is the rules, strategy logic, channel playbooks, and scoring.

---

## The full pipeline

```
 INPUT: crisis link + free-text explanation
    │
    ▼
 0. EXTRACT ─────► rebuild the incident form from the link + explanation
    │              (separate confirmed facts vs. investigating; flag gaps)
    ▼
 1. RESEARCH ────► Perplexity + other LLMs: context, regulations, sentiment, similar cases
    │              └─ GATE 1: score findings (trust/recency/source) → drop rumors
    ▼
 2. ANALYSE + STRATEGY ─► severity, posture, key messages, do/don't, recommended approach
    │              └─ GATE S ("internal criteria"): is the strategy sound & safe?
    │                         │ fail → revise strategy / escalate to human
    ▼ pass
 3. CONTENT PLAN ─► decide WHICH materials to create, per channel, priority & timing
    │              (PR, statement, TikTok, LinkedIn, Instagram, X, push, email, SEO)
    ▼
 4. GENERATE MATERIALS ─► draft each item using its channel playbook
    │              └─ GATE 2: score each draft (safety/facts/fit) → regenerate if weak
    ▼ pass
 5. APPROVE ─────► human sign-off per approval matrix (parallel routing)
    │
    ▼
 6. DISTRIBUTE ──► publish/schedule to each channel
```

**Three gates, three chances to stop bad output:** rumors die at Gate 1, weak strategy dies at Gate S, unsafe copy dies at Gate 2 — and a human signs off after all three.

---

## Stage 0 — EXTRACT (new: link → facts)

Instead of a human filling the incident form, n8n fetches the link and the brain **reconstructs the form** (`04-incident-form-schema.md`):
- Scrape/fetch the URL (n8n HTTP node) + take the user's free-text explanation.
- Claude extracts into the schema, and **critically separates** `confirmed_facts` (stated in the source) from `unconfirmed_or_investigating` (implied, rumored, or missing).
- Anything it can't determine → `[TBD — confirm with owner]`, surfaced back to the user before proceeding.

> This keeps Iñaki's "form is the product" safeguard: the form still exists and still guards the facts — the brain just drafts it from the link, and a human confirms the gaps. **Extraction never invents a confirmed fact.**

## Stage 1 — RESEARCH + GATE 1
As before: live external context (what's being reported, applicable regulation + deadlines, public sentiment, how similar crises played out). Findings scored by `scoring/gate1-research-score.md`; low-trust findings dropped; survivors enter as *investigating* until promoted.

## Stage 2 — ANALYSE + STRATEGY + GATE S (the "internal criteria")
New strategic layer. The brain produces a **Crisis Response Proposal** (see `06-strategy-proposal.md`): severity call, recommended **posture** (e.g. full transparency / holding pattern / correction), the 3–5 **key messages** everything must ladder to, explicit **do/don't**, stakeholder priority, and a recommended timeline.

**Gate S** scores the proposal against internal criteria (grounded in facts? legally safe posture? consistent messaging? proportionate to severity?). Pass → proceed to content. Fail → revise once, then escalate to a human. This is your "if it passes our internal criteria."

## Stage 3 — CONTENT PLAN
Given the approved strategy, the brain decides **which materials are actually warranted** and builds a plan (see `07-content-plan.md`): each item = channel, format, audience, priority, owner, timing, and the key message it carries. Not every crisis needs a TikTok; the plan is selective and justified.

## Stage 4 — GENERATE MATERIALS + GATE 2
Each planned item is drafted using its **channel playbook** (`channels/`), which carries the format, length, tone, and platform rules for PR, statement, TikTok, LinkedIn, Instagram, X, push, email, and SEO. Each draft is scored by `scoring/gate2-draft-score.md` (adapted per format) before a human sees it.

## Stage 5 — APPROVE
Human sign-off per `02-approval-matrix.md`, routed in parallel. External/regulated items (statement, PR, anything with health/legal/data) require their mandatory approver.

## Stage 6 — DISTRIBUTE
Publish or schedule to each channel. Social can be scheduled; the official statement is held ready; emails/push go to owned audiences.

---

## Where each tool plugs into n8n

| Stage | n8n node | Talks to |
|---|---|---|
| Input | Webhook / Form | link + explanation |
| Extract | HTTP Request + Anthropic | fetch the URL → Claude rebuilds the form |
| Research | HTTP Request | Perplexity API + other LLMs |
| Gate 1 | Code + Anthropic | deterministic checks + judge |
| Strategy | Anthropic | Claude drafts the proposal |
| Gate S | Code + Anthropic | internal-criteria checks + judge |
| Content plan | Anthropic | Claude builds the materials matrix |
| Generate | Anthropic (loop over items) | Claude drafts each material |
| Gate 2 | Code + Anthropic | per-format scoring |
| Approve | Slack/Email + Wait | human approvers |
| Distribute | Slack / Email / social APIs / CMS | the channels |

All API keys live in n8n credentials — never in the brain.

---

## The three gates at a glance

| Gate | Grades | Where | File |
|---|---|---|---|
| **Gate 1** | Research findings | after research | `scoring/gate1-research-score.md` |
| **Gate S** | The strategy/proposal | after analysis | `06-strategy-proposal.md` (criteria section) |
| **Gate 2** | Each content draft | after generation | `scoring/gate2-draft-score.md` |

---

## Status
Design phase. Brain + scoring + one worked dry-run are built for the original (form → 4 drafts) flow. This document upgrades the design to **link → strategy → multi-format content**. New brain files to support it: `06-strategy-proposal.md`, `07-content-plan.md`, and the `channels/` folder. **n8n workflow still not built** — next build step when ready.
