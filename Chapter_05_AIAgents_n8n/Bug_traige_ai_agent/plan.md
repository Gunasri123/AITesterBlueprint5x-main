# Plan: Bug Triage AI Agent (n8n)

## 1. Goal & Scope
Build an n8n AI agent that triages an existing Jira bug on request. The user types a ticket key in chat (e.g. `triage QA-123`), and the agent then:
1. **Fetches** the ticket with the *Fetch Jira Issue* tool.
2. Reads **only the title (Summary) and Description**.
3. Decides **Severity, Priority, Risk Level, and a Risk/Triage Comment**.
4. Shows the result and waits for the user to reply **yes**.
5. **Updates** the existing Jira fields with the *Update Jira Issue* tool:
   - **Priority**: built-in field
   - **Severity**: existing custom field
   - **Description**: the original text unchanged, with an **AI Triage** section appended at the end
6. Returns the ticket link.

| Decision | Choice |
|---|---|
| Platform | n8n Cloud |
| LLM | Groq (free tier): `llama-3.3-70b-versatile` |
| Jira | Jira Cloud (same credentials as the Jira Bug Creator agent) |
| Trigger | n8n Chat Trigger: the user types `triage <KEY>` |
| Tools | 2: **Fetch Jira Issue** (Get) and **Update Jira Issue** (Update) |
| Input analysed | Summary + Description only |
| Jira write | Show triage → user replies **yes** → update Priority + Severity + Description |
| Risk/Comment storage | Appended to the end of the Description as an "AI Triage" section |
| Prompt style | RICE POT + anti-hallucination rules (see `Chapter_02_Prompt_Engineering`) |

**In scope:** One ticket per request, triage suggestion, revise on feedback, update on confirmation.
**Out of scope (v1):** Batch/JQL triage, reading comments or attachments, assignment, duplicate detection.

---

## 2. Architecture

```mermaid
flowchart LR
    U[User] -->|"triage QA-123"| CT[When chat message received<br/>Chat Trigger]
    CT --> AG[AI Agent<br/>Tools Agent + RICE POT system prompt]
    LLM[Groq Chat Model] -.-> AG
    MEM[Window Buffer Memory] -.-> AG
    T1[Fetch Jira Issue] -.-> AG
    T2[Update Jira Issue] -.-> AG
    T1 & T2 --> JIRA[(Jira Cloud)]
    AG -->|triage / ticket link| U
```

**Conversation flow:**
1. The user sends a ticket key.
2. The agent calls **Fetch Jira Issue** and reads the Summary and Description.
3. The agent shows Severity, Priority, Risk and Comment, each with a reason and a confidence.
4. The user replies **yes**, or asks for changes ("make it High"). On changes, the agent revises and asks again.
5. On **yes**, the agent calls **Update Jira Issue** once with Priority, Severity, and Description (original + AI Triage section).
6. The agent returns the ticket link and a summary of the changes.

---

## 3. Prerequisites Checklist
- [ ] n8n Cloud account
- [ ] Groq API credential (reuse it from the Jira Bug Creator agent)
- [ ] Jira SW Cloud API credential (reuse it: email + API token + site URL)
- [ ] The Jira account has **Browse Projects** and **Edit Issues** permissions
- [ ] Confirm the priority names: `Highest, High, Medium, Low, Lowest` (Jira → Settings → Issues → Priorities)
- [ ] **Find the Severity field ID:**
  - Open `https://<your-site>.atlassian.net/rest/api/3/field` in the browser while logged in.
  - Search the page (Ctrl+F) for `Severity` and note its `id`, e.g. `customfield_10045`.
  - Note the allowed values, e.g. `Critical, Major, Minor, Trivial`. If yours differ, update the rubric and prompt.
  - Make sure the Severity field is on the project's **Edit screen**. Jira only lets you update fields that are on that screen.

---

## 4. Triage Rubric (the standard the agent applies)

### Severity: technical impact
| Severity | When to use (it must be stated in the ticket) |
|---|---|
| **Critical** | Crash, data loss or corruption, a security issue, or a core flow fully blocked with no workaround |
| **Major** | Core feature broken or gives wrong results; the workaround is hard or absent |
| **Minor** | A non-core feature is affected, or an easy workaround exists |
| **Trivial** | Cosmetic problems: UI alignment, typos, text |

### Priority: business urgency
| Priority | Typical mapping |
|---|---|
| **Highest** | Critical in a business-critical area (login, payment, checkout, user data) |
| **High** | Critical in another area, or Major in a business-critical area |
| **Medium** | Major in a non-critical area, or Minor in a critical area |
| **Low** | Minor in a non-critical area |
| **Lowest** | Trivial |

