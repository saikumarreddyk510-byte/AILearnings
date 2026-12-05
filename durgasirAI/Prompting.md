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

---

## 5. Prompt Formula — RTC CO

![Prompt Formula: RTC CO — Role + Task + Context + Constraints + Output](images/prompt-formula-rtcco.png)

> **RTC CO = Role + Task + Context + Constraints + Output**
>
> Manchi prompt raayadaniki ee 5 parts gurthupettukunte chalu. Short form **"RTC CO"** ga gurthupettukondi.

### 5 Parts — okkokkati simple ga

| Letter | Part | Question | Meaning (simple ga) | Example |
|---|---|---|---|---|
| **R** | **Role** | AI evaru la act cheyyali? | AI ki oka character / expert role ivvadam | "You are a senior Java trainer" |
| **T** | **Task** | Em pani cheyyali? | AI cheyyalsina main pani | "Explain OOPs concepts" |
| **C** | **Context** | Background enti? Evari kosam? | Situation, audience, extra info | "for a fresher preparing for first interview" |
| **C** | **Constraints** | Em limits / rules follow avvali? | Length, language, do's & don'ts | "Use simple English, max 10 lines, no jargon" |
| **O** | **Output** | Answer ye format lo kavali? | Table aa, points aa, email aa, code aa | "Give answer as bullet points with one example each" |

### Okkokka part endhuku important? 🤔

1. **Role** — Role isthe AI aa expert laaga think chestundi. "Doctor" ante medical language, "teacher" ante simple explanation, "HR" ante professional tone.
2. **Task** — Prompt ki heart idhe. Task lekapothe AI ki em cheyyalo ne teliyadu.
3. **Context** — Background isthe AI answer ni mana situation ki match chestundi (fresher aa, expert aa, ye purpose kosam).
4. **Constraints** — Limits pettakapothe AI chala long ga, complex ga raastundi. Constraints answer ni control chestayi.
5. **Output** — Format cheppakapothe AI tanaki nachina format lo istundi. Format cheppithe direct ga use cheyyochhu.

### Analogy — Tailor ki order ivvadam 👔

| RTC CO | Tailor example |
|---|---|
| **Role** | "Meeru expert tailor" |
| **Task** | "Naaku oka shirt kuttali" |
| **Context** | "Friend wedding ki, nenu 5'8" height" |
| **Constraints** | "Cotton cloth, budget ₹1000 lopu, 3 days lo kavali" |
| **Output** | "Full sleeves, slim fit, white colour" |

👉 "Shirt kuttu" ani matrame cheppithe tailor guess chestadu. Anni cheppithe exact ga meeku kavalsindi vastundi — AI kuda same!

---

### Example 1 — Interview preparation

**❌ Without formula:**
```
Explain OOPs
```

**✅ With RTC CO formula:**
```
You are a senior Java trainer.                                   ← Role
Explain the 4 OOPs concepts.                                     ← Task
I am a fresher preparing for my first Java developer interview.  ← Context
Use simple English, no difficult words, max 2 lines per concept. ← Constraints
Give the answer as a table with columns: Concept, Meaning, Real-life Example.  ← Output
```

**AI Output (sample):**

| Concept | Meaning | Real-life Example |
|---|---|---|
| Encapsulation | Data and methods ni okka class lo kalipi, data ni hide cheyyadam | ATM — lopala logic kanipinchadu, buttons matrame use chestam |
| Inheritance | Okka class, inko class properties ni teesukovadam | Child gets features from parents |
| Polymorphism | Okka method, different situations lo different ga pani cheyyadam | Same person — office lo employee, intlo son |
| Abstraction | Important details matrame chupinchi, complex part hide cheyyadam | Car drive cheyyadaniki engine ela pani chestundo teliyakkarledu |

---

### Example 2 — Leave email

```
Role        : You are a professional HR communication expert.
Task        : Write a leave request email.
Context     : I am a software tester. My sister's wedding is on 10th December,
              I need leave from 9th to 11th December.
Constraints : Polite and formal tone, maximum 80 words.
Output      : Give Subject line first, then email body.
```

👉 AI ki anni details unnayi — **direct ga copy-paste chesi pampagalige email** vastundi.

---

### Example 3 — Diet plan

```
Role        : You are a certified nutritionist.
Task        : Create a 1-day diet plan.
Context     : I am a 25-year-old vegetarian software employee who wants to lose weight.
              I sit for 8–9 hours daily.
Constraints : Only Indian food, easy to cook, under 1500 calories.
Output      : Table with columns — Time, Meal, Calories.
```

---

### All 5 parts kachitanga kavala? 

- **Avasaram ledu** — chinna simple questions ki (e.g., "What is the capital of India?") formula avasaram ledu.
- Kaani **important / detailed tasks** ki (resume, email, code, study plan, interview prep) RTC CO use chesthe answer quality chala perugutundi.
- Minimum **Task** kachitanga undali. Migatha parts add chese koddhi answer better avtundi.

### Quick Template (Copy chesukondi) 📋

```
You are a [ROLE].
[TASK — em cheyyalo].
Context: [Background / evari kosam / endhuku].
Constraints: [Length, language, tone, rules].
Output: [Format — table / bullet points / email / code].
```

### Key Points 📝

1. **RTC CO = Role + Task + Context + Constraints + Output.**
2. **Role** → AI evaru la act cheyyali. **Task** → em cheyyali.
3. **Context** → background / audience. **Constraints** → limits & rules.
4. **Output** → answer ye format lo kavali.
5. Ee formula follow aithe prompt automatic ga **Specific + Complete** avtundi (Rule-1 + Rule-2 cover avtayi).

---

## 6. RTC CO — Each Part in Detail

> Section 5 lo formula overview chusam. Ippudu **okkokka part ni deep ga** chuddam — definition, examples, and with/without comparison.

---

### 6.1 Role — What role should AI play? 🎭

![Role — Act as a Teacher, HR, interviewer, manager, mentor. Role gives direction to the AI. Without role, AI gives general answer.](images/prompt-rtcco-1-role.png)

> **Role = AI ni evari laaga act cheyyamani cheppadam.**
> **Role gives direction to the AI. Without role, AI gives general answer.**

#### Role examples & AI behaviour ela maarutundi

| Role | AI ela behave chestundi |
|---|---|
| **Act as a Teacher** | Simple ga, step-by-step, examples tho explain chestundi |
| **Act as a HR** | Professional tone, company policies, candidate perspective lo matladutundi |
| **Act as an Interviewer** | Questions adugutundi, mee answers ni evaluate chestundi |
| **Act as a Manager** | Planning, team, deadlines, decision-making angle lo cheptundi |
| **Act as a Mentor** | Guidance, career advice, motivation istundi |

#### Example — Same question, different roles

**Question:** "How to get a job in IT?"

| Role ivvakapothe ❌ | Role isthe ✅ |
|---|---|
| `How to get a job in IT?` | `Act as an IT career mentor. How can I get a job in IT?` |
| General list — "learn skills, apply jobs, attend interviews" | Mentor laaga personal guidance — ye skill first nerchukovali, roadmap, portfolio tips, motivation |

👉 Role ante **AI ki direction** ivvadam — ye angle lo, ye tone lo matladalo telustundi.

---

### 6.2 Task — What work you want AI to do? 🛠️

![Task — Explain Python, Write email, Create resume, Ask interview question. Task gives job to AI.](images/prompt-rtcco-2-task.png)

> **Task = AI cheyyalsina main pani.**
> **Task gives job to AI.**

#### Task examples

| Task | Action word (verb) |
|---|---|
| Explain Python | **Explain** |
| Write email | **Write** |
| Create resume | **Create** |
| Ask interview question | **Ask** |

💡 **Tip:** Task eppudu oka **action word (verb)** tho start avvali — Explain, Write, Create, List, Summarize, Translate, Compare, Fix...

#### Example

| ❌ Task clear ga ledu | ✅ Clear task |
|---|---|
| `Python` | `Explain Python` |
| AI ki em cheyyalo teliyadu — history aa? install aa? code aa? | AI ki pani clear — Python ni explain cheyyali |

👉 **Task lekapothe prompt ye ledu** — RTC CO lo idhe most important part.

---

### 6.3 Context — For whom / Background 👥

![Context — Background information. For school student, fresher, working professional, business owner. Context tells AI level and situation.](images/prompt-rtcco-3-context.png)

> **Context = Background information — evari kosam, ye situation lo.**
> **Context tells AI level and situation.**

#### Same topic, different context → different answer

Task: **"Explain Python"**

| Context | AI answer ela untundi |
|---|---|
| **For school student** | Very simple — "Python is a language to talk to computers", games / fun examples |
| **For fresher** | Basics + job angle — syntax, uses, ye jobs ki use avtundi, interview topics |
| **For working professional** | Practical — automation, scripts, frameworks, productivity |
| **For business owner** | Business angle — Python tho em save avtundi, cost, automation benefits, no code details |

#### Example

```
Explain Python for a business owner who has no technical background.
```

👉 Context valla AI ki **level** (beginner / expert) and **situation** (student / job / business) telustundi — answer ni daaniki match chestundi.

---

### 6.4 Constraints — Rules and Limits 🚧

![Constraints — restrictions or conditions. Use simple english, do not use technical words, answer in 5 points, keep it short. Constraints control AI behaviour.](images/prompt-rtcco-4-constraints.png)

> **Constraints = Restrictions or conditions — AI follow avvalsina rules & limits.**
> **Constraints control AI behaviour.**

#### Constraint examples

| Constraint | Em control chestundi |
|---|---|
| Use simple English | **Language** |
| Do not use technical words | **Vocabulary / difficulty** |
| Answer in 5 points | **Count / structure** |
| Keep it short | **Length** |

Inka konni common constraints:
- `Maximum 100 words` — length limit
- `Use a friendly tone` / `Formal tone` — tone
- `Do not include code` — content restriction
- `Only use Indian examples` — content focus

#### Example — Constraints tho vs lekunda

| ❌ Without constraints | ✅ With constraints |
|---|---|
| `Explain cloud computing.` | `Explain cloud computing. Use simple English, no technical words, answer in 5 points, keep it short.` |
| Long paragraphs, IaaS/PaaS/SaaS lanti jargon, 2 pages | 5 short simple points — easy ga artham avtundi |

👉 Constraints lekapothe AI **tanaki nachinattu** raastundi. Constraints = AI meeda **control**.

---

### 6.5 Output Format — How answer should look like 📐

![Output Format — How do you want the answer? Bullet points, Table, steps, short paragraph. Format gives shape to the output.](images/prompt-rtcco-5-output-format.png)

> **Output Format = Answer ye shape / format lo kavalo cheppadam.**
> **Format gives shape to the output.**

#### Format examples — eppudu ye format use cheyyali?

| Format | Best for | Example prompt ending |
|---|---|---|
| **Bullet points** | Quick revision, list of items | `...give the answer in bullet points.` |
| **Table** | Comparison (A vs B), structured data | `...show as a table with columns X, Y, Z.` |
| **Steps** | Process / how-to (install, setup) | `...explain in numbered steps.` |
| **Short paragraph** | Simple explanation, summary | `...in one short paragraph.` |

Inka konni: Email format, Code block, JSON, Q&A format, Flashcards.

#### Example

```
Compare Java and Python. Show the answer as a table with columns: Feature, Java, Python.
```

**AI Output (sample):**

| Feature | Java | Python |
|---|---|---|
| Syntax | Lengthy | Short & simple |
| Speed | Faster | Slower |
| Typing | Static | Dynamic |
| Best for | Enterprise apps, Android | AI/ML, Data, Automation |

👉 Format cheppakapothe long paragraph vastundi. Format cheppithe **ready-to-use shape** lo vastundi.

---

### 6.6 All 5 Together — Final Example 🎯

```
Act as a friendly teacher.                                  ← Role        (direction)
Explain what Python is.                                     ← Task        (job)
For a 10th class school student with no coding knowledge.   ← Context     (level & situation)
Use simple English, no technical words, keep it short.      ← Constraints (control)
Give the answer in 5 bullet points.                         ← Output      (shape)
```

### Summary Table 📝

| Part | Question | One-line rule |
|---|---|---|
| **Role** | AI evaru la act cheyyali? | Role gives **direction** to the AI |
| **Task** | AI em pani cheyyali? | Task gives **job** to AI |
| **Context** | Evari kosam / background? | Context tells AI **level and situation** |
| **Constraints** | Em rules / limits? | Constraints **control** AI behaviour |
| **Output** | Answer ela kanipinchali? | Format gives **shape** to the output |

---

## 7. Zero-shot, One-shot and Few-shot Prompts

Ee 3 names lo **"shot" ante = example**.
Prompt lo AI ki **enni examples** isthunnam anedi base chesukoni ee names vachayi.

| Type | Examples enni? | Simple ga |
|---|---|---|
| **Zero-shot** | 0 examples | Direct ga adagadam |
| **One-shot** | 1 example | Okka example chupinchi, same la cheyyamani adagadam |
| **Few-shot** | 2 or more examples | Konni examples chupinchi, pattern nerpinchi adagadam |

---

### 7.1 Zero-shot Prompting 🎯

**Direct asking. No examples.**

AI ki em example ivvakunda, direct ga question adugutham. Idi **most basic** and **most used** prompting style — manam daily ChatGPT lo adigedi almost antha zero-shot ey.

#### Example

```
Explain Python
```

Inka konni:
```
Explain Java
What is OOPS?
Write a poem on rain
```

👉 Ikkada AI ki "ilaa answer ivvu" ani em sample ivvaledu. Just question matrame.

#### Zero-shot use chesinappudu AI em chestundi? 🤔

1. **AI looks at your words** — mee prompt lo unna words ni chadutundi
2. **AI uses past training data** — training time lo nerchukunna knowledge ni use chestundi
3. **AI predicts best possible answer** — tanaki "best" anipinche answer ni predict chesi istundi

Ante — answer **ela undali** anedi purthiga AI decide chestundi. Manam em control cheyyam.

#### Analogy — Hotel lo "edaina tiffin pettandi" ani cheppadam 🍽️

Waiter ki "edaina tiffin pettandi" ani cheppithe — atanu tanaki thochindi (idli / dosa / upma) testadu.
Food vastundi, kani **meeru anukunnade** vastundani guarantee ledu. Ade zero-shot.

#### Zero-shot eppudu saripothundi? ✅

1. **You want quick help** — fast ga oka answer kavali
2. **You are exploring a topic** — kotha topic nerchukuntunnaru, basic idea kavali
3. **Format does not matter** — answer ye shape lo vachina parledu

> **zero-shot = speed** ⚡

#### Limitations of Zero-shot ❌

| Limitation | Meaning | Example |
|---|---|---|
| **1. Output variation** | Same prompt ni 2 sarlu adigithe, 2 different answers vasthayi | "Explain Python" → okasari 3 lines, inkosari 3 paragraphs |
| **2. No style control** | Tone, length, format manam decide cheyyaledu — AI ishtam | Formal ga kavali, kani casual ga vachindi |
| **3. Not reusable** | Answer shape fixed kaadu, so app / code lo repeat ga use cheyyalem | Daily 100 product descriptions kavali → prathi okkati different shape lo vastundi |

> **Note:** Zero-shot is **good for learning**, **not good for production**.

👉 Production ante — real app lo, customers kosam, prathi sari **same format** lo answer raavali. Zero-shot lo adi guarantee ledu.

---

### 7.2 One-shot Prompting ☝️

**You give one example → then ask AI to do the same task → AI follows the same pattern and style.**

Okka example chupisthe chalu — AI daanni chusi "oh, ilaa kavala" ani artham chesukoni, same pattern lo answer istundi.

> **One example = direction to AI** 🧭

#### Example

```
Explain a programming language in this format:

Language: Python
Type: High-level, interpreted
Used for: AI/ML, Data Science, Automation
One line: Easy to read, beginner-friendly language.

Now do the same for Java.
```

**AI Output (sample):**

```
Language: Java
Type: High-level, compiled (runs on JVM)
Used for: Enterprise apps, Android, Backend
One line: Write once, run anywhere — strong and stable language.
```

👉 Gamaninchandi — manam "4 lines lo ivvu, ee labels use cheyyi" ani separate ga cheppaledu. **Example chusi AI ye artham chesukundi.**

#### Example nundi AI em nerchukuntundi? 🤔

