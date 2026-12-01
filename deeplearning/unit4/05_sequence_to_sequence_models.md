# Topic 05: Sequence-to-Sequence (Seq2Seq) Models

---

## 1. Simple Explanation

### ELI5 Intuition
Imagine translating a long paragraph from English to French with a friend:
- **Standard Seq2Seq (No Attention):** Your friend listens to your entire 40-word English paragraph silently, tries to memorize the *entire meaning* onto **one single sticky note**, hands you that sticky note, and leaves! You then have to write the entire French translation purely from that one tiny sticky note! Short sentences work fine, but long paragraphs get squished and distorted.

### Technical Explanation
Proposed by Sutskever et al. (2014) and Cho et al. (2014), **Sequence-to-Sequence (Seq2Seq)** solves **Many-to-Many (unsynchronized)** problems where the input length $T_x$ differs from the output length $T_y$ (and alignment is non-monotonic—e.g., German verbs move to the end compared to English).

It introduces the **Encoder-Decoder Architecture**:
1. **Encoder (RNN / Bi-LSTM):** Reads the entire input sequence $X = (x_1, \dots, x_{T_x})$ and compresses its semantic meaning into a fixed-size **Context Vector $c$** (the final encoder hidden state $h_{T_x}$).
2. **Decoder (Autoregressive RNN / LSTM):** Initialized with $c$, generates target tokens $y_1, y_2, \dots, y_{T_y}$ one by one until emitting a special **`<EOS>` (End-of-Sequence)** token.

---

## 2. Real-World Intuition & Examples

- **Neural Machine Translation (NMT):** English (*"How are you?"*, 3 words) $\to$ Spanish (*"¿Cómo estás?"*, 2 words) or French (*"Comment allez-vous?"*, 4 tokens).
- **Text Summarization:** Long news article ($800$ words) $\to$ 3-sentence headline summary ($45$ words).
- **Code Generation / Conversational Response:** User natural language query $\to$ multi-token SQL query or chatbot reply.

---

## 3. Key Mechanisms, Algorithms & Bottlenecks

### A. Training vs. Inference: Teacher Forcing & Exposure Bias

| Phase | What Feeds Into Decoder Timestep $t$? | Why / Trade-off |
| :--- | :--- | :--- |
| **Training (Teacher Forcing)** | The **ground-truth previous word $y_{t-1}^*$** (even if the decoder predicted $\hat{y}_{t-1}$ wrong!). | Prevents cascading errors early in training and stabilizes/speeds up convergence. |
| **Inference (Autoregressive)** | The model's **own previous prediction $\hat{y}_{t-1}$** (since ground truth does not exist at test time!). | Creates **Exposure Bias**: train-test mismatch where one wrong word at $t=2$ derails $t=3, 4, \dots, T_y$! |

*(**Scheduled Sampling** mitigates exposure bias by gradually mixing ground-truth tokens and model-predicted tokens during training).*

### B. Decoding Algorithms: Greedy Search vs. Beam Search

At each decoder step $t$, softmax outputs a probability distribution over vocabulary $V$ (e.g., $50,000$ words). How do we pick the final sentence $Y = (y_1, \dots, y_{T_y})$?

1. **Greedy Decoding:** Pick the single highest-probability word at every step: $\hat{y}_t = \arg\max_y P(y \mid y_{<t}, X)$.
   - *Flaw:* Locally optimal at step $t$, often globally suboptimal! (Cannot go back if a slightly lower-prob word leads to a much better full sentence).
2. **Beam Search (Width $B$):** Tracks the **top $B$ most probable partial hypotheses** simultaneously at each step:
   - At step $t$, expand all $B$ hypotheses by $|V|$ words ($B \times |V|$ candidates), then keep only the **top $B$ total cumulative log-probabilities**:
     $$\text{Score}(Y) = \frac{1}{T_y^\alpha} \sum_{t=1}^{T_y} \log P(y_t \mid y_{<t}, X)$$
     *(Dividing by $T_y^\alpha$, $\alpha \approx 0.6\text{--}0.7$, is **Length Normalization**—without it, summing negative log-probs unfairly biases beam search toward ultra-short sentences!).*
   - Typical beam width in NMT: $B = 4$ to $10$ (note: $B = 1$ equals Greedy Search).

### C. The Context Vector Bottleneck (Critical Flaw!)
Because **all information** from a $100$-word input must be squeezed into **one fixed-dimensional vector $c \in \mathbb{R}^d$** (e.g., $512$-D), BLEU translation scores plummet sharply once sentence length exceeds ~20–30 words. **This exact bottleneck motivated the Attention Mechanism (Topic 06)!**

> **Must-Remember Historical Trick (Sutskever et al., 2014):**  
> Reversing the source sentence order (*"A B C" $\to$ "C B A"*) before feeding it to the encoder dramatically improved BLEU scores—because it shortened the temporal distance between the start of the source sentence ($A$) and the start of the target translation!

---

## 4. Step-by-Step Worked Example: Beam Search ($B = 2$)

Suppose vocabulary $= \{\text{I}, \text{am}, \text{hungry}, \text{fine}\}$, start token is `<SOS>`, beam width **$B = 2$**:

1. **Step 1 (from `<SOS>`):** Top 2 words:
   - `"I"` ($\log P = -0.3$)
   - `"You"` ($\log P = -0.8$) *(kept in beam!)*

2. **Step 2 (expand both beams):**
   - From `"I"` ($-0.3$):
     - `"I am"` ($-0.3 + (-0.2) = \mathbf{-0.5}$)
     - `"I feel"` ($-0.3 + (-0.9) = -1.2$)
   - From `"You"` ($-0.8$):
     - `"You are"` ($-0.8 + (-0.1) = \mathbf{-0.9}$)
     - `"You look"` ($-0.8 + (-0.7) = -1.5$)
   - Keep **Top $B = 2$ cumulative beams:** **`"I am"` ($-0.5$)** and **`"You are"` ($-0.9$)**.

3. **Step 3:** Continue expanding until `<EOS>`, then apply length normalization $\frac{\text{Score}}{T^\alpha}$ to pick the final winner!

```python
# Conceptual PyTorch Seq2Seq Encoder-Decoder Skeleton
import torch.nn as nn

class Seq2Seq(nn.Module):
    def __init__(self, vocab_size, embed_dim, hidden_dim):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.encoder = nn.LSTM(embed_dim, hidden_dim, batch_first=True)
        self.decoder = nn.LSTM(embed_dim, hidden_dim, batch_first=True)
        self.fc_out  = nn.Linear(hidden_dim, vocab_size)

    def forward(self, src, trg):
        _, (hidden, cell) = self.encoder(self.embedding(src))      # Fixed context (hidden, cell)
        dec_out, _ = self.decoder(self.embedding(trg), (hidden, cell))  # Teacher forcing via trg
        return self.fc_out(dec_out)
```

---

## 5. Quick Revision Bullets

* **Seq2Seq Purpose:** Maps variable-length input sequences ($T_x$) to different-length output sequences ($T_y$) via an **Encoder-Decoder**.
* **Major Flaw:** **Fixed-size context vector bottleneck** loses early sentence details on long inputs ($>20\text{--}30$ tokens).
* **Teacher Forcing:** Feeds true target $y_{t-1}^*$ into decoder during training for speed/stability, causing **Exposure Bias** at test time.
* **Beam Search ($B$):** Tracks top-$B$ partial sequences using **summed log-probabilities** + **length normalization** to prevent premature short outputs.
