# Brain Connection Kit — for the Groq workflow (Tej's n8n)

This connects the GitHub crisis-brain to the **Groq-based** workflow so drafting follows all the rules in this repo. It's 3 small changes, ~10 minutes. Nothing else in the workflow changes — Telegram gates, WordPress publishing, skip-approval logic all stay as they are.

**What it does:** before drafting, a Code node downloads the brain bundle from GitHub and builds the AI instructions from it. Update a rule in the repo → the workflow follows the new rule on the next run, no redeploy.

---

## Change 1 — Add a Code node: "Assemble Draft Prompt (Brain)"

Add a **Code** node (JavaScript, "Run Once for All Items") right **before** `Groq - Draft All Communications`. Paste this:

```javascript
const incoming = $input.first().json;
let base = {};
// Use the node that holds your parsed analysis + incident fields.
// In this workflow it's "Parse Analysis Result" — adjust if renamed.
try { base = $('Parse Analysis Result').first().json; } catch (e) {}
const data = Object.assign({}, base, incoming);

const brainUrl = 'https://raw.githubusercontent.com/arignes/crisis-comms-assistant/main/crisis-brain/bundles/drafting-brain.md';
let brain = '';
let fetchErr = '';
try {
  if (typeof $helpers !== 'undefined' && $helpers && $helpers.httpRequest) {
    brain = await $helpers.httpRequest({ method: 'GET', url: brainUrl, json: false });
  } else {
    brain = await this.helpers.httpRequest({ method: 'GET', url: brainUrl, json: false });
  }
} catch (e) { fetchErr = e.message; }
if (!brain) {
  try { const resp = await fetch(brainUrl); brain = await resp.text(); }
  catch (e) { fetchErr = fetchErr + ' / ' + e.message; }
}
if (!brain) {
  brain = 'CRISIS COMMUNICATION RULES: Never invent facts. Only confirmed facts in the media statement; frame unconfirmed items as under investigation. Match tone to each audience. Never admit legal liability. (Brain fetch failed: ' + fetchErr + ')';
}

// ⚠️ IMPORTANT: keep this schema IDENTICAL to what your "Parse Draft Response"
// node expects. Below is the standard four-audience schema; if your parser
// also expects social posts, use the extended one from the comments.
const schema = 'Respond ONLY with valid JSON, no markdown fences, matching this schema: {"employees":{"subject":string,"body":string},"customers":{"subject":string,"body":string},"executives":{"subject":string,"body":string},"media":{"headline":string,"body":string}}';

const detail = 'DETAIL REQUIREMENTS: Use EVERY fact provided in the incident — names, titles, dates, platforms, view counts, locations, and actions taken. Target lengths: employees 180-280 words with numbered action steps; customers 180-280 words structured as what we know / what we are doing / what you should do; executives 250-350 words with labeled sections (SITUATION, SCOPE, EXPOSURE, ACTIONS UNDERWAY, DECISIONS NEEDED, NEXT UPDATE); media 200-300 words in inverted-pyramid press-release style with a dateline. If contacts, spokesperson names, URLs, or update times are provided — use them exactly. Use a [TBD — confirm ...] placeholder ONLY for a genuinely missing fact; for update timing with no time given, commit to "within 24 hours".';

let systemPrompt = String(brain)
  + '\n\n---\nUsing the crisis communication rules and audience guidance above, draft the four-audience communications. Never invent facts not present in the incident. Only confirmed facts may appear in the MEDIA statement; frame anything unconfirmed as under investigation. '
  + detail + ' ' + schema;
if (data.revisionFeedback) { systemPrompt += ' Incorporate this reviewer feedback from the prior draft: ' + data.revisionFeedback; }

const userPrompt = 'Incident type: ' + data.incidentType
  + '\nTitle: ' + data.title
  + '\nSeverity: ' + data.severity
  + '\nAnalysis summary: ' + (data.triageSummary || data.analysisSummary || '')
  + '\nDescription: ' + data.description
  + '\nOccurred: ' + data.occurredAt
  + '\nLocation: ' + data.location
  + '\nAffected parties: ' + data.affectedParties
  + '\nActions taken: ' + data.actionsTaken
  + '\nLegal sensitivity: ' + (data.legalSensitivity || '')
  + '\nKey risks to avoid stating carelessly: ' + (data.keyRisks || '')
  + '\n\nDraft communications ONLY for the audiences that need them: employees=' + data.notifyEmployees + ', customers=' + data.notifyCustomers + ', executives=' + data.notifyExecutives + ', media=' + data.notifyMedia + '. For audiences not needed, still return an object but with empty strings.';

return [{ json: Object.assign({}, data, { systemPrompt, userPrompt, brainLoaded: brain.length > 2000 }) }];
```

**Wire it:** `Parse Analysis Result` → `Assemble Draft Prompt (Brain)` → `Groq - Draft All Communications` (replace the direct connection).

---

## Change 2 — Point the Groq draft call at the brain

Open `Groq - Draft All Communications` and replace the **messages** part of the request body so it uses the two fields from Change 1. Keep your model name and other settings; only the messages change:

```
={{ JSON.stringify({
  model: "YOUR_EXISTING_MODEL_NAME",
  messages: [
    { role: "system", content: $json.systemPrompt },
    { role: "user",   content: $json.userPrompt }
  ],
  response_format: { type: "json_object" },
  temperature: 0.4
}) }}
```

(If the node currently builds a different body shape, just make sure `systemPrompt` becomes the system message and `userPrompt` the user message.)

---

## Change 3 — Route the revision loops through the brain

The four `Capture Revision - …` nodes currently loop back to `Groq - Draft All Communications` directly. Reconnect each one to **`Assemble Draft Prompt (Brain)`** instead, so revised drafts also follow the rules.

The assemble node picks up feedback from a field named `revisionFeedback` — if your capture nodes store the reviewer notes under a different name, either rename the field there or change `data.revisionFeedback` in the code.

---

## Verify it worked
1. Run a test incident.
2. Open the `Assemble Draft Prompt (Brain)` node's output: `systemPrompt` should **start with "# Drafting Brain (bundle)"** and `brainLoaded` should be `true`. If instead you see "(Brain fetch failed…)", tell Arina — the fallback rules kicked in.
3. In the drafts: missing facts should appear as `[TBD — confirm …]` (never invented), the employee draft should tell staff not to comment publicly, and the media statement should contain only confirmed facts.

## Known gotcha
If a draft-preview or expression ever shows literally `{{ $json... }}` as text, the field lost its `=` expression prefix (the n8n editor sometimes strips it on re-save). Re-add the leading `=` to that field.
