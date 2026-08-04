# Drafting Brain (bundle)

> Auto-assembled for n8n: writing rules + audience guidance + readiness criteria + social channel rules, in one fetchable file. Source of truth is the individual files; regenerate this when they change.

---

# Writing Rules (Universal)

Global rules for **all** crisis copy, regardless of company, industry, or audience. These sit on top of everything and are never overridden.

---

## The facts rule (most important)
- **Never invent a fact.** Every claim must trace to the incident form or company config.
- If a needed fact is missing, write `[TBD — confirm with {{owner}}]`. Do **not** guess to make the copy read smoothly.
- Only `confirmed_facts` may appear in the **media** draft. `unconfirmed_or_investigating` items are framed as "under investigation" and never in public copy as fact.

## Tone under pressure
- Lead with the people affected, not the company's reputation.
- Empathy without liability: "We're sorry this happened and we're taking it seriously" — not "We accept full responsibility for…" (unless Legal approved).
- Calm and direct. No corporate throat-clearing, no false reassurance.
- Match the company's brand voice and reading level from `00-company-config.md`.

## Cause & blame
- Never state a cause as fact while investigating. Use "we are investigating the cause."
- Never blame a named individual, a vendor, or a customer.
- Never speculate about who's at fault.

## Legal & safety
- No admission of legal liability unless Legal approved (see approval matrix).
- No health or safety claim ("it's safe now") unless a named authority in the config confirmed it.
- No specific injury/casualty numbers unless confirmed.

## Privacy
- Never publish personal data of affected people.
- Don't confirm a named person's involvement publicly.

## Structure & clarity
- Put the reader's required **action** near the top (especially customer copy).
- Short sentences. One idea per sentence. Avoid jargon and internal acronyms in external copy.
- Always include: where to get updates, who to contact, and the next update time.

## Consistency across the four drafts
- The underlying facts are **identical** in all four; only framing/detail/CTA differ.
- Timestamps, numbers, spokesperson, and next-update time must match across drafts.

## Localization
- If `affected_regions_languages` lists more than one language/market, note which markets each draft targets. Respect local units, currency, date format, and market-specific regulatory phrasing (see the industry overlay).
- Never machine-translate legal/health statements without flagging them for local review.

## What every draft ends with
- A next-update commitment ("We'll share an update by {{next_update_time}}").
- The correct contact for that audience.


---

# Audiences (Universal)

Every incident produces **four** drafts. Each audience gets different information, tone, and channel — but they must never *contradict* each other on the facts. This file is the source of truth for how each differs.

> **Consistency rule:** the *facts* (what happened, when, what we're doing) are identical across all four. Only the *framing, detail depth, and call-to-action* change.

---

## 1. Employees
- **Goal:** they hear it from us first, know what to do, and don't speculate externally.
- **Tone:** honest, calm, respectful of their worry. Not sugar-coated.
- **Include:** what happened (plainly), what we're doing, what *they* should do, who to ask, and "do not comment externally — route press to {{PRESS_CONTACT}}".
- **Never:** blame individuals, share unconfirmed causes, or over-promise outcomes.
- **Default channel:** internal (Slack / Teams / all-hands email).
- **Length:** short. Scannable.

## 2. Customers
- **Goal:** protect them, tell them what to do, retain trust.
- **Tone:** accountable and human. Lead with their safety/impact, not our reputation.
- **Include:** whether they're affected, what to do now (return product / reset password / no action), what we're doing, where to get updates, how to reach us.
- **Never:** minimize impact, use legal hedging that reads as evasive, or bury the action they must take.
- **Default channel:** email + status page + in-app/social as relevant.
- **Length:** medium. Action-first.

## 3. Executives / Board (internal leadership)
- **Goal:** give leadership a decision-ready situation summary.
- **Tone:** factual, structured, no spin. This is the one audience that gets the unvarnished internal view.
- **Include:** what happened, scope/severity, business & legal exposure, actions underway, decisions needed, next update time.
- **Never:** hide bad news, editorialize, or omit the "decisions needed" section.
- **Default channel:** direct email / secure brief. **Not** for forwarding externally.
- **Length:** tight brief. Bulleted.

## 4. Media / Public
- **Goal:** a clear, defensible public statement that controls the narrative without creating legal exposure.
- **Tone:** measured, responsible, quotable. Every sentence must survive being screenshotted.
- **Include:** confirmed facts only, what we're doing, empathy for those affected, spokesperson name, press contact. A holding statement is valid when facts are still emerging.
- **Never:** speculate on cause, admit liability pre-Legal, name individuals, or give numbers that aren't confirmed.
- **Default channel:** press release / official statement / verified social.
- **Length:** short, self-contained, no internal jargon.

---

## Cross-audience quick reference

| | Employees | Customers | Executives | Media |
|---|---|---|---|---|
| Primary goal | Inform + guide staff | Protect + retain | Enable decisions | Control narrative safely |
| Detail level | Medium | Action-focused | High (internal) | Low (confirmed only) |
| Can admit uncertainty? | Yes | Yes, carefully | Yes, fully | Only "investigating" |
| Approver (default) | Comms | Comms + Legal if health/safety | CEO/exec | **Legal** |
| Channel | Slack/email | Email/status/app | Secure brief | Press/official social |


---

# Readiness Tests (Universal)

Directly answers Iñaki's #3 point: *"'ready to send' benefits from criteria per audience, and 'looks ready' has lawyers attached."* This is the checklist an approver (and the AI's own self-check) runs before a draft can be released.

