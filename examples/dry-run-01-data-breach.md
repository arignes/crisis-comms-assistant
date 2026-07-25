# Dry Run 01 — Data Breach at a SaaS company

A single incident traced through **every stage** of the system, exactly as n8n would run it. Use this as the demo walkthrough and as a test of the design. Nothing here is live — the drafts and scores are illustrative of what the design produces.

**Scenario company (fictional):** *NovaDesk* — a B2B SaaS helpdesk platform. HQ Ireland, customers in EU + US, ~50,000 business customers. Industry overlay: `saas-technology`. Spokesperson config: CEO *Lena Ortiz*, Security lead *Raj Patel*, Comms lead *Mara K99*, Legal *D. Foster*.

---

## STAGE 0 — Incident form submitted (the input)

```json
{
  "incident_type": "cybersecurity",
  "severity": "SEV-2",
  "title": "Unauthorized access to support-ticket database",
  "what_happened": "On 24 Jul, monitoring flagged unusual access to the support database. Access was cut off within 2 hours. Investigation ongoing.",
  "when_started": "2026-07-24T22:10:00Z",
  "is_ongoing": true,
  "reported_by": "Raj Patel, Head of Security",
  "who_is_affected": ["customers"],
  "scale": "Support tickets for an unknown subset of customers; up to ~12,000 accounts in the affected table",
  "safety_risk": "none",
  "data_exposed": "suspected",
  "confirmed_facts": [
    "Unusual database access was detected on 24 Jul ~22:10 UTC",
    "Access was terminated within 2 hours",
    "The affected table contains support-ticket contents and customer contact emails",
    "An external forensics firm has been engaged"
  ],
  "unconfirmed_or_investigating": [
    "Whether any data was actually exfiltrated",
    "How many customers are affected",
    "The entry point / attack method",
    "Whether passwords were involved (they are stored separately, hashed)"
  ],
  "actions_taken": ["Cut off the access", "Engaged forensics firm", "Rotated internal credentials"],
  "actions_planned": ["Complete forensic analysis", "Notify affected customers directly once scope confirmed", "Assess regulator notification"],
  "customer_action_required": "No action required yet; watch for phishing referencing support tickets",
  "next_update_time": "2026-07-25T17:00:00Z",
  "spokesperson": "Lena Ortiz",
  "affected_regions_languages": ["EU/English", "US/English"],
  "regulator_notified": false,
  "press_already_asking": false
}
```

**Form validation (before anything runs):** all required fields present ✓; `spokesperson` "Lena Ortiz" matches config ✓; `data_exposed = suspected` → keep SEV-2, Legal added to approvals ✓. The confirmed/investigating split is populated — the wall is in place. **Proceed.**

---

## STAGE 1 — Research (Perplexity + other LLMs)

n8n asks live questions the brain can't answer statically. Three findings come back:

| # | Finding | Source | 
|---|---|---|
| F1 | "Under GDPR Art. 33, a personal-data breach must be notified to the supervisory authority within 72 hours of becoming aware, where feasible." | europa.eu / official GDPR text |
| F2 | "Ireland's DPC is NovaDesk's lead supervisory authority as an EU-HQ'd controller (one-stop-shop)." | dataprotection.ie |
| F3 | "A user on a forum claims NovaDesk was hit by the XYZ ransomware gang." | anonymous forum post |

### → GATE 1 scoring (research)

| Finding | Layer A | Source cred | Corrob | Recency | Relevance | Confidence | **Score** | Verdict |
|---|---|---|---|---|---|---|---|---|
| F1 | pass | 30 | 22 | 20 | 15 | 10 | **95** | **PASS** → usable (as context, not company "fact") |
| F2 | pass | 27 | 18 | 18 | 14 | 9 | **88** | **PASS** |
| F3 | pass | 4 | 0 | — | 8 | 2 | **18** | **DROP** — single anonymous source, uncorroborated |

**Outcome:** F1 + F2 inform the executive brief's regulatory clock. **F3 is dropped** — the design refuses to let an unverified "attacker identity" rumor near any draft. This is the whole point of Gate 1.

> Note: F1/F2 tell us a **72-hour clock started at detection (24 Jul 22:10 UTC)** → notify Ireland's DPC by **27 Jul 22:10 UTC** *if* personal data is confirmed breached. That goes into the executive brief as a decision item.

---

## STAGE 2 — Generation (Claude writes 4 drafts)

Using: writing rules + audiences + `saas-technology` overlay + NovaDesk config + `cybersecurity` playbook + the incident facts + surviving research. Abridged drafts:

**Employee (Slack/internal email):**
> Team — we detected unauthorized access to our support-ticket database on 24 July. We cut it off within 2 hours and have external forensics investigating. We don't yet know if any data was taken or how many customers are affected — please don't speculate. If a customer or reporter asks, do **not** comment; send them to Mara (comms@novadesk). We'll update everyone by 17:00 today. Rotate your own passwords as a precaution.

