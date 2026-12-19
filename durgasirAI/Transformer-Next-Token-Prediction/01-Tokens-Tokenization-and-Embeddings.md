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

> **Ivi real interviews lo adige generic questions** — class examples / notes lo specific outputs gurinchi kaadu. Prathi section **topic** meeda 30 questions.
> **Ela vaadali:** Modata **answer chudakunda** aloud (English lo) cheppandi → tarvata **✅ Answers** open chesi check. Miss ayinavi Revision Plan lo **Weak Topics Tracker** lo raayandi.
> Questions **English** lo (interview laaga); answers short **Tenglish** lo.

### 1.1 Tokens & Tokenization Basics — 30 Questions

1. What is a token in the context of LLMs?
2. Why do LLMs work on tokens instead of whole words or single characters?
3. Is a token the same as a word? Explain with an example.
4. Does an LLM generate text word by word or token by token?
5. What is the rough token-to-word ratio for English text?
6. How do tokens affect the cost of using an LLM API?
7. How do tokens affect latency?
8. What is a context window and in what unit is it measured?
9. Why do languages like Telugu or Hindi use more tokens than English?
10. Why do LLMs struggle with tasks like counting letters or reversing a word?
11. Why can LLMs make mistakes with arithmetic on long numbers?
12. How are spaces and punctuation handled during tokenization?
13. What is the difference between input tokens and output tokens? Are they priced the same?
14. What happens if your input exceeds the model's context window?
15. What does "tokens per second" measure and why does it matter?
16. How would you reduce the number of tokens in a prompt?
17. Does `max_tokens` limit the input, the output, or both?
18. How does tokenization affect code generation?
19. Why is a character limit different from a token limit?
20. Why can emojis or special symbols take multiple tokens?
21. How is a token related to the model's vocabulary?
22. Why is token count model-dependent?
23. What is an end-of-sequence (EOS) token?
24. How would you estimate the cost of processing one million documents with an LLM?
25. How does tokenization impact multilingual applications?
26. What is truncation and what are its risks?
27. What is prompt caching and how does it relate to tokens?
28. How does tokenization affect structured output like JSON?
29. Why is the whole conversation history counted as tokens on every chat turn?
30. Explain tokenization to a non-technical stakeholder in one minute.

<details>
<summary>✅ Answers — 1.1</summary>

1. Model process chese **smallest text unit** — full word, word piece, punctuation, space+word edaina avvochu.
2. Words aithe vocabulary huge + unknown words; characters aithe sequence chala podavu — tokens **balance**.
3. Kaadu — common words 1 token, rare / long words chala tokens (`unbelievable` → `un|believ|able`).
4. **Token by token** — prathi token ki oka forward pass.
5. **1 token ≈ 0.75 word** (~4 characters).
6. Billing **input + output tokens** meeda — ekkuva tokens = ekkuva cost.
7. Prathi output token ki oka step — ekkuva output tokens = ekkuva time; pedda input = slow first token.
8. Model okkasari chudagalige max text — **tokens** lo kolustaru (input + output).
9. Tokenizer mostly English data tho build — Telugu script chinna pieces / bytes ga split.
10. Model **letters chudadu**, token chunks matrame chustundi.
11. Numbers irregular pieces ga split avutayi — digit-level alignment ledu, maths "pattern" ga chestundi.
12. Space sadharanam ga next word token lo bhaagam (`" hello"`); punctuation separate tokens.
13. Input = prompt, output = generated. **Output sadharanam ga costly** (per token ekkuva price).
14. API **error** istundi leda truncate — old content kolpotam.
15. Generation speed — UX, throughput, cost planning ki key metric.
16. Short clear instructions, extra examples teeseyyadam, history summarize, RAG top-k taggiinchadam, format compact.
17. **Output** matrame — input limit context window ne.
18. Indentation, symbols, variable names ekkuva tokens — code ki token cost ekkuva.
19. Model limits **tokens** lo; characters count same aina tokens veru avvochu.
20. Byte-level tokenizers lo emoji = chala bytes → chala tokens.
21. Prathi token vocabulary lo oka entry — fixed **ID** tho.
22. Prathi model ki **own tokenizer + vocabulary**.
23. Generation aapamani chepe special token — model daanni generate chesthe stop.
24. Sample docs tho avg tokens kanukkoni × 1M × price (input + output) + overhead; batch / cheaper model consider.
25. Some languages ki ekkuva tokens → ekkuva cost, takkuva context, slow; multilingual tokenizer / model choose cheyyali.
26. Limit ki saripodu ani text cut cheyyadam — important info kolpovachu.
27. Repeat ayye same prompt prefix ni provider cache chestundi — cached input tokens cheap / fast.
28. Braces, quotes, keys anni tokens — verbose JSON ekkuva cost; short keys / schema help.
29. Model **stateless** — prathi turn ki app full history malli pamputundi.
30. "AI text ni chinna mukkalu (tokens) ga kosi numbers ga marchi chaduvutundi; mana bill, speed, limits anni ee mukkala count meeda."

