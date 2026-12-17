## 7. Gurthu Pettukovalsina Points (gotchas)

### 🧭 3D Diagram — Gotchas map oka chupu lo

![Gotchas — Gurtupettukovalsina 10 Points — Section 7 — memory, context window, hallucination, temperature, strengths, limits, web search, fine-tuning, RAG.](../images/3d-transformer-07-gotchas-map.png)

**Gurtupettukovalsinavi:**
- Model ki **memory ledu** — prathi call lo full history; **context window** daatite old tokens drop.
- **Hallucination** = likely text predict chestundi, facts lookup kaadu.
- Facts kavali → **RAG** (weights maaravu); permanent style/task → **fine-tuning** (weights update).

---

### 7.1 Model ki "memory" ledu

Prathi run lo **motham conversation** malli pampali. Model ki mundu em
matladamo gurtu undadu. ChatGPT lo memory unnattu anipistundi — kaani
background lo prathi saari **full chat history** malli pamputhunnaru.

```text
Meeru:  "Naa peru Sai"
Model:  "Hello Sai!"
Meeru:  "Naa peru enti?"
        |
        v  nijam ga pampedi idi:
   ["Naa peru Sai", "Hello Sai!", "Naa peru enti?"]
   (motham antha malli — lekapothe model ki teliyadu)
```

### 7.2 Context window — limit undi

Model okesaari enni tokens chudagalado aa limit ki **context window** ani peru.
Daanini daatithe, mundu unna matalu **marchipotundi** (truncate avutayi).

| Model | Context window (approx) |
|---|---|
| GPT-2 | 1,024 tokens |
| GPT-4o | 128,000 tokens |
| Claude | 200,000+ tokens |

#### Class notes — Token Limit (Durga Sir)

![Token limit — definition and memory & performance](../images/token-limit-definition-memory.png)

> **Token Limit:** The maximum number of tokens GPT can **read (input)** and **write (output)** in **one interaction**.
>
> **Token limit = input tokens + output tokens**

Simple ga — okka request lo GPT **chadive tokens** (mee prompt + chat history) + **rase tokens** (answer) — rendu kalipi oka **maximum** undi.

```text
Token limit (example: 8,000 tokens)
┌─────────────────────────────────────────┬──────────────────────┐
│  Input: prompt + chat history  (6,500)  │  Output: answer (1,500) │
└─────────────────────────────────────────┴──────────────────────┘
  Input ekkuva aithe → answer ki takkuva space migiluthundi
```

> **Chinna note:** Chat lo prathi message ki **full chat history malli** pamputharu (Section 7.1) — kabatti chat podavu ayye koddi
> **input tokens perugutu** untayi. Konni APIs lo **output ki separate max limit** kuda untundi (ex: answer max 4K–16K tokens).

#### Why token limits are needed?

![Why token limits are needed — context window, cost, quality](../images/token-limit-why-needed.png)

**1. Memory and Performance**

> More tokens means: more memory usage, more computation, slower response.
> Token limits keep GPT: **fast, stable, efficient**.

- Attention lo prathi token **migatha anni tokens** tho score calculate chestundi (Section 4.1.1) — 1,000 tokens → ~10 lakh scores, 10,000 tokens → ~10 **crore** scores!
  Tokens **double** aithe attention pani dadapu **4 times** perugutundi.
- KV cache (Section 4.4) kuda prathi token ki **GPU memory** theeskuntundi (Section 4.5).
- Limit lekapothe — okka user 10 lakh tokens pampi **GPU motham** aakraminchukovachu → andariki slow.

**2. Context Window size**

> If the input is too big: **old tokens are dropped**, **confusion happens**.

- Limit daatithe **paata messages** cut avutayi — model ki ika kanipinchavu (Section 7.6 — whiteboard example).
- Ex: chat modatlo *"naa peru Sai, Telugu lo cheppu"* annaru — 500 messages tarvata adi drop ayyi, model English lo matladochu, peru marchipovachu → **confusion**.

**3. Cost control**

> **More tokens = more cost.**

- API lo **per token** charge chestaru — **input tokens** ki oka rate, **output tokens** ki inko rate (sadharanam ga output **ekkuva costly**).
- Peddha PDF motham prathi saari pampithe → prathi request ki **bill perugutundi**.

**4. Quality of output**

> Very long input can: **confuse the model**, **reduce focus**, **reduce answer quality**.

- Chala peddha input lo important point **madhyalo daagipothe** model miss avvochu (researchers deenni **"lost in the middle"** antaru).
- Attention **anni tokens madhya divide** avutundi — unnecessary text ekkuva unte important words ki **focus taggutundi**.

| # | Reason | Oka line lo |
|---|---|---|
| 1 | Memory & Performance | Ekkuva tokens = ekkuva GPU memory + compute + slow |
| 2 | Context window size | Limit daatithe paata tokens drop → confusion |
| 3 | Cost control | Ekkuva tokens = ekkuva bill |
| 4 | Quality of output | Chala long input → focus taggi answer quality taggutundi |

#### How to use GPTs smartly with Token Limits

![How to use GPTs smartly with token limits](../images/token-limit-use-smartly.png)

**1. Be clear and short**

> Avoid unnecessary words. Ask precise questions.

| ❌ Long | ✅ Short & clear |
|---|---|
| *"Hi, how are you? I hope you are doing well. I have a small doubt, actually I was reading about Python and I wanted to know, if it's not a problem, can you please tell me what is a list?"* | *"Python list ante enti? oka example tho cheppu"* |
| ~50 tokens | ~12 tokens |

(Token counts approximate.)

**2. Break big tasks**

> Instead of one long prompt, use **multiple small prompts**.

```text
❌ Okka huge prompt:  "Full e-commerce website code rayi — login, cart, payment, admin panel anni"
                      → answer madhyalo cut avvochu, quality takkuva

✅ Small prompts:     1. "Login page code rayi"
                      2. "Ippudu cart feature add chey"
                      3. "Payment integration explain chey"
                      → prathi answer focused, complete
```

**3. Control output size**

> Ask: **"Explain in 5 points"**, **"Answer in 100 words"**.
> **This saves tokens.**

- Output length cheppakapothe GPT **podavu** answer rayochu — output tokens ekkuva = ekkuva cost + time.
- *"5 points lo"*, *"100 words lo"*, *"oka table lo"* ani cheppithe — **short, focused** answer + **tokens save**.

**Inka konni smart tips (slide ki extra):**

| Tip | Enduku |
|---|---|
| **Topic maarithe kotha chat** | Paata chat history prathi message tho malli velthundi — kotha topic ki kotha chat → input tokens takkuva, confusion takkuva |
| **Peddha document lo avasaram unna part matrame** | Motham PDF kaakunda relevant section matrame paste cheyyandi (ide **RAG** idea — relevant chunks matrame pampadam) |
| **Long chat ki summary** | *"Ippati varaku matladindi 5 points lo summarize chey"* → aa summary tho kotha chat start |

> **Oka line lo:** **Token limit = input + output tokens** okka interaction lo maximum. Enduku ante — **memory/speed, context window,
> cost, quality**. Smart ga vaadali ante — **clear & short** ga adugu, **peddha tasks break** chey, **output size control** chey.

#### Why tokens cost money? (Durga Sir)

![Why tokens cost money — servers, GPUs, electricity, engineers](../images/why-tokens-cost-money.png)

> **Behind AI:**
> - Huge servers are running
> - Powerful GPUs are working
> - Electricity is consumed
> - Engineers maintain systems
>
> **AI is not magic. AI is heavy computation.**

Manam ChatGPT lo type chesi answer chustam — chala simple ga anipistundi. Kaani **venaka** jarigedi:

| Behind AI | Tenglish meaning |
|---|---|
| **Huge servers** | Pedda pedda **data centers** — velalla computers 24×7 run avutu untayi |
| **Powerful GPUs** | Prathi answer ki GPUs (Section 4.5) billions of calculations chestayi — okka high-end AI GPU dhara **lakshallo** untundi |
| **Electricity** | GPUs + cooling (AC) ki **chala current** — konni data centers oka chinna town antha power vaadutayi |
| **Engineers** | Systems ni build, update, fix chese teams — vaallaki salaries |

> **AI is not magic** — prathi answer venaka **real hardware + real current + real manushulu** unnaru. Andhuke free kaadu.

**Every token means:**

> - Calculation
> - Memory usage
> - Processing time
>
> **Companies are charging based on tokens.**

| Every token = | Ela | Ee file lo ekkada chusam |
|---|---|---|
| **Calculation** | Prathi token ki embedding, attention, feed forward, linear, softmax — **anni layers** run avvali | Section 4.3 (GPT pipeline), 4.6 |
| **Memory usage** | Prathi token ki **KV cache** lo GPU memory | Section 4.4, 4.5 |
| **Processing time** | Output prathi token ki decoder **malli run** (red loop) — 500 token answer = 500 runs | Section 4.6 (red loop) |

Andhuke companies **per token** charge chestaru — ekkuva tokens = ekkuva GPU pani = ekkuva kharchu.

**Ela charge chestaru? (API pricing idea)**

```text
Bill = (input tokens × input rate) + (output tokens × output rate)

Example (ardham kosam — nijam rates model batti, time batti maarutayi):
  Input rate  = ₹X per 1 million tokens
  Output rate = sadharanam ga input kanna 3–5 times ekkuva
```

**Output tokens enduku ekkuva costly?**

```text
Input (prompt)  → anni tokens OKE SAARI parallel ga process (prefill — Section 4.4) → GPU efficient ✅
Output (answer) → OKKO token, OKKO run (red loop)                                    → GPU ekkuva time ⏳
```

Input 1,000 tokens — okka forward pass lo ayipotundi. Output 1,000 tokens — **1,000 forward passes**. Andhuke output ki rate ekkuva.

