# Incident Form Schema — *The Real Product*

Iñaki's #1 point: *"Treat the incident form as your real product. If it captures wrong facts, the system communicates confident nonsense to four audiences simultaneously."*

So this file defines the **exact fields** the intake form must capture. The form is the single source of factual truth for a given incident. **If a fact isn't captured here, the AI must not state it** — it writes `[TBD — confirm with {{owner}}]` instead.

> **How n8n uses this:** the webhook receives a JSON payload with these fields. Missing *required* fields → n8n rejects the submission and asks the reporter to complete it, *before* any generation runs. This is the guardrail against confident nonsense.

---

## Field definitions

### A. Incident basics (required)
| Field | Type | Notes |
|---|---|---|
| `incident_type` | enum | One of the playbook types: `product-recall`, `cybersecurity`, `service-outage`, `food-safety`, `workplace-accident`, `other`. Selects the playbook. |
| `severity` | enum | `SEV-1` / `SEV-2` / `SEV-3` — drives the approval matrix. |
| `title` | text | One-line summary. |
| `what_happened` | text | Plain factual description. **Facts only, no speculation.** |
| `when_started` | datetime | When it began (or was detected). |
| `is_ongoing` | bool | Still active, or contained/resolved? |
| `reported_by` | text | Name + role of the person filing (for follow-up). |

### B. Impact (required)
| Field | Type | Notes |
|---|---|---|
| `who_is_affected` | multiselect | Customers / employees / public / partners / specific segment. |
| `scale` | text/number | How many / how much / which regions or products. |
| `safety_risk` | enum | `none` / `potential` / `confirmed` — gates health-claim rules. |
| `data_exposed` | enum | `none` / `suspected` / `confirmed` — gates breach-notification rules. |

### C. What we know & are doing (required)
| Field | Type | Notes |
|---|---|---|
| `confirmed_facts` | list | Only things verified. These are the ONLY facts the media draft may use. |
| `unconfirmed_or_investigating` | list | Everything not yet verified — the AI must frame these as "under investigation," never as fact. |
| `actions_taken` | list | What we've already done. |
| `actions_planned` | list | Next steps + owners. |
| `customer_action_required` | text | What customers must do, or "no action needed." |

### D. Logistics (required)
| Field | Type | Notes |
|---|---|---|
| `next_update_time` | datetime | When we'll update next (used in every draft). |
| `spokesperson` | text | Must match a person in `00-company-config.md`. |
| `affected_regions_languages` | multiselect | Drives localization + which market rules apply. |

### E. Optional context
| Field | Type | Notes |
|---|---|---|
| `regulator_notified` | bool | If a regulator has/needs notification. |
| `press_already_asking` | bool | If true, bump urgency (often forces SEV-1 handling). |
| `related_incidents` | text | Links to prior/related events. |
| `attachments` | files | Evidence, product photos, error logs. |

---

## Validation rules (enforced before generation)
1. All **required** fields present → else reject with a list of what's missing.
2. `spokesperson` matches a name in the company config → else flag.
3. If `safety_risk = confirmed` or `data_exposed = confirmed` → force minimum `SEV-2` and add Legal to approvals.
4. `confirmed_facts` and `unconfirmed_or_investigating` must be **separate** — the boundary between them is what keeps the media statement safe.

## Design note for the write-up
The most important design decision in this whole project is the wall between `confirmed_facts` and `unconfirmed_or_investigating`. It is the single mechanism that stops the system from broadcasting speculation to the press. Emphasize it in the report.
