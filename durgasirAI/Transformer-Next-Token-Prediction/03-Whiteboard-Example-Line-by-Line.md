## 3. Board meeda unna example — line by line

### 🧭 3D Diagram — Board example (autoregressive loop) oka chupu lo

![Board Example — Autoregressive Loop — Section 3 — prathi run lo input lo okka token extra mundu run output; <END> vaste aagutundi.](../images/3d-transformer-03-autoregressive-loop.png)

**Gurtupettukovalsinavi:**
- Prathi row = **separate run**; input lo **okka token extra** = mundu run output.
- Idi **autoregressive loop** — model tana output ni malli tane input ga teeskuntundi.
- `<END>` special token vaste loop **aagutundi**.

---

Durga Sir board meeda ichina example idi. Prathi row oka **separate run**.
Prathi saari input peruguthundi, output oka kotha **token**.

(Ee example lo prathi word oke token ayindi — andhuke table neat ga undi.
Section 1.1 lo chusinattu, eppudu ala undadu.)

| Run | Input tokens (model ki icchedi) | Predict next token (model ichedi) |
|---|---|---|
| 1 | `Hi` | `How` |
| 2 | `Hi How` | `can` |
| 3 | `Hi How can` | `I` |
| 4 | `Hi How can I` | `Help` |
| 5 | `Hi How can I Help` | `you` |
| 6 | `Hi How can I Help you` | `?` |
| 7 | `Hi How can I Help you ?` | `<END>` |

Chusara? Prathi line lo:
- Input lo **okka token extra** vachindi
- Aa extra token ante — **ventane mundu run lo model ichina output**

Idine **autoregressive loop** antaru. *Auto* ante tanaki tane, *regressive* ante
tanu ichina output ni malli tane input ga theeskovadam.

```text
Run 1:  [Hi] -------------------> How
                                   |
                                   v  (output ni input ki add chey)
Run 2:  [Hi How] ----------------> can
                                   |
                                   v
Run 3:  [Hi How can] ------------> I
                                   |
                                   v
Run 4:  [Hi How can I] ----------> Help
                                   |
                                   v
Run 5:  [Hi How can I Help] -----> you
                                   |
                                   v
Run 6:  [... you] ---------------> ?
                                   |
                                   v
Run 7:  [... you ?] -------------> <END>   <-- ikkada aagipotundi
```

**Chala important:** Board meeda kudi vaipu chivarlo `you`, `To`, `<end>` ani
raasi unnaru chinnaga. Aa `<END>` oka **special token**. Adi vachinappudu loop
aagipotundi. Lekapothe model endless ga rastune untundi.


### 📝 Revision Notes — Section 3

**⭐ Important Points**
- Prati row = **separate run**; input lo **okka token extra** (previous output).
- Idi **autoregressive loop** — auto (tanaki tane) + regressive (own output ni input ga).
- **`<END>`** special token vaste loop aagutundi.

**💡 Tips**
- Interview lo whiteboard table (Hi → How → can → I ...) draw chesi explain cheyyandi — clear impression.
- Real models lo prati word okka token kaadu — table simple ga undadaniki word = token teesukunnaru.

**❌ Common Confusions**
- "Model full sentence okesari rastundi" — kaadu, okko run lo okka token.
- "Previous outputs gurtu pettukuntundi" — kaadu, prati run lo full input malli istaru.

### 🧪 Test Yourself — Section 3 (15 Interview Questions)

1. What does each row in the whiteboard example represent?
2. What changes in the input from one run to the next?
3. Where does the extra token in each run come from?
4. What is an autoregressive loop?
5. Explain "auto" and "regressive" separately.
6. What is the <END> token?
7. What happens if <END> never comes?
8. In the example, how many runs are needed to generate "How can I Help you ?"
9. Why is each word shown as one token in this example?
10. Is the model re-reading the whole input on every run?
11. Does the model generate the full sentence at once?
12. What is the input for run 4 and its output?
13. How is this example related to ChatGPT typing word by word?
14. Besides <END>, what else can stop generation?
15. Draw/describe the loop in 3 steps.

<details>
<summary>✅ Answers (first try yourself, then open)</summary>

1. Okka separate model run — oka next token prediction.
2. Okka token extra add avtundi.
3. Previous run lo model ichina output.
4. Own output ni malli input ki add chesi next token predict chese loop.
5. Auto = tanaki tane; Regressive = tanu ichina output ni input ga teeskovadam.
6. Generation aapamani signal ichhe special token.
7. Model endless ga raastune untundi (max token limit varaku).
8. 7 runs (6 tokens + <END>).
9. Explain simple ga undadaniki — real lo words chala tokens avvochu.
10. Avunu — prati run lo full sequence input.
11. Kaadu — okko run lo okka token.
12. Input "Hi How can I" → output "Help".
13. Same loop — prati token generate ayyi screen meeda vastundi.
14. Max token limit.
15. Predict next token → append to input → repeat until <END>.

</details>

---

[← Index](README.md)
