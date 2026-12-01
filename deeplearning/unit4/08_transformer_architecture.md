# Topic 08: Transformer Architecture (High-Level)

> **Topic 8 of 11** $\cdot$ **Very High Exam & Interview Importance**

---

## 1. ELI5 — Understand the Idea

Imagine reading this sentence:  
*"The cat sat on the mat because **it** was comfortable."*

An RNN reads words sequentially one by one—waiting at every word before moving forward. A **Transformer** (*"Attention Is All You Need"*, Vaswani et al., 2017) acts like a classroom discussion: **every word enters at the exact same time and looks directly at every other word** using **Self-Attention** to figure out relationships and meaning!

> **Simple Summary:**  
> A **Transformer** is a deep learning architecture that relies entirely on **attention mechanisms** (with zero recurrence) to process sequence tokens in parallel and capture long-range dependencies effortlessly.

---

## 2. Why Were Transformers Introduced?

Before 2017, NLP relied heavily on RNNs, LSTMs, and GRUs, which suffered from three fundamental bottlenecks:
- **No Training Parallelization:** Processing word $t$ must wait for hidden state $h_{t-1}$ $\implies$ slow on GPUs/TPUs.
- **Information Loss Over Long Sequences:** Distant context still degrades across many recurrent steps.
- **High Path Length ($O(n)$):** Connecting token $1$ to token $100$ takes $100$ sequential recurrent hops.

**Transformers solve all three via:**
- **Self-Attention:** Connects any two words directly in **$O(1)$ path length**.
- **Full Parallel Processing:** Processes all input tokens simultaneously during training.
- **Positional Encoding:** Preserves sequence order without recurrence.
- **Modular Encoder-Decoder Stack:** Cleanly separates sequence understanding and generation.

---

## 3. High-Level Transformer Architecture

The original Transformer consists of an **Encoder stack ($N=6$ layers)** and a **Decoder stack ($N=6$ layers)**:

```
Source Sentence                                    Target Sentence (shifted right)
       │                                                          │
       ▼                                                          ▼
[ Input Embedding ]                                      [ Output Embedding ]
       +                                                          +
[ Positional Encoding ]                                  [ Positional Encoding ]
       │                                                          │
       ▼                                                          ▼
┌─────────────────────────┐                              ┌─────────────────────────────────┐
│     ENCODER (x N)       │                              │          DECODER (x N)          │
│                         │                              │                                 │
│  Multi-Head             │                              │  Masked Multi-Head              │
│  Self-Attention         │                              │  Self-Attention (Causal)        │
│        │                │                              │        │                        │
│  [ Add & LayerNorm ]    │                              │  [ Add & LayerNorm ]            │
│        │                │                              │        │                        │
│        ▼                │                              │        ▼                        │
│  Feed-Forward Network   │     (Encoder K, V)           │  Encoder-Decoder                │
│        │                ├─────────────────────────────>│  Cross-Attention                │
│  [ Add & LayerNorm ]    │                              │        │                        │
└────────┬────────────────┘                              │  [ Add & LayerNorm ]            │
         │                                               │        │                        │
         └──────────────────────────────────────────────>│        ▼                        │
                                                         │  Feed-Forward Network           │
                                                         │        │                        │
                                                         │  [ Add & LayerNorm ]            │
                                                         └────────┬────────────────────────┘
                                                                  │
                                                                  ▼
                                                         [ Linear + Softmax ]
                                                                  │
                                                                  ▼
                                                         Next-Token Probabilities
```

---

## 4. Understanding Each Core Component

### 1. Input & Output Embeddings
Converts discrete word/subword IDs into dense continuous vectors of dimension $d_{\text{model}}$ (e.g., $512$). Words with similar meanings (like `"Cat"` and `"Dog"`) sit close together in embedding space.

| Token | Illustrative Embedding Vector |
| :--- | :---: |
| `Cat` | $[0.2, 0.5, 0.8]$ |
| `Dog` | $[0.3, 0.6, 0.7]$ |
| `Apple` | $[0.9, 0.1, 0.4]$ |

