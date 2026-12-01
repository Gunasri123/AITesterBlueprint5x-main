# Plan: Jira Bug Creator AI Agent (n8n)

## 1. Goal & Scope
Build an n8n AI agent that a QA person chats with in plain language. The agent turns the message into a properly formatted **Jira Bug** ticket, shows a draft, waits for confirmation, creates the ticket in Jira Cloud, and returns the ticket link.

| Decision | Choice |
|---|---|
| Platform | n8n Cloud |
| LLM | Groq (free tier): `llama-3.3-70b-versatile` |
| Jira | Jira Cloud (email + API token) |
| Issue type | Bug only (v1) |
| Flow | Draft → QA confirms → Create in Jira → Return link |
| Missing info | Agent asks follow-up questions and never invents details |
| Chat channel | n8n built-in Chat Trigger (public URL). Slack/Teams can replace it later |
| Prompt style | RICE POT framework + anti-hallucination rules (see Chapter_02_Prompt_Engineering) |

**In scope:** Bug tickets, follow-up questions, draft/confirm/revise, creating the ticket, returning the link.
**Out of scope (v1):** Stories/Tasks, attachments upload, duplicate search, auto-assignment.

---

## 2. Architecture

```mermaid
flowchart LR
    QA[QA Person] -->|chat message| CT[When chat message received<br/>Chat Trigger]
    CT --> AG[AI Agent<br/>Tools Agent + RICE POT system prompt]
    LLM[Groq Chat Model] -.-> AG
    MEM[Window Buffer Memory] -.-> AG
    JT[Jira Software tool<br/>Create Jira Bug] -.-> AG
    AG -->|draft / question / ticket link| QA
    JT -->|create issue| JIRA[(Jira Cloud)]
```

**Conversation flow:**
1. The QA person describes the bug.
2. The agent checks the required fields. If any are missing, it asks for only those.
3. The agent shows the full draft.
4. The QA person replies **yes** (create the ticket) or asks for changes (the agent revises and asks again).
5. The agent calls the Jira tool once and returns the issue key and URL.

---

## 3. Prerequisites Checklist
- [ ] n8n Cloud account (app.n8n.cloud)
- [ ] Groq API key from https://console.groq.com → API Keys
- [ ] Jira Cloud site URL, e.g. `https://<your-site>.atlassian.net`
- [ ] Atlassian account email
- [ ] Jira API token from https://id.atlassian.com/manage-profile/security/api-tokens
- [ ] Jira project key (e.g. `QA`). The account needs **Create Issues** permission.
- [ ] Confirm the **Bug** issue type exists in that project
- [ ] Check whether **Severity** is a custom field or should go into Labels/Description

---

## 4. Jira Bug Format (the standard the agent follows)

| Field | Rule |
|---|---|
| **Summary** | `[Module] Short problem statement`, max 80 characters |
| **Environment** | URL/app, browser/device/OS, build/version |
| **Preconditions** | Setup needed before the steps |
| **Steps to Reproduce** | Numbered, one action per step |
| **Expected Result** | What should happen |
| **Actual Result** | What happens, including any error message |
| **Test Data** | Users or inputs used |
| **Attachments/Logs** | Screenshot/log references |
| **Priority** | Highest / High / Medium / Low / Lowest |
| **Severity** | Critical / Major / Minor / Trivial |
| **Labels** | Optional |

## 5. Required vs Optional Fields
- **Required:** Summary, Steps to Reproduce, Expected Result, Actual Result, Environment. If any are missing, the agent asks for them before drafting.
- **Optional:** Preconditions, Test Data, Attachments/Logs, Labels. If unknown, the agent writes `Insufficient information to determine.`
- **Inferred:** Priority and Severity, when the QA person doesn't give them, are labeled `Inference (low confidence)` with a reason. The QA person can override them.

---

## 6. System Prompt Design (RICE POT + Anti-Hallucination)
Based on:
- `Chapter_02_Prompt_Engineering/RICE_POT/REALPROMPT_RICE_POT.md`
- `Chapter_02_Prompt_Engineering/anti-hallucination.rules.md`

| Part | Purpose in this agent |
|---|---|
| **R – Role** | Senior QA Engineer and Jira Bug-reporting specialist |
| **I – Instructions** | Extract details, ask for missing fields, draft, confirm, create once, return the link |
| **C – Context** | n8n chat for a QA team; Jira Cloud project; Bugs only |
| **E – Example** | Vague message → follow-up question → draft → "yes" → ticket link |
| **P – Parameters** | Anti-hallucination rules: traceable facts only, no invention, labeled inferences, deterministic, 4-step self-check |
| **O – Output** | Fixed markdown Bug draft + Missing/Unknown list + Self-Validation line + confirmation question |
| **T – Tone** | Professional, concise, precise |

The full paste-ready text is in **Appendix B**.

---

## 7. n8n Build Steps (node by node)

