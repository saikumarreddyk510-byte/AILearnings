# Prompting

---

## 1. What is a Prompt?

![What is prompt — It is an instruction given to AI](images/prompt-definition-instruction-to-ai.png)

> **Prompt = AI ki manam ichhe instruction (aadesham / request).**

### Simple ga explanation

- Manam ChatGPT, Claude, Gemini lanti AI tho matladetappudu, chat box lo emi type chestamo — **adhe prompt**.
- AI ki mana manasulo em undo telidhu. Manam **cheppina daani batti maatrame** pani chestundi.
- So prompt ante — "nuvvu ee pani cheyyi" ani AI ki clear ga cheppadam.

### Real-life analogy 🍳

Oka hotel ki vellam anukondi:

| Hotel lo | AI lo |
|---|---|
| Nuvvu (customer) | User |
| Waiter ki order cheppadam | **Prompt** ivvadam |
| Chef (cook) | AI model |
| Vachhina food | AI ichhe answer (output) |

- "Edo okati teesukura" ante → waiter ki emi teevalo artham kaadu, random ga edo testadu.
- "Oka plate chicken biryani, less spicy, extra raita" ante → exact ga nuvvu korukunnadhi vastundi.

👉 **Order (prompt) entha clear ga unte, food (answer) antha correct ga vastundi.**

---

### Example 1 — Basic prompt

**Prompt:**
```
What is the capital of India?
```

**AI Answer:**
```
The capital of India is New Delhi.
```

👉 Ikkada "What is the capital of India?" ane line ye **prompt** — AI ki ichhina instruction / question.

---

### Example 2 — Vague prompt vs Clear prompt

**❌ Vague prompt (clear ga ledu):**
```
Write about dogs.
```
- AI ki confusion — entha length? Evariki? Ye topic (food, breeds, training)?
- Answer chala generic ga, long ga vastundi.

**✅ Clear prompt:**
```
Write 3 simple lines about why dogs are good pets, for a 5th class student.
```
- Entha (3 lines), em topic (why good pets), evariki (5th class student) — anni clear ga cheppam.
- Answer exact ga mana requirement ki match avtundi.

---

### Example 3 — Prompt ki different types of instructions

Prompt ante kevalam question maatrame kaadu — edaina instruction kavachhu:

| Type | Prompt example |
|---|---|
| Question adagadam | `What is machine learning?` |
| Summary cheyinchadam | `Summarize this paragraph in 2 lines.` |
| Translate cheyinchadam | `Translate "Good morning" into Telugu.` |
| Code raayinchadam | `Write a Python program to add two numbers.` |
| Email raayinchadam | `Write a leave request email to my manager for 2 days.` |

---

### Key Points (Gurthupettukondi) 📝

1. **Prompt = Instruction given to AI.**
2. AI mana mind read cheyyaledu — **manam cheppindhe chestundi**.
3. **Clear prompt → better answer. Vague prompt → generic / wrong answer.**
4. Prompt lo question, task, command — edaina undachhu.
5. Manchi prompts raase skill ne **Prompt Engineering** antaru.

---

## 2. Clear Prompt → Good Output (Birthday Message Example)

![Clear prompt — Write a birthday message for my friend: What to do, For whom, For what](images/prompt-clear-birthday-message-example.png)

> **Clear prompt ichhithe → AI ki clear ga artham avtundi → AI correct ga raastundi.**

### Example prompt

```
Write a birthday message for my friend.
```

Chinna line la kanipistundi, kaani ee prompt lo AI ki kavalsina **3 important vishayalu** unnayi:

| Question | Prompt lo answer | Meaning |
|---|---|---|
| **What to do?** (Em cheyyali?) | write message | Task — message raayali |
| **For whom?** (Evari kosam?) | my friend | Audience — friend kosam (boss kaadu, teacher kaadu) |
| **For what?** (Endhuku / ye occasion?) | birthday | Purpose — birthday wish |

### Flow — AI ela pani chestundi

```
[Clear Prompt]  →  [AI understands]  →  [AI writes]
 "Write a          What: message        "Happy Birthday, my
  birthday         Whom: friend          dear friend! 🎉 Wishing
  message for      Why : birthday        you lots of happiness..."
  my friend."
```

1. **AI understands** — prompt chadivi, em cheyyalo (task), evari kosamo (audience), endhuku (purpose) artham chesukuntundi.
2. **AI writes** — aa 3 vishayala batti correct answer raastundi.

### Okkokkati miss aithe em avtundi? 🤔

| Prompt | Em miss ayyindi | Problem |
|---|---|---|
| `Write a message.` | For whom, For what | Evariki? Ye occasion? — AI guess cheyyali, random message vastundi |
| `Write a message for my friend.` | For what | Birthday aa? Sorry aa? Congratulations aa? — teliyadu |
| `Write a birthday message.` | For whom | Friend ki aa? Boss ki aa? Amma ki aa? — tone maaripotundi |
| `Write a birthday message for my friend.` ✅ | Emi miss kaaledu | AI ki full clarity — correct message vastundi |