**ChatGPT free version kuda undi kada?** — Free plan lo company kharchu **bharistundi** (limits tho — konni messages, chinna model).
Paid plans / API lo **meeru** token prakaram pay chestaru. Andhuke paina chusina **token-saving tips** (clear & short, output control) money kuda save chestayi.

> **Oka line lo:** AI **magic kaadu — heavy computation**. Prathi token ki **calculation + memory + time** kharchu avutundi
> (servers, GPUs, current, engineers). Andhuke companies **tokens batti** charge chestaru — output tokens inka ekkuva costly.

### 7.3 Hallucination — enduku jarugutundi

Model **facts lookup cheyyadu**. Adi *statistically likely* word ni select
chestundi. Andhuke adi **chala confident ga tappu** cheppagaladu.

```text
Meeru: "2019 lo XYZ case verdict enti?"
Model: "XYZ vs State lo court ila judgment ichindi..."  <-- idi fully kalpitham kaavachu
```

Enduku? Endukante model ki aa case teliyakapoyina, *"aa type question ki
answer ila untundi"* ani adi nerchukundi. Aa shape lo text generate chestundi.

#### Class notes — Hallucination in AI (Durga Sir)

![Hallucination in AI — definition and reasons](../images/hallucination-definition-reasons.png)

> **Hallucination in AI:** AI gives an answer that **looks correct, sounds confident**, but is actually **wrong or not verified**.
> This is called Hallucination.

Simple ga — AI answer **chudataniki correct ga**, **confident ga** untundi, kaani nijam ga **tappu** leda **check cheyyani** info.
Manishi *"naaku teliyadu"* anakunda **confident ga kalpinchi** cheppinattu.

**Real life example:** Exam lo answer teliyani student — blank vadalakunda, **confident ga, neat ga, points tho** edo rastadu.
Chudataniki correct answer laage untundi — kaani content tappu. AI kuda ade.

#### Reasons for Hallucination

| # | Reason | Tenglish meaning | Example |
|---|---|---|---|
| 1 | **GPT predicts, not checks** | Model **next token predict** chestundi — facts ni **database lo check cheyyadu**. "Correct aa?" ani verify chese step ledu | *"Telangana lo 2025 best hospital?"* → oka peru confident ga cheppestundi |
| 2 | **Missing or confusing data** | Model daggara info **ledu** leda **gandaragolam** ga undi | (kinda chudandi) |
| 3 | **Your prompt is vague** | Question **clear ga lekapothe** model **guess** chestundi | *"Tell about java"* — ye topic? ye level? |

**Reason 2 — model ki em undakapovachu:**

| Missing | Enduku | Example |
|---|---|---|
| **Exact latest information** | Model **training cutoff** varake chadivindi — tarvata jarigindi teliyadu (Section 7.6 — training knowledge) | *"Ivvala gold rate entha?"* → paata number leda kalpitham |
| **Exact local information** | Mee **ooru, mee company, mee college** gurinchi training data lo takkuva / ledu | *"Maa village lo bus timings?"* → edo timings cheppestundi |

Reason 1 ki connection — **model eppudu edo oka next token istundi** (softmax lo anni words ki probability untundi).
"Naaku teliyadu" ani cheppadam **nerchukokapothe**, teliyani chota kuda **likely-sounding** words ne generate chestundi.
Weather example lo chusam — model ki ivvala weather teliyakapoyina `Rain` ani cheppindi.

#### How to reduce Hallucination