</details>

### 1.2 Chat Templates, Roles & Special Tokens — 30 Questions

1. What are the system, user and assistant roles in a chat model?
2. What is a chat template?
3. What are special tokens? Give examples.
4. Why are special tokens needed?
5. What is ChatML?
6. How does a chat API convert a list of messages into model input?
7. What happens if you use the wrong chat template with an open-source model?
8. Do hidden template tokens count toward billing and the context window?
9. How does the model know where its response should start?
10. How does the model know when to stop generating?
11. What are BOS and EOS tokens?
12. What is the difference between a system prompt and a user prompt?
13. Why does the model usually follow the system prompt over the user prompt?
14. Is an LLM stateful? How does it "remember" earlier turns?
15. How is a multi-turn conversation represented to the model?
16. What does `apply_chat_template` do in Hugging Face?
17. What does `add_generation_prompt` do?
18. Compare ChatML, Llama 2 `[INST]` and Llama 3 header formats.
19. Why are special token IDs often at the end of the vocabulary?
20. How are tool / function calls represented in chat formats?
21. How does conversation length affect cost and latency?
22. How do you manage very long chat histories?
23. What is the difference between a base model and an instruct / chat model regarding templates?
24. If you fine-tune with a custom chat template, what must you ensure?
25. What is prompt injection and how do roles / special tokens relate to it?
26. What happens if a user types a special token string like `<|im_end|>` in their message?
27. Why might a model print template tokens in its output?
28. What does `skip_special_tokens=True` do when decoding?
29. How would you debug exactly what is being sent to the model?
30. Why do closed APIs hide the template while open models expose it?

<details>
<summary>✅ Answers — 1.2</summary>

1. System = rules / persona, User = question, Assistant = model reply.
2. Messages ni model training format lo raw text ga marche **fixed format** (roles + special tokens).
3. Normal text kaadu — structure markers: `<s>`, `</s>`, `<|im_start|>`, `<|im_end|>`, `<|eot_id|>`.
4. Message boundaries, roles, start / stop signals model ki clear ga cheppadaniki.
5. OpenAI chat format — `<|im_start|>role ... <|im_end|>`.
6. Server side template apply chesi okka token sequence ga marchi model ki istundi.
7. Quality padipotundi — model rambling, roles confuse, stop avvakapovadam.
8. **Avunu** — rendintiki.
9. Chivara open `assistant` header — "ippudu nee turn".
10. **EOS / end-of-turn** token generate chesinappudu (leda max_tokens / stop sequence).
11. BOS = sequence start, EOS = sequence end markers.
12. System = behaviour / rules (persistent); User = prati turn request.
13. Instruction tuning lo system ki priority ivvadam nerchukundi — guarantee kaadu.
14. **Stateless** — app prathi turn ki full history (incl. assistant replies) malli pamputundi.
15. Anni messages roles tho order lo okka sequence ga concatenate.
16. Messages list ni aa model correct template tho string / token IDs ga marchutundi.
17. Chivara assistant header add — model reply start cheyyadaniki.
18. ChatML `<|im_start|>role` · Llama 2 `<s>[INST] <<SYS>>…<</SYS>> … [/INST]` · Llama 3 `<|start_header_id|>role<|end_header_id|>` + `<|eot_id|>`.
19. Base vocabulary build ayyaka **tarvata add** chesaru.
20. Special tokens / structured JSON blocks tho — model tool call JSON generate, app execute chesi result tool role lo pamputundi.
21. Prathi turn ki full history → tokens perugutayi → cost + latency perugutayi.
22. Sliding window, old turns summarize, important facts memory lo, RAG.
23. Base model ki template ledu (text continue); instruct model specific template tho train ayyindi.
24. Training, inference rendu lo **exact same template** + tokenizer special tokens add.
25. User input lo instructions pettu model ni hijack cheyyadam; roles separation help, kani full protection kaadu.
26. Good tokenizers default ga **plain text** ga treat / error — special token ga allow cheyyakudadu.
27. Wrong template, leda decode lo special tokens skip cheyyakapovadam.
28. Output text lo special tokens remove chestundi.
29. Rendered template print / log, tokenizer tho tokens inspect, provider logs / LangSmith tracing.
30. Closed APIs messages JSON teeskoni internal ga format chestayi; open models lo manam template apply cheyyali.