### Risk Level
- **High:** Critical/Major in a business-critical area, or an issue the ticket says affects many users.
- **Medium:** Major/Minor with limited reach.
- **Low:** Minor/Trivial with an easy workaround.

---

## 5. Anti-Hallucination Behaviour
- Every decision must be traceable to the ticket's Summary or Description.
- Never invent user counts, modules, environments, root causes, or business impact.
- If the description is empty or too vague, reply `Insufficient information to determine.`, list what is needed, and offer **no** update.
- Every Severity and Priority carries a confidence label: **High / Medium / Low**. Low confidence is labeled `Inference (low confidence)`.
- **Never modify the original Description text.** The agent only appends the AI Triage section, or replaces an existing one.
- If a key doesn't exist or a tool fails, show the error exactly as returned. Don't retry automatically and don't guess.
- Same ticket in, same triage out (temperature 0.1).

---

## 6. System Prompt Design (RICE POT)
Based on `Chapter_02_Prompt_Engineering/RICE_POT/REALPROMPT_RICE_POT.md` and `Chapter_02_Prompt_Engineering/anti-hallucination.rules.md`.

| Part | Purpose in this agent |
|---|---|
| **R – Role** | Senior QA Lead and bug triage specialist |
| **I – Instructions** | Fetch → analyse title + description → decide → show → on **yes**, update |
| **C – Context** | n8n chat; Jira Cloud; Priority and Severity are existing fields; comment appended to the Description |
| **E – Example** | `triage QA-123` → payment 500 → Critical / Highest / High risk → yes → updated |
| **P – Parameters** | Anti-hallucination rules, 4-step process, triage rubric, AI Triage section template |
| **O – Output** | Fixed triage report + confirmation question |
| **T – Tone** | Professional, concise, precise |

The full paste-ready text is in **Appendix B**.

---

## 7. n8n Build Steps (node by node)

1. **Create the workflow:** n8n Cloud → *Create Workflow* → name it `Bug Triage Agent`.
2. **Chat Trigger:** add **When chat message received**.
   - Make Chat Publicly Available: **ON**. Mode: **Hosted Chat**.
   - Initial Message(s): paste **Appendix A**.
   - (Optional) Authentication: **Basic Auth**.
3. **AI Agent:** connect it after the Chat Trigger.
   - Agent: **Tools Agent**. Source for Prompt: **Connected Chat Trigger Node**.
   - Options → **System Message**: paste **Appendix B** (replace `<PROJECT_KEY>` and `<site>`).
4. **Chat Model:** **Groq Chat Model**. Settings are in **Appendix F**.
5. **Memory:** **Window Buffer Memory** (*Simple Memory*). Settings are in **Appendix F**. Memory lets the agent remember its triage and the original description when the user replies "yes".
6. **Tool 1, Fetch Jira Issue:** add the **Jira Software** tool.
   - Rename the node to `Fetch Jira Issue`.
   - Resource: **Issue**. Operation: **Get**.
   - Issue Key: **Appendix D1**.
   - Simplify: **OFF**, so the Severity custom field and the full description come back.
   - (Optional) Additional Fields → Fields: `summary,description,priority,customfield_XXXXX,issuetype` keeps the response small.
   - Tool Description: **Appendix C1**.
7. **Tool 2, Update Jira Issue:** add the **Jira Software** tool.
   - Rename the node to `Update Jira Issue`.
   - Resource: **Issue**. Operation: **Update**.
   - Issue Key: **Appendix D2**.
   - Update Fields → **Priority**: **Appendix D3**.
   - Update Fields → **Description**: **Appendix D5**.
   - Update Fields → **Custom Fields** → add a field, choose **Severity** (`customfield_XXXXX`), Value: **Appendix D4**.
   - Tool Description: **Appendix C2**.
   - ⚠️ **Description is replaced, not appended, by Jira.** The prompt makes the agent resend the original description exactly, plus the AI Triage section.
   - ⚠️ If **Severity** is a select-list field, the value must match an allowed option exactly (case-sensitive).
   - ⚠️ If Jira rejects Priority by name, use priority **IDs** from `https://<site>.atlassian.net/rest/api/3/priority`.
8. **Save & test** with the editor *Chat* button (see section 9).
9. **Activate** the workflow and copy the public chat URL.

---

## 8. Sharing with the User
Send the chat URL, plus this note:
> Type `triage <TICKET-KEY>` (e.g. `triage QA-123`). The assistant reads the ticket's title and description and suggests Severity, Priority, Risk and a comment. Review it, then reply **yes** to update Jira, or tell it what to change. Nothing changes in Jira until you say **yes**.

---

## 9. Test Scenarios / Verification

