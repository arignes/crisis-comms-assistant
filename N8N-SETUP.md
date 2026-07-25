# n8n Setup Guide — wiring the Crisis Brain

**Audience:** the person building the n8n workflow. You don't need any marketing knowledge — the "brain" (the `crisis-brain/` folder) contains all the marketing and crisis expertise. Your job is plumbing: move text between an input, some API calls, a few checks, and outputs. This guide explains every step in plain terms.

---

## 0. The mental model (read this first)

The **brain** is just a folder of text files (markdown). It holds all the rules and expertise. Your n8n workflow does this:

```
input (a link + a description)
  → read the right brain files
  → send them + the input to an AI (Claude) as instructions
  → get back text (analysis, then strategy, then content)
  → run a few automatic checks ("gates") on that text
  → send anything that passes to a human to approve
  → publish the approved text
```

That's it. **The AI does the thinking; n8n moves the text around and enforces the checks.** You never have to judge the marketing quality yourself — the brain files and the AI do.

There are **3 automatic checkpoints ("gates")** where weak output gets stopped before a human sees it. Don't worry about *why* they exist — just build them; the brain tells the AI what to check.

---

## 1. What you need (accounts & keys)

| Thing | What it's for | Where |
|---|---|---|
| **n8n** | The workflow tool | n8n Cloud or self-hosted |
| **Anthropic API key** | Claude, the AI that writes | console.anthropic.com → API Keys |
| **Perplexity API key** | Live web research | perplexity.ai → API settings |
| **The brain** | The `crisis-brain/` folder | Put it in a **public GitHub repo** so n8n can fetch the files (easiest), or paste file contents into n8n nodes |
| Output accounts (later) | Slack/email/social to publish | Only needed for the final "distribute" step |

Store the API keys in **n8n → Credentials**, never typed into a node directly.

---

## 2. Where the brain lives (pick ONE)

**Option A — GitHub (recommended).** The brain already lives in a public repo. In n8n, fetch any file with an **HTTP Request** node (GET) using its "raw" URL. The pattern is:
`https://raw.githubusercontent.com/arignes/crisis-comms-assistant/main/<path>`

Concrete examples you can paste into an HTTP Request node right now:
- `https://raw.githubusercontent.com/arignes/crisis-comms-assistant/main/crisis-brain/05-writing-rules.md`
- `https://raw.githubusercontent.com/arignes/crisis-comms-assistant/main/crisis-brain/01-audiences.md`
- `https://raw.githubusercontent.com/arignes/crisis-comms-assistant/main/crisis-brain/prompts/generation-system-prompt.md`

The response body is the file's text — paste it into the system prompt of the next Claude call. This keeps the brain versioned: when Arina updates a rule, your workflow uses the new version automatically on the next run.

**Option B — Paste into n8n.** If you don't want GitHub, copy the text of the brain files you need into a **"Edit Fields (Set)"** node at the top of the workflow. Simpler to start, but you must re-paste when the brain changes.

Either way, the goal is the same: get the brain text into the workflow so it can be sent to Claude.

---

## 3. START HERE — the Minimum Viable Workflow (build this first)

Get a simple version working end-to-end **before** adding gates and multi-channel output. Six nodes:

1. **Manual Trigger** (later: Webhook/Form) — you paste a test link + description.
2. **HTTP Request → fetch brain files** — get `05-writing-rules.md`, `01-audiences.md`, `04-incident-form-schema.md`, and the `prompts/generation-system-prompt.md`.
3. **HTTP Request → Claude (extract + generate)** — send the brain + the input, ask for the 4 audience drafts. (Config in §5.)
4. **Edit Fields** — pull the 4 drafts out of Claude's JSON reply.
5. **Send Email / Slack (to yourself)** — see the drafts.
6. Done. ✅

If that works, you've proven the core loop. Then expand to the full pipeline below.

---

## 4. The full pipeline (node by node)

Each stage is "fetch the right brain files → call an AI → optionally check the result." The brain README (`crisis-brain/README.md`) and `ARCHITECTURE.md` name exactly which files feed each stage.