### Inka better cheyyali ante (Bonus) ⭐

Extra details add chesthe inka perfect answer vastundi:

```
Write a short, funny birthday message for my best friend Ravi, in 3 lines.
```

- **Short, 3 lines** → length
- **Funny** → tone / style
- **Best friend Ravi** → personal touch

### Key Points 📝

1. Manchi prompt lo **What to do, For whom, For what** — ee 3 clear ga undali.
2. Prompt clear ga unte → **AI understands** → **AI writes** correct ga.
3. Okka detail miss aina AI **guess** chestundi — answer generic avtundi.
4. Length, tone, style lanti extra details isthe answer inka better avtundi.

---

## 3. Bad Prompt vs Good Prompt

### 3.1 What is a Bad Prompt? ❌

![What is a bad prompt — unclear, too open, missing details, AI must guess](images/prompt-bad-prompt-unclear-generic.png)

> **Bad prompt = AI ki em kavalo clear ga cheppani prompt. AI guess cheyyalsi vastundi.**

Bad prompt lo ee 4 problems untayi:

| Problem | Meaning (simple ga) |
|---|---|
| **Unclear** | Em adugutunnamo clear ga ledu — confusion |
| **Too open** | Topic chala pedda di — AI ki ekkada start cheyyalo, ekkada aapalo teliyadu |
| **Missing details** | Evariki, entha, ye style — ivi emi cheppaledu |
| **AI must guess** | Details lekapovadam valla AI tane guess chestundi — mana requirement ki match avvakapovachhu |

#### Example

```
Tell about job?
```

**Problem enti?**
- **Ye job?** — IT job aa? Government job aa? Doctor job aa?
- **Evariki?** — Fresher ki aa? Experienced person ki aa? Student ki aa?
- **Em kavali?** — Salary aa? Skills aa? Ela apply cheyyali aa?
- **Ye style?** — Simple English aa? Detailed aa? Points aa?

👉 Result: **AI provides very generic answer** — "A job is work that a person does to earn money..." lanti andariki telisina, useless answer vastundi.

---

### 3.2 What is a Good Prompt? ✅

![What is a good prompt — clear, specific, tells audience, tells style](images/prompt-good-prompt-clear-specific.png)

> **Good prompt = AI ki em kavalo, evari kosamo, ye style lo kavalo clear ga cheppe prompt. AI guess cheyyalsina avasaram ledu.**

Good prompt lo ee 4 qualities untayi:

| Quality | Meaning (simple ga) |
|---|---|
| **Clear** | Em kavalo straight ga, confusion lekunda cheppali |
| **Specific** | Exact topic cheppali — "job" kaadu, "IT jobs" |
| **Tells audience** | Evari kosamo cheppali — freshers, kids, experts, manager... |
| **Tells style** | Ela raayalo cheppali — simple English, short, points, formal, funny... |

#### Example

```
Explain about IT jobs for freshers in simple english.
```

| Part | Prompt lo | Role |
|---|---|---|
| **Topic** | IT Jobs | Em gurinchi (specific) |
| **Audience** | Freshers | Evari kosam |
| **Language / Style** | Simple English | Ela explain cheyyali |

👉 Result: AI ki full clarity — freshers ki artham ayye laaga, simple English lo, IT jobs gurinchi (roles, skills, salary range, ela start cheyyali) **useful, focused answer** istundi.

---

### 3.3 Side-by-side Comparison ⚖️

| | ❌ Bad Prompt | ✅ Good Prompt |
|---|---|---|
| Prompt | `Tell about job?` | `Explain about IT jobs for freshers in simple english.` |
| Topic | "job" — chala open | "IT jobs" — specific |
| Audience | Cheppaledu | Freshers |
| Style | Cheppaledu | Simple English |
| AI em chestundi | Guess chestundi | Clear ga artham chesukuntundi |
| Answer | Very generic | Focused & useful |

### Bad → Good ga ela maarchali? (Easy formula) 🛠️

Prompt raase mundu ee 4 questions mimmalni meeru adagandi:

```
1. Em kavali?        → Topic / Task     (IT jobs explain cheyyali)
2. Specific ga enti? → Exact detail     (IT jobs — not all jobs)
3. Evari kosam?      → Audience         (Freshers)
4. Ela kavali?       → Style / Language (Simple English)
```

**More examples:**

| ❌ Bad | ✅ Good |
|---|---|
| `Tell about food.` | `List 5 healthy breakfast ideas for college students, in short points.` |
| `Explain Python.` | `Explain what Python is to a 10th class student in simple Telugu-English, in 5 lines.` |
| `Write email.` | `Write a polite email to my manager asking 1 day leave for a family function.` |

### Key Points 📝

