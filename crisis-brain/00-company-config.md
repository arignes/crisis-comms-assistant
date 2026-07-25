# Company Config — {{COMPANY_NAME}}

> **This is the per-company layer.** Copy this file once per client and fill every `{{PLACEHOLDER}}`.
> Any field left blank means the AI must NOT invent it — it will write `[TBD — confirm with {{owner}}]` in the draft instead of guessing.

## Identity
- **Legal name:** {{LEGAL_NAME}}
- **Public/brand name:** {{BRAND_NAME}}
- **Industry:** {{INDUSTRY}}  → load the matching overlay from `industries/{{INDUSTRY}}.md`
- **Headquarters / jurisdiction:** {{HQ_LOCATION}}
- **Primary markets & languages:** {{MARKETS_AND_LANGUAGES}}
- **Regulators that apply:** {{REGULATORS}} (e.g. FDA, GDPR/DPA, FCA)

## Spokespeople & signatories
| Role | Name | Title | Signs for |
|---|---|---|---|
| CEO / top exec | {{CEO_NAME}} | {{CEO_TITLE}} | Executive & media (major crises) |
| Comms lead | {{COMMS_NAME}} | {{COMMS_TITLE}} | Employee & customer messages |
| Legal | {{LEGAL_NAME_PERSON}} | {{LEGAL_TITLE}} | Media / regulatory statements |
| Security / ops | {{SECURITY_NAME}} | {{SECURITY_TITLE}} | Cyber & outage technical detail |

## Brand voice (applies to all copy)
- **Personality:** {{VOICE_TRAITS}} (e.g. "calm, direct, human — never corporate-defensive")
- **We always sound:** {{ALWAYS}}
- **We never sound:** {{NEVER}} (e.g. dismissive, jargon-heavy, falsely reassuring)
- **Reading level target:** {{READING_LEVEL}} (default: plain, ~grade 8)

## Boilerplate (reusable approved blocks)
- **Company one-liner (for media):** {{BOILERPLATE_ABOUT}}
- **Standard apology stem:** {{APOLOGY_STEM}}
- **Where people get updates:** {{STATUS_PAGE_OR_CHANNEL}}
- **Contact for press:** {{PRESS_CONTACT}}
- **Contact for affected customers:** {{CUSTOMER_SUPPORT_CONTACT}}

## Hard constraints (never override)
- Never admit legal liability before Legal has approved. Use "we are investigating" language until confirmed.
- Never publish personal data of affected individuals.
- Never make health/safety claims that aren't confirmed by {{SAFETY_AUTHORITY}}.
- {{OTHER_COMPANY_SPECIFIC_RULES}}