---

### 2. Positional Encoding (Injecting Word Order)
Because Self-Attention sees all words simultaneously, it is **order-blind**—*"Dog bites man"* and *"Man bites dog"* have identical token sets! **Positional Encoding ($PE$)** adds a unique position signature directly to each token embedding:

$$
X_{\text{input}} = \text{Embedding}(X) + PE
$$

The original Transformer uses fixed **Sinusoidal Positional Encoding**:

$$
PE_{(pos, 2i)} = \sin\!\left(\frac{pos}{10000^{2i / d_{\text{model}}}}\right)
$$

$$
PE_{(pos, 2i + 1)} = \cos\!\left(\frac{pos}{10000^{2i / d_{\text{model}}}}\right)
$$

- $pos$: Token position index ($0, 1, 2, \dots$)
- $i$: Dimension index ($0 \le 2i < d_{\text{model}}$)
- *Why sine and cosine?* Different wavelengths allow the model to learn relative offsets ($pos + k$) linearly and generalize smoothly to longer sequences.

---

### 3. Multi-Head Self-Attention (MHA)
Instead of computing one single attention map, Multi-Head Attention runs **$h$ parallel attention heads** in smaller subspaces ($d_k = d_{\text{model}} / h$). Each head learns a different relationship (Head 1 tracks subject-verb agreement, Head 2 tracks pronouns, Head 3 tracks adjectives):

$$
\text{head}_i = \text{Attention}\!\left(Q W_i^Q,\; K W_i^K,\; V W_i^V\right)
$$

$$
\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h) W^O
$$

Where each head computes Scaled Dot-Product Attention:

$$
\text{Attention}(Q, K, V) = \text{Softmax}\!\left(\frac{Q K^T}{\sqrt{d_k}}\right) V
$$

---

### 4. Add & Layer Normalization (Residual + Norm)
Every attention and feed-forward sub-layer wraps its computation in a ResNet-style residual connection followed by **Layer Normalization**:

$$
\text{Output} = \text{LayerNorm}\!\big(x + \text{SubLayer}(x)\big)
$$

- **Add ($x + \text{SubLayer}(x)$):** Prevents vanishing gradients across deep Transformer stacks.
- **LayerNorm:** Normalizes features across $d_{\text{model}}$ for *each token independently* (preferred over BatchNorm because sequence lengths and batch distributions vary in NLP).

---

### 5. Position-Wise Feed-Forward Network (FFN)
Applies two linear layers with a ReLU (or GELU) activation identically and independently to each token vector:

$$
\text{FFN}(x) = \max(0, x W_1 + b_1) W_2 + b_2
$$

*(Typically expands $d_{\text{model}} \to 4\, d_{\text{model}} \to d_{\text{model}}$, e.g., $512 \to 2048 \to 512$).*

---

### 6. Masked Multi-Head Self-Attention (Decoder Only)
During training, the whole target sequence enters the Decoder simultaneously. To stop token $t$ from **cheating by peeking at future words ($t+1, t+2 \dots$)**, a causal upper-triangular mask $M$ filled with $-\infty$ is added before Softmax:

$$
\text{MaskedAttention}(Q, K, V) = \text{Softmax}\!\left(\frac{Q K^T}{\sqrt{d_k}} + M\right) V
$$

Since $e^{-\infty} = 0$, future tokens receive **zero attention weight**!

---

### 7. Encoder-Decoder Cross-Attention (Decoder Only)
Links the Decoder to the encoded source sentence:
- **Query ($Q$)** comes from the **Decoder** (*"What word am I trying to translate next?"*).
- **Keys ($K$) & Values ($V$)** come from the **Encoder's final output** (*"Look up relevant words in the source sentence!"*).

---

### 8. Linear Layer + Softmax (Output Head)
Projects the Decoder's $d_{\text{model}}$ output vector into vocabulary logits $|V|$ and applies Softmax to produce next-token probabilities.

---

## 5. Worked Dimension Example (Original Base Transformer)

