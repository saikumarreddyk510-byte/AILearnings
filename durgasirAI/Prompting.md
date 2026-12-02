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
