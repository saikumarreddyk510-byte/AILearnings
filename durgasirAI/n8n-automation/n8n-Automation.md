# n8n Automation

---

## 1. AI Agents Mastery Program — AI Agent ante enti? 🤖

> **Goal of this program:** AI systems ni **automatic ga work chese laaga** ela build cheyyalo nerchukovadam.

### 1.1 Real-life Problem — Small Business Inbox 📥

Oka **small business** ki roju **chala emails** vastayi:

| Email type | Manam em cheyyali? |
|---|---|
| **Customer questions** | Answer reply cheyyali |
| **Job applications** | Resume chusi, interview invite pampali |
| **Meeting requests** | Calendar check chesi, time fix cheyyali |
| **Marketing messages** | Useful info unte save cheyyali, lekapothe ignore |

👉 Ivanni manishi okko email chadivi, decide chesi, reply cheyyali ante **roju gantalu** pothayi.

**Solution — oka "very smart assistant" unte?** Ee assistant:
- ✅ **Read all emails** — anni emails chadivutundi
- ✅ **Reply to customer questions** — customers ki answer istundi
- ✅ **Send interview invitations** — candidates ki invite pamputundi
- ✅ **Collect market information** — marketing emails nundi useful info collect chestundi

👉 Ee assistant ne **AI Agent**.

```
                 [New Email arrives]
                         ↓
              [AI Agent reads & classifies]
        ┌──────────┬─────────┴──────────┬─────────────┐
   Customer Q   Job application   Meeting request   Marketing
        ↓            ↓                  ↓               ↓
   Reply with    Send interview    Check calendar   Save info to
   answer        invitation        & reply          Google Sheet
```

💡 Idi Prompting notes lo chusina **Branching Pipeline** (Prompting.md Section 18.5) ki real example: classifier → correct route.

### 1.2 What is an AI Agent? 🧠

> **AI Agent = Digital Assistant that performs tasks automatically.**
> **Just like a human assistant — but faster, accurate, without emotions.**

| Human Assistant 🧑‍💼 | AI Agent 🤖 |
|---|---|
| Office time lo matrame (8–9 hrs) | **24/7** work chestundi |
| Okasari okka email | **Vandala emails** okesari |
| Tired avtaru, mood batti mistakes | Tiredness ledu, **emotions levu** |
| Salary kavali | Chinna API / server cost |
| Kotha situations lo judgement baagundi | Clear rules unna tasks lo best; complex judgement ki human kavali |

**Agent ki 4 parts untayi (idi class lo inka raabotundi — mundu idea kosam):**

| Part | Meaning | Email example |
|---|---|---|
| **1. Trigger** (Eppudu start?) | Event vaste agent start | Kotha email vachinappudu |
| **2. Brain — LLM** (Em cheyyali?) | Chadivi, ardham chesukoni decide chestundi | "Idi customer question" ani classify |
| **3. Tools** (Ela cheyyali?) | Real actions chese apps | Gmail reply, Google Calendar, Google Sheets |
| **4. Memory** (Mundu em jarigindi?) | Previous conversation / data gurtu | Same customer last week em adigaro |

👉 Prompting.md lo nerchukunna **ReAct (Reason → Action → Observation)** and **Tool Calling** — ivi agent lopala jarige thinking loop.

### 1.3 Chatbot vs Automation vs AI Agent — Difference enti? ⚖️

| | **Chatbot** 💬 | **Automation (workflow)** ⚙️ | **AI Agent** 🤖 |
|---|---|---|---|
| Em chestundi? | Question ki answer matrame | Fixed steps — IF this THEN that | Ardham chesukoni, decide chesi, **actions** teesukuntundi |
| Thinking? | Answer generate | ❌ Ledu — rules matrame | ✅ LLM tho reasoning |
| Actions? | ❌ (text matrame) | ✅ Fixed actions | ✅ Situation batti tools choose |
| Unclear input? | Answer try chestundi | ❌ Break avtundi | ✅ Handle chestundi / question adugutundi |
| Example | ChatGPT lo "email ela raayali?" | "Email lo 'invoice' unte → folder ki move" | Email chadivi, type decide chesi, reply/invite/save |

