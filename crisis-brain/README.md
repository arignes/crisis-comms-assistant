# Crisis Communication Brain

The **knowledge base** ("brain") for the Crisis Communication Assistant — Group 2 university project.

It holds all the fixed truth the AI needs so that, under pressure, it produces **consistent** messaging across four audiences instead of improvising and contradicting itself. Claude Code is where we author, version and test this brain. **n8n is the runtime** that loads it into every generation.

---

## The core idea: a layered brain

The brain is **not one document**. It is layers that get assembled per incident. This is what lets one set of rules serve *any* company while still respecting *industry* differences:

```
  Universal rules      ← always included        (05-writing-rules, 01-audiences, 03-readiness-tests)
+ Industry overlay     ← pick 1 by industry     (industries/*.md)
+ Company config       ← pick 1 by company       (00-company-config filled per client)
+ Incident playbook    ← pick 1 by incident type (playbooks/*.md)
+ Incident facts       ← from the intake form    (04-incident-form-schema defines them)
─────────────────────
= the prompt Claude generates from
```

The assembled instruction lives in [`prompts/generation-system-prompt.md`](prompts/generation-system-prompt.md) — that file is the bridge to n8n.

---

## File map

| File | Layer | Purpose |
|---|---|---|
| [`00-company-config.md`](00-company-config.md) | Company | Fill-in template: name, spokesperson, boilerplate, voice. One copy per client. |
| [`01-audiences.md`](01-audiences.md) | Universal | The 4 audiences — tone, channel, and what NOT to say for each. |
| [`02-approval-matrix.md`](02-approval-matrix.md) | Universal + industry | Who signs off on which message. Prevents one-approver bottleneck. |
| [`03-readiness-tests.md`](03-readiness-tests.md) | Universal | Per-audience "ready to send" checklist the agent works toward. |
| [`04-incident-form-schema.md`](04-incident-form-schema.md) | Input | The exact fields the intake form must capture. *The real product.* |
| [`05-writing-rules.md`](05-writing-rules.md) | Universal | Global do/don't rules for all crisis copy (no unsupported claims, etc.). |
| [`06-strategy-proposal.md`](06-strategy-proposal.md) | Strategy | The crisis-response proposal + Gate S internal criteria. |
| [`07-content-plan.md`](07-content-plan.md) | Plan | Decides WHICH materials to create, per channel/priority/timing. |
| [`playbooks/`](playbooks/) | Incident | One playbook per incident type. |
| [`industries/`](industries/) | Industry | One overlay per industry — the regulatory + tone deltas. |
| [`channels/`](channels/) | Channel | Format/tone rules per material: statement, PR, social (LinkedIn/X/Instagram/TikTok), email, push, SEO. |
| [`skills/`](skills/) | Craft | Vendored marketing skills (PR, psychology, copywriting, social, email, SEO) that enhance analysis + content quality. See `skills/README.md` for stage mapping. |
| [`scoring/`](scoring/) | Scoring | The "special system" — gates that grade research (in) and drafts (out) against the rules. |
| [`prompts/generation-system-prompt.md`](prompts/generation-system-prompt.md) | Assembly | How n8n stitches the layers into one prompt. |

See [`../ARCHITECTURE.md`](../ARCHITECTURE.md) for the full runtime flow: **link → extract → research (Gate 1) → strategy (Gate S) → content plan → generate materials (Gate 2) → approve → distribute.**

---

## How n8n uses this (brain-only summary)

We are not building the n8n workflow in this pass. But so the design is unambiguous, the runtime flow is:

1. **Webhook** receives the incident form (fields defined in `04-incident-form-schema.md`).
2. n8n reads the relevant brain files and **assembles the system prompt** (`prompts/generation-system-prompt.md` is the recipe).
3. **Anthropic (Claude) node** generates 4 drafts — one per audience.
4. n8n **routes each draft** to its approver per `02-approval-matrix.md`.
5. Approver checks it against `03-readiness-tests.md`; on approval, n8n **distributes** to the audience's channel.

---

## Design principles (why it's built this way)

- **Facts live in the brain, never invented by the model.** If a fact isn't in the company config or the incident form, the copy must say so explicitly rather than guess.
- **Universal by default, industry by exception.** Anything true for all companies goes in a `0x-*.md` file; only genuine deltas go in `industries/`.
- **Governance is a first-class layer.** Approval routing and readiness tests are part of the brain, not an afterthought — because "looks ready" has lawyers attached.
