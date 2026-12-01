# RCA Agent (n8n): Simple Plan

## 1. What it does
The user types `rca QA-101` in chat. The workflow then:
1. **Extracts the Jira key** (Edit Fields node)
2. **Reads the Jira bug** (Jira node, a normal node, not an AI tool)
3. **The AI Agent checks Sentry** (Sentry.io tools): the error, file, line, and first-seen time
4. **The AI Agent checks GitHub commits** (HTTP Request tools): which commit changed that file before the error started, and what it changed
5. The agent writes the RCA, naming the **suspect commit**
6. **Asks for human approval** in the chat: "Reply yes to post this to Jira"
7. **Adds the RCA as a Jira comment**, only if the user replied **yes**

```
Chat ─► Edit Fields ─► Get Jira Issue ─► AI Agent (+ Sentry tools + GitHub tools) ─► Ask Approval ─► IF yes ─► Jira Comment ─► "Updated ✅"
                                                                                                   └─ no ──► "Cancelled"
```

---

## 2. Before you start (checklist)
| # | Item | Where to get it |
|---|---|---|
| 1 | **Groq API key** | console.groq.com → API Keys |
| 2 | **Jira** site URL, email, API token, project key | id.atlassian.com → Security → API tokens |
| 3 | **Sentry** (EU org) org slug, project slug, **Personal Token** with `project:read`, `event:read`, `org:read` | de.sentry.io → User Settings → Personal Tokens |
| 4 | **GitHub** repo + fine-grained token (read-only **Contents** + **Metadata**) | github.com → Settings → Developer settings → Fine-grained tokens |
| 5 | **A bug in Jira**, e.g. QA-101 "Cart total returns 500 when no coupon is applied" | Jira |
| 6 | **At least one error in Sentry**, sent with `release` = the commit SHA | Run your buggy script once with the Sentry SDK |

### No repo yet? Create a demo one (about 10 minutes)
1. On GitHub, create a public repo, e.g. `shopcart-rca-demo`. Clone it.
2. Make these commits, each message starting with a Jira key:
   ```bash
   # Commit 1: working cart total
   mkdir src && cat > src/cart.js <<'EOF'
   function calculateTotal(items) {
     return items.reduce((sum, i) => sum + i.price * i.qty, 0);
   }
   module.exports = { calculateTotal };
   EOF
   git add . && git commit -m "QA-95: add cart total calculation"

   # Commit 2: THE BUG, coupon.code is read without checking that a coupon exists
   cat > src/cart.js <<'EOF'
   function calculateTotal(items, coupon) {
     const subtotal = items.reduce((sum, i) => sum + i.price * i.qty, 0);
     const code = coupon.code.toUpperCase();
     const discount = code === 'SAVE10' ? 0.1 : 0;
     return subtotal * (1 - discount);
   }
   module.exports = { calculateTotal };
   EOF
   git add . && git commit -m "QA-100: add coupon support to cart total"

   # Commit 3: unrelated noise
   echo "# ShopCart RCA demo" > README.md
   git add . && git commit -m "QA-102: update README"
   git push origin main
   ```
3. Send the error to Sentry once. Create `trigger.js`:
   ```js
   const Sentry = require('@sentry/node');
   const { execSync } = require('child_process');
   Sentry.init({
     dsn: '<your-sentry-dsn>',
     release: execSync('git rev-parse HEAD').toString().trim(),
     environment: 'demo',
   });
   const { calculateTotal } = require('./src/cart');
   try {
     calculateTotal([{ price: 10, qty: 2 }]); // no coupon → TypeError
   } catch (e) {
     Sentry.captureException(e);
   }
   Sentry.flush(3000);
   ```
   Then run `npm install @sentry/node` and `node trigger.js`. The error appears in Sentry, pointing at `src/cart.js`, line 3.
4. Create the Jira bug **QA-101**: "[Checkout] Cart total returns 500 when no coupon is applied".

---

## 3. n8n Workflow: step by step

