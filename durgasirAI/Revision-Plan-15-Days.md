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
| 1 | Wed 16 Dec | Linear Regression · Transformer README · Tokens §1.1–1.8 | LR 1–231 · T/README 1–82 · T/01 1–755 | ~1,070 lines · 2.5 h |
| 2 | Thu 17 Dec | Tokens §1.9 — token types, Token ID vs Embedding, semantic search | T/01 757–1968 | ~1,210 · 3 h |
| 3 | Fri 18 Dec | Transformer job · Whiteboard example · Attention, QKV, Softmax | T/02 1–415 · T/03 1–109 · T/04 1–433 | ~960 · 2.5 h |
| 4 | Sat 19 Dec | GPT pipeline, GPU/TPU, Encoder side | T/04 435–1527 | ~1,090 · 2.5–3 h |
| 5 | Sun 20 Dec | Decoder side + GPT connection | T/04 1529–2650 | ~1,120 · 2.5–3 h |
| 6 | Mon 21 Dec | Working flow · Code loop · Gotchas §7.1–7.9 | T/05 1–97 · T/06 1–122 · T/07 1–783 | ~1,000 · 2.5 h |
| 7 | Tue 22 Dec | Fine-tuning, RAG architecture · Summary · **Transformer recap** ✅ | T/07 785–1434 · T/08 1–77 | ~730 + recap · 2.5 h |
| 8 | Wed 23 Dec | Prompting §1–7 — basics, RTC CO, zero/one/few-shot | P 1–911 | ~910 · 2–2.5 h |
| 9 | Thu 24 Dec | §8–13 — tone, length, controls, reusable, role/persona/tone | P 915–1786 | ~870 · 2–2.5 h |
| 10 | Fri 25 Dec | §14 Reasoning prompts · §16 ReAct | P 1790–2618 · P 3206–3426 | ~1,050 · 2.5–3 h |
| 11 | Sat 26 Dec | §15 Reliability · §17 Prompt Debugger · §18 chaining basics (18.1–18.3) | P 2622–3202 · P 3430–3598 · P 3602–3832 | ~980 · 2.5 h |
| 12 | Sun 27 Dec | §18.4–18.7 — resume demo, branching, controlled chaining, variable injection | P 3834–5049 | ~1,220 · 3 h |
| 13 | Mon 28 Dec | §19–24 — roles & serialization, structured output, sampling, injection, RAG prompting, tool calling | P 5053–6186 | ~1,130 · 2.5–3 h |
| 14 | Tue 29 Dec | §25–26 ✅ · n8n §1–4 — agents, agent vs agency, architecture | P 6190–6435 · N 1–836 | ~1,080 · 2.5–3 h |
| 15 | Wed 30 Dec | n8n §5–6 — memory, builder mindset ✅ · **Final review + mock interview** | N 840–1366 | ~530 + review · 3 h |

**Total:** ~15,000 lines · ~38–40 hours (≈ 2.5 hrs/day).

---

## Day-by-day ✅

### Day 1 · Wed 16 Dec — Foundations 🌱