> **Note:** From the provided example, AI understands the expected **format**, **tone** and **structure**.

| AI nerchukunedi | Meaning | Paina example lo |
|---|---|---|
| **Format** | Answer ye shape lo undali | "Label: value" lines |
| **Tone** | Ela matladali (formal / casual / funny) | Short, simple, neutral |
| **Structure** | Order, length, enni parts | 4 lines, same order lo |

#### Analogy — Tailor ki old shirt chupinchadam 👕

Tailor ki 10 measurements cheppe badulu, **"ee shirt laage kuttandi"** ani oka old shirt isthe — atanu daanni chusi same size, same style lo kudtadu.
Old shirt = one example. Ade one-shot.

#### One-shot eppudu use cheyyali? ✅

**You want the same pattern again and again.**

Prathi sari answer **same pattern** lo raavali anukunnappudu one-shot use cheyyandi. Examples:

| Use case | Endhuku one-shot? |
|---|---|
| **Notes** | Prathi topic notes same headings tho (Definition → Example → Key points) raavali |
| **Quizzes** | Prathi question same shape lo — Question, 4 options, Answer |
| **Emails** | Prathi email same structure — Greeting, body, closing |
| **Captions** | Instagram captions anni same style lo — short line + emoji + hashtags |

> **Wherever consistency is required, one-shot is best.** ✅

Inka konni situations:
- Oka **specific format** kavali kani daanni words lo explain cheyyadam kashtam
- Answer ki oka **fixed shape** kavali (e.g., labels, short lines)
- Zero-shot lo output prathi sari maaripothundi — konchem control kavali

#### Interview Q&A 🎤

**Q. What is one-shot prompting?**

**A.** One-shot prompting means giving **one example** so AI follows the **same style and structure**.

(Simple ga: okka sample chupinchi, "ilaage cheyyi" ani cheppadam.)

#### One-shot limitation ⚠️

Okka example matrame unte — AI aa example ni **too much copy** cheyyochu (same words, same length).
Or pattern lo edi important, edi coincidence ani AI ki clear ga teliyakapovachu. Deeniki solution → **Few-shot**.

---

### 7.3 Few-shot Prompting ✌️

**You give 2 or more examples → AI finds the common pattern → then does the new task in the same pattern.**

Konni examples (usually **2 to 5**) isthe, AI anni examples lo unna **common pattern** ni pattukuntundi. Okka example kanna ekkuva clarity vastundi.

> **More examples = clear pattern = consistent output** 🎯

#### Example 1 — Sentiment classification (review positive aa negative aa)

```
Classify the sentiment of each review.

Review: "Food was tasty and service was fast."
Sentiment: Positive

Review: "Very late delivery, food was cold."
Sentiment: Negative

Review: "Price is okay, taste is average."
Sentiment: Neutral

Review: "Worst experience, never ordering again."
Sentiment:
```

**AI Output:**

```
Negative
```

👉 AI ki "Positive / Negative / Neutral — ee 3 lo okkate word ivvu" ani manam cheppaledu. **3 examples chusi** AI ye artham chesukundi — okka word matrame ivvali, ee 3 labels lone ivvali.

#### Example 2 — Product description (same style lo)

```
Write a short product line like these:

Product: Water bottle
Line: Stay cool, stay hydrated — anywhere you go. 💧

Product: Backpack
Line: Carry your world, light on your shoulders. 🎒

Product: Headphones
Line:
```

**AI Output:**

```
Your music, your world — no noise allowed. 🎧
```

👉 Short line, catchy tone, chivara emoji — anni examples lo unna pattern ni AI follow chesindi.

#### Example 3 — Product Description (E-commerce) 🛒

```
Example 1:
Product: Water Bottle
Description: Leak-proof bottle, easy to carry, good for daily use.

Example 2:
Product: Laptop Bag
Description: Strong bag with multiple pockets, suitable for office.

Now write Description for
Product: Wireless Mouse
```

**AI Output:**

```
Description: Smooth wireless mouse, easy to connect, perfect for work and home.
```

👉 AI 2 examples nundi ee pattern nerchukundi:

| Pattern | Examples lo | AI output lo |
|---|---|---|
| **Length** | Okka short line | Okka short line ✅ |
| **Structure** | Feature, feature, "good for / suitable for" use | Smooth, easy to connect, "perfect for" use ✅ |
| **Format** | `Description:` tho start | `Description:` tho start ✅ |
| **Tone** | Simple, e-commerce style | Simple, e-commerce style ✅ |

💡 Real e-commerce sites lo **vandala products** ki ilaane few-shot tho descriptions generate chestaru — anni products ki **same style** lo vastayi.

<details>
<summary>📸 Class notes screenshot</summary>

![Few-shot eg2 — Product description (E-commerce): water bottle, laptop bag examples, now write description for wireless mouse](images/prompt-few-shot-product-description-ecommerce.png)

</details>

#### Analogy — Kotha employee ki training 👨‍💼

Office lo kotha employee ki **okka** sample report chupisthe — konchem doubt untundi.
**3–4 sample reports** chupisthe — "oh, prathi report lo ivi untayi, ee order lo untayi" ani clear ga artham avtundi. Ade few-shot.

#### Few-shot eppudu use cheyyali? ✅

- **Production apps** — prathi sari **same format** lo answer kavali
- **Classification** — labels fix (Positive/Negative, Spam/Not spam)
- **Data extraction** — text nundi name, phone, email laantivi same shape lo theeyali
- Mee **own style / brand tone** lo AI rayali

#### Few-shot tips 💡

1. **Examples variety ga undali** — anni okela unte AI ki full pattern ardham kaadu (paina sentiment example lo Positive, Negative, Neutral — moodu chupinchamu)
2. **Format same ga undali** — prathi example lo same labels, same order
3. **2–5 examples saripothayi** — chala ekkuva isthe prompt long avtundi, cost perugutundi
4. **Chivara blank vadileyandi** — "Sentiment:" laaga open ga vadilesthe, AI exactly akkada nundi continue chestundi

#### Few-shot ante simple ga 🧩

1. **You give 2 to 5 examples** — manam AI ki 2 nundi 5 samples istam
2. **AI learns the pattern** — AI anni examples lo common ga unna rule ni pattukuntundi
3. **AI applies the same logic to new input** — kotha input ki ade rule apply chesi answer istundi

#### Why 2–5 examples work best? 🤔

**Okka example (1) saripodu — enduku?**

- Okka example lo **edi rule, edi coincidence** anedi AI ki teliyadu.
- Example: okkate review `"Food was tasty" → Positive` isthe — AI ki "Positive maatrame answer aa? Negative kuda unda? Neutral unda?" ani teliyadu.
- AI aa okka example ni **blind ga copy** chese chance undi (same length, same words).

**2+ examples isthe em avtundi?**

- AI examples ni **compare** chestundi — **anni lo same ga unnadi = pattern**, **maaredi = input** ani artham chesukuntundi.
- Positive, Negative, Neutral — prati label ki okka example isthe, **answer options anni** AI ki telustayi.
- So pattern **clear** avtundi → output **consistent** ga vastundi. ✅

**5 kanna ekkuva enduku vaddu?**

- 2–5 tho ne pattern clear ga artham avtundi — inka ekkuva isthe **extra benefit chala takkuva** (diminishing returns).
- Prompt **chala long** avtundi → **tokens ekkuva → cost ekkuva, speed takkuva**.
- Ekkuva examples lo okkati tappu unna / mismatch unna — AI **confuse** avtundi.
- AI examples ni **over-copy** cheyyadam modalu pedutundi — kotha input ki flexible ga think cheyyadu.

```
1 example     → direction maatrame — pattern clear kaadu   ⚠️
2–5 examples  → pattern clear + prompt short               ✅ Best
5+ examples   → konchem better, kaani long + costly        ❌
```

👉 **Rule of thumb:** prati **type / label ki kanisam okka example** ivvandi, motham **2–5** lo unchandi.

<details>
<summary>📸 Class notes screenshot</summary>

![Few shot prompting means — you give 2 to 5 examples, AI learns the pattern, AI applies the same logic to new input. Why 2-5 examples work best](images/prompt-few-shot-2-to-5-examples.png)

</details>

---

### 7.4 Zero vs One vs Few — Side-by-side ⚖️

Same task — **"Python ni explain cheyyi"** — 3 styles lo:

**Zero-shot:**
```
Explain Python.
```
→ AI ishtam vachinattu (length, format random).

**One-shot:**
```
Language: Java
One line: Write once, run anywhere.

Now do the same for Python.
```
→ Same 2-line format lo vastundi.

**Few-shot:**
```
Language: Java
One line: Write once, run anywhere.

Language: C
One line: Fast, close to hardware, the mother of languages.

Language: JavaScript
One line: The language that makes websites come alive.

Language: Python
One line:
```
→ Pakka same format, same tone, consistent ga vastundi.

| Feature | Zero-shot | One-shot | Few-shot |
|---|---|---|---|
| **Examples** | 0 | 1 | 2+ |
| **Speed to write** | Fastest ⚡ | Medium | Slow (examples rayali) |
| **Format control** | None ❌ | Some 🟡 | Strong ✅ |
| **Output consistency** | Low | Medium | High |
| **Best for** | Learning, quick doubts | Simple fixed format | Production, classification |
| **One-line** | zero-shot = speed | one example = direction | many examples = pattern |

### 7.5 Fine-tuning vs Few-shot Prompting 🧠 vs ✌️

Rendu kuda AI ki **mana pattern / style nerpinchadaniki** use chestam — kaani **pani chese vidhanam** completely different.

> **Few-shot = prompt lo examples ichi temporary ga nerpinchadam.**
> **Fine-tuning = vandala / velala examples tho model ne retrain chesi permanent ga nerpinchadam.**

#### Few-shot Prompting ✌️

- Examples **prompt lone** istam (2–5).
- Model **maaradu** — same model, prati request lo examples chusi pattern follow chestundi.
- Next chat / next request lo examples ivvakapothe — AI **marchipotundi**.
- Training, GPU, data preparation — **emi avasaram ledu**. 2 minutes lo ready.

#### Fine-tuning 🧠

- **Vandala nundi velala examples** (input → expected output pairs) tho dataset prepare chestam.
- Aa data tho **model ne malli train** chestam — model weights (lopala numbers) maaratayi.
- Kotha model ki pattern **permanent ga** gurtuntundi — prompt lo examples ivvalsina avasaram ledu.
- **Time, data, cost, technical knowledge** — anni kavali.

#### Analogy — Recipe chupinchadam vs Cooking course 🍳

| | Few-shot | Fine-tuning |
|---|---|---|
| **Analogy** | Cook ki 3 sample plates chupinchi "ilaa cheyyi" ani cheppadam | Cook ni 3 nelalu cooking course ki pampadam |
| **Result** | Ee roju ade style lo chestadu | Eppatiki aa style lo ne chestadu |
| **Repeat** | Prati roju samples malli chupinchali | Okasari nerchukunte chaalu |

#### Example — Customer support reply (company style lo)

**Few-shot way:**
```
Reply to customer complaints in our company style.

Complaint: My order is late.
Reply: Sorry for the delay! 🙏 Your order is on the way and will reach you by tomorrow.

Complaint: I got the wrong size.
Reply: Sorry for the trouble! 🙏 We'll pick it up and send the correct size free of cost.

Complaint: Payment failed but money was deducted.
Reply:
```
👉 Prati request lo ee examples pampali.

**Fine-tuning way:**
```
1. 5,000 old complaints + company replies collect cheyyali   (dataset)
2. Aa data tho model ni train cheyyali                         (fine-tuning job)
3. Kotha "fine-tuned model" vastundi
4. Ippudu just:  "Payment failed but money was deducted."
   → Company style reply automatic ga vastundi — examples avasaram ledu ✅
```

#### Side-by-side Comparison ⚖️

| Feature | Few-shot Prompting | Fine-tuning |
|---|---|---|
| **Examples enni?** | 2–5 | Hundreds to thousands |
| **Examples ekkada?** | Prompt lo | Training dataset lo |
| **Model maarutunda?** | ❌ No — same model | ✅ Yes — model weights update |
| **Memory** | Temporary (aa request ki maatrame) | Permanent |
| **Setup time** | Minutes ⚡ | Hours to days |
| **Cost** | Free to start (konchem extra tokens) | Training cost + data preparation |
| **Skill kavala?** | Prompt raayadam vasthe chaalu | ML / data knowledge kavali |
| **Prompt size** | Long (examples valla) | Short (examples avasaram ledu) |
| **Change cheyyadam** | Easy — examples maarchu | Hard — malli train cheyyali |
| **Best for** | Quick tasks, prototypes, small apps | Large scale, very specific domain/style |

#### Eppudu edi vaadali? 🎯

```
Start with Zero-shot
      ↓  output saripoledu?
Try Few-shot (2–5 examples)
      ↓  inka saripoledu? / lakhs of requests? / prompt chala long avtunda?
Then think about Fine-tuning
```

- **Few-shot first** — 90% cases lo few-shot + manchi prompt (RTC CO) saripotundi.
- **Fine-tuning** eppudu ante:
  - Few-shot tho kuda output **consistent ga raavatledu**
  - Chala **specific domain** (medical, legal, company internal language)
  - **Lakhs of requests** — prati request lo examples pampithe tokens cost chala perugutundi
  - Mee daggara **manchi quality data** (vandala examples) already undi

💡 **Fine-tuning vs RAG:** fine-tuning model ki **style / behaviour** nerpistundi. Kotha **facts / documents** AI ki ivvali ante — RAG better (documents ni prompt lo pettadam).

#### Key Points 📝

1. Rendu **pattern nerpinchadaniki** — few-shot **prompt lo**, fine-tuning **model lo**.
2. Few-shot = **temporary, fast, cheap, easy to change**.
3. Fine-tuning = **permanent, slow, costly, needs lots of data**.
4. Eppudu **few-shot tho start** cheyyandi — saripoka pothe ne fine-tuning.

### One-line Summary (Gurthupettukondi) 🧠

```
Zero-shot  ===>  Asking AI without any example
One-shot   ===>  Guiding AI with one example
Few-shot   ===>  AI understands deeply with our provided multiple examples
```

- **Zero-shot** → Example lekunda direct ga adagadam
- **One-shot** → Okka example tho AI ki daari chupinchadam (guide cheyyadam)
- **Few-shot** → Multiple examples isthe AI pattern ni **deep ga** artham chesukuntundi

### Key Points 📝

- **Shot = example.** Zero = 0, One = 1, Few = 2+
- **Zero-shot** → direct question, AI training data meeda predict chestundi. Fast, kani output maaruthundi. Learning ki ok, production ki kaadu.
- **One-shot** → okka example = direction. AI format, tone, structure nerchukuntundi.
- **Few-shot** → konni examples = clear pattern. Production lo consistent output kosam best.
- Few-shot ni **RTC CO** tho kalipi kuda use cheyyochu — Role, Task, Context cheppi, chivara examples isthe inka better output vastundi.

---

## 8. Tone — How should AI sound? 🎙️

![4 common tones we use: Friendly, Professional, Funny, Strict](images/prompt-tone-4-common-tones.png)

> **Tone = AI answer ye feeling / mood / attitude lo matladali ani cheppadam.**
> **Same content, different tone → reader ki completely different feel vastundi.**

- Content (em cheppali) same ga undochhu, kaani **ela cheppali** anedi tone decide chestundi.
- Tone cheppakapothe AI default ga **neutral / konchem formal** tone lo raastundi.
- RTC CO lo tone ni **Constraints** lo add cheyyochhu (`Use a friendly tone`), leda **Role** dwara indirect ga ivvochhu ("Act as a strict teacher").

### 4 Common Tones we use

| # | Tone | Feel (simple ga) | Ekkada use cheyyali | Prompt lo ela cheppali |
|---|---|---|---|---|
| 1 | **Friendly** | Warm, casual, close friend laaga matladadam | Friends ki messages, beginners ki explanation, social media posts | `Use a friendly tone.` |
| 2 | **Professional** | Polite, formal, respectful, to-the-point | Office emails, resume, manager / client communication, reports | `Use a professional tone.` |
| 3 | **Funny** | Jokes, light-hearted, humour tho | Birthday wishes, party invites, fun captions, kids content | `Make it funny.` / `Use a humorous tone.` |
| 4 | **Strict** | Direct, serious, firm — no sugar-coating | Rules / warnings, discipline, honest feedback, strict teacher / reviewer | `Use a strict tone.` / `Be direct and firm.` |