</details>

### 1.3 Tokenizers Across Models & Vocabulary Size — 30 Questions

1. Why do different LLMs have different tokenizers?
2. What is vocabulary size? Give typical values.
3. What are the trade-offs of a larger vocabulary?
4. What are the trade-offs of a smaller vocabulary?
5. How does vocabulary size affect the embedding matrix and output layer?
6. Why can't token IDs be reused across different models?
7. When switching models, what token-related things must you re-check?
8. Why do newer tokenizers often have larger vocabularies?
9. Can you change a model's tokenizer after training? Why or why not?
10. How do you add new tokens to an existing tokenizer?
11. What is tokenizer "fertility"?
12. How do tokenizers create cost unfairness across languages?
13. How would you compare the efficiency of two tokenizers?
14. What are `cl100k_base` and `o200k_base`?
15. Do Claude, Llama and Gemini share the same tokenizer?
16. How does tokenizer choice affect code-heavy workloads?
17. Why can the same prompt cost differently on two models?
18. Do modern byte-level tokenizers have an out-of-vocabulary problem?
19. How are vocabulary size and sequence length related?
20. Does a bigger model always need a bigger vocabulary?
21. How do you count tokens for a non-OpenAI model?
22. What goes wrong if you budget tokens using another model's tokenizer?
23. How does number tokenization differ across tokenizers and why does it matter?
24. What is a tokenizer's compression ratio?
25. What are "glitch tokens"?
26. When fine-tuning, can you use a different tokenizer from the base model?
27. How does vocabulary size affect softmax compute?
28. How would you choose a vocabulary size when training your own model?
29. Why do special tokens differ between model families?
30. In one line, why does the same text give different token counts on different models?

<details>
<summary>✅ Answers — 1.3</summary>

1. Prathi company own data, languages, size, algorithm tho tokenizer train chestundi.
2. Vocabulary lo motham tokens — ~32K (Llama 2), ~100K (`cl100k`), ~128K (Llama 3), ~200K (`o200k`).
3. ✅ Takkuva tokens / text, multilingual better · ❌ pedda embedding + output layer, rare tokens weak ga train.
4. ✅ Chinna model layers · ❌ podavu sequences, ekkuva cost, slow.
5. Embedding = **V × d**, output layer = **d × V** — V perigithe rendu perugutayi.
6. Prathi tokenizer ki **own ID mapping** — same ID veru token.
7. Context limit, token counts, cost, chunk sizes, prompt length, stop tokens, template.
8. Multilingual + code text ni compress cheyyadaniki — takkuva tokens, cheap, ekkuva context.
9. **Ledu** easily — embeddings prathi ID ki train ayyayi; change chesthe retrain kavali.
10. `tokenizer.add_tokens()` → `model.resize_token_embeddings()` → new rows train (fine-tune).
11. Avg **tokens per word** — takkuva aithe efficient.
12. Same meaning ki kontha languages ki ekkuva tokens → ekkuva bill, takkuva context.
13. Same corpus ni rendu tho encode chesi tokens / word, bytes / token compare.
14. OpenAI encodings — `cl100k` (GPT-3.5 / 4, ~100K), `o200k` (GPT-4o family, ~200K).
15. **Ledu** — prathi family ki own tokenizer.
16. Whitespace / indentation / symbols handle chese tokenizer code ki takkuva tokens.
17. Veru tokenizer (veru count) + veru price per token.
18. **Ledu** — prathi byte vocabulary lo undi, `[UNK]` raadu.
19. Pedda vocab → takkuva tokens per text (short sequence); chinna vocab → podavu.
20. Kaadu — vocab size, model size independent decisions.
21. Aa model **Hugging Face tokenizer** leda provider **token-count API**; response `usage` field.
22. Under / over estimate → context overflow errors leda wrong cost.
23. Kontha digits individual ga, kontha groups ga split — arithmetic accuracy ni affect chestundi.
24. Okka token ki average **enni bytes / characters** — ekkuva aithe better compression.
25. Training lo sariga nerchukoni rare tokens — model weird output istundi.
26. **Ledu** — base tokenizer ne vaadali (embeddings daaniki tied).
27. Prathi step vocabulary lo prathi token ki score — V perigithe compute perugutundi.
28. Languages, domain (code), compute budget, multilingual efficiency balance — experiments.
29. Prathi family own chat template / training conventions.
30. **Prathi model ki own tokenizer + vocabulary** — split, IDs, count maarutayi.

</details>

### 1.4 Token Counting & Budget Management in Practice — 30 Questions

