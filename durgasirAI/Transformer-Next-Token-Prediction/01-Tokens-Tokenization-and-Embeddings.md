## 1. Token ante enti? (Modati nunchi)

### 🧭 3D Architecture Diagram — Section 1 antha oka chupu lo

> Revise chese mundu ee **2 pictures** chudandi — ee section motham indulo undi. (Picture click chesthe full size lo open avutundi.)

![3D architecture — Step 1 Text, Step 2 Tokenizer (tiktoken cl100k_base), Step 3 Tokens, Step 4 Token IDs on the top row run on our computer; Step 5 Embeddings, Step 6 Transformer, Step 7 Next token inside the model; Step 8 Decode back to text; loop back to Step 5 token by token](../images/tokens-3d-architecture-1-full-journey.png)

**Picture 1 lo gurtupettukovalsinavi:**
- **Top row (Step 1–4) = tiktoken, mana computer lo** — text ni tokens ga kosi IDs istundi. Model call ledu, embeddings ivvadu (1.4–1.6).
- **Bottom row (Step 5–7) = model lopala** — ID → embedding vector → transformer → next token (1.7).
- **Step 8 Decode** malli tiktoken pani — IDs → text (1.8).
- **Loop:** prathi kotha token sequence ki add ayyi malli Step 5 nunchi — anduke **token by token, word by word kaadu** (1.1).
- Blue colour **light → dark** = journey lopaliki veltondi.

![Token types for "unbelievable" — word 1 token, subword un believ able 3 tokens (best, used by GPT Claude Llama), character 12 tokens; Token ID 101 vs embedding features food 10 machine 0 round 8 wheels 0 grow 10; 3D embedding space with Apple and Orange close, Car and Bike close, Apple and Car far](../images/tokens-3d-architecture-2-types-id-embedding-space.png)

**Picture 2 lo gurtupettukovalsinavi:**
- **Token types:** word (vocab chala pedda, `[UNK]`) · **subword = BPE, LLMs vaadedi** · character (chala ekkuva tokens) (1.9).
- **Token ID = roll number** (`101` — meaning ledu) · **Embedding = full profile** (`[10, 0, 8, 0, 10]` — meaning undi).
- **Embedding space:** Apple–Orange daggara, Car–Bike daggara, Apple–Car dooram → **semantic search** ide vaadutundi.
- Real models lo features **velallo** — training lo tane nerchukuntayi, "food" laanti labels undavu.

**Picture lo levu, kani gurtupettukondi:** Model maarithe tokenizer maarutundi (gpt-4o `o200k_base` ~2 lakh vs gpt-3.5 `cl100k_base` ~1 lakh) · Tokenizer **case-sensitive** (`Hello` ≠ `hello`) · **Internal** embeddings (LLM lopala, prathi token ki) vs **External** (search kosam, prathi chunk ki, vector DB lo).

---

Model ki "Hi" ane word teliyadu. Daaniki numbers matrame telusu.
Andhuke mundu text ni **tokens** ga break chestaru.

```text
"Hi How can I Help you"
        |
        v  tokenizer
["Hi"] ["How"] ["can"] ["I"] ["Help"] ["you"]
        |
        v  prathi token ki oka ID
[1234]  [567]  [890]  [40]  [4321]   [345]
```

Token eppudu full word kaadu — kondaru saarlu mukkalu avutundi:

| Text | Tokens ela split avutayo |
|---|---|
| `Hi` | `["Hi"]` — oke token |
| `Hyderabad` | `["Hyder", "abad"]` — rendu mukkalu |
| `unbelievable` | `["un", "believ", "able"]` — moodu mukkalu |

**Rough rule:** English lo **1 token ≈ 0.75 word**. Ante 100 words ≈ 130 tokens.
Idi gurthu pettukondi — API bill ee tokens meeda ne calculate avutundi.

### 1.1 Token vs Word — idi chala important

> **Model oka token at a time generate chestundi. Oka word at a time KAADU.**

Chala mandi "LLM word by word rastundi" antaru — **adi thappu**. Nijam ga
generate ayyedi **token**, and oka token ante oka full word kaakapovachu.

```text
Model "unbelievable" ani rayali anukondi:

  Word-by-word aithe:     1 step   -->  "unbelievable"

  Token-by-token reality: step 1   -->  "un"
                          step 2   -->  "believ"
                          step 3   -->  "able"
```

Ante **3 separate runs**, 3 forward passes, 3 softmax picks. Screen meeda meeru
`un` chustaru, tarvata `believ`, tarvata `able` — chala fast ga jarugutundi
kabatti oka word la kanipistundi, antey.

**Enduku ee difference matter avutundi:**

| Point | Explanation |
|---|---|
| **Speed** | "tokens per second" ani cheptaru, words per second kaadu. Telugu / Hindi text lo oke word ki 4-5 tokens padatayi — andhuke avi slow ga generate avutayi |
| **Cost** | Billing tokens meeda jarugutundi. `Hyderabad` oka word, kaani 2 tokens — rendintiki charge avutundi |
| **Spaces** | Space kuda token lo part. `" help"` (mundu space tho) and `"help"` — ivi **rendu veru tokens**, veru IDs |
| **Strawberry problem** | `strawberry` lo enni `r` unnayo LLM thappu cheptundi. Endukante adi letters chudaledu — `["str", "aw", "berry"]` ane 3 chunks matrame chusindi |

Common ga chepthe: **frequent English words** (the, is, help, you) usually oke
token. **Rare words, names, numbers, Telugu/Hindi text, code symbols** — avi
chinna mukkalu ga split avutayi.

```text
"Hi How can I help you"   ->  6 tokens    (prathi word oke token — lucky case)
"Hyderabad lo unnanu"     ->  5-6 tokens  (Hyder|abad|lo|unn|anu)
```

> **Board gurinchi oka note:** Durga Sir board meeda `Hi`, `How`, `can`, `I`,
> `Help`, `you` — ivi anni **oke token** words. Andhuke aa example lo token
> and word same ga kanipistayi. Teaching ki adi manchi choice, kaani nijam lo
> eppudu ala undadu. Gurthu pettukondi: **unit = token, word kaadu.**

### 1.2 Tiktokenizer demo — ChatGPT ki nijamga em velthundi? (Class demo)

![Tiktokenizer — gpt-4o chat tokens demo](../images/tiktokenizer-gpt4o-chat-tokens.png)

Class lo Durga Sir **Tiktokenizer** website (`tiktokenizer.vercel.app`) lo
chupincharu — mana message ChatGPT ki velle mundu **tokens** ga ela marutundo.

#### Mundu konni technical words — simple meanings

| Term | Simple meaning |
|---|---|
| **Tiktokenizer** | Free website — text type chesthe, adi enni tokens, ye token IDs ga marutundo chupistundi |
| **tiktoken** | OpenAI tayaru chesina **tokenizer** library. Tiktokenizer website deenine use chestundi |
| **Tokenizer** | Text ni tokens ga kosi, prathi token ki number (ID) ichhe tool |
| **gpt-4o** | OpenAI model peru. Prathi model ki **sontha tokenizer** untundi — andhuke top-right lo model select chestaru |
| **Token ID** | Prathi token ki vocabulary lo unna fixed number (e.g. `Hi` → `12194`) |
| **Token count** | Motham enni tokens ayyayo — API billing, context window limit ivi ee count meeda depend avutayi |
| **Role** | Message evaru pampincharu ani label — `System`, `User`, `Assistant` |
| **Special tokens** | Normal words kaadu — message **start, end, separator** chupinche hidden marker tokens (`<|im_start|>` laantivi) |

#### Demo lo em type chesaru?

```text
System  →  "Hi How are you"
User    →  (empty — emi type cheyyaledu)
```

Kani **Token count = 15** vachindi! "Hi How are you" lo 4 words e unnayi kada —
migatha 11 tokens ekkada nundi vachayi? 🤔 Ade ee demo lo asalu lesson.

#### Model ki nijamga velle text (chat format)

Manam chat box lo type chese message **direct ga** model ki velladu. Mundu
**special tokens** tho wrap chesi, oka format lo pampistaru:

```text
<|im_start|>system<|im_sep|>Hi How are you<|im_end|>
<|im_start|>user<|im_sep|><|im_end|>
<|im_start|>assistant<|im_sep|>
```

| Special token | Full form | Simple meaning |
|---|---|---|
| `<|im_start|>` | **I**nput **M**essage start | "Kotha message start avutundi" |
| `<|im_sep|>` | **I**nput **M**essage **sep**arator | "Role peru ayipoyindi, ikkada nundi content" |
| `<|im_end|>` | **I**nput **M**essage end | "Ee message ayipoyindi" |

> `im` ante sadharanam ga **"input message"** ani explain chestaru — idi OpenAI
> chat format (ChatML ani antaru — **Chat** **M**arkup **L**anguage).

#### Prathi token — ID tho (15 tokens)

| # | Token | Token ID | Type |
|---|---|---|---|
| 1 | `<|im_start|>` | 200264 | Special — message start |
| 2 | `system` | 17360 | Role name |
| 3 | `<|im_sep|>` | 200266 | Special — separator |
| 4 | `Hi` | 12194 | Content word |
| 5 | ` How` | 3253 | Content word (mundu space tho) |
| 6 | ` are` | 553 | Content word |
| 7 | ` you` | 481 | Content word |
| 8 | `<|im_end|>` | 200265 | Special — message end |
| 9 | `<|im_start|>` | 200264 | Special — message start |
| 10 | `user` | 1428 | Role name |
| 11 | `<|im_sep|>` | 200266 | Special — separator |
| 12 | `<|im_end|>` | 200265 | Special — end (user message empty) |
| 13 | `<|im_start|>` | 200264 | Special — message start |
| 14 | `assistant` | 173781 | Role name |
| 15 | `<|im_sep|>` | 200266 | Special — separator |

**Lekka (count):**

```text
Content words (Hi, How, are, you)   →  4 tokens
Role names (system, user, assistant) →  3 tokens
Special tokens (im_start/sep/end)    →  8 tokens
                                      -----------
Motham                               → 15 tokens ✅
```

#### Ee demo nundi nerchukovalsina points

1. **Same token ki eppudu same ID.** `<|im_start|>` moodu saarlu vachindi — moodu
   saarlu `200264` e. Tokenizer oka fixed dictionary laantidi.
2. **Space kuda token lo bhaagam.** `" How"` (mundu space tho) okka token. Andhuke
   `How` and `" How"` ki IDs veru avvachu.
3. **Special token IDs chala pedda numbers** (200264+). Endukante avi vocabulary
   **chivara** add chesina extra tokens — normal words kaadu.
4. **Hidden tokens kuda count avutayi.** Meeru 4 words type chesina, model ki 15
   tokens velthayi. API lo **billing** and **context window** — rendu ee motham
   count meeda e.
5. **Chivara `assistant<|im_sep|>` enduku?** Idi model ki signal — *"ippudu nee
   turn, assistant ga answer rayi"*. Model ikkada nundi **next token prediction**
   start chestundi (section 2, 4.3 lo chusina loop). Answer ayipogane adi
   `<|im_end|>` token generate chesi aagipotundi.

```text
Model chustundi:  ...<|im_start|>assistant<|im_sep|>
Model predict:    "I'm" → " fine" → "," → " thank" → " you" → <|im_end|>  (STOP)
```

> **Oka line lo:** Mana chat message model ki velle mundu roles + special tokens
> tho wrap avutundi, tarvata prathi piece ki oka number (token ID) vastundi —
> model ki kanipinchedi ee numbers matrame.

### 1.3 Model maarithe token count kuda maarutundi (gpt-4o vs gpt-3.5-turbo)

![Tiktokenizer — gpt-3.5-turbo chat tokens demo](../images/tiktokenizer-gpt35-turbo-chat-tokens.png)

Same message — `System: "Hi How are you"`, `User: (empty)` — kaani top-right lo
model ni **gpt-4o** nundi **gpt-3.5-turbo** ki marchithe:

```text
gpt-4o         →  Token count = 15
gpt-3.5-turbo  →  Token count = 17   ← same text, different count!
```

**Enduku?** Endukante prathi model ki **sontha tokenizer** untundi — sontha
dictionary (vocabulary), sontha rules.

#### Konni technical words — simple meanings

| Term | Simple meaning |
|---|---|
| **Vocabulary** | Tokenizer ki telisina anni tokens list — prathi token ki oka ID. Oka dictionary laantidi |
| **Vocabulary size** | Aa dictionary lo enni tokens unnayi |
| **cl100k_base** | gpt-3.5-turbo / gpt-4 use chese tokenizer peru — **~1,00,000** tokens vocabulary |
| **o200k_base** | gpt-4o use chese kotha tokenizer — **~2,00,000** tokens vocabulary |
| **`\n` (newline)** | "Next line ki vellu" ane character (Enter key nokkinattu). Idi kuda oka token — ID `198` |

#### gpt-3.5-turbo lo prathi token (17 tokens)

| # | Token | Token ID | Type |
|---|---|---|---|
| 1 | `<|im_start|>` | 100264 | Special — message start |
| 2 | `system` | 9125 | Role name |
| 3 | `\n` | 198 | Newline (separator ga) |
| 4 | `Hi` | 13347 | Content word |
| 5 | ` How` | 2650 | Content word |
| 6 | ` are` | 527 | Content word |
| 7 | ` you` | 499 | Content word |
| 8 | `<|im_end|>` | 100265 | Special — message end |
| 9 | `\n` | 198 | Newline (messages madhya) |
| 10 | `<|im_start|>` | 100264 | Special — message start |
| 11 | `user` | 882 | Role name |
| 12 | `\n` | 198 | Newline (separator ga) |
| 13 | `<|im_end|>` | 100265 | Special — end (user message empty) |
| 14 | `\n` | 198 | Newline (messages madhya) |
| 15 | `<|im_start|>` | 100264 | Special — message start |
| 16 | `assistant` | 78191 | Role name |
| 17 | `\n` | 198 | Newline (separator ga) |

#### gpt-4o vs gpt-3.5-turbo — side by side

| Point | gpt-4o | gpt-3.5-turbo |
|---|---|---|
| Tokenizer | `o200k_base` (~2 lakh vocab) | `cl100k_base` (~1 lakh vocab) |
| Token count | **15** | **17** |
| Role tarvata separator | `<|im_sep|>` (special token) | `\n` newline (ID 198) |
| Messages madhya | Emi ledu | `\n` newline extra |
| `<|im_start|>` ID | 200264 | 100264 |
| `Hi` ID | 12194 | 13347 |
| ` How` ID | 3253 | 2650 |
| `assistant` ID | 173781 | 78191 |

**Extra 2 tokens ekkada nundi?** gpt-3.5-turbo lo messages madhya **2 extra
`\n` newlines** unnayi (`<|im_end|>` tarvata). Separator kuda `\n` e, kaani adi
gpt-4o lo `<|im_sep|>` ki badulu — count same. So 15 + 2 = **17** ✅

#### Ee demo nundi nerchukovalsina points

1. **Token count model ni batti maarutundi.** Same text, different model →
   different count. "Ee text = X tokens" ani fixed ga cheppalemu — **ye model?**
   ani adagali.
2. **Same word ki model batti different ID.** `Hi` gpt-4o lo `12194`,
   gpt-3.5 lo `13347`. Token IDs okka model nundi inko model ki **copy cheyyalemu**.
3. **Pedda vocabulary = sadharanam ga takkuva tokens.** gpt-4o (2 lakh vocab) lo
   ekkuva words / word-pieces **oke token** ga untayi — especially Telugu, Hindi
   laanti English kaani languages lo chala takkuva tokens avutayi.
4. **Takkuva tokens = takkuva cost + ekkuva space.** API billing tokens meeda;
   context window kuda tokens lo. Kotha tokenizer tho same text ki takkuva
   kharchu, context lo ekkuva text pattutundi.

> **Oka line lo:** Prathi model ki sontha tokenizer (dictionary) untundi —
> andhuke same text ki model batti token count, token IDs rendu maarutayi.

### 1.4 tiktoken library — enti, enduku use chestaru?

**tiktoken** = OpenAI tayaru chesina free **Python library**. Text ni tokens ga
kosi, token IDs ga marchutundi — ChatGPT models lopala use chese **same tokenizer** ide.
Mana demo lo chusina **Tiktokenizer website** kuda lopala ee library ne use chestundi
(website = chudadaniki, library = code lo use cheyyadaniki).

**Deeni use enti?**

- **Token count telusukovadam** — API ki pampe mundu, mana text enni tokens o check cheyyochu.
- **Cost estimate** — API billing tokens meeda, so mundhe kharchu lekka veyyochu.
- **Context window limit check** — text model limit dati pothundha leda ani mundhe chudochu.
- **Text ni chunks ga kosadam** — RAG lo pedda documents ni "500 tokens chunks" laaga correct ga kosadaniki.
- **Debugging / learning** — model ki nijamga em velthundo (ye tokens, ye IDs) chudadaniki.

**Chinna example:**

```python
import tiktoken                                       # tiktoken library ni import chestunnam

enc = tiktoken.encoding_for_model("gpt-4o")           # gpt-4o ki sontha tokenizer (o200k_base) teesukuntundi
ids = enc.encode("Hi How are you")                    # text ni token IDs list ga marchutundi
print(ids)                                            # [12194, 3253, 553, 481] — 4 tokens
print(len(ids))                                       # token count — 4
print(enc.decode(ids))                                # IDs ni malli text ga marchutundi — "Hi How are you"
```

> Install cheyyadaniki: `pip install tiktoken`

> **Oka line lo:** tiktoken = OpenAI tokenizer library — token count, cost, context
> limit mundhe telusukovadaniki and text ni correct ga chunks cheyyadaniki use chestaru.

### 1.5 Class example — tiktoken tho text ni tokens ga marchadam (Durga Sir)

![tiktoken gpt-4o encode example — class code](../images/tiktoken-gpt4o-encode-example.png)

```python
import tiktoken as tt                                  # tiktoken library ni import chesi, "tt" ane chinna peru pettam
encoder = tt.encoding_for_model('gpt-4o')              # gpt-4o model use chese tokenizer (encoder) ni teesukuntundi
itext = 'Hello Chatgpt how are you'                    # token ga marchalsina input text
tokens = encoder.encode(itext)                         # text ni token IDs list ga marchutundi
print(tokens)                                          # [13225, 17554, 70, 555, 1495, 553, 481]
```

#### Line by line — simple ga

| Line | Em chestundi |
|---|---|
| `import tiktoken as tt` | tiktoken library load chestundi. `as tt` ante — prathi saari `tiktoken` ani full ga rayakunda `tt` ani shortcut peru |
| `tt.encoding_for_model('gpt-4o')` | "gpt-4o ki ye tokenizer?" ani adigi, daani **encoder** object istundi |
| `itext = '...'` | Manam test cheyyalanukunna text — `itext` = input text |
| `encoder.encode(itext)` | **Encode** = text → numbers (token IDs) ga marchadam |
| `print(tokens)` | Vachina token IDs list ni screen meeda chupistundi |

