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
