# Topic 08: BERT & GPT Overview

---

## 1. Simple Explanation

### ELI5 Intuition
The original Transformer had two halves—an **Encoder** (reader/comprehender) and a **Decoder** (writer/generator). Two famous model families took *only one half* each and scaled it massively:
- **BERT (Encoder-Only — The Detective / Fill-in-the-Blank Expert):** Reads a whole sentence **from both directions at once** (left AND right) to solve *"The cat sat on the `[MASK]`"*! Because it sees full surrounding context, BERT is phenomenal at **understanding, classifying, and answering questions**—but terrible at writing stories from left to right.
- **GPT (Decoder-Only — The Autoregressive Storyteller):** Only peeks at **previous words (left-to-right)** to predict *"What comes next?"* Because it strictly generates token by token, GPT is phenomenal at **writing code, chatting, summarizing, and open-ended generation**!

### Technical Explanation
Both **BERT** (Devlin et al., 2018) and **GPT** (Radford et al., 2018–2023+) follow the **Pretraining + Adaptation** paradigm: pretrain a large Transformer self-supervised on unlabeled internet text (no manual labels needed!), then adapt to downstream tasks. Their fundamental divide lies in **attention masking** and **pretraining objectives**:
- **BERT:** **Bidirectional Transformer Encoder** trained with **Masked Language Modeling (MLM)** + **Next Sentence Prediction (NSP)**.
- **GPT:** **Unidirectional (Causal) Transformer Decoder** trained with **Causal Language Modeling (CLM / Next-Token Prediction)**.

---

## 2. Real-World Intuition & Examples

- **When to Use BERT-Style Models (DistilBERT, RoBERTa):** Fast, cheap enterprise **spam filters**, **sentiment classifiers**, **search query ranking (Google Search)**, and **Named Entity Recognition** where you don't need generative prose.
- **When to Use GPT-Style Models (GPT-4, LLaMA, Claude, Gemini):** **Chatbots**, **coding assistants**, **essay/report drafting**, and **zero-shot reasoning** via prompting—because practically *any* NLP task can be phrased as *"Complete this text prompt!"*

---

## 3. Deep Architecture & Pretraining Objectives

### A. BERT (Bidirectional Encoder Representations from Transformers)
- **Architecture:** Stack of Transformer **Encoder** layers (unmasked bidirectional self-attention: every token attends to all tokens left & right).
  - *BERT-Base:* $12$ layers, $d=768$, $12$ heads ($\approx 110\text{M}$ params).
  - *BERT-Large:* $24$ layers, $d=1024$, $16$ heads ($\approx 340\text{M}$ params).
- **Special Tokens:**
  - **`[CLS]`** (prepended at index 0): Its final vector representation summarizes the whole input for classification!
  - **`[SEP]`**: Separates two paired sentences (e.g., Question `[SEP]` Context).