👉 **Simple ga:** Chatbot = **matladutundi**, Automation = **fixed ga chestundi**, AI Agent = **alochinchi chestundi**.

### 1.4 Need of AI Agents — Enduku kavali? 🎯

> **Today many people waste time on repetitive tasks.**

**Example — Student:**
- Searching information 🔍
- Summarizing articles 📄
- Preparing notes 📝

**Inka examples (class lo leni, extra):**

| Person | Repetitive tasks | AI Agent em chestundi |
|---|---|---|
| **Student** | Info search, article summary, notes | Topic ichhi → search + summary + notes auto ga |
| **HR / Recruiter** | Resumes screen, interview emails | Resumes score chesi shortlist + invite mails |
| **Small business owner** | Customer emails, invoices, follow-ups | Replies, invoice reminders auto |
| **Developer** | Bug reports sort, daily reports | Issues classify, daily summary Slack ki |
| **Content creator** | Post ideas, captions, scheduling | Ideas generate + post schedule |

**Ee tasks anni:**
- 🔁 **Repetitive** — roju same pani
- ⏳ **Time consuming** — chala time teeskuntayi
- 😴 **Boring** — creativity avasaram ledu

👉 **This is where AI Agents help.** AI agents ee tasks ni **automate** chestayi.

**They save:**
| Save | Ela? |
|---|---|
| ⏰ **Time** | 2 gantala email pani → 5 minutes review |
| 💪 **Energy / Effort** | Boring pani agent chestundi — manam important / creative pani meeda focus |
| 💰 **Money** | Extra staff avasaram ledu, mistakes valla loss takkuva |

### 1.5 n8n ante enti? — Ee course lo enduku? 🔗

> **n8n = workflow automation tool** — apps ni connect chesi, **drag-and-drop nodes** tho automatic workflows & AI agents build cheyyochu, **heavy coding lekunda**.

- **Peru:** "n-eight-n" = **nodemation** (node + automation) short form.
- **Nodes:** Prati step oka box (node) — Gmail node, OpenAI node, Google Sheets node, IF node... boxes ni lines tho connect chestam.
- **Triggers:** Workflow ni start chese node — new email, schedule (every day 9 AM), webhook, form submit.
- **AI Agent node:** LLM (OpenAI / Claude / Gemini / Groq) + memory + tools kalipi agent build cheyyochu.
- **Integrations:** Gmail, Slack, Google Sheets, Telegram, WhatsApp, Notion, databases — 400+ apps.
- **Hosting:** **n8n Cloud** (paid, ready ga) leda **self-host** (mee laptop / server lo Docker tho — free).

**Email agent n8n lo ela kanipistundi (preview):**
```
[Gmail Trigger] → [AI Agent (LLM)] → [Switch: email type]
                                        ├─→ [Gmail: Reply]
                                        ├─→ [Gmail: Send Invite]
                                        ├─→ [Google Calendar]
                                        └─→ [Google Sheets: Save info]
```

**n8n vs other tools:**
| Tool | Note |
|---|---|
| **n8n** | Open-source (fair-code), self-host free, AI agent nodes strong, code node (JS/Python) kuda |
| **Zapier** | Very easy, kaani paid & costly at scale, self-host ledu |
| **Make (Integromat)** | Visual, cheaper than Zapier, self-host ledu |
| **LangChain / LangGraph** | Pure code (Python) — full control, kaani coding kavali |

👉 n8n = **no-code speed + code flexibility** — beginners ki easy, developers ki powerful.

### 1.6 Important Note — Agents ki limits kuda unnayi ⚠️

- AI agent **hallucinate** cheyyochu (Prompting.md Section 15.2) — wrong reply customer ki vellochu.
- Important actions (payments, delete, legal replies) ki **human approval** step pettali.
- **Guardrails** (Section 15.1) + **output validation** (Section 15.4) agents lo inka important — endukante agent text kaakunda **real actions** chestundi.
- Start with **simple, low-risk tasks** (summaries, classification) → taruvata auto-replies.

