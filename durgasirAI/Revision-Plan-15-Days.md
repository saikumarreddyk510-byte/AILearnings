# 15-Day Revision Plan — Durga Sir AI Notes 📅

> **Goal:** `durgasirAI/` lo unna anni notes — Linear Regression, Transformers, Prompting (Sections 1–26), n8n AI Agents — **15 days lo full revise** + interview ready.
>
> **Start:** Wed 16 Dec 2026 → **End:** Wed 30 Dec 2026. Start date maarithe, dates vadilesi Day numbers follow avvandi.

**Order enduku ila?** Foundation nunchi paiki — prati block mundu block meeda depend avutundi:

```
Linear Regression  →  Transformers  →  Prompting  →  n8n AI Agents  →  Final Review
(model data nunchi    (LLM lopala      (LLM ni ela    (prompts + memory   (weak topics +
 nerchukuntundi)       ela pani)        vaadali)       + tools = agent)    mock interview)
```

**📍 Line numbers gurinchi:**
- Prati item ki **file + start line → end line** ichanu. Link click cheyyandi (VS Code editor lo **Ctrl+Click**) — direct ga aa **start line** ki velthundi.
- Ivi **15 Dec 2026 snapshot**. Notes lo kotha class content add aithe numbers konchem maarutayi — appudu **section number (§)** chusi follow avvandi.

---

## Daily Routine — prati roju ide pattern 🔁

| Step | Time | Emi cheyyali |
|---|---|---|
| 1. Warm-up | 10 min | Ninna chadivina **Revision Notes / Key Points** (prati day lo lines ichanu) + ninna weak list |
| 2. Read | 1.5–2 hrs | Ee roju lines. Screenshots (📸) skip — text lo already undi; doubt unte matrame open |
| 3. Test | 20–30 min | **🧪 Test Yourself** — answers open cheyyakunda **aloud / paper meeda** answer, tarvata check. Time takkuva unte **odd Qs (1, 3, 5…)** matrame |
| 4. Mark | 5 min | Miss ayina Qs ni kinda **Weak Topics Tracker** lo raayandi |
| 5. Hands-on | 15 min (optional) | Ee roju chinna task — chesthe concept gattiga gurtuntundi |

- ⏱️ **Time takkuva unna roju (~1 hr):** Revision Notes / Key Points + Test Yourself matrame — full reading next free time lo.
- 🔄 **Oka roju miss aithe:** Skip cheyyakandi — next day ki kalipi chadavandi. **Day 7** light ga undi — catch-up ki vaadukondi.
- ☑️ **Tick cheyyadaniki:** `- [ ]` ni `- [x]` ga maarchandi.

---

## Overview 🗺️

**File short names:** **LR** = `Linear-Regression-sklearn.md` · **T/README, T/01 … T/08** = `Transformer-Next-Token-Prediction/` files · **P** = `Prompting.md` · **N** = `n8n-automation/n8n-Automation.md`

