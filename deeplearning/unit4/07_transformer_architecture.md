# Topic 07: Transformer Architecture (High-Level)

---

## 1. Simple Explanation

### ELI5 Intuition
An RNN reads a 100-word sentence **one word at a time in single file**, like a slow security checkpoint—Word #50 cannot start until Words #1 through #49 finish. That makes training slow and forgets distant words.

A **Transformer** (*"Attention Is All You Need"*, Vaswani et al., 2017) throws away sequential recurrence completely! Instead:
- Every word in the sentence enters a giant conference room **all at the exact same time (100% parallel)**!
- Every word directly chats with every other word via **Self-Attention** (in $1$ step!) to understand context (*"What does 'bank' mean here? Oh, 'river' is nearby, so it's a riverbank, not a money bank!"*).
- Because everyone arrived simultaneously without order, we stamp each word with a **seat-number wristband (Positional Encoding)** so the model still knows word order!

### Technical Explanation
The **Transformer** is an **Encoder-Decoder architecture** built purely on **Multi-Head Self-Attention** and position-wise **Feed-Forward Networks (FFNs)**—zero RNNs and zero CNNs.

Two revolutionary properties explain why Transformers conquered NLP (and Vision via ViT):
1. **Full Training Parallelization:** All $T$ sequence tokens are processed simultaneously via matrix multiplications (unlocking massive GPU/TPU scaling).
2. **$O(1)$ Maximum Path Length:** Any two tokens in a sequence interact directly in **one attention step** (compared to $O(T)$ sequential hops in an RNN), trivially capturing arbitrarily long-range dependencies.

---

## 2. Real-World Intuition & Examples

- **Coreference / Polysemy Disambiguation:** In *"The animal didn't cross the street because **it** was too tired"*, Self-Attention directly links **`it` $\leftrightarrow$ `animal`** (whereas changing *"tired"* to *"wide"* shifts attention cleanly to **`it` $\leftrightarrow$ `street`**).
- **Modern Foundation Models:** Every modern LLM (GPT-4, Gemini, Claude, LLaMA), translation model, and even Vision Transformer (ViT) relies directly on Transformer Encoder/Decoder blocks.

---

## 3. High-Level Building Blocks & Key Formulas

```
INPUT TOKENS ──> Embedding + Positional Encoding
                       │
         ┌─────────────▼─────────────┐
         │   ENCODER (N=6 layers)    │ ──> Bidirectional Self-Attention
         │  [Multi-Head Attn -> FFN] │
         └─────────────┬─────────────┘
                       │ (K, V sent to Cross-Attention)
         ┌─────────────▼─────────────┐
         │   DECODER (N=6 layers)    │ ──> Masked Causal Self-Attn
         │  [Masked Attn -> Cross    │     + Encoder-Decoder Cross-Attn
         │   Attn -> FFN]            │     + FFN
         └─────────────┬─────────────┘
                       ▼
              Linear + Softmax ──> Output Token Probabilities
```

### A. 1. Positional Encoding (Injecting Order Without Recurrence)
Self-attention is **permutation-equivariant** (*"Dog bites man"* and *"Man bites dog"* produce identical attention interactions unless position info is added!).
- Added directly to token embeddings: $X_{\text{input}} = \text{Embedding}(X) + PE$.
- Original Transformer uses fixed **Sinusoidal Positional Encodings**:
  $$PE_{(pos, 2i)} = \sin\!\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right), \qquad PE_{(pos, 2i+1)} = \cos\!\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right)$$
  - *Why Sinusoids?* Allow relative shifts ($PE_{pos + k}$) to be represented as linear transformations of $PE_{pos}$ and extrapolate cleanly to unseen lengths! *(Modern LLMs also use **RoPE — Rotary Position Embedding**).*

### B. 2. Multi-Head Attention (MHA)
Why run 1 attention lookup when different heads can specialize (Head 1 tracks grammar/subject-verb, Head 2 tracks pronouns, Head 3 tracks punctuation)?
- Project $Q, K, V$ into $h$ lower-dimensional subspaces ($d_k = d_{\text{model}} / h$, e.g., $512 / 8 = 64$), run attention in parallel, concatenate, and project out:
  $$\text{head}_i = \text{Attention}(Q W_i^Q,\; K W_i^K,\; V W_i^V)$$
  $$\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h) W^O$$