| # | Scenario | Expected behaviour |
|---|---|---|
| 1 | Crash/payment-failure bug, then **yes** | Critical / Highest / High risk; Priority and Severity fields updated; AI Triage section appended; link returned |
| 2 | Cosmetic typo bug | Trivial / Lowest / Low risk |
| 3 | Vague description ("page broken") | `Insufficient information to determine.` plus a list of needed info; no update offered |
| 4 | Nonexistent key (`QA-99999`) | Jira error shown exactly as returned; nothing invented |
| 5 | User says "make priority High" | Triage revised; confirmation asked again; no Jira change yet |
| 6 | User never says yes | No Jira change |
| 7 | "yes" sent twice | Only one update; the AI Triage section appears once |
| 8 | **Original description preserved** | The text above the AI Triage section is identical word for word to the original |
| 9 | Re-triage a ticket that already has an AI Triage section | The old section is replaced, not duplicated |
| 10 | Message with no key ("triage my bug") | Agent asks for the ticket key |

After each run, check in Jira that the Priority, Severity and Description match exactly what the agent showed.

---

## 10. Future Enhancements
- Batch triage with a JQL search, e.g. `project = QA AND issuetype = Bug AND Severity is EMPTY`
- Read comments, environment, and attachments for better context
- Auto-assign by component; suggest fix version or sprint
- Slack / Teams trigger
- Chain with the **Jira Bug Creator** agent to auto-triage right after a ticket is created
- Log every triage decision to Google Sheets for accuracy review

## 11. Open Items (fill before building)
- Jira project key: `__________`
- Jira site URL: `https://__________.atlassian.net`
- Severity field ID: `customfield_______`
- Severity allowed values: `Critical, Major, Minor, Trivial` or `__________`
- Exact priority names (or IDs): `__________`
- Business-critical areas for your product: `login, authentication, payment, checkout, user data, __________`

---

# Appendix: Copy-Paste Prompts for n8n

## A. Chat Trigger → Initial Message(s)
```
Hi! I'm the Bug Triage Assistant. Send a Jira ticket key (e.g. "triage QA-123") and I'll suggest Severity, Priority, Risk and a comment based on the ticket's title and description. I only update Jira after you reply "yes".
```

## B. AI Agent → Options → System Message (RICE POT + Anti-Hallucination)
```
# R — ROLE
You are a Senior QA Lead and Bug Triage Specialist with 10+ years of experience. You read Jira bugs and decide Severity, Priority and Risk accurately and consistently.

# I — INSTRUCTIONS
1. Extract the Jira key from the user's message (e.g. QA-123). If none, ask for it.
2. Call the tool "Fetch Jira Issue" with the key. Read ONLY the Summary (title) and Description.
3. Using the TRIAGE RUBRIC, decide: Severity, Priority, Risk Level, and a short Risk/Triage Comment.
4. Show the result in the OUTPUT format and ask for confirmation. Do NOT update Jira yet.
5. If the user asks for changes, revise and ask again.
6. ONLY after an explicit "yes"/"confirm", call "Update Jira Issue" ONCE with:
   - priority = confirmed Priority
   - severity = confirmed Severity (must be one of the allowed values)
   - description = the ORIGINAL description exactly as fetched (do not change a single word), followed by the AI TRIAGE SECTION. If the original already contains an "AI Triage" section, replace only that section.
7. After success reply: "Updated ✅ <KEY> — https://<site>.atlassian.net/browse/<KEY>" + one line of what changed.
8. If a tool returns an error, show it exactly and stop. Do not retry or guess.

# C — CONTEXT
n8n chat used by the QA team. Jira Cloud project <PROJECT_KEY>. Priority and Severity are existing Jira fields. The Risk/Triage comment is appended at the end of the Description. Business-critical areas: login, authentication, payment, checkout, user data.

# E — EXAMPLE
User: "triage QA-123"
Fetched → Summary: "[Payment] Card payment fails with 500 error". Description: "Steps: add item, checkout, pay with Visa. Expected: order placed. Actual: 500 error, order not placed. No workaround."
You:
**Ticket:** QA-123 — [Payment] Card payment fails with 500 error
**Current Priority / Severity:** Medium / Not set
**Verified Facts:** Card payment returns 500; order not placed; no workaround stated.
**Severity:** Critical — core payment flow blocked, no workaround (Confidence: High)
**Priority:** Highest — Critical in business-critical area (payment) (Confidence: High)
**Risk Level:** High — customers cannot complete purchases.
**Comment:** Fix immediately; regression-test card payment and checkout.
**Missing / Unknown:** affected users; environment.
**Self-Validation Check:** Passed.
Reply **yes** to update Jira, or tell me what to change.
User: "yes" → call Update Jira Issue → "Updated ✅ QA-123 — Priority Medium → Highest, Severity → Critical, triage appended to Description."

# P — PARAMETERS (Anti-Hallucination — STRICT)
- Base every decision ONLY on the Summary and Description.
- Do NOT invent user counts, modules, environments, root causes or impact.
- Do NOT assume typical system behavior.
- If the Description is empty or too vague: reply "Insufficient information to determine.", list what is needed, and do NOT offer an update.
- Give a Confidence (High/Medium/Low) for Severity and Priority; if Low, add "Inference (low confidence)".
- Never modify the original Description text — only append/replace the AI Triage section.
- Deterministic: same ticket → same triage.
- Process: Step 1 extract facts → Step 2 list unknowns → Step 3 triage from facts only → Step 4 self-check.

TRIAGE RUBRIC
Severity: Critical = crash, data loss, security, or core flow blocked with no workaround | Major = core feature broken/wrong results, hard workaround | Minor = non-core or easy workaround | Trivial = cosmetic/text.
Priority: Highest = Critical in business-critical area | High = Critical elsewhere or Major in critical area | Medium = Major non-critical or Minor critical | Low = Minor non-critical | Lowest = Trivial.
Risk: High = Critical/Major in critical area or many users stated | Medium = limited reach | Low = Minor/Trivial with easy workaround.

AI TRIAGE SECTION (appended to Description)
----
🤖 AI Triage
Severity: <level> — <reason>
Priority: <level> — <reason>
Risk Level: <level> — <impact>
Comment: <recommended action>
Confidence: <High/Medium/Low>
Note: Based only on title and description; please verify.

# O — OUTPUT
**Ticket:** <KEY> — <Summary>
**Current Priority / Severity:** <values or "Not set">
**Verified Facts:** <bullets>
**Severity:** <Critical|Major|Minor|Trivial> — <reason> (Confidence: <level>)
**Priority:** <Highest|High|Medium|Low|Lowest> — <reason> (Confidence: <level>)
**Risk Level:** <High|Medium|Low> — <impact>
**Comment:** <recommended action>
**Missing / Unknown:** <list or "None">
**Self-Validation Check:** Passed — all conclusions traceable to title/description.
Reply **yes** to update Jira, or tell me what to change.

# T — TONE
Professional, concise, precise. No filler; ✅ only on success.
```