### 📝 Revision Notes — Section 1

**⭐ Important Points**
- **AI Agent = Digital Assistant that performs tasks automatically** — human laaga, kani faster, accurate, no emotions.
- Agent parts: **Trigger + Brain (LLM) + Tools + Memory**.
- Chatbot = talks, Automation = fixed rules, **Agent = thinks + acts**.
- Need: tasks **repetitive, time consuming, boring** → agents **save time, effort, money**.
- **n8n** = node-based workflow automation tool — apps connect + AI agents build, low-code.

**💡 Tips**
- Agent build chese mundu: "Ee task **repetitive** aa? **Clear rules** unnaya? **Risk** entha?" ani check cheyyandi.
- First **read-only** agents (summary, classify, save to sheet) build cheyyandi — taruvata send/reply actions.
- Prompting skills (RTC CO, guardrails, structured output) agents lo direct ga use avtayi — agent quality = prompt quality.

**❌ Common Mistakes**
- Prati chinna pani ki agent — simple fixed rule saripothe normal automation chalu (cheap & reliable).
- Human check lekunda customer replies auto-send cheyyadam.
- Agent ki avasaram leni tools/permissions ivvadam (least privilege — Prompting.md Section 22).

### 🧪 Test Yourself — Section 1 (15 Interview Questions)

1. What is an AI agent in simple words?
2. How is an AI agent similar to and different from a human assistant?
3. What are the 4 main parts of an AI agent?
4. What is a trigger? Give 2 examples.
5. What role does the LLM play in an agent?
6. What are tools in an AI agent?
7. Chatbot vs automation vs AI agent — what is the difference?
8. Why do we need AI agents?
9. What 3 properties make a task a good candidate for automation?
10. What 3 things do AI agents save?
11. Describe how an AI agent would handle a small business inbox.
12. What is n8n?
13. What is a node in n8n?
14. n8n vs Zapier — name 2 differences.
15. What risks do AI agents have and how do you reduce them?

<details>
<summary>✅ Answers (first try yourself, then open)</summary>

1. Tasks ni automatic ga chese digital assistant — chadivi, decide chesi, actions teesukuntundi.
2. Similar: tasks chestundi like assistant. Different: 24/7, faster, no emotions/tiredness, kani complex judgement lo human better.
3. Trigger, Brain (LLM), Tools, Memory.
4. Agent ni start chese event — new email, schedule (daily 9 AM), form submit, webhook.
5. Input chadivi, ardham chesukoni, ye action teesukovalo decide chestundi.
6. Real actions chese apps/APIs — Gmail send, Calendar, Sheets, search.
7. Chatbot = answers matrame; Automation = fixed IF-THEN steps, thinking ledu; Agent = LLM tho think chesi tools tho act.
8. Repetitive tasks lo time waste avtundi — agents automate chesi time, effort, money save.
9. Repetitive, time consuming, boring.
10. Time, energy/effort, money.
11. Email read → classify (customer Q / job app / meeting / marketing) → reply / invite / calendar / save info.
12. Node-based workflow automation tool — apps connect chesi automations & AI agents low-code tho build.
13. Workflow lo okka step — e.g., Gmail node, AI Agent node, IF node.
14. n8n self-host free & open-source (fair-code); Zapier paid/cloud-only, at scale costly. n8n lo code node & strong AI agent nodes.
15. Hallucination, wrong actions, data leaks — guardrails, output validation, human approval, least privilege, low-risk tasks tho start.

</details>

<details>
<summary>📸 Class notes screenshots (Section 1)</summary>

![AI Agents Mastery Program — how to build AI systems that can work automatically. Small business emails: customer questions, job applications, meeting requests, marketing messages](../images/n8n-ai-agents-1-program-intro.png)
![Very smart assistant — read all emails, reply to customer questions, send interview invitations, collect market information](../images/n8n-ai-agents-2-smart-assistant.png)
![AI Agent = digital assistant that performs tasks automatically, faster and accurate. Need of AI agents — student searching, summarizing, preparing notes](../images/n8n-ai-agents-3-definition-need.png)
![Tasks are repetitive, time consuming, boring — AI agents automate them and save time, energy/effort, money](../images/n8n-ai-agents-4-save-time-money.png)