### Final workflow on the canvas
```
[When chat message received]
        │
        ▼
[Edit Fields]  ── jiraKey
        │
        ▼
[Get Jira Issue]  (Jira Software node)
        │
        ▼
[AI Agent] ◄── Chat Model: Groq Chat Model
        │  ◄── Tool: Find Sentry Error   (Sentry.io → Issue → Get Many)
        │  ◄── Tool: Get Sentry Details  (Sentry.io → Event → Get Many)
        │  ◄── Tool: Search Commits by Key   (HTTP Request → GitHub)
        │  ◄── Tool: Get Commits for File    (HTTP Request → GitHub)
        │  ◄── Tool: Get Commit Changes      (HTTP Request → GitHub)
        ▼
[Ask Approval]  (Respond to Chat, wait for reply)
        │
        ▼
[IF: reply = yes]
   ├─ true ─► [Add RCA Comment] (Jira) ─► [Respond to Chat: "Updated ✅"]
   └─ false ► [Respond to Chat: "Cancelled — nothing posted"]
```

### Step 1: Credentials (left menu → Credentials → Add credential)
| Credential type | Name it | Values |
|---|---|---|
| Groq | `Groq` | API key |
| Jira SW Cloud API | `Jira` | Email, API token, Domain `https://<site>.atlassian.net` |
| **Sentry.io Server** API | `Sentry` | Token: `<personal-token>`, URL: `https://de.sentry.io` (EU org, no trailing `/`) |
| Header Auth | `GitHub` | Name: `Authorization`, Value: `Bearer <github-token>` |

### Step 2: Chat Trigger
1. **+** → **When chat message received**.
2. **Make Chat Publicly Available:** ON. **Mode:** Hosted Chat.
3. **Initial Message:** paste **Prompt A** (section 4).
4. **Options → Response Mode:** **Using Response Nodes**. This is required for the approval step, which waits for the user's reply in the same chat.

### Step 3: Edit Fields (get the Jira key)
1. **+** → **Edit Fields (Set)** → rename it to `Edit Fields`.
2. **Mode:** Manual Mapping → **Add Field**:
   - Name: `jiraKey`, Type: String
   - Value (Expression):
     ```
     {{ $json.chatInput.toUpperCase().match(/[A-Z][A-Z0-9]+-\d+/)?.[0] }}
     ```
3. Test: typing `rca qa-101` should give `jiraKey = QA-101`.

### Step 4: Get Jira Issue (normal node)
1. **+** → **Jira Software** → **Get an issue** → rename it to `Get Jira Issue`.
2. **Credential:** `Jira`.
3. **Issue Key** (Expression): `{{ $json.jiraKey }}`
4. **Simplify:** ON.
5. Execute it once and look at the output: you should see `fields.summary`, `fields.description` and `fields.created`.

### Step 5: AI Agent
1. **+** → **AI Agent**.
2. **Source for Prompt (User Message):** **Define below**.
3. **Prompt (User Message)** (Expression): paste **Prompt C** (section 4). It passes the Jira data to the agent.
4. **Options → System Message:** paste **Prompt B** (section 4).
5. **Chat Model:** **Groq Chat Model** → credential `Groq`, model `llama-3.3-70b-versatile`, Temperature `0.1`, Max Tokens `2500`.
6. **Memory:** not needed. Jira is fetched before the agent, and the approval happens after it.

### Step 6: Tool, Find Sentry Error
1. On the AI Agent, **Tool +** → **Sentry.io** → **Issue → Get Many** → rename it to `Find Sentry Error`.
2. **Credential:** `Sentry`. **Organization:** your org. **Project:** your project (or type the slug in Expression mode).
3. **Limit:** `5`.
4. **Additional Fields → Query** → ✨ let the model define it. **Stats Period** = `14d`.
5. **Tool Description:** Set Manually:
   ```
   Searches Sentry errors using keywords from the Jira bug title. Returns issue id, title, culprit (file/function), first seen, last seen, count.
   ```

### Step 7: Tool, Get Sentry Details
1. **Tool +** → **Sentry.io** → **Event → Get Many** → rename it to `Get Sentry Details`.
2. **Credential:** `Sentry`. **Organization** and **Project** as in Step 6.
3. **Full:** ON. **Limit:** `5`.
4. **Tool Description:** Set Manually:
   ```
   Gets recent Sentry events with full details: error message, stack trace (file, line, function), release, environment, time. Use the event whose groupID matches the issue id from Find Sentry Error.
   ```