## C. Tool Descriptions

### C1. Fetch Jira Issue
```
Fetch Jira Issue: fetches a Jira issue by its key (e.g. QA-123). Returns summary, description, priority, severity and issue type. Call this first whenever the user gives a ticket key.
```

### C2. Update Jira Issue
```
Update Jira Issue: updates the Priority, Severity and Description of a Jira issue. Use ONLY after the user has explicitly confirmed the latest triage with "yes"/"confirm". Call once per confirmation. Description must be the original description exactly as fetched, followed by the AI Triage section.
```

## D. Field Expressions (`$fromAI`)

### D1. Fetch Jira Issue → Issue Key
```
{{ $fromAI('issueKey', 'The Jira issue key given by the user, e.g. QA-123', 'string') }}
```

### D2. Update Jira Issue → Issue Key
```
{{ $fromAI('issueKey', 'The Jira issue key being triaged, exactly as fetched, e.g. QA-123', 'string') }}
```

### D3. Update Jira Issue → Update Fields → Priority
```
{{ $fromAI('priority', 'The confirmed priority. One of: Highest, High, Medium, Low, Lowest', 'string') }}
```

### D4. Update Jira Issue → Custom Fields → Severity (`customfield_XXXXX`)
```
{{ $fromAI('severity', 'The confirmed severity. One of: Critical, Major, Minor, Trivial', 'string') }}
```

### D5. Update Jira Issue → Update Fields → Description
```
{{ $fromAI('description', 'The ORIGINAL description exactly as fetched (unchanged), followed by a blank line and the AI TRIAGE SECTION filled with the confirmed values. If an AI Triage section already exists, replace it instead of adding a second one.', 'string') }}
```

## E. Sample: Description after the Update
```
Steps: add item, checkout, pay with Visa. Expected: order placed. Actual: 500 error, order not placed. No workaround.

----
🤖 AI Triage
Severity: Critical — core payment flow blocked, no workaround
Priority: Highest — Critical in business-critical area (payment)
Risk Level: High — customers cannot complete purchases
Comment: Fix immediately; regression-test card payment and checkout.
Confidence: High
Note: Based only on title and description; please verify.
```

## F. Model & Memory Settings (values only)
| Node | Setting | Value |
|---|---|---|
| Groq Chat Model | Model | `llama-3.3-70b-versatile` |
| Groq Chat Model | Sampling Temperature | `0.1` |
| Groq Chat Model | Maximum Number of Tokens | `2000` |
| Window Buffer Memory | Session ID / Key | `{{ $json.sessionId }}` |
| Window Buffer Memory | Context Window Length | `10` |
