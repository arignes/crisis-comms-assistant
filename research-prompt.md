# Research Prompt — Crisis Management, Industries & Company Examples

> Paste the **master prompt** below into any research tool (Claude, ChatGPT with search, Perplexity, or Claude Code's `deep-research` skill). It's built to produce output that plugs straight into the `crisis-brain/` (playbooks + industry overlays + real examples). Use the targeted variants underneath for depth on one area.

---

## MASTER PROMPT

```
Act as a crisis communications researcher. I'm building an AI-powered Crisis
Communication Assistant that generates messaging for four audiences (employees,
customers, executives, media) during corporate crises. I need a structured,
sourced briefing to inform its playbooks and industry rules.

Research and return the following, with citations/sources for every factual claim
(regulations, deadlines, and case outcomes especially):

PART 1 — CRISIS TYPES
For each of these crisis types: product recall, cybersecurity/data breach,
service outage, food safety/contamination, workplace accident, plus 2–3 other
common corporate crisis types you'd add:
  - What typically goes wrong in the COMMUNICATION (not the operational failure)
  - The single biggest messaging mistake companies make
  - What "good" looks like: 3–5 principles for handling it well
  - Any regulatory notification deadline that affects timing

PART 2 — INDUSTRY DIFFERENCES
For these industries: food & beverage, SaaS/technology, healthcare, financial
services, retail/e-commerce (add 1–2 more if relevant):
  - Which regulators / mandatory notifications apply and the timelines
  - How audience expectations and tone differ from other industries
  - High-risk phrasing that carries specific legal/regulatory weight
  - Which crisis types escalate fastest in this industry

PART 3 — REAL COMPANY CASE STUDIES
Give 8–12 well-documented real examples, a MIX of:
  - Textbook GOOD crisis responses (what they did right, why it worked)
  - Notable BAD/failed responses (what the communication got wrong)
Span multiple industries and crisis types. For each: company, year, crisis type,
what they communicated, the outcome, and the ONE transferable lesson.
Include at least the classic reference cases and some recent (last ~5 years) ones.

PART 4 — FRAMEWORKS
Briefly summarize the established crisis-communication frameworks and models
practitioners actually use (e.g. Situational Crisis Communication Theory, the
"stealing thunder" principle, holding statements, the CERC model), and when each
applies.

FORMAT
- Use clear headings per part.
- Tables where it aids comparison (esp. Parts 2 and 3).
- Flag anything where sources disagree or the evidence is thin.
- End with "Top 10 takeaways for designing the assistant."
- Cite sources inline.
```

---

## TARGETED VARIANTS (use when you want depth on one thing)

### A. Deep-dive one industry
```
Give me a deep briefing on crisis communication in [INDUSTRY]. Cover: every
regulator and mandatory-notification deadline that applies; the 4–5 crisis types
most common in this industry; industry-specific phrasing that creates legal or
regulatory exposure; and 4–5 real company case studies (mix of handled-well and
handled-badly) with the transferable lesson from each. Cite sources.
```

### B. Deep-dive one crisis type
```
Give me a deep briefing on communicating during a [CRISIS TYPE] (e.g. data breach).
Cover: the timeline of what to say and when; the confirmed-vs-unconfirmed
information problem and how the best responders handle it; regulatory notification
duties across the US and EU; the top messaging mistakes; and 5 real examples
(good and bad) with lessons. Cite sources.
```

### C. Case-study mining (for your presentation)
```
Find 10 famous corporate crisis-communication case studies, half regarded as
model responses and half as cautionary failures. For each give: company, year,
what happened, exactly what they said (or failed to say), the result, and one
sentence on the lesson. Prioritize cases taught in business/PR courses plus a few
from the last 5 years. Present as a table.
```

### D. Regulation-focused (for the industry overlays)
```
For [INDUSTRY] operating in [MARKETS, e.g. EU + US], list every mandatory
external notification a company must make during a crisis: which regulator, which
trigger, the deadline, and the consequence of missing it. Cover data breaches,
product/safety recalls, and workplace incidents. Cite the specific
regulation/article. Flag where rules differ by market.
```

---

## How to feed results back into the brain
- **Part 1 / Variant B** → refines `crisis-brain/playbooks/*.md` (add "language to avoid," sharpen "core risk").
- **Part 2 / Variants A & D** → refines `crisis-brain/industries/*.md` (real regulators + deadlines).
- **Part 3 / Variant C** → source material for your report and presentation; some become test scenarios for the assistant.
- **Part 4** → optional: add a short `crisis-brain/06-frameworks.md` if you want the AI to name the model it's applying.

## Tip
Run the master prompt in a tool **with live web search** so regulatory deadlines and case outcomes are current and sourced. In Claude Code you can also run the built-in `deep-research` skill and paste the master prompt as its input.
