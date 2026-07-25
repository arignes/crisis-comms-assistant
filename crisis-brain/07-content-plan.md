# Content Plan — deciding WHICH materials to create

Once the strategy passes Gate S, the brain builds a **content plan**: the selective list of materials to produce, each tied to a key message, a channel, an owner, and a time. The rule is **selective, not maximal** — not every crisis needs a TikTok, and over-communicating on the wrong channel *creates* attention you didn't want.

> **Input:** the approved strategy proposal (`06-strategy-proposal.md`).
> **Output:** the content-plan array below. Each item then gets drafted using its channel playbook in `channels/`.

---

## The plan object (one row per material)

```json
{
  "content_plan": [
    {
      "id": "stmt-01",
      "type": "company-statement",
      "channel": "website / press",
      "audience": "media + public",
      "key_messages": ["msg-1", "msg-2"],
      "priority": "P0",
      "timing": "0–2h",
      "owner": "Legal + Comms",
      "why": "anchors the official narrative everything else points to"
    }
  ]
}
```

## Material catalogue (what the brain can choose from)

| Type | Channel | Playbook | Typical use in a crisis |
|---|---|---|---|
| **Company statement** | Website / press | `channels/pr-and-statement.md` | The anchor. Almost always P0. |
| **PR article / press release** | Wire / media | `channels/pr-and-statement.md` | When proactively shaping coverage. |
| **LinkedIn post** | LinkedIn | `channels/social.md` | Professional stakeholders, B2B, employees, partners. |
| **X / Twitter post/thread** | X | `channels/social.md` | Real-time public acknowledgment; fast-moving stories. |
| **Instagram post/story** | Instagram | `channels/social.md` | Consumer brands; visual audience. |
| **TikTok video/script** | TikTok | `channels/social.md` | Only when the audience is there and tone can fit; high risk of misfire. |
| **Push notification** | App / mobile | `channels/direct.md` | Urgent action for existing users (safety, outage, reset). |
| **Email** | Owned list | `channels/direct.md` | Direct, detailed comms to customers/employees. |
| **SEO / search actions** | Search | `channels/seo.md` | Own the narrative when people Google the crisis. |

---

## Selection rules (how the brain decides what's IN the plan)

- **Match channel to where the affected audience actually is.** A B2B SaaS breach → LinkedIn + email + statement; probably **no** TikTok. A consumer food recall → Instagram + email + push + statement + SEO.
- **Severity sets breadth.** SEV-3: often just an internal note + status page. SEV-1: full kit across owned + earned + search.
- **Posture sets tone of the plan.** A *holding pattern* plan is light (statement + one social ack + "updates here"); a *full-transparency* plan is comprehensive.
- **Push/urgent channels only for genuine action.** Push notifications are for "do X now" (reset password, stop using product), never for reputation management.
- **Every item must carry ≥1 key message** from the strategy. If a proposed material doesn't ladder to a key message, cut it.
- **SEO is a channel, not an afterthought** — if people will search the crisis, plan for what they find (see `channels/seo.md`).

---

## Output for n8n
The plan is a JSON array n8n **loops over** — one generation call per item, each routed to its channel playbook and then Gate 2. Priority (P0/P1/P2) sets generation + approval order; `timing` feeds the distribution scheduler.

## Consistency guarantee
Because every material references the **same key_messages** from one approved strategy, twelve pieces of content across six channels still tell one story. That is the entire value proposition of the system: *consistency across many audiences and formats, under pressure.*