| Day | Date | Topics | Where (file : lines) | Load |
|---|---|---|---|---|
| 1 | Wed 16 Dec | Linear Regression · Transformer README · Tokens §1.1–1.8 | LR 1–242 · T/README 1–82 · T/01 1–780 + Q bank 2041–2591 | ~1,070 lines + 240 Qs · 3–3.5 h |
| 2 | Thu 17 Dec | Tokens §1.9 — token types, Token ID vs Embedding, semantic search | T/01 782–2031 + Q bank 2593–2660 | ~1,250 + 30 Qs · 3–3.5 h |
| 3 | Fri 18 Dec | Transformer job · Whiteboard example · Attention, QKV, Softmax | T/02 1–426 · T/03 1–120 · T/04 1–451 | ~960 · 2.5 h |
| 4 | Sat 19 Dec | GPT pipeline, GPU/TPU, Encoder side | T/04 453–1545 | ~1,090 · 2.5–3 h |
| 5 | Sun 20 Dec | Decoder side + GPT connection | T/04 1547–2668 | ~1,120 · 2.5–3 h |
| 6 | Mon 21 Dec | Working flow · Code loop · Gotchas §7.1–7.9 | T/05 1–108 · T/06 1–133 · T/07 1–794 | ~1,000 · 2.5 h |
| 7 | Tue 22 Dec | Fine-tuning, RAG architecture · Summary · **Transformer recap** ✅ | T/07 796–1445 · T/08 1–88 | ~730 + recap · 2.5 h |
| 8 | Wed 23 Dec | Prompting §1–7 — basics, RTC CO, zero/one/few-shot | P 1–988 | ~910 · 2–2.5 h |
| 9 | Thu 24 Dec | §8–13 — tone, length, controls, reusable, role/persona/tone | P 992–1929 | ~870 · 2–2.5 h |
| 10 | Fri 25 Dec | §14 Reasoning prompts · §16 ReAct | P 1933–2772 · P 3371–3602 | ~1,050 · 2.5–3 h |
| 11 | Sat 26 Dec | §15 Reliability · §17 Prompt Debugger · §18 chaining basics (18.1–18.3) | P 2776–3367 · P 3606–3785 · P 3789–4037 | ~980 · 2.5 h |
| 12 | Sun 27 Dec | §18.4–18.7 — resume demo, branching, controlled chaining, variable injection | P 4039–5254 | ~1,220 · 3 h |
| 13 | Mon 28 Dec | §19–24 — roles & serialization, Alpaca, ChatML, INST templates, structured output, sampling, injection, RAG prompting, tool calling | P 5258–7389 | ~2,130 · 4.5–5 h |
| 14 | Tue 29 Dec | §25–27 ✅ (evals, advanced, prompt minimalism, token optimization) · n8n §1–4 — agents, agent vs agency, architecture | P 7393–8025 · N 1–880 | ~1,440 · 3.5 h |
| 15 | Wed 30 Dec | n8n §5–8 — memory, builder mindset, automation flow, dashboard ✅ · **Final review + mock interview** | N 884–2529 | ~1,650 + review · 5–5.5 h |

**Total:** ~15,000 lines · ~38–40 hours (≈ 2.5 hrs/day).

---

## Day-by-day ✅

### Day 1 · Wed 16 Dec — Foundations 🌱