| Term | Simple meaning |
|---|---|
| **Encoder** | Text ni token IDs ga marche object (tokenizer ki inko peru) |
| **Encode** | Text → token IDs |
| **Decode** | Token IDs → malli text (`encoder.decode(tokens)`) — reverse pani |

#### Output lo prathi ID ki meaning (7 tokens)

| Token ID | Token piece | Note |
|---|---|---|
| 13225 | `Hello` | Common word — oke token |
| 17554 | ` Chat` | Mundu space tho |
| 70 | `g` | Oke letter token! |
| 555 | `pt` | |
| 1495 | ` how` | Small letters `how` |
| 553 | ` are` | 1.2 demo lo kuda ide ID ✅ |
| 481 | ` you` | 1.2 demo lo kuda ide ID ✅ |

**Gamaninchalsina points:**

1. **5 words, kaani 7 tokens.** `Chatgpt` (small letters lo) tokenizer dictionary
   lo oke token ga ledu — andhuke ` Chat` + `g` + `pt` ga **3 pieces** ga kosindi.
   Common words (`Hello`, `are`, `you`) matram oke token.
2. **Capital / small letters ki veru IDs.** ` how` = `1495`, kaani 1.2 demo lo
   ` How` = `3253`. Tokenizer ki `How` and `how` rendu **different tokens**.
3. **Same word, same model → eppudu same ID.** ` are` = `553`, ` you` = `481` —
   1.2 Tiktokenizer demo lo kuda ivve vachayi.
4. **Ikkada special tokens (`<|im_start|>` etc.) levu.** Endukante idi plain
   text encode matrame — chat format wrap cheyyaledu. Andhuke count takkuva.

#### Idi AI model ni ela access chestundi? — **Asalu access cheyyadu!**

Idi chala mandi confuse ayye point. **tiktoken GPT-4o model ni call cheyyadu.**

| Doubt | Nijam |
|---|---|
| GPT-4o model ki request veltunda? | **Ledu.** Model ki asalu connect avvadu |
| API key kavala? | **Akkarledu.** Free, account kuda vaddu |
| Internet kavala? | **Modati saari matrame** — tokenizer dictionary file download cheyyadaniki |
| Cost avutunda? | **Ledu.** Mee computer lone run avutundi |

**Lopala nijamga em jarugutundi:**

```text
[1] encoding_for_model('gpt-4o')
        ↓   library lopala unna oka chinna list chustundi:
        ↓   "gpt-4o"        → "o200k_base"
        ↓   "gpt-3.5-turbo" → "cl100k_base"
[2] "o200k_base" dictionary file mee computer lo unda?
        ├─ Ledu (modati saari) → OpenAI public website nundi download chesi,
        │                         mee computer lo cache (save) chestundi
        └─ Undi (next saari)   → direct ga saved file nundi load — internet akkarledu
        ↓
[3] encode(itext)
        ↓   aa dictionary (token → ID list) chusi, text ni pieces ga kosi
        ↓   prathi piece ki ID isthundi — anta mee computer lone
[4] [13225, 17554, 70, 555, 1495, 553, 481]
```

| Term | Simple meaning |
|---|---|
| **Dictionary file (vocabulary file)** | Token → ID mapping unna file. e.g. `"Hello" → 13225`. `o200k_base` lo ~2 lakh entries |
| **Cache** | Okasari download chesina file ni computer lo save chesi pettukovadam — malli malli download cheyyakunda |
| **Local ga run** | Mee sontha computer lone pani jarugutundi, bayata server ki emi pampadu |

**Simple analogy:** tiktoken ante **dictionary book** laantidi — model kaadu.
Dictionary lo word chusi daani number cheppadaniki, aa book rasina writer
(GPT-4o model) ni call cheyyakkarledu kada. Book (vocabulary file) okasari
techukunte chalu — tarvata offline lo kuda vaadukovachu.

> **Model ni nijamga access cheyyalante** (answer generate cheyyadaniki) —
> veru ga **OpenAI API** use cheyyali (`openai` library + **API key** + internet
> + cost). Appudu kuda OpenAI server lopala ide tokenization jarigi, tarvata
> model ki token IDs veltayi. tiktoken tho manam aa **first step ni matrame**
> mana computer lo mundhe chusukuntunnam.

> **Oka line lo:** tiktoken model ni call cheyyadu — gpt-4o ki ye dictionary
> kavalo telusukuni, aa dictionary file ni (okasari download chesi) mana computer
> lone text ni token IDs ga marchutundi.

### 1.6 Doubt: tiktoken embeddings kuda create chestunda? — **Ledu!**

**Doubt:** "GPT model ki pampe mundu, tiktoken tokens ni **embeddings** ga marchutunda?
Adi library lone jarugutunda, AI access lekunda?"

**Answer:** Sagam correct. tiktoken AI access lekunda local ga run avutundi — **nijame**.
Kaani adi **token IDs** varaku matrame chestundi. **Embeddings create cheyyadu.**

#### Token ID vs Embedding — rendu veru veru

| | **Token ID** | **Embedding** |
|---|---|---|
| Enti? | Oke oka plain number — dictionary lo position | Meaning unna pedda number list (**vector**) |
| Example | `Hello` → `13225` | `Hello` → `[0.21, -0.83, 0.05, ..., 0.47]` (thousands of numbers) |
| Evaru tayaru chestaru? | **tiktoken** (mee computer lo) | **GPT model e** (OpenAI server lo) |
| Model access kavala? | ❌ Akkarledu | ✅ Kavali — adi model lo bhaagam |

| Term | Simple meaning |
|---|---|
| **Vector** | Numbers ni oka order lo pettina list — `[0.21, -0.83, ...]` |
| **Embedding** | Token meaning ni capture chese vector. Similar meaning words ki similar vectors |
| **Embedding layer** | Model lo modati step — token ID ni teesukuni, daani embedding vector ichhe part |
| **Weights / parameters** | Training lo model nerchukunna billions of numbers — model yokka "brain" |

**Simple analogy:**

- **Token ID** = class lo student **roll number**. `13225` ante *evaro* telustundi,
  kaani vaalla gurinchi emi teliyadu.
- **Embedding** = aa student **full profile** — skills, behaviour, evari tho similar ga untaru.

Roll number school register (public dictionary) lo untundi. Full profile matram
teacher (model) daggare untundi.

#### Edi ekkada jarugutundi?

```text
MEE COMPUTER (tiktoken)            OPENAI SERVER (GPT-4o lopala)
─────────────────────────          ─────────────────────────────────────
"Hello Chatgpt..."
      ↓
[Tokenizer]
      ↓
[13225, 17554, 70, ...]  ── ikkade aagipotundi
                                   [Tokenizer MALLI run avutundi]
                                         ↓
                                   [13225, 17554, 70, ...]
                                         ↓
                                   [Embedding layer]  ← ID → vector lookup
                                         ↓
                                   [Transformer blocks: attention...]
                                         ↓
                                   [Next token prediction]
```

#### Embeddings ki model enduku kavali?

**Embedding table** = prathi token ki oka row, prathi row lo thousands of numbers
unna pedda table. Ee numbers training lo **nerchukunnavi** — model **weights** lo bhaagam.

- Ee numbers **secret** — OpenAI GPT-4o weights ni bayataki ivvadu.
- **Dictionary file** (token → ID) matram **public** — andhuke tiktoken download cheyyagaladu.

So tiktoken `"Hello" = 13225` ani cheppagaladu, kaani `13225 = [0.21, -0.83, …]`
ani cheppaledu. Aa rendo part model ki matrame telusu.

#### Rendu mukhyamaina points

**1. API call chesinappudu manam pampedi text, token IDs kaadu.**
Normal ga manam plain text (`"Hello Chatgpt how are you"`) e pampistam. OpenAI server
daanni **malli sontha ga tokenize** chestundi. Manam mundhe tiktoken run chesina —
edi fast avvadu, edi replace avvadu. tiktoken **mana side check kosam matrame** —
token count, cost, context limit, chunking.

**2. Embeddings nijamga kavalante — API call kavali.**
OpenAI ki veru ga **Embeddings API** undi (`text-embedding-3-small` laanti models).
Text pampisthe vector vastundi. **RAG** lo search kosam ide use chestaru —
deeniki **API key kavali, cost avutundi**.
(Note: ee embeddings oka **separate embedding model** nundi vastayi — GPT-4o lopala
unna embedding layer nundi kaadu.)

| Pani | Tool | API access kavala? |
|---|---|---|
| Text → token IDs | `tiktoken` | ❌ Ledu (local) |
| Text → embedding vector (RAG kosam) | OpenAI Embeddings API | ✅ Kavali |
| Text → answer | OpenAI Chat API (GPT-4o) | ✅ Kavali |

> **Oka line lo:** tiktoken token IDs (dictionary numbers) daggare aagipotundi.
> Embeddings (meaning unna vectors) model lopala, daani secret weights tho tayaru
> avutayi — andhuke vaatiki eppudu model / API access kavali.

### 1.7 Encoding → Transformer → Decoding — full process (start to end)

Ippati varaku mukkalu mukkalu ga chusam. Ippudu **motham journey** oke chota —
mana text lopaliki velli, answer text bayataki vache varaku.

#### Mundu technical words — simple meanings

| Term | Simple meaning |
|---|---|
| **Encoding** | **Text → token IDs** ga marchadam (`"Hello"` → `13225`). Tokenizer chestundi |
| **Decoding** | **Token IDs → text** ga malli marchadam (`13225` → `"Hello"`). Encoding ki reverse |
| **Embedding** | Token ID ni meaning unna vector ga marchadam (1.6 lo chusam) |
| **Transformer** | Model yokka brain — attention tho context artham chesukuni, next token predict chestundi |
| **Logits** | Vocabulary lo prathi token ki model ichhe raw score |
| **Softmax** | Logits ni probabilities (motham 1.0) ga marchadam |
| **Autoregressive loop** | Okko token generate chesi, daanni malli input ki add chesi, next token predict cheyyadam — repeat |

#### Full journey — oka chupu lo

```text
"Hello Chatgpt how are you"                         ← mana text
        ↓
┌─────────────────────────────────────┐
│ [1] ENCODING  (Tokenizer)           │  text → token IDs
│     [13225, 17554, 70, 555, ...]    │  (tiktoken idi chestundi)
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ [2] EMBEDDING LAYER                 │  prathi ID → meaning vector
│     13225 → [0.21, -0.83, ...]      │  (model lopala — secret weights)
│     + position info                 │
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ [3] TRANSFORMER BLOCKS (× N layers) │
│     ├─ Self-attention               │  words okaridini okaru chusi context share
│     └─ Feed-forward                 │  nerchukunna knowledge apply
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ [4] OUTPUT LAYER + SOFTMAX          │  prathi token ki probability
│     "I'm" → 0.38, "Hi" → 0.21 ...   │
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ [5] PICK NEXT TOKEN ID              │  e.g. 15390  ("I'm")
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ [6] DECODING  (Tokenizer reverse)   │  token ID → text
│     15390 → "I'm"                   │
└─────────────────────────────────────┘
        ↓
   "I'm"  → screen meeda chupistundi
        ↓
[7] LOOP: kotha token ID ni sequence chivara add chesi → malli step [2] nundi
          <|im_end|> vache varaku repeat
```

> **Note:** Step 5 lo ichhina IDs (`15390` laantivi) ardham chesukovadaniki
> ichhina example numbers matrame — real ga vere numbers raavachu.

#### Prathi step — simple ga

**[1] Encoding — text → numbers**
Model ki text ardham kaadu, numbers matrame. Tokenizer text ni pieces (tokens) ga
kosi, prathi piece ki dictionary lo unna ID istundi. **tiktoken chese pani ide.**

**[2] Embedding — numbers → meaning**
`13225` ki sontha ga meaning ledu. Embedding layer daanni oka pedda vector ga marchutundi —
ippudu model ki "Hello ante greeting" laanti meaning dorukutundi. Position info kuda add avutundi.

**[3] Transformer — artham chesukovadam**
Ikkade asalu brain pani. **Self-attention** tho prathi token migatha tokens ni chusi
context artham chesukuntundi (`how are you` ante health adugutunnaru ani). **Feed-forward**
tho training lo nerchukunna knowledge apply avutundi. Ee block chala saarlu repeat avutundi.

**[4] + [5] Next token predict**
Transformer chivari output nundi, vocabulary lo prathi token ki score (logits) →
softmax tho probabilities → oka token ID select avutundi.

**[6] Decoding — numbers → text**
Model ichhedi **token ID matrame** (oka number). Daanni manaki chupinchadaniki,
tokenizer **reverse** lo dictionary chusi ID ni malli text ga marchutundi.

**[7] Loop**
Okka token tho answer ayipodu. Kotha token ni sequence ki add chesi malli
step 2 nundi run chestundi — `<|im_end|>` (stop token) vache varaku.

```text
Round 1:  ...how are you<|im_start|>assistant<|im_sep|>          → "I'm"
Round 2:  ...assistant<|im_sep|>I'm                               → " fine"
Round 3:  ...assistant<|im_sep|>I'm fine                          → ","
Round 4:  ...assistant<|im_sep|>I'm fine,                         → " thanks"
Round 5:  ...assistant<|im_sep|>I'm fine, thanks                  → <|im_end|>  STOP
```

Andhuke ChatGPT answer **word by word** type avuthunnattu kanipistundi — prathi
round lo oka token **decode** ayi screen meeda vastundi.

#### Edi ekkada jarugutundi?

| Step | Ekkada | tiktoken tho mana computer lo cheyyocha? |
|---|---|---|
| [1] Encoding | Tokenizer | ✅ Avunu — `encoder.encode(text)` |
| [2] Embedding | Model lopala | ❌ Ledu — secret weights |
| [3] Transformer | Model lopala | ❌ Ledu |
| [4]–[5] Predict | Model lopala | ❌ Ledu |
| [6] Decoding | Tokenizer | ✅ Avunu — `encoder.decode(ids)` |

Ante tiktoken ki **first step (encoding)** and **last step (decoding)** matrame
telusu. Madhyalo unna **brain (embedding + transformer)** model / API lone untundi.

#### tiktoken tho encode + decode — chinna example

```python
import tiktoken as tt                                  # tiktoken library ni "tt" ane chinna peru tho import
encoder = tt.encoding_for_model('gpt-4o')              # gpt-4o tokenizer (o200k_base) teesukuntundi

itext = 'Hello Chatgpt how are you'                    # input text
tokens = encoder.encode(itext)                         # ENCODING: text → token IDs
print(tokens)                                          # [13225, 17554, 70, 555, 1495, 553, 481]

back_text = encoder.decode(tokens)                     # DECODING: token IDs → malli text
print(back_text)                                       # 'Hello Chatgpt how are you' — same text back ✅

for token_id in tokens:                                # prathi token ID ni okkokati teesukuntundi
    print(token_id, '→', repr(encoder.decode([token_id])))  # aa okka ID ni decode chesi, piece chupistundi
# 13225 → 'Hello'
# 17554 → ' Chat'
# 70    → 'g'
# ...
```

#### ⚠️ Confusion avvakandi — "Encoder / Decoder" ki rendu meanings

AI lo **encoder / decoder** ane words **rendu veru chotla** vastayi:

| Context | Encoder / Decoder meaning |
|---|---|
| **Tokenizer** (ee section) | Encode = text → IDs, Decode = IDs → text. Simple dictionary lookup |
| **Transformer architecture** (4.4 lo chusam) | Encoder = input ni artham chesukune neural network part, Decoder = output rase neural network part |

GPT **decoder-only** transformer (4.4) — kaani daaniki kuda tokenizer **encode** and
**decode** rendu kavali. Peru same, pani purthiga veru!

> **Oka line lo:** Text → **Encode** (IDs) → **Embedding** (vectors) → **Transformer**
> (attention tho artham + next token predict) → **Decode** (malli text) → loop.
> tiktoken first & last steps matrame chestundi; madhyalo brain model lone untundi.

### 1.8 Class example — Encode + Decode rendu kalipi (Durga Sir)

![tiktoken encode + decode example — class code](../images/tiktoken-encode-decode-example.png)

```python
import tiktoken as tt                                  # tiktoken library ni "tt" ane chinna peru tho import chestunnam
encoder = tt.encoding_for_model('gpt-4o')              # gpt-4o model ki sontha tokenizer (o200k_base) teesukuntundi
itext1 = 'Hello Chatgpt how are you'                   # modati input text
itext2 = 'Hello Chatgpt how are you'                   # rendo input text — kavalane same text pettam
tokens1 = encoder.encode(itext1)                       # ENCODE: itext1 ni token IDs ga marchutundi
tokens2 = encoder.encode(itext2)                       # ENCODE: itext2 ni token IDs ga marchutundi
print(tokens1)                                         # [13225, 17554, 70, 555, 1495, 553, 481]
print(tokens2)                                         # [13225, 17554, 70, 555, 1495, 553, 481] — exact same!

text = encoder.decode([13225, 11707, 395, 16054, 13, 1412, 382, 1078, 481])  # DECODE: token IDs ni malli text ga marchutundi
print(text)                                            # Hello thanks for asking. what is about you
```

#### Part 1 — Same text → eppudu same tokens

`itext1`, `itext2` rendu **same text**. Rendintiki **exact same token IDs** vachayi.

| Term | Simple meaning |
|---|---|
| **Deterministic** | Same input isthe, **eppudu same output** — random ga maaradu |

Tokenizer **deterministic** — idi oka fixed dictionary lookup. Enni saarlu run chesina,
ye computer lo run chesina, `'Hello Chatgpt how are you'` ki gpt-4o lo eppudu ide
7 IDs vastayi.

> **Gamaninchandi:** Tokenizer deterministic, kaani **model answer** kaadu!
> Same question rendu saarlu adigithe ChatGPT different answers ivvachu
> (temperature valla — section 7.4). Randomness **model lo** untundi, tokenizer lo kaadu.

#### Part 2 — Decode: token IDs → text

Ikkada Durga Sir konni token IDs ni direct ga ichhi **decode** chesaru. Output:
**"Hello thanks for asking. what is about you"**

| Token ID | Text piece | Note |
|---|---|---|
| 13225 | `Hello` | Encode lo kuda ide ID ✅ — same dictionary |
| 11707 | ` thanks` | Mundu space tho |
| 395 | ` for` | |
| 16054 | ` asking` | |
| 13 | `.` | Full stop kuda oka token! |
| 1412 | ` what` | |
| 382 | ` is` | |
| 1078 | ` about` | |
| 481 | ` you` | Encode lo kuda ide ID ✅ |

**9 token IDs → 9 text pieces → kalipithe oka sentence.**