### C. 3. Add & Norm (Residual Connection + Layer Normalization)
Every sub-layer (Attention and FFN) is wrapped in a ResNet-style skip connection + LayerNorm:
$$\text{Output} = \text{LayerNorm}\big(x + \text{SubLayer}(x)\big)$$
*(**Crucial Contrast:** CNNs use **BatchNorm** across the batch; Transformers use **LayerNorm** across the feature dimension per token because sentence lengths vary and batch stats fluctuate wildly!)*

### D. 4. Position-Wise Feed-Forward Network (FFN)
Applied independently and identically to each token position:
$$\text{FFN}(x) = \max(0, x W_1 + b_1) W_2 + b_2$$
*(Usually expands $d_{\text{model}} \to 4 \cdot d_{\text{model}} \to d_{\text{model}}$, e.g., $512 \to 2048 \to 512$, storing factual parametric knowledge).*

### E. 5. Masked Self-Attention in the Decoder (Preventing Cheating!)
During training, the whole target sequence enters the decoder in parallel. To stop token $t$ from peeking at future target tokens $t+1, t+2 \dots$, we add an **upper-triangular mask $M$ filled with $-\infty$** BEFORE Softmax:
$$\text{MaskedAttn}(Q, K, V) = \text{softmax}\!\left(\frac{Q K^T}{\sqrt{d_k}} + M\right) V$$
Since $e^{-\infty} = 0$, future tokens receive **zero** attention weight!

---

## 4. RNN vs. Transformer Complexity & Comparison (Exam Favorite!)

| Criterion | **Recurrent Neural Network (LSTM/GRU)** | **Transformer** |
| :--- | :---: | :---: |
| **Per-Layer Time Complexity** | $O(n \cdot d^2)$ | $O(n^2 \cdot d)$ *(Quadratic in sequence length $n$!)* |
| **Sequential Operations (Parallelism)** | **$O(n)$** (cannot parallelize across time) | **$O(1)$** (fully parallelizable across tokens!) |
| **Max Path Length Between Any 2 Tokens** | **$O(n)$** | **$O(1)$** (direct link via self-attention) |
| **Long Sequence Bottleneck** | Vanishing gradients / slow sequential runtime | **$O(n^2)$ memory & compute** on huge contexts ($n \gg 8\text{K}$) |

### Quick Worked Check: Transformer Base Dimensions (Vaswani et al., 2017)
- Layers: $N = 6$ Encoder + $6$ Decoder blocks
- Model dimension: $d_{\text{model}} = 512$
- Attention heads: $h = 8 \implies d_k = d_v = 512 / 8 = \mathbf{64}$ per head
- FFN inner hidden size: $d_{ff} = 4 \times 512 = \mathbf{2048}$

```python
import torch
import torch.nn as nn

# Built-in PyTorch MultiheadAttention & TransformerEncoderLayer check
encoder_layer = nn.TransformerEncoderLayer(
    d_model=512, nhead=8, dim_feedforward=2048, batch_first=True
)
x = torch.randn(2, 20, 512)  # (Batch=2, Seq_Len=20, d_model=512)
out = encoder_layer(x)
print(out.shape)  # torch.Size([2, 20, 512]) -> Shape strictly preserved!
```

---

## 5. Quick Revision Bullets

* **Why Transformers Beat RNNs:** **$O(1)$ path length** between distant words + **full training parallelization** across timesteps.
* **Three Types of Attention in Transformer:** (1) Encoder Bidirectional Self-Attention, (2) Decoder **Masked (Causal)** Self-Attention, (3) Decoder-Encoder **Cross-Attention** ($Q$ from Decoder, $K/V$ from Encoder).
* **Positional Encoding:** Mandatory because Self-Attention is blind to word order.
* **LayerNorm (not BatchNorm):** Standard in Transformers to normalize each token vector independently across features.
* **Transformer Bottleneck:** Self-attention scales **$O(n^2)$** in memory & compute with sequence length $n$.