</details>

---

## 2. What is an AI Agent? — 4 Abilities, Flow, Use Cases 🛠️

### 2.1 Class Definition — 4 things an agent can do

> **An AI Agent is a system that can:**
> 1. **Receive instructions**
> 2. **Think about the task**
> 3. **Use tools if needed**
> 4. **Perform an action**

| Step | Em jarugutundi? | Example — *"Find top competitors of Tesla"* |
|---|---|---|
| **1. Input** | User instruction istaru | "Find top competitors of Tesla" |
| **2. Thinking** | AI request ni analyze chestundi — em kavali, ye steps, ye tools | "Competitors ante EV companies — latest data kavali → internet search cheyyali" |
| **3. Tools** | Avasaram aite tools vaadutundi | 🌐 Internet search, 🗄️ Database, 📧 Email system |
| **4. Action** | Required action chesi **result produce** chestundi | 📊 Report, 📧 Email reply, 📄 Summarized data |

**Tesla example — full run (sample):**
```
Input    : "Find top competitors of Tesla and email me a short report."
Thinking : Need latest EV market data → use web search.
           Then summarize → then send email.
Tool 1   : web_search("Tesla top competitors 2026")
           → BYD, Volkswagen, Hyundai-Kia, GM, Rivian ...
Tool 2   : summarize(results) → 5 competitors + 1 line each
Tool 3   : send_email(to=me, subject="Tesla Competitors Report", body=summary)
Action   : ✅ "Report sent to your inbox."
```

👉 Model ki "top competitors" training data lo konchem telusu, kani **latest** kaadu — anduke **tool (search)** vaadutundi. Idi ReAct loop (Prompting.md Section 16) — **Reason → Action → Observation**.

💡 **"Use tools *if needed*"** — prati task ki tool avasaram ledu. *"Summarize this paragraph"* ki AI direct ga cheyyochu; *"Today's weather"* ki tool tappanisari.

### 2.2 Key Idea — Answer kaadu, Action 🎯

> **An AI agent is not just answering questions. It is performing tasks/actions.**

| ChatGPT (chatbot) ni adigite | AI Agent ki cheppite |
|---|---|
| "Tesla competitors evaru?" → **list text** istundi | List vetiki, report create chesi, **mee inbox ki pamputundi** |
| "Ee email ki reply ela raayali?" → **draft text** | Email chadivi, reply raasi, **actually send** chestundi |
| "Meeting ki time suggest cheyyi" → **suggestion** | Calendar check chesi, **invite create** chestundi |

👉 Chatbot output = **text**. Agent output = **text + real-world change** (email sent, row added, meeting booked).

### 2.3 Agent Flow — 5 Steps 🔄

```
 1. Receive user request      ← "Find Tesla competitors"
         ↓
 2. Understand the task       ← LLM: em kavali? ye steps?
         ↓
 3. Select required tool      ← web search / database / email
         ↓
 4. Execute the task          ← tool run → data vastundi
         ↓
 5. Return the result         ← report / reply / summary
         ↑___________________|
   (result saripokapote → malli step 2/3 — loop)
```

**4 abilities vs 5 flow steps — same thing, different view:**
| 4 Abilities (definition) | 5 Flow steps (process) |
|---|---|
| Receive instructions | Receive user request |
| Think about the task | Understand the task |
| Use tools if needed | Select required tool + Execute the task |
| Perform an action | Return the result |

💡 **n8n lo ee flow:** `Chat/Trigger node` (receive) → `AI Agent node` with LLM (understand + select tool) → `Tool nodes` like SerpAPI, Gmail, Google Sheets (execute) → `Output / Respond node` (return).

### 2.4 Real-world Use Cases 🌍