![How to reduce hallucination — ask for sources, say I don't know, be specific](../images/hallucination-how-to-reduce.png)

**1. Ask for sources**

> Say: **"Give sources or links."**

- Sources adigithe — model ki **evidence tho** cheppali ani signal; meeru kuda **links open chesi verify** cheyyochu.
- ⚠️ **Jagratha:** Model **fake links / fake references** kuda create cheyyagaladu (adi kuda hallucination!).
  Andhuke links **open chesi check** cheyyandi. Web search unna tools (ChatGPT search, Perplexity) ayithe real sources vastayi.

**2. Ask it to say "I don't know"**

> Say: **"If you are not sure, say you are not sure."**

- Default ga model **edo answer ivvalani** try chestundi. Ee line add chesthe *"teliyakapothe teliyadu ani cheppu"* ani **permission** isthunnam.
- Model **guess** cheyyakunda **honest** ga cheppe chance perugutundi.

**3. Be specific**

> Vague: **"Tell about java"**
> Specific: **"Explain java 21 virtual threads in simple words with one example"**

| | Vague prompt | Specific prompt |
|---|---|---|
| Prompt | Tell about java | Explain java 21 virtual threads in simple words with one example |
| Topic | ❓ Java history? syntax? island? coffee? | ✅ Java 21 → virtual threads |
| Level | ❓ | ✅ Simple words |
| Format | ❓ | ✅ One example |
| Result | Model **guess** chesi edo general ga rastundi | Clear target — **correct, useful** answer |

Specific ga adigithe model ki **guess cheyyalsina space** taggutundi → hallucination taggutundi.

**Inka konni ways (slide ki extra):**

| Way | Ela help chestundi |
|---|---|
| **Context / documents ivvandi** | *"Ee PDF base chesukoni answer ivvu"* — model **mee data** nundi cheptundi, guess kaadu. Ide **RAG** (RAG folder lo chusam) |
| **Web search / tools** | Latest info (gold rate, weather, news) ki search tool unna AI vaadandi — **live data** theeskuntundi |
| **Low temperature** | Facts kavali ante temperature takkuva (Section 7.4) — random words takkuva |
| **Cross-check** | Important vishayalu (medical, legal, money) — **eppudu verify** cheyyandi, AI answer final kaadu |

> **Oka line lo:** Hallucination = **confident ga cheppina tappu answer**. Enduku ante GPT **predict chestundi, check cheyyadu**,
> latest / local info ledu, leda question vague. Taggiinchadaniki — **sources adugu**, **"teliyakapothe teliyadu cheppu"** ani cheppu,
> **specific ga adugu** — and important answers **eppudu verify** chey.

### 7.4 Temperature — same prompt, different answers

Highest probability token **eppudu** select cheyyakunda, kondaru saarlu 2nd/3rd
option select cheyyadaniki **temperature** setting undi.

| Temperature | Em jarugutundi | Eppudu vaadali |
|---|---|---|
| `0` | Eppudu highest probability ne — same prompt ki same answer | Code, facts, extraction |
| `0.7` | Konchem variety — natural ga untundi | Chat, general use |
| `1.5` | Chala random — creative kaani tappulu ekkuva | Story, brainstorming |

#### Class example — Probability tho word select cheyyadam (`random.choices`)

![random.choices — morning, evening, night with probabilities](../images/random-choices-probability-tea-example.png)

Model next word ni **probability prakaram** ela select chestundo — Durga Sir chinna Python example tho chupincharu:

```python
# ---------------- Architecture Diagram ----------------
# [words list]  +  [probability list]
#    ↓
# [random.choices()]  → probability batti okka word random ga pick
#    ↓
# [Selected word]  → "morning" ekkuva saarlu, "night" chala takkuva saarlu
#
# ---------------- Deep Architecture Notes ----------------
# Step 1: options (words) ready chestam — model vocabulary laaga
# Step 2: prathi word ki probability istham — softmax output laaga
# Step 3: random.choices() aa probabilities prakaram okka word ni pick chestundi
# Step 4: prathi saari run chesthe answer maaravachu — highest eppudu raadu, kaani ekkuva saarlu vastundi

import random                                        # Python built-in random module — random selection kosam

words = ['morning', 'evening', 'night']              # options — model vocabulary lo konni words laaga
probability = [0.6, 0.3, 0.1]                        # prathi word ki chance — morning 60%, evening 30%, night 10%

print("Usually I am taking tea at:", random.choices(words, probability))   # probability batti okka word pick chesi print
```

**Output (prathi run lo maaravachu):**

```text
Usually I am taking tea at: ['morning']     ← ekkuva saarlu idi (60%)
Usually I am taking tea at: ['evening']     ← appudappudu (30%)
Usually I am taking tea at: ['night']       ← chala arudu ga (10%)
```

##### Line by line

| Line | Em chestundi |
|---|---|
| `import random` | Python lo random selection kosam built-in module |
| `words = [...]` | Select cheyyalsina **options** — model lo **vocabulary** laaga |
| `probability = [0.6, 0.3, 0.1]` | Prathi option ki **chance** — model lo **softmax output** laaga (motham = 1.0) |
| `random.choices(words, probability)` | Probabilities prakaram **okka word random ga pick** chestundi — 2nd argument **weights** |

##### Ardham — 10 saarlu run chesthe?

```text
Run:     1        2        3        4        5        6        7        8        9        10
Pick:  morning  morning  evening  morning  night   morning  evening  morning  morning  evening
```

Sumaru **6 saarlu morning, 3 saarlu evening, 1 saari night** — probability ki daggaraga (prathi saari exact ga 6-3-1 raadu, random kabatti).

- **Morning** highest probability — **ekkuva saarlu** vastundi, kaani **eppudu kaadu**.
- **Night** probability takkuva — kaani **0 kaadu**, kabatti appudappudu vastundi.

##### Idi LLM ki ela connect avutundi?

Ide exactly ChatGPT next word select chese vidhanam:

```text
Prompt: "Usually I am taking tea at"
   ↓
Transformer → Linear → Softmax
   ↓
Probabilities:   morning: 0.6    evening: 0.3    night: 0.1     ← mana `probability` list
   ↓
Sampling (random.choices laaga)  → "morning" (ekkuva saarlu), kondari saarlu "evening"
```

| Selection type | Ela | Mana example lo |
|---|---|---|
| **Greedy** (temperature = 0) | Eppudu **highest** probability | Eppudu `morning` — same answer prathi saari |
| **Sampling** (`random.choices` laaga) | Probability **batti random** ga | Ekkuva saarlu `morning`, appudappudu `evening`, `night` |

Andhuke **same prompt ki ChatGPT veru veru answers** istundi — sampling valla.

**Temperature** ee probabilities ni maarchutundi (sampling cheyyadaniki mundu):

```text
Low temperature (0.2):   morning: 0.97   evening: 0.03   night: 0.00   → dadapu eppudu morning (safe)
Normal (1.0):            morning: 0.6    evening: 0.3    night: 0.1    → mana example
High temperature (2.0):  morning: 0.47   evening: 0.33   night: 0.20   → anni daggaraga — chala random
```

(Temperature T tho: prathi probability ni `p^(1/T)` chesi malli total 1.0 ki normalize chestaru — numbers rounded.)

##### Chinna Python notes

- `random.choices()` **list** return chestundi (`['morning']`) — andhuke output lo brackets. Word matrame kavali ante `random.choices(words, probability)[0]`.
- 2nd argument **weights** — clear ga rayali ante `random.choices(words, weights=probability)`.
- Weights sum **1.0 avvakkarledu** — `[6, 3, 1]` ichhina same result (ratio matrame important).
- Okkasari ekkuva picks kavali ante `k` — `random.choices(words, probability, k=10)` → 10 words list.

> **Oka line lo:** `random.choices(words, probability)` = **LLM sampling chinna version** — highest probability word ekkuva saarlu vastundi,
> kaani takkuva probability words kuda appudappudu vastayi. Andhuke ChatGPT same prompt ki veru veru answers istundi.

### 7.5 Oke pani, kaani anni panulu

Translation, summary, code — ivi anni **separate features kaavu**.
Anni **next token prediction** ne. Meeru prompt ela istharo, aa prakaram
likely continuation marutundi.

```text
"Translate to Telugu: Hello"  --> next likely tokens: "Namaskaram"
"Summarize: <long text>"      --> next likely tokens: short summary
"def add(a, b):"              --> next likely tokens: "    return a + b"
```

### 7.6 How GPT remembers things — 2 types of memory (Durga Sir class)

![How GPT remembers things — Context Window](../images/gpt-memory-context-window.png)

> **GPTs work with 2 types of memory.**
> 1. **Context Window** (Working Memory — Temporary)
> 2. **Personal Context** (Long-term Archive)

Section 7.1 lo chusam — **model ki sontha memory ledu**. Mari ChatGPT mana peru, mana matalu ela gurthu pettukuntundi?
Ee **2 types of memory** valla.

#### Mundu konni technical words — simple meanings

| Word | Simple meaning |
|---|---|
| **Context window** | Model **okkasari** chudagalige tokens limit — current chat antha ikkade |
| **Working memory** | Ippudu pani chestunnappudu matrame gurthu unde memory (mana brain lo short-term laaga) |
| **Temporary** | Konchem sepu matrame — tarvata pothundi |
| **Personal context / Memory** | User gurinchi important details ni **chats bayata save** chese feature |
| **Long-term archive** | Chala kaalam unde storage — kotha chat lo kuda dorukutundi |
| **Truncate** | Limit daatithe **paata messages ni kattirinchadam** (cut) |

#### 1. Context Window (Working Memory — Temporary)

> It remembers what we talk **inside one chat**.
> When the chat ends **it is cleared**.
> **Capacity is limited.** If this chat becomes 500 pages long, it will start **forgetting the very first messages**.

| Slide line | Tenglish meaning |
|---|---|
| Remembers what we talk inside one chat | **Ee chat** lo matladindi matrame gurthu — Section 7.1 lo chusinattu, prathi message ki **full chat history** malli pamputharu |
| When the chat ends it is cleared | **Kotha chat** open chesthe — paata chat lo matalu model ki **kanipinchavu** (paata chat history app lo save untundi, kaani kotha chat context lo ki raadu) |
| Capacity is limited | Context window ki **token limit** undi (Section 7.2 — GPT-4o ~128K, Claude ~200K tokens) |
| 500 pages aithe first messages marchipotundi | Limit daatithe **modati messages** context nundi bayataki — model ki ika kanipinchavu |

**Real life example — Whiteboard 🧑‍🏫:**

```text
Class lo board meeda rastu potharu  →  board nindipothe  →  paina rasinadi cheripesi kotha daaniki space
Class ayipogane                     →  board motham clean
```

Context window ade — **board size limited**, nindithe **paatadi cheripotundi**, chat ayipothe **clean**.

```text
Context window (limit anukondi 10 messages):

Msg 1  "Naa peru Sai"           ← ❌ limit daatindi — bayataki (marchipoyindi)
Msg 2  ...                      ← ❌
Msg 3  ...                      ┐
...                             │  ✅ ivi matrame model ki kanipistayi
Msg 12 "Naa peru enti?"         ┘
         → Model: "Sorry, mee peru naaku teliyadu" 😅
```

> **Note:** 500 pages ane number ardham kosam. Nijam limit **tokens** lo — 128K tokens ≈ sumaru **300 pages** text.
> Limit daatinappudu apps sadharanam ga **paata messages cut** chestayi, leda vaatini **chinna summary** ga marchi pedatayi.

#### 2. Personal Context (Long-term Archive)

![Personal context — long term memory across chats](../images/gpt-memory-personal-context.png)

> This is **long term memory**.
> It remembers important user details like **name, learning style, preferences**.
> It works **across many chats**.

| Slide line | Tenglish meaning |
|---|---|
| Long term memory | Chat ayipoyina **pothundi kaadu** — save ayyi untundi |
| Name, learning style, preferences | Ex: *"Naa peru Sai"*, *"Telugu-English mix lo explain chey"*, *"examples tho cheppu"*, *"nenu Python developer"* |
| Works across many chats | **Kotha chat** open chesina — ee details gurthu untayi |

**Real life example — Diary 📔:**

```text
Whiteboard (context window) = class lo rasedi, class ayyaka cheripotharu
Diary (personal context)    = important vishayalu diary lo rasi pettukuntam — eppudaina open chesi chudochu
```

#### Lopala ela pani chestundi? — Model weights maaravu!

Chala important point — **personal context model lopala save avvadu**. Model weights (training lo nerchukunnadi) **maaravu**.
App (ChatGPT) user details ni **separate ga database lo** save chesi, prathi kotha chat lo **context window lo pedutundi**:

```text
1. Old chat:  Meeru: "Naa peru Sai, nenu Telugu-English lo ardham chesukuntanu"
                 ↓  app important details gurthinchi save chestundi
              [Memory database]:  name = Sai,  style = Tenglish

2. New chat (rendu rojula tarvata):
   App background lo prompt ki mundu add chestundi:
   ┌──────────────────────────────────────────────────────┐
   │ [Memory] User name: Sai. Prefers Telugu-English mix.  │  ← personal context
   │ User: "Transformer ante enti?"                         │  ← current chat
   └──────────────────────────────────────────────────────┘
                 ↓  idanta CONTEXT WINDOW lo ki velthundi
   Model: "Sai, Transformer ante..." (Tenglish lo) ✅
```

Ante — **personal context kuda chivariki context window lo ne** model ki velthundi. Model ki "gurthu" ledu —
app **gurthu chesi** prathi saari **pampistundi**. (Idi RAG idea laantide — bayata nundi info theeskochi prompt lo pettadam.)

#### Context Window vs Personal Context — side by side

| | **Context Window** | **Personal Context** |
|---|---|---|
| Type | Working memory — **temporary** | Long-term **archive** |
| Em gurthu pettukuntundi | **Current chat** conversation motham | User gurinchi **important details** (name, style, preferences) |
| Entha kaalam | **Ee chat** varake — chat ayithe clear | **Chala chats** — delete chese varaku |
| Size | Limited (tokens) — nindithe paatadi pothundi | Chinna — konni important points matrame |
| Ekkada untundi | Prathi request lo model ki pampe text | App database lo — kotha chat lo context window ki add |
| Real life | Whiteboard 🧑‍🏫 | Diary 📔 |

> **Class note:**
> **Context window = remembers the current chat conversation.**
> **Personal context = remembers the person across multiple chats.**

#### Bonus — 3rd type: Training knowledge (model weights)

Slide lo 2 types — kaani ardham avvadaniki inkokati telusukovali:

| Memory | Em untundi | Maarutunda? |
|---|---|---|
| **Training knowledge** (weights) | Training lo chadivina general knowledge — *"Hyderabad Telangana capital"*, grammar, facts | ❌ Chat lo maaradu — **kotha training** tho matrame |
| **Context window** | Ee chat | ✅ Prathi message tho |
| **Personal context** | Mee details | ✅ App save/update chestundi |

Andhuke model ki **training cutoff** tarvata jarigina vishayalu teliyavu (weights lo levu), kaani **mee peru** gurthu untundi (personal context lo undi).

> **Oka line lo:** GPT ki 2 memories — **context window** (ee chat, temporary, limited — whiteboard laaga) and
> **personal context** (mee details, chats bayata kuda — diary laaga). Rendu chivariki **context window lo ne** model ki velthayi —
> model weights maaravu.

### 7.7 GPT Strengths — GPT edi baga chestundi? (Durga Sir class)

![GPT strengths — explaining concepts, writing and drafting](../images/gpt-strengths-explaining-writing.png)

Section 7.3 lo GPT **weakness** (hallucination) chusam. Ippudu GPT **strengths** — ye panulaki GPT ni confident ga vaadochu.

#### 1. Explaining concepts clearly

> - Explaining basics
> - Breaking complex topics
> - Give examples

| Strength | Tenglish meaning | Example prompt |
|---|---|---|
| **Explaining basics** | Kotha topic ni **zero nundi** simple ga cheppadam | *"Transformer ante enti? beginner ki cheppu"* |
| **Breaking complex topics** | Kashtamaina topic ni **chinna chinna steps** ga vidagottadam | *"Attention ni step by step explain chey"* |
| **Give examples** | Concept ki **real life / code examples** ivvadam | *"Positional encoding ki oka daily life example ivvu"* |

**Enduku idi baga vastundi?** — Training lo GPT **koti koti explanations** chadivindi — textbooks, tutorials, blogs, Q&A sites.
Kabatti *"ee concept ni ela explain cheyyali"* ane **pattern** baga nerchukundi. Ee notes file lo chala explanations kuda ilaage tayaru ayyayi!

> **Tip:** *"Explain like I'm a beginner"*, *"Telugu-English mix lo"*, *"oka example tho"* ani adigithe inka better.
> Kaani **facts / numbers** unte (dates, prices, versions) — verify cheyyandi (Section 7.3).

#### 2. Writing and Drafting content

> GPT can:
> - Write emails
> - Create resumes
> - Draft documents
> - Prepare notes

| Pani | Example prompt | Meeru em check cheyyali |
|---|---|---|
| **Write emails** | *"Manager ki 2 days leave kosam polite email rayi"* | Dates, names correct aa? tone okay aa? |
| **Create resumes** | *"3 years Python experience ki resume points rayi"* | **Mee nijam experience** matrame undali — GPT kalpinchina skills teeseyandi |
| **Draft documents** | *"Project proposal ki outline + first draft ivvu"* | Company specific details meere add cheyyali |
| **Prepare notes** | *"Ee class transcript nundi short notes chey"* | Important points miss ayyayemo chudandi |

**Enduku idi baga vastundi?** — GPT **next token prediction** lo expert — **fluent, grammar correct, structured** text rayadam daani asalu pani.
Blank page nundi start cheyyakunda **first draft** fast ga vastundi — meeru **edit + improve** chesthe chalu.

> **Golden rule:** GPT = **first draft writer**, meeru = **final editor**.
> Draft fast ga vastundi, kaani **facts, names, numbers, personal details** meere check chesi send cheyyali.

#### Strengths vs Weaknesses — quick view

| ✅ GPT baga chestundi (strengths) | ⚠️ Jagratha (weaknesses — Section 7.3) |
|---|---|
| Concepts explain cheyyadam | Latest info (training cutoff tarvata) |
| Complex topics break cheyyadam | Local / company specific info |
| Examples ivvadam | Exact facts, numbers, links (verify!) |
| Emails, resumes, documents, notes draft | Confident ga tappu cheppadam (hallucination) |

> **Oka line lo:** GPT **explain cheyyadam** (basics, complex topics, examples) lo and **rayadam** (emails, resumes, documents, notes) lo strong —
> endukante training lo koti koti explanations, documents chadivindi. Kaani **first draft** ga vaadandi — facts meere verify cheyyandi.

### 7.8 GPT Limitations — GPT ki em raadu? (Durga Sir class)

Strengths chusam (7.7). Ippudu **limitations** — ivi telisthe GPT ni **safe ga, correct ga** vaadagalam.

#### 1. No real understanding or emotions

![GPT limitations 1 and 2](../images/gpt-limitations-1-2.png)

> GPT cannot **think**, **feel**, **understand like humans**.
> **It just predicts words — that's all.**

| GPT cannot | Tenglish meaning | Example |
|---|---|---|
| **Think** | Manishi laaga sontha ga alochinchi, nammakalu, goals pettukoledu | *"Nuvvu em anukuntunnav?"* ki answer kuda **next token prediction** ne |
| **Feel** | Santosham, badha, kopam — **emotions levu** | *"I'm sorry to hear that"* ani rasina — adi **feel avvadu**, training lo nerchukunna polite pattern |
| **Understand like humans** | Manam **anubhavam (experience)** tho ardham chesukuntam — GPT ki body, life experience ledu | "Tea taste" gurinchi rayagaladu, kaani **eppudu taagaledu** |

**It just predicts words** — ee motham file lo chusindi ide: tokens → transformer → softmax → **next token**. Antey.
Answer chala intelligent ga anipinchina — lopala jarigedi **probability tho next word guess**.

> **Chinna note:** GPT reasoning laaga kanipinche panulu (maths steps, code logic) chestundi — patterns valla.
> Adi "nijam understanding" aa kaada ani researchers lo ippatiki debate undi. Kaani **emotions levu, manishi laaga experience ledu** — idi clear.
> Andhuke GPT ni **friend / doctor / therapist** laaga full ga nammakandi.

#### 2. Can be confidently wrong — Hallucination

> **Hallucination.**
> **Never trust blindly for facts.**

- Section 7.3 lo detailed ga chusam — **confident ga, correct laaga, kaani tappu**.
- **Facts** (dates, numbers, names, laws, medicines) — **eppudu verify** cheyyandi.
- Confident tone ≠ correct answer. GPT tappu cheppetappudu kuda **same confidence** tho cheptundi.

#### 3. No real-time awareness

![GPT limitations 3 and 4](../images/gpt-limitations-3-4.png)

> GPT may not:
> - know **latest news**
> - know **live prices**
> - know **today's events**
>
> **…unless connected to tools.**

| Teliyakapovachu | Enduku | Example |
|---|---|---|
| **Latest news** | Model **training cutoff** varake chadivindi — tarvata vishayalu weights lo levu (Section 7.6) | *"Ninna match lo evaru gelicharu?"* |
| **Live prices** | Prices prathi nimisham maarutayi — model lo **fixed** numbers matrame | *"Ippudu gold / Bitcoin / stock rate?"* |
| **Today's events** | Model ki **ivvala date** kuda teliyakapovachu (app cheppakapothe) | *"Ivvala Hyderabad lo traffic ela undi?"* |

**"Unless connected to tools"** ante?

```text
Tools LEKUNDA:   "Gold rate?"  → model weights nundi paata / kalpitha number ❌
Tools THO:       "Gold rate?"  → app web search / price API call → live number theeskochi
                                → context window lo pedutundi → model answer ✅
```

ChatGPT search, Perplexity, weather / stock APIs — ivi **tools**. Model ki live data **bayata nundi** theeskochi istayi
(Section 7.6 lo personal context laage — anni chivariki **context window** lo ne).
Weather example lo (`Rain is heavy`) — tools lekapothe model ki nijam weather teliyadu ani chusam.

#### 4. No responsibility

> If GPT gives wrong advice:
> - **GPT is not responsible**
> - **You are responsible**

- GPT tappu salaha isthe — daani **consequences meeve**. GPT ki **accountability ledu** (adi oka tool, manishi kaadu).
- Ex: GPT cheppina medicine dose, legal advice, investment tip, code ni production lo test cheyyakunda pettadam — problem vasthe **meere** responsible.

| Area | GPT ni ela vaadali |
|---|---|
| **Medical** 🏥 | Information kosam okay — **decision doctor tho** |
| **Legal** ⚖️ | Basics ardham kosam — final ga **lawyer** |
| **Money / Investment** 💰 | Concepts nerchukovadaniki — real decisions **mee research + expert** |
| **Code** 💻 | Draft ga — **test chesi, review chesi** use cheyyandi |
| **Office emails / documents** 📧 | Draft ga — **chadivi, correct chesi** send cheyyandi |

> **Golden rule (malli):** GPT = **assistant**, meeru = **decision maker**. Final call, final responsibility — **meede**.

#### Limitations — quick view

| # | Limitation | Gurthu pettukovalsindi |
|---|---|---|
| 1 | No real understanding or emotions | Words predict chestundi — think / feel cheyyadu |
| 2 | Confidently wrong (hallucination) | Facts ni **blindly nammakandi** |
| 3 | No real-time awareness | Latest news / prices / events — **tools** unte matrame |
| 4 | No responsibility | Tappu salaha ki **meere** responsible |

> **Oka line lo:** GPT **words predict chese tool** — emotions levu, confident ga tappu cheppagaladu, live info teliyadu (tools lekapothe),
> and daani salaha ki **responsibility meede**. Strengths (7.7) kosam vaadandi, limitations (7.8) gurthu pettukoni verify cheyyandi.

### 7.9 Doubt: GPT web search chesi sources isthe — token mechanism ela pani chestundi?

**Doubt:** GPT browser lo search chesi sources istundi — ante **training data nundi kaakunda bayati sources** nundi answer.
Mari "next token prediction" mechanism ikkada ela pani chestundi?

**Short answer:** Token mechanism **emi maaradu!** App web pages ni fetch chesi, aa text ni **tokens ga marchi context window lo** pedutundi.
Model eppudu chese pane chestundi — context lo unna anni tokens ni **attention tho chadivi next token predict**.
**Facts context nundi**, **chadive / rase skill training nundi**.

#### Step by step — ChatGPT search chesetappudu em jarugutundi?

Question: *"What is today's gold rate in Hyderabad?"*

--------------------------------------TAKE A BREAK ------------------------

```text
① User question → tokens → context window
   [What] [ is] [ today]['s] [ gold] [ rate] [ in] [ Hyderabad] [?]

② Model search cheyyalani decide chestundi — idi kuda NEXT-TOKEN PREDICTION ne
   Answer badulu special "tool call" tokens generate cheyyadam training lo nerchukundi:
   → search("gold rate Hyderabad today")
   (Model generate chesedi just text — model sontha ga browse cheyyaledu)

③ APP (model kaadu) search run chestundi
   Search engine → top pages → text extract → relevant parts select
   (tarachuga Section 1.9 lo chusina semantic search idea tho)

④ Results tokens ga marchi context window ki add
   ┌──────────────────────────────────────────────────────────────────┐
   │ User: What is today's gold rate in Hyderabad?                    │
   │ Tool call: search("gold rate Hyderabad today")                   │
   │ Result [1] site-a.com: "22K gold in Hyderabad today: ₹X/gram…"   │  ← bayati text —
   │ Result [2] site-b.com: "Gold prices rose by ₹Y today…"           │    ippudu just TOKENS
   └──────────────────────────────────────────────────────────────────┘

⑤ Model MOTHAM context meeda malli run
   Attention: answer tokens → result tokens ("₹X", "22K", "site-a.com") meeda strong focus
   Token by token generate (red loop):
   "Today 22K gold in Hyderabad is ₹X per gram [1]."
                                    ↑ context tokens nundi copy
```

(`site-a.com`, `₹X` — ardham kosam placeholders.)

#### Sources (links) ekkada nundi vastayi?

URLs **context window lo tokens** ga unnayi (`site-a.com`) — model vaatini answer lo **copy** chestundi, price ni copy chesinattu.
Training nundi link **gurthu chesukoni** cheppadam kaadu.

#### Training nundi em vastundi? Search nundi em vastundi?

| **Training (weights)** nundi | **Search (context window)** nundi |
|---|---|
| Text chadivi ardham chesukovadam | **Actual facts** — price, date, news |
| Summarize, compare cheyyadam | **Source URLs** |
| Grammar, writing style | Training cutoff **tarvata** latest info |
| **Eppudu** search tool call cheyyali, query **ela** rayali | |
| Cite cheyyadam — fact pakkana `[1]` pettadam | |

**Real life example — Open-book exam 📖:** Training student ki **chadavadam, ardham chesukovadam, answer rayadam** nerpinchindi.
Search exam lo **textbook page** chetiki istundi. Student (model) page chadivi **sontha matallo** answer rastadu — kaani **facts page nunde**.

**Model weights maaravu** — emi permanent ga nerchukodu. Chat close chesthe ivvala gold rate model ki gurthu undadu.
Section 7.6 (personal context) and Section 1.9 (semantic search / RAG) lo chusina **same idea**:
> **Bayati info edaina — model ki cherali ante context window lo ki raavali.**

```text
Personal context (7.6)  ─┐
RAG / semantic search    ├──→  [CONTEXT WINDOW tokens]  →  Transformer (attention)  →  next token
Web search (7.9)        ─┘          ↑ anni ikkade kalustayi — weights maaravu
```

#### Telusukovalsina points

- **Inka tappu avvochu:** Model result ni **tappu ga chadavochu**, context ni **paata training memory tho kalapochu**, fact ki **wrong source** cite cheyyochu,
  leda **tappu unna page** ni nammochu. Search hallucination ni **taggistundi, poorthiga teeseyadu** — sources click chesi check cheyyandi (Section 7.3).
- **Search results ki tokens kharchu:** Pages of results context lo **velalla tokens** add chestayi — **prefill** (parallel ga process), kaani cost, limit lo count avutayi (Section 7.2).
- **Model sontha ga browse cheyyadu:** Adi *"search cheyyi"* ani **text generate** chestundi matrame — fetch chesedi **app**.
  Section 7.8 lo *"unless connected to tools"* ane line ki ide ardham.

> **Oka line lo:** Web search lo **app** pages fetch chesi vaati text ni **tokens ga context window lo** pedutundi. Model inka **next token matrame predict**
> chestundi — kaani ippudu attention aa **result tokens** ni chadivi answer rastundi. **Facts + links context nundi**, **chadive / rase skill training nundi**.

### 7.10 Fine-tuning — enti? enduku vaadataru?

#### Fine-tuning ante enti?

> **Already train ayina model ni, chinna specific dataset tho inka konchem train cheyyadam** — oka particular pani lo better avvadaniki.
> Ikkada **model weights nijam ga maarutayi** — prompting, RAG, web search lo laaga context window ki text add cheyyadam kaadu.

```text
① PRE-TRAINING  (chala expensive — OpenAI / Meta lantivi companies okka saari chestayi)
   Billions of internet sentences → next-token prediction
   Result: "base model" — language, facts telusu, kaani just text continue chestundi
        ↓
② FINE-TUNING  (chala chinnadi, cheap)
   Velalla carefully select chesina examples → inka konchem train
   Result: oka task / behaviour ki specialise ayina model
```

**Real life example — Doctor 🩺:** **Pre-training = MBBS** — general medicine, chala chaduvu. **Fine-tuning = specialisation (cardiology)** —
already unna knowledge meeda **chinna, focused training**. Zero nundi start cheyyaru.

#### Class notes — Fine Tuning (Durga Sir)

![Fine tuning — definition and when it is required](../images/fine-tuning-definition-when-required.png)

> **Fine tuning** means training an **already trained AI model again** using **our own example data** to change its **behaviour and response style**.

**When it is required?**

> - If you want **same tone every time**.
> - If you want **fixed format**.
> - If you want **domain specific answers**.

| Eppudu kavali | Ardham | Example |
|---|---|---|
| **Same tone every time** | Prathi answer **okate feel** — polite, friendly, formal | Bank bot eppudu formal ga, food app bot eppudu friendly ga |
| **Fixed format** | Output eppudu **same structure** | Prathi report lo: Summary → Findings → Recommendation |
| **Domain specific answers** | Oka field (medical, legal) **language, style** lo answers | Doctor laaga report rayadam, lawyer laaga clause rayadam |

![Fine tuning examples — customer support bots, medical/legal drafting](../images/fine-tuning-examples-support-medical.png)

**eg-1: Customer support bots**

> - Same tone
> - Same type of replies
> - Company approved language

Customer ki prathi saari **same brand experience** — okasari *"Hey buddy!"*, inkosari *"Dear Sir"* ani maarakudadu.
Company **approve chesina words** matrame (ex: *"refund guaranteed"* lantivi promises cheyyakudadu).

**eg-2: Medical / Legal drafting**

> - Fixed format
> - No creativity
> - High consistency

Medical report, legal contract lo **creativity danger** — prathi saari **same structure, same terms**, extra kalpanalu undakudadu.
(Ikkada **low temperature** — Section 7.4 — kuda vaadataru.)

**Q. Already prompt is there, what is the need of fine tuning?**

![Already prompt is there — why fine tuning?](../images/fine-tuning-why-not-just-prompt.png)

> Same question, same prompt — **but AI gives different style answers every time**.
> **Fine tuning makes AI consistent.**

- Prompt lo *"polite ga, 3 lines lo, ee format lo cheppu"* ani rasina — model **sampling** (Section 7.4) valla prathi saari **konchem veru** ga rastundi.
- Long instructions + examples prompt lo prathi saari pampithe — **ekkuva tokens, ekkuva cost** (Section 7.2), and long prompts lo konni instructions model **miss** avvochu.
- Fine-tune chesthe aa style **model weights lone** untundi → **chinna prompt** ki kuda **consistent** answer.

```text
Prompt matrame:   Same question 3 saarlu →  Answer 1: formal, 5 lines
                                            Answer 2: casual, emoji tho
                                            Answer 3: bullet points       ← style maarutundi ❌

Fine-tuned model: Same question 3 saarlu →  Answer 1, 2, 3: same tone, same format  ✅
```

![Fine tuning makes AI consistent — process in simple way](../images/fine-tuning-process-simple.png)

> **Note: Fine Tuning mainly meant for behaviour change.**

**Process in simple way:**

| # | Class step | Technical ga em jarugutundi |
|---|---|---|
| 1 | **Start with already trained model** | Base / pre-trained model (GPT, Llama…) theeskuntam — zero nundi kaadu |
| 2 | **Prepare your own example data (custom data)** | *Prompt → ideal answer* pairs — sadharanam ga **JSONL** file lo vandala / velalla examples |
| 3 | **Show these examples to the model many times** | Training **epochs** — dataset motham konni saarlu model ki chupistaru |
| 4 | **Model slowly adjusts itself** | Prathi example lo **loss** chusi **weights konchem nudge** (gradient descent — Section 1.9 doubt laage) |
| 5 | **A new specialized model created** | Kotha weights tho **kotha model version** save — daanni call chesthe mee style lo answers |

```text
[Already trained model] + [Mee examples] ──(many rounds, weights slowly adjust)──→ [New specialized model]
       general                custom                                                  mee behaviour / style
```

#### Example — company customer support

Model ni **mee company style** lo customer questions ki answer cheyyinchali:

```text
Training examples (prompt → ideal answer):
  "Where is my order?"   → "Hi! 😊 Please share your order ID and I'll check right away."
  "I want a refund"      → "Sorry to hear that! Refunds are processed within 5–7 days…"
  ... (vandala nundi velalla examples)
```

Fine-tuning lo model **paata training loop ne** run chestundi — ideal answer lo next token predict → tappu entha (loss) → weights konchem nudge.
Tarvata **prathi saari cheppakunda** mee style lo answer chestundi.

**ChatGPT kuda fine-tuned model e!** Base GPT just text continue chestundi. Daanni *question → manchi answer* examples tho fine-tune chesaru
(**instruction tuning**), tarvata human ratings tho (**RLHF**) helpful + safe ga train chesaru. Andhuke ChatGPT mee sentence **continue cheyyakunda answer** istundi.

#### Model lopala em maarutundi?

- **Weights** — attention, feed forward, embedding rows kuda konchem maaravachu.
- **Vocabulary maaradu** — tokenizer same.
- **Chinna adjustments matrame** — already manchi model nundi start kabatti, pre-training kanna **chala takkuva data, compute** chalu.

#### Types

| Type | Em chestundi | Cost |
|---|---|---|
| **Full fine-tuning** | **Anni** weights update | Expensive — peddha GPUs kavali |
| **LoRA / PEFT** (parameter-efficient) | Original weights **freeze**, **chinna extra add-on weights** matrame train (tarachuga model lo **1% kanna takkuva**) | Cheap — okka GPU lo kuda — chala popular |
| **Instruction tuning** | *Question → answer* examples tho fine-tune — chat assistant chesadaniki | Base model ni ChatGPT laaga marche step |

#### Enduku vaadataru? — Fine-tuning reasons

![Fine-tuning — we can customize behaviour and response styles](../images/fine-tuning-customize-behaviour-styles.png)

**Class lo ichhina reason (Durga Sir):**

> **We can customize behaviour and response styles.**

Ide **main reason** — fine-tuning tho model **ela behave cheyyalo** and **ela answer ivvalo** mana avasaraniki tagga marchukovachu.

| Slide words | Ardham | Kinda table lo reasons |
|---|---|---|
| **Behaviour** | Model **em cheyyali, em cheyyakudadu** — ye pani lo expert ga undali | #9 Behaviour / safety, #1 Specific task lo better |
| **Response styles** | Answer **ela undali** — tone, length, format | #2 Consistent style / tone, #3 Fixed output format |

Migatha reasons (domain language, shorter prompts, chinna model, language support, privacy) — ee **customization valla vache extra benefits**.

> ⚠️ Gurthu pettukondi: Fine-tuning = **"ELA"** behave / respond cheyyali. **"EM facts"** cheppali ante — **RAG** (kinda "Common mistake" chudandi).

| # | Reason | Ardham | Example |
|---|---|---|---|
| 1 | **Specific task lo better** | General model anni panulu *okay* ga chestundi — fine-tune chesthe **okka pani lo expert** | Medical reports nundi diagnosis codes extract cheyyadam |
| 2 | **Consistent style / tone** | Prathi answer **same brand voice** lo — prompt lo prathi saari cheppakkarledu | Company support bot — always polite, emoji tho, short |
| 3 | **Fixed output format** | Output eppudu **exact format** lo (JSON, specific template) | Invoice text → always same JSON structure |
| 4 | **Domain language** | **Medical, legal, finance** lantivi special words, phrases baga ardham | Legal contracts lo clauses gurthinchadam |
| 5 | **Shorter prompts → cost + speed save** | Long instructions, examples prompt lo pettakkarledu — model ki already telusu → **takkuva input tokens** (Section 7.2) | 2,000-token instruction prompt badulu 50 tokens chalu |
| 6 | **Chinna model tho peddha model performance** | Narrow task ki fine-tune chesina **chinna, cheap model** peddha general model antha baga cheyyochu | Chinna model fast + cheap ga serve cheyyochu |
| 7 | **Language support** | General model weak unna language lo improve | Telugu customer chats tho fine-tune → better Telugu replies |
| 8 | **Privacy / own server** | Open models (Llama lantivi) ni mee data tho fine-tune chesi **mee server lone** run — data bayataki velladu | Hospital, bank lo sensitive data |
| 9 | **Behaviour / safety** | Model **em cheyyali, em cheyyakudadu** nerpinchadam | ChatGPT RLHF — harmful requests ki refuse cheyyadam |

#### Fine-tuning vs Prompting vs RAG — edi eppudu?

| | **Prompting** | **RAG** (semantic search — Section 1.9) | **Fine-tuning** |
|---|---|---|---|
| Weights maarutaya? | ❌ | ❌ | ✅ |
| Best for | Quick instructions | **Facts / knowledge** — mee documents nundi, roju maare info | **Style, format, behaviour**, specialised task |
| Update ela | Prompt edit | Documents add / replace | Malli train |
| Cost | Free / cheap | Medium | Ekkuva |
| Example | *"5 points lo cheppu"* | *"Maa policy PDF nundi answer ivvu"* | *"Eppudu maa brand tone lo reply"* / medical notes classify |

```text
Model ki kotha info / behaviour ivvadaniki 2 daarulu:

  CONTEXT WINDOW (weights maaravu)          WEIGHTS (permanent ga maarutayi)
  ├── Prompting                             └── Fine-tuning
  ├── Personal context (7.6)
  ├── RAG / semantic search (1.9)
  └── Web search (7.9)
```

**Common mistake ⚠️:** Model ki **facts** (ex: product prices) nerpinchadaniki fine-tune cheyyadam. Facts maarutu untayi, and fine-tuned model
vaatini inka **hallucinate** cheyyochu. **Knowledge kosam RAG**, **behaviour / style kosam fine-tuning** — real apps lo tarachuga **rendu kalipi** vaadataru.

#### Fine-tuning vs RAG — deep ga

Rendu **model ni mana avasaraniki tagga marchadaniki** vaadataru — kaani **pani poorthiga veru**.

**Real life example — Kotha employee 🧑‍💼:**

```text
FINE-TUNING = Employee ki TRAINING ivvadam
              → company tho ela matladali, ye format lo reports rayali — HABITS maaratayi
              → training ayyaka manual chudakunda ne aa style lo pani chestadu

RAG         = Employee desk meeda REFERENCE BOOK / company manual pettadam
              → question vachinappudu book open chesi correct info chusi cheptadu
              → book update chesthe ventane kotha info — employee ni malli train cheyyakkarledu
```

**Inko example — Student:** Fine-tuning = **coaching** (answer **ela rayalo** nerpinchadam). RAG = **open-book exam** (**em rayalo** book nundi).

##### Ela pani chestayi — pipelines

```text
FINE-TUNING  (okka saari, mundhe):
  [Base model] + [Examples: prompt → ideal answer] → training → [NEW model — weights maarayi]
  Usage:  question → NEW model → answer (mee style lo)

RAG  (prathi question ki):
  question → semantic search (Section 1.9) → mee documents nundi relevant chunks
           → [question + chunks] context window lo → SAME model (weights maaravu) → answer (documents base chesukoni)
```

##### Side by side comparison

| | **Fine-tuning** | **RAG** |
|---|---|---|
| **Main pani** | **Behaviour / style** maarchadam — *"ELA"* | **Knowledge / facts** ivvadam — *"EM"* |
| **Model weights** | ✅ Maarutayi (kotha model) | ❌ Maaravu — context window lo text add |
| **Data type** | *Prompt → ideal answer* **examples** | Mee **documents** (PDFs, policies, manuals, DB) |
| **Latest info** | ❌ Training time data varake — malli train cheyyali | ✅ Document update chesthe **ventane** kotha info |
| **Facts hallucination** | Facts nerpisthe inka **hallucinate** cheyyochu | Documents nundi chusi chepthundi → **takkuva** (poorthiga zero kaadu) |
| **Sources / citations** | ❌ Ye source nundi ani cheppaledu | ✅ Ye document / chunk nundi ani **chupinchochu** |
| **Update cost** | Malli training — time + GPU kharchu | Documents add / replace — cheap, fast |
| **Setup cost** | Data prepare + training (ekkuva) | Vector DB + embeddings (medium) |
| **Per-question cost / speed** | Chinna prompt → **fast, takkuva tokens** | Search step + chunks prompt lo → **konchem slow, ekkuva tokens** |
| **Private data** | Data model lo kalisipotundi — delete cheyyadam kashtam | Data DB lo — access control, delete easy |
| **Best examples** | Support bot tone, medical report format, JSON output | Company policy Q&A, product catalog, latest docs chatbot |

##### Edi eppudu? — Decision

```text
Mee problem enti?
  │
  ├── "Model ki MAA INFO teliyadu / latest info kavali / sources chupinchali"
  │        → RAG ✅
  │
  ├── "Info telusu, kaani ANSWER STYLE / FORMAT / TONE correct ga ledu, prathi saari maarutundi"
  │        → FINE-TUNING ✅
  │
  └── "Rendu kavali — maa info + maa style"
           → RAG + FINE-TUNING kalipi ✅
```

**Mundu edi try cheyyali?** — Sadharanam ga order: **Prompting → RAG → Fine-tuning**.
Prompt tho pani ayipothe chalu (cheap). Knowledge problem aithe RAG. Inka style / consistency problem unte appudu fine-tuning.

##### Rendu kalipi — real example 🏥

Hospital chatbot:

| Kavalsindi | Edi vaadali | Enduku |
|---|---|---|
| Reports eppudu **same medical format** lo, **formal tone**, creativity ledu | **Fine-tuning** | Behaviour / style — Durga Sir eg-2 |
| Latest **treatment guidelines**, **hospital policies**, doctor timings | **RAG** | Facts — roju maarutayi, source chupinchali |

```text
Patient question → RAG: latest guidelines / policy chunks vetuku
                → Fine-tuned model (medical format + tone nerchukunnadi) ki [question + chunks]
                → Answer: correct facts (RAG nundi) + correct format (fine-tuning nundi) ✅
```

> **Oka line lo:** **Fine-tuning = model ki "ELA" behave cheyyalo nerpinchadam** (weights maarutayi — tone, format, consistency).
> **RAG = model ki "EM" cheppalo documents nundi ivvadam** (weights maaravu — latest facts, sources).
> Employee ki **training** vs desk meeda **reference book**. Real apps lo tarachuga **rendu kalipi**.

#### Fine-tuning ki em kavali?

| Kavalsindi | Enduku |
|---|---|
| **Quality data** (vandala – velalla examples) | Tappu examples isthe tappu ne nerchukuntundi — *garbage in, garbage out* |
| **GPU / cloud** | Training compute (LoRA aithe takkuva) |
| **Base model** | Open model (Llama, Mistral) leda provider fine-tuning API (OpenAI lantivi) |
| **Evaluation** | Fine-tune tarvata nijam ga better ayyinda ani test — konni saarlu paata skills **marchipovachu** (*catastrophic forgetting*) |

> **Oka line lo:** Fine-tuning = already train ayina model ni **chinna, focused data** tho inka train chesi **weights adjust** cheyyadam.
> **Enduku** — specific task lo expert, consistent style / format, domain language, shorter prompts (cost save), chinna model tho manchi results, privacy.
> **Facts kosam RAG, behaviour kosam fine-tuning.** Pre-training = MBBS, fine-tuning = specialisation.

### 7.11 RAG Full Architecture — Transformer, Attention anni ela kalisi pani chestayi?

**Doubt:** RAG lo kuda transformer, attention concepts untaya?
**Answer: Avunu, poorthiga!** RAG transformer ni **replace cheyyadu** — RAG = **rendu transformers** + madhyalo oka **search step**.
Tokenizer, embeddings, positional encoding, attention, Add & Norm, feed forward — anni **rendu models lo** untayi.

Ee section lo mee **career coach RAG project** ([rag_engine.py](../Project-ai_career_coach_rag/ai_career_coach_rag/src/rag_engine.py)) ne example ga theeskuntam.

---

#### Full Architecture Diagram

```text
╔════════════════════════════ PHASE 1 — INDEXING (okka saari, mundhe) ════════════════════════════╗
║                                                                                                   ║
║  [Resume + Job Description text]                                                                  ║
║        ↓                                                                                          ║
║  ① LOADER  → text ni Document objects ga                         (transformer ❌)                 ║
║        ↓                                                                                          ║
║  ② CHUNKER → 800 characters chunks, 150 overlap                   (transformer ❌)                 ║
║        ↓     RecursiveCharacterTextSplitter                                                       ║
║  ┌─────────────────────────────────────────────────────────────┐                                  ║
║  │ ③ EMBEDDING MODEL — all-MiniLM-L6-v2   TRANSFORMER #1 ✅     │                                  ║
║  │   (ENCODER-only — BERT style)                                │                                  ║
║  │   tokenizer → token embeddings ⊕ position                    │                                  ║
║  │   → 6 × [Multi-Head SELF-Attention (NO mask)                 │                                  ║
║  │          → Add & Norm → Feed Forward → Add & Norm]           │                                  ║
║  │   → POOLING (anni token vectors average) → 384-dim vector    │                                  ║
║  └─────────────────────────────────────────────────────────────┘                                  ║
║        ↓                                                                                          ║
║  ④ VECTOR DATABASE — ChromaDB                                     (transformer ❌)                 ║
║     prathi chunk ki: [384-dim vector] + [chunk TEXT] + [metadata: resume / JD]                    ║
╚═══════════════════════════════════════════════════════════════════════════════════════════════════╝

╔════════════════════════════ PHASE 2 — QUERY (prathi question ki) ═══════════════════════════════╗
║                                                                                                   ║
║  [User question: "What skills am I missing for this job?"]                                        ║
║        ↓                                                                                          ║
║  ⑤ SAME EMBEDDING MODEL (TRANSFORMER #1) → question ki 384-dim vector                            ║
║        ↓                                                                                          ║
║  ⑥ SIMILARITY SEARCH — ChromaDB lo cosine similarity → top-k (k=5/6) chunks   (transformer ❌)     ║
║        ↓     retriever = vectorstore.as_retriever(search_kwargs={"k": k})                         ║
║  ⑦ PROMPT BUILDER — [system instruction] + [retrieved chunks TEXT] + [question]  (transformer ❌)  ║
║        ↓     ChatPromptTemplate                                                                   ║
║  ┌─────────────────────────────────────────────────────────────┐                                  ║
║  │ ⑧ LLM — llama-3.1-8b-instant (Groq)   TRANSFORMER #2 ✅      │                                  ║
║  │   (DECODER-only — GPT style)                                 │                                  ║
║  │   SONTHA tokenizer → internal embeddings ⊕ position          │                                  ║
║  │   → N × [MASKED Multi-Head Self-Attention                    │                                  ║
║  │          → Add & Norm → Feed Forward → Add & Norm]           │                                  ║
║  │   → Linear → Softmax → next token → 🔴 RED LOOP              │                                  ║
║  └─────────────────────────────────────────────────────────────┘                                  ║
║        ↓                                                                                          ║
║  ⑨ ANSWER + SOURCES (ye chunks nundi vachindo)                                                    ║
╚═══════════════════════════════════════════════════════════════════════════════════════════════════╝
```

**9 components lo — 2 transformers (③/⑤ and ⑧)**, migathavi plain code / maths. **Intelligent pani** chesedi aa rendu transformers e.

---

#### Prathi component — step by step explanation

Example question: **"What skills am I missing for this job?"**

---

**① Loader — documents load**

| | |
|---|---|
| 📥 Input | Resume text, Job Description (JD) text |
| ⚙️ Em jarugutundi | Text ni `Document` objects ga marchi, **metadata** (source = resume / JD) add |
| 📤 Output | 2 Documents |
| 🧠 Transformer? | ❌ Ledu — just file reading |

---

**② Chunker — chinna pieces**

| | |
|---|---|
| 📥 Input | 2 Documents |
| ⚙️ Em jarugutundi | `RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=150)` — prathi chunk ~800 characters, pakka chunks madhya 150 characters **common** (sentence madhyalo cut ayina context poakunda) |
| 📤 Output | Ex: 12 chunks — *"Skills: Python, SQL, Pandas…"*, *"Required: Docker, AWS, ML deployment…"* |
| 🧠 Transformer? | ❌ Ledu (Semantic chunking aithe embedding model vaadutundi — `RAG/chunking/SemanticChunking.py`) |

**Enduku chunks?** — Motham document okka vector ayithe meaning **dilute** avutundi, and LLM context window lo **anni pattavu** (Section 7.2). Chinna chunks → **accurate search**, avasaram unnavi matrame LLM ki.

---

**③ Embedding model — TRANSFORMER #1 (Encoder)**

| | |
|---|---|
| 📥 Input | Prathi chunk TEXT |
| ⚙️ Em jarugutundi | Chunk ni **encoder transformer** lo pampi **okka sentence vector** |
| 📤 Output | Prathi chunk ki **384 numbers** vector (external embedding — Section 1.9) |
| 🧠 Transformer? | ✅ **Avunu — encoder-only** |

**Lopala em jarugutundi? (mee notes concepts tho):**

```text
"Required: Docker, AWS, ML deployment experience"
   ↓ ① MiniLM SONTHA tokenizer → subword tokens (Section 1.9)
   ↓ ② internal token embeddings ⊕ positional encoding (Section 4.6)
   ↓ ③ 6 layers × encoder block:
   │     Multi-Head SELF-Attention — NO MASK (Section 4.1.2)
   │       "Docker" → "deployment", "AWS" ni chustundi — VENAKA + MUNDU rendu
   │     Add & Norm → Feed Forward → Add & Norm   (Section 4.6 — encoder)
   ↓ ④ prathi token ki context-aware vector
   ↓ ⑤ POOLING — anni token vectors AVERAGE → OKKA vector      ← GPT lo ledu, kotha part
[0.12, -0.48, 0.91, …]  (384 numbers)
```

**Enduku mask ledu?** — Ikkada **generate cheyyadam ledu**, motham sentence **ardham chesukovali** — kabatti prathi word **rendu vaipula** chudali. Daachalsina "future" ledu.

**Model size (published):** all-MiniLM-L6-v2 — **6 layers, 384-dim, 12 heads, ~22M parameters** — chala chinnadi, mee laptop lo kuda fast ga run avutundi, API key avasaram ledu.

---

**④ Vector Database — ChromaDB**

| | |
|---|---|
| 📥 Input | 12 chunks × (384-dim vector + text + metadata) |
| ⚙️ Em jarugutundi | Disk lo save (`persist_directory`) — next time malli embed cheyyakkarledu |
| 📤 Output | Searchable vector index |
| 🧠 Transformer? | ❌ Ledu — storage |

```text
ChromaDB:
  id   vector (384)              text                                         metadata
  0    [0.21, -0.10, …]          "Skills: Python, SQL, Pandas, Matplotlib…"   resume
  1    [0.05,  0.33, …]          "Projects: Sales dashboard using Pandas…"    resume
  ...
  7    [0.12, -0.48, …]          "Required: Docker, AWS, ML deployment…"      JD
  8    [0.40,  0.02, …]          "Nice to have: Spark, Airflow…"              JD
```

---

**⑤ Question embedding — SAME Transformer #1**

| | |
|---|---|
| 📥 Input | *"What skills am I missing for this job?"* |
| ⚙️ Em jarugutundi | **Step ③ lo vaadina SAME model** tho question ni vector ga |
| 📤 Output | Question ki 384-dim vector |
| 🧠 Transformer? | ✅ Avunu — same encoder |

⚠️ **Same model kavali** — veru model aithe vectors veru "language" lo untayi, compare cheyyalem (Section 1.9 — internal vs external).

---

**⑥ Similarity search — cosine similarity**

| | |
|---|---|
| 📥 Input | Question vector + ChromaDB lo anni chunk vectors |
| ⚙️ Em jarugutundi | Prathi chunk tho **cosine similarity** (Section 1.9) → highest **k = 5/6** chunks |
| 📤 Output | Top chunks — **TEXT** |
| 🧠 Transformer? | ❌ Ledu — plain maths |

```text
Question vector  vs  chunk vectors (ardham kosam scores):
  chunk 7  "Required: Docker, AWS, ML deployment…"       → 0.71 ✅
  chunk 0  "Skills: Python, SQL, Pandas…"                → 0.66 ✅
  chunk 8  "Nice to have: Spark, Airflow…"               → 0.63 ✅
  chunk 1  "Projects: Sales dashboard…"                  → 0.41 ✅
  chunk 3  "Education: B.Tech 2021…"                     → 0.12 ❌ (top-k lo ledu)
```

---

**⑦ Prompt builder**

| | |
|---|---|
| 📥 Input | Top chunks TEXT + question |
| ⚙️ Em jarugutundi | `ChatPromptTemplate` tho okka prompt ga kalupu |
| 📤 Output | LLM ki velle full prompt **TEXT** |
| 🧠 Transformer? | ❌ Ledu — string formatting |

```text
System: You are a career coach. Answer ONLY using the context below.
        If the answer is not in the context, say you don't know.         ← hallucination taggadaniki (Section 7.3)

Context:
  [Resume] Skills: Python, SQL, Pandas, Matplotlib...
  [JD] Required: Docker, AWS, ML deployment experience...
  [JD] Nice to have: Spark, Airflow...
  [Resume] Projects: Sales dashboard using Pandas...

Question: What skills am I missing for this job?
```

> ⚠️ Ikkada **vectors levu — TEXT matrame**. Step ③ / ⑥ lo vectors **vetakadaniki** matrame vaadam.

---

**⑧ LLM — TRANSFORMER #2 (Decoder)**

| | |
|---|---|
| 📥 Input | Full prompt TEXT |
| ⚙️ Em jarugutundi | Decoder transformer prompt chadivi, answer **token by token** rastundi |
| 📤 Output | Answer text |
| 🧠 Transformer? | ✅ **Avunu — decoder-only** |

**Lopala em jarugutundi? (mee notes concepts tho):**

```text
Full prompt TEXT
   ↓ ① Llama SONTHA tokenizer → tokens (MiniLM tokenizer kaadu!)
   ↓ ② Llama internal embeddings (4,096-dim per token) ⊕ position
   ↓ ③ PREFILL — prompt tokens anni OKE SAARI parallel (Section 4.4)
   ↓ ④ N layers × decoder block:
   │     MASKED Multi-Head Self-Attention (Section 4.1.2) — past tokens matrame
   │     Add & Norm → Feed Forward → Add & Norm
   ↓ ⑤ Linear → Softmax → next token (Section 4.3)
   ↓ ⑥ 🔴 RED LOOP — token add chesi malli (KV cache tho fast) → [END] varaku
"You are missing Docker, AWS and ML deployment experience. Spark and Airflow are nice-to-have..."
```

**Attention ikkade RAG ki heart ❤️** — answer rasetappudu, answer tokens **context chunk tokens** ni **attention** tho chustayi:

```text
Rastunna token: "Docker"
   attention → [JD] "Required: Docker, AWS, ML deployment"   ← HIGH weight ✅
             → [Resume] "Skills: Python, SQL, Pandas"         ← medium (Docker LEDU ani compare)
             → System instruction                             ← low
```

- Model ki **resume lo Docker ledu, JD lo undi** ani telisedi **attention** valle — rendu chunks ni compare chesi.
- Attention sariga pani cheyyakapothe — chunks unna **ignore** chesi training memory nundi guess chestundi (hallucination).
- Andhuke **chala chunks / irrelevant chunks** isthe problem — attention **spread** ayyi important chunk miss (*lost in the middle* — Section 7.2).
- `temperature=0.2` — takkuva randomness → **facts ki stick** avvadaniki (Section 7.4).

---

**⑨ Answer + Sources**

| | |
|---|---|
| 📤 Output | Answer text + ye chunks vaadamo (`source_docs`) |
| 💡 | Sources chupisthe user **verify** cheyyochu — RAG advantage (fine-tuning lo ledu — Section 7.10) |

---

#### Rendu transformers — side by side

| | **Transformer #1 — Embedding model** | **Transformer #2 — LLM** |
|---|---|---|
| Mee project lo | `all-MiniLM-L6-v2` | `llama-3.1-8b-instant` (Groq) |
| Type | **Encoder-only** (BERT style) | **Decoder-only** (GPT style) |
| Section 4.6 diagram lo | **Left side** (encoder) | **Right side** (decoder, cross-attention lekunda) |
| Attention | Multi-head self-attention — **NO mask** (rendu vaipula) | Multi-head **MASKED** self-attention (past matrame) |
| Tokenizer | Sontha (MiniLM) | Sontha (Llama) — **veru** |
| Embedding size | 384 | 4,096 |
| Chivari step | **Pooling** → okka sentence vector | **Linear + Softmax** → next token |
| Red loop? | ❌ Okka saari run | ✅ Token by token |
| Ekkada run | Mee laptop (local) | Groq cloud (API) |
| Pani | **Vetakadaniki** (search) | **Rayadaniki** (generate) |
| Phases | Indexing (③) + Query (⑤) | Query (⑧) matrame |

---

#### Component summary table

| # | Component | Transformer? | Attention type | Input → Output | Mee code |
|---|---|---|---|---|---|
| ① | Loader | ❌ | — | Files → Documents | `create_documents()` |
| ② | Chunker | ❌ | — | Documents → chunks | `split_documents()` — 800 / 150 |
| ③ | Embedding model | ✅ Encoder | Self-attn, no mask | Chunk text → 384 vector | `get_embeddings()` |
| ④ | Vector DB | ❌ | — | Vectors → stored index | `build_vectorstore()` — Chroma |
| ⑤ | Query embedding | ✅ Encoder (same) | Self-attn, no mask | Question → 384 vector | (retriever lopala) |
| ⑥ | Similarity search | ❌ | — | Vectors → top-k chunks | `retrieve_context()` — k=5/6 |
| ⑦ | Prompt builder | ❌ | — | Chunks + question → prompt | `ChatPromptTemplate` |
| ⑧ | LLM | ✅ Decoder | **Masked** multi-head self-attn | Prompt → answer | `get_llm()` — Groq Llama |
| ⑨ | Output | ❌ | — | Answer + sources | `run_career_coach()` |

---

#### Ekkada problems ravachu? (debug checklist)

| Problem | Ye component | Fix |
|---|---|---|
| Correct chunk **raaledu** | ② Chunker / ③ Embedding / ⑥ k | Chunk size tune, better embedding model, k penchu, hybrid search |
| Chunks vachayi kaani answer **tappu** | ⑧ LLM attention | Takkuva + relevant chunks, clear instruction (*"only from context"*), re-ranker |
| Answer chunks lo leni info cheppindi | ⑧ LLM (hallucination) | *"If not in context, say you don't know"*, low temperature |
| Embedding model maarcha — search **broke** | ③ / ⑤ mismatch | Documents anni **malli embed** (paata vectors veru language) |
| Telugu documents ki weak results | ③ Embedding model | Multilingual embedding model |
| Slow / costly | ⑧ chala chunks | k taggu, chunks chinnaga, summary |

**Optional extra — Re-ranker:** Chala RAG systems ⑥ tarvata **3rd transformer** (cross-encoder) pedatayi — question + prathi chunk ni **kalipi** okka model lo
pampi (attention rendintini oke saari chustundi) **inka accurate score**. Tarvata best chunks matrame LLM ki.

---

> **Oka line lo:** RAG = **Encoder transformer** (chunks + question ni vectors ga — self-attention, no mask, pooling) → **plain maths search** (cosine, top-k)
> → **chunks TEXT prompt lo** → **Decoder transformer** (masked attention tho chunks chadivi, red loop lo answer rastundi).
> Mee notes lo unna **tokenizer, embeddings, positional encoding, attention, Add & Norm, feed forward, softmax** — anni **rendu models lo** pani chestayi.
> Madhyalo velledi **text matrame**, vectors kaadu.


### 📝 Revision Notes — Section 7

**⭐ Important Points**
- Model ki **memory ledu** — prati request lo full chat history.
- **Token limit = input + output tokens**; context window daatite old tokens drop.
- Tokens ekkuva → memory, compute, latency, **cost** ekkuva.
- **Hallucination** = confident ga wrong — likely text predict, facts lookup kaadu.
- **Temperature** — same prompt different answers.
- Memory types: **context window** (whiteboard, temporary), **personal context** (diary, across chats), **training knowledge** (weights).
- Limitations: no real understanding, hallucination, no real-time awareness (tools lekapothe), no responsibility.
- Web search: search results text **context window lo** — weights maaravu.
- **Fine-tuning** = weights maarchadam — style/behaviour; **RAG** = facts/knowledge from documents.
- RAG: **encoder** (embeddings) → vector search → chunks text prompt lo → **decoder** LLM answer.

**💡 Tips**
- Long chats lo kotha chat start / summary — token limit, cost save.
- Facts kosam fine-tune cheyyakandi — **RAG**; style kosam fine-tune.
- RAG debug: first **retrieval** check (chunks correct aa?), taruvata LLM prompt.
- Embedding model maarite documents anni **re-embed**.

**❌ Common Confusions**
- "ChatGPT memory = model gurtu pettukuntundi" — app history/personal context malli pamputundi.
- "Web search tho model learn chestundi" — kaadu, context matrame.
- "Fine-tuning tho latest facts" — wrong tool, RAG vaadandi.

### 🧪 Test Yourself — Section 7 (15 Interview Questions)

1. Does an LLM remember previous messages? How does ChatGPT seem to remember?
2. What is a context window / token limit?
3. Why are token limits needed?
4. Why do tokens cost money?
5. What is hallucination and why does it happen?
6. How can hallucination be reduced?
7. Why does the same prompt give different answers?
8. Context window vs personal context — difference?
9. What is training knowledge and why does the model not know recent events?
10. What are GPT's main strengths?
11. What are GPT's main limitations?
12. How does web search with sources work with the token mechanism?
13. What is fine-tuning and what changes inside the model?
14. Fine-tuning vs prompting vs RAG — when to use each?
15. Explain the RAG architecture and where Transformers are used in it.

<details>
<summary>✅ Answers (first try yourself, then open)</summary>

1. Ledu — app prati request lo full chat history malli pamputundi.
2. Okka interaction lo model read + write cheyyagalige max tokens (input + output).
3. Memory, compute, speed control — fast, stable, efficient; attention cost tokens tho fast ga perugutundi.
4. Prati token ki GPU compute + memory — providers input/output tokens batti charge.
5. Confident ga wrong info — likely text predict chestundi, facts verify cheyyadu, data gaps.
6. Context/sources ivvadam, "don't know" allow, low temperature, verify, RAG.
7. Temperature/sampling randomness — probability nundi token select.
8. Context window = current chat, temporary; Personal context = user details across chats, app DB lo.
9. Weights lo unna training data knowledge — training cutoff taruvata info ledu.
10. Concepts explain, complex topics break, examples, emails/resumes/docs drafting.
11. No real understanding/emotions, hallucination, no real-time info, no responsibility.
12. Search results text ni context window lo pettu — model aa text chadivi answer + links; weights maaravu.
13. Specific data tho extra training — model weights update.
14. Prompting = quick instructions; RAG = facts from docs; Fine-tuning = style/format/behaviour.
15. Loader → chunker → encoder embeddings → vector DB → query embedding → similarity search → prompt → decoder LLM → answer + sources.

</details>

---

[← Index](README.md)