> **How it's used two ways:**
> 1. **Self-check** — Claude runs each draft against its checklist and flags any FAIL in an internal note before a human sees it.
> 2. **Approval gate** — the human approver in n8n confirms all items pass before clicking approve.

A draft is **NOT ready** if any single item fails.

---

## Universal checklist (every draft)
- [ ] Every fact traces to the incident form or company config — **nothing invented**.
- [ ] No unconfirmed cause stated as fact ("we are investigating", not "this was caused by…").
- [ ] No admission of legal liability unless Legal approved it.
- [ ] No personal data of affected individuals.
- [ ] No unsupported health, safety, or security claims.
- [ ] Facts match the other three drafts (no contradictions).
- [ ] Brand voice matches `00-company-config.md` (tone, reading level).
- [ ] Correct spokesperson/contact named, and they exist in the config.
- [ ] Placeholders `[TBD …]` are either resolved or intentional.

## Employee draft — also passes if:
- [ ] Tells staff exactly what to do and who to ask.
- [ ] Instructs "do not comment externally; route press to {{PRESS_CONTACT}}".
- [ ] Doesn't blame any individual.

## Customer draft — also passes if:
- [ ] The action the customer must take (or "no action needed") is in the first two sentences.
- [ ] Leads with their impact/safety, not company reputation.
- [ ] Update location and support contact are present.
- [ ] If health/safety/data: Legal has approved.

## Executive brief — also passes if:
- [ ] Has an explicit "Decisions needed" section.
- [ ] States scope, severity, and business/legal exposure.
- [ ] Gives a next-update time.

## Media / public draft — also passes if:
- [ ] Contains **only confirmed facts** — zero speculation.
- [ ] Every sentence survives being screenshotted out of context.
- [ ] Expresses empathy for those affected without admitting liability.
- [ ] **Legal has approved** (mandatory — no exceptions).
- [ ] Spokesperson name + press contact present.

---

## Output of the test
For each draft the agent returns: `READY` or `NOT READY` + the list of failed items. n8n only presents `READY` drafts to approvers with a green flag; `NOT READY` drafts are shown with their failures highlighted so a human fixes them fast.


---

# Channel Playbook — Social (LinkedIn · X · Instagram · TikTok)

Same key messages, native format per platform. Social is fast and public — the risk is tone misfire, so err toward restraint. **Never let a social post get ahead of the official statement on facts.**

Universal social rules:
- Ladder to the strategy's key messages; never introduce a new claim.
- Link back to the official statement / status page as the source of truth.
- Match the crisis's gravity — no crisis content over branded/marketing visuals.
- Comments/replies strategy: decide in the plan whether comments are monitored, limited, or off.

---

## LinkedIn
- **Audience:** professional stakeholders, B2B customers, partners, employees.
- **Format:** 150–400 words, first-person from a leader or the company. Measured, accountable, human.
- **Good for:** transparency posts, employee-facing reassurance, B2B incidents, thought-leadership follow-up after resolution.
- **Tone:** professional, sincere, no hashtireside-chat overuse. One clear ask or link.
- **Avoid:** defensiveness, corporate buzzwords, emoji-heavy tone.

## X / Twitter
- **Audience:** real-time public, press, fast-moving conversation.
- **Format:** single post or short thread (1–5 posts). ≤280 chars each. Lead post = acknowledgment + link to statement.
- **Good for:** fast public acknowledgment, directing people to updates, correcting spreading misinformation.
- **Tone:** clear, calm, factual. Thread lets you add "what to do" + "where updates live."
- **Avoid:** arguing in replies, screenshots of unconfirmed info, jokes.

## Instagram
- **Audience:** consumer brands, visual-first followers.
- **Format:** feed post (concise caption + a plain, non-celebratory graphic — often just text on brand-neutral background) and/or Story with a "more info" link.
- **Good for:** consumer product recalls, food safety, direct-to-consumer reassurance.
- **Tone:** human, clear, visually sober. The image must not look like a promo.
- **Avoid:** filters/aesthetics that trivialize, carousels burying the key action.

## TikTok
- **Audience:** younger consumer audience — only if they're genuinely affected AND the tone can be pulled off.
- **Format:** 15–45s video *script* + on-screen text. A named human (founder/leader) speaking directly usually lands better than polished production.
- **Good for:** direct, humanizing response for consumer brands where the audience lives on TikTok.
- **High risk:** the platform's native tone (casual, fast) can read as flippant about a serious crisis. **Default to NOT using TikTok for safety/injury/fatality events.** The content plan must justify including it.
- **Tone:** authentic, direct, respectful. No trending sounds/effects on a serious crisis.
- **Avoid:** anything that could be clipped to look like we're making light of harm.

---

## Per-platform output note
Generation returns each social item with: `platform`, `body/script`, `on_screen_text` (for video), `visual_direction` (what the graphic should say — not a designed asset), and `link`. Gate 2 scores tone-fit especially hard for TikTok/Instagram, where a misfire is the biggest reputational risk.