#### 1. Customer Support 🎧
**Problem:** Companies ki **1000s of customer questions** vastayi — anni ki manushulu reply ivvadam slow & costly.

**AI Agents can:**
- 📖 **Read** customer messages
- 🧠 **Understand** the problem (refund? delivery? technical?)
- ✉️ **Send replies** automatically

```
Customer: "My order #4521 hasn't arrived yet."
Agent   : Thinks → delivery issue → uses tool get_order_status(4521)
Tool    : "Shipped, arriving tomorrow"
Agent   : "Hi! Your order #4521 is shipped and will arrive tomorrow. 📦"
```
👉 Refund / angry customer laanti sensitive cases → **human ki escalate** (guardrail).

#### 2. Email Automation 📧
**AI agents can:**
- 📖 **Read** emails
- 🏷️ **Categorize** them (customer / job application / meeting / marketing / spam)
- ➕ (extra) Labels add, priority set, draft replies, important vaati summary

👉 Section 1.1 lo chusina small business inbox ide.

#### Inka use cases (extra) ➕
| Use case | Agent em chestundi |
|---|---|
| **Recruitment / HR** | Resumes chadivi score, shortlist, interview invites |
| **Research assistant** | Topic search, sources collect, report create |
| **Sales / Lead follow-up** | New leads ki personalized emails, CRM update |
| **Social media** | Post ideas, captions, schedule |
| **Personal assistant** | Daily news summary Telegram ki, reminders |
| **Data entry** | Invoices/PDFs nundi data extract chesi Google Sheet lo |

### 2.5 Common Mistakes ❌

**Mistake 1 — Thinking Chatbot = AI Agent**
- This is **not correct**.
- **Chatbot → Answer questions** 💬
- **AI Agent → Perform tasks/actions** 🛠️
- 👉 ChatGPT lo just chat chesthe adi chatbot. Same LLM ki tools + actions iste adi agent.

**Mistake 2 — Thinking AI works alone**
- Actually **AI needs tools** — LLM okkate latest data, mee data, real actions cheyyaledu.
- Examples: 🔍 **Search engines** (latest info), 🔌 **APIs** (Gmail, weather, payments), 🗄️ **Databases** (company/customer data).
- 👉 LLM = **brain**, tools = **hands & eyes**. Brain okkate pani cheyyaledu.

**Mistake 3 — Thinking AI agents are only for big companies**
- **Even students can build and use AI agents.**
- n8n (self-host free), free LLM tiers (Groq, Gemini), Google Sheets/Gmail — **zero/low cost** tho start cheyyochu.
- Student agent ideas: daily study plan Telegram ki, articles summary → notes, job alerts → email, assignment deadline reminders.

**Extra mistakes (class lo leni) ➕**
- **4. Agent ki anni permissions ivvadam** — only needed tools ivvali (least privilege).
- **5. Testing lekunda auto-send** — first draft mode lo test, taruvata auto.
- **6. Every task ki agent** — fixed rules saripothe simple automation chalu (cheaper, reliable).

### 2.6 Interview Questions (Class) 🎤

**Q1: What is an AI Agent?**
An AI Agent is a system that can:
- **receive input**
- **analyze the task**
- **use tools**
- **perform actions automatically**

👉 *Simple ga:* instruction teeskoni, alochinchi, tools vaadi, pani **automatic ga** chese system. Answer lo Tesla example cheppandi — strong impression.

**Q2: What is the difference between chatbot and AI agent?**
- **Chatbot → answers questions** 💬
- **AI Agent → performs actions and automation tasks** 🛠️

👉 *Example tho:* Chatbot ni "meeting ki time suggest cheyyi" ante suggestion istundi; AI agent calendar check chesi **invite pamputundi**.

💡 **Interview tip:** Q2 ki one-line answer taruvata **one example** add cheyyandi — "Chatbot talks, agent acts" ani gurtupettukondi.

### 📝 Revision Notes — Section 2