#### Ee example nundi nerchukovalsina points

1. **Encode, decode rendu reverse pani.** `Hello` ↔ `13225`, ` you` ↔ `481` —
   rendu vaipula same dictionary use avutundi.
2. **Punctuation kuda tokens.** `.` (full stop) ki sontha ID `13` undi. Comma, `?`,
   `!` — anni tokens e, anni count avutayi.
3. **Idi model answer laaga kanipistundi kada?** "Hello thanks for asking. what
   about you" — "how are you" ki reply laaga undi. Nijam lo GPT model **exact ga
   ide chestundi** — answer ni **token IDs** ga generate chestundi, tarvata
   tokenizer **decode** chesi manaki text chupistundi (1.7 lo step [6]).
   Ikkada matram manam IDs ni **chethitho** ichham — model ni call cheyyaledu.
4. **Decode ki kuda AI access akkarledu.** Encode laage, decode kuda dictionary
   lookup matrame — mana computer lone jarugutundi.

```text
Nijamaina ChatGPT lo:
  "Hello Chatgpt how are you"
        ↓ encode (tokenizer)
  [13225, 17554, 70, 555, 1495, 553, 481]
        ↓ GPT-4o model (embedding + transformer)  ← ikkade AI
  [13225, 11707, 395, 16054, 13, 1412, 382, 1078, 481]
        ↓ decode (tokenizer)
  "Hello thanks for asking. what is about you"

Class example lo:  model step skip chesi, answer IDs ni manamey ichhi decode chesam.
```

#### Part 3 — ⚠️ GPT model maarithe tokens kuda maarutayi

"Same text → same tokens" ane rule **same model lo matrame** nijam. Model maarithe
tokenizer maarutundi — appudu **token IDs, token count rendu maarutayi** (1.3 lo
Tiktokenizer demo lo chusam: gpt-4o = 15 tokens, gpt-3.5-turbo = 17 tokens).

```python
import tiktoken as tt                                  # tiktoken library import
itext = 'Hello Chatgpt how are you'                    # rendu models ki same text

enc_4o = tt.encoding_for_model('gpt-4o')               # gpt-4o tokenizer → o200k_base
enc_35 = tt.encoding_for_model('gpt-3.5-turbo')        # gpt-3.5-turbo tokenizer → cl100k_base

print(enc_4o.encode(itext))                            # [13225, 17554, 70, 555, 1495, 553, 481]
print(enc_35.encode(itext))                            # veru IDs vastayi — e.g. " are" = 527, " you" = 499
```

| Token | gpt-4o (`o200k_base`) ID | gpt-3.5-turbo (`cl100k_base`) ID |
|---|---|---|
| ` are` | 553 | 527 |
| ` you` | 481 | 499 |
| `Hi` | 12194 | 13347 |
| ` How` | 3253 | 2650 |

(Ee IDs 1.2, 1.3 Tiktokenizer screenshots nundi teesukunnavi.)

| Model(s) | Tokenizer (encoding) | Vocabulary size |
|---|---|---|
| gpt-4o, gpt-4o-mini | `o200k_base` | ~2,00,000 |
| gpt-4, gpt-3.5-turbo | `cl100k_base` | ~1,00,000 |

**Deeni valla em jarugutundi?**

1. **IDs okka model nundi inko model ki pani cheyyavu.** gpt-4o lo encode chesina
   IDs ni gpt-3.5 tokenizer tho decode chesthe — **thappu / garbage text** vastundi.
   Encode, decode rendu **same model tokenizer** tho e cheyyali.
2. **Token count model batti maarutundi** — cost, context limit lekkalu kuda.
   Andhuke `encoding_for_model('...')` lo **meeru use chese model peru e** ivvali.
3. **Class example lo `decode([...])` IDs gpt-4o vi.** Ave IDs ni vere model
   tokenizer ki isthe, "Hello thanks for asking..." raadu.

> **Oka line lo:** Same text → eppudu same token IDs (deterministic) — **kaani
> same model lo matrame**. Model maarithe tokenizer maarutundi, IDs & count maarutayi.
> Decode token IDs ni malli text ga marchutundi — model ichhe answer IDs ni manaki
> chupinchedi ide step.

### 1.9 Class notes — What is Token? Why Tokenization? Types of Tokens (Durga Sir)

![What is token, why tokenization, tiktoken cl100k_base example](../images/token-definition-tiktoken-cl100k.png)

#### What is Token?

> **Token is the smallest unit of text that AI understands.**
> **A word can be a token or many tokens.**

- AI text ni **letters ga kaadu, words ga kaadu** — **tokens** ga chustundi. Adi AI ki **smallest unit**.
- Oka word = **okka token** avvochu (`is`, `powerful`) leda **chala tokens** avvochu (`ChatGPT` = `Chat` + `G` + `PT`).
  Section 1.1 lo `unbelievable` = 3 tokens chusam — same idea.

#### Why Tokenization is needed in NLP?

> Tokenization is needed because **computers cannot understand raw text**.
> Tokenization breaks text into **small units**, which can be **converted into numbers** for processing by NLP models.

```text
Raw text        →   Tokenization      →   Numbers (token IDs)   →   NLP model
"ChatGPT is powerful"   Chat|G|PT| is| powerful    [16047, 38, 2898, 374, 8147]
```

| Word | Simple meaning |
|---|---|
| **NLP** | Natural Language Processing — computers ki manushula bhasha (text) ardham ayyela cheyyadam |
| **Raw text** | Manam type chese normal text — computer ki adi direct ga ardham kaadu |
| **Tokenization** | Text ni **chinna pieces (tokens)** ga break cheyyadam |
| **Token ID** | Prathi token ki vocabulary lo unna **number** |

Computer ki **numbers matrame** telusu — andhuke text → tokens → numbers. Ee numbers ne transformer lopaliki velthayi (Section 1.7).

#### Class code — tiktoken with `cl100k_base`

```python
# ---------------- Architecture Diagram ----------------
# [Text: "ChatGPT is powerful"]
#    ↓
# [cl100k_base tokenizer]  → text ni tokens ga break chestundi
#    ↓
# [Token IDs]  → [16047, 38, 2898, 374, 8147]
#
# ---------------- Deep Architecture Notes ----------------
# Step 1: tiktoken library import
# Step 2: cl100k_base encoding (gpt-4 / gpt-3.5-turbo tokenizer) load
# Step 3: text ni encode() tho token IDs list ga marchadam
# Step 4: IDs print — prathi number oka token

import tiktoken                                    # OpenAI tokenizer library — text ↔ token IDs

enc = tiktoken.get_encoding("cl100k_base")         # cl100k_base tokenizer load — gpt-4 / gpt-3.5-turbo vaadedi (~1 lakh vocab)

#text = "ChatGPT is powerful"                      # modati example — comment chesi pettaru
text = "ChatGPTPro is powerful"                    # rendo example — "Pro" add chesi try chesaru
tokens = enc.encode(text)                          # text → token IDs list

print(tokens)  #[16047, 38, 2898, 374, 8147]       # token IDs print
```

**Class code lo chinna gamanika:** Comment lo unna output `[16047, 38, 2898, 374, 8147]` (5 tokens) —
idi **modati text `"ChatGPT is powerful"`** di:

| Token | ID |
|---|---|
| `Chat` | 16047 |
| `G` | 38 |
| `PT` | 2898 |
| ` is` (space tho) | 374 |
| ` powerful` (space tho) | 8147 |

- `ChatGPT` okka word — kaani **3 tokens** (`Chat`, `G`, `PT`) — *"a word can be many tokens"* ki perfect example.
- ` is`, ` powerful` — prathi word **okka token**, **mundu space tho saha** (Section 1.2 lo chusam).
- `"ChatGPTPro is powerful"` run chesthe — **"Pro"** kosam **extra token(s)** vastayi, kabatti list **5 kanna ekkuva** untundi.
  Kotha word (`ChatGPTPro`) vocabulary lo ledu kabatti, tokenizer daanni **telisina pieces** ga break chestundi. Mee system lo run chesi exact IDs chudandi.

#### Types of tokens

![Types of tokens — word, subword, character](../images/token-types-word-subword-character.png)

> 1. **Word tokens** → Every word is treated as separate token — *Simple NLP tasks*
> 2. **Subword tokens** → Words are broken into meaningful smaller parts — *GPTs / LLMs*
> 3. **Character tokens** → Each character or symbol is one token — *Special research*

Same sentence ni 3 types lo chuddam — `"ChatGPT is powerful"`:

```text
1. Word tokens:       [ChatGPT] [is] [powerful]                              → 3 tokens
2. Subword tokens:    [Chat] [G] [PT] [ is] [ powerful]                      → 5 tokens  (cl100k_base)
3. Character tokens:  [C][h][a][t][G][P][T][ ][i][s][ ][p][o][w][e][r][f][u][l]  → 19 tokens
```

| Type | Ela break chestundi | Ekkada vaadutaru | Plus ✅ | Minus ❌ |
|---|---|---|---|---|
| **Word tokens** | Prathi **full word** = okka token | Simple NLP tasks (spam filter, basic sentiment) | Simple, ardham easy | Vocabulary **chala peddadi** (anni words + forms: run, runs, running…). Kotha word (`ChatGPTPro`) vasthe → **unknown** ❌ |
| **Subword tokens** | Words ni **meaningful chinna parts** ga (`un` + `believ` + `able`) | **GPT, Claude, Llama — anni LLMs** | Vocabulary medium size (~1–2 lakh), **kotha words kuda handle** (telisina pieces ga break) | Konchem complex, oka word ki chala tokens avvochu |
| **Character tokens** | Prathi **letter / symbol** = okka token | Special research, konni languages / spelling tasks | Vocabulary **chala chinnadi** (~100s), unknown word ane problem ledu | Sequence **chala podavu** → slow, ekkuva compute, meaning nerchukovadam kashtam |

**LLMs enduku subword choose chesayi?** — Rendu extremes madhya **balance**:

```text
Word tokens       ←───────── Subword tokens ─────────→   Character tokens
vocabulary huge             ✅ best balance               vocabulary tiny
sequence short              vocabulary medium             sequence very long
kotha words ❌               kotha words ✅                 kotha words ✅
                            sequence medium
```

- `ChatGPTPro` lantivi kotha words vachina — subword tokenizer `Chat` + `G` + `PT` + `Pro` laaga **telisina pieces** tho handle chestundi. Word tokenizer ki idi **unknown**.

  **➕ Mari ee "telisina pieces" (vocabulary) evaru create chestaru? 🏗️**

  👉 **Model build chese company** — training start avvadaniki **mundu**. Kani manishi words list type cheyyadu — oka **program (algorithm)** huge text nunchi **automatic ga nerchukuntundi** (GPT ki **BPE**).

  | Company | Model | Tokenizer / vocabulary |
  |---|---|---|
  | **OpenAI** | GPT-3.5, GPT-4 / GPT-4o | `cl100k_base` (~1 lakh) / `o200k_base` (~2 lakh) |
  | **Meta** | Llama | Own tokenizer |
  | **Google** | Gemini | Own tokenizer |
  | **Anthropic** | Claude | Own tokenizer |

  Prati company **own vocabulary** — anduke same text ki vere models lo **token count different** (Section 1.3 lo gpt-4o vs gpt-3.5-turbo chusam).

  **BPE ela vocabulary build chestundi? — Step by step 🪜**
  1. **Text collect** — training data nunchi huge sample (websites, books, code, languages).
  2. **Chinnaga start** — modatlo vocabulary lo **single characters / bytes** matrame: `h`, `e`, `l`, `o`, `t` ...
  3. **Pairs count** — motham text lo **pakka pakkana ekkuva sarlu** vache 2 pieces ye? (e.g., `t` + `h`)
  4. **Merge** — aa pair ni **okka kotha token** ga kalipi (`th`) vocabulary lo add.
  5. **Repeat** — `th` + `e` → `the`, `i` + `ng` → `ing`, `Ch` + `at` → `Chat` ... prati merge = okka kotha token.
  6. **Stop** — engineers mundu decide chesina **size** (1 lakh / 2 lakh) reach ayyaka aapestaru.

  **Chinna worked example — 3 words nunchi:**
  ```text
  Text (counts):  "chat" ×10, "chatbot" ×5, "chart" ×3

  Start vocab:    c h a t b o r
  Merge 1:  c + h   → "ch"     (18 sarlu kalisi vachayi — top pair)
  Merge 2:  ch + a  → "cha"    (18)
  Merge 3:  cha + t → "chat"   (15 — "chat", "chatbot" lo)
  Merge 4:  b + o   → "bo" ... → "bot"

  Final:  "chat"    → [chat]            1 token
          "chatbot" → [chat] [bot]      2 tokens
          "chart"   → [cha] [r] [t]     3 tokens  (takkuva vachindi — merge avvaledu)
  ```
  👉 **Ekkuva vache words → okka token**; **rare / kotha words → telisina pieces**. `ChatGPTPro` → `Chat` + `G` + `PT` + `Pro` ide reason.

  **Evaru em decide chestaru?**
  | Engineers (manushulu) decide | Algorithm (BPE) decide |
  |---|---|
  | Vocabulary **size** (1 lakh, 2 lakh) | **Ye pieces** tokens avvali |
  | **Ye text** tho build (English, Telugu, code — entha) | Merges **order** |
  | **Special tokens** — `<s>`, `</s>`, `<\|im_start\|>`, `[INST]` | Token → **ID** mapping |

  **3 important points:**
  - **Vocabulary fix ayyaka maarchalemu** — model prati token ID ki **embedding vector** nerchukuntundi (Section 1.6, 1.7). Vocabulary maaristhe model malli **train** cheyyali.
  - **Ye text tho build chesaro adi cost ni decide chestundi** — mostly English text kabatti English words takkuva tokens; **Telugu script** chala ekkuva pieces ga split → ekkuva tokens, ekkuva cost (Prompting Section 27.7).
  - **Special tokens manushule add chestaru** — `<s>`, `</s>`, `<|im_start|>` (Prompting 19.6, 19.7) BPE nerchukodu; engineers purpose tho add chestaru — anduke vaati IDs chala pedda numbers (200264+, paina chusam).

- Character tokens laaga sequence **19 tokens** avvadu — **5–6 tokens** tho ayipotundi → context window (Section 7.2) save, speed ekkuva.
- GPT vaade subword method peru **BPE (Byte Pair Encoding)** — tarachuga kalise letters ni kalipi tokens ga nerchukuntundi.

> **Oka line lo:** Token = AI ki **smallest text unit**. Computer ki raw text ardham kaadu kabatti **tokenization** tho
> text → tokens → numbers. 3 types — **word** (simple), **subword** (LLMs — best balance), **character** (research).
> GPT `"ChatGPT"` ni `Chat` + `G` + `PT` ga chustundi.

#### Word-based tokens lo problem enti? (LLMs enduku vaadavu?)

Word tokens chudataniki simple — *"prathi word okka token"*. Kaani peddha AI models ki **6 peddha problems** unnayi.

**Problem 1 — Vocabulary chala peddadi 📚**

Prathi word ki, prathi **form** ki separate token kavali:

```text
play, plays, played, playing, player, players, playful, replay, ...   ← anni separate tokens
run, runs, ran, running, runner, ...
+ names (Sai, Durga, Hyderabad...) + technical words + slang + ...
→ English okkate lakshallo words → vocabulary lakshallo / millions
```

- Model lo **embedding table** (prathi token ki oka vector) and chivari **Linear + Softmax** (prathi token ki score — Section 4.6) **vocabulary size antha** peddavi avutayi.
- Millions of tokens → **chala GPU memory + slow** (Section 7.2 — token cost).

**Problem 2 — Unknown words (OOV — Out Of Vocabulary) ❓**

Vocabulary lo leni word vasthe — word tokenizer daanni **`[UNK]` (unknown)** ga marchestundi. **Meaning motham pothundi**:

```text
Input:  "ChatGPTPro is powerful"
Word tokenizer:     [UNK]  [is]  [powerful]          ← "ChatGPTPro" ki em ardham kaaledu ❌
Subword tokenizer:  [Chat] [G] [PT] [Pro] [is] [powerful]  ← telisina pieces tho ✅
```

`[UNK]` ayye words chala common:

| Type | Example |
|---|---|
| Kotha words / products | `ChatGPTPro`, `iPhone17`, kotha slang |
| Names | `Venkateswarlu`, mee village peru |
| **Typos** | `helo`, `pythn`, `recieve` |
| Hashtags / code | `#AIRocks`, `getUserName`, `my_variable` |

**Problem 3 — Related words madhya connection ledu 🔗**

```text
Word tokens:     play=501   playing=9832   played=4410     ← 3 separate IDs, sambandham ledu
Subword tokens:  play | ing     play | ed                  ← "play" common — meaning share ✅
```

- Model `play` nerchukunna — `playing`, `played` meaning **malli separate ga** nerchukovali.
- **Rare forms** (`replaying`) training lo takkuva vasthayi → vaati embeddings **weak** → model ki sariga ardham kaavu.
- Subword lo `re` + `play` + `ing` — prathi piece **common**, kabatti rare word kuda baga ardham avutundi.

**Problem 4 — Telugu lantivi languages lo inka worse 🇮🇳**

Telugu lo okka root word ki **chala forms** — suffixes kalisi **kotha words** avutayi:

```text
chey → chestanu, chesthunnanu, chesanu, chestunnaru, cheyyaledu, cheyyochu, chesukuntanu, ...
vellu → velthanu, vellanu, vellipoyadu, vellaledu, vellochu, ...
```

- Prathi form ki separate token ante — vocabulary **explode** avutundi.
- Chinese / Japanese lo **words madhya spaces levu** — *"word ekkada aagutundi?"* ane problem kuda.
- Subword (byte-level BPE) ki spaces avasaram ledu — **edaina language** handle chestundi.

**Problem 5 — Word ekkada start, ekkada end? ✂️**

| Text | Okka word aa? rendu aa? |
|---|---|
| `don't` | `don't`? `do` + `n't`? |
| `New York` | 1 word aa (city)? 2 words aa? |
| `e-mail` / `email` | Same aa? veru aa? |
| `Hello!!!` | Punctuation tho kalipi aa? vidiga aa? |

Word tokenizer ki **manual rules** chala rayali — prathi language ki veru. Subword lo frequency ne decide chestundi.

**Problem 6 — Rare words ki training data saripodu 📉**

- Vocabulary lo lakshallo words unte — chala words training lo **konni saarlu matrame** vastayi.
- Takkuva examples → aa word embedding **sariga nerchukodu** (data sparsity).
- Subword lo pieces **common** kabatti prathi piece ki **chala examples** → baga nerchukuntundi.

##### Word tokens problems → Subword ela fix chestundi