| # | Stage | n8n nodes | Brain files to load | Output |
|---|---|---|---|---|
| 0 | **Extract** | HTTP (fetch the crisis URL) → Claude | `04-incident-form-schema.md` | A filled "incident form" JSON |
| 1 | **Research** | HTTP → Perplexity → Claude (Gate 1) | `scoring/gate1-research-score.md` | Scored, trusted findings |
| 2 | **Strategy** | Claude → Claude (Gate S) | `06-strategy-proposal.md`, `skills/marketing-psychology`, `skills/public-relations` | A scored strategy proposal |
| 3 | **Content plan** | Claude | `07-content-plan.md` | A list of materials to create |
| 4 | **Generate** | Loop → Claude (Gate 2) per item | `channels/*`, matching `skills/*`, `scoring/gate2-draft-score.md` | Scored drafts |
| 5 | **Approve** | Slack/Email + **Wait** | `02-approval-matrix.md` | Human-approved drafts |
| 6 | **Distribute** | Slack/Email/social nodes | — | Published content |

**How "load the right brain files" works:** at each stage, fetch those files (§2) and paste their text into the **system prompt** field of the Claude call. You're literally concatenating text. `prompts/generation-system-prompt.md` shows the exact assembly order for the generate stage.

**The loop in stage 4:** the content plan (stage 3) returns a JSON list. Use n8n's **"Split Out"** or **"Loop Over Items"** node to run one Claude call per material, each loading that material's channel playbook.

---

## 4b. HOW the brain text actually gets into Claude (the part everyone trips on)

You do **not** copy-paste brain text by hand. In n8n, every node's output is a variable later nodes can read with an **expression** — the `{{ }}` syntax. So the HTTP Request node that fetched a brain file holds its text, and the Claude node *references* it.

Each pipeline stage needs **several** brain files joined into one instruction. So the pattern is: fetch the files → join them in one small **Code node** → hand that to Claude.

### Easiest path — n8n's built-in AI node (recommended, no escaping headaches)
1. **Fetch each brain file** with an HTTP Request node. Set **Response Format: Text**. The file's text ends up at `data` in that node's output.
2. **Assemble** them with a **Code** node:
```javascript
// "Assemble Prompt" — join the brain files this stage needs into one system prompt
const genPrompt = $('Fetch Gen Prompt').first().json.data;
const rules     = $('Fetch Rules').first().json.data;
const audiences = $('Fetch Audiences').first().json.data;

const systemPrompt = [genPrompt, rules, audiences].join('\n\n---\n\n');
return [{ json: { systemPrompt } }];
```
3. Add the **"Basic LLM Chain"** node (or **AI Agent**) with an **Anthropic Chat Model** attached. In its **System Prompt** field, type the expression `{{ $json.systemPrompt }}`. Put the incident input in the user message. **n8n handles all the escaping for you.** ✅

### Alternative — raw HTTP Request to Claude
Same assemble step, but in the HTTP node's JSON body wrap the text in `JSON.stringify()` so its quotes/newlines don't break the JSON:
```
{
  "model": "claude-sonnet-5",
  "max_tokens": 2000,
  "system": {{ JSON.stringify($json.systemPrompt) }},
  "messages": [{ "role": "user", "content": {{ JSON.stringify($json.incidentInput) }} }]
}
```
**Key trick:** `JSON.stringify()` converts the raw brain text into a valid JSON string *including the surrounding quotes* — so do NOT put your own quotes around those expressions. Without this, the request breaks the moment a brain file contains a `"` or a line break (they all do).

> Rule of thumb: **use the built-in Anthropic node** unless you have a reason not to — it removes the escaping problem entirely. The raw HTTP path is only in this guide so §5's exact API shape is documented.

---

## 5. Calling the AIs (exact config)

### Claude (Anthropic) — use an **HTTP Request** node
- **Method:** POST
- **URL:** `https://api.anthropic.com/v1/messages`
- **Headers:**
  - `x-api-key`: `{{your Anthropic key from Credentials}}`
  - `anthropic-version`: `2023-06-01`
  - `content-type`: `application/json`
- **Body (JSON):**
```json
{
  "model": "claude-sonnet-5",
  "max_tokens": 2000,
  "system": "<<paste the assembled brain text for this stage here>>",
  "messages": [
    { "role": "user", "content": "<<the input / previous stage's output here>>" }
  ]
}
```
- **Model choice:** use `claude-sonnet-5` for most stages (fast, cheaper). For the **strategy** stage and the **judge/gate** calls, `claude-opus-4-8` is worth it (better judgment). For cheap deterministic-ish stages, `claude-haiku-4-5-20251001`.
- Claude's answer is in the response at `content[0].text`. If you asked for JSON, parse that text with a **Code** or **Edit Fields** node.
- **Tip:** in every system prompt, end with "Return ONLY valid JSON in this shape: {…}" so n8n can parse it reliably. The brain's scoring/generation files already specify the JSON shapes.

