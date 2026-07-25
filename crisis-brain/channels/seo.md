# Channel Playbook — SEO / Search (owning the narrative)

When a crisis breaks, people **search** for it. What they find in the first hours shapes public understanding more than any single post. The goal: make the company's own accurate statement the top, clearest result — not speculation, not a competitor's take, not an old negative article.

This is legitimate crisis SEO/AEO (answer-engine optimization): help searchers and AI assistants find the *truth quickly*. It is **not** hiding information or manipulating results.

---

## Actions the brain can plan

### 1. A dedicated, indexable response page
- A clean URL on the company site (e.g. `/security-update` or `/product-recall-[name]`) hosting the official statement.
- Title tag + H1 that match how people will actually search ("[Company] data breach — what happened and what to do").
- Updated in place with a visible "last updated" timestamp so it stays the freshest, most authoritative source.

### 2. Structured data / schema
- Mark up the page so search engines and AI assistants parse it cleanly (e.g. `Article` / `NewsArticle`, `FAQPage` for the common questions).
- A clear **FAQ block** answering the exact questions people ask ("Is my data safe?", "What do I need to do?", "Which products are affected?") — this is what AI answer-engines quote.

### 3. Query targeting
- From research + likely search behavior, list the head terms people will use: `[company] [crisis type]`, `[company] recall`, `is [company] safe`, `[product] problem`.
- Ensure the response page and FAQ cover those phrasings in plain language.

### 4. Consistency signals
- The response page, the PR article, and social all link to the same canonical URL, reinforcing it as *the* source.
- Keep messaging identical to the statement — search snippets must not contradict the official facts.

### 5. Monitor & correct
- Track what's ranking and what AI assistants say about the crisis; if misinformation is ranking, the correction posture (statement + PR + updated FAQ) is the counter — with facts, not takedowns.

---

## Rules
- **Accuracy over ranking, always.** Never optimize a claim that isn't confirmed. Confirmed facts only on an indexable public page.
- **Update, don't proliferate.** One authoritative page updated over time beats many competing pages (which split authority and create contradiction risk).
- **No manipulation.** No cloaking, no suppressing legitimate results, no fake reviews/backlinks. This channel builds trust; deception destroys it and can be illegal.

## Output for n8n
Generation returns: the response-page copy, `<title>`/H1/meta description, the FAQ Q&A pairs (for schema), and the target query list. A human/CMS publishes it; the URL then feeds every other material's "learn more" link.