1. Why should you count tokens before sending a request?
2. Which tools can you use to count tokens?
3. How do you get the exact token usage after an API call?
4. How do you estimate the cost of a single request?
5. How do you handle a document larger than the context window?
6. Why chunk by tokens rather than by characters?
7. What is chunk overlap and why is it used?
8. How do you choose a `max_tokens` value?
9. What happens if input tokens + `max_tokens` exceed the context limit?
10. How do you trim chat history to fit the context window?
11. How do you monitor token usage in production?
12. List strategies to reduce token cost.
13. Is tokenization for hosted APIs done client-side or server-side?
14. Why might your local token count differ from the billed count?
15. How are images and tool definitions counted?
16. Does token counting need a GPU or model weights?
17. What is a token budget guard and how would you implement one?
18. How do you count tokens when streaming responses?
19. What is a TPM (tokens per minute) rate limit?
20. How do you handle rate-limit errors?
21. When would you use a batch API?
22. When does prompt caching help the most?
23. How do you pick a chunk size for RAG?
24. Why is character-based truncation risky?
25. How can you test that prompts stay within budget?
26. What is per-message token overhead in chat APIs?
27. How do you estimate tokens for a non-English user base?
28. Should you put long static instructions at the start or end of a prompt for caching? Why?
29. How do you decide between a cheaper smaller model and a bigger one for cost?
30. Design a token-aware summarization service for very long documents.

<details>
<summary>✅ Answers — 1.4</summary>

1. Context limit errors avoid, cost estimate, output ki space undo check.
2. `tiktoken` (OpenAI), Hugging Face `tokenizers` / `AutoTokenizer`, provider token-count endpoints.
3. Response lo **`usage`** field (prompt / completion / total tokens).
4. (input tokens × input price) + (expected output × output price).
5. Chunking + map-reduce summarize, RAG tho relevant parts matrame, long-context model.
6. Model limits tokens lo — exact fit; characters tho over / under.
7. Chunks madhya konchem text repeat — boundary daggara context kolpokunda.
8. Expected answer length + buffer; cost / latency control.
9. API **error** — input taggiinchu leda max_tokens taggiinchu.
10. Old turns drop / summarize, system prompt + recent turns keep.
11. `usage` log, dashboards, alerts, tracing tools (LangSmith), per user / feature tracking.
12. Short prompts, caching, smaller model, RAG top-k taggiinchu, history summarize, output limit, batch API.
13. **Server-side** — client counting estimate matrame.
14. Chat template overhead, tool schemas, images, system tokens — local ga count cheyyamu.
15. Provider rules batti tokens ga convert (image size batti; tool JSON schema text ga).
16. **Ledu** — tokenizer files matrame, CPU chalu.
17. Request pampe mundu count → limit daatithe trim / summarize / reject.
18. Stream lo chunks count, leda final `usage` (stream options lo enable).
19. Okka minute lo use cheyyagalige max tokens (account / model limit).
20. **Exponential backoff** retry, queue, request size taggiinchu.
21. Urgent kaani bulk jobs — cheap (discount), async.
22. Same long prefix (system prompt, docs) malli malli vaadinappudu.
23. Content type batti (paragraph size), embedding model limit, retrieval tests (~200–800 tokens common).
24. Word / token madhyalo cut, limit exact ga fit avvadu, meaning break.
25. Unit tests lo prompts render chesi tokenizer tho count assert.
26. Prathi message ki role / separator tokens extra.
27. Real samples tho tokens per word measure — English ratio vaadakandi.
28. **Start lo** — caching exact prefix match meeda pani chestundi.
29. Task difficulty eval chesi — quality saripothe cheap model; routing pattern.
30. Token-based chunk + overlap → prathi chunk summary (parallel) → summaries combine → final summary; budget guards + usage logging.

</details>

### 1.5 The Tokenizer as a Component — 30 Questions

1. What is the difference between a tokenizer and a model?
2. Is a tokenizer a neural network? Is it learned?
3. What does "encode" mean for a tokenizer?
4. Which files make up a tokenizer?
5. Why can a tokenizer run offline without model weights?
6. Is tokenization deterministic?
7. What is pre-tokenization?
8. What is normalization in tokenization?
9. Are LLM tokenizers case-sensitive? What is the impact?
10. How are leading spaces represented in tokens?
11. What is SentencePiece?
12. What is a "fast" tokenizer in Hugging Face?
13. What is offset mapping and where is it used?
14. What are `input_ids` and `attention_mask`?
15. Why is padding needed and which side do decoder models pad on?
16. What does the `truncation` option do?
17. Why must training and inference use the same tokenizer?
18. How do you load the right tokenizer for a model in Hugging Face?
19. How does a tokenizer handle emojis or unseen characters?
20. Why can the same word map to different tokens depending on position?
21. How do you inspect the individual tokens of a string?
22. What bugs come from tokenizer mismatch?
23. Why does adding one space change the token count?
24. Is tokenization usually a performance bottleneck?
25. Does the tokenizer itself have a length limit?
26. What are `token_type_ids`?
27. How do you safely handle user text that contains special-token strings?
28. Where is the tokenizer run in an API-based app vs a self-hosted model?
29. What is the "tokenizer.json" file?
30. Explain the tokenizer's role in an LLM system in one minute.