| # | Word token problem | Subword (BPE) solution |
|---|---|---|
| 1 | Vocabulary huge (millions) | **~1–2 lakh** tokens chalu |
| 2 | Unknown words → `[UNK]`, meaning loss | Telisina **pieces** ga break — `[UNK]` **ledu** |
| 3 | `play` / `playing` connection ledu | `play` + `ing` — **meaning share** |
| 4 | Telugu, Chinese lantivi languages kashtam | **Byte-level** — edaina language |
| 5 | Word boundary rules confusion | **Frequency** decide chestundi — manual rules avasaram ledu |
| 6 | Rare words weak ga nerchukuntundi | Pieces common — **baga nerchukuntundi** |

> **Oka line lo:** Word tokens problem — **vocabulary chala peddadi**, **kotha / typo words ki `[UNK]`**, **related words connection ledu**,
> Telugu lantivi languages lo **explode**. Andhuke GPT, Claude, Llama anni **subword tokens** vaadutayi — pieces tho **edaina word** handle chestayi.

#### Doubt: Transformer subword tokens ni ela handle chestundi? Ye basis meeda split avutundi?

**Short answer:** Transformer **split cheyyadu!** Split chesedi **tokenizer** — transformer ki **mundu** jarigedi.
Tokenizer **frequency (ekkuva saarlu kalisi vache pieces)** batti mundhe nerchukunna rules tho split chestundi.
Transformer ki **token IDs matrame** velthayi — aa pieces ela kalustayo adi **attention tho nerchukuntundi**.

##### 1. Evaru split chestaru? Eppudu?

```text
"ChatGPT is powerful"
      ↓
[Tokenizer]   ← split IKKADA jarugutundi (fixed rules — neural network kaadu)
      ↓
Chat | G | PT | " is" | " powerful"  →  [16047, 38, 2898, 374, 8147]
      ↓
[Transformer] ← ee 5 IDs matrame chustundi — original word "ChatGPT" asalu chudadu
```

- Tokenizer ni **model kanna mundu, okka saari** train chestaru — tarvata **freeze** (maaradu).
- Split cheyyadam = **dictionary lookup** laantidi — model decide cheyyadu.

##### 2. Ye basis meeda split avutundi? — Frequency (BPE)

GPT vaade method — **BPE (Byte Pair Encoding)**. Rule simple:
> **Ekkuva saarlu kalisi vache pieces ni kalipi okka token chey.**

**Tokenizer ela build avutundi? (toy example)**

Training text lo `low` ×5, `lower` ×2, `lowest` ×3 unnayi anukondi:

```text
Start: prathi word ni characters ga vidagottu
  l o w      l o w e r      l o w e s t

Pakka pakkana unna pairs lo EKKUVA saarlu vachedi count chesi merge — malli malli:
  Merge 1:  l + o      → "lo"       (10 saarlu)
  Merge 2:  lo + w     → "low"      (10 saarlu)
  Merge 3:  low + e    → "lowe"     (5 saarlu)
  Merge 4:  s + t      → "st"       (3 saarlu)
  Merge 5:  lowe + st  → "lowest"   (3 saarlu)
... vocabulary target size vachevaraku repeat (cl100k_base ≈ 1,00,000 tokens)
```

**Encode chesetappudu** — nerchukunna merges ni **same order lo** apply chestundi:

| Word | Tokens | Enduku |
|---|---|---|
| `lowest` | `[lowest]` | Ekkuva saarlu vachindi → **okka token** |
| `lower` | `[lowe] [r]` | `lower` full ga merge avvadaniki saripoyinanni saarlu raaledu |
| `slow` (**eppudu chudaledu!**) | `[s] [low]` | Telisina pieces tho build — unknown word problem ledu ✅ |

**Basis summary:**
- **Common words** → **okka token** (`" is"`, `" powerful"`)
- **Rare words** → **common pieces** ga split (`ChatGPT` → `Chat` + `G` + `PT`)
- **Inka emi match kaakapothe** → characters / bytes

**`ChatGPT` enduku `Chat` + `G` + `PT`?** — Tokenizer training text lo **"Chat"** chala common, kaani **"ChatGPT"** full word ga antha common kaadu.
` is`, ` powerful` — **mundu space tho saha** okka token, endukante *"space + word"* ane pattern ne common.

**Inka 2 details:**
- **Byte-level:** Letters kaadu, **bytes** meeda pani chestundi — kabatti **edaina text** (Telugu, emoji, code) tokenize avutundi.
  Training lo takkuva vachina text (ex: **Telugu script**) **chala ekkuva tokens** ga split avutundi → ekkuva cost, context window fast ga nindutundi.
- **Prathi model ki sontha tokenizer:** Same word gpt-4o lo okalaa, gpt-3.5 lo inkolaa split avvochu (Section 1.3).

##### 3. Transformer aa pieces ni ela handle chestundi?

1. **Prathi piece ki sontha embedding** — `Chat`, `G`, `PT` prathi okkati oka vector.
2. **Positional encoding order unchutundi** — `Chat@0  G@1  PT@2`.
3. **Attention pieces ni malli okka meaning ga kaluputhundi** — early layers lo `PT` → `G`, `Chat` meeda strong attention.
   *"Chat G PT kalisthe = ChatGPT product"* ani model **training lo nerchukundi** (millions of times aa 3 tokens kalisi chusindi). Evaru program cheyyaledu.
4. **Output kuda piece by piece** — model `Chat` → `G` → `PT` ani **3 red-loop steps** lo generate cheyyochu. Decoding pieces ni **kalipi** text chestundi.
   Spaces tokens lopale unnayi (`" is"`) kabatti — just kalipithe correct text vastundi.

```text
Generate:  "Chat" → "G" → "PT" → " is" → " powerful"
Decode:    "Chat" + "G" + "PT" + " is" + " powerful"  =  "ChatGPT is powerful"
```

> **Oka line lo:** Split chesedi **tokenizer** — training kanna mundu nerchukunna **BPE frequency rules** tho (common → okka token, rare → pieces).
> Transformer ki **words teliyavu, pieces matrame** — avi ela kalisi meaning istayo **attention tho nerchukuntundi**.

#### Doubt: Spelling mistake word isthe em avutundi? Vocabulary lo full word → subword → characters ani search chestunda? Character tokens problem enti?

##### 1. Spelling mistake (typo) isthe em avutundi?

Tokenizer **fail avvadu** — typo word ni **inka ekkuva, chinna pieces** ga split chestundi:

```text
"beautiful"   →  [beautiful]                  ← common word, 1 token
"beutiful"    →  [be] [ut] [iful]   (sumaru)   ← typo — telisina pieces ga
"beautifull"  →  [beautiful] [l]    (sumaru)
```

(Splits ardham kosam — exact pieces tokenizer batti maarutayi.)

**Model inka ardham chesukuntundi — 3 reasons:**
- **Training lo millions of typos chusindi** — internet text nindaa typos. `be|ut|iful` ante "beautiful" ani nerchukundi.
- **Context help chestundi** — *"I love my fmaily"* — chuttu unna words batti **"family"** ani clear.
- **Attention pieces ni kaluputhundi** — `Chat|G|PT` ni kalipinattu (paina doubt chudandi).

**Disadvantages:**
- **Ekkuva tokens** → konchem ekkuva cost.
- Appudappudu **tappu ardham** — mukhyamga typo **inko real word** ayithe (`form` vs `from`), leda **names / code** lo typo (`getUesr()`).

##### 2. Predefined vocabulary undaa? "Full word → subword → characters" ani search chestunda?

**Avunu — fixed vocabulary undi.** Ex: `cl100k_base` lo **~1,00,000 entries + merge rules list** — tiktoken download chese file lo save untundi.
Tokenizer train ayyaka **eppudu maaradu**.

**Mee idea daggara ga undi — kaani GPT BPE reverse direction lo pani chestundi:**

| | Mee idea (top-down search) | GPT BPE (bottom-up merge) |
|---|---|---|
| Start | **Full word** vocabulary lo search | **Single bytes** nundi start |
| Tarvata | Dorakakapothe **subwords** search | Nerchukunna **merge rules priority order** lo apply (ekkuva frequent pairs mundu) |
| End | Inka dorakakapothe **characters** | Inka merge rule apply kaanappudu aagutundi — migilinavi tokens |

```text
"lowest" — BPE ela:
  bytes:     l  o  w  e  s  t
  merge 1:   lo  w  e  s  t
  merge 2:   low  e  s  t
  merge 3:   lowe  s  t
  merge 4:   lowe  st
  merge 5:   lowest            ← full word vocabulary lo undi → 1 token ✅
```

**Result chivariki mee idea laage:** common word → full ga merge ayyi **1 token**, rare word → **subwords** daggara aagutundi, unknown → **chinna pieces**.

**2 corrections:**
- **BERT tokenizer (WordPiece)** nijam ga mee idea laage — vocabulary lo unna **longest piece ni greedy ga match** chestundi.
- **Final fallback — characters kaadu, bytes.** Okka Telugu letter = UTF-8 lo **3 bytes** → **3 tokens** varaku avvochu.
  Prathi byte (0–255) vocabulary lo undi kabatti — **`[UNK]` eppudu raadu**.

**Mundu oka pre-split step:** Text ni mundu **spaces, punctuation** daggara vidagodatharu — kabatti sadharanam ga **okka token rendu words ni daatadu**.

##### 3. Prathi character okka token aithe disadvantage enti?

| Problem | Enduku |
|---|---|
| **Chala ekkuva tokens** | `"ChatGPT is powerful"` → **19** character tokens vs **5** subword tokens — ~4× |
| **Context window fast ga nindutundi** | 128K limit lo **~4× takkuva text** pattutundi (Section 7.2) |
| **Ekkuva cost** | Per token payment (Section 7.2 — why tokens cost money) |
| **Slow** | Attention prathi token anni tokens tho → 4× tokens = **~16× attention pani**. Generation kuda **okko character, okko step** (red loop) |
| **Prathi token ki meaning dadapu ledu** | `t`, `h` ki ontariga meaning ledu — model **layers waste** chesi words build cheyyali |
| **Long-range connections kashtam** | Subword lo 20 tokens dooram unna related words → characters lo **~80 tokens** dooram |

##### 4. Characters ga unte meaning ela ardham avutundi?

Model meaning ni **layers lo build** chestundi — pillalu chadavadam nerchukunnattu (aksharalu → padalu → vaakyalu):

```text
Characters:  [f][a][m][i][l][y]
     ↓  embeddings + positions (order: f@0 a@1 m@2 ...)
Early layers:  attention characters ni group chesi word laaga → "family"
     ↓
Deeper layers: word meaning + context → "family = relatives, home, love..."
```

1. **Prathi character ki embedding** — ontariga chala takkuva meaning.
2. **Positional encoding order unchutundi** — ikkada chala critical: `f-a-m-i-l-y` vs `m-a-f-y-i-l`.
3. **Early attention layers spelling patterns nerchukuntayi** — characters ni kalipi **word-level meaning**. Evaru program cheyyaru — data nundi nerchukuntundi.
4. **Deeper layers meaning + context** — subwords tho laage.

Ante **pani chestundi** (andhuke research lo character models vaadutaru), kaani model **words ni malli build cheyyadaniki capacity waste** chestundi.
Subwords aa pani **free ga** istayi — andhuke **best balance**: tokens takkuva (fast), pieces ki meaning undi.

**Mana brain kuda ide chestundi:**

> *"Aoccdrnig to rscheearch, the oredr of ltteers deosn't mttaer"*

Letters jumbled ayina — **letter patterns + context** tho chadivesthunnam. Model kuda letters / pieces nundi patterns + context tho meaning build chestundi.

> **Oka line lo:** Typo isthe tokenizer **chinna pieces** ga split chestundi — training lo typos chusindi + context + attention valla model inka ardham chesukuntundi.
> Vocabulary **fixed** — BPE **bytes nundi merge** chestundi (result: common → 1 token, rare → subwords, unknown → bytes, `[UNK]` ledu).
> Character tokens — **chala ekkuva tokens, slow, costly, meaning build cheyyadaniki layers waste** — andhuke LLMs subwords vaadutayi.

#### Class notes — Tokenizer, Vocabulary, Token ID (Durga Sir)

![Tokenizer breaks sentences into tokens, token ID is like index](../images/tokenizer-token-id-index.png)

> Tokenizer breaks the sentences into tokens.
> Each token **already exists in vocabulary (vocab)** and has a **fixed token ID**.
> **ID is something like index.**

- Tokenizer kotha tokens **create cheyyadu** — vocabulary lo **already unna** tokens lo nundi ne select chestundi.
- Prathi token ki **fixed ID** — `" is"` eppudu `374` ne (cl100k_base lo), evaru vaadina, eppudu vaadina.
- **ID = index** — book lo **page number** laaga, list lo **position** laaga. ID tho table lo aa row ni direct ga theeskovachu.

![Vocabulary — fixed list, contains only token text and ID](../images/vocabulary-fixed-list-contains.png)

> **Vocabulary** is a fixed list of all tokens that tokenizer already knows.
> - Created **before the model released**
> - **Same for all users**
> - **Never changes** during usage
> - **Shared between tokenizer and embedding layer**

| Slide line | Tenglish meaning |
|---|---|
| Fixed list of all tokens | Tokenizer ki telisina **anni tokens list** — cl100k_base lo ~1 lakh |
| Created before the model released | Model training **kanna mundu** BPE tho build chesaru (paina doubt) |
| Same for all users | Meeru, nenu, evaru vaadina **same vocabulary** — same text → same IDs |
| Never changes during usage | Chat chestunnappudu **kotha tokens add avvavu** |
| Shared between tokenizer and embedding layer | Tokenizer ichhe ID = embedding table lo **row number** — rendu **same numbering** follow avvali |

> **Vocabulary does NOT contain:** Meanings ❌, Grammar rules ❌, Intelligence ❌
> **Vocabulary contains only:** **Token text** + **Token ID**

```text
Vocabulary (cl100k_base) — chinna bhaagam:
  Token text      Token ID
  "Chat"     →    16047
  "G"        →    38
  "PT"       →    2898
  " is"      →    374
  " powerful"→    8147
  ...             (~1,00,000 rows)
```

Vocabulary ante just **dictionary index** — *"ee text ki ee number"*. **Meaning, grammar, intelligence** — avi anni **model weights** lo untayi (embeddings + transformer layers), vocabulary lo kaadu.

#### Token ID vs Token value (Embedding) — numbers lo difference

Rendu **numbers** e — kaani **chala veru**. (Section 1.6 lo basic comparison chusam — ikkada deep ga.)

```text
Text  →  [Tokenizer + Vocabulary]  →  Token ID (okka number)  →  [Embedding layer]  →  Embedding (vector — chala numbers)
" is"                                  374                                           [0.12, -0.48, 0.91, ..., 0.05]
```

**ID = index → Embedding table lo row lookup:**

```text
Embedding table (model lopala — training lo nerchukunnadi):
  Row (= Token ID)     Vector (embedding)
  0                    [ 0.03, -0.11,  0.27, ... ]
  1                    [-0.45,  0.08,  0.62, ... ]
  ...
  374  (" is")         [ 0.12, -0.48,  0.91, ... ]   ← ID 374 → ee row theeskuntundi
  ...
  16047 ("Chat")       [ 0.77,  0.20, -0.35, ... ]
  ...
  (~1,00,000 rows  ×  prathi row lo vela numbers — ex: GPT-3 lo 12,288)
```

Slide lo *"ID is something like index"* — exactly ide: `embedding = embedding_table[token_id]`.

| | **Token ID** | **Token value (Embedding)** |
|---|---|---|
| Enti | **Okka integer** — list lo position | **Vector** — vela decimal numbers list |
| Example | `" is"` → `374` | `" is"` → `[0.12, -0.48, 0.91, ...]` |
| Meaning undaa? | ❌ **Ledu** — just label / roll number | ✅ **Undi** — meaning numbers lo encode |
| Ekkada untundi | **Vocabulary** (tokenizer file — public) | **Embedding table** (model weights — secret) |
| Evaru create chesaru | BPE tokenizer training (frequency) | **Model training** (billions of sentences nundi nerchukundi) |
| Maarutunda? | ❌ Eppudu fixed | Training lo update avutundi; usage lo fixed |
| Size | 1 number | 768 – 12,288+ numbers (model batti) |

**ID numbers ki meaning enduku ledu?**

```text
Token IDs:     " king" = 10780     " queen" = 29006     " apple" = 24149     (ardham kosam numbers)
               → 10780 ki 29006 daggara aa? 24149 daggara aa? — numbers chusi emi cheppalem ❌
               → ID 16047 ("Chat") and ID 16048 — pakka pakka numbers, kaani meaning lo sambandham UNDAKKARLEDU

Embeddings:    king  ≈ [0.8, 0.6, 0.1, ...]
               queen ≈ [0.8, 0.5, 0.2, ...]   ← king ki DAGGARA (similar meaning → similar vector) ✅
               apple ≈ [0.1, 0.0, 0.9, ...]   ← dooram (veru meaning)
```

- **ID** = roll number — `101` student ki `102` student tho sambandham ledu, just order lo vachharu.
- **Embedding** = student **full profile** — similar students ki similar profiles (Section 1.6 analogy).
- Andhuke model **IDs meeda direct ga maths cheyyadu** — mundu embedding ga marchi, aa vectors meeda attention, feed forward chestundi.

**Embedding kuda 2 stages lo:**

| Stage | Em untundi | "bank" example |
|---|---|---|
| **Starting embedding** (table nundi) | Prathi token ki **eppudu same** vector — context teliyadu | `bank` ki river sentence lo aina, money sentence lo aina **same** vector |
| **Context embedding** (attention layers tarvata) | Chuttu unna words batti **maarina** vector | River sentence lo "nadi oddu", money sentence lo "money bank" (Add & Norm "bank" example chudandi) |

Ante — **ID fixed**, **starting embedding fixed**, kaani transformer layers lo **context tho meaning maarutundi**.

**Chinna Python illustration (ardham kosam — nijam numbers kaadu):**

```python
# ---------------- Architecture Diagram ----------------
# [Token text]
#    ↓  vocabulary lookup
# [Token ID]  → okka number (index)
#    ↓  embedding table lo aa row
# [Embedding vector]  → meaning unna numbers list
#
# ---------------- Deep Architecture Notes ----------------
# Step 1: vocabulary = token text → ID dictionary (meaning ledu)
# Step 2: embedding_table = prathi ID ki oka vector (training lo nerchukunnadi)
# Step 3: text → ID → embedding_table[ID] → vector

vocabulary = {"king": 0, "queen": 1, "apple": 2}      # vocabulary — token text ki ID matrame, meaning ledu

embedding_table = [                                   # embedding table — row number = token ID
    [0.8, 0.6, 0.1],                                  # row 0 → "king" vector
    [0.8, 0.5, 0.2],                                  # row 1 → "queen" vector — king ki daggara
    [0.1, 0.0, 0.9],                                  # row 2 → "apple" vector — dooram
]

token_id = vocabulary["queen"]                        # step 1: text → ID (index) — idi 1
embedding = embedding_table[token_id]                 # step 2: ID ni index ga vaadi row theeskovadam

print("Token ID:", token_id)                          # output: Token ID: 1  — just position
print("Embedding:", embedding)                        # output: Embedding: [0.8, 0.5, 0.2] — meaning unna numbers
```