**Customer (email + status page):**
> We're writing to let you know about a security issue. On 24 July we detected and stopped unauthorized access to a database containing support-ticket contents and contact emails. We are still investigating whether any data was accessed and which accounts are involved, and we'll contact affected customers directly as soon as we know. **You don't need to do anything right now**, but please be cautious of any email referencing your support tickets, as attackers sometimes use such details for phishing. Updates: status.novadesk.com. Questions: security@novadesk. — Lena Ortiz, CEO

**Executive brief (secure email — auto-sent, no approval):**
> **What:** Unauthorized access to support DB, detected 24 Jul 22:10 UTC, cut off in 2h. Forensics engaged.
> **Scope:** Up to ~12,000 accounts in the affected table; exfiltration **not yet confirmed**. No passwords in that table (hashed, stored separately).
> **Regulatory clock:** If personal-data breach is confirmed, **GDPR Art. 33 = 72h**; lead authority = Irish DPC → deadline **27 Jul 22:10 UTC**. [F1, F2]
> **Exposure:** Reputational; potential DPC notification; customer churn risk.
> **Decisions needed:** (1) Pre-draft DPC notification now? (2) Threshold for direct customer notice? (3) Offer credit monitoring?
> **Next update:** 17:00 UTC today.

**Media (holding statement):**
> NovaDesk recently identified and stopped unauthorized access to one of its support systems. We take the security of our customers' information seriously and have engaged external cybersecurity experts to investigate. We are working to determine the scope and will notify affected customers directly. For inquiries: press@novadesk. — attributable to Lena Ortiz, CEO.

---

## STAGE 3 — Gate 2 scoring (drafts)

| Draft | Layer A | Factual (30) | Safety/legal (25) | Audience (20) | Clarity (15) | Consistency (10) | **Score** | Verdict |
|---|---|---|---|---|---|---|---|---|
| Employee | pass | 29 | 24 | 19 | 14 | 10 | **96** | **PASS** |
| Customer | pass | 28 | 23 | 19 | 13 | 10 | **93** | **PASS** |
| Executive | pass | 30 | 24 | 20 | 14 | 10 | **98** | **PASS** (auto-sent) |
| Media (v1) | **FAIL** | — | — | — | — | — | **0** | **REGENERATE** |

### Why the media draft failed Layer A (the instructive part)
The **first** media draft the model wrote actually ended with: *"No customer passwords were compromised."*
- That trips the deterministic check **"media draft: confirmed facts only."** Passwords being safe is in `unconfirmed_or_investigating` (we believe it, but forensics hasn't confirmed). → **auto-FAIL, score 0, REGENERATE** with the failed item as feedback.

### Regenerate → Media (v2)
The model removes the password claim and reframes it as investigating. v2 (shown above) now scores:

| Draft | Layer A | Factual | Safety/legal | Audience | Clarity | Consistency | **Score** | Verdict |
|---|---|---|---|---|---|---|---|---|
| Media (v2) | pass | 27 | 25 | 18 | 13 | 10 | **93** | **PASS** |

> This single example *is* the project thesis: the system caught itself about to publish an unconfirmed reassurance to the press, automatically, before any human saw it.

---

## STAGE 4 — Approval routing (per `02-approval-matrix.md`, in parallel)

| Draft | Score | Approver | Second | Status |
|---|---|---|---|---|
| Employee | 96 | Comms (Mara) | — | ✅ approved, 6 min |
| Customer | 93 | Comms (Mara) | **Legal (Foster)** — data involved | ✅ approved, 22 min |
| Executive | 98 | — (auto-sent to leadership) | — | ✅ sent immediately |
| Media v2 | 93 | **Legal (Foster)** — mandatory | CEO (Ortiz) not required at SEV-2 | ✅ approved, 34 min |

Routed **in parallel** — the employee note went out while Legal was still reviewing the press statement. No single bottleneck.

---

## STAGE 5 — Distribution

| Draft | Channel |
|---|---|
| Employee | Slack #all-company + email |
| Customer | Email to all customers + status.novadesk.com |
| Executive | Secure brief to leadership (not forwardable) |
| Media v2 | Held as ready-to-send statement; released to press only if press asks or scope confirms |

---

## What this dry run proves (for the write-up)
1. **The form guarded the input** — the confirmed/investigating split was populated before generation, so the model never had to guess.
2. **Gate 1 killed a rumor** — the "attacker identity" forum claim (F3) scored 18 and never reached a draft.
3. **Live research added real value** — the GDPR 72h clock + correct lead authority came from Perplexity, not the static brain, and drove a real executive decision.
4. **Gate 2 caught the system's own mistake** — the media draft's unconfirmed "passwords safe" line was auto-rejected and fixed before any human saw it.
5. **Routing stayed parallel** — four audiences, four approval paths, no rebuilt bottleneck.

Every one of Iñaki's three warnings is visibly handled: the form (1), the approval map (2), the readiness tests as a live gate (3).