**📖 Read**
- [ ] [Linear-Regression-sklearn.md](Linear-Regression-sklearn.md#L1) · **L1 → L231** · full
- [ ] [Transformer README.md](Transformer-Next-Token-Prediction/README.md#L1) · **L1 → L82** · big picture + architecture diagram
- [ ] [01-Tokens-Tokenization-and-Embeddings.md](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L1) · **L1 → L755** · §1.1 → §1.8

**🎯 Focus — ivi clear ga cheppagalagali:**
- `model.fit(hours, marks)` lopala em jarugutundi; Linear Regression → Transformer connection
- Token vs word; model maarithe (gpt-4o vs gpt-3.5-turbo) token count enduku maarutundi
- tiktoken em chestundi — **embeddings create cheyyadu**
- Encode → Transformer → Decode — full process

**✍️ Practice**
- [ ] LR class code — hours maarchi marks predict cheyyandi → [LR §3 · L125 → L200](Linear-Regression-sklearn.md#L125)
- [ ] tiktoken tho mee peru / oka sentence encode → decode → [01 §1.5 · L289 → L389](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L289) · [01 §1.8 · L631 → L755](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L631)

### Day 2 · Thu 17 Dec — Tokens & Embeddings deep 🔤

**🔁 Warm-up:** [LR §5 Gurthu Pettukovalsina Points · L219 → L226](Linear-Regression-sklearn.md#L219)

**📖 Read**
- [ ] [01-Tokens-Tokenization-and-Embeddings.md](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L757) · **L757 → L1968** · §1.9 full class notes + Revision Notes

**🎯 Focus**
- Tokenization enduku; token types — word / character / subword; word-based ni LLMs enduku vaadavu
- Spelling mistake word → subword / character ga split
- Tokenizer, vocabulary, **Token ID vs Embedding** (Apple / Orange / Car / Bike features example)
- Semantic search; internal vs external embeddings; tokenizer case-sensitive aa?

**✍️ Practice**
- [ ] 🧪 Test Yourself — Section 1 → [01 · L1927 → L1964](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L1927)
- [ ] Tiktokenizer lo oka spelling mistake word type chesi split chudandi

### Day 3 · Fri 18 Dec — Transformer job + Attention 🎯

**🔁 Warm-up:** [01 Revision Notes · L1905 → L1925](Transformer-Next-Token-Prediction/01-Tokens-Tokenization-and-Embeddings.md#L1905) + Day 2 weak Qs

**📖 Read**
- [ ] [02-What-Transformer-Does-and-Why.md](Transformer-Next-Token-Prediction/02-What-Transformer-Does-and-Why.md#L1) · **L1 → L415** · full
- [ ] [03-Whiteboard-Example-Line-by-Line.md](Transformer-Next-Token-Prediction/03-Whiteboard-Example-Line-by-Line.md#L1) · **L1 → L109** · full
- [ ] [04-Inside-Transformer-Attention-Softmax-GPU.md](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L1) · **L1 → L433** · §4 intro → §4.2

**🎯 Focus**
- Transformer oke oka pani — **next token prediction**
- RNN / LSTM problems → Transformer enduku vachindi
- Self-attention; **Query / Key / Value** + formula; attention vs self vs multi-head
- Softmax — scores ni probabilities ga maarchadam

**✍️ Practice**
- [ ] 🧪 Test Yourself — Section 2 → [02 · L374 → L411](Transformer-Next-Token-Prediction/02-What-Transformer-Does-and-Why.md#L374) · Section 3 → [03 · L68 → L105](Transformer-Next-Token-Prediction/03-Whiteboard-Example-Line-by-Line.md#L68)
- [ ] Attention formula ni memory nunchi raasi, prati part explain cheyyandi → check: [04 §4.1.1 · L72 → L275](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L72)
- [ ] Calculator tho softmax([2, 1, 0]) chesi ~[0.67, 0.24, 0.09] vastunda check cheyyandi

### Day 4 · Sat 19 Dec — GPT pipeline + Encoder 🏗️

**🔁 Warm-up:** [02 Revision Notes · L356 → L372](Transformer-Next-Token-Prediction/02-What-Transformer-Does-and-Why.md#L356) · [03 Revision Notes · L53 → L66](Transformer-Next-Token-Prediction/03-Whiteboard-Example-Line-by-Line.md#L53)

**📖 Read**
- [ ] [04-Inside-Transformer-Attention-Softmax-GPU.md](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L435) · **L435 → L1527** · §4.3 → §4.6 lo **Feed Forward** varaku (encoder side)

**🎯 Focus**
- GPT internal full pipeline (lopala nundi)
- Attention — input tokens ki aa, output tokens ki aa, rendintiki aa?
- GPU / TPU — ee maths ekkada run avutundi, enduku GPU
- Encoder: positional encoding, multi-head attention, add & norm, feed forward

**✍️ Practice**
- [ ] Encoder block ni memory nunchi draw cheyyandi: embedding + positional encoding → multi-head attention → add & norm → feed forward → add & norm

*(Section 4 Test Yourself repu — file chivara undi.)*

### Day 5 · Sun 20 Dec — Decoder + GPT 🔁

**🔁 Warm-up:** 04 "Gurthu pettukovalsina points" → [L575 → L583](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L575) · [L862 → L869](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L862)

**📖 Read**
- [ ] [04-Inside-Transformer-Attention-Softmax-GPU.md](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L1529) · **L1529 → L2650** · "Right side — Decoder" → file chivari varaku (Revision Notes kuda)

**🎯 Focus**
- Encoder anni input tokens okkasari chustundi vs Decoder okko token
- Decoder red loop — okko token generate chesi malli input lo pettadam
- Prathi block ni oka line lo cheppagalagali
- Ee diagram ki GPT ki sambandham → [04 · L2555 → L2573](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L2555)

**✍️ Practice**
- [ ] 🧪 Test Yourself — Section 4 → [04 · L2609 → L2646](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L2609)
- [ ] Full Transformer diagram (encoder + decoder) blank paper meeda draw chesi 5 min lo explain cheyyandi

### Day 6 · Mon 21 Dec — Flow + Gotchas part 1 ⚠️

**🔁 Warm-up:** [04 Revision Notes · L2586 → L2607](Transformer-Next-Token-Prediction/04-Inside-Transformer-Attention-Softmax-GPU.md#L2586)

**📖 Read**
- [ ] [05-Working-Flow-Start-to-End.md](Transformer-Next-Token-Prediction/05-Working-Flow-Start-to-End.md#L1) · **L1 → L97** · full
- [ ] [06-Code-Example-Next-Token-Loop.md](Transformer-Next-Token-Prediction/06-Code-Example-Next-Token-Loop.md#L1) · **L1 → L122** · full
- [ ] [07-Gotchas-Context-Hallucination-RAG-FineTuning.md](Transformer-Next-Token-Prediction/07-Gotchas-Context-Hallucination-RAG-FineTuning.md#L1) · **L1 → L783** · §7.1 → §7.9

**🎯 Focus**
- Start-to-end flow: text → tokens → embeddings → transformer → next token → loop
- Model ki memory ledu; context window limit
- Hallucination enduku; temperature — same prompt, different answers
- GPT memory 2 types; GPT strengths & limitations; web search + tokens

**✍️ Practice**
- [ ] 🧪 Test Yourself — Section 5 → [05 · L56 → L93](Transformer-Next-Token-Prediction/05-Working-Flow-Start-to-End.md#L56) · Section 6 → [06 · L81 → L118](Transformer-Next-Token-Prediction/06-Code-Example-Next-Token-Loop.md#L81)
- [ ] 06 lo next-token loop code ni line-by-line trace cheyyandi

### Day 7 · Tue 22 Dec — Gotchas part 2 + Transformer recap ✅

**🔁 Warm-up:** [05 Revision Notes · L40 → L54](Transformer-Next-Token-Prediction/05-Working-Flow-Start-to-End.md#L40) · [06 Revision Notes · L63 → L79](Transformer-Next-Token-Prediction/06-Code-Example-Next-Token-Loop.md#L63)

**📖 Read**
- [ ] [07-Gotchas-Context-Hallucination-RAG-FineTuning.md](Transformer-Next-Token-Prediction/07-Gotchas-Context-Hallucination-RAG-FineTuning.md#L785) · **L785 → L1434** · §7.10 Fine-tuning → file chivari varaku
- [ ] [08-Summary.md](Transformer-Next-Token-Prediction/08-Summary.md#L1) · **L1 → L77** · full

**🎯 Focus**
- Fine-tuning — enti, enduku, eppudu
- RAG full architecture → [07 §7.11 · L1062 → L1365](Transformer-Next-Token-Prediction/07-Gotchas-Context-Hallucination-RAG-FineTuning.md#L1062)
- Fine-tuning vs RAG — eppudu edi

**✍️ Recap — Transformer block (45 min)**
- [ ] 🧪 Test Yourself — Section 7 → [07 · L1393 → L1430](Transformer-Next-Token-Prediction/07-Gotchas-Context-Hallucination-RAG-FineTuning.md#L1393) · Section 8 → [08 · L36 → L73](Transformer-Next-Token-Prediction/08-Summary.md#L36)
- [ ] Weak Topics Tracker lo unna Transformer Qs malli try cheyyandi
- [ ] 2 min aloud: *"ChatGPT ki 'Hi' isthe lopala em jarugutundi?"* — tokens → embeddings → attention → next token loop

💡 Ivala light day — mundu days lo emaina miss aithe ivala catch-up cheyyandi.

### Day 8 · Wed 23 Dec — Prompting basics ✍️

**🔁 Warm-up:** [08 Revision Notes · L20 → L34](Transformer-Next-Token-Prediction/08-Summary.md#L20)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L1) · **L1 → L911** · §1 → §7

**🎯 Focus**
- Prompt ante enti; clear prompt → good output; bad vs good; clarity rules
- **RTC CO** — Role, Task, Context, Constraints, Output format
- Zero-shot vs one-shot vs few-shot; few-shot vs fine-tuning

**✍️ Practice**
- [ ] 🧪 Test Yourself (7 sets — time takkuva aithe odd Qs) → §1 [L20–57](Prompting.md#L20) · §2 [L76–113](Prompting.md#L76) · §3 [L135–172](Prompting.md#L135) · §4 [L187–224](Prompting.md#L187) · §5 [L254–291](Prompting.md#L254) · §6 [L363–400](Prompting.md#L363) · §7 [L874–911](Prompting.md#L874)
- [ ] Oka real task ki RTC CO prompt raasi, daanni one-shot → few-shot ga maarchandi

### Day 9 · Thu 24 Dec — Controls & Persona 🎭

**🔁 Warm-up:** [§7 One-line Summary · L854 → L864](Prompting.md#L854) · [§7 Key Points · L866 → L872](Prompting.md#L866)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L915) · **L915 → L1786** · §8 → §13

**🎯 Focus**
- 4 common tones; length control; "only output this" control
- Reusable prompt (template); chinna words → pedda output change (power words)
- Role vs Persona vs Tone — 3 layers; domain personas

**✍️ Practice**
- [ ] 🧪 Test Yourself → §8 [L979–1016](Prompting.md#L979) · §9 [L1070–1107](Prompting.md#L1070) · §10 [L1172–1209](Prompting.md#L1172) · §11 [L1285–1322](Prompting.md#L1285) · §12 [L1377–1414](Prompting.md#L1377) · §13 [L1749–1786](Prompting.md#L1749)
- [ ] Oka prompt ki 3 versions raayandi — different tone, length limit, "only output" → ChatGPT lo outputs compare

### Day 10 · Fri 25 Dec — Reasoning + ReAct 🧠

**🔁 Warm-up:** Key Points → §8 [L971–977](Prompting.md#L971) · §11 [L1278–1283](Prompting.md#L1278) · §12 [L1364–1368](Prompting.md#L1364) · §13 [L1727–1733](Prompting.md#L1727)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L1790) · **L1790 → L2618** · §14 — anni techniques (Summary Table: [L2529 → L2540](Prompting.md#L2529))
- [ ] [Prompting.md](Prompting.md#L3206) · **L3206 → L3426** · §16 ReAct

📌 §15 ni repu chadavandi — ReAct kuda reasoning family kabatti §14 tho kalipam.

**🎯 Focus**
- CoT, Auto CoT, Reflection, Self-Consistency, ToT, Step-Back, CoH, GoT — prati daniki one line + eppudu vaadali
- Techniques ni combine cheyyadam
- ReAct — Thought → Action → Observation loop; AI agents ki base

**✍️ Practice**
- [ ] 🧪 Test Yourself → §14 [L2581–2618](Prompting.md#L2581) · §16 [L3389–3426](Prompting.md#L3389)
- [ ] Oka math word problem: plain prompt vs CoT vs self-consistency — answers compare cheyyandi

### Day 11 · Sat 26 Dec — Reliability + Chaining basics 🛡️

**🔁 Warm-up:** [§14 Summary Table · L2529 → L2540](Prompting.md#L2529) · [§16 Key Points · L3370 → L3377](Prompting.md#L3370)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L2622) · **L2622 → L3202** · §15 Reliability Engineering
- [ ] [Prompting.md](Prompting.md#L3430) · **L3430 → L3598** · §17 Prompt Debugger
- [ ] [Prompting.md](Prompting.md#L3602) · **L3602 → L3832** · §18 intro → §18.3

**🎯 Focus**
- Guardrails, hallucination, error reduction, output validation, safe AI design flow; case studies
- Prompt Debugger meta prompt — eppudu, ela vaadali
- Prompt chaining — single prompt enduku fail; decomposition (3 rules); linear pipeline; format locking

**✍️ Practice**
- [ ] 🧪 Test Yourself → §15 [L3165–3202](Prompting.md#L3165) · §17 [L3561–3598](Prompting.md#L3561)
- [ ] Mee old bad prompt ni meta prompt tho debug cheyyandi → [§17 The Meta Prompt · L3458 → L3495](Prompting.md#L3458)

### Day 12 · Sun 27 Dec — Advanced Chaining ⛓️

**🔁 Warm-up:** [§15 Key Points · L3131 → L3144](Prompting.md#L3131) · [§17 Key Points · L3542 → L3547](Prompting.md#L3542)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L3834) · **L3834 → L5049** · §18.4 → §18 chivari varaku

**🎯 Focus**
- Resume demo — improve → professional rewrite → interview Qs (controlled, truthful)
- Branching pipelines — classifier, fixed labels, controlled redirection
- Controlled chaining — topic drift, strict output passing, guardrails between steps, JSON between steps, retry code
- Variable injection — `{{ }}` small vs `[ ]` huge, static vs dynamic, `.format()` gotcha, injection safety

**✍️ Practice**
- [ ] 🧪 Test Yourself → §18 [L5012–5049](Prompting.md#L5012)
- [ ] 3-step chain (notes → summary → quiz) `{{ }}` placeholders tho raayandi — paper / Python → reference: [18.7 `fill_template` code · L4875 → L4910](Prompting.md#L4875)

### Day 13 · Mon 28 Dec — Production Prompting 🏭

**🔁 Warm-up:** [§18 Key Points · L4958 → L4976](Prompting.md#L4958) · Revision Notes → 18.5 [L4152–4170](Prompting.md#L4152) · 18.6 [L4638–4658](Prompting.md#L4638) · 18.7 [L4935–4956](Prompting.md#L4935)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L5053) · **L5053 → L6186** · §19 → §24

**🎯 Focus**
- Structured prompts & serialization — system / user / assistant; eg1, eg2 (one-shot); plain vs structured; **instruction hierarchy**
- Structured output — JSON, XML tags, delimiters, code lo validate
- Sampling — temperature, top_p, max_tokens
- Prompt injection & jailbreaks; RAG prompting; tool / function calling

**✍️ Practice**
- [ ] 🧪 Test Yourself (6 sets — odd Qs ok) → §19 [L5624–5661](Prompting.md#L5624) · §20 [L5742–5779](Prompting.md#L5742) · §21 [L5833–5870](Prompting.md#L5833) · §22 [L5943–5980](Prompting.md#L5943) · §23 [L6048–6085](Prompting.md#L6048) · §24 [L6149–6186](Prompting.md#L6149)
- [ ] Messages list raayandi: system rules + one-shot assistant example + user question; output JSON lo adagandi

### Day 14 · Tue 29 Dec — Evals, Advanced + AI Agents 🤖

**🔁 Warm-up:** Revision Notes → §19 [L5573–5606](Prompting.md#L5573) · §20 [L5721–5740](Prompting.md#L5721) · §21 [L5813–5831](Prompting.md#L5813) · §22 [L5922–5941](Prompting.md#L5922) · §23 [L6027–6046](Prompting.md#L6027) · §24 [L6128–6147](Prompting.md#L6128)

**📖 Read**
- [ ] [Prompting.md](Prompting.md#L6190) · **L6190 → L6435** · §25, §26 (Final Revision table: [L6385 → L6396](Prompting.md#L6385))
- [ ] [n8n-Automation.md](n8n-automation/n8n-Automation.md#L1) · **L1 → L836** · §1 → §4

**🎯 Focus**
- Evals — test set → score → compare; advanced quick notes (context engineering, least-to-most, PAL, cost & latency…)
- AI agent ante enti; chatbot vs automation vs agent; agents ki limits
- Agent 4 abilities + 5-step flow; AI agent vs AI agency (team of agents)
- Architecture: **Input → Model → Tools → Action**

**✍️ Practice**
- [ ] 🧪 Test Yourself — Prompting → §25 [L6258–6295](Prompting.md#L6258) · §26 [L6398–6435](Prompting.md#L6398)
- [ ] 🧪 Test Yourself — n8n → §1 [L168–205](n8n-automation/n8n-Automation.md#L168) · §2 [L388–425](n8n-automation/n8n-Automation.md#L388) · §3 [L580–617](n8n-automation/n8n-Automation.md#L580) · §4 [L790–827](n8n-automation/n8n-Automation.md#L790)
- [ ] Small business inbox ki agent sketch cheyyandi: Input → Model → Tools → Action → [n8n §1.1 · L9 → L41](n8n-automation/n8n-Automation.md#L9)

### Day 15 · Wed 30 Dec — Memory, Mindset + FINAL REVIEW 🏁

**🔁 Warm-up:** n8n Revision Notes → §1 [L149–166](n8n-automation/n8n-Automation.md#L149) · §2 [L368–386](n8n-automation/n8n-Automation.md#L368) · §3 [L562–578](n8n-automation/n8n-Automation.md#L562) · §4 [L771–788](n8n-automation/n8n-Automation.md#L771)

**📖 Read**
- [ ] [n8n-Automation.md](n8n-automation/n8n-Automation.md#L840) · **L840 → L1366** · §5 Memory, §6 Builder Mindset

**🎯 Focus**
- Memory — LLM stateless; short-term vs long-term; n8n memory (Session ID, context window length)
- Builder mindset — observe → repetitive → tools → workflow; common mistakes

**✍️ Practice**
- [ ] 🧪 Test Yourself — n8n → §5 [L1007–1044](n8n-automation/n8n-Automation.md#L1007) · §6 [L1320–1357](n8n-automation/n8n-Automation.md#L1320)

**🏁 Final Review (~1.5 hrs)**
- [ ] **Weak Topics Tracker** lo unna prati topic malli chadavandi (30 min)
- [ ] One-page summaries (20 min):
  - [08 Summary · L1 → L77](Transformer-Next-Token-Prediction/08-Summary.md#L1)
  - [LR §5 · L219 → L226](Linear-Regression-sklearn.md#L219)
  - [Prompting §7 One-line Summary · L854 → L864](Prompting.md#L854)
  - [Prompting §14 Summary Table · L2529 → L2540](Prompting.md#L2529)
  - [Prompting Final Revision table (19–26) · L6385 → L6396](Prompting.md#L6385)
- [ ] **Mock interview (40 min):** prati Test Yourself nunchi **2 even-numbered Qs** — English lo aloud, okkokati 1 minute. Model answers ga ivi chudandi:
  - [§7.2 Interview Q&A · L540 → L546](Prompting.md#L540) · [§13 Interview Q&A · L1717 → L1725](Prompting.md#L1717)
  - [18.5 · L4132 → L4150](Prompting.md#L4132) · [18.6 · L4617 → L4636](Prompting.md#L4617) · [18.7 · L4915 → L4933](Prompting.md#L4915)
  - [19.2 "Interview lo ela cheppali" · L5424 → L5426](Prompting.md#L5424) · [19.4 · L5570 → L5571](Prompting.md#L5570)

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