> **Oka line lo:** **Vocabulary** = fixed **text ↔ ID** list (meaning ledu, andariki same, eppudu maaradu).
> **Token ID** = **index** (roll number — meaning ledu). **Embedding** = aa index tho embedding table nundi theeskune **vector** (full profile — meaning undi).
> Model **IDs ni kaadu, embeddings ni** process chestundi.

#### Class example — Apple, Orange, Car, Bike: embedding ante features list (Durga Sir)

![Token → Token ID → Vector embedding — Apple example](../images/embedding-token-id-vector-apple.png)

> **Token → Token ID → Vector Embedding**
> `Apple ---> 101 ---> [1.0, 2.5, 3.6, .......]`

- `Apple` → **101** = Token ID (roll number — meaning ledu).
- `101` → **`[1.0, 2.5, 3.6, …]`** = embedding (profile — meaning undi). Ee numbers ki ardham enti? — kinda example chudandi.

![Embedding features — Is it food, machine, round, wheels, grow](../images/embedding-features-apple-orange-car-bike.png)

Durga Sir prathi word ki **5 questions** adigi, prathi daaniki **0 to 10** marks icharu:

| Word | Is it Food? | Is it a machine? | Is it round? | Does it have wheels? | Does it grow? | Embedding |
|---|---|---|---|---|---|---|
| **Apple** | 10 | 0 | 8 | 0 | 10 | `[10, 0, 8, 0, 10]` |
| **Orange** | 10 | 0 | 10 | 0 | 10 | `[10, 0, 10, 0, 10]` |
| **Car** | 0 | 10 | 2 | 10 | 0 | `[0, 10, 2, 10, 0]` |
| **Bike** | 0 | 8 | 4 | 10 | 0 | `[0, 8, 4, 10, 0]` |

**Ee table lo em kanipistundi?**

- **Apple, Orange** — numbers **dadapu same** (food 10, grow 10, machine 0, wheels 0). Round lo matrame konchem difference (8 vs 10).
- **Car, Bike** — numbers **daggara** (machine, wheels high; food, grow 0).
- **Apple vs Car** — **poorthiga veru** numbers.

Ante **embedding = prathi word ni chala questions (features) tho describe chese numbers list**. Similar things ki similar answers → **similar numbers → daggara vectors**.

**Cosine similarity tho check cheddam** (Section 1.9 doubt lo chusina formula — calculate chesinavi):

| Pair | Cosine similarity | Ardham |
|---|---|---|
| Apple ↔ Orange | **0.99** | ✅ Chala similar (rendu fruits) |
| Car ↔ Bike | **0.98** | ✅ Chala similar (rendu vehicles) |
| Apple ↔ Bike | 0.15 | ❌ Sambandham ledu |
| Orange ↔ Car | 0.08 | ❌ Sambandham ledu |
| Apple ↔ Car | 0.07 | ❌ Sambandham ledu |

```text
                 Is it a machine / wheels ↑
                                          │      • Car
                                          │    • Bike        ← vehicles group
                                          │
                                          │
                                          │                    • Apple
                                          │                  • Orange   ← fruits group
                                          └──────────────────────────────→ Is it food / grow
```

**Apple → Orange search chesthe** — Apple vector ki daggara unna vector Orange → *"Apple laantidi = Orange"*. Ide **semantic search** (kinda section) and model lopala **next token scoring** (Section 4.3) lo jarige pani.

> ⚠️ **Important difference — class example vs nijam model:**
>
> | | Class example (Durga Sir) | Nijam model (GPT) |
> |---|---|---|
> | Features | **5**, manam pettina **clear questions** (Is it food?…) | **Vandala nundi velalla** numbers |
> | Labels | Prathi number ki **peru undi** | **Labels levu** — "dimension 37 = food" ani evaru cheppaleru |
> | Values evaru isthaaru | **Manam** (0–10 marks) | **Training lo tane nerchukuntundi** (random start → similar contexts valla daggaraki — kinda doubt) |
>
> Class example **idea ardham avvadaniki perfect** — nijam model kuda ilaage *"chala hidden questions ki answers"* laaga pani chestundi, kaani aa questions evaru define cheyyaru.

#### GPT-5 lo entha numbers / parameters? — Semantic kosam enni features?

Ikkada **rendu veru numbers** unnayi — confuse avvakandi:

| Term | Ardham | Class example lo |
|---|---|---|
| **Embedding dimension** (d_model) | **Prathi token ki enni numbers** — meaning ni describe chese "features" count | **5** (food, machine, round, wheels, grow) |
| **Total parameters** | Model lo **motham numbers (weights)** — embedding table + attention + feed forward + output layer anni kalipi | — |

**GPT-5 gurinchi nijam:**

> **OpenAI GPT-5 parameter count kaani, embedding dimension kaani officially publish cheyyaledu.**
> Internet lo *"3–5 trillion"*, *"52 trillion"* lantivi numbers kanipistayi — avi **unofficial guesses / leaks** matrame, confirm kaadu.
> GPT-4 nundi OpenAI (Anthropic, Google kuda) model size details bayataki ivvatledu.

Andhuke **published** models numbers tho scale ardham chesukundam:

**Embedding dimension — prathi token ki enni numbers (semantic features):**

| Model | Embedding dimension | Source |
|---|---|---|
| Class example | 5 | Durga Sir |
| GPT-2 small | 768 | OpenAI published |
| GPT-2 XL | 1,600 | OpenAI published |
| **GPT-3** (175B) | **12,288** | OpenAI paper |
| Llama 3.1 405B | 16,384 | Meta published |
| OpenAI `text-embedding-3-small` | 1,536 | Semantic search API model |
| OpenAI `text-embedding-3-large` | 3,072 | Semantic search API model |
| **GPT-5** | ❓ **Not published** | — |

**Total parameters — model motham size:**

| Model | Total parameters | Status |
|---|---|---|
| GPT-2 | 1.5 billion | Published |
| GPT-3 | 175 billion | Published |
| Llama 3.1 405B | 405 billion | Published |
| GPT-4, **GPT-5** | ❓ Not published | Trillions range ani estimates — **unofficial** |

**Ardham:**

- Class example lo **5 questions** tho Apple ≈ Orange ani telisindi. GPT-3 lo prathi token ki **12,288 hidden "questions"** — chala **subtle differences** kuda pattukuntundi
  (ex: apple fruit vs Apple company, formal vs casual, positive vs negative tone…).
- **Embedding dimension** = *meaning entha detailed ga* describe cheyyagalado. **Total parameters** = *model motham entha nerchukogaladu* (facts, grammar, reasoning patterns).
- Semantic search lo vaade **embedding models** (`text-embedding-3-small` — 1,536) chat models kanna **chinnavi** — vaati pani okkate: text ni manchi vector ga marchadam.

> **Oka line lo:** Embedding = **features list** — class lo 5 features (food, machine, round, wheels, grow) tho Apple ≈ Orange, Car ≈ Bike.
> Nijam models lo **velalla features** (GPT-3 lo 12,288), avi **training lo tane nerchukuntayi**, labels undavu.
> **GPT-5 numbers OpenAI publish cheyyaledu** — internet lo unna numbers guesses matrame.

