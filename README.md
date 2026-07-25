# Crisis Communication Assistant — Group 2

An AI-powered system that takes a **crisis (a link + a short description)** and produces a **complete, approved crisis-response content kit** — strategy, official statement, PR article, platform-specific social posts, emails, push notifications, and SEO — with automatic quality checks and human approval built in.

University project for *Designing AI-Powered Marketing Campaigns*. Advisor: Iñaki.

---

## Start here, depending on who you are

| You are… | Read this |
|---|---|
| **Understanding the whole design** | [`ARCHITECTURE.md`](ARCHITECTURE.md) — the full pipeline, plain-language |
| **Wiring it into n8n** (Arina's friend) | [`N8N-SETUP.md`](N8N-SETUP.md) — step-by-step, no marketing knowledge needed |
| **Exploring the "brain" (the rules)** | [`crisis-brain/README.md`](crisis-brain/README.md) — the file map |
| **Seeing it work** | [`examples/dry-run-01-data-breach.md`](examples/dry-run-01-data-breach.md) — one crisis traced end-to-end |
| **Researching to improve it** | [`research-prompt-perplexity.md`](research-prompt-perplexity.md) |

---

## What's in this repo

```
README.md                     ← you are here
ARCHITECTURE.md               ← the full pipeline design (3 gates + human approval)
N8N-SETUP.md                  ← how to build the n8n workflow (for a non-marketer)
research-prompt*.md           ← prompts to research crisis comms (Perplexity + general)
examples/                     ← worked dry-run(s)
crisis-brain/                 ← THE BRAIN: all rules, strategy logic, channels, scoring, skills
```

## The brain in one picture
```
Universal rules + Industry overlay + Company config + Playbook + Strategy → Content plan → Materials
        (always)      (pick 1)         (pick 1)       (pick 1)    (per crisis)   (selective)   (many formats)
```

## The pipeline in one line
**link → extract facts → research (Gate 1) → strategy (Gate S) → content plan → generate materials (Gate 2) → human approval → distribute**

## The one idea that makes it safe
Every fact is separated into **confirmed** vs. **still investigating**, and that wall is enforced at every stage. The system will write `[TBD — confirm]` before it will ever guess. Three automatic gates + a human approver stand between a crisis and anything being published.

---

## Credits
Marketing craft skills in `crisis-brain/skills/` are vendored from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT License, © Corey Haines).