<details>
<summary>✅ Answers — 1.5</summary>

1. Tokenizer = text ↔ IDs converter (rules + vocab); model = IDs meeda reasoning chese neural network.
2. Neural network **kaadu**; vocabulary / merges data nundi **nerchukuntundi** (BPE training), tarvata fixed.
3. Text → token IDs.
4. Vocab, merges (BPE), config, special tokens map — HF lo `tokenizer.json`.
5. Lookup + rules matrame — weights avasaram ledu.
6. **Avunu** — same input, same IDs.
7. Text ni mundu spaces / punctuation / regex tho words ga split — tarvata subwords.
8. Unicode cleanup (NFC), uncased models lo lowercase, accents strip.
9. Avunu (GPT, Llama, Claude) — `Hello`, `hello` veru IDs; casing meaning unchutundi.
10. Space token lo bhaagam (`" hello"`, SentencePiece lo `▁hello`).
11. Raw text (spaces tho) direct ga BPE / Unigram train chese library — Llama, T5.
12. Rust-based tokenizers — fast batch encode, offsets support.
13. Prathi token ki original text lo character positions — NER, highlighting.
14. `input_ids` = token IDs; `attention_mask` = real token (1) vs padding (0).
15. Batch lo same length kavali; decoder models generation ki **left padding**.
16. Max length kanna podavu text ni cut chestundi.
17. IDs ↔ embeddings mapping same undali — leda garbage.
18. `AutoTokenizer.from_pretrained("model-name")`.
19. Byte-level fallback — bytes ga split, `[UNK]` raadu.
20. Leading space, capitalization, pakkana characters batti veru tokens.
21. `tokenizer.tokenize()` / `convert_ids_to_tokens()`, tiktoken lo `decode([id])`.
22. Garbage output, wrong special tokens, length errors, bad fine-tune results.
23. Space next word token lo kalisipotundi / separate token — split maarutundi.
24. Sadharanam ga **kaadu** — model compute tho compare chesthe chala fast.
25. Tokenizer ki limit ledu; **model** context limit undi.
26. BERT lo sentence A / B identify chese segment IDs.
27. Special tokens ni plain text ga encode (disallow special), input sanitize.
28. API = provider server lo; self-hosted = mana inference server lo.
29. HF fast tokenizer full definition — vocab, merges, normalizer, pre-tokenizer, post-processor.
30. Text ni model ki ardham ayye IDs ga, output IDs ni malli text ga marche **translator** — first & last step.

</details>

### 1.6 Token IDs vs Embeddings — 30 Questions

1. What is an embedding?
2. What is the difference between a token ID and an embedding?
3. What is an embedding layer / embedding matrix?
4. How is an embedding looked up from a token ID?
5. What is the shape of the embedding matrix?
6. Are embeddings learned or fixed?
7. Why not feed token IDs directly into the network as numbers?
8. What is one-hot encoding and why are embeddings better?
9. What is embedding dimension? Give typical values.
10. What are the trade-offs of a larger embedding dimension?
11. Static vs contextual embeddings — what is the difference?
12. How do Word2Vec / GloVe embeddings differ from transformer embeddings?
13. Can you access a closed LLM's internal embeddings through its API?
14. How do you get embeddings for your own text?
15. Is the embedding model the same as the chat model?
16. What is weight tying?
17. Why are positional embeddings needed?
18. Absolute positional embeddings vs RoPE — difference?
19. What does it mean that embeddings "capture meaning"?
20. Can embeddings contain bias?
21. What is embedding normalization and why is it used?
22. Token embeddings vs sentence embeddings?
23. What pooling strategies create a sentence embedding?
24. How are embeddings of newly added tokens initialized?
25. Do embeddings change during fine-tuning (full vs LoRA)?
26. How much memory does an embedding matrix take?
27. How are the vocabulary and the embedding table connected?
28. What is the LM head ("unembedding")?
29. Can you interpret individual embedding dimensions?
30. Explain embeddings to a beginner.

