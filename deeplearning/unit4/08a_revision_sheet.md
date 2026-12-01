# Revision Checkpoint II (Topics 05–08)

> **Covers:** `05_sequence_to_sequence_models` $\cdot$ `06_attention_mechanism` $\cdot$ `07_transformer_architecture` $\cdot$ `08_bert_and_gpt_overview`

---

## 1. How These 4 Topics Connect Together

1. **Topic 05 (Seq2Seq)** introduced Encoder-Decoder RNNs to map variable-length input sequences to variable-length outputs, exposing the **fixed context vector bottleneck** on long inputs.
2. **Topic 06 (Attention Mechanism)** broke that bottleneck by allowing the decoder to query **all** encoder hidden states dynamically ($\text{softmax}(QK^T / \sqrt{d_k})V$).
3. **Topic 07 (Transformer Architecture)** asked: *"If Attention works so well, why keep slow sequential RNNs at all?"* Replacing recurrence with **Multi-Head Self-Attention + Positional Encoding + FFN** achieved $O(1)$ parallel training and $O(1)$ token path lengths.
4. **Topic 08 (BERT & GPT)** split the Transformer into specialized foundation model giants—**BERT** took the Bidirectional **Encoder** (understanding/classification via MLM) and **GPT** took the Causal **Decoder** (generation/chat via next-token prediction).

---

## 2. Evolution Comparison Matrix

| Era / Architecture | Context Handling | Parallelizable? | Key Bottleneck / Limitation |
| :--- | :--- | :---: | :--- |
| **Seq2Seq (RNN)** | Fixed vector $h_{T_x}$ | No | Compresses entire sequence into 1 vector; sequential $O(n)$ |
| **Seq2Seq + Attention** | Dynamic weighted sum $c_t$ | Partially (decoder/encoder still RNN) | RNN recurrence still prevents full training parallelism |
| **Transformer** | Multi-Head Self-Attention + Cross-Attention | **Yes ($O(1)$)** | Quadratic memory/compute $O(n^2)$ wrt sequence length $n$ |
| **BERT (Encoder-Only)** | Bidirectional (sees left & right) | **Yes** | Not built for open-ended autoregressive generation |
| **GPT (Decoder-Only)** | Causal (sees left only) | **Yes (train)** | Inference generation is step-by-step (mitigated by KV cache) |

---

## 3. High-Yield Exam Self-Check (With Solutions)

1. **Q: Why does Scaled Dot-Product Attention divide by $\sqrt{d_k}$?**  
   **A:** Large $d_k$ causes dot-product magnitudes ($Q K^T$) to grow with variance $d_k$, pushing `softmax` into flat saturation regions with near-zero gradients. Dividing by $\sqrt{d_k}$ normalizes variance back to $1$.

2. **Q: Contrast Teacher Forcing and Beam Search—which is used at training vs inference?**  
   **A:** **Teacher Forcing** is used during **training** (feeding ground-truth $y_{t-1}^*$ into decoder step $t$ for fast, stable updates). **Beam Search** is a **decoding algorithm at inference** (tracking top-$B$ hypotheses via length-normalized log-probabilities instead of greedy step-by-step argmax).

3. **Q: Explain why Transformers use LayerNorm instead of BatchNorm.**  
   **A:** Text sequences have variable lengths (requiring padding) and fluctuating batch statistics across words. `LayerNorm` normalizes each token's embedding features independently without depending on batch size or other padded tokens.