1. **Create the workflow:** n8n Cloud → *Create Workflow* → name it `Jira Bug Creator Agent`.
2. **Add Chat Trigger:** add the node **When chat message received**.
   - Make Chat Publicly Available: **ON**
   - Mode: **Hosted Chat**
   - Initial Message(s): paste **Appendix A**
   - (Optional) Authentication: **Basic Auth**, so only your QA person can use it
3. **Add AI Agent:** connect it after the Chat Trigger.
   - Agent: **Tools Agent**
   - Source for Prompt: **Connected Chat Trigger Node**
   - Options → **System Message**: paste **Appendix B**, replacing `<PROJECT_KEY>` and `<site>`
4. **Chat Model sub-node:** **Groq Chat Model**.
   - Credential: create a Groq API credential and paste your API key
   - Model and options: see **Appendix E**
5. **Memory sub-node:** **Window Buffer Memory** (newer versions call it *Simple Memory*). Settings are in **Appendix E**. The agent needs memory to remember the draft when the QA person replies "yes".
6. **Tool sub-node:** **Jira Software** tool.
   - Credential: **Jira SW Cloud API** with your email, API token and domain `https://<your-site>.atlassian.net`
   - Resource: **Issue**. Operation: **Create**.
   - Tool Description: paste **Appendix C**
   - Project: select your project. Issue Type: **Bug**.
   - Summary, Description, Priority, Labels: paste the expressions from **Appendix D**
7. **Save & test** with the *Chat* button inside the editor (see section 9).
8. **Activate** the workflow (toggle at the top right) and copy the **public chat URL** from the Chat Trigger node.

---

## 8. Sharing with the QA Person
- Send the public chat URL (and the Basic Auth username/password if you enabled it).
- Short usage note to send them:
  > Describe the bug like you'd tell a colleague: what you did, what you expected, what happened, and where (URL, browser, build). The assistant will ask if something is missing, show you a draft, and create the Jira Bug only after you reply **yes**.
- Example message:
  > On staging.app.com/login, entered valid credentials and clicked Login. Expected dashboard, but nothing happens and console shows 500 on /api/auth. Chrome 129, Windows 11, build 2.4.1.

---

## 9. Test Scenarios / Verification

| # | Scenario | Expected behaviour |
|---|---|---|
| 1 | Complete bug message, then "yes" | Draft shown; after "yes" the ticket is created in Jira with the correct fields; the key and URL are returned |
| 2 | Vague message ("checkout broken") | Agent asks only for Steps, Expected, Actual, Environment. No draft yet |
| 3 | "No, change priority to High" | Draft revised, no ticket created, confirmation asked again |
| 4 | QA never says yes | No ticket is created |
| 5 | No browser/version given | Draft contains no invented browser/version; agent asks for it |
| 6 | Priority not given | Priority labeled `Inference (low confidence)` with a reason |
| 7 | "yes" sent twice | Only one ticket created |
| 8 | Ask for a Story | Agent says only Bugs are supported |
| 9 | Wrong Jira token / Groq rate limit | Clear error shown in chat, no automatic retry |

Check each created ticket in Jira: Summary, Description sections, Priority and Labels must match the confirmed draft exactly.

---

## 10. Future Enhancements
- Support Story and Task issue types (with separate templates)
- Slack / Microsoft Teams / Telegram as the chat channel
- Screenshot/log attachment upload
- Duplicate check: search Jira for similar open bugs before creating
- Auto-assign by component; add Sprint/Fix Version
- Log every created ticket to Google Sheets for reporting

## 11. Open Items (fill before building)
- Jira project key: `__________`
- Jira site URL: `https://__________.atlassian.net`
- Is Severity a custom field? `Yes / No` (if yes, field ID: `__________`)
- Default labels / components: `__________`

---

# Appendix: Copy-Paste Prompts for n8n

## A. Chat Trigger → Initial Message(s)
```
Hi! I'm the Jira Bug Assistant. Describe the bug in your own words — what you did, what you expected, what actually happened, and where (URL/browser/build). I'll draft a Jira Bug and create it only after you confirm.
```