<details>
<summary>✅ Answers — 1.6</summary>

1. Text / token meaning ni capture chese **numbers vector**.
2. ID = meaning leni index; embedding = meaning unna vector.
3. Prathi token ki oka row unna learned table (`V × d`).
4. ID ni row index ga vaadi row teeskovadam (one-hot × matrix tho equivalent).
5. **Vocabulary size × embedding dimension**.
6. **Training lo learned**; inference lo fixed (frozen).
7. IDs ki order / distance meaning ledu — 101, 102 related kaadu.
8. Vocab size podavu 0/1 vector — huge, sparse, similarity ledu; embeddings dense + meaning.
9. Prathi token vector length — 768, 4096, 12288.
10. ✅ Ekkuva detail · ❌ ekkuva memory, compute, overfitting.
11. Static = word ki eppudu same vector; contextual = sentence batti maarutundi (attention tarvata).
12. Word2Vec / GloVe static, word-level; transformer embeddings subword + contextual.
13. **Ledu** — weights private.
14. **Embedding models / APIs** (OpenAI embeddings, sentence-transformers).
15. Sadharanam ga **kaadu** — separate, search kosam train chesina model.
16. Input embedding matrix ni output LM head tho **share** — parameters save.
17. Attention ki order teliyadu — position info add cheyyali.
18. Absolute = prathi position ki vector add; **RoPE** = Q/K ni position batti rotate (relative, better long context).
19. Similar meaning texts ki daggara vectors — distance / angle tho measure.
20. **Avunu** — training data bias (gender, culture) nerchukuntayi.
21. Vector length 1 ga scale — dot product = cosine, fair comparison.
22. Token = prathi token ki; sentence = motham text ki okka vector.
23. Mean pooling, CLS token, max pooling, last token.
24. Random / existing embeddings average tho — tarvata fine-tune.
25. Full fine-tune lo update avutayi; LoRA lo sadharanam ga frozen.
26. V × d × bytes per number (eg 128K × 4096 × 2 bytes ≈ 1 GB fp16).
27. Vocabulary ID = embedding table **row number** — same numbering.
28. Final hidden vector ni vocabulary scores (logits) ga marche layer.
29. Sadharanam ga **ledu** — dimensions ki clear labels undavu.
30. "Prathi word ki oka secret profile (numbers list) — similar words ki similar profiles."

</details>

### 1.7 End-to-End LLM Inference Pipeline — 30 Questions

1. Walk through what happens from a user prompt to the model's response.
2. What is a forward pass?
3. What are logits?
4. What does softmax do?
5. What is autoregressive generation?
6. What is the role of self-attention?
7. What is the role of the feed-forward network?
8. What is a transformer block / layer?
9. What decoding strategies exist?
10. How does temperature affect output?
11. Top-k vs top-p sampling — difference?
12. What is the KV cache and why is it important?
13. Prefill vs decode phase — what is the difference?
14. Why does generation get slower or costlier with long contexts?
15. What is time-to-first-token (TTFT)?
16. How does streaming work?
17. What can stop generation?
18. Encoder-only vs decoder-only vs encoder-decoder models?
19. Why are GPT-style models decoder-only?
20. What is causal masking?
21. What is the LM head?
22. Why does the model output a probability for every vocabulary token?
23. Where does randomness in LLM output come from?
24. What is detokenization and what can go wrong while streaming?
25. What is continuous batching in inference servers?
26. What is quantization and how does it affect inference?
27. What is speculative decoding?
28. What are repetition / frequency penalties?
29. Why can't the model go back and edit tokens it already generated?
30. What are the main bottlenecks in LLM inference?

<details>
<summary>✅ Answers — 1.7</summary>

