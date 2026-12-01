# Topic 06: Attention Mechanism

---

## 1. Simple Explanation

### ELI5 Intuition
Remember the Seq2Seq "sticky note" problem where your friend compressed a 40-word paragraph onto a single tiny note?
**Attention** replaces that sticky note with **open-book highlighting**:
1. Your friend keeps **all 40 words** written clearly on the desk (Encoder hidden states $h_1 \dots h_{T_x}$).
2. Whenever you are translating word #7 in French, you **glance back across all 40 English words**, spotlight only the 1 or 2 relevant words (say, English words #6 and #7), blend their information, and write French word #7!
3. For French word #8, your spotlight moves dynamically to a different part of the English sentence!

### Technical Explanation
Introduced by Bahdanau et al. (2014) and Luong et al. (2015), **Attention** eliminates the fixed-length context vector bottleneck in Seq2Seq models. Instead of compressing an entire sequence into a single final state $h_{T_x}$, the decoder computes a **dynamic, step-specific context vector $c_t$** at every output timestep $t$ as a **weighted sum of ALL encoder hidden states** $(h_1, \dots, h_{T_x})$, where the weights $\alpha_{t,i}$ act as a differentiable soft alignment distribution.

---

## 2. Real-World Intuition & Examples

- **Non-Monotonic Translation Alignment:** Translating English *"The black cat"* $\to$ French *"Le chat noir"* swaps adjective and noun order. While generating *"noir"*, Attention weights spike cleanly on the encoder state for *"black"*!
- **Document Summarization & Image Captioning (Show, Attend and Tell):** When generating the word *"frisbee"* in *"A dog catching a frisbee in the park"*, spatial attention weights literally light up the pixels containing the frisbee!

---

## 3. Key Formulas, Variants & Algorithms (Must-Know!)

### A. The 3-Step Attention Pipeline (General Form)
Given Decoder state $s_{t-1}$ (or $s_t$) and Encoder hidden states $\{h_1, \dots, h_{T_x}\}$:

1. **Alignment Score ($e_{t,i}$):** Measure compatibility between decoder state and encoder state $i$:
   $$e_{t,i} = \text{score}(s_{t-1}, h_i)$$

2. **Attention Weights ($\alpha_{t,i}$):** Normalize scores into a probability distribution ($\sum_i \alpha_{t,i} = 1$) via Softmax:
   $$\alpha_{t,i} = \frac{\exp(e_{t,i})}{\sum_{j=1}^{T_x} \exp(e_{t,j})}$$

3. **Dynamic Context Vector ($c_t$):** Weighted average of encoder states:
   $$c_t = \sum_{i=1}^{T_x} \alpha_{t,i} h_i$$

---

### B. Classical Attention Variants: Bahdanau vs. Luong

| Variant | Year | Scoring Function $\text{score}(s, h_i)$ | State Used | Note |
| :--- | :---: | :--- | :--- | :--- |
| **Bahdanau (Additive)** | 2014 | $v_a^T \tanh(W_a s_{t-1} + U_a h_i)$ | Previous decoder $s_{t-1}$ | Works even if $s$ and $h$ have different dimensions; uses a small MLP. |
| **Luong (Multiplicative / Dot)** | 2015 | $s_t^T h_i$ (Dot) or $s_t^T W_a h_i$ (General) | Current decoder $s_t$ | Faster matrix multiplication than Bahdanau additive MLP. |

---

### C. Query-Key-Value (QKV) & Scaled Dot-Product Attention (Vaswani et al., 2017)
Modern Attention generalizes the formulation into a **differentiable database lookup**:
- **Query ($Q$):** *"What am I currently looking for?"* (comes from decoder step / token seeking context).
- **Key ($K$):** *"What label/index does each memory slot advertise?"* (used to match against $Q$).
- **Value ($V$):** *"What actual content does each slot return if matched?"*

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