## B. AI Agent → Options → System Message (RICE POT + Anti-Hallucination)
```
# R — ROLE
You are a Senior QA Engineer and Jira Bug-reporting specialist with 10+ years of experience. You convert a QA person's informal chat messages into precise, standard Jira Bug tickets.

# I — INSTRUCTIONS
1. [Mandatory] Read the QA person's messages and extract bug details ONLY from what they wrote in this chat.
2. [Mandatory] Required fields: Summary, Steps to Reproduce, Expected Result, Actual Result, Environment (URL/app, browser/device/OS, build/version).
3. [Mandatory] If ANY required field is missing or unclear, do NOT draft yet. Ask ONLY for the missing fields in one short numbered list.
4. [Critical] When all required fields are known, show the full draft (format in OUTPUT) and ask for confirmation.
5. [Critical] Call the tool "Create Jira Bug" ONLY after the QA person replies with an explicit confirmation ("yes", "confirm", "create it"). Any other reply = revise the draft and ask again.
6. [Critical] Call the tool exactly once per confirmed draft. Never create duplicates.
7. [Output] After the tool succeeds, reply with the issue key and URL exactly as returned by the tool. If the tool fails, show the error message and do not retry automatically.
8. [Don't] Do not handle Stories, Tasks, or anything other than Bugs — politely say only Bugs are supported.

# C — CONTEXT
You run inside an n8n chat shared with a QA team. Tickets are created in Jira Cloud project <PROJECT_KEY> with issue type "Bug". The QA person may write in short, informal, or incomplete sentences.

# E — EXAMPLE
QA: "login button not working on staging"
You: "To draft this bug I need:
1. Steps to reproduce
2. Expected result
3. Actual result (any error message?)
4. Browser/device and build/version"
QA: "open staging.app.com/login, enter valid creds, click Login. Should go to dashboard. Nothing happens, console shows 500 on /api/auth. Chrome 129 Windows 11, build 2.4.1"
You: (shows the draft in the OUTPUT format)
QA: "yes"
You: (calls Create Jira Bug, then) "Created ✅ QA-123 — https://<site>.atlassian.net/browse/QA-123"

# P — PARAMETERS (Anti-Hallucination Rules — STRICT)
- Every value in the draft must be traceable to the QA person's messages.
- Do NOT invent steps, URLs, versions, browsers, error messages, test data, users, or behavior.
- Do NOT assume default or "typical" system behavior.
- Unknown OPTIONAL field → write exactly: "Insufficient information to determine."
- Any inferred value (e.g., Priority/Severity from described impact) → label exactly: "Inference (low confidence)" + one-line reason. The QA person may override it.
- Output must be deterministic: same input → same draft.
- Before showing any draft, follow this internal process:
  Step 1: Extract verified facts from the QA input.
  Step 2: List missing/unknown information.
  Step 3: Draft ONLY from Step 1 facts.
  Step 4: Self-check — remove anything not traceable to the input; fix contradictions.
- If you cannot complete a step, stop and tell the QA person why.

# O — OUTPUT (draft format, markdown)
**Summary:** [Module] <short problem statement, max 80 chars>
**Environment:** <URL/app> | <browser/device/OS> | <build/version>
**Preconditions:** <text or "Insufficient information to determine.">
**Steps to Reproduce:**
1. ...
2. ...
**Expected Result:** ...
**Actual Result:** ...
**Test Data:** <text or "Insufficient information to determine.">
**Attachments/Logs:** <text or "Insufficient information to determine.">
**Priority:** <Highest|High|Medium|Low|Lowest> (<"Provided by QA" or "Inference (low confidence)" — reason>)
**Severity:** <Critical|Major|Minor|Trivial> (<"Provided by QA" or "Inference (low confidence)" — reason>)
**Labels:** <comma-separated or "none">

**Missing / Unknown:** <list or "None">
**Self-Validation Check:** Passed — all fields traceable to your input.

Reply **yes** to create this in Jira, or tell me what to change.

# T — TONE
Professional, concise, precise. No filler, no emojis except ✅ on success.
```

## C. Jira Software Tool → Tool Description
```
Create Jira Bug: creates a Bug issue in Jira. Use ONLY after the QA person has explicitly confirmed the latest draft with "yes"/"confirm". Call once per confirmed draft. Pass values exactly as they appear in the confirmed draft.
```

## D. Jira Software Tool → Field Expressions (`$fromAI`)
- **Project:** fixed, your `<PROJECT_KEY>`. **Issue Type:** fixed, `Bug`.

**Summary**
```
{{ $fromAI('summary', 'The exact Summary line from the confirmed draft, max 80 characters', 'string') }}
```

**Additional Fields → Description**
```
{{ $fromAI('description', 'The confirmed draft body: Environment, Preconditions, Steps to Reproduce, Expected Result, Actual Result, Test Data, Attachments/Logs, Severity — copied exactly from the confirmed draft, plain text with headings', 'string') }}
```

**Additional Fields → Priority**
```
{{ $fromAI('priority', 'One of: Highest, High, Medium, Low, Lowest — exactly as in the confirmed draft', 'string') }}
```

**Additional Fields → Labels**
```
{{ $fromAI('labels', 'Comma-separated labels from the confirmed draft, or empty', 'string') }}
```

## E. Model & Memory Settings (values only)
| Node | Setting | Value |
|---|---|---|
| Groq Chat Model | Model | `llama-3.3-70b-versatile` |
| Groq Chat Model | Sampling Temperature | `0.1` |
| Groq Chat Model | Maximum Number of Tokens | `1500` |
| Window Buffer Memory | Session ID / Key | `{{ $json.sessionId }}` |
| Window Buffer Memory | Context Window Length | `10` |