**Sources (GPT-5 parameters — official ga publish kaaledu ani confirm):**
- [How many parameters does GPT-5 have? — R-bloggers](https://www.r-bloggers.com/2025/08/how-many-parameters-does-gpt-5-have/)
- [How many parameters does GPT-5 have? — CometAPI](https://www.cometapi.com/en/how-many-parameters-does-gpt-5-have/)
- [The Memo — Special edition — GPT-5 — Lifearchitect](https://lifearchitect.substack.com/p/the-memo-special-edition-gpt-5-aug2025)
#### Doubt: Same category words ki embedding values enduku daggara ga untayi? Evaru identify chesi istaru?

**Short answer:** **Evaru category assign cheyyaru, evaru values set cheyyaru.** Prathi embedding **random numbers tho start** avutundi.
Training lo **similar contexts lo vache words** ki malli malli **similar corrections** vasthayi — kabatti avi **daggaraki** vachestayi.
Closeness **data nundi tanantata tane** vastundi.

##### 1. Core idea — "Oka word ni daani snehitulu (chuttu unna words) batti telusukovachu"

Deenni **distributional hypothesis** antaru — *similar contexts lo vaade words ki similar meanings*.

```text
"I ate a fresh ___"          → apple, mango, banana
"___ juice is sweet"         → apple, mango, orange
"I drove my ___ to office"   → car, bike, scooter
```

`apple`, `mango` **same type sentences** lo malli malli vastayi. `car` **poorthiga veru** sentences lo vastundi.

**Real life example:** Class lo iddaru students eppudu **cricket ground, sports room, PT period** lo kanipisthe — evaru cheppakapoyina
*"veellu sports type"* ani manaki ardham avutundi. Model kuda words ni **ekkada kanipistayo** chusi group chestundi.

##### 2. Values ela daggaraki vastayi? (Training)

**Step 1 — Random start:** Training mundu vectors ki meaning ledu:

```text
apple = [ 0.9, -0.2]     mango = [-0.5,  0.7]     car = [ 0.1,  0.4]   ← random, pattern ledu
```

**Step 2 — Next-token prediction + chinna corrections (gradient descent):**
Model *"I ate a fresh **apple**"* chusi next words predict chestundi → **entha tappu** ayyindo (loss) chustundi →
involved anni numbers ni **konchem** maarustundi — **apple embedding kuda** — next time better prediction kosam.

**Step 3 — Same contexts → same corrections:**
`apple`, `mango` **food context** lo vachina prathi saari — vaati vectors **"food context direction"** vaipu konchem jarugutayi.
`car` **vehicle context** direction vaipu. Idi **billions of times** repeat:

```text
Training tarvata:
apple = [ 0.80, 0.70]
mango = [ 0.75, 0.72]   ← apple ki chala daggara ✅
car   = [-0.60, 0.10]   ← dooram
```

(Toy 2-number vectors — nijam vectors lo vandalu / velalla numbers.)

```text
Training mundu (random):            Training tarvata:

   mango •                              • apple  • mango     ← food group
              • car                     • banana
  • apple                                                    
                                                  • car      ← vehicle group
                                                  • bike
```

**Model enduku ila chestundi?** — **Loss taggiinchadaniki idi efficient way.** `apple`, `mango` rendu *"juice", "sweet", "fresh"* lantivi
similar next words predict cheyyali — similar vectors unte **same downstream weights** rendintiki pani chestayi.
Closeness = **predict cheyyadam baga nerchukovadam valla vachina side effect**.

##### 3. "Daggara" ani ela measure chestaru?

Sadharanam ga **cosine similarity** — rendu vectors **entha same direction** lo unnayo chustundi:

| Value | Ardham |
|---|---|
| **1** | Same direction — chala similar |
| **0** | Sambandham ledu |
| **−1** | Opposite direction |

```text
cos(apple, mango) ≈ 0.99    → chala similar
cos(apple, car)   ≈ -0.63   → sambandham ledu / opposite
```

(Paina toy vectors tho calculate chesinavi.)

Transformer lopala attention **dot product** (Q·K — Section 4.1.1) vaadutundi — same idea, normalize cheyyakunda.


> **Oka line lo:** Embeddings **random ga start**. Similar contexts lo vache words ki next-token training lo **similar corrections** vachi vaati vectors
> **daggaraki jarugutayi** — category evaru define cheyyaru. Closeness ni **cosine similarity / dot product** tho measure chestaru.

#### Semantic Search — meaning batti search ela pani chestundi?

Paina chusam — **similar meaning → daggara vectors**. Ee idea ni vaadi chese search ye **Semantic Search**:
**words match kaakapoyina, meaning match aithe** result vastundi.

##### Keyword search vs Semantic search

Company help documents:

```text
Doc 1: "How to reset your password"
Doc 2: "Refund policy for cancelled orders"
Doc 3: "Steps to change your login credentials"
```

User query: **`"I forgot my login PIN"`**

| | Keyword search (paata method) | Semantic search |
|---|---|---|
| Ela | Query **words** documents lo **exact ga** unnaya chustundi | Query **meaning** ki daggara unna documents chustundi |
| Result | `"login"` → Doc 3 matrame. `"PIN"`, `"forgot"` — ye doc lo levu. **Doc 1 (password reset) miss** ❌ | Doc 1 (password reset) ✅, Doc 3 (login credentials) ✅ — **PIN ≈ password** ani ardham |
| Problem | Synonyms (`PIN` / `password`, `car` / `vehicle`), typos, veru words lo adigithe fail | Exact codes / IDs lo konchem weak (kinda chudandi) |

##### Semantic search — step by step

![Semantic Search — step by step: OKKA SAARI indexing — Documents → 1 Chunking → 2 Embedding model (all-MiniLM-L6-v2, 384 numbers) → 3 Vector Database (Chroma / FAISS / Pinecone). PRATHI QUERY KI search — User query "I forgot my login PIN" → 4 SAME embedding model → Query vector → 5 Similarity search (cosine, stored chunk vectors tho compare) → 6 Top-k results (Doc 1, Doc 3) → user ki / LLM ki (RAG)](../images/3d-tokens-semantic-search-flow.png)

> 👆 **Paina row** (Steps 1–3) = documents ni **okka saari** ready cheyyadam · **Kinda row** (Steps 4–6) = **prathi query ki** jarigedi · Blue curved arrow = query vector ni **stored chunk vectors** tho compare.

> ➕ **Doubt: RAG lo store chesetappudu, retrieve chesetappudu same model vaadala?**
>
> RAG lo **2 different models** untayi — kalapakandi:
>
> | Model | Pani | Same undala? |
> |---|---|---|
> | **Embedding model** (eg `all-MiniLM-L6-v2`) | Text → vector — docs store (Steps 1–3) + query (Step 4) | ✅ **Must be same** — store ki, search ki okate |
> | **LLM** (eg GPT, Claude, Groq Llama) | Retrieved chunks chadivi **answer raastundi** | ❌ **Any LLM** — free choice |
>
> - **Embedding enduku same?** Prathi embedding model ki **own "meaning map"** — model A vector ni model B tho compare = Hyderabad map coordinates ni Chennai map lo chudadam. Dimensions veru aithe (384 vs 1536) **error**; same aithe error raadu kani **results silently wrong** — idi inka danger.
> - **LLM enduku free?** LLM ki **vectors pampam** — retrieve ayina chunks **plain text** ga velthayi (`Context: ... Question: ...`). Kaabatti GPT nundi Claude ki maarchina DB re-build avasaram ledu.
> - ⚠️ **Embedding model maarchithe** (kotha version aina) — **anni docs malli embed chesi** DB rebuild. Model peru DB metadata / config lo save cheyyandi.
>
> **One-liner:** *Embedding model = store lo, search lo same (same map). LLM = edaina — adi text matrame chaduvutundi.*

**Step 1 — Chunking:** Peddha documents ni chinna pieces (chunks) ga — paragraph laaga (mee `RAG/chunking/` folder lo chusina splitters).

**Step 2 — Embedding:** Prathi chunk ni **embedding model** ki isthe — **motham sentence ki okka vector** vastundi.

> **Gamaninchandi:** Paina chusinavi **token embeddings** (prathi token ki oka vector). Semantic search lo **sentence embedding** —
> motham sentence / paragraph ki **okka vector**. Embedding model lopala transformer — anni token vectors ni kalipi (pooling) okka vector chestundi.

**Step 3 — Vector database lo store:** Chunk text + daani vector save. Ide mee **career coach RAG project** lo jarugutundi:
`HuggingFaceEmbeddings("all-MiniLM-L6-v2")` → prathi chunk **384-dim vector** → **ChromaDB** lo store ([rag_engine.py](../Project-ai_career_coach_rag/ai_career_coach_rag/src/rag_engine.py)).

**Step 4 — Query embedding:** User query ni **SAME embedding model** tho vector ga marchali.
⚠️ Documents ki oka model, query ki inko model vaadithe — vectors **veru "language"** lo untayi, compare cheyyalem.

**Step 5 — Similarity search:** Query vector ni anni chunk vectors tho **cosine similarity** (paina doubt) tho compare:

```text
Query: "I forgot my login PIN"

Doc 1  "How to reset your password"             → 0.82  ✅
Doc 3  "Steps to change your login credentials" → 0.74  ✅
Doc 2  "Refund policy for cancelled orders"     → 0.08  ❌
```

(Scores ardham kosam — nijam values model batti maarutayi.)

**Step 6 — Top-k results:** Highest scores unna **k** chunks (ex: top 3) return. Vector DB lu crores of vectors lo kuda **fast** ga vetukutayi (approximate nearest neighbour search — ANN).

##### Semantic search enduku kavali? (Need)

Users **document lo unna exact words** tho adagaru — **vaalla words** tho adugutaru. Keyword search ki **words** matrame telusu, **meaning** teliyadu.

| Real situation | User query | Document lo unnadi | Keyword search | Semantic search |
|---|---|---|---|---|
| Synonyms | `"car repair cost"` | `"vehicle servicing charges"` | ❌ okka word kuda match kaadu | ✅ same meaning |
| Veru phrasing | `"how do I get my money back"` | `"Refund policy for cancelled orders"` | ❌ `"money"`, `"back"` levu | ✅ refund = money back |
| Typo | `"pasword reset"` | `"reset your password"` | ⚠️ `"pasword"` miss | ✅ vector daggara ne untundi |
| Tenglish / veru language | `"naa password marchipoya"` | `"How to reset your password"` | ⚠️ `"password"` okkate match | ✅ multilingual model aithe meaning match |
| Question vs answer | `"Why is my laptop slow?"` | `"Too many background apps reduce performance"` | ❌ common words levu | ✅ answer meaning daggara |

So semantic search avasaram endukante:

1. **Meaning tho vetakadam** — words kaadu, *intent* (user em adugutunnaru) match avvali.
2. **RAG ki base** — LLM ki correct chunks ivvali ante, user question ki **meaning lo daggara** unna chunks kavali (kinda section).
3. **Better user experience** — user exact keyword guess cheyyakkarledu (support bots, e-commerce search, docs search, job ↔ resume matching).

**Doubt: Semantic search nijanga "ardham" chesukuntunda? Relevant info ela istundi?**

Short answer: **Manishi laaga ardham chesukodu.** Text ni **meaning ni capture chese numbers** (vector) ga marchi, query vector ki **daggara** unna document vectors ni vetukutundi. "Understanding" antha — **data nundi nerchukunna patterns, geometry (location) ga store ayyayi**.

*1. Meaning = map lo oka location*

```text
"How do I reset my password?"   → [0.12, -0.45, 0.88, ...]
"Forgot my login credentials"   → [0.10, -0.41, 0.85, ...]   ← chala daggara (common word okkati kuda ledu!)
"Best biryani in Hyderabad"     → [-0.67, 0.22, -0.10, ...]  ← chala dooram
```

Prathi vector ni oka **peddha map lo point** laaga anukondi — same meaning unna texts **pakka pakkana** padatayi.

*2. Model ki ee location ela telusu? — training lo nerchukuntundi*

| Stage | Em jarugutundi | Result |
|---|---|---|
| **Pre-training** (next / masked token prediction — Section 1.9) | Crores of sentences chadivi predict chestundi. `"car"`, `"vehicle"`, `"automobile"` same contexts lo vastayi | Similar context words ki **similar vectors** |
| **Contrastive fine-tuning** (embedding models ki special) | Pairs tho train: ✅ (question, correct answer) → vectors ni **daggaraki laagu**; ❌ (question, random text) → **dooram ga nettu** | Question vector, daani **answer** vector daggara padatayi — anduke "Why is my laptop slow?" ki answer doc match avutundi |
| **Self-attention** (Section 4) | Chuttu unna words chusi meaning decide | `"Apple stock price"` vs `"apple pie recipe"` — "apple" ki **veru vectors** (company vs fruit) |

```text
Contrastive training — pull / push:

  "reset password" ●──── laagu (pull) ────● "forgot login PIN"        ✅ correct pair
          │
          └──────── nettu (push) ──────────────────────● "biryani recipe"   ❌ random pair

Lakhs of pairs tarvata → space ela organize avutundi ante: question + daani answer = daggara
```

*3. Example — keyword vs semantic, ranking lo difference*

Query: **`"My laptop won't turn on"`**

| Stored chunk | Keyword search | Semantic (cosine) |
|---|---|---|
| `"Troubleshooting: device not powering up — check battery and charger"` | ❌ common word ledu | **0.86** ✅ |
| `"How to fix a computer that fails to boot"` | ❌ | **0.81** ✅ |
| `"Laptop buying guide 2026"` | ✅ **TOP** (`"laptop"` match) — kaani intent veru! | 0.52 |
| `"Chicken curry recipe"` | ❌ | 0.04 |

Keyword search **word** chusi buying guide ni paina pettindi; semantic search **intent** (*device on avvatledu → troubleshooting*) chusi correct docs paina pettindi.

*4. Inka accuracy kavali ante — Re-ranker (optional)*

```text
Query → [Bi-encoder: vector search, fast] → top 20 → [Cross-encoder re-ranker: query + chunk KALIPI chadivi score, slow but accurate] → top 3
```

Vector search lo query, document **separate** ga encode avutayi (fast). Re-ranker rendu **kalipi** okka model lo chadivi score istundi — anduke ekkuva accurate, kaani top candidates ki matrame run chestaru.

> **Oka line lo:** Transformer chala text nundi meaning nerchukoni daanni **vector** lo pedutundi → **similar meaning = daggara vectors**. Query ni kuda same model tho vector chesi,
> **daggara unna** stored vectors ni vetiki, vaati text return chestundi. Ide semantic search lo "understanding" — nijamaina ardham kaadu, **learned geometry**.

> Kaani "**daggara**" ani ela decide chestam? Query vector, document vector — rendu **numbers lists**. Vaati madhya closeness ki oka **score** kavali → ade **Cosine Similarity**.

##### Cosine Similarity — enduku idhe vaadutaru?

**Formula** (rendu vectors **A**, **B**):

```text
                    A · B                (dot product: same position numbers multiply chesi add)
cos(θ)  =  ─────────────────────
              |A|  ×  |B|                (prathi vector length: √(squares sum))
```

- **θ** = rendu vectors madhya **angle** (konam).
- Cosine **direction** matrame chustundi — vector **length (size)** ni pattinchukodu (divide by |A|×|B| valla length cancel avutundi).
- Range: **1** (same direction — same meaning) → **0** (sambandham ledu) → **−1** (opposite).

**Enduku direction matrame?** Embedding lo **direction = meaning**, **length = meaning kaadu** (text entha peddadi, words entha repeat ayyayi laantivi length ni maarustayi).
Same topic gurinchi **chinna paragraph**, **peddha paragraph** — rendu **same direction** lo untayi, kaani lengths veru. Manaki kavalsindi *topic same aa?* — so direction compare cheyyali.

##### Example — step by step calculation (toy 3-dim vectors)

Ardham kosam **3 features** matrame anukundam: `[login/account, money/payment, security/password]`

```text
Query  q  "I forgot my login PIN"               = [0.9, 0.1, 0.8]
Doc 1  d1 "How to reset your password"          = [0.8, 0.0, 0.9]
Doc 2  d2 "Refund policy for cancelled orders"  = [0.1, 0.9, 0.0]
```

**Query vs Doc 1:**

```text
Dot product  q·d1 = (0.9×0.8) + (0.1×0.0) + (0.8×0.9) = 0.72 + 0 + 0.72 = 1.44
|q|  = √(0.81 + 0.01 + 0.64) = √1.46 ≈ 1.208
|d1| = √(0.64 + 0.00 + 0.81) = √1.45 ≈ 1.204

cos(q, d1) = 1.44 / (1.208 × 1.204) = 1.44 / 1.455 ≈ 0.99   ✅ chala similar
```

**Query vs Doc 2:**

```text
Dot product  q·d2 = (0.9×0.1) + (0.1×0.9) + (0.8×0.0) = 0.09 + 0.09 + 0 = 0.18
|d2| = √(0.01 + 0.81 + 0.00) = √0.82 ≈ 0.906

cos(q, d2) = 0.18 / (1.208 × 0.906) = 0.18 / 1.094 ≈ 0.16   ❌ sambandham ledu
```

Result: **Doc 1 (0.99) > Doc 2 (0.16)** → password reset doc first vastundi — *"PIN"* ane word Doc 1 lo lekapoyina. ✅

##### Inka simple measures enduku vaadaru? — Euclidean distance / plain dot product problem

Ippudu **Doc 1 ni 2 times peddaga** rasaru anukondi (same content, ekkuva detail) → vector direction same, length double:

```text
d1_long = [1.6, 0.0, 1.8]        (d1 × 2 — meaning SAME)
d2_big  = [1.0, 9.0, 0.0]        (d2 × 10 — refund doc, chala peddadi — meaning SAME as d2)
```

| Measure | q vs d1 | q vs d1_long | q vs d2 | q vs d2_big | Problem |
|---|---|---|---|---|---|
| **Euclidean distance** (takkuva = daggara) | 0.17 | **1.22** | 1.39 | — | Same meaning unna peddha doc ni **dooram** ga chustundi (1.22 ≈ irrelevant doc 1.39 ki daggara) ❌ |
| **Plain dot product** (ekkuva = daggara) | 1.44 | 2.88 | 0.18 | **1.80** | Peddha irrelevant doc (refund, 1.80) correct doc (1.44) ni **beat** chestundi ❌ |
| **Cosine similarity** (ekkuva = daggara) | **0.99** | **0.99** | 0.16 | **0.16** | Length maarina score maaradu — meaning matrame ✅ |

![Cosine similarity 3D — toy vectors on axes login/account, money/payment, security/password. q "forgot my login PIN", d1 password reset and d1_long (2x longer, same direction) point almost the same way — angle about 8 degrees, cosine 0.99 for both. d2 refund policy points toward money — angle about 81 degrees, cosine 0.16](../images/3d-tokens-cosine-angle.png)

> 👆 **q, d1, d1_long** — okate direction (θ ≈ 8°) → cosine **0.99** · d1_long 2x podavu unna score maaradu · **d2** money vaipu (θ ≈ 81°) → **0.16**.

**Oka line lo:** Euclidean / dot product **length** ki mosapotayi; cosine **angle** matrame chustundi — angle = meaning.

> **Practical tip:** Chala embedding models (`all-MiniLM-L6-v2` tho `normalize_embeddings=True`, OpenAI embeddings) vectors ni **length = 1** ga normalize chestayi.
> Appudu **dot product = cosine similarity** — same result, kaani fast ga calculate avutundi. Anduke vector DBs lo "cosine" / "dot" / "inner product" options chustaru.
> Attention lo Q·K (Section 4.1.1) kuda dot product — same family idea.

##### Semantic search + LLM = RAG

```text
User question → semantic search → top chunks → [question + chunks] prompt lo → LLM → answer
```

Ide **RAG (Retrieval-Augmented Generation)** — Section 7.3 lo hallucination taggiinchadaniki, Section 7.8 lo "latest / local info" kosam chusina solution.
LLM ki **mee documents nundi correct chunks** isthe — guess cheyyakunda **mee data base chesukoni** answer istundi.

##### Chinna Python example (sentence-transformers)

```python
# ---------------- Architecture Diagram ----------------
# [Documents]  → embedding model → [document vectors]
#                                        ↓ cosine similarity
# [Query]      → SAME model      → [query vector]
#    ↓
# [Scores]  → highest score unna document = best match
#
# ---------------- Deep Architecture Notes ----------------
# Step 1: embedding model load (all-MiniLM-L6-v2 — local ga run, 384-dim vectors)
# Step 2: documents ni vectors ga marchu
# Step 3: query ni SAME model tho vector ga marchu
# Step 4: cosine similarity tho query vs prathi document compare
# Step 5: score order lo print — meaning daggara unnavi paina

from sentence_transformers import SentenceTransformer        # sentence embedding models load cheyyadaniki
from sentence_transformers import util                       # cosine similarity helper function kosam

model = SentenceTransformer("all-MiniLM-L6-v2")              # embedding model — prathi sentence ki 384 numbers vector

documents = [                                                # search cheyyalsina documents list
    "How to reset your password",                            # doc 0 — password reset
    "Refund policy for cancelled orders",                    # doc 1 — refund
    "Steps to change your login credentials",                # doc 2 — login credentials
]

doc_vectors = model.encode(documents)                        # prathi document → okka vector (3 × 384)

query = "I forgot my login PIN"                              # user query — "PIN" ye doc lo ledu
query_vector = model.encode(query)                           # query ni SAME model tho vector ga marchu

scores = util.cos_sim(query_vector, doc_vectors)[0]          # query vs prathi doc cosine similarity (3 scores)

ranked = sorted(zip(documents, scores), key=lambda pair: float(pair[1]), reverse=True)   # high score modata
for doc_text, score in ranked:                               # prathi document ni score tho print
    print(f"{float(score):.2f}  {doc_text}")                 # password / login docs paina, refund kinda
```

Run cheyyadaniki: `pip install sentence-transformers` (modati saari model download avutundi — tarvata local ga, API key avasaram ledu).

##### Limitations — eppudu jagratha?

| Limitation | Example | Solution |
|---|---|---|
| **Exact codes / IDs / names** | `"Order #A7731"`, `"error E404"` — meaning kaadu, **exact match** kavali | **Hybrid search** — keyword + semantic rendu kalipi |
| **Daggara ≠ correct** | `"hot weather"` query ki `"cold weather"` doc kuda high score (paina hot/cold point) | Re-ranking, LLM tho check |
| **Chunk size** | Chunk chala peddadi → meaning dilute; chala chinnadi → context miss | Chunking tune cheyyali (`RAG/chunking/`) |
| **Model choice** | English model ki Telugu text isthe weak | Multilingual embedding model vaadali |

> **Oka line lo:** Semantic search = **documents + query rendu ni SAME embedding model tho vectors ga marchi**, **cosine similarity** tho
> **meaning lo daggara unna** documents ni vetakadam — words match avvakapoyina. Daaniki LLM kaliste **RAG**.

#### Internal Embeddings vs External Embeddings — difference enti?

"Embedding" ane word **rendu veru chotla** vaadataru — confuse avvakandi:

| | **Internal embeddings** | **External embeddings** |
|---|---|---|
| **Ekkada** | **LLM lopala** (GPT, Llama, Claude) | LLM **bayata** — separate **embedding model** |
| **Pani** | Model **text generate** cheyyadaniki (next token prediction) | Text ni vector ga marchi **search / compare** cheyyadaniki (semantic search, RAG) |
| **Okka vector deeniki** | **Prathi token** ki okka vector | **Motham sentence / chunk / document** ki okka vector |
| **Evaru create** | LLM training lo — embedding table (Section 1.9) | Embedding model (`all-MiniLM-L6-v2`, `text-embedding-3-small`…) |
| **Manaki kanipistaya?** | ❌ Ledu — model lopale (API lo ivvaru) | ✅ Avunu — manam generate chesi **vector DB lo save** chestam |
| **Store ekkada** | Model weights lo | **Vector database** (Chroma, FAISS, Pinecone) |
| **Example size** | Llama 3.1 8B — **4,096** numbers per token | all-MiniLM-L6-v2 — **384** numbers per chunk |
| **Real life** | Brain lopala **thoughts** — bayataki kanipinchavu | Library lo books ki **catalog cards** — vetakadaniki |

##### Internal embeddings — LLM lopala

```text
"I drink tea"  →  tokenizer  →  [ID, ID, ID]  →  EMBEDDING TABLE (LLM lopala)  →  token vectors
                                                       ↓
                                              attention, feed forward ...  →  next token
```

- Section 1.9 lo chusinavi **anni internal embeddings** — Token ID → row lookup → vector → transformer → softmax.
- **Prathi token** ki vector — `I`, `drink`, `tea` — moodu veru vectors.
- Ivi **model lopale** vaadataru — manam chudamu, save cheyyamu. Model ki **"thinking material"**.

##### External embeddings — separate embedding model

```text
"How to reset your password"  →  EMBEDDING MODEL (separate)  →  [0.12, -0.48, ..., 0.33]  (384 numbers)
                                                                     ↓
                                                              VECTOR DATABASE lo save
```

- **Motham sentence / paragraph** ki **okka vector** (lopala token vectors ni kalipi — pooling).
- Manam **generate chesi, save chesi, compare** chestam — Section 1.9 **semantic search** lo chusindi ide.
- Pani: **"ee text ki meaning lo daggara unna text edi?"** — search, recommendation, duplicate detection, clustering.

##### Real example — mee career coach RAG project lo rendu ela kalisi pani chestayi

[rag_engine.py](../Project-ai_career_coach_rag/ai_career_coach_rag/src/rag_engine.py) lo:
- **External:** `HuggingFaceEmbeddings("all-MiniLM-L6-v2")` — prathi chunk ki **384-dim** vector → **ChromaDB**
- **Internal:** `ChatGroq(llama-3.1-8b-instant)` — answer generate chese LLM — lopala **sontha** token embeddings

```text
User: "How do I prepare for a data science interview?"
   │
   ├─① EXTERNAL embedding: question → MiniLM → 384-dim vector
   │
   ├─② ChromaDB lo cosine similarity → top 3 chunks (TEXT) vetuku
   │      "Practice SQL and statistics...", "Build 2-3 projects...", "Revise ML basics..."
   │
   ├─③ [question + 3 chunks TEXT] ni prompt ga LLM ki pampu
   │
   └─④ INTERNAL embeddings: Llama aa prompt TEXT ni malli TOKENIZE chesi,
          tana embedding table lo vectors theeskoni (4,096-dim per token) → attention → answer generate
```

> ⚠️ **Chala important point:** Step ② lo vachina **384-dim vectors LLM ki velthavu!** LLM ki velledi **chunks TEXT** matrame.
> LLM aa text ni **malli tokenize** chesi **tana internal embeddings** vaadutundi.
> External vectors = **vetakadaniki (search)** matrame. Internal vectors = **ardham chesukoni rayadaniki (generate)**.

##### Rendu vectors enduku kalavavu? — Veru "languages"

```text
MiniLM vector   (384 numbers)   — MiniLM training lo nerchukunna "meaning language"
Llama vector    (4,096 numbers) — Llama training lo nerchukunna "meaning language"
```

- Size **veru** (384 vs 4,096), and **numbers ardham** kuda veru — prathi model **sontha ga** nerchukundi.
- Telugu dictionary page number ni English dictionary lo vetikinattu — **match avvadu**.
- Andhuke rules:
  - Documents ki, query ki **SAME external embedding model** vaadali (Section 1.9 semantic search step 4).
  - External embedding model **maarchithe** — documents anni **malli embed** cheyyali (paata vectors pani cheyyavu).
  - External model **edaina** vaadochu, LLM **edaina** vaadochu — rendu **independent** (MiniLM + Llama, OpenAI embeddings + Claude… edaina combo).

##### Quick comparison — oka line lo

| Question | Internal | External |
|---|---|---|
| Edi generate chestundi? | LLM answer text | Search kosam vector |
| Okka vector deeniki? | Token | Sentence / chunk |
| Manam save chestama? | ❌ | ✅ Vector DB |
| Context tho maarutunda? | Starting vector fixed, attention tarvata maarutundi (Section 4.1) | Okka sentence ki okka fixed vector |
| Mee project lo | Llama 3.1 8B (Groq) | all-MiniLM-L6-v2 → ChromaDB |

> **Oka line lo:** **Internal embeddings** = LLM **lopala**, prathi **token** ki, text **generate** cheyyadaniki (manaki kanipinchavu).
> **External embeddings** = separate embedding model tho, prathi **sentence / chunk** ki, **search** cheyyadaniki (vector DB lo save).
> RAG lo external tho **vetukutam**, internal tho **rastundi** — madhyalo velledi **text matrame**, vectors kaadu.

#### Doubt: Tokenizer case-sensitive aa?

**Avunu.** GPT tokenizers (tiktoken / BPE) **case-sensitive** — `Hello`, `hello`, `HELLO` anni **veru veru tokens, veru veru IDs**.

```text
"hello"   →  1 token   (chala common)
"Hello"   →  1 token   (common — kaani "hello" ki VERU ID)
"HELLO"   →  1–2 tokens avvochu  (training text lo takkuva — pieces ga split avvochu)
"HeLLo"   →  chala pieces       (chala rare pattern)
```

(Token counts ardham kosam — exact split kosam `enc.encode("HELLO")` run chesi chudandi.)

**Telusukovalsina points:**

1. **Uppercase ki ekkuva tokens avvochu** — ALL CAPS / mixed case text tokenizer training lo **takkuva** vachindi, kabatti ekkuva pieces.
   Prompt motham **CAPITAL LETTERS** lo rasthe — ekkuva tokens (ekkuva cost — Section 7.2).
2. **Space kuda matter** — `"Hello"` (text modatlo) and `" Hello"` (mundu space tho) kuda **veru tokens** (Section 1.2 lo chusam).
3. **Model ki avi related ani telusu** — IDs sambandham leni numbers, kaani training lo `hello`, `Hello`, `HELLO` **same vidhanga** vaadatam chusindi —
   kabatti vaati **embeddings daggara daggara** untayi. **Tokenizer veru ga unchutundi, model similar ani nerchukuntundi.**

**Enduku lowercase ki marchakunda case unchutaru?** — Case lo **meaning** undi:

| Text | Meaning |
|---|---|
| `Apple` vs `apple` | Company 🍏💻 vs fruit 🍎 |
| `US` vs `us` | Country (America) vs "manam" (pronoun) |
| `Sai` | Capital letter → **peru** ani signal |
| `getUserName` vs `getusername` | Code lo **veru variables** — programming languages case-sensitive |

Anni lowercase chesthe — ee info **pothundi**, model **correct code** kaani, **capital letters tho proper sentences** kaani rayaledu.

**Anni tokenizers ilaa kaadu:**

| Tokenizer | Case | Note |
|---|---|---|
| **GPT, Claude, Llama** | ✅ Case-sensitive (cased) | Case info unchutayi |
| **BERT `uncased`** (`bert-base-uncased`) | ❌ Mundu anni lowercase chestundi | Classification lantivi tasks ki okay, kaani paina differences pothayi |
| **BERT `cased`** | ✅ Case-sensitive | Names / entities kosam better |

> **Oka line lo:** Avunu, **case-sensitive** — `Hello`, `hello` veru tokens; **uppercase ki ekkuva tokens** avvochu;
> kaani model **embeddings tho** avi same meaning ani nerchukuntundi. Case lo meaning undi (`Apple` vs `apple`) — andhuke unchutaru.


### 📝 Revision Notes — Section 1

**⭐ Important Points**
- **Token ≠ word** — token = model chadive/rase chinna piece (word, subword, character, symbol).
- Pipeline: **text → tokenizer → token IDs → embeddings → transformer → token ID → decode → text**.
- **Tokenizer model-specific** — same text ki gpt-4o, gpt-3.5 lo token count veru.
- **tiktoken** = local tokenizer library — model call cheyyadu, embeddings create cheyyadu.
- **Token ID = vocabulary lo index** (just a number); **embedding = meaning vector** (model lopala).
- Similar meaning words ki embeddings **close** — cosine similarity tho measure, semantic search ki base.

**💡 Tips**
- Cost / limit estimate cheyyadaniki API ki pampe mundu **tiktoken tho count** cheyyandi.
- English kanna Telugu/Hindi ki **ekkuva tokens** — cost ekkuva, plan cheyyandi.
- Semantic search lo **documents + query rendu same embedding model** tho embed cheyyali.
- Exact keywords (names, IDs) kosam **hybrid search** (keyword + semantic).

**❌ Common Confusions**
- "Token ID lo meaning undi" — ledu, meaning embeddings lo.
- "tiktoken embeddings istundi" — ledu, IDs matrame.
- "Tokenization random" — ledu, deterministic; randomness model sampling lo.
- "Embeddings close ante same meaning" — kaadu, related matrame (hot ↔ cold kuda close avvochu).

### 🧪 Test Yourself — Section 1 (15 Interview Questions)

1. What is a token, and how is it different from a word?
2. Why do LLMs need tokenization at all?
3. Why does the same sentence give different token counts on different models?
4. What is tiktoken and what is it used for?
5. Does tiktoken call the model or create embeddings? Explain.
6. Describe the full flow from user text to generated text.
7. What is a token ID and what is a vocabulary?
8. Token ID vs embedding — what is the difference?
9. Why are subword tokens (BPE) preferred over word or character tokens?
10. How does a tokenizer handle a misspelled or unknown word?
11. Is tokenization deterministic? Where does randomness in answers come from?
12. What are special tokens in chat format?
13. What is cosine similarity and why is it used with embeddings?
14. Why must the same embedding model be used for documents and queries?
15. Are tokenizers case-sensitive? Why does it matter?

<details>
<summary>✅ Answers (first try yourself, then open)</summary>

1. Token = model process chese chinna text piece (word/subword/char); okka word chala tokens avvochu ("unbelievable" → 3).
2. Model ki numbers matrame telusu — text ni fixed vocabulary IDs ga marchali.
3. Prati model ki own tokenizer & vocabulary — split rules veru.
4. OpenAI tokenizer library — text ↔ token IDs, token count/cost estimate.
5. Ledu — local ga IDs matrame; embeddings model lopala create avtayi.
6. Text → tokenizer (IDs) → embedding → transformer → next token ID → decode → text (loop).
7. Token ID = vocabulary lo position number; vocabulary = model ki telisina anni tokens list.
8. ID = just index (meaning ledu); embedding = meaning capture chese numbers vector.
9. Small vocabulary tho anni words cover, unknown words ni pieces ga split; char tokens too long, word tokens too big vocab.
10. Known subword pieces ga split chestundi — [UNK] avvadu (BPE lo).
11. Avunu, same text → same IDs; randomness sampling (temperature) nundi.
12. Role/message boundaries mark chese tokens (e.g., <|im_start|>, end markers).
13. Rendu vectors madhya angle — direction similarity; meaning similarity measure.
14. Different models different vector spaces — compare cheyyalem.
15. GPT/Claude/Llama cased — "Hello" vs "hello" veru tokens; meaning (Apple vs apple) preserve.

</details>

---

## 🎤 Interview Question Bank — Section 1.1 to 1.9 (30 Qs each)

> **Ela vaadali:** Prathi section ki 30 questions. Modata **answer chudakunda** aloud (English lo) cheppandi, tarvata **✅ Answers** open chesi check cheyyandi. Miss ayinavi Revision Plan lo **Weak Topics Tracker** lo raayandi.
> Questions interview style lo **English**; answers short **Tenglish** lo.

### 1.1 Token vs Word — 30 Questions

1. What is a token in an LLM?
2. Why can't a model work directly with raw text?
3. Does an LLM generate text word by word? Explain.
4. How many forward passes does the model need to write "unbelievable" as `un` + `believ` + `able`?
5. Why does generated text appear word by word on screen?
6. What is the rough rule for tokens vs words in English?
7. About how many tokens are 100 English words?
8. Is "Hyderabad" one token? What does that mean for cost?
9. Why do frequent English words usually become a single token?
10. Which kinds of text usually split into many tokens?
11. Why is Telugu / Hindi text slower and costlier for an LLM?
12. Are `" help"` and `"help"` the same token? Why?
13. What is the "strawberry problem"?
14. Why does an LLM struggle to count letters in a word?
15. What does "tokens per second" measure?
16. How is API billing calculated?
17. Why did Durga Sir's board example (`Hi How can I Help you`) show tokens equal to words?
18. Is a token always smaller than a word?
19. Can one token contain a space? Give an example.
20. Is the unit of generation a word or a token?
21. What is the first thing a model does with your text?
22. What comes after tokenization — before the model sees anything?
23. Give an example of a word that becomes 3 tokens.
24. How does tokenization affect the context window?
25. If a prompt has 750 English words, about how many tokens should you expect?
26. Why should a developer care about token count?
27. What is one softmax pick per token?
28. Why does speed differ between English and Telugu output?
29. Explain "Model generates one token at a time" in one line.
30. What is the one-line summary of Section 1.1?

<details>
<summary>✅ Answers — 1.1</summary>

1. AI chadive **smallest text unit** — full word, word piece, space+word, punctuation edaina avvochu.
2. Model ki **numbers matrame** telusu — text ni tokens → IDs ga marchali.
3. **Kaadu** — token by token; oka word chala tokens avvochu.
4. **3** — prathi token ki oka run (forward pass + softmax pick).
5. Tokens chala fast ga okkokati vastayi kabatti word laaga kanipistundi.
6. **1 token ≈ 0.75 word** (English).
7. **~130 tokens**.
8. Kaadu — `Hyder` + `abad` = **2 tokens**, rendintiki charge.
9. Training text lo chala saarlu vachayi — vocabulary lo **full ga** unnayi.
10. Rare words, names, numbers, Telugu/Hindi text, code symbols.
11. Oke word ki **4–5 tokens** — ekkuva steps, ekkuva cost.
12. **Kaadu** — space kuda token lo bhaagam, **veru IDs**.
13. `strawberry` lo `r` count LLM thappu cheptundi — letters chudadu, `str|aw|berry` chunks matrame.
14. Model **tokens** chustundi, individual letters kaadu.
15. Model okka second lo enni **tokens** generate chestundo (words kaadu).
16. **Tokens** meeda — input + output tokens.
17. Avi anni **common** words — okko word oke token (lucky case, teaching kosam).
18. Kaadu — common word aithe **token = full word** kuda.
19. Avunu — `" How"`, `" are"` (mundu space tho).
20. **Token**.
21. **Tokenize** — text ni tokens ga kosadam.
22. Prathi token ki **token ID** (number).
23. `unbelievable` → `un` + `believ` + `able`.
24. Context window **tokens** lo kolustaru — ekkuva tokens = ekkuva space.
25. **~1,000 tokens** (750 ÷ 0.75).
26. Cost, speed, context limit — anni token count meeda.
27. Prathi step lo model vocabulary lo prathi token ki probability ichhi **okka token** select chestundi.
28. Telugu ki ekkuva tokens per word — ekkuva generation steps.
29. LLM output **okko token** ga — prathi token ki oka full model run.
30. **Unit = token, word kaadu** — speed, cost, spaces, letter-counting anni deeni meeda depend.

</details>

### 1.2 Tiktokenizer Demo — 30 Questions

1. What is Tiktokenizer?
2. What is the difference between Tiktokenizer and tiktoken?
3. What is a tokenizer?
4. Why do you select a model (gpt-4o) in Tiktokenizer?
5. What is a token ID? Give the gpt-4o ID of `Hi`.
6. What is the token count used for?
7. What are roles in a chat message?
8. In the demo, the system message was "Hi How are you" and user was empty. What token count came?
9. Only 4 words were typed — where did the other 11 tokens come from?
10. What are special tokens?
11. What does `<|im_start|>` mean?
12. What does `<|im_sep|>` do?
13. What does `<|im_end|>` mean?
14. What does "im" stand for?
15. What is ChatML?
16. Write the full chat-format text the model actually receives in the demo.
17. Break the 15 tokens into content, role and special tokens.
18. Why did `<|im_start|>` get the same ID (200264) three times?
19. Why are special token IDs so large (200264+)?
20. Why do `How` and `" How"` have different IDs?
21. Do hidden special tokens count toward billing?
22. Do they count toward the context window?
23. Why does the prompt end with `<|im_start|>assistant<|im_sep|>`?
24. How does the model know when to stop answering?
25. What does the model actually "see" — text or numbers?
26. What is the ID of `assistant` in gpt-4o?
27. If the user message is empty, why is there still `<|im_start|>user<|im_sep|><|im_end|>`?
28. What would happen to the token count if you add a user message "OK"?
29. Why is this demo useful for a developer?
30. One-line summary of 1.2?

<details>
<summary>✅ Answers — 1.2</summary>

1. Free website (`tiktokenizer.vercel.app`) — text enni tokens, ye IDs ga marutundo chupistundi.
2. Website = chudadaniki; **tiktoken** = OpenAI Python library (website lopala deene vaadutundi).
3. Text ni tokens ga kosi prathi token ki ID ichhe tool.
4. Prathi model ki **sontha tokenizer** — IDs, count model batti maarutayi.
5. Vocabulary lo token ki fixed number — `Hi` → **12194**.
6. API billing + context window limit.
7. Message evaru pamparu — **System, User, Assistant**.
8. **15 tokens**.
9. Role names (3) + special tokens (8) — chat format wrap.
10. Normal words kaadu — message start / end / separator chupinche hidden markers.
11. "Kotha message start".
12. Role peru ayipoyindi, ikkada nundi content.
13. "Ee message ayipoyindi".
14. **Input Message** (common explanation).
15. **Chat Markup Language** — OpenAI chat format.
16. `<|im_start|>system<|im_sep|>Hi How are you<|im_end|><|im_start|>user<|im_sep|><|im_end|><|im_start|>assistant<|im_sep|>`
17. Content **4** + role names **3** + special **8** = **15**.
18. Same token → **eppudu same ID** — fixed dictionary.
19. Vocabulary **chivara** add chesina extra tokens — normal words kaadu.
20. Space kuda token lo bhaagam — `" How"` veru token.
21. **Avunu**.
22. **Avunu**.
23. Model ki signal — "ippudu nee turn, assistant ga answer rayi".
24. `<|im_end|>` token generate chesi aagipotundi.
25. **Numbers (token IDs)** matrame.
26. **173781**.
27. Format fixed — prathi message ki wrapper vastundi, content lekapoyina.
28. Perugutundi — `OK` token(s) user message lopala add (~1 token).
29. Model ki **nijamga** em velthundo, hidden tokens cost ela add avutundo telustundi.
30. Chat message → roles + special tokens tho wrap → prathi piece ki ID → model ki numbers matrame.

</details>

### 1.3 Model Maarithe Token Count Maarutundi — 30 Questions

1. Same message gave 15 tokens in gpt-4o. How many in gpt-3.5-turbo?
2. Why does the token count change between models?
3. What is a vocabulary?
4. What is vocabulary size?
5. Which tokenizer does gpt-3.5-turbo / gpt-4 use?
6. Which tokenizer does gpt-4o use?
7. Vocabulary size of `cl100k_base`?
8. Vocabulary size of `o200k_base`?
9. What is `\n` and what is its token ID in `cl100k_base`?
10. In gpt-3.5-turbo, what separates the role name from content?
11. In gpt-4o, what separates the role name from content?
12. Where exactly do the extra 2 tokens in gpt-3.5-turbo come from?
13. Compare the ID of `<|im_start|>` in both models.
14. Compare the ID of `Hi` in both models.
15. Can you copy token IDs from one model to another?
16. Does a bigger vocabulary usually mean fewer tokens? Why?
17. Which languages benefit most from a bigger vocabulary?
18. Why do fewer tokens mean lower cost?
19. Why do fewer tokens help the context window?
20. Someone says "this text is 500 tokens". What should you ask?
21. What is the ID of `assistant` in gpt-3.5-turbo vs gpt-4o?
22. Is the content-word count (Hi, How, are, you) different between the two models?
23. Why would a company care about switching to a newer tokenizer?
24. Do Claude or Llama use `o200k_base`?
25. If you estimate cost with the wrong tokenizer, what goes wrong?
26. Why is the separator count the same but the total different?
27. What is a "dictionary" in tokenizer terms?
28. Is the tokenizer part of the model's brain?
29. What would happen if you decode gpt-4o IDs with the gpt-3.5 tokenizer?
30. One-line summary of 1.3?

<details>
<summary>✅ Answers — 1.3</summary>

1. **17**.
2. Prathi model ki **sontha tokenizer** — sontha vocabulary + rules.
3. Tokenizer ki telisina anni tokens list — prathi token ki ID (dictionary).
4. Aa list lo enni tokens.
5. **`cl100k_base`**.
6. **`o200k_base`**.
7. **~1,00,000**.
8. **~2,00,000**.
9. Newline character — ID **198**.
10. `\n` newline.
11. `<|im_sep|>` special token.
12. Messages madhya **2 extra `\n`** (`<|im_end|>` tarvata).
13. gpt-4o **200264**, gpt-3.5 **100264**.
14. gpt-4o **12194**, gpt-3.5 **13347**.
15. **Ledu** — veru dictionaries.
16. Avunu sadharanam ga — ekkuva words / pieces **oke token** ga untayi.
17. English kaani languages — Telugu, Hindi.
18. Billing tokens meeda.
19. Context window tokens lo — ekkuva text pattutundi.
20. **"Ye model / tokenizer lo?"**
21. gpt-3.5 **78191**, gpt-4o **173781**.
22. Kaadu — rendu lo **4 tokens**; IDs matrame veru.
23. Same text ki takkuva tokens → takkuva cost, ekkuva context.
24. **Ledu** — prathi company ki own tokenizer.
25. Cost / context lekka thappu avutundi.
26. Separator rendu lo count avutundi (`\n` vs `<|im_sep|>`) — extra 2 messages madhya newlines valla.
27. Token text ↔ ID mapping file.
28. Kaadu — model kanna mundu jarige separate step (brain = weights).
29. Thappu / garbage text vastundi.
30. Prathi model ki sontha tokenizer — same text ki **count & IDs maarutayi**.

</details>

### 1.4 tiktoken Library — 30 Questions

1. What is tiktoken?
2. Who created tiktoken?
3. How do you install tiktoken?
4. Is tiktoken the same tokenizer OpenAI models use internally?
5. Name 5 uses of tiktoken.
6. How does tiktoken help with cost estimation?
7. How does it help with context window limits?
8. How is tiktoken used in RAG?
9. What does `tiktoken.encoding_for_model("gpt-4o")` return?
10. What does `enc.encode(text)` return?
11. How do you get the token count?
12. What does `enc.decode(ids)` do?
13. What is the output of `enc.encode("Hi How are you")` in gpt-4o?
14. Why is that 4 tokens here but 15 in Tiktokenizer?
15. What is the difference between `encoding_for_model` and `get_encoding`?
16. Which encoding name would you pass to `get_encoding` for gpt-4?
17. Does tiktoken need an API key?
18. Does tiktoken call the GPT model?
19. Can tiktoken work offline?
20. Can you use tiktoken to count tokens for Claude exactly?
21. Why check token count before calling the API?
22. How would you split a document into 500-token chunks?
23. Is tiktoken a model or a dictionary-based tool?
24. What happens if you pass an unknown model name to `encoding_for_model`?
25. Why is `len(ids)` a better length measure than `len(text)` for LLMs?
26. How does tiktoken help in debugging prompts?
27. Website vs library — when do you use which?
28. Write 3 lines of code to count tokens of a string for gpt-4o.
29. If a prompt is 120K tokens and the model limit is 128K, what should you check?
30. One-line summary of 1.4?

<details>
<summary>✅ Answers — 1.4</summary>

1. OpenAI free **Python tokenizer library** — text ↔ token IDs.
2. **OpenAI**.
3. `pip install tiktoken`.
4. **Avunu** — same tokenizer.
5. Token count, cost estimate, context limit check, chunking, debugging / learning.
6. Pampe mundu tokens lekka → price × tokens.
7. Text limit dati pothundha mundhe check.
8. Pedda docs ni **token-based chunks** (eg 500 tokens) ga correct ga kosadaniki.
9. Aa model ki sontha **encoder** object (`o200k_base`).
10. **Token IDs list**.
11. `len(enc.encode(text))`.
12. IDs → malli text.
13. `[12194, 3253, 553, 481]`.
14. Ikkada **plain text** matrame; Tiktokenizer chat format (roles + special tokens) add chesindi.
15. `encoding_for_model` model peru tho; `get_encoding` encoding peru tho (`"cl100k_base"`).
16. `"cl100k_base"`.
17. **Ledu**.
18. **Ledu**.
19. Avunu — modati saari dictionary file download ayyaka.
20. **Ledu** — Claude ki own tokenizer; tiktoken approximate matrame.
21. Cost, limit errors avoid cheyyadaniki.
22. `encode` → IDs list ni 500 size slices ga → prathi slice `decode`.
23. **Dictionary-based tool** — model kaadu.
24. Error (KeyError) — encoding name directly `get_encoding` tho ivvali.
25. Model limits / billing **tokens** lo; characters kaadu.
26. Model ki nijamga ye tokens velthunnayo chupistundi.
27. Website = quick visual check; library = code lo automation.
28. `import tiktoken` · `enc = tiktoken.encoding_for_model("gpt-4o")` · `print(len(enc.encode(text)))`.
29. Output tokens kuda limit lo — answer ki space saripothunda? Trim / summarize.
30. tiktoken = OpenAI tokenizer library — count, cost, limit, chunking kosam.

</details>

### 1.5 Class Example — tiktoken Encode (Durga Sir) — 30 Questions

1. What does `import tiktoken as tt` do?
2. Why use an alias like `tt`?
3. What does `tt.encoding_for_model('gpt-4o')` return?
4. What is `itext` in the class code?
5. What does `encoder.encode(itext)` do?
6. What was the output for `'Hello Chatgpt how are you'`?
7. How many words and how many tokens?
8. Why did `Chatgpt` become 3 tokens?
9. What are the 3 pieces of `Chatgpt`?
10. Which ID is the single letter `g`?
11. What is the ID of `Hello`?
12. Why is ` how` (1495) different from ` How` (3253)?
13. Which IDs matched the 1.2 demo, and why?
14. Why are there no special tokens in this output?
15. What is an encoder (in tokenizer terms)?
16. What is encode vs decode?
17. Does tiktoken access the GPT-4o model?
18. Does it need an API key?
19. When does it need internet?
20. Does it cost money?
21. Explain the 4 internal steps of `encoding_for_model` + `encode`.
22. Which encoding does `gpt-4o` map to?
23. What is a dictionary (vocabulary) file?
24. What is a cache?
25. What does "runs locally" mean?
26. Give the dictionary-book analogy.
27. How do you actually get an answer from GPT-4o?
28. Even with the API, where does tokenization happen?
29. Is running tiktoken first required before calling the API?
30. One-line summary of 1.5?

<details>
<summary>✅ Answers — 1.5</summary>

1. tiktoken load chesi `tt` ane short name ivvadam.
2. Prathi saari full peru rayakunda — chinna code.
3. gpt-4o tokenizer **encoder** object.
4. **Input text**.
5. Text → **token IDs**.
6. `[13225, 17554, 70, 555, 1495, 553, 481]`.
7. **5 words, 7 tokens**.
8. Small-letter `Chatgpt` vocabulary lo oke token ga ledu.
9. ` Chat` + `g` + `pt`.
10. **70**.
11. **13225**.
12. Tokenizer **case-sensitive** — `How`, `how` veru tokens.
13. ` are` = 553, ` you` = 481 — same model, same dictionary.
14. Plain text encode — chat format wrap cheyyaledu.
15. Text ni IDs ga marche object (tokenizer).
16. Encode = text → IDs; decode = IDs → text.
17. **Ledu**.
18. **Ledu**.
19. **Modati saari matrame** — dictionary file download ki.
20. **Ledu** — local ga.
21. Model → encoding name lookup → dictionary file load (cache / download) → text ni pieces ga kosi IDs → list.
22. **`o200k_base`**.
23. Token → ID mapping file (~2 lakh entries for o200k).
24. Download chesina file ni computer lo save — malli download cheyyakunda.
25. Mee computer lone — server ki emi pampadu.
26. tiktoken = dictionary book; number cheppadaniki writer (model) ni call cheyyakkarledu.
27. **OpenAI API** — `openai` library + API key + internet + cost.
28. **OpenAI server lopala** — malli tokenize chestaru.
29. **Ledu** — tiktoken mana side check kosam matrame.
30. tiktoken model ni call cheyyadu — dictionary tho local ga text ni IDs ga marchutundi.

</details>

### 1.6 Doubt — tiktoken Embeddings Create Chestunda? — 30 Questions

1. Does tiktoken create embeddings?
2. Where does tiktoken's work stop?
3. What is the difference between a token ID and an embedding?
4. Give an example of each for `Hello`.
5. Who creates token IDs and who creates embeddings?
6. Do you need model access for token IDs? For embeddings?
7. What is a vector?
8. What is an embedding?
9. What is the embedding layer?
10. What are weights / parameters?
11. Give the roll number vs full profile analogy.
12. Why is the dictionary file public but the embedding table secret?
13. What is the embedding table?
14. Where are embedding values learned?
15. When you call the API, do you send token IDs or text?
16. Does running tiktoken first make the API faster?
17. How do you get embeddings from OpenAI?
18. Name an OpenAI embedding model.
19. Are OpenAI API embeddings the same as GPT-4o's internal embedding layer?
20. Which task needs no API: text → IDs, text → vector, or text → answer?
21. Why do embeddings need model access?
22. What does the server do after receiving your text?
23. In the "Edi ekkada jarugutundi" diagram, what runs on your computer?
24. What runs on the OpenAI server?
25. What is "ID → vector lookup"?
26. Why is a token ID meaningless on its own?
27. Are embeddings used in RAG? How?
28. Do embedding API calls cost money?
29. Can you compute GPT-4o embeddings offline?
30. One-line summary of 1.6?

<details>
<summary>✅ Answers — 1.6</summary>

1. **Ledu**.
2. **Token IDs** daggara.
3. ID = oke plain number (position); embedding = meaning unna vector.
4. `Hello` → `13225`; `Hello` → `[0.21, -0.83, …]`.
5. IDs — **tiktoken** (local); embeddings — **model** (server).
6. IDs ki ❌; embeddings ki ✅.
7. Order lo unna numbers list.
8. Token meaning ni capture chese vector.
9. Model modati step — ID teesukoni vector ichhe part.
10. Training lo nerchukunna billions of numbers — model "brain".
11. ID = roll number (evaro telusu, details kaadu); embedding = full profile.
12. Dictionary public ga release chesaru; embedding table model weights lo bhaagam — secret.
13. Prathi token ki oka row, prathi row lo thousands of numbers.
14. **Model training** lo.
15. **Plain text**.
16. **Ledu** — server malli tokenize chestundi.
17. **Embeddings API** — text pampisthe vector.
18. `text-embedding-3-small`.
19. **Kaadu** — separate embedding model nundi.
20. **Text → IDs** (tiktoken).
21. Values model weights lo untayi.
22. Tokenize → embedding layer → transformer → next token prediction.
23. Text → tokenizer → token IDs.
24. Malli tokenize, embedding layer, transformer blocks, prediction.
25. ID ni row number ga vaadi table nundi vector theeskovadam.
26. Dictionary lo position matrame — meaning info ledu.
27. Avunu — docs, query vectors chesi **search** (semantic search).
28. **Avunu**.
29. **Ledu** — weights secret.
30. tiktoken IDs daggara aagutundi; embeddings model lopala secret weights tho — model / API access kavali.

</details>

### 1.7 Encoding → Transformer → Decoding — 30 Questions

1. What is encoding?
2. What is decoding?
3. What is the embedding step?
4. What is the transformer's role?
5. What are logits?
6. What is softmax?
7. What is the autoregressive loop?
8. List the 7 steps of the full journey.
9. What is added to the embedding besides meaning?
10. What does self-attention do?
11. What does the feed-forward network do?
12. How many times does the transformer block repeat?
13. What does the model output at step 5 — text or ID?
14. Who converts the output ID back to text?
15. When does the loop stop?
16. Why does ChatGPT's answer appear word by word?
17. Show the loop for "I'm fine, thanks".
18. Which steps can tiktoken do on your computer?
19. Which steps need the model?
20. Write code to encode and decode text with tiktoken.
21. How do you see each token piece separately?
22. What is `repr()` used for in that loop?
23. What are the two meanings of "encoder / decoder" in AI?
24. Is GPT encoder-only, decoder-only or both?
25. Does a decoder-only GPT still need tokenizer encode and decode?
26. Where does position info come from?
27. Are the example IDs like 15390 real?
28. Why is the tokenizer called "first and last step"?
29. What is the "brain" part of the pipeline?
30. One-line summary of 1.7?

<details>
<summary>✅ Answers — 1.7</summary>

1. **Text → token IDs** (tokenizer).
2. **Token IDs → text** (reverse).
3. Token ID → meaning vector.
4. Attention tho context ardham chesukoni next token predict — model brain.
5. Vocabulary lo prathi token ki raw score.
6. Logits ni probabilities (motham 1.0) ga marchadam.
7. Okko token generate → input ki add → malli predict → repeat.
8. Encoding → Embedding (+position) → Transformer blocks → Output + Softmax → Pick ID → Decoding → Loop.
9. **Position info**.
10. Prathi token migatha tokens ni chusi context share.
11. Training lo nerchukunna knowledge apply.
12. **N layers** — chala saarlu.
13. **Token ID** (number).
14. **Tokenizer** (reverse lookup).
15. `<|im_end|>` (stop token) vachinappudu.
16. Prathi round lo oka token decode ayi screen meeda vastundi.
17. `I'm` → ` fine` → `,` → ` thanks` → `<|im_end|>` STOP.
18. **[1] Encoding** and **[6] Decoding**.
19. Embedding, transformer, predict ([2]–[5]).
20. `ids = encoder.encode(text)` · `encoder.decode(ids)`.
21. `for i in ids: print(i, repr(encoder.decode([i])))`.
22. Spaces kanipinchela string ni quotes tho chupistundi (`' Chat'`).
23. **Tokenizer** encode/decode (lookup) vs **transformer** encoder/decoder (neural network parts).
24. **Decoder-only**.
25. **Avunu**.
26. Positional encoding / embeddings (embedding step lo add).
27. **Kaadu** — ardham kosam example numbers.
28. Text → IDs (first), IDs → text (last) matrame tokenizer pani.
29. **Embedding + transformer** — model lopala.
30. Encode → Embedding → Transformer → Decode → loop; tiktoken first & last matrame.

</details>

### 1.8 Class Example — Encode + Decode (Durga Sir) — 30 Questions

1. In the class code, why were `itext1` and `itext2` the same text?
2. Did they produce the same token IDs?
3. What does "deterministic" mean?
4. Is the tokenizer deterministic? Is the model answer deterministic?
5. Where does randomness in ChatGPT answers come from?
6. What did `encoder.decode([13225, 11707, 395, 16054, 13, 1412, 382, 1078, 481])` print?
7. How many token IDs and pieces were in that decode?
8. Which ID is the full stop?
9. Are punctuation marks tokens?
10. Which IDs appear in both the encode and the decode example?
11. Why does the decoded text look like a model answer?
12. In real ChatGPT, where does the answer's ID list come from?
13. In the class example, how were the answer IDs produced?
14. Does decode need AI / API access?
15. Draw the real ChatGPT encode → model → decode flow.
16. Is "same text → same tokens" always true?
17. What changes when you switch from gpt-4o to gpt-3.5-turbo?
18. Give the IDs of ` are` and ` you` in both models.
19. Which models use `o200k_base`?
20. Which models use `cl100k_base`?
21. What happens if you decode gpt-4o IDs with gpt-3.5's tokenizer?
22. What rule must you follow for encode and decode?
23. Why must you pass the exact model name to `encoding_for_model`?
24. Would the class decode IDs give the same sentence in gpt-3.5?
25. Write code comparing gpt-4o and gpt-3.5 tokens for one text.
26. Why is the tokenizer described as a "fixed dictionary lookup"?
27. If two users on different computers encode the same text with gpt-4o, do they get the same IDs?
28. Name the 4 learning points from this example.
29. What does "7 IDs" refer to in this section?
30. One-line summary of 1.8?

<details>
<summary>✅ Answers — 1.8</summary>

1. Same text → same tokens ani prove cheyyadaniki.
2. **Avunu** — exact same.
3. Same input → eppudu same output.
4. Tokenizer **deterministic**; model answer **kaadu**.
5. **Model** sampling (temperature) — tokenizer lo kaadu.
6. **"Hello thanks for asking. what is about you"**.
7. **9 IDs → 9 pieces**.
8. **13**.
9. **Avunu** — count kuda avutayi.
10. **13225** (`Hello`), **481** (` you`).
11. "How are you" ki reply laaga undi — model kuda IDs generate chesi decode chestundi.
12. **GPT model** generate chestundi.
13. **Chethitho** ichharu — model call ledu.
14. **Ledu** — dictionary lookup.
15. Text → encode → IDs → GPT model → answer IDs → decode → text.
16. **Same model lo matrame**.
17. Tokenizer → IDs, token count maarutayi.
18. ` are` 553 vs 527; ` you` 481 vs 499.
19. **gpt-4o, gpt-4o-mini**.
20. **gpt-4, gpt-3.5-turbo**.
21. **Thappu / garbage text**.
22. Encode, decode rendu **same model tokenizer** tho.
23. Correct dictionary load avvadaniki — count, cost correct.
24. **Ledu**.
25. `enc_4o = tt.encoding_for_model('gpt-4o')` · `enc_35 = tt.encoding_for_model('gpt-3.5-turbo')` · rendu `encode(text)` print.
26. Training ledu, randomness ledu — table lo chusi ID ivvadam.
27. **Avunu**.
28. Encode/decode reverse · punctuation tokens · model kuda IDs generate → decode · decode ki AI access akkarledu.
29. `'Hello Chatgpt how are you'` ki gpt-4o lo 7 token IDs.
30. Same text → same IDs (same model lo matrame); decode IDs ni text ga marchutundi — model answer chupinche step ide.

</details>

### 1.9 Tokens, Types, Vocabulary, Embeddings & Semantic Search — 30 Questions

1. Class definition: what is a token?
2. Why is tokenization needed in NLP?
3. What are the 3 types of tokens and where is each used?
4. Tokenize "ChatGPT is powerful" as word, subword and character tokens — counts?
5. Why do LLMs use subword tokens?
6. Name 6 problems of word-based tokens.
7. What is OOV / `[UNK]`?
8. What is BPE and how does it build a vocabulary?
9. Who creates the vocabulary — and what do engineers vs the algorithm decide?
10. Does the transformer split words into subwords?
11. How does the transformer understand `Chat` + `G` + `PT` as one product?
12. What happens when you give a word with a spelling mistake?
13. Does BPE search full word → subword → characters?
14. What is the final fallback in byte-level BPE, and why is there no `[UNK]`?
15. Why are character tokens a bad choice for LLMs?
16. Class definition of vocabulary — 5 properties.
17. What does a vocabulary contain and NOT contain?
18. "ID is something like index" — explain.
19. Token ID vs token value (embedding) — 4 differences.
20. Starting embedding vs context embedding — "bank" example.
21. Explain the Apple / Orange / Car / Bike features example.
22. Class example vs real model embeddings — 3 differences.
23. Embedding dimension vs total parameters?
24. Has OpenAI published GPT-5's parameter count?
25. Why do similar-category words get close embeddings? Who sets them?
26. Keyword search vs semantic search — with an example.
27. Steps of semantic search (indexing + query).
28. What is cosine similarity and why is it preferred over Euclidean / dot product?
29. Internal vs external embeddings — and do RAG vectors go to the LLM?
30. Is the tokenizer case-sensitive? Why keep case?

<details>
<summary>✅ Answers — 1.9</summary>

1. **Smallest unit of text that AI understands** — word = 1 token leda chala tokens.
2. Computers raw text ardham chesukolevu — small units → numbers.
3. **Word** (simple NLP), **Subword** (GPTs / LLMs), **Character** (special research).
4. Word **3**, subword **5** (`Chat|G|PT| is| powerful`), character **19**.
5. **Best balance** — medium vocab, kotha words handle, medium sequence.
6. Huge vocabulary · unknown words `[UNK]` · related words connection ledu · Telugu laanti languages explode · word boundary confusion · rare words weak training.
7. **Out Of Vocabulary** — vocabulary lo leni word → `[UNK]`, meaning pothundi.
8. **Byte Pair Encoding** — characters / bytes nundi start → ekkuva pakka pakkana vache pair merge → target size varaku repeat.
9. **Model company** (training mundu); engineers = size, data, special tokens; BPE = ye pieces, merge order, IDs.
10. **Ledu** — **tokenizer** split chestundi (transformer kanna mundu).
11. Prathi piece ki embedding + position; **attention** training lo pieces ni kalipi meaning nerchukuntundi.
12. **Chinna pieces** ga split; training lo typos chusindi + context + attention tho ardham.
13. **Ledu** — bottom-up: bytes nundi merge rules apply (WordPiece / BERT matram greedy longest-match).
14. **Bytes** (0–255) — prathi byte vocabulary lo undi, kabatti `[UNK]` raadu.
15. ~4× ekkuva tokens → context nindutundi, ekkuva cost, slow (~16× attention), pieces ki meaning ledu.
16. Fixed list · model release mundu create · andariki same · usage lo maaradu · tokenizer + embedding layer share.
17. **Token text + ID** matrame; meanings, grammar, intelligence **levu**.
18. ID = embedding table lo **row number** — `embedding = table[id]`.
19. ID = 1 integer, meaning ledu, vocabulary (public), fixed · Embedding = vector, meaning undi, model weights (secret), training lo nerchukundi.
20. Starting = table nundi, context teliyadu (river/money "bank" same); context = attention tarvata, sentence batti maarutundi.
21. 5 questions (food, machine, round, wheels, grow) ki 0–10 marks → Apple ≈ Orange (0.99), Car ≈ Bike (0.98), Apple ↔ Car dooram.
22. Real: velalla features (class lo 5), **labels levu**, values **training lo tane** nerchukuntundi.
23. Dimension = prathi token ki enni numbers (GPT-3 12,288); parameters = model motham weights (GPT-3 175B).
24. **Ledu** — internet numbers guesses matrame.
25. Evaru set cheyyaru — random start; similar contexts lo vache words ki training lo similar corrections (distributional hypothesis).
26. Keyword = exact words; semantic = meaning — "forgot my login PIN" → "reset your password" keyword miss, semantic find.
27. Indexing (okka saari): chunk → embed → vector DB · Query (prathi saari): **same model** tho embed → cosine search → top-k → user / LLM.
28. Vectors madhya **angle** (direction) measure — length ignore; Euclidean / dot product long docs ki mosapotayi.
29. Internal = LLM lopala, prathi token, generate kosam · External = separate model, prathi chunk, search kosam (vector DB) · **Ledu** — LLM ki chunk **text** matrame velthundi.
30. **Avunu** (GPT, Claude, Llama) — case lo meaning undi (`Apple` vs `apple`, `US` vs `us`, code variables).

</details>

---

[← Index](README.md)