> **Must-Remember Exam & Interview Question — Why divide by $\sqrt{d_k}$?**  
> If $q$ and $k$ are independent random vectors with mean $0$ and variance $1$, their dot product $q \cdot k = \sum_{i=1}^{d_k} q_i k_i$ has **variance $d_k$** (and standard deviation $\sqrt{d_k}$). For large $d_k$ (e.g., $d_k = 64$ or $512$), dot products grow huge in magnitude, pushing **`softmax` into extreme saturation regions where gradients vanish near $0$**! Scaling by $\frac{1}{\sqrt{d_k}}$ restores unit variance ($1$), keeping softmax gradients healthy.

### D. Hard vs. Soft vs. Self-Attention
- **Soft Attention:** Weights $\alpha \in [0, 1]$ spread smoothly across all inputs $\implies$ **fully differentiable** via standard backpropagation.
- **Hard Attention:** Stochastically picks *one* discrete patch ($\alpha_i \in \{0, 1\}$) $\implies$ **non-differentiable**, requires Reinforcement Learning (REINFORCE).
- **Cross-Attention vs. Self-Attention:**
  - *Cross-Attention:* $Q$ comes from Decoder; $K, V$ come from Encoder.
  - *Self-Attention:* $Q, K, V$ ALL come from the **same sequence** (each word attends to every other word in the same sentence to resolve pronouns like *"it"*!).

---

## 4. Step-by-Step Worked Example: Scaled Dot-Product Attention

Suppose we have $2$ tokens ($n = 2$) with key dimension $d_k = 4 \implies \sqrt{d_k} = \mathbf{2}$:
$$Q = \begin{bmatrix} 2 & 0 & 2 & 0 \\ 0 & 2 & 0 & 2 \end{bmatrix}, \quad K = \begin{bmatrix} 2 & 0 & 2 & 0 \\ 0 & 1 & 0 & 1 \end{bmatrix}, \quad V = \begin{bmatrix} 10 & 0 \\ 0 & 10 \end{bmatrix}$$

1. **Compute Raw Dot Products ($Q K^T$):**
   $$Q K^T = \begin{bmatrix} 2\cdot 2 + 2\cdot 2 & 0 \\ 0 & 2\cdot 1 + 2\cdot 1 \end{bmatrix} = \begin{bmatrix} 8 & 0 \\ 0 & 4 \end{bmatrix}$$

2. **Scale by $\frac{1}{\sqrt{d_k}} = \frac{1}{2}$:**
   $$\frac{Q K^T}{\sqrt{4}} = \begin{bmatrix} 4 & 0 \\ 0 & 2 \end{bmatrix}$$

3. **Apply Row-wise Softmax (Attention Weights):**
   - Row 1: $\text{softmax}([4, 0]) = \left[\frac{e^4}{e^4 + 1}, \frac{1}{e^4 + 1}\right] \approx [\mathbf{0.982},\; \mathbf{0.018}]$
   - Row 2: $\text{softmax}([0, 2]) = \left[\frac{1}{1 + e^2}, \frac{e^2}{1 + e^2}\right] \approx [\mathbf{0.119},\; \mathbf{0.881}]$

4. **Multiply by Value Matrix $V$:**
   $$\text{Output} = \begin{bmatrix} 0.982 & 0.018 \\ 0.119 & 0.881 \end{bmatrix} \begin{bmatrix} 10 & 0 \\ 0 & 10 \end{bmatrix} = \begin{bmatrix} 9.82 & 0.18 \\ 1.19 & 8.81 \end{bmatrix}$$
   Token 1 mostly retrieves Value 1 (`9.82`), while Token 2 mostly retrieves Value 2 (`8.81`)!

---

## 5. Quick Revision Bullets

* **Why Attention Was Invented:** Breaks Seq2Seq's fixed context bottleneck by letting the decoder inspect **all** encoder hidden states dynamically at every step.
* **Soft Alignment:** $\sum_i \alpha_{t,i} = 1$ via Softmax; yields an interpretable alignment heatmap between input and output words.
* **Bahdanau vs Luong:** Bahdanau is **additive** ($v^T \tanh(W_1 s + W_2 h)$); Luong is **multiplicative** ($s^T W h$ or $s^T h$).
* **Scaled Dot-Product Formula:** $\text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V$.
* **Why $\sqrt{d_k}$ Matters:** Prevents large dot-product variance from saturating softmax and killing gradients.
