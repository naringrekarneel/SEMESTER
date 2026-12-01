# Topic 05: Introduction to Large Language Models (LLMs)

> **Topic 5 of 12** $\cdot$ **Very Important — Modern AI Foundation**

---

## 1. What Is an LLM? (ELI5 Intuition)

Imagine a student who has read millions of books, websites, code repositories, and articles. From that massive reading, the student learns grammar, world facts, reasoning patterns, and relationships between concepts. When you ask a question, they generate a coherent, helpful answer based on those learned patterns.

A **Large Language Model (LLM)** is a deep learning model (typically a **Transformer**) trained on massive text corpora to understand and generate human-like language.

**Examples:** ChatGPT (OpenAI), Google Gemini, Claude (Anthropic), LLaMA (Meta).

---

## 2. How Does an LLM Work? (5-Stage Pipeline)

```
Prompt Text ("What is Deep Learning?")
       │
       ▼
[ 1. Tokenization ]           ---> Splits text into subword/word tokens
       │
       ▼
[ 2. Token Embeddings + PE ]  ---> Converts tokens into dense vectors + position info
       │
       ▼
[ 3. Transformer Layers ]     ---> Self-Attention + Feed-Forward Networks
       │
       ▼
[ 4. Output Head (Softmax) ]  ---> Predicts probability distribution over next token
       │
       ▼
[ 5. Autoregressive Loop ]    ---> Appends predicted token & repeats until complete
```

### A. Input Text & Tokenization
Converts raw text into smaller units called **tokens** (words, subwords, punctuation, or special tokens):
- `"Deep Learning is powerful."` $\longrightarrow$ `["Deep", "Learning", "is", "powerful", "."]`

### B. Embeddings
Neural networks operate on numbers, not strings. **Token Embeddings** map each token ID to a dense vector capturing semantic meaning.

### C. Transformer Architecture
Modern LLMs use **Decoder-only** (or Encoder-Decoder) Transformer stacks:
- **Self-Attention:** Links related tokens regardless of distance (*"Rahul dropped the glass because **it** was slippery"* $\to$ connects `it` to `glass`).
- **Positional Encoding:** Injects token order (*"Dog bites man"* $\neq$ *"Man bites dog"*).
- **Feed-Forward Network (FFN):** Applies non-linear transformations per token to store complex factual and syntactic patterns.

### D. Next-Token Prediction
Given `"The sun rises in the ____."`, the LLM outputs a probability distribution over its vocabulary:

| Candidate Token | Probability |
| :--- | :---: |
| **`East`** | **$85\%$** |
| `Sky` | $7\%$ |
| `West` | $5\%$ |
| `Water` | $3\%$ |

The model selects a token (via Greedy, Temperature, or Top-$p$ sampling), appends it to the prompt, and repeats **autoregressively** until emitting `<EOS>`.

---

## 3. Training Lifecycle of an LLM

| Stage | Purpose | Key Mechanism |
| :--- | :--- | :--- |
| **1. Pre-training** | Learns grammar, world knowledge, and reasoning from massive unlabeled text | Self-supervised **Next-Token Prediction** |
| **2. Fine-tuning (SFT)** | Adapts the base model to follow instructions and solve target tasks | Supervised training on curated `(instruction, response)` pairs |
| **3. Alignment** | Aligns outputs with human helpfulness, honesty, and safety | **RLHF** (Reinforcement Learning from Human Feedback) / DPO |
| **4. Inference** | Generates responses to unseen user prompts in production | Autoregressive decoding + KV Cache |

---

## 4. Essential LLM Terminology

| Term | Meaning |
| :--- | :--- |
| **Token** | Basic subword/word unit processed by the model |
| **Tokenization** | Splitting raw text into tokens (e.g., BPE) |
| **Embedding** | Dense numerical vector representing token semantics |
| **Self-Attention** | Mechanism weighting relationships between all tokens in context |
| **Context Window** | Maximum number of tokens the model can process at once |
| **Hallucination** | Confidently generating factually incorrect or fabricated text |

---

## 5. Advantages, Limitations & Applications

| Advantages | Limitations |
| :--- | :--- |
| Generates fluent, human-like text across languages | Prone to **hallucinations** without external grounding (RAG) |
| Excels at coding, summarization, translation, and Q&A | Massive GPU compute, energy, and memory requirements |
| Generalizes across tasks zero/few-shot via prompting | Can inherit biases from training data; knowledge cutoff |

**Real-World Applications:** Conversational Chatbots, Code Generation & Debugging, Document Summarization, Language Translation.

---

## 6. Quick Revision Sheet

- **LLM** = Large Language Model built on **Transformer** architecture.
- **Pipeline:** Text $\to$ **Tokenization** $\to$ **Embeddings + Positional Info** $\to$ **Self-Attention + FFN** $\to$ **Next-Token Prediction**.
- **Training:** Pre-training (next-token) $\to$ Fine-tuning (SFT) $\to$ Alignment (**RLHF**).
- **Interview Favorite — Why Transformers > RNNs for LLMs?** Transformers process all training tokens **in parallel** and connect distant words in **$O(1)$ path length** via Self-Attention, whereas RNNs process sequentially ($O(n)$) and suffer from vanishing gradients.

---

## 7. Practice Questions (With Answers)

### Conceptual Questions
1. **What is the basic objective of an LLM?**  
   *Answer:* To **understand and generate human-like language** by predicting tokens conditioned on context.
2. **What converts text into smaller units called tokens?**  
   *Answer:* **Tokenization** (performed by a tokenizer).
3. **Which mechanism helps Transformers understand relationships between tokens?**  
   *Answer:* **Self-Attention**.

### Practical Problem-Solving (Q4)
**An LLM receives `"Machine learning helps computers learn."` and its tokenizer produces $6$ tokens.**
- **(a) What is tokenization?** Splitting the raw input string into $6$ discrete subword/word/punctuation units (`tokens`) mapped to integer IDs.
- **(b) What happens to these $6$ tokens during embedding?** Each of the $6$ token IDs is mapped into a dense numerical vector (e.g., shape $6 \times d_{\text{model}}$) capturing semantic meaning, plus positional encoding.
- **(c) Which Transformer mechanism helps understand relationships between these tokens?** **Self-Attention**, which computes pairwise compatibility scores across all $6$ token vectors simultaneously.
