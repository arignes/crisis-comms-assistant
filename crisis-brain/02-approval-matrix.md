# Approval Matrix (Universal + Industry notes)

Directly answers Iñaki's #2 point: *"If every message routes to one approver, you've rebuilt the bottleneck you set out to remove."* Different messages have different risk, so they have different approvers and different speed.

> **How n8n uses this:** after Claude generates the 4 drafts, n8n looks up each draft's audience + the incident severity here, and routes it to the named approver role. Approval is checked against `03-readiness-tests.md`.

---

## Default routing (by audience)

| Draft | Default approver | Second approver (if triggered) | Target turnaround |
|---|---|---|---|
| **Employee** | Comms lead | HR (if staff safety/discipline involved) | 15 min |
| **Customer** | Comms lead | Legal (if health, safety, data, or refunds) | 30 min |
| **Executive brief** | Auto-send to execs (no approval — it's *for* them) | — | Immediate |
| **Media / public** | **Legal** (mandatory) | CEO/exec (major severity) | 30–60 min |

The executive brief is intentionally *not* gated — its job is to let leadership approve everything else faster.

---

## Severity escalation

Severity comes from the incident form (`04-incident-form-schema.md`). Higher severity pulls in more senior approvers.

| Severity | Definition | Extra approvers required |
|---|---|---|
| **SEV-3 (minor)** | Contained, no external/safety impact | Defaults only |
| **SEV-2 (major)** | Customer-facing, limited harm/exposure | Legal on customer + media; exec notified |
| **SEV-1 (critical)** | Safety risk, data breach, regulatory, or press already asking | Legal + CEO sign every external message; regulator-notification clock starts |

---

## Parallel, not serial

To avoid the bottleneck: n8n routes the four drafts to their approvers **in parallel**, not one-after-another. The employee message shouldn't wait on Legal finishing the press statement. Only the media draft is a hard blocker for public release.

---

## Industry note
Some industries add mandatory approvers or external notifications. Those deltas live in `industries/*.md` (e.g. healthcare adds a Privacy Officer; finance adds a regulator-notification step). Load the company's industry overlay to apply them.

## Escalation contacts
Filled per company in `00-company-config.md`. If a required approver is unreachable within the turnaround window, escalate to their backup; never publish an external message without its mandatory approver.
