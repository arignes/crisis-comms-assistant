# Marketing Skills (vendored) — how they plug into the pipeline

These are expert marketing skills that **enhance** the brain's analysis and content quality. They are advisory craft knowledge (how to write a great PR pitch, how to frame a message, platform-native social rules) that sits *on top of* the crisis rules — they never override the safety layers (`05-writing-rules.md`, the confirmed/investigating wall, the scoring gates).

**Source & license:** vendored from [github.com/coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) by Corey Haines, MIT License (see `LICENSE`). Only the runtime files are kept; eval files were dropped. Version reference: plugin v2.9.0.

> **Priority rule for n8n:** if a marketing skill ever suggests something that conflicts with a crisis rule (e.g. a punchy hook that overstates safety), **the crisis rule wins.** Skills improve *how well* we say it; the brain governs *what we're allowed to say.*

---

## Which skill loads at which stage

| Pipeline stage | Load these skills | What they add |
|---|---|---|
| **0. Extract** | — | (pure fact extraction; no marketing craft) |
| **1. Research / analyse** | `customer-research`, `public-relations` | Sharper audience + earned-media analysis; how press will read the story |
| **2. Strategy & proposal** | `marketing-psychology`, `public-relations` | Message framing, persuasion principles, PR posture |
| **3. Content plan** | `public-relations`, `social` | Which channels/story angles are actually worth it |
| **4a. Statement / PR article** | `public-relations`, `copywriting`, `copy-editing` | Earned-media craft + tight copy + a clean edit pass |
| **4b. Social (LI/X/IG/TikTok)** | `social`, `copywriting`, `marketing-psychology` | Platform-native format + hooks + framing |
| **4c. Email / push** | `emails`, `copywriting`, `copy-editing` | Subject lines, structure, clarity |
| **4d. SEO page + FAQ** | `ai-seo`, `schema`, `copywriting` | Answer-engine optimization + structured data markup |
| **Gate 2 (quality)** | `copy-editing` | An editing rubric to catch weak/unclear copy before humans |

---

## The skills (what each is for)

| Skill | Use it for |
|---|---|
| [`public-relations/`](public-relations/) | Earned media, press strategy, journalist-ready statements, newsjacking judgment. **Most relevant to crisis.** |
| [`marketing-psychology/`](marketing-psychology/) | Persuasion & framing principles for the key messages (used carefully — never to manipulate in a crisis). |
| [`copywriting/`](copywriting/) | Core copy frameworks for every material. |
| [`copy-editing/`](copy-editing/) | The editing/clarity pass; feeds Gate 2's clarity dimension. |
| [`social/`](social/) | Platform-specific rules for LinkedIn, X, Instagram, TikTok — complements `channels/social.md`. |
| [`emails/`](emails/) | Email structure, subject lines, deliverability — complements `channels/direct.md`. |
| [`ai-seo/`](ai-seo/) | Getting the response page cited by search + AI answer engines — complements `channels/seo.md`. |
| [`schema/`](schema/) | Structured-data markup for the response page (FAQ/Article schema). |
| [`customer-research/`](customer-research/) | Understanding the affected audience for the analysis stage. |

---

## Important crisis caveat
These skills were written for **growth/marketing**, not crises. Their instinct is to sell and amplify. In a crisis that instinct is sometimes wrong (e.g. you don't "hook" attention onto a fatality). So:
- Use them for **craft** (clarity, structure, platform fit, framing).
- Ignore their **growth goals** (conversions, virality, hype) when the crisis rules or posture say restraint.
- `marketing-psychology` especially: use for *clear, honest* framing — never for dark patterns or spin. Gate 2's safety dimension will reject anything manipulative.