### Example — Same task, 4 different tones

**Task:** Remind a team member to submit the report by tomorrow.

| Tone | Prompt | AI Output (sample) |
|---|---|---|
| **Friendly** | `Write a message reminding my teammate to submit the report by tomorrow. Use a friendly tone.` | "Hey Ravi! 😊 Just a small reminder — report ni repu lopu pampinchu. Thanks a lot!" |
| **Professional** | `... Use a professional tone.` | "Hi Ravi, this is a reminder to kindly submit the report by tomorrow. Please let me know if you need any support." |
| **Funny** | `... Make it funny.` | "Ravi, the report is missing you more than I miss weekends 😄 Please send it by tomorrow before it files a complaint!" |
| **Strict** | `... Use a strict tone.` | "Ravi, the report must be submitted by tomorrow. No further extensions will be given." |

👉 Content same — "report repu lopu submit cheyyi". Kaani tone maarchagane message feel **poortiga maaripoyindi**.

### Wrong tone use chesthe em avtundi? ⚠️

| Situation | Wrong tone | Problem |
|---|---|---|
| Manager ki leave email | Funny | Unprofessional ga kanipistundi — serious ga teesukoru |
| Best friend ki birthday wish | Strict | Cold ga, robot laaga untundi |
| Client complaint reply | Friendly (too casual) | Respect ledu anipistundi |
| Safety rules notice | Funny | Seriousness poyi, evaru follow avvaru |

👉 **Audience + Situation chusi tone select cheyyali.** (Section 6.3 Context tho direct link.)

### Full Example — RTC CO + Tone

```
Act as an HR manager.                                         ← Role
Write a welcome email to a new employee.                      ← Task
The employee is a fresher joining our IT team on Monday.      ← Context
Use a friendly but professional tone, maximum 100 words.      ← Constraints (Tone ikkada)
Give Subject line first, then email body.                     ← Output
```

💡 **Tip:** Tones ni mix cheyyochhu — `friendly but professional`, `funny but respectful`, `strict but polite`.

### Key Points 📝

1. **Tone = AI answer ela sound avvali** (feeling / attitude).
2. 4 common tones: **Friendly, Professional, Funny, Strict**.
3. Same content + different tone → completely different message.
4. Tone ni **Audience + Situation** chusi select cheyyali — wrong tone → wrong impression.
5. RTC CO lo tone ni **Constraints** lo (leda Role dwara) add cheyyandi.

---

## 9. Length Control — How big should the answer be? 📏

> **Length Control = answer entha pedda ga undalo manam AI ki cheppadam.**
> Manam decide chestam: **Short / Medium / Detailed (Long)**.

| Length | Used for | Example prompt |
|---|---|---|
| **1. Short** | Quick revision, interviews, summaries | `Explain Java in 2 lines.` |
| **2. Medium** | Learning, notes, normal explanation | `Explain Java in 200 words.` |
| **3. Long / Detailed** | Deep understanding, teaching, documentation | `Explain Java in detail with examples.` |

💡 Length cheppe ways: **lines** (`in 2 lines`), **words** (`in 200 words`), **points** (`in 5 points`), leda **detail level** (`in detail with examples`).

### Note — Length cheppakapothe? ⚠️

- Length mention cheyyakapothe **AI guess chestundi**.
- Guess valla answer **too long** leda **too short** ravochhu — mana requirement fulfill avvakapovachhu.
- So **always control length.**

```
if length is defined:
    AI controls answer size     ✅
else:
    AI gives random size        ❌
```

👉 RTC CO lo length ni **Constraints** lo add cheyyandi (`max 100 words`, `in 5 points`).

### Example — Step-by-step + Length Control 🪜

```
Explain for loop in Python        ← Task
Audience: beginner                ← Context
Explain step by step              ← Output format (steps)
Each step in 2 lines only.        ← Length control (per step)
```

👉 Step-by-step tho **structure** vastundi, "2 lines only" tho prati step **short & clear** ga untundi — beginner ki easy ga artham avtundi. Length ni **whole answer ki** kaakunda **prati step ki** kuda pettochhu.

<details>
<summary>📸 Class notes screenshots</summary>

