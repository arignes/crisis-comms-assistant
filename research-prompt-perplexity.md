# Research Prompts — Perplexity Version

> Perplexity works best with **focused queries run as a thread**, not one long mega-prompt. Run Query 1 first, then paste the follow-ups **in the same thread** so it keeps context. Turn on **Pro / Deep Research** mode if you have it — it pulls more sources. Every query already asks for citations (Perplexity gives them by default).

---

## QUERY 1 — Start here (crisis types + what good looks like)
```
I'm researching corporate crisis communication for a project. For these crisis
types — product recall, data breach/cybersecurity, service outage, food safety
contamination, workplace accident — tell me for each: what companies most often
get WRONG in their public messaging, the single biggest mistake, and 3 principles
for handling the communication well. Include any legal notification deadline that
affects timing. Use a table and cite sources.
```

## QUERY 2 — Industry differences (follow-up in same thread)
```
Now compare how crisis communication differs across these industries: food &
beverage, SaaS/technology, healthcare, financial services, retail/e-commerce.
For each: which regulators and mandatory notifications apply (with deadlines),
how tone and audience expectations differ, and which crisis types escalate
fastest. Table format, with sources.
```

## QUERY 3 — Real company case studies (follow-up)
```
Give me 10 famous real corporate crisis-communication case studies — half widely
taught as model responses, half as cautionary failures. Span different industries.
For each: company, year, what happened, what they communicated (or failed to),
the outcome, and one transferable lesson. Present as a table with sources.
```

## QUERY 4 — Frameworks (follow-up)
```
Summarize the main crisis-communication frameworks practitioners actually use —
Situational Crisis Communication Theory (SCCT), the "stealing thunder" principle,
holding statements, and the CERC model. For each: the core idea and when to use
it. Cite sources.
```

## QUERY 5 — Regulatory deadlines (follow-up, feeds the industry overlays)
```
List the mandatory external notifications a company must make during a crisis in
the EU and the US: for data breaches, product/safety recalls, and workplace
incidents. For each — which regulator, the trigger, the deadline, and the
consequence of missing it. Cite the specific regulation (e.g. GDPR article, FDA,
OSHA, HIPAA). Note where EU and US differ.
```

---

## Single-shot version (if you'd rather run just ONE Perplexity query)
Perplexity can handle a broader ask in Deep Research mode. Use this only if you don't want a thread:
```
Research corporate crisis communication and give a sourced briefing with four
tables: (1) five crisis types (product recall, data breach, outage, food safety,
workplace accident) — biggest messaging mistake + how to handle each well;
(2) five industries (food & beverage, tech/SaaS, healthcare, finance, retail) —
regulators, notification deadlines, tone differences; (3) 10 real case studies,
half model responses and half failures, with the lesson from each; (4) the main
frameworks (SCCT, stealing thunder, holding statements, CERC). Cite every source
and end with the top 10 takeaways for building a crisis-comms assistant.
```

---

## After you get results
Save Perplexity's answers and feed them back into the brain:
- Queries 1 & 5 → sharpen `crisis-brain/playbooks/*.md` and `crisis-brain/industries/*.md`
- Query 2 → the industry overlays
- Query 3 → case studies for your report + demo scenarios
- Query 4 → optional `crisis-brain/06-frameworks.md`

**Tip:** in Perplexity you can click each source to verify it — do that for any regulatory deadline before you put it in the brain, since those are the claims Iñaki will check.