1. Template apply → tokenize → embeddings + position → transformer layers → logits → sample token → decode → loop till stop.
2. Input ni model layers anni dvara okasari pampi output teeskovadam.
3. Vocabulary lo prathi token ki raw scores.
4. Scores ni probabilities (sum 1) ga marchutundi.
5. Okko token generate chesi input ki add chesi next predict — repeat.
6. Prathi token migatha tokens ni chusi context collect.
7. Prathi token vector ni transform — nerchukunna knowledge apply.
8. Attention + feed-forward + residual + norm unna okka unit — chala stack chestaru.
9. Greedy, temperature sampling, top-k, top-p, beam search.
10. Low = focused / predictable; high = creative / random.
11. Top-k = top k tokens nundi; top-p = cumulative prob p varaku unna tokens nundi (dynamic size).
12. Past tokens Key / Value save — prathi step malli compute cheyyakunda → fast.
13. Prefill = full prompt okasari process (parallel); decode = okko token (sequential).
14. Attention + KV cache memory context tho perugutayi.
15. Request nundi first token vachevaraku time — mostly prefill.
16. Prathi token generate avvagane client ki pamputaru (SSE).
17. EOS token, `max_tokens`, stop sequences.
18. Encoder-only (BERT — understand), decoder-only (GPT — generate), encoder-decoder (T5 — translate / summarize).
19. Next-token generation ki simple, scalable, pre-training ki direct fit.
20. Prathi token future tokens chudakunda mask.
21. Final hidden state → vocabulary logits layer.
22. Next token edaina avvochu — anni options ki score kavali.
23. **Sampling** (temperature, top-p) — tokenizer lo kaadu.
24. IDs → text; multi-byte characters partial bytes ga vasthe broken chars — buffer cheyyali.
25. Requests ni dynamic ga batch lo kalipi GPU full use.
26. Weights takkuva bits (8 / 4-bit) — memory, speed save, konchem quality loss.
27. Chinna draft model tokens guess, pedda model verify — fast.
28. Already vachina tokens ki penalty — repetition taggistundi.
29. Autoregressive — prathi token past ni fixed ga teeskuntundi, revise mechanism ledu.
30. GPU memory bandwidth, KV cache size, long contexts, sequential decode.

</details>

### 1.8 Determinism, Decoding & Tokenizer Compatibility — 30 Questions

1. Is tokenization deterministic?
2. Is LLM output deterministic? Why not?
3. How do you make LLM outputs as deterministic as possible?
4. Does temperature 0 guarantee identical outputs every time?
5. What is the `seed` parameter?
6. Is encode → decode always lossless?
7. What happens if you decode IDs with a different model's tokenizer?
8. Why must encode and decode use the same tokenizer?
9. Are punctuation marks and whitespace tokens?
10. How does decoding restore spaces between words?
11. Why can decoding a single token produce strange characters?
12. "Decoding" means two things in LLMs — what are they?
13. How would you reproduce an LLM bug reported by a user?
14. Why can the same prompt give different answers after a model version update?
15. Is greedy decoding deterministic?
16. How do you evaluate an LLM fairly given non-determinism?
17. Is it safe to store token IDs long-term as a compact text format?
18. How would you migrate stored token IDs to a new model?
19. What is round-trip testing for a tokenizer?
20. What are logprobs?
21. How do logprobs help in debugging or confidence estimation?
22. Why does prompt caching need an exact prefix match?
23. What does the `n` parameter (multiple samples) do?
24. How does self-consistency use non-determinism?
25. When do you want a high temperature?
26. When do you want a low temperature?
27. What is constrained / structured decoding?
28. What is token healing?
29. Should you pin model versions in production? Why?
30. Summarize: deterministic tokenizer vs probabilistic model.

<details>
<summary>✅ Answers — 1.8</summary>

1. **Avunu** — fixed lookup.
2. **Kaadu** by default — sampling randomness.
3. Temperature 0 / greedy, fixed seed, same model version, same params.
4. **Kaadu** — GPU floating point, batching valla chinna differences raavachu.
5. Random sampling ni repeatable cheyyadaniki fixed start number (best-effort).
6. Byte-level BPE (GPT) lo **avunu**; uncased / normalizing tokenizers (BERT uncased) lo case / accents pothayi.
7. Garbage / wrong text.
8. ID ↔ text mapping same undali.
9. **Avunu**.
10. Spaces token lone untayi (`" world"`) — just concatenate.
11. Okka character chala bytes / tokens lo split — partial bytes.
12. Tokenizer decode (IDs → text) vs generation decoding strategy (greedy / sampling).
13. Exact prompt, params (temperature, seed), model version, history log chesi replay.
14. Weights, tokenizer, tuning maarutayi.
15. **Avunu** (theoretically) — hardware noise tappa.
16. Multiple runs average, temperature 0, fixed test sets, statistical comparison.
17. **Kaadu** — model-specific; text store cheyyadam better.
18. Old tokenizer tho decode → text → new tokenizer tho encode.
19. Encode → decode chesi original text same aa check.
20. Generate chesina token ki model ichhina **log probability**.
21. Low logprob = model unsure — hallucination signal, classification confidence.
22. Cache prefix tokens meeda key — okka token maarina cache miss.
23. Same prompt ki multiple independent answers.
24. Chala answers sample chesi **majority** answer select.
25. Creative writing, brainstorming, variety.
26. Facts, code, extraction, classification.
27. Output ni schema / grammar ki match ayye tokens matrame allow (valid JSON guarantee).
28. Prompt chivara token boundary problem fix — last token back off chesi regenerate.
29. **Avunu** — silent behaviour changes avoid, reproducible.
30. Tokenizer = same input, same IDs (fixed); model = probabilities nundi sample — randomness model lo.

