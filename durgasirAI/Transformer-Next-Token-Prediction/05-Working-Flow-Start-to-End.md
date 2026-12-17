## 5. Working Flow — complete run, start to end

### 🧭 3D Diagram — Working flow oka chupu lo

![Working Flow — Type chesina nunchi Screen varaku — Section 5 — oka complete run start to end; prathi loop lo vachedi okka token matrame.](../images/3d-transformer-05-working-flow.png)

**Gurtupettukovalsinavi:**
- Full trace: **type → tokenize → embed → position → blocks → scores → softmax → select → print → append → repeat**.
- Prathi loop lo **okka token** — full word kaadu.
- Stop: **`<END>`** leda **max token limit**.

---

User "Hi" ani type chesaru anukondi. Em jarugutundo full trace:

```text
[1] User types: "Hi"
         |
[2] Tokenizer: ["Hi"] -> [1234]
         |
[3] Embedding: [1234] -> [0.2, -1.1, 0.8, ... 4096 numbers]
         |
[4] Positional encoding add: "idi position 0 lo undi"
         |
[5] Transformer blocks (96 saarlu loop):
       - self-attention: ee token ki context enti?
       - feed forward: aa context ni process chey
         |
[6] Output layer: 50,000 tokens ki scores
         |
[7] Softmax: scores -> probabilities
         |
[8] Select: "How" (0.45 probability)
         |
[9] Screen meeda "How" print chey  <-- user ki ikkada kanipistundi
         |
[10] "How" ni input chivara add chey -> ["Hi", "How"]
         |
         +-----> malli [3] nundi start

... idi repeat avutundi varaku:
     - <END> token vachina, LEDA
     - max token limit reach ayina
```

**Ee loop valle** ChatGPT lo answer okesaari raakunda, **token by token** type ayinattu
kanipistundi. Adi animation kaadu — nijam ga **aa speed lo ne** generate avutundi.
Gurthunchukondi: prathi loop lo vachedi **oka token**, oka full word kaadu.


### 📝 Revision Notes — Section 5

**⭐ Important Points**
- Full trace: **type → tokenize → embed → position → transformer blocks → output scores → softmax → select → print → append → repeat**.
- Prati loop lo vachedi **okka token** — full word kaadu.
- Stop: **`<END>` token** leda **max token limit**.
- ChatGPT typing effect animation kaadu — **real generation speed**.

**💡 Tips**
- Interview lo ee 10 steps order lo cheppagaligite transformer basics strong ani telustundi.
- Output layer vocabulary size antha scores istundi (e.g., 50,000).

**❌ Common Confusions**
- "Embedding okkasari matrame" — kaadu, new token ki kuda embedding + position.
- "Answer full ga ready ayyi taruvata stream chestaru" — kaadu, generate avtune stream.

### 🧪 Test Yourself — Section 5 (15 Interview Questions)

1. List the steps from typing "Hi" to seeing the first output token.
2. What does the tokenizer produce for "Hi"?
3. What is the embedding step?
4. Why is positional encoding added?
5. What happens inside the transformer blocks?
6. What does the output layer produce?
7. What does softmax do here?
8. How is the next token selected?
9. What happens after a token is printed?
10. When does the loop stop?
11. Why does ChatGPT show the answer token by token?
12. Is the typing effect an animation?
13. What is generated in each loop — a word or a token?
14. How many scores does the output layer give?
15. What is the role of "96 times loop" in the transformer blocks?

<details>
<summary>✅ Answers (first try yourself, then open)</summary>

1. Tokenize → embed → position → transformer blocks → output scores → softmax → select → print.
2. Token IDs list (e.g., [1234]).
3. Token ID ni meaning vector (thousands of numbers) ga marchadam.
4. Token position (order) model ki teliyadaniki.
5. Self-attention (context) + feed forward (process), chala layers.
6. Vocabulary lo prati token ki score.
7. Scores → probabilities.
8. Highest probability (leda sampling tho) token pick.
9. Input chivara add chesi malli embedding step nundi loop.
10. <END> token leda max token limit.
11. Prati loop lo okka token generate ayyi ventane chupistaru.
12. Kaadu — real generation speed.
13. Token.
14. Vocabulary size antha (e.g., ~50,000).
15. Chala transformer layers stack — prati layer context deep ga refine.

</details>

---

[← Index](README.md)
