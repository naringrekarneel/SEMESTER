# Topic 09: BERT & GPT Overview

> **Topic 9 of 11** $\cdot$ **Very High Exam & Interview Importance**

---

## 1. ELI5 — Understand the Idea

Imagine two students studying English from millions of books:
- **Student A (BERT):** Reads a complete sentence with blank spaces and tries to understand deep meaning from **both sides** (*"The cat is `[MASK]` on the sofa"* $\to$ `"sleeping"`).
- **Student B (GPT):** Covers everything to the right and tries to predict **what word comes next** (*"Artificial Intelligence is"* $\to$ `"changing"` $\to$ `"the"` $\to$ `"world"`).

Both models are built on the **Transformer architecture**—but **BERT** keeps only the **Encoder** (excelling at language understanding), while **GPT** keeps only the **Decoder** (excelling at language generation).

---

## 2. What Is BERT?

**BERT = Bidirectional Encoder Representations from Transformers**  
*(Introduced by Google in 2018; **Encoder-only** Transformer architecture).*

### How Does BERT Work? (Bidirectional Context)
BERT encodes every word by attending simultaneously to tokens **both before (left) AND after (right)** it:

*Example:* `"The bank is beside the river."`  
Because BERT attends simultaneously to `"beside"` and `"river"` on the right, it immediately knows `"bank"` means a **riverbank** rather than a financial bank.

### BERT Pretraining Objectives
1. **Masked Language Modeling (MLM):**  
   Randomly masks $15\%$ of input tokens ($80\%$ replaced with `[MASK]`, $10\%$ random token, $10\%$ unchanged) and trains the model to predict the missing original words using full bidirectional context:
   - Input: `"The cat is [MASK] on the sofa."` $\implies$ Target: `"sleeping"`
2. **Next Sentence Prediction (NSP):**  
   In original BERT, predicts whether Sentence B logically follows Sentence A in the training corpus (`IsNext` vs `NotNext`):
   - Sentence A: `"I went to the kitchen."`
   - Sentence B: `"I prepared some food."` $\implies$ `IsNext`  
   *(Note: Later encoder models such as RoBERTa dropped NSP and improved performance further).*

### Key Applications of BERT
- Sentiment Analysis
- Text & Spam Classification (using the special `[CLS]` summary token)
- Named Entity Recognition (NER)
- Extractive Question Answering & Search Engine Ranking

---

## 3. What Is GPT?

**GPT = Generative Pre-trained Transformer**  
*(Developed by OpenAI; **Decoder-only** Transformer architecture).*

### How Does GPT Work? (Autoregressive Modeling)
GPT generates text left-to-right, predicting one next token at a time conditioned strictly on previously seen tokens:

$$
\mathcal{L}_{\text{CLM}} = - \sum_{t=1}^{T} \log P(x_t \mid x_1, x_2, \dots, x_{t-1}; \theta)
$$

*Example Training Sequence:* `"Deep Learning is powerful."`

| Model Input Seen (Causal Mask) | Target Next Token |
| :--- | :--- |
| `"Deep"` | `"Learning"` |
| `"Deep Learning"` | `"is"` |
| `"Deep Learning is"` | `"powerful"` |

### Key Applications of GPT
- Conversational Chatbots & AI Assistants
- Open-Ended Text & Story Generation
- Code Generation & Debugging
- Summarization, Translation, and Zero/Few-Shot Prompting

---

## 4. BERT vs. GPT — Crucial Comparison Table

| Feature | **BERT** | **GPT** |
| :--- | :--- | :--- |
| **Full Form** | Bidirectional Encoder Representations from Transformers | Generative Pre-trained Transformer |
| **Architecture** | **Encoder-only** Transformer | **Decoder-only** Transformer |
| **Primary Strength** | **Natural Language Understanding (NLU)** | **Natural Language Generation (NLG)** |
| **Context Direction** | **Bidirectional** (left + right) | **Causal / Unidirectional** (left-to-right only) |
| **Attention Mechanism** | Unmasked bidirectional self-attention | **Masked (causal) self-attention** |
| **Pretraining Objective** | Masked Language Modeling (MLM) + NSP | Next-Token Prediction (Causal LM) |
| **Typical Output** | Contextual embeddings / `[CLS]` classification | Next-token probability distribution |
| **Common Tasks** | Classification, Sentiment, NER, Search | Chatbots, Text/Code generation, QA |

---

## 5. Visual Attention Flow Comparison

```
BERT (Bidirectional Self-Attention — sees left AND right):
   [ I ] <──> [ love ] <──> [ AI ] <──> [ technology ]

GPT (Masked Causal Self-Attention — sees ONLY left):
   [ I ] ──> [ love ] ──> [ AI ] ──> (predicts next token...)
```

---

## 6. Other Important Transformer Families

| Model | Transformer Type | Primary Purpose |
| :--- | :--- | :--- |
| **BERT** | Encoder-only | Language understanding & classification |
| **RoBERTa** | Encoder-only | Optimized BERT pretraining (larger data, dynamic masking, no NSP) |
| **GPT** | Decoder-only | Autoregressive text generation & prompting |
| **T5** | **Encoder-Decoder** | Unified text-to-text tasks (translation, summarization) |
| **BART** | **Encoder-Decoder** | Text denoising, summarization, and generation |

---

## 7. Advantages & Limitations

### BERT
| Advantages | Limitations |
| :--- | :--- |
| Rich bidirectional contextual representation | Not built for open-ended autoregressive text generation |
| Excels at classification, tagging, and retrieval | Typically needs task-specific fine-tuning heads |

### GPT
| Advantages | Limitations |
| :--- | :--- |
| Produces highly fluent, coherent long text | Prone to factual hallucinations without retrieval grounding |
| Solves diverse tasks zero/few-shot via prompting | High compute/memory cost; sequential token-by-token generation at inference |

---

## 8. Quick Revision Sheet

- **BERT (Google, 2018):** **Encoder-only**, **Bidirectional** self-attention, trained via **MLM (`[MASK]`) + NSP**, dominates **understanding** tasks.
- **GPT (OpenAI):** **Decoder-only**, **Causal left-to-right** masked self-attention, trained via **Next-Token Prediction**, dominates **generation & chat** tasks.
- **Encoder-Decoder Models (T5, BART):** Combine both halves for sequence-to-sequence tasks like translation and summarization.

---

## 9. Practice Questions (With Answers)

### Conceptual Questions
1. **Why is BERT called bidirectional?**  
   *Answer:* Because its Encoder self-attention allows every token to attend simultaneously to words **both to its left and to its right** when forming contextual representations.
2. **What is Masked Language Modeling (MLM)?**  
   *Answer:* A self-supervised pretraining objective where a random subset of input tokens ($15\%$) is masked (`[MASK]`) and the model learns to predict the original missing words using surrounding bidirectional context.
3. **Why does GPT use causal masking?**  
   *Answer:* To prevent any token position $t$ from seeing future tokens ($> t$) during parallel training, enforcing **left-to-right autoregressive generation**.

### Practical Question
**Consider the sentence: `"The weather is very [MASK] today."` Which model is naturally suited to predict the missing word using both left and right context: BERT or GPT?**  
*Answer:* **BERT** — because BERT uses bidirectional self-attention and Masked Language Modeling (`[MASK]`), allowing it to inspect both `"The weather is very"` (left) and `"today."` (right) simultaneously to infer words like `"pleasant"`, `"cold"`, or `"humid"`.