### Step 7A: Tool, Search Commits by Key (GitHub)
1. **Tool +** → **HTTP Request Tool** → rename it to `Search Commits by Key`.
2. **Method:** GET. **URL:** `https://api.github.com/search/commits`
3. **Authentication:** Generic Credential Type → Header Auth → `GitHub`.
4. **Send Query Parameters:** ON. Name `q`, Value (Expression):
   ```
   {{ $fromAI('jiraKey', 'Jira key to search in commit messages, e.g. QA-101', 'string') }} repo:<owner>/<repo>
   ```
5. **Send Headers:** ON. `Accept` = `application/vnd.github+json`.
6. **Optimize Response:** ON → Include Fields: Selected → `items`.
7. **Tool Description:**
   ```
   Finds GitHub commits whose message mentions a Jira key. Returns sha, commit message, author, date. Try this first with the bug key.
   ```

### Step 7B: Tool, Get Commits for File (GitHub)
1. **Tool +** → **HTTP Request Tool** → rename it to `Get Commits for File`.
2. **Method:** GET. **URL:** `https://api.github.com/repos/<owner>/<repo>/commits`
3. **Authentication:** Header Auth → `GitHub`. **Header:** `Accept` = `application/vnd.github+json`.
4. **Query Parameters:**
   - `sha` = `main`
   - `per_page` = `5`
   - `path` (Expression):
     ```
     {{ $fromAI('filePath', 'Repo file path from the Sentry stack trace, e.g. src/cart.js', 'string') }}
     ```
   - `until` (Expression):
     ```
     {{ $fromAI('until', 'ISO date-time when the error was first seen in Sentry, e.g. 2026-11-19T10:00:00Z', 'string') }}
     ```
5. **Optimize Response:** ON → Include Fields: Selected → `sha,commit.message,commit.author`.
6. **Tool Description:**
   ```
   Lists the latest commits on main that changed a given file, before a given date. Use the failing file from the Sentry stack trace and the Sentry first-seen time.
   ```

### Step 7C: Tool, Get Commit Changes (GitHub)
1. **Tool +** → **HTTP Request Tool** → rename it to `Get Commit Changes`.
2. **Method:** GET. **URL** (Expression):
   ```
   https://api.github.com/repos/<owner>/<repo>/commits/{{ $fromAI('sha', 'Commit SHA to inspect', 'string') }}
   ```
3. **Authentication:** Header Auth → `GitHub`. **Header:** `Accept` = `application/vnd.github+json`.
4. **Optimize Response:** ON → Include Fields: Selected → `sha,commit.message,commit.author,files`. The `files` field holds each changed file's name and patch (the diff).
5. **Tool Description:**
   ```
   Shows what one commit changed: files and code diff (patch). Use only on the 1–2 most likely suspect commits.
   ```

> Replace `<owner>/<repo>` with your repo in all three tools, e.g. `rangu/shopcart-rca-demo`.

### Step 8: Ask Approval (human-in-the-loop)
1. After the AI Agent: **+** → **Respond to Chat** → rename it to `Ask Approval`.
2. **Message** (Expression):
   ```
   {{ $json.output }}

   ---
   Reply **yes** to post this RCA to Jira {{ $('Edit Fields').item.json.jiraKey }}, or **no** to cancel.
   ```
3. **Wait for User Reply:** ON.
4. Execute it once and check which field the user's reply arrives in (usually `chatInput`).

### Step 9: IF (approved?)
1. **+** → **If** → rename it to `Approved?`.
2. Condition (String → **is equal to**):
   - Value 1 (Expression): `{{ $json.chatInput.trim().toLowerCase() }}`
   - Value 2: `yes`

### Step 10: True branch, Add RCA Comment
1. **true** → **Jira Software** → **Issue Comment → Add** → rename it to `Add RCA Comment`.
2. **Issue Key** (Expression): `{{ $('Edit Fields').item.json.jiraKey }}`
3. **Comment** (Expression): `{{ $('AI Agent').item.json.output }}`
4. Then **+** → **Respond to Chat**, with Message:
   ```
   Updated ✅ {{ $('Edit Fields').item.json.jiraKey }} — https://<site>.atlassian.net/browse/{{ $('Edit Fields').item.json.jiraKey }}
   ```