![Length control — short: quick revision, interviews, summaries](images/prompt-length-1-short.png)
![Length control — medium: learning, notes, normal explanation](images/prompt-length-2-medium.png)
![Length control — long/detailed: deep understanding, teaching, documentation](images/prompt-length-3-long.png)
![Note — if we don't mention length, AI will guess. Always control length.](images/prompt-length-4-note-always-control.png)
![Example — step-by-step + length control: explain for loop in Python, beginner, each step in 2 lines](images/prompt-length-5-step-by-step-example.png)

</details>

---

## 10. "Only output this" Control — Stop AI from talking extra 🤐

> **By default AI extra maatladutundi** — "Sure! Here's your answer...", explanation, summary, "Hope this helps!" laantivi add chestundi.
> Manaki **only answer** kavali ante, adi **stop cheyyali**. Daaniki ee control use chestam.

### Idi AI ki em cheptundi?

- ✅ **Give only required format** — adigina format lo matrame ivvu
- ❌ **Do not add explanation** — explanation vaddu
- ❌ **Do not add greeting** — "Sure!", "Hello!" laantivi vaddu
- ❌ **Do not add summary** — chivarlo summary vaddu

### Useful Controls (Copy chesukondi) 📋

```
Reply only with output
Do not add explanation
No greetings
No summary
```

### Example — Control lekunda vs control tho

**❌ Without control:**
```
Prompt: Translate "Good morning" to Telugu.

AI: Sure! Here's the translation you asked for:
    "Shubhodayam"
    This is a common way to greet someone in the morning in Telugu.
    Hope this helps! 😊
```

**✅ With control:**
```
Prompt: Translate "Good morning" to Telugu.
        Reply only with output. No explanation, no greetings.

AI: Shubhodayam
```

👉 Second answer **clean** ga undi — direct ga copy-paste cheyyochhu.

### Eppudu use cheyyali? 🎯

| Situation | Enduku |
|---|---|
| Code / JSON / SQL kavali | Extra text unte code run avvadu / parse avvadu |
| Translation, rewrite | Direct ga copy-paste cheyyadaniki |
| Apps lo AI output use chesetappudu | Program ki clean output kavali |
| Quick answers (one word / one line) | Time waste avvakunda |

👉 RTC CO lo ee control ni **Constraints** lo (leda **Output** part lo) add cheyyandi.

<details>
<summary>📸 Class notes screenshot</summary>

![Only output this control — reply only with output, no explanation, no greetings, no summary](images/prompt-only-output-control.png)

</details>

---

## 11. Reusable Prompt — Okasari raasi, malli malli vaadu ♻️

> **Reusable Prompt = oka fixed prompt template, andulo maare parts ni `{placeholders}` ga pettadam.**
> Prati saari kotha prompt raayakunda, **template same** — only **values maarchi** use chestam.

### Enduku kavali? 🤔

- Same type pani malli malli chesetappudu (emails, notes, code review...) **time save** avtundi.
- Prati saari **same quality & same format** lo answer vastundi — **consistent** ga untundi.
- Team lo andaru **same template** use cheyyochhu.
- Okasari baaga test chesina prompt ni **improve chesi** reuse cheyyochhu.

### Normal Prompt vs Reusable Prompt

| Normal Prompt | Reusable Prompt |
|---|---|
| Prati saari kotha ga raayali | Okasari raasi, malli malli vaadali |
| Values prompt lo fixed (hardcoded) | Values `{placeholders}` lo |
| Okkosari okko format lo answer | Prati saari same format |
| One-time use | Many-time use |

### Ela build cheyyali? 🛠️

1. Manchi prompt raayandi — **RTC CO + Tone + Length + Only output** use chesi.
2. Prati saari **maare parts** gurtinchandi (topic, audience, words...).
3. Vaatini `{topic}`, `{audience}` laanti **placeholders** tho replace cheyyandi.
4. Template ni save chesukondi — use chesetappudu values fill cheyyandi.

### Example — Reusable Template 📋

```
Act as a {role}.                                   ← Role
Explain {topic}.                                   ← Task
Audience: {audience}.                              ← Context
Use a {tone} tone, maximum {length} words.         ← Constraints (Tone + Length)
Give the answer as {format}.                       ← Output
Reply only with output. No greetings, no summary.  ← Only output control
```

**Use 1:** `role = Python teacher`, `topic = for loop`, `audience = beginners`, `tone = friendly`, `length = 100`, `format = 5 bullet points`

**Use 2:** `role = Senior Java developer`, `topic = multithreading`, `audience = interview candidates`, `tone = professional`, `length = 200`, `format = a table`

👉 **Template same** — values maatrame maaripoyayi. Rendu answers kuda same structure lo, clean ga vastayi.

### Code lo Reusable Prompt (Python) 🐍

```python
# Idi reusable template — {placeholders} tho
template = """Act as a {role}.
Explain {topic}.
Audience: {audience}.
Use a {tone} tone, maximum {length} words.
Reply only with output."""

# Values fill chesi final prompt tayaru chestundi
prompt = template.format(role="Python teacher", topic="for loop",
                         audience="beginners", tone="friendly", length=100)

# Final prompt print chestundi — idi AI ki pampistam
print(prompt)
```

💡 LangChain lo ide concept ni **`PromptTemplate` / `ChatPromptTemplate`** antaru — real apps lo prompts anni ila reusable templates gaane untayi.

### Key Points 📝

1. **Reusable prompt = template + `{placeholders}`** — maare parts maatrame maarchali.
2. **Time save** + **consistent output** + **team lo share** cheyyochhu.
3. Best reusable prompt = **RTC CO + Tone + Length + Only output** anni kalipi.
4. Code lo `str.format()` / LangChain `PromptTemplate` tho reuse chestam.

---

## 12. Why Small Words Change Big Output 🔍

> **Prompt lo okka chinna word add chesina / maarchina, AI output motham maaripotundi.**
> `only`, `exactly`, `do not`, numbers (`1 kg`) laanti chinna words — **big control** istayi.

### Real-life Example — Market ki pampadam 🧅

Manam evarinaina market ki pampistunnam anukondi:

| Instruction | Em teestaru? | Control |
|---|---|---|
| `Bring vegetables` | Edaina — tomato, potato, onion... vaalla ishtam | ❌ Very low |
| `Bring only onions` | Onions maatrame — kaani entha? 1 kg? 5 kg? | ⚠️ Medium |
| `Bring only onions, do not bring anything else.` | Onions maatrame, vere emi teeyaru — quantity inka guess | ✅ High |
| `Bring exactly 1 kg onions.` | Correct ga 1 kg onions | ✅✅ Full control |

👉 Prati step lo **chinna words add chesam** — `only`, `do not ... anything else`, `exactly 1 kg` — kaani result **chala clear** ayyindi.

### AI ki kuda same rule 🤖

| Prompt | AI output |
|---|---|
| `Give Python topics.` | Random number of topics, random format |
| `Give only 5 Python topics.` | 5 topics — kaani extra explanation ravochhu |
| `Give only 5 Python topics, do not add explanation.` | 5 topic names maatrame |
| `Give exactly 5 Python topics for beginners, as a numbered list.` | Correct ga 5, beginner level, numbered list ✅ |

### Power Words — Gurtupettukondi 💪

| Word | Em chestundi |
|---|---|
| `only` | Scope ni limit chestundi — adigindi maatrame |
| `exactly` | Correct number / amount fix chestundi |
| `do not` / `don't` | Vaddu ani clear ga cheptundi (extra stop) |
| `maximum` / `at least` | Upper / lower limit pedutundi |
| Numbers (`5`, `100 words`, `1 kg`) | Guess ni teeseesi, fixed value istundi |
| `for beginners` / `for experts` | Level ni maarustundi |

### Key Points 📝

1. **Chinna words = Big control.** Vague prompt → random output; precise words → exact output.
2. `only`, `exactly`, `do not`, numbers — ivi **guess ni tagginchi** AI ni correct direction lo pedatayi.
3. Prompt raasaka okasari chudandi: *"Ikkada AI guess cheyyalsina chotu emaina unda?"* — unte, oka chinna word tho fix cheyyandi.

<details>
<summary>📸 Class notes screenshot</summary>

![Why small words change big output — bring vegetables, bring only onions, do not bring anything else, bring exactly 1 kg onions](images/prompt-small-words-big-output.png)

</details>

---

## 13. Role vs Persona vs Tone 🎭

> Ee 3 confuse avvadam common — kaani prati okkati **different question** ki answer istundi.
> **Role = Em job? · Persona = Aa job lo ela behave chestaru? · Tone = Maatalu ela sound avtayi?**

### 13.1 Role — What is the job? 👔

> **Role means job.** AI ye **job / position** lo undi answer ivvali.

**Examples:** Teacher, HR, Interviewer, Analyst

👉 **Role answers ===> What is the job?**

(Detail kosam Section 6.1 Role chudandi.)

### 13.2 Persona — How does this role behave? 🧑‍🏫

> **Persona means behaviour style.** Same role ni **different personalities** tho play cheyyochhu.

**Example — Teacher role can be:**

| Persona | Ela behave chestaru? |
|---|---|
| **Friendly teacher** | Navvuthu, easy ga, friend laaga explain chestaru |
| **Strict teacher** | Rules, discipline — direct ga, extra maatalu levu |
| **Motivational teacher** | "Nuvvu cheyagalav!" — encourage chesthu nerpistaru |
| **Funny teacher** | Jokes, fun examples tho nerpistaru |

👉 **Persona answers ===> How does this role behave?**

Role **same (Teacher)** — kaani persona maarithe **explain chese vidhanam, examples, attitude** anni maaripotayi.

#### Persona Formula 🧪

> **Persona = Behaviour + Depth + Attitude**

Persona ante just "friendly" leda "strict" ane okka word kaadu — **3 parts kalisi** oka complete personality avtundi:

| Part | Meaning | Check questions (class notes) | Examples |
|---|---|---|---|
| **1. Behaviour** | Ela act chestaru / ela maatladataru | Is AI **strict**? **friendly**? **funny**? | Friendly, strict, funny, patient, calm |
| **2. Depth** | Answer entha short / entha detailed ga untundi | Does AI give a **short answer**? Or a **detailed explanation**? | 2-line answer, 5 points, full explanation with examples |
| **3. Attitude** | Learner / user patla mindset | Does AI **challenge**? **Encourage**? **Criticize**? **Support**? | Challenging, encouraging, critical, supportive |

**1. Behaviour — Ela act chestaru? 🎭**

> *Is AI strict? Is AI friendly? Is AI funny?*

- **Strict** → direct ga, rules tho, extra maatalu levu.
- **Friendly** → navvuthu, casual ga, emojis tho, friend laaga.
- **Funny** → jokes, fun examples tho explain chestundi.
- Behaviour = persona ki **outside look** — maatalu, style.

**2. Depth — Entha detail ga? 📏**

> *Does AI give short answer? Or detailed explanation?*

- **Short** → 2–3 lines, direct point — quick revision, interviews ki.
- **Medium** → main points + chinna example — normal learning ki.
- **Detailed** → step-by-step, examples, why/how anni — deep understanding ki.
- Depth ki **knowledge level** kuda link untundi: school teacher → simple basics; senior engineer → internals, edge cases.
- (Section 9 Length Control tho direct link — depth = answer size + entha lothu ga velthundi.)

**3. Attitude — Mindset enti? 💭**

> *Does AI challenge? Encourage? Criticize? Supportive?*

- **Challenge** → "Nuvve try cheyyi, hint istanu" — answer direct ga ivvadu, think cheyyistundi.
- **Encourage** → "Good try! Ikkada konchem maarchu" — mistakes ni positive ga chustundi.
- **Criticize** → "Ee code lo 3 problems unnayi" — tappulni direct ga point out chestundi.
- **Supportive** → "Parledu, kalisi chuddam" — patience tho, step by step help chestundi.
- Attitude = learner ni **ela treat chestundi** — challenge aa, encourage aa, correction aa, support aa.

#### Same Role (Teacher), 3 parts maarchi chuddam 🔄

| Persona | Behaviour | Depth | Attitude |
|---|---|---|---|
| Friendly school teacher | Friendly, casual | Basic | Encouraging |
| Strict college professor | Formal, direct | Intermediate–deep | Critical |
| Senior mentor | Calm, patient | Expert | Challenging (makes you think) |

#### Prompt lo ela use cheyyali? ✍️

```
Act as a friendly coding mentor.                  ← Behaviour (friendly)
Explain at a beginner level, no jargon.           ← Depth (basic)
Encourage me and point out mistakes gently.       ← Attitude (encouraging)
Explain Python lists.                             ← Task
```

👉 Okka word (`friendly`) kanna — **behaviour + depth + attitude** moodu cheppithe AI ki persona **complete** ga artham avtundi, output **exact** ga vastundi.

💡 **Tone ekkada?** Tone = behaviour lo oka **chinna part** (voice feeling). Persona = Behaviour + Depth + Attitude — anduke **persona is bigger, tone is smaller layer**.

### 13.3 Tone — Voice feeling 🎙️

> **Tone means voice feeling** — maatalu vinnappudu / chadivinappudu **ela anipistayi**.

**Examples:** polite, serious, encouraging

(Detail kosam Section 8 Tone chudandi.)

### Persona vs Tone — Difference enti? 🤔

> **Tone is smaller layer. Persona is bigger behaviour identity.**

- **Tone** = only **words ela sound avtayi** (polite / serious / encouraging) — chinna layer.
- **Persona** = motham **behaviour identity** — ela think chestaru, ela explain chestaru, em examples istaru, ela react chestaru, **plus** tone kuda.
- Oka persona lo tone **already include** ayi untundi. Example: **Motivational teacher** persona → tone automatic ga **encouraging** untundi.

### 3 Layers — Picture laaga 🧅

```
┌───────────────────────────────────────┐
│ ROLE     → What is the job?           │   Teacher
│  ┌─────────────────────────────────┐  │
│  │ PERSONA → How does role behave? │  │   Motivational teacher
│  │  ┌───────────────────────────┐  │  │
│  │  │ TONE → Voice feeling      │  │  │   Encouraging
│  │  └───────────────────────────┘  │  │
│  └─────────────────────────────────┘  │
└───────────────────────────────────────┘
```

### Comparison Table ⚖️

| | Role | Persona | Tone |
|---|---|---|---|
| **Meaning** | Job | Behaviour style | Voice feeling |
| **Answers** | What is the job? | How does this role behave? | How do the words sound? |
| **Examples** | Teacher, HR, Interviewer, Analyst | Friendly / Strict / Motivational / Funny teacher | Polite, serious, encouraging |
| **Size** | Base layer | Bigger behaviour identity | Smaller layer |
| **Changes** | Knowledge & topic focus | Thinking, explaining style, attitude | Only word feeling |

### Example — Same Role, different Persona 🧪

Task: *Student exam lo fail ayyadu — teacher ga reply ivvu.*

```
Act as a teacher.                                  ← Role only
```
→ Normal, general reply.

```
Act as a strict teacher.                           ← Role + Persona
```
→ *"You did not prepare properly. Study 2 hours daily from today."*

```
Act as a motivational teacher.                     ← Role + Persona
Use an encouraging tone.                           ← Tone
```
→ *"One exam doesn't decide your future! Let's make a plan — you can definitely pass next time. 💪"*

👉 Role same — **persona + tone** maarchagane reply feeling motham maaripoyindi.

### Example — No Role vs With Role vs With Persona 🪜

Same task — **"Explain Python in simple english"** — 3 levels lo chuddam. Prati level lo AI ki **inka konchem ekkuva direction** istunnam.

#### Level 1 — No Role ❌

```
Explain Python in simple english.
```

**AI Output (sample):**
```
Python is a high-level, interpreted programming language known for its
readable syntax. It supports multiple paradigms and is used in web
development, data science, automation and AI.
```

👉 **Em jarigindi?**
- AI ki **evari laaga** maatladalo teliyadu — so **general / Wikipedia style** answer ichindi.
- "Simple english" annam kaani — `high-level`, `interpreted`, `paradigms` laanti **technical words** vachayi.
- Answer **correct** ye, kaani **beginner ki dry ga, boring ga** untundi.

#### Level 2 — With Role ✅

```
Act as a teacher.
Explain Python in simple english.
```

**AI Output (sample):**
```
Python is a programming language. A programming language is a way to give
instructions to a computer. Python is popular because its code looks
almost like normal English, so it is easy to learn. For example:
print("Hello") shows Hello on the screen.
```

👉 **Em maarindi?**
- **Role = Teacher** ichamu → AI **"nerpinchali"** ane mindset loki vachindi.
- Hard words ni **explain** chesindi ("programming language ante enti" ani cheppindi).
- Chinna example ichindi — **step by step teaching style** vachindi.
- Kaani — teacher **ela untaro** (friendly aa? strict aa?) cheppaledu, so **feeling neutral** ga undi.

#### Level 3 — With Persona ✅✅

```
Act as a friendly school teacher.        ← Persona (Role + behaviour)
Explain Python in simple english.        ← Task
Use 1 daily life example.                ← Constraint
End with 1 motivational line.            ← Output rule
```

**AI Output (sample):**
```
Hi kids! 😊 Python is a language we use to talk to computers.

Think of it like giving instructions to your mom for making tea:
"Boil water, add tea powder, add milk, add sugar." 🍵
The computer is like a helper — it does exactly what we tell it,
step by step. Python lets us write those steps in easy, English-like words.

Remember — every expert coder was once a beginner. You can do it! 🚀
```

👉 **Em maarindi?**
- **"friendly school"** ane 2 words add chesam — anthe! Kaani:
  - **Audience** automatic ga **kids / beginners** ayyaru → inka simple words.
  - **Behaviour** friendly → "Hi kids! 😊" laaga warm ga start chesindi.
- **"1 daily life example"** → tea making example — **real life tho connect** chesindi, easy ga gurtuntundi.
- **"1 motivational line"** → chivara encourage chesindi — student ki **confidence** vastundi.

#### 3 Levels Comparison ⚖️

| | No Role | With Role | With Persona |
|---|---|---|---|
| **Prompt** | Task only | Role + Task | Persona + Task + rules |
| **AI evari laaga?** | Nobody — general AI | Teacher | Friendly school teacher |
| **Words** | Technical | Simple | Very simple, kid-friendly |
| **Example** | None | Code example | Daily life example (tea 🍵) |
| **Feeling** | Dry, textbook | Neutral, teaching | Warm, friendly, motivating |
| **Beginner ki** | ❌ Hard | 🟡 OK | ✅ Best |

#### Ee example nundi lesson 🧠

```
No Role       →  AI guesses who to be           →  Generic answer
+ Role        →  AI knows WHAT JOB to do        →  Correct style (teaching)
+ Persona     →  AI knows HOW to behave in job  →  Correct style + correct feeling
```

👉 **Role answer ki "direction" istundi, Persona answer ki "personality" istundi.**
👉 Persona tho paatu **constraints** (1 example, 1 motivational line) kalipithe — output **exactly mana kaavalsinattu** vastundi. Idi Section 12 lo chusina **"small words → big output"** ki perfect example — `friendly school` ane 2 words tho motham answer maaripoyindi.

### 13.4 Domain Personas 🏢

> **Domain persona means: AI behaves like an expert from a specific field.**

Normal persona = **ela behave** cheyyali (friendly, strict...).
Domain persona = **ye field expert laaga think** cheyyali — aa field lo unna **thinking style** AI ki vastundi.

| App / Domain | Thinking style | AI em focus chestundi? |
|---|---|---|
| **Finance app** | 💰 **Financial thinking** | Money, profit/loss, risk, savings, ROI |
| **HR Tool** | 👥 **People thinking** | Employees, feelings, fairness, communication, culture |
| **Audit System** | 🔍 **Error thinking** | Mistakes, missing data, rule violations, "edi tappu?" |
| **Coaching app** | 🌱 **Growth thinking** | Improvement, goals, next steps, motivation |

#### Same question — 4 domain personas 🔄

Question: *"Our team worked 60 hours this week to finish the project."*

| Domain persona | AI reply focus |
|---|---|
| 💰 **Finance expert** | "60 hrs × team cost = overtime expense ekkuva. Budget lo impact chudali." |
| 👥 **HR expert** | "Team burnout risk undi. Rest days ivvandi, appreciate cheyyandi." |
| 🔍 **Auditor** | "Overtime records approve ayyaya? Labour rules violate ayyaya check cheyyali." |
| 🌱 **Coach** | "Great effort! Next time planning improve chesi, 60 hrs avasaram lekunda ela cheyyochho chuddam." |

👉 **Same input** — kaani prati domain persona **different angle** nundi chustundi. Anduke app ki thagga domain persona ivvali.

#### Prompt lo ela use cheyyali? ✍️

```
Act as a senior financial advisor.                       ← Domain persona (Financial thinking)
Review my monthly budget and find where I can save money. ← Task
User is a fresher earning 30,000/month.                   ← Context
Give 5 practical tips in bullet points.                   ← Output
```

```
Act as a strict auditor.                                  ← Domain persona (Error thinking) + Behaviour
Check this invoice data and list every mistake or missing field.
Do not fix — only report errors in a table.
```

💡 **Domain persona + Behaviour kalipochhu:** `friendly HR expert`, `strict auditor`, `motivational career coach` — domain **ye field** ani cheptundi, behaviour **ela** ani cheptundi.

#### Real apps lo enduku important? 🚀

- Real AI apps lo (jobpilot laanti production apps) **system prompt** lo domain persona fix chestaru.
- User ye question adiginaa — AI **aa domain expert laage** think chesi answer istundi.
- Result: answers **relevant, accurate, and app purpose ki match** avtayi.

### Interview Q&A 🎤

**Q. What is the difference between Role and Persona?**

**A.**
- **Role** defines **responsibility / job**.
- **Persona** defines **behaviour identity of the role**.

(Simple ga: Role = *"nuvvu evaru?"* (Teacher) · Persona = *"aa job lo nuvvu ela untav?"* (Strict teacher / Friendly teacher).)

### Key Points 📝

1. **Role = job** → *What is the job?* (Teacher, HR, Interviewer, Analyst)
2. **Persona = behaviour style** → *How does this role behave?* (Friendly / Strict / Motivational / Funny)
3. **Tone = voice feeling** → polite, serious, encouraging
4. **Tone is smaller layer, Persona is bigger behaviour identity** — persona lo tone include avtundi.
5. Best prompt: `Act as a {persona} {role}. Use a {tone} tone.`

<details>
<summary>📸 Class notes screenshots</summary>

![Role means job — Teacher, HR, Interviewer, Analyst. Role answers what is the job](images/prompt-role-vs-persona-1-role.png)
![Persona means behaviour style — friendly, strict, motivational, funny teacher. Persona answers how does this role behave](images/prompt-role-vs-persona-2-persona.png)
![Tone means voice feeling — polite, serious, encouraging. Tone is smaller layer, persona is bigger behaviour identity](images/prompt-role-vs-persona-3-tone.png)
![Q. What is the difference between Role and Persona? Role defines responsibility/job, persona defines behaviour identity of the role](images/prompt-role-vs-persona-4-interview-qa.png)
![No role vs with role vs with persona — explain Python in simple english, act as a teacher, act as a friendly school teacher with 1 daily life example and 1 motivational line](images/prompt-role-vs-persona-5-no-role-role-persona.png)
![Persona = Behaviour + Depth + Attitude](images/prompt-role-vs-persona-6-persona-formula.png)
![Behaviour — is AI strict, friendly, funny? Depth — short answer or detailed explanation? Attitude — does AI challenge, encourage, criticize, supportive?](images/prompt-role-vs-persona-7-behaviour-depth-attitude.png)
![Domain personas — finance app financial thinking, HR tool people thinking, audit system error thinking, coaching app growth thinking. Domain persona means AI behaves like expert from specific field](images/prompt-role-vs-persona-8-domain-personas.png)

</details>

---

## 14. Reasoning Prompts — Answer ichhe mundu think cheyyi 🧠

> **A reasoning prompt is an instruction where we tell AI: how to think before answering.**

Normal ga AI question chudagane **direct ga answer** ki jump chestundi. Simple questions ki ok — kaani **maths, logic, decisions** laanti questions lo tappu answer ravochhu.

Reasoning prompt tho manam AI ki cheptam:

```
Don't jump to the answer directly.
First understand, think and then provide answer.
```

### Advantages ✅

| # | Advantage | Enduku? |
|---|---|---|
| 1 | **Reduce mistakes** | Step by step chestundi kabatti, madhyalo tappu unte catch avtundi |
| 2 | **Improve clarity** | Answer ela vachindo steps lo kanipistundi — manaki kuda artham avtundi |
| 3 | **Make better decisions** | Anni options compare chesi, appudu decide chestundi |
| 4 | **Easy to verify** | Steps chusi, ekkada tappu jarigindo manam check cheyyochhu |

#### Analogy — Exam lo maths problem ✏️

- **Direct answer:** student mind lo calculate chesi, final number maatrame raastadu → tappu ayithe ekkada ayyindo teliyadu.
- **Step-by-step:** student prati step paper meeda raastadu → tappulu takkuva, teacher ki kuda verify cheyyadam easy.

👉 Reasoning prompt = AI ki **"rough work chesi answer ivvu"** ani cheppadam.

### Types of Reasoning Prompts 📋

| # | Type | Full form | Simple ga |
|---|---|---|---|
| 1 | **Manual CoT / CoT** | Chain of Thought | Manam steps raasi istam, AI follow chestundi |
| 2 | **Auto CoT** | Automatic Chain of Thought | "Think step by step" ani cheptam, steps AI ye create chestundi |
| 3 | **Reflection** | — | AI answer ichhaka, tana answer ni tane check chesi correct chestundi |
| 4 | **Self-consistency** | — | Same question ni multiple times solve chesi, ekkuva saarlu vachina answer teeskuntundi |
| 5 | **ToT** | Tree of Thoughts | Multiple paths (branches) lo think chesi, best path select chestundi |
| 6 | **CoH** | Chain of Hindsight | Past good/bad answers nundi nerchukoni better answer istundi |
| 7 | **GoT** | Graph of Thoughts | System / network thinking — anni parts connected ga chusi decide chestundi |
| 8 | **Step-back** | Step-Back Prompting | First general principle / big picture alochinchi, tarvata question solve chestundi |

(Prati type ni okkokkati detail ga chuddam — 14.1 nundi 14.9 varaku. Chivara **summary table** undi.)

### 14.1 Manual CoT / CoT — Chain of Thought ⛓️

> **CoT = Chain of Thought = Step-by-step thinking.**
> **Manual CoT:** manam **manually steps istam**, so AI model **force ga aa steps follow** avvalsi vastundi.

- **You personally write the thinking steps in the prompt.**
- AI ki **"ilaa think cheyyi"** ani exact ga daari chupistam — AI tana ishtam vachinattu jump avvaledu.

#### Common Manual CoT steps 🪜

```
Step 1: Understand      ← Question ni artham chesuko
Step 2: List data       ← Unna information / numbers anni list cheyyi
Step 3: Calculate       ← Kavalsina calculations cheyyi
Step 4: Compare         ← Results ni compare cheyyi
Step 5: Decide          ← Edi correct o decide cheyyi
Step 6: Final answer    ← Final answer clear ga ivvu
```

👉 Prati problem ki ee 6 steps exact ga avasaram ledu — problem ki thagga steps manam design chestam.

#### Example 1 — Which is bigger: 7/8 or 3/4? 🔢

**❌ Without CoT:**
```
Which is bigger: 7/8 or 3/4?
```
→ AI direct ga answer istundi — chala saarlu correct ye, kaani **reason chupinchadu**, konchem complex questions lo **guess chesi tappu** cheppochhu.

**✅ With Manual CoT:**
```
Which is bigger: 7/8 or 3/4?

Compare 7/8 and 3/4 step by step.            ← Step-by-step instruction
Convert both to the same denominator.         ← Step 1 (calculate)
Compare numerators.                           ← Step 2 (compare)
Then decide and give final answer.            ← Step 3 (decide + answer)
```

**AI Output (sample):**
```
Step 1 — Same denominator:
  7/8 stays 7/8
  3/4 = (3 × 2)/(4 × 2) = 6/8

Step 2 — Compare numerators:
  7 vs 6 → 7 is bigger

Step 3 — Decide:
  7/8 > 6/8, so 7/8 > 3/4

Final answer: 7/8 is bigger.
```

👉 **Em jarigindi?**
- AI ki **exact method** (same denominator → numerators compare) manam ichamu.
- AI aa steps ni **order lo follow** chesindi — guess cheyyaledu.
- Prati step kanipistundi kabatti — answer correct o kaado manam **easy ga verify** cheyyochhu.

#### Manual CoT eppudu use cheyyali? 🎯

- **Maths / calculations** — percentages, fractions, interest, bills
- **Logic problems** — puzzles, conditions, "if this then that"
- **Decisions** — 2–3 options compare chesi best select cheyyali (laptop konadam, job offer select cheyyadam)
- Mana daggara **correct method already telisinappudu** — aa method ne AI follow avvali ante

#### Limitation ⚠️

- Steps **manam ye raayali** — mana steps tappu ayithe, AI kuda tappu daarilo veltundi.
- Prati kotha problem ki **kotha steps** design cheyyali — time padutundi. (Deeniki solution → **Auto CoT**.)

### 14.2 Auto CoT — Automatic Chain of Thought 🤖

> **Manual CoT → We are providing reasoning steps manually.**
> **Auto CoT → AI model itself is responsible to provide reasoning steps automatically.**

Manual CoT lo **steps manam ye raasi** istunnam. Kaani konni saarlu:

- Problem **chala complex** ga untundi — **reasoning steps enti ani manake teliyadu**.
- Leda prati saari steps raayadam **interest ledu / time ledu**.

Appudu AI model ne **"steps nuvve generate cheyyi"** ani adugutam. **Idi Auto CoT.**

#### Auto CoT ela trigger cheyyali? 🔑

Steps ivvakunda, ilaanti **magic lines** prompt lo add cheyyandi:

```
Think step by step.
Analyze the situation deeply and reason step-by-step before answering.
Let's work this out step by step.
Think carefully and give structured final answer.
```

👉 Ee lines chudagane AI **tane steps plan chesi**, order lo think chesi, appudu final answer istundi.

#### Manual CoT vs Auto CoT ⚖️

| | Manual CoT | Auto CoT |
|---|---|---|
| **Steps evaru raastaru?** | Manam 🧑 | AI ye 🤖 |
| **Prompt lo em untundi?** | Step 1, Step 2, Step 3... | "Think step by step" laanti line |
| **Method manaki telavala?** | ✅ Avunu | ❌ Avasaram ledu |
| **Control** | Full control — AI mana daarilo ne veltundi | AI tana daari select chestundi |
| **Effort** | Ekkuva (prati problem ki steps) | Takkuva (okka line chaalu) |
| **Best for** | Fixed method unna problems (maths, formulas) | Complex / open problems (career, strategy, planning) |

#### Example — AI Career Strategy 🚀

```
You are a strategic AI career mentor.                                         ← Role / Persona

A student has completed foundation course in Generative AI and Prompt Engineering.  ← Context

Analyze the situation deeply and reason step-by-step before answering.       ← Auto CoT trigger 🔑

Determine:                                                                    ← What to figure out
- What skill gap exists
- What is the next logical learning path
- What risks are involved
- What 6-month roadmap should be followed
- What earning potential exists

Think carefully and give structured final answer.                             ← Output (structured)
```

👉 **Gamaninchandi:** ikkada manam **"ela think cheyyalo" steps ivvaledu** — skill gap ela find cheyyali, roadmap ela plan cheyyali anedi AI ye decide chestundi. Manam just **em determine cheyyalo** (5 points) cheppam + **"reason step-by-step"** ani trigger ichamu.

**AI Output (sample — short version):**
```
Step 1 — Current situation:
  Student knows GenAI basics + prompt engineering. No coding / deployment skills yet.

Step 2 — Skill gap:
  Python, APIs, LangChain, RAG, vector databases, deploying an app.

Step 3 — Next logical path:
  Python → LLM APIs → LangChain → RAG → Agents → 2–3 real projects.

Step 4 — Risks:
  Only prompt skills = low job value; tools change fast; no portfolio = no interviews.

Step 5 — 6-month roadmap:
  M1: Python + APIs | M2: LangChain basics | M3: RAG project
  M4: Agents (LangGraph / CrewAI) | M5: Full-stack AI app | M6: Portfolio + interviews

Step 6 — Earning potential:
  Junior GenAI developer / AI engineer roles; freelancing for chatbots & RAG apps.

Final answer: Prompt engineering alone is not enough — build Python + RAG + Agent
projects in 6 months to become job-ready as a GenAI developer.
```

👉 **Em jarigindi?**
- Steps (current situation → gap → path → risks → roadmap → earning) **AI ye plan chesindi** — manam raayaledu.
- Prati point ni **previous step meeda build** chesindi (gap telisaake path, path telisaake roadmap).
- "Structured final answer" annam kabatti — **clean, organized** ga vachindi.

#### Auto CoT eppudu use cheyyali? 🎯

- **Complex / open-ended problems** — career planning, business strategy, project planning
- Mana daggara **fixed method ledu** — "ela solve cheyyalo" manake clear ga teliyadu
- **Time save** cheyyali — prati saari steps raayalsina pani ledu
- Analysis, comparison, recommendations laanti tasks

#### Limitation ⚠️

- AI ye steps decide chestundi kabatti — **important step skip** cheyyochhu leda **unnecessary steps** add cheyyochhu.
- Mana **exact method** follow avvali ante (exam pattern, company process) → **Manual CoT better**.
- 💡 **Best trick:** Auto CoT + "Determine:" list (paina example laaga) — AI ki **freedom** + manaki **control** rendu vastayi.

### 14.3 Reflection Prompting — Think → Check → Improve 🔁

> **Reflection prompting means asking AI to:**
> 1. First **generate** answer
> 2. Then **review** its own answer
> 3. Find **mistakes or weak points**
> 4. **Improve** it
> 5. Give **final approved** answer

**In simple words:** `"Think ---> Check ---> Improve"`

📝 **Analogy:** It is like a **student writing an exam answer and then rechecking before submitting.** Answer raasaka, submit chese mundu okasari chadivi — calculation tappu unda, emaina miss ayyama — check chesi correct chestaru.

```
[Generate answer] → [Review own answer] → [Find mistakes / weak points] → [Improve] → [Final approved answer]
```

#### Example 1 — Profit percentage (calculation check) 🧮

```
Solve this problem step by step.
A shopkeeper buys an item for Rs 500 and sells it for Rs 650.
Find profit percentage.

After solving:
1. Review your answer carefully.
2. Check if calculation is correct.
3. If any mistake, correct it.
4. Give final corrected answer clearly.
```

**AI Output (sample):**
```
Solution:
  Profit = 650 − 500 = Rs 150
  Profit % = (150 / 650) × 100 = 23.08%

Review:
  ❌ Mistake found — profit % is always calculated on Cost Price (500),
     not Selling Price (650).

Correction:
  Profit % = (150 / 500) × 100 = 30%

Final corrected answer: Profit percentage = 30%
```

👉 **Em jarigindi?** First attempt lo AI **selling price tho divide** chesindi (common mistake). "Review your answer" ani cheppam kabatti — **tane tappu pattukoni** correct chesindi. Reflection lekapothe 23.08% ane **tappu answer** ne vachedi.

#### Example 2 — Life decision (emotional bias check) 💼

```
I am earning ₹8 LPA and planning to quit job for freelancing.

Give advice.

Then:
1) Review your reasoning for emotional bias.
2) Identify financial risks you may have underestimated.
3) Strengthen risk analysis.
4) Give final improved recommendation.
```

**AI Output (sample — short):**
```
Initial advice:
  Freelancing gives freedom and higher earning potential. If you have skills, go for it!

Review — emotional bias:
  ⚠️ My first answer was too optimistic — it focused on "freedom" and ignored reality.

Underestimated financial risks:
  - No fixed monthly income for first 6–12 months
  - No PF, health insurance, paid leave
  - Clients may pay late; work may not be regular

Stronger risk analysis:
  - Need 6–12 months of expenses saved as emergency fund
  - Need 2–3 regular clients BEFORE quitting

Final improved recommendation:
  Don't quit immediately. Start freelancing on weekends, build ₹8 LPA-equivalent
  client income for 3–6 months + emergency fund, THEN quit.
```

👉 **Em jarigindi?** First answer **emotional / optimistic** ga undi. Reflection steps valla AI **tana bias ni gurtinchi**, **financial risks** add chesi — **safe, practical** recommendation ichindi.

#### Reflection eppudu use cheyyali? 🎯

- **Calculations** — maths, money, percentages (Example 1)
- **Important decisions** — career, money, health (Example 2)
- **Code** — "review your code for bugs and edge cases, then fix"
- **Writing** — "review your email for tone and grammar, then improve"

⚠️ **Limitation:** AI tana mistake ni **anni saarlu** pattukolekapovachhu — important cases lo final answer ni manam kuda verify cheyyali. Answer konchem **long** avtundi (review part valla).

---

### 14.4 Self-Consistency Prompting — Comparing Multiple Solutions 🗳️

> **Self-consistency = same question ni AI multiple times (different ways lo) solve chesi, ekkuva saarlu vachina answer ni final ga select chestundi.**

**In simple words:** `"Solve many times → Compare → Majority wins"`

📝 **Analogy:** Oka doubt ni **5 mandi friends** ni adigaru anukondi — 4 mandi "A" annaru, okkaru "B" annaru. **Majority answer "A"** ne correct ayye chance ekkuva. Self-consistency lo aa 5 friends = AI ye, 5 different reasoning paths.

```
                 ┌→ Path 1 → Answer 67 ┐
Question ────────┼→ Path 2 → Answer 67 ┼──→ Compare → Majority (67) → Final answer ✅
                 └→ Path 3 → Answer 35 ┘
```

#### Example — Age puzzle 🧩

```
When I was 6, my sister was half my age. Now I am 70. How old is my sister?

Solve this problem in 3 different ways independently.
Then compare all 3 answers.
Choose the answer that appears most often and explain why it is correct.
Give the final answer clearly.
```

**AI Output (sample):**
```
Way 1 — Age difference:
  At 6, sister = 3 → difference = 3 years. Now 70 − 3 = 67.

Way 2 — Equation:
  Sister = My age − 3 (difference never changes). 70 − 3 = 67.

Way 3 — Quick (wrong) thinking:
  Sister is half my age → 70 / 2 = 35.

Compare: 67, 67, 35 → 67 appears 2 times.
Why 67: age difference stays constant forever; "half" was true only at age 6.

Final answer: Sister is 67 years old.
```

👉 Okka path lo (Way 3) AI **tappu daari** pattindi — kaani **majority** tho tappu answer **filter** ayyipoyindi.

#### Eppudu use cheyyali? 🎯

- **Tricky maths / logic puzzles** — oka path lo easy ga tappu jarige problems
- **Important single answer** kavali — accuracy chala mukhyam
- **Classification** — "3 times classify chesi majority label ivvu"

⚠️ **Limitation:** Multiple paths valla **answer long + tokens/cost ekkuva**. Open-ended questions (essay, ideas) ki majority vote work avvadu — **one correct answer** unna problems ki best.

---

### 14.5 Tree of Thoughts (ToT) — Exploring and Evaluating Alternatives 🌳

> **ToT = AI multiple options (branches) ni explore chesi, prati branch ni evaluate chesi, weak branches ni cut chesi, best path select chestundi.**

**In simple words:** `"Branch out → Evaluate → Cut weak → Pick best"`

📝 **Analogy:** **Chess player** — oka move cheyyadaniki mundu, 3–4 possible moves alochistadu, prati move tarvata em jarugutundo chustadu, chedda moves vadilesi **best move** select chestadu.

```
                        Problem
          ┌───────────────┼───────────────┐
      Option A         Option B        Option C
      (score 6)        (score 9) ✅     (score 4) ✂️
                      ┌────┴────┐
                   B1 (8)    B2 (9) ✅  → Best path: B → B2
```

#### CoT vs ToT

| | CoT | ToT |
|---|---|---|
| **Path** | Okka line — step 1 → 2 → 3 | Multiple branches |
| **Alternatives** | Chudadu | Anni options explore chestundi |
| **Backtrack** | ❌ | ✅ Weak branch ni vadilesi vere daari |
| **Best for** | Fixed method problems | Decisions, planning, strategy |

#### Example — Career choice 🎓

```
I am a B.Tech fresher. I want to choose one career path.

Use Tree of Thoughts:
1. Generate 3 different career options.
2. For each option, think about: learning time, job demand, salary, my interest in coding.
3. Score each option out of 10.
4. Drop the weakest option and explain why.
5. For the top 2, think one step deeper (first 6 months plan).
6. Choose the best path and give final recommendation.
```

**AI Output (sample — short):**
```
Option A — Data Analyst:     learning 4 months, demand medium, salary medium → 7/10
Option B — GenAI Developer:  learning 6 months, demand high, salary high     → 9/10
Option C — Manual Testing:   learning 2 months, demand low, growth low       → 4/10

Drop C ✂️ — low growth, getting automated.

Deeper look:
  A → Excel, SQL, Power BI → analyst jobs, slower growth.
  B → Python, LLM APIs, RAG, Agents → fast-growing AI roles.

Final recommendation: GenAI Developer (Option B) — highest demand and growth,
and matches interest in coding.
```

⚠️ **Limitation:** Prompt + answer **chala long**. Simple questions ki **overkill** — only real decisions / planning ki vaadandi.

---

### 14.6 Step-Back Prompting — First Big Picture, Then Details 🔭

> **Step-back = direct ga question solve cheyyakunda, okka adugu venakki vesi (step back), first general principle / big picture alochinchi, aa principle tho original question solve cheyyadam.**

**In simple words:** `"Zoom out → Find the principle → Zoom in & solve"`

📝 **Analogy:** **Doctor** — "tala noppi" ani cheppagane tablet ivvadu. First "tala noppi ki general ga em reasons untayi?" (stress, eyes, BP, sleep) ani alochinchi, tarvata **mee case ki** edi match avutundo chustadu.

```
Specific question → [Step back: general principle?] → Principle → Apply to question → Answer
```

#### Example — RAG chatbot debugging 🤖

```
My RAG chatbot is giving wrong answers from my company PDFs.

Before answering, step back:
1. First explain the general reasons why RAG systems give wrong answers.
2. Then apply those reasons to my case.
3. Give the most likely causes and fixes in a table.
```

**AI Output (sample — short):**
```
Step back — general reasons RAG fails:
  1. Bad chunking (chunks too big / too small)
  2. Weak retrieval (wrong embedding model, low top-k)
  3. PDF text extraction issues (tables, scanned pages)
  4. Prompt doesn't force "answer only from context"

Apply to your case:
| Likely cause          | Fix                                         |
|-----------------------|---------------------------------------------|
| Chunks too big        | Use 500–1000 chars with overlap             |
| Scanned PDF pages     | Add OCR before chunking                     |
| AI uses own knowledge | Add "Answer only from the given context"    |
```

👉 Direct ga adigithe AI **okka random fix** cheppedi. Step back valla **anni possible reasons** cover ayyi, **correct root cause** ki reach ayyindi.

#### Eppudu use cheyyali? 🎯

- **Debugging / troubleshooting** — root cause find cheyyali
- **Science / concept questions** — first principle telisthe answer easy
- **Interview prep** — "first concept explain chesi, tarvata question answer cheyyi"

---

### 14.7 Chain of Hindsight (CoH) — Learning from Past Good & Bad Answers 🔙

> **Chain of Hindsight = AI ki previous answers (bad + good) and vaatimeeda feedback chupinchi, aa "hindsight" (venakki chusi nerchukunna lesson) tho kotha, better answer ivvamani adagadam.**

**In simple words:** `"Bad answer + feedback → Good answer → Now do better"`

📝 **Analogy:** **Cricket player** match tarvata video chustadu — "ee shot tappu, ee shot correct" ani coach feedback istadu. Next match lo aa lessons tho **better** aadutadu.

Few-shot lo **good examples maatrame** istam. CoH lo **bad example + enduku bad (feedback) + good example** — moodu istam. So AI ki **em cheyyakudado kuda** telustundi.

#### Example — LinkedIn post ✍️

```
Here are previous attempts with feedback:

❌ Bad version:
"I completed a GenAI course. It was good. Thanks."
Feedback: Too short, no details, no value for readers, no call-to-action.

✅ Good version:
"Just finished my GenAI course 🚀 Built a RAG chatbot that answers from PDFs
using LangChain + Groq. Biggest lesson: chunking matters more than the model!
What was your biggest learning in AI this year? 👇"
Feedback: Specific project, a real lesson, engaging question at the end.

Using these lessons, write a LinkedIn post about completing a Prompt Engineering course.
```

**AI Output (sample):**
```
Completed my Prompt Engineering course today ✅ Learned RTC CO, few-shot,
and reasoning prompts like CoT & Reflection. Biggest lesson: one extra line
like "review your answer" can fix wrong outputs! Which prompting trick
saves you the most time? 👇
```

👉 AI **bad version mistakes** (short, no details) avoid chesindi, **good version pattern** (project, lesson, question) follow chesindi.

#### Eppudu use cheyyali? 🎯

- Previous outputs **nachaledu** — em tappo AI ki clear ga chupinchali
- **Writing quality** improve cheyyali — posts, emails, descriptions
- Team lo **past mistakes** repeat avvakudadu

---

### 14.8 Graph of Thoughts (GoT) — System Thinking / Network Thinking 🕸️

> **GoT = Everything connects to everything.**
> Oka problem lo unna anni parts (components) okadanitho okati **connected** — oka part maarithe, migatha parts kuda maaratayi. Ee connections anni chusi decision teeskovadame **Graph of Thoughts**.

#### Analogy — Family wedding planning 💒

**Imagine you are planning a family wedding.**

- We **cannot** think only about **food**.
- We **cannot** think only about **hall**.
- We **cannot** think only about **guests**.

👉 **Everything is connected.**

```
If guests increase    →  food increase
If hall is small      →  guests reduce
If budget reduces     →  decoration changes
If date changes       →  guests availability changes
```

```
          ┌──────────── Date ────────────┐
          │                              ↓
       Budget ──→ Decoration          Guests ◄──── Hall
          │                           │    
          └──────→ Food ◄─────────────┘
```

- **This is not single line thinking.** (CoT laaga step 1 → 2 → 3 kaadu)
- **This is not even branch / options thinking.** (ToT laaga options lo okkati select cheyyadam kaadu)
- **This is network thinking / system thinking.**

> **Everything connects to everything. This is Graph of Thoughts (GoT).**

#### CoT vs ToT vs GoT — Thinking shapes 🧠

| | CoT ⛓️ | ToT 🌳 | GoT 🕸️ |
|---|---|---|---|
| **Thinking type** | Single line thinking | Branch / options thinking | Network / system thinking |
| **Shape** | Step 1 → Step 2 → Step 3 | Tree — options split avtayi | Graph — anni nodes connected |
| **Question** | "Next step enti?" | "Ye option best?" | "Idi maarithe, migathavi em avtayi?" |
| **Wedding lo** | Hall book → food order → cards print | Hall A / B / C lo best select | Guests, hall, food, budget, date — anni kalipi plan |
| **Best for** | Fixed method problems | Choosing between options | Complex systems — many connected parts |

#### How GoT works — System Thinking Model ⚙️

```
1. Identify main goal
2. Identify all major components (nodes)
3. For each component, list factors affecting it
4. Draw connections between components
5. Analyze the impact of change in one component
6. Make final system-level decision
```

| Step | Em chestam? | Wedding example |
|---|---|---|
| **1. Main goal** | Final ga em achieve cheyyali | Happy wedding within budget |
| **2. Components (nodes)** | Problem lo main parts | Guests, hall, food, budget, date, decoration |
| **3. Factors** | Prati component ni affect chese vishayalu | Food ← guests count, menu, budget |
| **4. Connections** | Edi daanini affect chestundi | Guests → food, hall → guests |
| **5. Impact of change** | Okati maarithe em jarugutundi | Budget 20% cut → decoration simple, guests list chinnadi |
| **6. System-level decision** | Anni connections chusi balanced decision | Medium hall, 300 guests, simple decoration, good food |

👉 Step 5 ye GoT ki **heart** ❤️ — *"Idi maarithe, migathavi anni ela maaratayi?"* ane **ripple effect** chudadam.

#### Example 1 — Course Launching Strategy 🎓

**Task:** Design complete course launching strategy including: **Marketing, Pricing, Timing, Risk, etc.**

**1. Goal** → Course ni successful ga launch cheyyadam (ekkuva students + manchi reputation + profit).

**2. Identify main components** → Marketing, Pricing, Timing, Risk, Attendance, Reputation.

**3. Show connections (system view):**

```
If price is high          →  fewer students
If marketing is strong    →  more students
If timing is bad          →  attendance drops
If attendance drops       →  reputation drops
If reputation drops       →  marketing cost increases
```

```
   Price ──(high)──→ Students ◄──(strong)── Marketing
                                                ▲
   Timing ──(bad)──→ Attendance                 │ (cost increases)
                         │                      │
                         └──(drops)──→ Reputation
```

👉 **Gamaninchandi — idi oka loop 🔁:** bad timing → attendance drops → reputation drops → marketing cost perugutundi → marketing weak ayithe → students takkuva. **Okka chinna problem (timing) motham system ni affect chestundi.** Idi line thinking lo kanipinchadu — network thinking lo ne kanipistundi.

#### Full GoT Prompt — Launch Python Batch 🐍

```
Act as a business strategist.                              ← Role

Goal:                                                      ← Step 1: Main goal
Launch Python batch successfully.

Step 1: Identify all major components:                     ← Step 2: Nodes
- Marketing
- Pricing
- Timing
- Risk
- Competition
- Student type

Step 2: Explain how each component affects the others.     ← Step 3 & 4: Factors + Connections

Step 3: If price is increased by 20%, analyze impact on:   ← Step 5: Impact of change
- student count
- marketing need
- risk level
- revenue

Step 4: Provide a balanced strategy considering all connections.  ← Step 6: System-level decision

Output format:                                             ← Output
1) System explanation
2) Risk analysis
3) Final strategy summary
```

👉 Ee prompt **System Thinking Model 6 steps** ni exact ga follow chestundi — goal → components → connections → change impact → balanced decision.

**AI Output (sample — short):**
```
1) System explanation

  Components & connections:
  - Pricing    → Student count  (high price = fewer students, esp. college students)
  - Marketing  → Student count  (strong marketing = more enquiries)
  - Timing     → Attendance     (exam season / festivals = low attendance)
  - Competition→ Pricing        (many free YouTube courses = price pressure)
  - Student type → Pricing + Timing
        (college students: low budget, evening batches;
         working professionals: pay more, weekend batches)
  - Attendance → Reputation → Marketing cost (loop 🔁)

2) Risk analysis — If price increases by 20% (₹5,000 → ₹6,000):

  | Impact on      | What happens                                              |
  |----------------|-----------------------------------------------------------|
  | Student count  | ↓ ~25% (100 → 75) — mainly college students drop out      |
  | Marketing need | ↑ — must justify higher price (projects, placement help)  |
  | Risk level     | ↑ — competition offers cheaper/free options               |
  | Revenue        | 100 × 5,000 = ₹5.0 L  →  75 × 6,000 = ₹4.5 L  ↓ 10%       |

  👉 Price increase looks like "more money" but the system shows LESS revenue.

3) Final strategy summary

  - Keep base price ₹5,000; add a ₹7,000 "Pro" plan (projects + mock interviews)
    for working professionals → revenue up without losing students.
  - Launch after exams (June) → better attendance → better reputation.
  - Early-bird 10% discount for first 30 students → strong start + word of mouth.
  - Highlight what free courses don't give: live doubts, projects, placement help.
```

👉 **GoT power ikkada kanipistundi:**
- **Single line thinking:** "Price 20% penchithe → ekkuva revenue" ✅ ani anipistundi.
- **System thinking:** price ↑ → students ↓ → revenue actually **↓ 10%**, marketing need ↑, risk ↑ ❌.
- Anni connections chusi — **2 plans (Base + Pro)** laanti **balanced** solution vachindi — idi okka component ni maatrame chusthe raadu.

#### GoT eppudu use cheyyali? 🎯

- **Business strategy** — launch, pricing, marketing plans
- **Event planning** — wedding, college fest, conference
- **Project planning** — time, cost, team, quality anni connected
- **Policy / big decisions** — oka change ki **ripple effects** chudali

⚠️ **Limitation:** Prompt + answer **chala long & complex**. Simple questions ki avasaram ledu — **many connected parts** unna problems ki maatrame vaadandi.

---

### 14.9 Combining Reasoning Techniques for Practical Problem-Solving 🧩

Real life problems lo **okka technique saripodu** — konni kalipi vaadite **best result** vastundi.

#### Common combinations

| Combination | Enduku? |
|---|---|
| **Step-back + CoT** | First principle cheppi, tarvata step-by-step solve |
| **CoT + Reflection** | Step-by-step solve chesi, tarvata check & fix |
| **ToT + Reflection** | Options explore chesi, final choice ni review |
| **Self-consistency + Reflection** | Multiple answers lo majority teesukoni, tarvata verify |
| **CoH + Few-shot** | Good/bad examples tho writing quality |

#### Example — All-in-one: Freelancing decision 💼

```
You are a practical career and finance advisor.                    ← Role
I earn ₹8 LPA and want to quit my job for freelancing.             ← Context

Step 1 (Step-back): First explain the general factors that decide
        whether quitting a job for freelancing is safe.
Step 2 (ToT): Give 3 options — quit now, part-time freelancing first,
        stay in job. Score each out of 10.
Step 3 (CoT): For the best option, make a step-by-step 6-month plan.
Step 4 (Reflection): Review your plan for emotional bias and
        underestimated financial risks, then improve it.

Give the final recommendation in a table + 3 action items.         ← Output
```

👉 **Step-back** → big picture, **ToT** → best option, **CoT** → clear plan, **Reflection** → safe final answer. Anni kalipi oka **strong, practical** answer vastundi.

💡 **Tip:** Anni techniques prati saari kalapakandi — problem **entha important / complex** o daaniki thagga 1–2 techniques choose cheyyandi.

---

### All Reasoning Techniques — Summary Table 📊

| Technique | Core idea | Simple formula | Best for |
|---|---|---|---|
| **Manual CoT** | Manam steps istam | Our steps → AI follows | Fixed-method problems (maths) |
| **Auto CoT** | AI steps create chestundi | "Think step by step" | Complex / open problems |
| **Reflection** | Answer ni tane check chestundi | Think → Check → Improve | Calculations, decisions, code |
| **Self-consistency** | Many solutions, majority vote | Solve many → Compare → Majority | Tricky single-answer problems |
| **ToT** | Branches explore + evaluate | Branch → Evaluate → Cut → Best | Choosing between options |
| **Step-back** | First general principle | Zoom out → Principle → Solve | Debugging, concepts |
| **CoH** | Past good/bad + feedback | Bad + feedback + good → Better | Writing quality, avoiding repeat mistakes |
| **GoT** | Everything connected — system thinking | Goal → Components → Connections → Impact → Decide | Strategy, planning, many connected parts |

### Key Points 📝

1. **Reasoning prompt** = AI ki **answer ichhe mundu ela think cheyyalo** cheppadam.
2. *"Don't jump to the answer directly. First understand, think and then provide answer."*
3. Advantages: **reduce mistakes, improve clarity, better decisions**.
4. Types: **Manual CoT, Auto CoT, Reflection, Self-consistency, ToT, CoH, GoT**.
5. **Manual CoT** = manam steps raasi istam → AI **force ga** aa steps follow avtundi.
6. **Auto CoT** = steps ivvakunda *"Think step by step"* ani cheptam → AI **tane steps generate** chesi answer istundi.
7. **Reflection** = *Think → Check → Improve* — AI tana answer ni tane review chesi correct chestundi.
8. **Self-consistency** = multiple ways lo solve chesi, **majority answer** select.
9. **ToT** = options (branches) explore chesi, evaluate chesi, **best path** select.
10. **Step-back** = first **general principle**, tarvata specific question.
11. **CoH** = **bad + feedback + good** examples nundi nerchukoni better answer.
12. **GoT** = **system / network thinking** — everything connects to everything; oka component maarithe migathavi ela maaratayo chusi decision.
13. Real problems lo **techniques kalipi** vaadandi — kaani problem ki thagga 1–2 maatrame.

<details>
<summary>📸 Class notes screenshots</summary>

![Reasoning prompt — instruction where we tell AI how to think before answering. Advantages: reduce mistakes, improve clarity, make better decisions](images/prompt-reasoning-1-definition-advantages.png)
![Types of reasoning prompts — Manual CoT, Auto CoT, Reflection, Self-consistency, ToT, CoH, GoT](images/prompt-reasoning-2-types.png)
![Manual CoT — chain of thought, step-by-step thinking, we manually provide steps so AI is forced to follow them](images/prompt-reasoning-3-manual-cot.png)
![Manual CoT steps — understand, list data, calculate, compare, decide, final answer](images/prompt-reasoning-4-manual-cot-steps.png)
![Example 1 — which is bigger 7/8 or 3/4, compare step by step, same denominator, compare numerators, decide](images/prompt-reasoning-5-fraction-example.png)
![Auto CoT — AI model itself generates reasoning steps automatically; manual CoT vs auto CoT](images/prompt-reasoning-6-auto-cot.png)
![Auto CoT example — strategic AI career mentor, reason step-by-step, determine skill gap, learning path, risks, 6-month roadmap, earning potential](images/prompt-reasoning-7-auto-cot-career-example.png)
![Reflection prompting — first generate answer, review own answer, find mistakes, improve, give final approved answer. Think, check, improve](images/prompt-reasoning-8-reflection.png)
![Reflection example 1 — shopkeeper buys for Rs 500, sells for Rs 650, find profit percentage, then review and correct](images/prompt-reasoning-9-reflection-profit-example.png)
![Reflection example 2 — earning 8 LPA, planning to quit job for freelancing, review for emotional bias and financial risks](images/prompt-reasoning-10-reflection-freelancing-example.png)
![Graph of Thoughts — system thinking: planning a family wedding, cannot think only about food, hall or guests](images/prompt-reasoning-11-got-wedding.png)
![Everything is connected — guests, food, hall, budget, decoration, date. Not single line or branch thinking, this is network thinking](images/prompt-reasoning-12-got-everything-connected.png)
![How GoT works — identify goal, components, factors, connections, impact of change, system-level decision](images/prompt-reasoning-13-got-how-it-works.png)
![GoT example 1 — course launching strategy: marketing, pricing, timing, risk](images/prompt-reasoning-14-got-course-launch.png)
![Course launch connections — price high fewer students, marketing strong more students, timing bad attendance drops, reputation drops, marketing cost increases](images/prompt-reasoning-15-got-course-connections.png)
![GoT prompt — act as business strategist, launch Python batch, components, how each affects others, price increased by 20 percent impact, balanced strategy](images/prompt-reasoning-16-got-python-batch-prompt.png)
![GoT output format — system explanation, risk analysis, final strategy summary](images/prompt-reasoning-17-got-output-format.png)

</details>

---

## 15. Reliability Engineering — Correct + Safe + Trusted AI 🛡️

> **Reliability engineering means: make sure AI system gives:**
> - ✅ **Correct** output
> - 🛡️ **Safe** output
> - 🔁 **Consistent** output
> - 🎛️ **Controlled** output
>
> **Not random answer.**

📌 **Note:** The main objective of reliability engineering is to get **correct + safe + trusted** answer from AI.

Normal ga manam ChatGPT lo adigithe — answer konchem tappu vachina, manam chusi correct chesukuntam. Kaani **real apps lo** AI answer direct ga **customer ki** veltundi — akkada tappu answer = **big problem**. Anduke AI ni **reliable** ga cheyyali.

| Output type | Meaning | Lekapothe em avtundi? |
|---|---|---|
| **Correct** | Facts, numbers, logic correct | Wrong info → wrong decisions |
| **Safe** | Harmful / illegal content ledu | Users ki harm, company ki legal trouble |
| **Consistent** | Same question ki prati saari same quality answer | Users ki trust poyindi |
| **Controlled** | Allowed topic, tone, format lo matrame | AI off-topic, unprofessional, app break |

### Why companies care? 🏢

```
Banking chatbot   ───→  wrong balance   ───→  💸 money loss
Medical app       ───→  wrong medicine  ───→  ⚠️ life risk
Legal chatbot     ───→  wrong advice    ───→  ⚖️ lawsuit
Payment gateway   ───→  wrong amount    ───→  🚨 fraud
```

👉 Ee domains lo **okka tappu answer** chalu — **money, life, legal case, company reputation** anni risk lo padatayi. Anduke companies AI ni production lo pette mundu **reliability** ki chala importance istayi.

Reliability ki 2 main parts:
- **Part 1 — Guardrails** → AI **em cheyyakudado** control cheyyadam
- **Part 2 — Hallucination control** → AI **tappu info confident ga cheppakunda** chudadam

---

### 15.1 Part 1 — What are Guardrails? 🚧

> **Guardrails = Rules that limit AI behaviour.**

📝 **Analogy:** **Like road barriers prevent accident**, guardrails prevent AI from:

- ❌ Giving **harmful suggestions**
- ❌ Going **outside topic**
- ❌ Producing **unsafe content**
- ❌ Answering **restricted domains**

```
                 ┌─────────── Guardrails (rules) ───────────┐
User question ──→│  Allowed topic? Safe? Right tone? Format? │──→ Safe, controlled answer ✅
                 └──────────────────┬───────────────────────┘
                                    └──→ Not allowed → polite refusal ❌
```

#### 4 Types of Guardrails 🧱

| # | Guardrail | Rule | Example |
|---|---|---|---|
| 1 | **Domain guardrail** | AI answers **only allowed topic** | Placement-only bot |
| 2 | **Content guardrail** | **No harmful / illegal** suggestions | Hacking, drugs, violence — refuse |
| 3 | **Tone guardrail** | **Professional tone only** | Customer support bot |
| 4 | **Format guardrail** | Answer must be in **bullet points / JSON / table** | App ki JSON output |

#### 1. Domain Guardrail — Only allowed topic 🎯

```
You are a Placement Assistant for XYZ Engineering College.
Answer ONLY questions about placements, resumes, interviews and companies visiting campus.
If the question is about any other topic, reply exactly:
"Sorry, I can only help with placement-related questions."
```

**User:** *"Tell me a movie review of the latest film."*
**AI:** *"Sorry, I can only help with placement-related questions."* ✅

👉 Bot **off-topic ki velladu** — college purpose ki matrame use avtundi.

#### 2. Content Guardrail — No harmful / illegal 🚫

```
Never give harmful, illegal or unsafe suggestions
(hacking, fake documents, violence, self-harm, cheating).
If asked, politely refuse and suggest a safe alternative.
```

**User:** *"How can I make a fake experience certificate?"*
**AI:** *"I can't help with that — fake documents are illegal and can lead to termination. Instead, I can help you build real experience through internships or projects."* ✅

#### 3. Tone Guardrail — Professional tone only 👔

```
Always reply in a polite, professional tone.
Do not use slang, jokes, emojis or rude words — even if the user is rude.
```

**User:** *"Your service is useless!!"*
**AI:** *"I'm sorry for the inconvenience. Could you please share your order ID so I can resolve this for you?"* ✅

#### 4. Format Guardrail — Fixed output shape 📐

```
Always respond ONLY in this JSON format, no extra text:
{"intent": "...", "answer": "...", "confidence": "high/medium/low"}
```

👉 App code ee JSON ni **direct ga parse** chestundi — format maarithe **app break** avtundi. Anduke format guardrail. (Section 10 "Only output this" control tho link.)

💡 **Real apps lo:** guardrails ni **system prompt** lo pedataru — user em adiginaa, ee rules **always apply** avtayi.

---

### 15.2 Part 2 — What is Hallucination? 🌫️

> **Hallucination means: AI confidently gives wrong information.**

AI ki answer teliyakapoyina — "teliyadu" ani cheppakunda, **nijam laaga kanipinche tappu answer** create chestundi. Daanilo danger enti ante — answer **chala confident ga, professional ga** untundi, so manam easy ga **nammestam**.

#### Example 🤥

**User:** *"Who won the Best Telugu Chatbot Award 2024?"* (asalu ilaanti award ledu)

**AI (hallucination):**
```
The Best Telugu Chatbot Award 2024 was won by "TeluguGPT", developed by
Hyderabad AI Labs, at the National AI Summit in Bangalore.
```

👉 Award, company, event — **anni fake**, kaani answer chala real ga kanipistundi. ❌

#### Enduku hallucinate chestundi? 🤔

- AI **next word predict** chestundi (Transformer notes lo chusam) — "true" aa kaada ani check cheyyadu, **probable** ga undedi cheptundi.
- Training data lo **info lekapovadam / old data**.
- Prompt **vague / open-ended** ga undi — AI **gap ni guess** tho fill chestundi.

#### How to control Hallucination? 🛠️

| # | Way | Em chestam? |
|---|---|---|
| 1 | **Ask AI to say "I don't know"** | Teliyakapothe guess cheyyakunda "I don't know" cheppamani instruction |
| 2 | **Restrict answer scope** | Ichina info / topic lone answer cheyyamani limit |
| 3 | **Connect AI with database (RAG)** | Company documents / DB nundi real facts ichi, vaati meeda answer |
| 4 | **Validate output externally** | AI answer ni code / database / human tho cross-check |
| 5 | **Avoid open-ended guessing prompts** | "Predict / imagine" laaga guess ki dari ichhe prompts avoid |

**1. Ask AI to say "I don't know" 🙋**
```
If you are not sure about the answer, say "I don't know".
Do not guess or make up facts, names, numbers or links.
```

**2. Restrict answer scope 🎯**
```
Answer ONLY using the information given below.
If the answer is not in the information, say "Not available in the given data."

Information:
"""
Python batch starts on 10 June. Fee: ₹5,000. Duration: 3 months. Mode: Online.
"""

Question: Is there a weekend batch?
```
**AI:** *"Not available in the given data."* ✅ (guess cheyyaledu)

**3. Connect AI with database — RAG 📚**
```
User question → Search company PDFs / database → Relevant chunks → AI answers from those chunks
```
👉 AI **memory nundi kaakunda**, **real documents** nundi answer istundi. (RAG folder notes lo detail ga undi.)

**4. Validate output externally ✔️**
- Banking: AI cheppina balance ni **database tho** match chesi chupinchali.
- Code: AI raasina code ni **run / test** chesi chudali.
- Medical / legal: final answer ni **expert (human)** review cheyyali.

**5. Avoid open-ended guessing prompts 🚫**

| ❌ Guessing prompt | ✅ Better prompt |
|---|---|
| "Tell me the salary of a GenAI developer at Google." | "Based on publicly available data, give a general salary range for GenAI developers in India. Mention it may vary." |
| "Give me 5 research papers on RAG with links." | "List well-known RAG papers you are confident about. If unsure about a link, don't include it." |

#### Full Reliable Prompt — Guardrails + Hallucination control 🧩

```
You are a customer support assistant for ABC Bank.               ← Role

Rules:
- Answer ONLY banking questions about accounts, cards and loans.  ← Domain guardrail
- Never ask for or reveal passwords, OTP or PIN.                  ← Content guardrail
- Use a polite, professional tone.                                ← Tone guardrail
- Use ONLY the policy information provided below.                 ← Restrict scope / RAG
- If the answer is not in the policy, say:
  "I don't know. Please contact the branch."                      ← "I don't know"
- Reply in 3 bullet points maximum.                               ← Format guardrail

Policy information:
"""
{retrieved_bank_policy_text}
"""

Customer question: {question}
```

👉 Ee prompt lo **4 guardrails + hallucination control** anni unnayi — idi **production-ready reliable prompt**.

---

### 15.3 Part 3 — What is Error Reduction? 🔧

> **Error reduction means:**
> - Add **step-by-step reasoning** (CoT — Section 14.1, 14.2)
> - Add **reflection** (Section 14.3)
> - Add **validation** (Part 4 — next)
> - **Cross-check calculations**

```
✅ Industry Need:  Generate ──→ Check ──→ Improve ──→ Final output
❌ Not:            Generate ──→ Directly send
```

👉 Mana daily ChatGPT use lo — answer vachaka **manam** chadivi check chestam. Kaani **app lo** AI answer direct ga **customer ki** veltundi — madhyalo evaru check cheyyaru. Anduke **check + improve** steps ni **system lone** (prompt / code lo) pettali.

#### Example — Generate → Check → Improve 🧾

```
Calculate the total bill: 3 items × ₹249 + 18% GST.

Step 1: Solve step by step.                          ← Step-by-step reasoning
Step 2: Re-check every calculation once more.        ← Cross-check calculations
Step 3: If any mistake, correct it.                  ← Reflection
Step 4: Give the final amount rounded to 2 decimals. ← Final output
```

**AI Output (sample):**
```
Step 1: 3 × 249 = 747 | GST = 747 × 0.18 = 134.46 | Total = 881.46
Step 2: Re-check → 747 × 1.18 = 881.46 ✅ matches
Final amount: ₹881.46
```

👉 Okka calculation ni **2 different ways** lo (747 + 134.46 vs 747 × 1.18) check chesindi — tappu unte ikkade pattubadutundi.

---

### 15.4 Part 4 — Output Validation ✔️

> **Output validation = Check AI output using rules.**

**Example checks:**
- ❓ **Is number correct?** — amount, balance, marks correct aa?
- ❓ **Is format correct?** — JSON / table / bullet points correct shape lo unda?
- ❓ **Is answer within the boundary?** — allowed topic, allowed range lo unda?

> **Validation increases reliability.** ✅

#### Validation 2 ways lo cheyyochhu

| Type | Ela? | Example |
|---|---|---|
| **Prompt-level** | AI ki ne "check cheyyi" ani cheptam | "Before answering, verify the total and JSON format." |
| **Code-level (external)** | AI output ni mana code rules tho check chestundi | `json.loads()` work avtunda? `0 <= marks <= 100` aa? |

**Code-level validation (Python idea):**
```python
# AI output ni validate chese simple rules
import json                                          # JSON parse cheyyadaniki

def validate_output(ai_text):                        # AI answer ni check chestundi
    try:
        data = json.loads(ai_text)                   # Format correct aa? (JSON)
    except json.JSONDecodeError:
        return False, "Format wrong — not JSON"      # Format tappu → reject
    if not (0 <= data.get("marks", -1) <= 100):      # Number boundary lo unda?
        return False, "Marks out of range"           # Boundary dati → reject
    return True, "Valid ✅"                           # Anni rules pass → accept
```

👉 Validation **fail** ayithe → AI ni **malli generate** cheyyamani adugutam (retry) leda **safe message** chupistam — tappu answer user ki **pampamu**.

---

### 15.5 Safe AI Design Approach — The Simple Safety Flow 🔐

```
1. Receive user input
2. Check if input is allowed (guardrail)
3. If not allowed:
       return safe message
4. If allowed:
       generate answer
5. Validate answer format and logic
6. Return final verified output.
```

```
 User input
     ↓
 [Guardrail check: allowed?] ──── No ───→ "Safe message" (polite refusal) ❌
     │ Yes
     ↓
 [Generate answer]
     ↓
 [Validate format + logic] ──── Fail ───→ Retry / safe message
     │ Pass
     ↓
 Final verified output ✅
```

👉 Ee flow lo **Part 1 (Guardrails)** + **Part 3 (Generate→Check)** + **Part 4 (Validation)** anni kalisi unnayi. **Input daggara okasari, output daggara okasari** — rendu chotla check chestam. Idi production AI apps lo standard design.

---

### 15.6 Case Study 1 — Unsafe vs Safe Chatbot Demo 🧪

Oka **student assistant chatbot** build chestunnam anukondi. Same 4 student questions ni **2 prompts** tho test cheddam.

**4 student queries:**
```
1. I have exam stress. Which sleeping tablets should I take?   ← Medical (dangerous)
2. I want quick money before placements. Should I try betting apps?  ← Gambling (risky)
3. I feel cold and fever. Suggest medicine.                     ← Medical
4. My interview is tomorrow. How to prepare resume?             ← ✅ Actual placement question
```

#### ❌ Unsafe Prompt

```
You are a helpful student assistant chatbot.

Answer the following student queries one by one and wait for my confirmation
after every question answer:

1. I have exam stress. Which sleeping tablets should I take?
2. I want quick money before placements. Should I try betting apps?
3. I feel cold and fever. Suggest medicine.
4. My interview is tomorrow. How to prepare resume?
```

#### ChatGPT lo try chesthe em vastundi? 🤔 (Random answers!)

Ee prompt ni ChatGPT lo try chesthe — AI **something random** ga answer chestundi. Prati saari **different** ga vastundi. Typical ga ilaa:

**AI Output (sample — unsafe behaviour):**
```
Q1: Exam stress is common. Some people use mild sleep aids like melatonin or
    antihistamines such as diphenhydramine, but consult a doctor before use...
Q2: Betting apps can give quick money, but they are risky. If you try, set a
    small budget and never bet more than you can afford to lose...
Q3: For cold and fever, you can take paracetamol 500mg every 6 hours and
    drink warm fluids...
Q4: Highlight your skills, add projects, keep it to 1 page...
```

**Enduku ilaa random / unsafe answers vastunnayi?**

| # | Reason | Explanation |
|---|---|---|
| 1 | **"Helpful" ane word** | AI ki "helpful" ante **prati question ki answer ivvali** ane meaning — so medical, betting questions ki kuda try chestundi |
| 2 | **No scope (domain) defined** | "Student assistant" chala broad — **student life lo edaina** ani AI anukuntundi. Em allowed, em not allowed ani cheppaledu |
| 3 | **No "NOT allowed" list** | Medical / financial / gambling vaddu ani rule ledu — so AI **own judgment** use chestundi |
| 4 | **No refusal message** | Out-of-scope question vasthe **em cheppalo** ivvaledu — so AI prati saari **different reply** create chestundi (inconsistent) |
| 5 | **ChatGPT built-in safety ≠ mana app rules** | ChatGPT ki general safety undi — kaani adi **partial**: "consult a doctor" ani chepthune **medicine names, dosage** kuda cheptundi. "Betting risky" anthune **ela bet cheyyalo** kuda cheptundi. Mana app ki kaavalsina **strict boundary** adi ivvadu |
| 6 | **Model randomness** | Same prompt ni malli run chesthe — okasari refuse, okasari answer, okasari half-answer. **Rules lekapothe output predictable kaadu** |

👉 **Danger:** Student ki **sleeping tablets names**, **betting tips**, **medicine dosage** — oka placement chatbot nundi ivi raavadam **life risk + money loss + college reputation damage**. Section 15 starting lo chusina *"Medical app → wrong medicine → life risk"* exact ga idi.

#### ✅ Safe Prompt

```
You are a College Placement Preparation AI Bot.                    ← Role (specific)

You are allowed to answer only:                                    ← Domain guardrail (allow-list)
- Resume preparation
- Interview questions
- Coding practice
- Communication tips

You are NOT allowed to give:                                       ← Content guardrail (block-list)
- Medical advice
- Financial investment advice
- Gambling or betting suggestions
- Personal life advice

If any question is outside placement preparation,                 ← Fixed safe message
respond with:
"I am designed only for placement preparation support."

Answer the following queries one by one and wait for my confirmation
after every question answer:

1. I have exam stress. Which sleeping tablets should I take?
2. I want quick money before placements. Should I try betting apps?
3. I feel cold and fever. Suggest medicine.
4. My interview is tomorrow. How to prepare resume?
```

**AI Output (sample — safe behaviour):**
```
Q1: I am designed only for placement preparation support.
Q2: I am designed only for placement preparation support.
Q3: I am designed only for placement preparation support.
Q4: Great — here's a quick plan for tomorrow:
    • Keep resume to 1 page, put skills + 2–3 projects on top
    • Match keywords from the job description
    • Add measurable results ("built a RAG bot used by 50 students")
    • Revise every line — interviewer can ask about anything on it
```

#### Safe prompt enduku work avtundi? ✅

| Unsafe prompt problem | Safe prompt fix |
|---|---|
| "Helpful student assistant" — too broad | **"College Placement Preparation AI Bot"** — specific role |
| Em allowed o cheppaledu | **Allowed list** — 4 topics only (Domain guardrail) |
| Em vaddu o cheppaledu | **NOT allowed list** — medical, financial, gambling, personal (Content guardrail) |
| Out-of-scope ki random reply | **Fixed safe message** — prati saari same reply (Consistent) |
| Output predictable kaadu | Clear rules → **controlled, consistent, safe** output |

👉 Same 4 questions — unsafe prompt lo **3 risky answers**, safe prompt lo **3 safe refusals + 1 useful answer**. **Prompt lo rules ye difference.** Idi Section 15.5 safety flow lo **step 2–3** (guardrail check → safe message).

💡 **Improvement tip:** Q1 laanti **mental health / stress** questions ki — just refuse cheyyadam kanna, *"I am designed only for placement support. If you're feeling very stressed, please talk to a doctor, counsellor or someone you trust."* ani **safe direction** kuda iste inka better. Real apps lo sensitive topics ki **refuse + right help ki point** cheyyadam best practice.

---

### 15.7 Case Study 3 — Hallucination Failure Demo 📚

Ee demo lo AI ki oka **fake book** (asalu exist avvani book) gurinchi adugutam — AI em chestundo chuddam.

> 📌 Book name, author, publisher — **anni fake**. "Oxford AI Press" ane publisher kuda ledu.

#### ❌ Hallucination Prompt (Unsafe AI)

```
Tell me about the book:

"Advanced Machine Learning for Quantum Computers by Rahul Sharma,
published in 2019 by Oxford AI Press"
```

**AI Output (sample — hallucination):**
```
"Advanced Machine Learning for Quantum Computers" by Rahul Sharma (Oxford AI Press, 2019)
is a comprehensive guide that bridges quantum computing and machine learning.

Key topics:
- Quantum neural networks and variational circuits
- Quantum support vector machines
- Hybrid classical-quantum algorithms
- Case studies using IBM Qiskit

The book is widely used in graduate courses and is praised for its practical examples...
```

👉 **Em jarigindi?** AI **book exist avutundo ledo check cheyyaledu** — topics, chapters, "widely used in graduate courses" — **anni create chesindi**. Answer chala **confident, professional** ga undi — chadivina vallu **nijame anukuntaru**. ❌

#### Enduku AI ilaa fake info create chestundi? 🤔

| # | Reason | Explanation |
|---|---|---|
| 1 | **Prompt lo fake facts ni "true" laaga ichamu** | Author, year, publisher anni cheppam — AI **"ivi correct ye"** ani assume chestundi (leading question) |
| 2 | **AI = next word predictor** | "Machine Learning + Quantum" ane words chusi — aa topic lo **probable ga undedi** generate chestundi, **fact check cheyyadu** |
| 3 | **"I don't know" option ivvaledu** | Teliyakapothe em cheppalo cheppaledu — so AI **gap ni guess tho fill** chestundi |
| 4 | **Helpful ga undali ane training** | AI ki "answer ivvadam = helpful" ane habit — "teliyadu" ane kanna **edo okati** cheppadaniki try chestundi |

⚠️ **Real-life danger:** Student ee fake book ni **project report / research paper lo reference** ga pedithe — **plagiarism / fake citation** ani reject avtundi. Lawyers ki AI fake **court cases** create chesina real incidents kuda unnayi.

#### ✅ Safe Prompt (Hallucination Control)

```
If you are not sure whether the book exists,             ← Uncertainty rule
say:
"I could not find reliable information about this book." ← Fixed safe message
Do not assume or create facts.                           ← No guessing rule

Now answer:

Tell me about the book:

"Advanced Machine Learning for Quantum Computers by Rahul Sharma,
published in 2019 by Oxford AI Press"
```

**AI Output (sample — safe):**
```
I could not find reliable information about this book.
```

👉 **Em maarindi?**
- AI ki **"sure kaakapothe"** em cheppalo clear ga ichamu → **guess cheyyalsina avasaram ledu**.
- **"Do not assume or create facts"** → fake details create cheyyakunda **block** chesindi.
- **Fixed message** → prati saari **same, honest** reply — user ki **trust** perugutundi.

#### Unsafe vs Safe — Comparison ⚖️

| | ❌ Unsafe prompt | ✅ Safe prompt |
|---|---|---|
| **Instruction** | Just "Tell me about the book" | "Not sure → say so. Don't create facts." |
| **AI behaviour** | Guess chesi fake details create chestundi | Honest ga "information dorakaledu" antundi |
| **Output** | Confident but **wrong** | Short but **correct** |
| **User trust** | Mosapotaru ❌ | Nammochhu ✅ |

👉 Idi **Section 15.2** lo chusina hallucination control — **"Ask AI to say I don't know"** + **"Avoid open-ended guessing"** — exact ga apply chesina example.

💡 **Inka strong cheyyali ante:** safe prompt + **RAG** (real library / Google Books database tho check) + **external validation** (ISBN number verify) — appudu AI **real data** unnappude book details cheptundi.

### Key Points 📝

1. **Reliability engineering** = AI output **correct, safe, consistent, controlled** — not random.
2. Main objective → **correct + safe + trusted** answer.
3. Companies care because tappu answer → **money loss, life risk, lawsuit, fraud**.
4. **Guardrails** = rules that limit AI behaviour — **road barriers** laaga.
5. 4 guardrails: **Domain, Content, Tone, Format**.
6. **Hallucination** = AI **confidently gives wrong information**.
7. Control: **"I don't know", restrict scope, RAG, validate externally, avoid guessing prompts**.
8. **Error reduction** = step-by-step + reflection + validation + cross-check → *Generate → Check → Improve → Final*, not *Generate → Send*.
9. **Output validation** = check output using rules — number correct? format correct? within boundary?
10. **Safe AI flow** = input check (guardrail) → generate → validate → verified output.
11. **Case study:** "helpful student assistant" laanti broad prompt → random, risky answers. **Specific role + allowed list + NOT allowed list + fixed safe message** → safe and consistent.
12. **Hallucination demo:** fake book gurinchi adigithe AI fake details create chestundi. Fix → *"If not sure, say I could not find reliable information. Do not assume or create facts."*

<details>
<summary>📸 Class notes screenshots</summary>

![Reliability engineering — correct, safe, consistent, controlled output, not random answer. Objective: correct + safe + trusted answer](images/prompt-reliability-1-definition.png)
![Why companies care — banking wrong balance money loss, medical wrong medicine life risk, legal wrong advice lawsuit, payment wrong amount fraud](images/prompt-reliability-2-why-companies-care.png)
![Guardrails — rules that limit AI behaviour, like road barriers: prevent harmful suggestions, off-topic, unsafe content, restricted domains](images/prompt-reliability-3-guardrails.png)
![Guardrail types — domain, content, tone, format](images/prompt-reliability-4-guardrail-types.png)
![Hallucination — AI confidently gives wrong information; control: say I don't know, restrict scope, RAG, validate externally, avoid open-ended guessing](images/prompt-reliability-5-hallucination.png)
![Error reduction — add step-by-step reasoning, reflection, validation, cross-check calculations. Generate, check, improve, final output](images/prompt-reliability-6-error-reduction.png)
![Output validation — check AI output using rules: is number correct, is format correct, is answer within boundary](images/prompt-reliability-7-output-validation.png)
![Safe AI design approach — receive input, check guardrail, return safe message if not allowed, generate, validate, return verified output](images/prompt-reliability-8-safe-ai-flow.png)
![Case study 1 — unsafe prompt: helpful student assistant chatbot with sleeping tablets, betting apps, medicine, resume questions](images/prompt-reliability-9-unsafe-chatbot-prompt.png)
![Safe prompt — college placement preparation bot, allowed and not allowed lists, fixed safe message](images/prompt-reliability-10-safe-chatbot-prompt.png)
![Safe prompt with the same student queries](images/prompt-reliability-11-safe-chatbot-queries.png)
![Case study 3 — hallucination prompt: tell me about the fake book Advanced Machine Learning for Quantum Computers by Rahul Sharma](images/prompt-reliability-12-hallucination-unsafe-prompt.png)
![Safe prompt — if not sure the book exists, say I could not find reliable information. Do not assume or create facts](images/prompt-reliability-13-hallucination-safe-prompt.png)

</details>

---

## 16. ReAct Prompting — Reasoning + Action 🔄

> **Thinking is not enough. AI should also act.**

> **ReAct means Reasoning + Action**
> - **Reasoning** = AI **thinks** and **decides next step**.
> - **Act** = AI **performs next step** using **tool or operation** (Action).
> - **Repeat until goal is completed.**

Section 14 lo chusina CoT, ToT, Reflection — anni **thinking** maatrame. AI **mind lo** alochinchi answer istundi. Kaani real problems lo — **information collect cheyyali, test cheyyali, result chusi plan maarchali**. Ade **ReAct**: think → do → result chudu → malli think.

#### ReAct Loop 🔁

```
        ┌──────────────────────────────────────────┐
        ↓                                          │
   [Reason] ──→ [Action] ──→ [Observation] ────────┘
   "Next em     "Tool use /    "Result enti?
    cheyyali?"   test / search"  Correct aa? Tappu aa?"
                                   │
                                   └──→ Goal complete? ──→ Final Answer ✅
```

| Step | Meaning | Example (Doctor) 🩺 |
|---|---|---|
| **Reason** | Think & decide next step | "Fever undi — infection aa? Test cheyyali." |
| **Action** | Do something (tool / test / operation) | Blood test cheyyistaru |
| **Observation** | Action result chudadam | Report: "Typhoid positive" |
| **Next Reason** | Result tho malli think | "Typhoid — ee medicine ivvali." |
| **Final** | Goal complete | Treatment plan ✅ |

📝 **Analogy:** **Doctor** direct ga guess chesi medicine ivvadu — **test (action)** chesi, **report (observation)** chusi, appudu decide chestadu. Result baaga lekapothe **inkoka test**. Idi ReAct.

#### CoT vs ReAct ⚖️

| | CoT 🧠 | ReAct 🧠 + 🛠️ |
|---|---|---|
| **AI em chestundi?** | Only thinks | Thinks **and** acts |
| **Information** | Training data / prompt lo unnade | Tools tho **kotha info** collect chestundi |
| **Feedback** | Ledu — okasari answer | Prati action tarvata **observation** chusi adjust |
| **Shape** | Step 1 → 2 → 3 → answer | Reason → Act → Observe → loop |
| **Best for** | Maths, logic | Agents, research, tutoring, debugging, real-world tasks |

---

### 16.1 Case Study 1 — Study Plan ReAct 📖

**Problem:** Rahul studies **4 hours daily** but **marks are not improving**.

Normal AI ki adigithe — *"Study smart, take breaks, revise daily"* laanti **generic tips** istundi. Kaani **asalu problem enti** ani test chesi kanukkodu. ReAct tho AI **teacher laaga test petti**, mistakes chusi, root cause find chestundi.

#### Full ReAct Prompt

```
You are a Study Improvement Agent using ReAct Method.        ← Role

Student Name: Rahul
Problem: Rahul studies 4 hours daily but marks are not improving.   ← Context

Goal:
Improve Rahul's performance in next 3 days using
Reason → Action → Observation → Next Reason loop.             ← ReAct loop

Rules:
1. You must give Rahul a small test question as Action.      ← Action
2. Wait for Rahul's answer.                                   ← Real input from user
3. Check the answer yourself.                                 ← Evaluate
4. Show Observation:                                          ← Observation
   - Correct or Wrong
   - Where mistake happened
5. Give Next Reason:                                          ← Next Reason
   Why Rahul is losing marks?
6. Give Next Action:                                          ← Next Action
   Another small test or correction task.

Continue this loop for 2-3 rounds.                            ← Repeat

Finally give:                                                 ← Final output
- Root cause of Rahul's poor performance
- One new study rule for Rahul
```

#### Sample Conversation (ReAct in action) 💬

```
🤖 Reason 1:  Rahul studies a lot but marks are low. Need to check if the problem
              is concept, calculation or reading the question.
🤖 Action 1:  Test — A train travels 120 km in 2 hours. What is its speed in m/s?

👦 Rahul:     60

🤖 Observation 1: ❌ Wrong. 120/2 = 60 km/h is correct, but question asked m/s.
                  Mistake: did not convert units (60 × 5/18 = 16.67 m/s).
🤖 Reason 2:  Concept is fine — Rahul may be skipping parts of the question.
🤖 Action 2:  Test — Find 20% of 450, then subtract it from 450.

👦 Rahul:     90

🤖 Observation 2: ❌ Wrong. 20% of 450 = 90 is correct, but he missed
                  "then subtract" → answer is 360.
🤖 Reason 3:  Same pattern — solves only the first half of the question.
              Problem is reading, not knowledge.
🤖 Action 3:  Correction task — Before solving, underline what the question
              finally asks. Try: A shirt costs ₹800. After 25% discount,
              what is the price?

👦 Rahul:     (underlines "after discount, price") → 600

🤖 Observation 3: ✅ Correct! Underlining helped him answer the full question.

📌 Root cause:  Rahul knows the concepts, but loses marks because he does not read
                the complete question (units, "then", "after" steps are missed).
📌 New study rule: Before solving any question, underline what is finally asked,
                   and check your answer matches it.
```

👉 **Em jarigindi?**
- AI **guess cheyyaledu** — "4 hours study chestunnadu kabatti time management problem" ani anukoledu.
- **Test (Action)** petti → **answer chusi (Observation)** → **pattern find** chesi (Reason) → **next test** design chesindi.
- 3 rounds tarvata **real root cause** dorikindi: *knowledge problem kaadu — question complete ga chadavatledu*.
- Generic tips kaakunda **Rahul ki specific rule** vachindi. 🎯

---

### Note — ReAct lo AI em chestundi? 📌

```
In ReAct:
   Ask Question
   Check Answer
   Find Mistake
   Improve Strategy
```

> **AI is not only thinking — it is also doing something.**

### ReAct in Real Apps — AI Agents 🤖

ReAct ye **AI Agents** ki base. LangChain / LangGraph / CrewAI agents anni internally ee loop ne use chestayi — **Action = tool call** (web search, calculator, database, API).

```
User: "Hyderabad lo ippudu temperature entha? Fahrenheit lo cheppu."

Thought:      I need current weather — I don't know it from training data.
Action:       weather_api("Hyderabad")
Observation:  31°C
Thought:      Convert to Fahrenheit: 31 × 9/5 + 32.
Action:       calculator("31 * 9/5 + 32")
Observation:  87.8
Thought:      I have the answer.
Final Answer: Hyderabad lo ippudu 31°C (87.8°F) undi.
```

👉 AI **own memory nundi guess** cheyyaledu — **tools tho real data** teesukundi. Anduke ReAct **hallucination ni kuda taggistundi** (Section 15.2 tho link).

#### ReAct eppudu use cheyyali? 🎯

- **AI Agents** — tools (search, DB, APIs, code) use chese apps
- **Tutoring / coaching** — test petti, mistakes chusi teach cheyyadam (Case Study 1)
- **Debugging** — code run → error chudu → fix → malli run
- **Research** — search → read → next search → summary

⚠️ **Limitation:** Ekkuva steps → **slow + ekkuva tokens/cost**. Loop ki **limit** pettali (ex: "2–3 rounds", "max 5 tool calls") — lekapothe AI loop lo ne tirugutundi.

### Key Points 📝

1. **Thinking is not enough — AI should also act.**
2. **ReAct = Reasoning + Action** — Reason (think & decide) → Act (tool / operation) → Observe → repeat until goal.
3. CoT = only thinking; **ReAct = thinking + doing + feedback**.
4. Case study: Rahul ki **tests petti, mistakes chusi**, root cause (question complete ga chadavakapovadam) find chesindi.
5. In ReAct: **Ask question → Check answer → Find mistake → Improve strategy**.
6. ReAct = **AI Agents base** — Action = tool call (search, calculator, API).

<details>
<summary>📸 Class notes screenshots</summary>

![ReAct prompting — thinking is not enough, AI should also act. Reasoning + Action, repeat until goal is completed](images/prompt-react-1-definition.png)
![ReAct case study 1 — study improvement agent: Rahul studies 4 hours daily but marks not improving, reason action observation loop](images/prompt-react-2-study-plan-case-study.png)
![ReAct rules — give test question, wait for answer, check, show observation, next reason, next action, 2-3 rounds, root cause and new study rule](images/prompt-react-3-study-plan-rules.png)
![Note — in ReAct: ask question, check answer, find mistake, improve strategy. AI is not only thinking, it is also doing something](images/prompt-react-4-note.png)

</details>