In Vaswani et al. (2017):
- Encoder / Decoder stack depth: $N = 6$ layers each
- Embedding / model size: $d_{\text{model}} = 512$
- Number of attention heads: $h = 8$
- Per-head dimension:

$$
d_k = d_v = \frac{d_{\text{model}}}{h} = \frac{512}{8} = \boxed{64}
$$

- FFN inner hidden layer: $d_{ff} = 4 \times 512 = \boxed{2048}$

Notice that splitting $512$ dimensions across $8$ heads of size $64$ keeps total computation roughly identical to single-head full-dimension attention while capturing $8$ distinct syntactic/semantic perspectives!

---

## 6. RNN / LSTM vs. Transformer Comparison (Exam Favorite!)

| Feature | **RNN / LSTM** | **Transformer** |
| :--- | :--- | :--- |
| **Sequence Processing** | Sequential (step-by-step) | **Parallel across all tokens** (during training) |
| **Core Mechanism** | Recurrent hidden states + gates | **Self-Attention + Positional Encoding** |
| **Token Path Length** | $O(n)$ (slow distant signal) | **$O(1)$** (direct connection between any 2 words) |
| **Word Order Handling** | Built-in via sequential recurrence | Explicit via **Positional Encoding** |
| **Long-Range Dependencies** | Harder ($>100$ steps still degrades) | **Very strong** |
| **Compute Bottleneck** | Sequential $O(n)$ time stall | **$O(n^2)$ memory/time** in sequence length $n$ |

---

## 7. Advantages, Limitations & Applications

| Advantages | Limitations |
| :--- | :--- |
| Massive GPU/TPU training parallelization | Quadratic $O(n^2)$ attention cost on ultra-long sequences |
| Captures global & long-range context in 1 hop | Requires large data & compute to shine (hungry for scale) |
| Scales cleanly to billions of parameters (LLMs) | Positional encoding extrapolation requires careful design |

**Applications:** Large Language Models (GPT, Gemini, Claude), Machine Translation, Summarization, Search & Retrieval (BERT), Vision Transformers (ViT), Multimodal AI.

---

## 8. Quick Revision Sheet

- **Transformer ("Attention Is All You Need", 2017):** Replaces recurrence entirely with **Multi-Head Self-Attention**.
- **Encoder (Understands):** Input Embedding + Positional Encoding $\to$ Multi-Head Self-Attention $\to$ Add & LayerNorm $\to$ FFN $\to$ Add & LayerNorm.
- **Decoder (Generates):** Output Embedding + PE $\to$ **Masked Self-Attention** $\to$ **Encoder-Decoder Cross-Attention** $\to$ FFN $\to$ Linear + Softmax.
- **Positional Encoding:** Mandatory because Self-Attention has no built-in sense of word order.
- **Causal Mask ($-\infty$):** Prevents decoder positions from attending to future tokens.

---

## 9. Practice Questions (With Answers)

### Conceptual Questions
1. **Why do Transformers need Positional Encoding while RNNs do not?**  
   *Answer:* RNNs process tokens sequentially one step at a time, inherently encoding order; Transformers process all tokens in **parallel**, making Self-Attention permutation-equivariant unless **Positional Encoding** is added.
2. **What is the purpose of Masked Self-Attention inside the Transformer Decoder?**  
   *Answer:* It prevents position $t$ from attending to future positions ($> t$) during parallel training by adding $-\infty$ before Softmax, preserving **autoregressive generation**.
3. **In Encoder-Decoder Cross-Attention, where do $Q$, $K$, and $V$ come from?**  
   *Answer:* **Query ($Q$)** comes from the **Decoder**; **Keys ($K$) and Values ($V$)** come from the **Encoder**.

### Practical Question
**A Transformer model has $d_{\text{model}} = 768$ and uses $h = 12$ attention heads (like BERT-Base). Calculate the key dimension $d_k$ per head and typical FFN inner dimension $d_{ff} = 4\, d_{\text{model}}$.**

$$
d_k = \frac{768}{12} = \boxed{64}, \qquad d_{ff} = 4 \times 768 = \boxed{3072}
$$