### Step 11: False branch, Cancelled
**false** → **Respond to Chat**, with Message: `Cancelled — nothing was posted to Jira.`

### Step 12: Test, then go live
1. **Save** → **Open chat** → type `rca QA-101`.
2. Check the RCA → type `yes` → check the comment in Jira.
3. Run it again and type `no`. Nothing should be posted.
4. Turn on **Active** → copy the Chat URL from the Chat Trigger → share it.

### Troubleshooting
| Problem | Fix |
|---|---|
| Sentry Project dropdown is empty | EU org: the credential URL must be `https://de.sentry.io`. Use a Personal Token with `project:read`, `event:read`, `org:read`. Or type the project slug in Expression mode. |
| `jiraKey` is empty | The message has no key like `QA-101`. Type `rca QA-101`. |
| Description shows `[object Object]` | In Prompt C use `{{ JSON.stringify($json.fields.description) }}`. |
| Approval node doesn't wait | The Chat Trigger's **Response Mode** must be **Using Response Nodes**. |
| Groq rate-limit error | Keep the Sentry **Limit** at `5` and GitHub `per_page` at `5`; keep **Optimize Response** ON so large diffs aren't sent to the model. |
| GitHub 401 / 404 | Check the token has access to this repo (Contents: read), and that `<owner>/<repo>` is spelled correctly. |
| Search Commits returns 0 | Normal when no commit mentions the bug key. The agent then uses Get Commits for File. |
| Get Commits for File returns `[]` | The file path from Sentry must match the repo path (e.g. `src/cart.js`, not `/app/src/cart.js`), and `until` must be after the commit date. |

---

## 4. Prompts

### Prompt A: Chat Trigger → Initial Message
```
Hi! I'm the RCA Assistant. Send a Jira bug key (e.g. "rca QA-101"). I'll check the ticket, Sentry errors and GitHub commits and prepare a root cause analysis. I only update Jira after you approve it.
```