1. **Bad prompt** = unclear, too open, missing details → **AI must guess** → generic answer.
2. **Good prompt** = clear, specific, tells audience, tells style → focused answer.
3. Good prompt formula: **Topic + Audience + Style**.
4. Prompt lo entha clarity isthe, AI answer antha useful avtundi.

---

## 4. Prompt Clarity Rules

> Prompt clear ga raayadaniki konni **rules** unnayi. Ee rules follow aithe AI answer quality chala perugutundi.

---

### Rule-1: Specific vs Vague

![Rule-1: Specific vs Vague — vague means not clear, too general, missing details; specific means clear, focused, exact need mentioned](images/prompt-rule1-specific-vs-vague.png)

#### Vague prompt ante enti? ❌

| Vague means | Simple ga |
|---|---|
| **Not clear** | Em adugutunnamo clear ga ledu |
| **Too general** | Chala pedda topic — boundary ledu |
| **Missing details** | Evariki, entha, ye part — emi cheppaledu |

**Example:**
```
Explain Java
```

**Problem enti?**
- Java ante chala pedda topic — history aa? OOPs aa? Syntax aa? Collections aa? Spring aa?
- Beginner ki aa? Interview kosam aa?
- Entha length — 5 lines aa? 50 pages aa?

👉 AI Java gurinchi **anni konchem konchem** cheptundi — meeku kavalsindi correct ga dorakadu.

#### Specific prompt ante enti? ✅

| Specific means | Simple ga |
|---|---|
| **Clear** | Confusion lekunda straight ga cheppadam |
| **Focused** | Okka particular part meedha matrame focus |
| **Exact need mentioned** | Meeku exact ga em kavalo cheppadam |

**Example (Vague → Specific):**
```
Explain Java OOPs concepts (class, object, inheritance) for a beginner
with one simple real-life example each, in 10 lines.
```

| Part | Value |
|---|---|
| Focus | OOPs concepts — class, object, inheritance |
| Audience | Beginner |
| Exact need | Each ki one real-life example |
| Length | 10 lines |

👉 Ippudu AI ki **exact ga em kavalo** telusu — focused answer vastundi.

---

### Rule-2: Complete vs Incomplete

![Rule-2: Complete vs Incomplete — incomplete means half information, missing information, missing goal; complete prompt means all needed information is given](images/prompt-rule2-complete-vs-incomplete.png)

#### Incomplete prompt ante enti? ❌

| Incomplete means | Simple ga |
|---|---|
| **Half information** | Konchem info matrame ichham — migathadi ledu |
| **Missing information** | Important details (name, skills, experience...) ivvaledu |
| **Missing goal** | Endhuku kavalo (purpose / target) cheppaledu |

**Example:**
```
Write resume
```

**Problem enti?**
- **Evari resume?** — Name, education, skills emi ivvaledu.
- **Ye job kosam?** — Java developer aa? Tester aa? Data analyst aa? (goal missing)
- **Fresher aa, experienced aa?** — teliyadu.

👉 AI **fake / sample details** tho oka general resume template istundi — direct ga use cheyyalemu.

#### Complete prompt ante enti? ✅

> **Complete prompt = AI ki pani cheyyadaniki kavalsina all needed information ichhadam.**

**Example (Incomplete → Complete):**
```
Write a 1-page resume for a fresher applying for a Java Developer job.
Details:
- Name: Ravi Kumar
- Education: B.Tech CSE, 2025, 7.8 CGPA
- Skills: Java, SQL, Spring Boot, Git
- Project: Online Library Management System (Java + MySQL)
Keep it simple and ATS-friendly.
```

| Part | Value |
|---|---|
| Goal | Java Developer job kosam |
| Level | Fresher |
| Information | Name, education, skills, project — anni ichham |
| Format | 1-page, simple, ATS-friendly |

👉 AI ki migathadi guess cheyyalsina avasaram ledu — **direct ga use cheyagalige resume** vastundi.

---

### Rule-1 vs Rule-2 — Difference enti? 🤔

Rendu similar ga anipistayi, kaani focus veru:

| | Rule-1: Specific vs Vague | Rule-2: Complete vs Incomplete |
|---|---|---|
| Focus | **Em adugutunnam** — topic entha focused ga undi | **Entha info ichham** — kavalsina data anta undaa |
| Question | "Exact ga em kavali?" | "AI ki kavalsina details anni ichhana?" |
| Bad example | `Explain Java` (too general) | `Write resume` (info & goal missing) |
| Fix | Topic narrow cheyyi, exact need cheppu | Missing info + goal add cheyyi |

👉 Best prompt = **Specific + Complete** — rendu rules follow avvali.

### Key Points 📝

1. **Rule-1:** Vague (not clear, too general, missing details) ❌ → Specific (clear, focused, exact need mentioned) ✅
2. **Rule-2:** Incomplete (half info, missing info, missing goal) ❌ → Complete (all needed information is given) ✅
3. Vague prompt → AI anni konchem cheptundi. Incomplete prompt → AI fake / sample details tho fill chestundi.
4. Good prompt = **Specific + Complete**.