**📖 Read**
- [ ] [Linear-Regression-sklearn.md](Linear-Regression-sklearn.md#L1) · **L1 → L242** · full
- [ ] [Transformer README.md](Transformer-Next-Token-Prediction/README.md#L1) · **L1 → L82** · big picture + architecture diagram
- [ ] [01-Tokens-Tokenization-and-Embeddings.md](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L1) · **L1 → L780** · §1.1 → §1.8

**🎯 Focus — ivi clear ga cheppagalagali:**
- `model.fit(hours, marks)` lopala em jarugutundi; Linear Regression → Transformer connection
- Token vs word; model maarithe (gpt-4o vs gpt-3.5-turbo) token count enduku maarutundi
- tiktoken em chestundi — **embeddings create cheyyadu**
- Encode → Transformer → Decode — full process

**✍️ Practice**
- [ ] LR class code — hours maarchi marks predict cheyyandi → [LR §3 · L136 → L211](Linear-Regression-sklearn.md#L136)
- [ ] tiktoken tho mee peru / oka sentence encode → decode → [01 §1.5 · L314 → L414](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L314) · [01 §1.8 · L656 → L780](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L656)
- [ ] 🎤 Interview Question Bank — §1.1 → §1.8 (30 Qs each, 240 total) → [01 · L2041 → L2591](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L2041)

### Day 2 · Thu 17 Dec — Tokens & Embeddings deep 🔤

**🔁 Warm-up:** [LR §5 Gurthu Pettukovalsina Points · L230 → L237](Linear-Regression-sklearn.md#L230)

**📖 Read**
- [ ] [01-Tokens-Tokenization-and-Embeddings.md](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L782) · **L782 → L2031** · §1.9 full class notes + Revision Notes

**🎯 Focus**
- Tokenization enduku; token types — word / character / subword; word-based ni LLMs enduku vaadavu
- Spelling mistake word → subword / character ga split
- Tokenizer, vocabulary, **Token ID vs Embedding** (Apple / Orange / Car / Bike features example)
- Semantic search; internal vs external embeddings; tokenizer case-sensitive aa?

**✍️ Practice**
- [ ] 🧪 Test Yourself — Section 1 → [01 · L1994 → L2031](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L1994)
- [ ] 🎤 Interview Question Bank — §1.9 (30 Qs) → [01 · L2593 → L2660](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L2593)
- [ ] Tiktokenizer lo oka spelling mistake word type chesi split chudandi

### Day 3 · Fri 18 Dec — Transformer job + Attention 🎯

**🔁 Warm-up:** [01 Revision Notes · L1972 → L1992](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L1972) + Day 2 weak Qs

**📖 Read**
- [ ] [02-What-Transformer-Does-and-Why.md](Transformer-Next-Token-Prediction/02-What-Transformer-Does-and-Why.md#L1) · **L1 → L426** · full
- [ ] [03-Whiteboard-Example-Line-by-Line.md](Transformer-Next-Token-Prediction/03-Whiteboard-Example-Line-by-Line.md#L1) · **L1 → L120** · full
- [ ] [04-Inside-Transformer-Attention-Softmax-GPU.md](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L1) · **L1 → L451** · §4 intro → §4.2

**🎯 Focus**
- Transformer oke oka pani — **next token prediction**
- RNN / LSTM problems → Transformer enduku vachindi
- Self-attention; **Query / Key / Value** + formula; attention vs self vs multi-head
- Softmax — scores ni probabilities ga maarchadam

**✍️ Practice**
- [ ] 🧪 Test Yourself — Section 2 → [02 · L385 → L422](Transformer-Next-Token-Prediction/02-What-Transformer-Does-and-Why.md#L385) · Section 3 → [03 · L79 → L116](Transformer-Next-Token-Prediction/03-Whiteboard-Example-Line-by-Line.md#L79)
- [ ] Attention formula ni memory nunchi raasi, prati part explain cheyyandi → check: [04 §4.1.1 · L90 → L293](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L90)
- [ ] Calculator tho softmax([2, 1, 0]) chesi ~[0.67, 0.24, 0.09] vastunda check cheyyandi

### Day 4 · Sat 19 Dec — GPT pipeline + Encoder 🏗️

**🔁 Warm-up:** [02 Revision Notes · L367 → L383](Transformer-Next-Token-Prediction/02-What-Transformer-Does-and-Why.md#L367) · [03 Revision Notes · L64 → L77](Transformer-Next-Token-Prediction/03-Whiteboard-Example-Line-by-Line.md#L64)

**📖 Read**
- [ ] [04-Inside-Transformer-Attention-Softmax-GPU.md](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L453) · **L453 → L1545** · §4.3 → §4.6 lo **Feed Forward** varaku (encoder side)

**🎯 Focus**
- GPT internal full pipeline (lopala nundi)
- Attention — input tokens ki aa, output tokens ki aa, rendintiki aa?
- GPU / TPU — ee maths ekkada run avutundi, enduku GPU
- Encoder: positional encoding, multi-head attention, add & norm, feed forward

**✍️ Practice**
- [ ] Encoder block ni memory nunchi draw cheyyandi: embedding + positional encoding → multi-head attention → add & norm → feed forward → add & norm

*(Section 4 Test Yourself repu — file chivara undi.)*

### Day 5 · Sun 20 Dec — Decoder + GPT 🔁

**🔁 Warm-up:** 04 "Gurthu pettukovalsina points" → [L593 → L601](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L593) · [L880 → L887](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L880)

**📖 Read**
- [ ] [04-Inside-Transformer-Attention-Softmax-GPU.md](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L1547) · **L1547 → L2668** · "Right side — Decoder" → file chivari varaku (Revision Notes kuda)

**🎯 Focus**
- Encoder anni input tokens okkasari chustundi vs Decoder okko token
- Decoder red loop — okko token generate chesi malli input lo pettadam
- Prathi block ni oka line lo cheppagalagali
- Ee diagram ki GPT ki sambandham → [04 · L2573 → L2591](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L2573)

**✍️ Practice**
- [ ] 🧪 Test Yourself — Section 4 → [04 · L2627 → L2664](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L2627)
- [ ] Full Transformer diagram (encoder + decoder) blank paper meeda draw chesi 5 min lo explain cheyyandi

### Day 6 · Mon 21 Dec — Flow + Gotchas part 1 ⚠️

**🔁 Warm-up:** [04 Revision Notes · L2604 → L2625](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L2604)

**📖 Read**
- [ ] [05-Working-Flow-Start-to-End.md](Transformer-Next-Token-Prediction/05-Working-Flow-Start-to-End.md#L1) · **L1 → L108** · full
- [ ] [06-Code-Example-Next-Token-Loop.md](Transformer-Next-Token-Prediction/06-Code-Example-Next-Token-Loop.md#L1) · **L1 → L133** · full
- [ ] [07-Gotchas-Context-Hallucination-RAG-FineTuning.md](Transformer-Next-Token-Prediction/07-Gotchas-Context-Hallucination-RAG-FineTuning.md#L1) · **L1 → L794** · §7.1 → §7.9

**🎯 Focus**
- Start-to-end flow: text → tokens → embeddings → transformer → next token → loop
- Model ki memory ledu; context window limit
- Hallucination enduku; temperature — same prompt, different answers
- GPT memory 2 types; GPT strengths & limitations; web search + tokens

**✍️ Practice**
- [ ] 🧪 Test Yourself — Section 5 → [05 · L67 → L104](Transformer-Next-Token-Prediction/05-Working-Flow-Start-to-End.md#L67) · Section 6 → [06 · L92 → L129](Transformer-Next-Token-Prediction/06-Code-Example-Next-Token-Loop.md#L92)
- [ ] 06 lo next-token loop code ni line-by-line trace cheyyandi

### Day 7 · Tue 22 Dec — Gotchas part 2 + Transformer recap ✅

**🔁 Warm-up:** [05 Revision Notes · L51 → L65](Transformer-Next-Token-Prediction/05-Working-Flow-Start-to-End.md#L51) · [06 Revision Notes · L74 → L90](Transformer-Next-Token-Prediction/06-Code-Example-Next-Token-Loop.md#L74)

**📖 Read**
- [ ] [07-Gotchas-Context-Hallucination-RAG-FineTuning.md](Transformer-Next-Token-Prediction/07-Gotchas-Context-Hallucination-RAG-FineTuning.md#L796) · **L796 → L1445** · §7.10 Fine-tuning → file chivari varaku
- [ ] [08-Summary.md](Transformer-Next-Token-Prediction/08-Summary.md#L1) · **L1 → L88** · full

**🎯 Focus**
- Fine-tuning — enti, enduku, eppudu
- RAG full architecture → [07 §7.11 · L1073 → L1376](Transformer-Next-Token-Prediction/07-Gotchas-Context-Hallucination-RAG-FineTuning.md#L1073)
- Fine-tuning vs RAG — eppudu edi

**✍️ Recap — Transformer block (45 min)**
- [ ] 🧪 Test Yourself — Section 7 → [07 · L1404 → L1441](Transformer-Next-Token-Prediction/07-Gotchas-Context-Hallucination-RAG-FineTuning.md#L1404) · Section 8 → [08 · L47 → L84](Transformer-Next-Token-Prediction/08-Summary.md#L47)
- [ ] Weak Topics Tracker lo unna Transformer Qs malli try cheyyandi
- [ ] 2 min aloud: *"ChatGPT ki 'Hi' isthe lopala em jarugutundi?"* — tokens → embeddings → attention → next token loop

💡 Ivala light day — mundu days lo emaina miss aithe ivala catch-up cheyyandi.

### Day 8 · Wed 23 Dec — Prompting basics ✍️

**🔁 Warm-up:** [08 Revision Notes · L31 → L45](Transformer-Next-Token-Prediction/08-Summary.md#L31)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L1) · **L1 → L988** · §1 → §7

**🎯 Focus**
- Prompt ante enti; clear prompt → good output; bad vs good; clarity rules
- **RTC CO** — Role, Task, Context, Constraints, Output format
- Zero-shot vs one-shot vs few-shot; few-shot vs fine-tuning

**✍️ Practice**
- [ ] 🧪 Test Yourself (7 sets — time takkuva aithe odd Qs) → §1 [L31–68](Prompting.md#L31) · §2 [L98–135](Prompting.md#L98) · §3 [L168–205](Prompting.md#L168) · §4 [L231–268](Prompting.md#L231) · §5 [L309–346](Prompting.md#L309) · §6 [L429–466](Prompting.md#L429) · §7 [L951–988](Prompting.md#L951)
- [ ] Oka real task ki RTC CO prompt raasi, daanni one-shot → few-shot ga maarchandi

### Day 9 · Thu 24 Dec — Controls & Persona 🎭

**🔁 Warm-up:** [§7 One-line Summary · L931 → L941](Prompting.md#L931) · [§7 Key Points · L943 → L949](Prompting.md#L943)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L992) · **L992 → L1929** · §8 → §13

**🎯 Focus**
- 4 common tones; length control; "only output this" control
- Reusable prompt (template); chinna words → pedda output change (power words)
- Role vs Persona vs Tone — 3 layers; domain personas

**✍️ Practice**
- [ ] 🧪 Test Yourself → §8 [L1067–1104](Prompting.md#L1067) · §9 [L1169–1206](Prompting.md#L1169) · §10 [L1282–1319](Prompting.md#L1282) · §11 [L1406–1443](Prompting.md#L1406) · §12 [L1509–1546](Prompting.md#L1509) · §13 [L1892–1929](Prompting.md#L1892)
- [ ] Oka prompt ki 3 versions raayandi — different tone, length limit, "only output" → ChatGPT lo outputs compare

### Day 10 · Fri 25 Dec — Reasoning + ReAct 🧠

**🔁 Warm-up:** Key Points → §8 [L1059–1065](Prompting.md#L1059) · §11 [L1399–1404](Prompting.md#L1399) · §12 [L1496–1500](Prompting.md#L1496) · §13 [L1870–1876](Prompting.md#L1870)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L1933) · **L1933 → L2772** · §14 — anni techniques (Summary Table: [L2683 → L2694](Prompting.md#L2683))
- [ ] [Prompting.md](Prompting.md#L3371) · **L3371 → L3602** · §16 ReAct

📌 §15 ni repu chadavandi — ReAct kuda reasoning family kabatti §14 tho kalipam.

**🎯 Focus**
- CoT, Auto CoT, Reflection, Self-Consistency, ToT, Step-Back, CoH, GoT — prati daniki one line + eppudu vaadali
- Techniques ni combine cheyyadam
- ReAct — Thought → Action → Observation loop; AI agents ki base

**✍️ Practice**
- [ ] 🧪 Test Yourself → §14 [L2735–2772](Prompting.md#L2735) · §16 [L3565–3602](Prompting.md#L3565)
- [ ] Oka math word problem: plain prompt vs CoT vs self-consistency — answers compare cheyyandi

### Day 11 · Sat 26 Dec — Reliability + Chaining basics 🛡️

**🔁 Warm-up:** [§14 Summary Table · L2683 → L2694](Prompting.md#L2683) · [§16 Key Points · L3546 → L3553](Prompting.md#L3546)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L2776) · **L2776 → L3367** · §15 Reliability Engineering
- [ ] [Prompting.md](Prompting.md#L3606) · **L3606 → L3785** · §17 Prompt Debugger
- [ ] [Prompting.md](Prompting.md#L3789) · **L3789 → L4037** · §18 intro → §18.3

**🎯 Focus**
- Guardrails, hallucination, error reduction, output validation, safe AI design flow; case studies
- Prompt Debugger meta prompt — eppudu, ela vaadali
- Prompt chaining — single prompt enduku fail; decomposition (3 rules); linear pipeline; format locking

**✍️ Practice**
- [ ] 🧪 Test Yourself → §15 [L3330–3367](Prompting.md#L3330) · §17 [L3748–3785](Prompting.md#L3748)
- [ ] Mee old bad prompt ni meta prompt tho debug cheyyandi → [§17 The Meta Prompt · L3645 → L3682](Prompting.md#L3645)

### Day 12 · Sun 27 Dec — Advanced Chaining ⛓️

**🔁 Warm-up:** [§15 Key Points · L3296 → L3309](Prompting.md#L3296) · [§17 Key Points · L3729 → L3734](Prompting.md#L3729)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L4039) · **L4039 → L5254** · §18.4 → §18 chivari varaku

**🎯 Focus**
- Resume demo — improve → professional rewrite → interview Qs (controlled, truthful)
- Branching pipelines — classifier, fixed labels, controlled redirection
- Controlled chaining — topic drift, strict output passing, guardrails between steps, JSON between steps, retry code
- Variable injection — `{{ }}` small vs `[ ]` huge, static vs dynamic, `.format()` gotcha, injection safety

**✍️ Practice**
- [ ] 🧪 Test Yourself → §18 [L5217–5254](Prompting.md#L5217)
- [ ] 3-step chain (notes → summary → quiz) `{{ }}` placeholders tho raayandi — paper / Python → reference: [18.7 `fill_template` code · L5080 → L5115](Prompting.md#L5080)

### Day 13 · Mon 28 Dec — Production Prompting 🏭

**🔁 Warm-up:** [§18 Key Points · L5163 → L5181](Prompting.md#L5163) · Revision Notes → 18.5 [L4357–4375](Prompting.md#L4357) · 18.6 [L4843–4863](Prompting.md#L4843) · 18.7 [L5140–5161](Prompting.md#L5140)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L5258) · **L5258 → L7389** · §19 → §24 (19.5 Alpaca: [L5797 → L6061](Prompting.md#L5797) · 19.6 ChatML: [L6063 → L6233](Prompting.md#L6063) · 19.7 INST: [L6235 → L6546](Prompting.md#L6235) · 19.8 All formats: [L6548 → L6678](Prompting.md#L6548))

💡 19.5 Alpaca + 19.6 ChatML + 19.7 INST + 19.8 All formats add ayyaka ivala **chala heavy day** (~2,130 lines) — time saripokapothe §23–24 ni Day 14 ki move cheyyandi.

**🎯 Focus**
- Structured prompts & serialization — system / user / assistant; eg1, eg2 (one-shot); plain vs structured; **instruction hierarchy**
- **Alpaca template** — Instruction / Input / Response; fine-tuning datasets ki; model training template ne vaadali
- **ChatML** — conversation format; multi-turn lo **assistant** messages = memory (model stateless, app full history pampistundi)
- **INST format** — `<s>[INST] ... [/INST]`; `</s>` answer tarvata matrame; `<<SYS>>` system; Llama 3 vere format; real projects: open models, local apps, fine-tuning
- **All formats (19.8)** — same prompt in Plain / ChatML / Alpaca / INST; format = packing, content = quality
- Structured output — JSON, XML tags, delimiters, code lo validate
- Sampling — temperature, top_p, max_tokens
- Prompt injection & jailbreaks; RAG prompting; tool / function calling

**✍️ Practice**
- [ ] 🧪 Test Yourself (6 sets — odd Qs ok) → §19 [L6772–6809](Prompting.md#L6772) · §20 [L6901–6938](Prompting.md#L6901) · §21 [L7003–7040](Prompting.md#L7003) · §22 [L7124–7161](Prompting.md#L7124) · §23 [L7240–7277](Prompting.md#L7240) · §24 [L7352–7389](Prompting.md#L7352)
- [ ] Messages list raayandi: system rules + one-shot assistant example + user question; output JSON lo adagandi

### Day 14 · Tue 29 Dec — Evals, Advanced, Minimalism + AI Agents 🤖

**🔁 Warm-up:** Revision Notes → §19 [L6680–6740](Prompting.md#L6680) · §20 [L6880–6899](Prompting.md#L6880) · §21 [L6983–7001](Prompting.md#L6983) · §22 [L7103–7122](Prompting.md#L7103) · §23 [L7219–7238](Prompting.md#L7219) · §24 [L7331–7350](Prompting.md#L7331)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L7393) · **L7393 → L7661** · §25, §26 (Final Revision table: [L7610 → L7622](Prompting.md#L7610))
- [ ] [Prompting.md](Prompting.md#L7666) · **L7666 → L8025** · §27 Prompt Minimalism (class Session-1) + Token Optimization: [L7800 → L7917](Prompting.md#L7800)
- [ ] [n8n-Automation.md](n8n-automation/n8n-Automation.md#L1) · **L1 → L880** · §1 → §4

**🎯 Focus**
- Evals — test set → score → compare; advanced quick notes (context engineering, least-to-most, PAL, cost & latency…)
- **Prompt minimalism** — short + clean + clear + useful; minimal ≠ incomplete; "ee word teesthe answer maarutunda?" test
- **Token optimization** — cost = input + output tokens; input: history summarize, RAG top-k, caching; output: length rule, only output, `max_tokens`
- AI agent ante enti; chatbot vs automation vs agent; agents ki limits
- Agent 4 abilities + 5-step flow; AI agent vs AI agency (team of agents)
- Architecture: **Input → Model → Tools → Action**

**✍️ Practice**
- [ ] 🧪 Test Yourself — Prompting → §25 [L7472–7509](Prompting.md#L7472) · §26 [L7624–7661](Prompting.md#L7624) · §27 [L7988–8025](Prompting.md#L7988)
- [ ] Mee paata long prompt okati teesukoni §27.5 minimizer meta prompt tho short cheyyandi → [§27.5 · L7769 → L7790](Prompting.md#L7769)
- [ ] Okka prompt ki before / after tokens count cheyyandi (tiktoken leda `response.usage`) → [§27.7 code](Prompting.md#L7800)
- [ ] 🧪 Test Yourself — n8n → §1 [L179–216](n8n-automation/n8n-Automation.md#L179) · §2 [L410–447](n8n-automation/n8n-Automation.md#L410) · §3 [L613–650](n8n-automation/n8n-Automation.md#L613) · §4 [L834–871](n8n-automation/n8n-Automation.md#L834)
- [ ] Small business inbox ki agent sketch cheyyandi: Input → Model → Tools → Action → [n8n §1.1 · L20 → L52](n8n-automation/n8n-Automation.md#L20)

### Day 15 · Wed 30 Dec — Memory, Mindset, Automation Flow, Dashboard + FINAL REVIEW 🏁

**🔁 Warm-up:** n8n Revision Notes → §1 [L160–177](n8n-automation/n8n-Automation.md#L160) · §2 [L390–408](n8n-automation/n8n-Automation.md#L390) · §3 [L595–611](n8n-automation/n8n-Automation.md#L595) · §4 [L815–832](n8n-automation/n8n-Automation.md#L815)

**📖 Read**
- [ ] [n8n-Automation.md](n8n-automation/n8n-Automation.md#L884) · **L884 → L1432** · §5 Memory, §6 Builder Mindset
- [ ] [n8n-Automation.md](n8n-automation/n8n-Automation.md#L1436) · **L1436 → L2042** · §7 Automation Flow — coding vs platform, n8n name, beginner mistakes, interview Qs ([7.5 · L1601 → L1654](n8n-automation/n8n-Automation.md#L1601)), **node types** ([7.6 · L1656 → L1838](n8n-automation/n8n-Automation.md#L1656)), **cloud vs self-hosted** ([7.7 · L1840 → L1960](n8n-automation/n8n-Automation.md#L1840))
- [ ] [n8n-Automation.md](n8n-automation/n8n-Automation.md#L2046) · **L2046 → L2529** · §8 Dashboard Mastery — workflow canvas, nodes, **node configuration panel** ([8.3 · L2158 → L2204](n8n-automation/n8n-Automation.md#L2158)), **execution logs / debugging** ([8.4 · L2206 → L2243](n8n-automation/n8n-Automation.md#L2206)), manual vs production, hands-on build, **class interview Qs** — multiple agents / LLMs, 1 canvas = 1 workflow, connecting workflows ([8.9 · L2316 → L2453](n8n-automation/n8n-Automation.md#L2316))

**🎯 Focus**
- Memory — LLM stateless; short-term vs long-term; n8n memory (Session ID, context window length)
- Builder mindset — observe → repetitive → tools → workflow; common mistakes
- Automation flow — coding vs platform automation; n8n = nodemation; **trigger vs action**; 4 beginner mistakes; **6 node families** (Trigger, App, HTTP, Data/Logic, Code, AI) + items / expressions; **cloud vs self-hosted** (Docker, privacy, maintenance)
- Dashboard — canvas (drawing board, JSON behind) · nodes = steps (trigger / action / logic) · config panel (INPUT · Parameters + Settings · OUTPUT, fixed vs expression, credentials) · **Executions** for debugging · manual test vs active / production · agents tarvata actions, multiple agents / LLMs, **Execute Workflow** node (sub-workflows)

**✍️ Practice**
- [ ] 🧪 Test Yourself — n8n → §5 [L1062–1099](n8n-automation/n8n-Automation.md#L1062) · §6 [L1386–1423](n8n-automation/n8n-Automation.md#L1386) · §7 [L2005–2042](n8n-automation/n8n-Automation.md#L2005) · §8 [L2492–2529](n8n-automation/n8n-Automation.md#L2492)

**🏁 Final Review (~1.5 hrs)**
- [ ] **Weak Topics Tracker** lo unna prati topic malli chadavandi (30 min)
- [ ] One-page summaries (20 min):
  - [08 Summary · L1 → L88](Transformer-Next-Token-Prediction/08-Summary.md#L1)
  - [LR §5 · L230 → L237](Linear-Regression-sklearn.md#L230)
  - [Prompting §7 One-line Summary · L931 → L941](Prompting.md#L931)
  - [Prompting §14 Summary Table · L2683 → L2694](Prompting.md#L2683)
  - [Prompting Final Revision table (19–27) · L7610 → L7622](Prompting.md#L7610)
- [ ] **Mock interview (40 min):** prati Test Yourself nunchi **2 even-numbered Qs** — English lo aloud, okkokati 1 minute. Model answers ga ivi chudandi:
  - [§7.2 Interview Q&A · L617 → L623](Prompting.md#L617) · [§13 Interview Q&A · L1860 → L1868](Prompting.md#L1860)
  - [18.5 · L4337 → L4355](Prompting.md#L4337) · [18.6 · L4822 → L4841](Prompting.md#L4822) · [18.7 · L5120 → L5138](Prompting.md#L5120)
  - [19.2 "Interview lo ela cheppali" · L5648 → L5650](Prompting.md#L5648) · [19.4 · L5794 → L5795](Prompting.md#L5794) · [19.5 Alpaca · L6046 → L6061](Prompting.md#L6046) · [19.6 ChatML · L6218 → L6233](Prompting.md#L6218) · [19.7 INST · L6528 → L6546](Prompting.md#L6528) · [19.8 · L6669 → L6678](Prompting.md#L6669)

---

## Weak Topics Tracker 📌

Miss ayina Qs ikkada raayandi — warm-ups lo, Day 7 lo, Day 15 lo malli chudandi.

| Day | File : Lines | Q no. / Topic | Re-revised? |
|---|---|---|---|
| | | | ☐ |
| | | | ☐ |
| | | | ☐ |
| | | | ☐ |
| | | | ☐ |

---

## Tips 💡

- **Chadavadam kanna gurtu chesukovadam important** — chadivi, notes close chesi, gurtu chesukoni cheppandi. Test Yourself answers chudakunda try cheyyandi.
- **Aloud, Tenglish lo explain** — friend ki cheptunnatlu. Ekkada aagipotaro, akkade weak.
- **Interview ki:** prati section ki **1-line definition + 1 example** ready ga pettukondi.
- **Kotha class topics** vaste — aa roju plan lo extra ga add cheyyandi, leda Day 15 review lo kalapandi.
