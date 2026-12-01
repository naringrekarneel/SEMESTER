# Final Revision Checkpoint (Topics 09–10 & Complete Unit IV Synthesis)

> **Covers:** `09_nlp_applications_classification_and_sentiment` $\cdot$ `10_nlp_applications_chatbots_and_text_generation` $\cdot$ **Full Unit IV Master Exam Guide**

---

## 1. How Topics 09–10 Connect to the Unit

- **Topics 01–04** built sequential memory (RNN $\to$ BPTT/TBPTT $\to$ Vanishing/Exploding Gradients $\to$ LSTM/GRU).
- **Topics 05–08** broke sequential bottlenecks (Seq2Seq $\to$ Attention $\to$ Transformers $\to$ BERT & GPT).
- **Topics 09–10** show where each branch lands in real-world NLP:
  - **Bidirectional Encoders (BERT) & Bi-LSTMs** power **Text Classification & Sentiment Analysis** (understanding whole context via `[CLS]` / bidirectional states).
  - **Causal Decoders (GPT) + RAG + Nucleus Sampling** power **Chatbots & Text Generation** (autoregressive generation grounded in external retrieval).

---

## 2. Full Unit IV Master Architecture-to-Application Map

| Application | Sequence Topology | Optimal Deep Learning Model | Key Mechanism / Trick | Primary Evaluation Metric |
| :--- | :---: | :--- | :--- | :--- |
| **Text Classification / Spam** | Many-to-One ($T \to 1$) | **BERT / RoBERTa** (or Bi-LSTM) | `[CLS]` pooling + Cross-Entropy | Accuracy, **Macro-$F_1$** (imbalanced) |
| **Sentiment Analysis (ABSA)** | Many-to-One ($T \to 1$) | **BERT** (Bidirectional Attention) | Resolves negation & aspect targets | $F_1$-Score, ROC-AUC |
| **Machine Translation / Summarization** | Seq2Seq ($T_x \to T_y$) | **Encoder-Decoder Transformer** (T5 / BART) | Cross-Attention + **Beam Search** | **BLEU** (translation), **ROUGE** (summary) |
| **Chatbots & Code/Text Generation** | Autoregressive ($1 \to T_y$) | **Decoder-Only LLM** (GPT / LLaMA) + **RAG** | Causal Mask + **Top-$p$ / Temp** + KV Cache | **Perplexity (PPL)**, Human / LLM-eval |

---

## 3. Master Formula Quick-Reference (Unit IV Complete)

1. **Vanilla RNN Update:** $h_t = \tanh(W_{hh} h_{t-1} + W_{xh} x_t + b_h)$
2. **Gradient Norm Clipping:** $\mathbf{g} \leftarrow \frac{\theta}{\|\mathbf{g}\|_2} \mathbf{g} \quad (\text{if } \|\mathbf{g}\|_2 > \theta)$
3. **LSTM Cell State Highway:** $c_t = f_t \odot c_{t-1} + i_t \odot \tilde{c}_t$, $\quad h_t = o_t \odot \tanh(c_t)$
4. **GRU Update:** $h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$
5. **Scaled Dot-Product Attention:** $\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$
6. **Sinusoidal Positional Encoding:** $PE_{(pos, 2i)} = \sin(pos / 10000^{2i/d})$, $\; PE_{(pos, 2i+1)} = \cos(pos / 10000^{2i/d})$
7. **Temperature Softmax:** $P_i = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}$
8. **Perplexity:** $\text{PPL} = \exp(\text{Average Cross-Entropy Loss})$

---

## 4. High-Yield 10-Mark Exam Questions & Model Outlines

### Q1 (10 Marks): *"Explain the Vanishing and Exploding Gradient problem in RNNs mathematically via BPTT. How do Gradient Clipping, LSTM, and GRU solve these issues?"*
- **Key Points to Write:**
  1. Show BPTT gradient chain $\prod_{j=k+1}^t \text{diag}(1 - h_j^2) W_{hh}$.
  2. Contrast $\sigma_{\max} > 1$ (exponential blowup $\to$ `NaN`) vs $\sigma_{\max} < 1$ (exponential decay $\to$ forgets long-range context).
  3. **Exploding fix:** Gradient Norm Clipping formula ($\frac{\theta}{\|\mathbf{g}\|}\mathbf{g}$) preserving gradient direction.
  4. **Vanishing fix:** Draw LSTM cell ($f_t, i_t, o_t$ + additive highway $c_t$) showing $\frac{\partial c_t}{\partial c_{t-1}} = f_t \approx 1$; contrast GRU ($z_t, r_t$, $3\times$ vs $4\times$ parameters).

### Q2 (10 Marks): *"Describe the Transformer Architecture in detail. Explain Multi-Head Self-Attention, Positional Encoding, and Causal Masking, and compare Transformers vs RNNs."*
- **Key Points to Write:**
  1. Draw Encoder-Decoder block diagram (Embedding + PE $\to$ Encoder N$\times$ [MHA + Add&Norm + FFN] $\to$ Decoder N$\times$ [Masked MHA + Cross-Attn + FFN]).
  2. State Scaled Dot-Product formula and explain **why $\sqrt{d_k}$ scaling prevents softmax saturation**.
  3. Explain why Positional Encoding is mandatory (attention is permutation-equivariant) and why Decoder uses $-\infty$ upper-triangular mask.
  4. Complexity table: Sequential ops $O(1)$ vs $O(n)$, Path length $O(1)$ vs $O(n)$, Memory $O(n^2)$ bottleneck.

### Q3 (10 Marks): *"Compare BERT and GPT across architecture, attention masking, pretraining objectives, and downstream NLP applications (Classification, Sentiment Analysis, Chatbots, Text Generation)."*
- **Key Points to Write:**
  1. **BERT:** Encoder-only, Bidirectional, MLM ($80/10/10$) + NSP, `[CLS]` classification $\to$ best for **Text Classification & Sentiment Analysis**.
  2. **GPT:** Decoder-only, Causal/Left-to-Right, Next-Token Prediction (CLM) $\to$ best for **Text Generation & Chatbots (with RAG + Top-$p$ / Temperature decoding)**.