</details>

### 1.9 Tokenization Algorithms, Embeddings & Semantic Search — 30 Questions

1. Compare word, subword and character tokenization.
2. Why do modern LLMs use subword tokenization?
3. How does BPE (Byte Pair Encoding) work?
4. What is byte-level BPE and what problem does it solve?
5. BPE vs WordPiece — difference?
6. What is the Unigram language model tokenizer?
7. How is a tokenizer vocabulary built, and who decides its size?
8. What is the OOV problem and how does subword tokenization solve it?
9. How do LLMs handle misspelled words?
10. How does tokenization affect non-English and low-resource languages?
11. What is the distributional hypothesis?
12. How do similar words end up with similar embeddings?
13. What is semantic search?
14. Keyword search vs semantic search — when would you use each?
15. What is hybrid search?
16. Describe the steps to build a semantic search system.
17. What is a vector database? Give examples.
18. What is approximate nearest neighbour (ANN) search? Name an algorithm.
19. Cosine similarity vs dot product vs Euclidean distance?
20. When are dot product and cosine similarity the same?
21. Must the same embedding model be used for indexing and querying? Why?
22. What happens if you change your embedding model in production?
23. Internal (LLM) embeddings vs external (embedding model) embeddings?
24. Bi-encoder vs cross-encoder — what is a re-ranker?
25. How do you choose an embedding model?
26. How does chunking strategy affect retrieval quality?
27. How do you evaluate retrieval quality?
28. What are the limitations of semantic search?
29. Are LLM tokenizers case-sensitive and why keep case information?
30. How does semantic search fit into a RAG pipeline?

<details>
<summary>✅ Answers — 1.9</summary>

1. Word = huge vocab, OOV · Character = tiny vocab, chala podavu sequences · Subword = balance.
2. Medium vocab, OOV ledu, reasonable sequence length.
3. Characters / bytes nundi start → ekkuva frequent pair merge → target vocab size varaku repeat.
4. Bytes (256) base — edaina text / language / emoji tokenize, `[UNK]` ledu.
5. BPE = frequency tho merge; WordPiece = likelihood score tho merge + encode lo greedy longest-match (BERT).
6. Pedda vocab nundi start chesi takkuva useful pieces remove — probabilistic (SentencePiece, T5).
7. Company training mundu corpus meeda train; **size, data mix, special tokens** engineers decide.
8. Vocabulary lo leni word → `[UNK]`; subword known pieces ga break chestundi.
9. Typo ni chinna pieces ga split; training lo typos chusindi + context tho ardham.
10. Ekkuva tokens → cost, takkuva context, weak quality — multilingual tokenizers help.
11. **Similar contexts lo vache words ki similar meaning**.
12. Training lo same contexts → similar gradient updates → vectors daggaraki.
13. Words kaadu, **meaning** batti vetakadam (embeddings + similarity).
14. Keyword = exact codes, IDs, names; semantic = synonyms, natural questions.
15. Keyword (BM25) + vector search scores kalipi — rendu benefits.
16. Chunk → embed → vector DB store → query embed (same model) → similarity top-k → (re-rank) → return.
17. Vectors store + fast similarity search — Chroma, FAISS, Pinecone, Weaviate, pgvector.
18. Exact kaakapoyina chala fast ga daggara vectors — **HNSW**, IVF.
19. Cosine = angle; dot = angle + length; Euclidean = straight distance. Text ki cosine common.
20. Vectors **normalized** (length 1) aithe.
21. **Avunu** — prathi model ki own vector space; mix chesthe compare meaningless.
22. **Anni documents re-embed** chesi index rebuild.
23. Internal = LLM lopala, prathi token, generation kosam; external = separate model, prathi chunk, search kosam (vector DB).
24. Bi-encoder = query, doc separate encode (fast); cross-encoder = kalipi score (accurate) — top results re-rank.
25. Language, domain, quality benchmarks (MTEB), dimension, cost, latency, context length.
26. Pedda chunks meaning dilute; chinna chunks context miss — size + overlap tune.
27. **Recall@k, Precision@k, MRR, nDCG** — labelled query-doc pairs tho.
28. Exact match weak, "similar ≠ correct", chunking issues, domain / language mismatch.
29. **Avunu** — `Apple` vs `apple`, `US` vs `us`, code variables lo meaning undi.
30. Retrieval step — relevant chunks vetiki LLM prompt lo context ga pettadam; LLM grounded answer.

</details>

---

[← Index](README.md)