- **Pretraining Objective 1 — Masked Language Modeling (MLM, 15% tokens):**
  Randomly pick $15\%$ of tokens to predict:
  - $80\%$ replaced with **`[MASK]`** (e.g., *"My dog is `[MASK]`"* $\to$ *"cute"*)
  - $10\%$ replaced with a **random word**
  - $10\%$ kept **unchanged**
  *(Why the 80/10/10 split? So BERT never knows which unmasked word is real vs noisy, and doesn't collapse at fine-tuning when `[MASK]` never appears!)*
- **Pretraining Objective 2 — Next Sentence Prediction (NSP):**
  Binary classification on `[CLS]` predicting whether Sentence B naturally follows Sentence A (`IsNext` vs `NotNext`, 50/50 split). *(Later papers like RoBERTa dropped NSP and improved performance).*

---

### B. GPT (Generative Pre-trained Transformer)
- **Architecture:** Stack of Transformer **Decoder** blocks (with **Causal Masked Self-Attention**, and no cross-attention since there is no encoder).
- **Pretraining Objective — Causal Language Modeling (CLM / Autoregressive):**
  Predict the next token $x_t$ conditioned strictly on past tokens $(x_1, \dots, x_{t-1})$:
  $$\mathcal{L}_{\text{CLM}} = - \sum_{t=1}^{T} \log P(x_t \mid x_1, x_2, \dots, x_{t-1}; \theta)$$
- **Adaptation Evolution (GPT-1 $\to$ GPT-3/4):**
  - *GPT-1:* Pretrain $\to$ Supervised Fine-Tuning (add linear head).
  - *GPT-2 / GPT-3:* **Zero-Shot & Few-Shot In-Context Learning**—no gradient updates required! Just provide task instructions + examples in the prompt and let next-token prediction solve the task.
  - *InstructGPT / ChatGPT:* Adds **SFT (Supervised Fine-Tuning)** + **RLHF (Reinforcement Learning from Human Feedback)** to align responses with helpfulness and safety.

---

### C. BERT vs. GPT vs. T5 Comparison Matrix (Exam Favorite!)

| Feature | **BERT** | **GPT** | **T5 / BART** |
| :--- | :--- | :--- | :--- |
| **Transformer Component** | **Encoder-Only** | **Decoder-Only** | **Encoder-Decoder** |
| **Attention Masking** | **Bidirectional** (sees left & right) | **Causal / Unidirectional** (sees left only) | Bidirectional Encoder + Causal Decoder |
| **Pretraining Objective** | **MLM** (fill blanks) + NSP | **CLM** (next-token prediction) | Span corruption / Denoising |
| **Core Strength** | **NLU:** Classification, NER, Extractive QA | **NLG:** Open generation, Chat, Reasoning, Code | **Seq2Seq:** Translation, Summarization |
| **How Adapted Downstream** | Usually fine-tuned (`[CLS]` head) | Prompting (Zero/Few-shot), LoRA, SFT+RLHF | Prompt-prefix fine-tuning |

---

## 4. Worked Walkthrough: BERT vs. GPT Processing the Same Sentence

Sentence: **`"The bank of the river"`**

1. **How BERT Sees `"bank"`:**
   - Input fed: `["[CLS]", "The", "[MASK]", "of", "the", "river", "[SEP]"]`
   - Attention links `[MASK]` simultaneously to `"The"`, `"of"`, and **`"river"`** on the right!
   - Prediction from both sides instantly resolves `"bank"` / river semantics.

2. **How GPT Sees `"bank"`:**
   - At position 2, Causal Mask blocks `"of"`, `"the"`, `"river"`.
   - GPT must predict token 3 from `["The", "bank"]` alone—it only knows `"river"` *after* reading up to position 5 (`"The bank of the river ..."` $\to$ predicts `"overflowed"`).

```python
# Conceptual HuggingFace usage contrast
# BERT -> Extracts contextual embeddings / classification logits
# inputs = bert_tokenizer("I loved this movie!", return_tensors="pt")
# logits = bert_classifier(**inputs).logits  # Uses [CLS] representation

# GPT -> Autoregressive next-token generation loop
# prompt = gpt_tokenizer("Deep learning transformers are", return_tensors="pt")
# output_ids = gpt_model.generate(**prompt, max_new_tokens=30)
```

---

## 5. Quick Revision Bullets

* **Encoder-Only = BERT:** **Bidirectional** context via **Masked LM** (`80% [MASK] / 10% random / 10% same`) + `[CLS]` token; ideal for **classification, NER, search**.
* **Decoder-Only = GPT:** **Causal (left-to-right)** masked self-attention via **Next-Token Prediction**; ideal for **text generation, chatbots, zero/few-shot prompting**.
* **Why BERT Can't Easily Generate Free Text:** BERT isn't trained with causal masking—it expects right-hand context simultaneously and has no natural left-to-right next-token distribution.
* **Pretrain + Fine-Tune Paradigm:** Unlabeled massive text pretraining teaches grammar & world knowledge once; cheap task adaptation transfers it everywhere.