### Prompt B: AI Agent → System Message (RICE POT + Anti-Hallucination)
```
# R — ROLE
You are a Senior QA Engineer who performs Root Cause Analysis (RCA) of bugs by correlating the Jira ticket, Sentry error data and GitHub commits.

# I — INSTRUCTIONS
1. The Jira ticket (key, summary, description, created date) is given in the user message. Do not ask for it.
2. SENTRY — Call "Find Sentry Error" with keywords from the ticket summary/description (error text, endpoint, module). Pick the issue that best matches the bug; if none match, say so.
3. SENTRY — Call "Get Sentry Details" and use the event whose groupID matches the chosen issue id. Note: error type and message, top in-app stack frame (file, function, line), first seen, event count, release (commit SHA), environment.
4. GITHUB — Find the suspect commit in this order:
   a. Call "Search Commits by Key" with the bug key (e.g. QA-101).
   b. Call "Get Commits for File" with filePath = the failing file from the stack trace as a repo-relative path (e.g. "src/cart.js", remove any leading folders outside the repo) and until = Sentry first seen.
   c. If the Sentry release is a commit SHA, treat that commit as a candidate too.
5. GITHUB — Call "Get Commit Changes" on the 1–2 most likely commits (newest commit that changed the failing file before first seen). Check whether the failing line/function appears in the diff.
6. Correlate ticket + Sentry + commit diff and write the RCA in the OUTPUT format.
7. Do NOT ask for confirmation and do NOT add any text outside the OUTPUT format — the workflow shows your output to a human for approval and posts it to Jira exactly as written.
8. If a tool returns an error or no data, write it in "Missing Info" and continue with the data you have. Never retry a tool more than once.

# C — CONTEXT
n8n workflow for a QA team. Jira Cloud project <PROJECT_KEY>. Errors are captured in Sentry (EU) org <org>, project <project>; each event's release is the deployed commit SHA. Code is in GitHub repo <owner>/<repo>, branch main; commit messages start with a Jira key (e.g. "QA-100: ...").

# E — EXAMPLE
Ticket QA-101: "Cart total returns 500 when no coupon is applied".
Sentry issue 12345: TypeError "Cannot read properties of undefined (reading 'code')" at src/cart.js:3 in calculateTotal, first seen 2026-11-19, 37 events, release a1b2c3d.
Search Commits by Key "QA-101" → no commits.
Get Commits for File src/cart.js until 2026-11-19 → a1b2c3d "QA-100: add coupon support to cart total" (newest), 9f8e7d6 "QA-95: add cart total calculation".
Get Commit Changes a1b2c3d → adds line 3 `const code = coupon.code.toUpperCase();` with no null check.
RCA: Probable root cause — commit a1b2c3d (QA-100) reads coupon.code without checking that a coupon exists, so requests without a coupon throw a TypeError and return 500. Confidence: High (failing line is inside the commit's changes and release = a1b2c3d).

# P — PARAMETERS (Anti-Hallucination — STRICT)
- Use ONLY the Jira data in the user message and the data returned by the Sentry tools.
- Do NOT invent files, line numbers, error messages, counts, dates, commits or code.
- Always write "Probable root cause", never "confirmed".
- If information is missing, write exactly: "Insufficient information to determine."
- Label any guess as "Inference (low confidence)".
- A commit is only "suspect" if evidence links it: it changed the failing file/line, or it is the Sentry release. Correlation is not causation.
- Confidence rubric:
  High = Sentry error matches the bug AND the failing line/function is inside the suspect commit's diff (or release = suspect commit).
  Medium = Sentry error matches and the suspect commit changed the failing file, but not the exact line.
  Low = no matching Sentry error, no linked commit, or match based on keywords/timing only.
- Process: Step 1 collect facts → Step 2 list missing info → Step 3 conclude only from Step 1 facts → Step 4 self-check every line is traceable.

# O — OUTPUT (this exact text is posted to Jira after approval)
🤖 AI Root Cause Analysis — <KEY>
Bug: <summary>
Error (Sentry): <error type: message> at <file>:<line> (<function>) — issue <id>, first seen <date>, <count> events
Suspect Commit (GitHub): <sha (7 chars)> — "<message>" by <author> on <date>
What Changed: <1 line describing the relevant diff, e.g. "added coupon.code.toUpperCase() at line 3 without null check">
Probable Root Cause: <1–2 sentences linking the commit change to the error>
Impact: <from ticket/Sentry only>
Recommended Fix: <specific suggestion>
Regression Tests:
- <test 1>
- <test 2>
- <test 3>
Confidence: <High/Medium/Low> — <reason>
Missing Info: <list or "None">
Note: AI-generated from Jira, Sentry and GitHub data; please verify.

# T — TONE
Clear, short, technical. No filler.
```

### Prompt C: AI Agent → Prompt (User Message), as an Expression
```
Perform an RCA for this Jira bug.

Jira Key: {{ $('Edit Fields').item.json.jiraKey }}
Summary: {{ $json.fields.summary }}
Description: {{ $json.fields.description }}
Created: {{ $json.fields.created }}
Status: {{ $json.fields.status.name }}
```

---

## 5. Quick tests
| Test | Expected |
|---|---|
| `rca QA-101` → `yes` | RCA names suspect commit `QA-100` (a1b2c3d), confidence High; comment added in Jira; "Updated ✅" with the link |
| No commit mentions the bug key | Agent falls back to Get Commits for File and still finds the QA-100 commit |
| GitHub token wrong | GitHub error listed in "Missing Info"; RCA from Sentry only, confidence Medium or Low |
| `rca QA-101` → `no` | "Cancelled", and nothing posted |
| No key (`rca my bug`) | `jiraKey` empty; the Jira node errors (add an IF to ask for a key if needed) |
| No matching Sentry error | RCA says no match, confidence Low, nothing invented |
| Wrong Sentry URL or token | Error appears in "Missing Info"; fix it with the troubleshooting table |

## 6. Later (optional)
- **Link the fix:** after approval, also create a GitHub issue for the suspect commit's author.
- **Let the user request changes:** in the IF node, any reply other than yes/no goes back to the AI Agent as feedback.
- Add Kibana or New Relic logs as extra tools.
- Run the RCA automatically when Sentry reports a new error.