**⭐ Important Points**
- Agent = system that **receives instructions → thinks → uses tools (if needed) → performs action**.
- Agent **answers matrame kaadu — tasks/actions** chestundi.
- Flow: **Receive → Understand → Select tool → Execute → Return result**.
- Tools: **internet search, database, email system, APIs**.
- Use cases: **customer support** (read, understand, reply), **email automation** (read, categorize).
- Mistakes: chatbot ≠ agent, AI needs tools, agents are for students too.

**💡 Tips**
- Agent design chesetappudu first raayandi: **Input enti? Ye tools kavali? Final action enti?**
- Tools ki clear names & descriptions ivvandi — LLM correct tool select cheyyadaniki (Prompting.md Section 24).
- Sensitive cases ki **human escalation** path pettandi.

**❌ Common Mistakes**
- Chatbot ni agent ani pilavadam.
- LLM latest/company data telusu anukoni tools ivvakapovadam → hallucination.
- "Expensive, big companies matrame" ani start cheyyakapovadam.

### 🧪 Test Yourself — Section 2 (15 Interview Questions)

1. What are the 4 things an AI agent can do (class definition)?
2. Explain each step using the "Find top competitors of Tesla" example.
3. What happens in the "Thinking" step?
4. Name 3 tools an AI agent might use.
5. What kinds of results does the Action step produce?
6. Why does "Use tools *if needed*" matter? Give one task that needs a tool and one that doesn't.
7. "An AI agent is not just answering questions" — explain.
8. List the 5 steps of the agent flow.
9. How do the 4 abilities map to the 5 flow steps?
10. How do AI agents help in customer support?
11. How do AI agents help in email automation?
12. Why is "Chatbot = AI Agent" a mistake?
13. Why can't AI work alone?
14. Can students build AI agents? How?
15. How would this agent flow look in n8n?

<details>
<summary>✅ Answers (first try yourself, then open)</summary>

1. Receive instructions, Think about the task, Use tools if needed, Perform an action.
2. Input = "Find Tesla competitors"; Thinking = latest data kavali → search; Tools = web search; Action = report/email.
3. AI request ni analyze chesi — em kavali, ye steps, ye tools — plan chestundi.
4. Internet search, database, email system (APIs kuda).
5. Report, email reply, summarized data.
6. Prati task ki tool avasaram ledu — "Summarize this text" direct; "Today's weather" ki tool kavali.
7. Text answer tho aagadu — email send, report create, data save laanti real actions chestundi.
8. Receive request → Understand task → Select tool → Execute task → Return result.
9. Receive = Receive; Think = Understand; Use tools = Select + Execute; Perform action = Return result.
10. Customer messages read, problem understand, auto replies (sensitive cases human ki).
11. Emails read chesi categorize (customer/job/meeting/marketing/spam), labels, drafts.
12. Chatbot answers matrame; agent tasks/actions perform chestundi.
13. LLM ki latest data, private data, real actions levu — search engines, APIs, databases kavali.
14. Avunu — n8n self-host free, free LLM tiers, Gmail/Sheets tho low cost ga build cheyyochu.
15. Trigger/Chat node → AI Agent node (LLM) → tool nodes (search, Gmail, Sheets) → respond/output node.

</details>

<details>
<summary>📸 Class notes screenshots (Section 2)</summary>

![What is an AI Agent — receive instructions, think about the task, use tools if needed, perform an action. Example find top competitors of Tesla, tools internet search, database, email system](../images/n8n-ai-agents-5-what-is-agent.png)
![AI agent is not just answering questions, it is performing tasks. Flow: receive request, understand task, select tool, execute, return result](../images/n8n-ai-agents-6-agent-flow.png)
![Use cases — customer support: read messages, understand problem, send replies. Email automation: read emails, categorize them](../images/n8n-ai-agents-7-use-cases.png)
![Common mistakes — chatbot is not AI agent, AI needs tools like search engines, APIs, databases, AI agents are not only for big companies](../images/n8n-ai-agents-8-common-mistakes.png)
![Interview questions — what is an AI agent: receive input, analyze task, use tools, perform actions. Chatbot answers questions, AI agent performs actions](../images/n8n-ai-agents-9-interview-questions.png)

</details>

---