### Perplexity (research) — **HTTP Request** node
- **Method:** POST
- **URL:** `https://api.perplexity.ai/chat/completions`
- **Headers:** `Authorization: Bearer {{your Perplexity key}}`, `content-type: application/json`
- **Body (JSON):**
```json
{
  "model": "sonar-pro",
  "messages": [
    { "role": "user", "content": "<<a research question from research-prompt-perplexity.md>>" }
  ]
}
```
- The answer + its sources come back in the response. Feed each finding into the Gate 1 Claude call for scoring. *(Perplexity model names change — check their docs for the current one; "sonar"/"sonar-pro" as of writing.)*

---

## 6. Building a "gate" (the automatic checkpoints)

A gate = **two small steps**:

**Step A — deterministic check (a Code node, no AI).** Simple pass/fail rules. Example for Gate 2 (draft check):
```javascript
// n8n Code node — runs the hard rules from gate2-draft-score.md
const draft = $json.draft;        // the text Claude wrote
const confirmedFacts = $json.confirmed_facts; // array from the incident form
const investigating = $json.unconfirmed_or_investigating;

const failures = [];

// Media drafts may only use confirmed facts
if (draft.audience === "media") {
  for (const item of investigating) {
    if (draft.body.toLowerCase().includes(item.toLowerCase().slice(0, 20))) {
      failures.push("Media draft references an unconfirmed item: " + item);
    }
  }
}
// Add the other checks from gate2-draft-score.md (spokesperson exists, no 'safe' claim, etc.)

return [{ json: { ...$json, layerA_failures: failures, passedA: failures.length === 0 } }];
```
If `passedA` is false → route back to the generate node (regenerate) using an **IF** node.

**Step B — quality score (a Claude call).** Only runs if Step A passed. Send the draft + the "judge prompt" (copy it straight from the bottom of `scoring/gate2-draft-score.md`) to Claude. It returns a score 0–100. Use an **IF** node: score ≥ threshold → continue; below → regenerate once, then send to a human.

The gate files (`scoring/gate1-…`, `scoring/gate2-…`, and Gate S inside `06-strategy-proposal.md`) each contain the exact rules **and** a ready-to-paste judge prompt. You don't invent any logic — you copy it.

---

## 7. Human approval (don't automate this away)

Use n8n's **"Wait for approval"** / Send-and-Wait (Slack or email) node. Look up who approves each item in `02-approval-matrix.md`:
- Employee/customer notes → the Comms person.
- Anything for **media/press**, or involving health/safety/data → **Legal** must approve (mandatory).
- Route the 4+ items **in parallel** (separate branches), not one after another, so one slow approver doesn't block everything.

Show the approver the draft **plus its gate score** so they can decide fast.

---

## 8. Safety rules to bake in (important)

The whole point of this system is to *not* broadcast wrong or harmful info. Please keep these:
- **Never let a draft skip the gates or the human approval** to "save time."
- **External/press/legal/health content always waits for its human approver.** No auto-publish for those.
- Keep API keys in **Credentials**, never in nodes or in the brain files.
- If Claude ever returns `[TBD …]` in a draft, that means a fact is missing — that draft is **not** ready; surface it to a human, don't publish it.
- Start with outputs going **only to a test channel/your own email** until Arina confirms the quality.

---

## 9. Suggested build order

1. MVP (§3) — prove the loop with a manual trigger and one Claude call.
2. Add the **Webhook/Form trigger** so a real link + description comes in.
3. Add **Stage 0 extract** and **Stage 1 research + Gate 1**.
4. Add **Stage 2 strategy + Gate S**.
5. Add **Stage 3 plan** and **Stage 4 generate + Gate 2** (with the loop).
6. Add **Stage 5 approval** and **Stage 6 distribution** last.

Build and test one stage at a time — each stage's output is just text you can eyeball before wiring the next.

---

## 10. If you get stuck
- **Claude returns text, not JSON:** add "Return ONLY valid JSON, no prose." to the end of the system prompt.
- **JSON won't parse:** put a **Code** node after Claude that does `JSON.parse($json.content[0].text)` inside a try/catch.
- **Which brain file for a stage?** The table in §4, or `crisis-brain/README.md` + `ARCHITECTURE.md`.
- **What a gate should check?** Open that gate's file in `crisis-brain/scoring/` — the checks and the judge prompt are written out.
- **Marketing/crisis questions** ("is this post appropriate?") — you don't answer those; the brain + the gates do. If something feels off, send it to a human approver.

You are wiring pipes. The brain is the water. Keep the pipes simple and let the gates and humans catch anything bad.
