# Topic 11: Applications in NLP

> **Topic 11 of 11** $\cdot$ **Final Topic of Sequence Models and Transformers**

---

## Overview

In this final module, we apply RNNs, LSTMs, GRUs, Attention, BERT, and GPT to four foundational real-world Natural Language Processing (NLP) tasks:
1. **Text Classification**
2. **Sentiment Analysis**
3. **Chatbots**
4. **Text Generation**

---

## 1. Text Classification

### ELI5 — Understand the Idea
Imagine receiving an email: *"Congratulations! You've won a free iPhone. Click here to claim."*  
An AI reads the message, extracts contextual cues, and automatically assigns it to a folder: **`SPAM`** or **`Not Spam`**.

> **Exam Definition:**  
> **Text Classification** is the supervised NLP task of assigning predefined categories or labels to variable-length text documents (**Many-to-One** sequence task).

### Processing Pipeline
```
Input Text ("You've won a free prize!")
       │
       ▼
[ Preprocessing ]     ---> Tokenization (WordPiece / BPE), normalization, padding
       │
       ▼
[ Feature Encoding ]  ---> Word embeddings + RNN / LSTM / BERT contextual vector
       │
       ▼
[ Classifier Head ]   ---> Linear Layer + Softmax / Sigmoid
       │
       ▼
Predicted Label: SPAM
```

### Types of Text Classification
| Type | Output Activation | Example |
| :--- | :--- | :--- |
| **Binary Classification** | Sigmoid (1 output) | `Spam` vs `Not Spam` |
| **Multi-Class Classification** | Softmax ($K$ mutually exclusive classes) | `Sports` / `Politics` / `Technology` |
| **Multi-Label Classification** | Sigmoid per tag (overlapping labels allowed) | Article tagged **both** `Politics` AND `Economy` |

### Mathematical Representation (Softmax)

$$
P(y = i \mid x) = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
$$

- $x$: Input text representation vector (e.g., BERT `[CLS]` or final Bi-LSTM state)
- $z_i$: Raw logit score for class $i$
- $P(y = i \mid x)$: Predicted probability of class $i$ (class with highest probability wins)

**Applications:** Email spam filtering, News categorization, Document routing, Topic detection, Support ticket triage.

---

## 2. Sentiment Analysis

### ELI5 — Understand the Idea
Consider an online product review: *"This phone has an amazing camera, **but** its battery is terrible."*  
**Sentiment Analysis** is a specialized form of text classification that detects the **emotional tone, polarity, or opinion** expressed toward entities in text.

### Example Output
- Input: `"The movie was absolutely fantastic!"`
- Predicted probabilities: **Positive ($92\%$)**, Neutral ($5\%$), Negative ($3\%$).

### Types of Sentiment Analysis
1. **Binary Sentiment:** `Positive` or `Negative`
2. **Three-Class Sentiment:** `Positive`, `Negative`, or `Neutral`
3. **Fine-Grained Sentiment:** `Very Positive`, `Positive`, `Neutral`, `Negative`, `Very Negative` ($1\text{--}5$ star ratings)
4. **Aspect-Based Sentiment Analysis (ABSA):** Extracts separate sentiments for specific product attributes:
   - `"The camera is excellent, but the battery is poor."` $\implies$ **Camera: Positive**, **Battery: Negative**

**Models Used:** RNN, LSTM, GRU, **BERT** (excels at negation like *"not bad"* and sarcasm via bidirectional attention), and Transformer LLMs.

**Applications:** E-commerce review mining, Social media monitoring, Brand reputation tracking, Financial news sentiment.

> **Important Distinction:** Text Classification is the **broader parent task**; Sentiment Analysis is a **specific type** of text classification focused on opinion/emotion.

---

## 3. Chatbots

### ELI5 — Understand the Idea
You ask a support bot: *"How can I reset my password?"* The bot parses your intent and replies naturally. **Chatbots** interact with humans in natural language using NLP + sequence models.

### Types of Chatbots

| Feature | **Rule-Based Chatbots** | **AI-Based Chatbots (LLMs / Transformers)** |
| :--- | :--- | :--- |
| **Mechanism** | Predefined scripts, regex, fixed flowcharts | Deep learning (RNN / Transformer / GPT + RAG) |
| **Flexibility** | Rigid; breaks on rephrased inputs | Understands intent, context, and unseen phrasing |
| **Examples** | Menu-driven support bots (`Hello -> Hi!`) | ChatGPT, Google Gemini, Claude |

### AI Chatbot Pipeline & Core Components
```
User Input ──> [ NLP Processing ] ──> [ Deep Model (Transformer / GPT) ] ──> Generated Reply
               (Intent + Entities      + Conversation Memory / RAG
                + History)
```

- **Intent Recognition:** Classifies *what* the user wants (`ResetPassword`, `TrackOrder`).
- **Entity Recognition (NER):** Extracts structured parameters (`dates`, `names`, `order_id`, `locations`).
- **Context Management:** Tracks multi-turn conversation history across prompts.
- **Response Generation:** Produces fluent, context-aware answers (often grounded via **RAG — Retrieval-Augmented Generation** to prevent hallucinations).

**Applications:** Customer support, Banking assistants, Tutoring systems, Healthcare triage, Virtual assistants.

---

## 4. Text Generation

### ELI5 — Understand the Idea
Type `"Artificial Intelligence will..."` and a trained language model continues: `"...transform the future of technology."` **Text Generation** automatically produces coherent new text token by token.

### How Autoregressive Generation Works
Most modern language models (GPT, LLaMA, Gemini) generate text **autoregressively**, predicting one token at a time using everything generated so far:

- Step 1: `"I love"` $\longrightarrow$ predicts `"Deep"`
- Step 2: `"I love Deep"` $\longrightarrow$ predicts `"Learning"`
- Step 3: `"I love Deep Learning"` $\longrightarrow$ predicts `"."`  
**Final Output:** `"I love Deep Learning."`

### Mathematical Representation (Chain Rule of Probability)

$$
P(x_1, x_2, \dots, x_T) = \prod_{t=1}^{T} P(x_t \mid x_1, \dots, x_{t-1})
$$

### Decoding / Sampling Strategies (Exam Classic!)

| Strategy | How It Selects the Next Token | Trade-Off |
| :--- | :--- | :--- |
| **Greedy Search** | Picks $\arg\max P(x_t \mid x_{<t})$ every step | Fast, deterministic, often repetitive/bland |
| **Beam Search** | Tracks top-$B$ highest cumulative probability sequences | Strong for translation & summarization |
| **Temperature ($T$)** | Scales logits via $P_i = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}$ | Low $T \to$ focused/factual; High $T \to$ creative/random |
| **Top-$k$ Sampling** | Samples only among the top $k$ highest-probability tokens | Cuts gibberish tail, but fixed $k$ ignores distribution shape |
| **Top-$p$ (Nucleus) Sampling** | Samples from smallest token set whose cumulative probability $\ge p$ | **Industry standard:** dynamically adapts candidate pool size |

**Applications:** Writing assistants, Story & creative writing, Email drafting, Code generation, Automatic summarization, Conversational AI.

---

## 5. Master Comparison of All Four NLP Applications

| Application | Sequence Topology | Typical Architecture | Primary Output | Example |
| :--- | :---: | :--- | :--- | :--- |
| **Text Classification** | Many-to-One ($T \to 1$) | **BERT** / Bi-LSTM | Category label | Spam detection |
| **Sentiment Analysis** | Many-to-One ($T \to 1$) | **BERT** / LSTM / GRU | Polarity / Emotion | Product review analysis |
| **Chatbots** | Multi-Turn Seq2Seq / Gen | **GPT** + RAG / Intent NLU | Dialogue reply | Customer support bot |
| **Text Generation** | Autoregressive ($1 \to T$) | **Decoder Transformer (GPT)** | Fluent token sequence | Code & story generation |

---

## 6. Quick Revision Sheet

- **Text Classification:** Assigns predefined category labels (`Binary`, `Multi-Class`, `Multi-Label`) using Softmax/Sigmoid.
- **Sentiment Analysis:** Specific branch of text classification detecting positive/negative/neutral polarity or **aspect-based** opinions.
- **Chatbots:** Evolved from rigid rule-based scripts to Transformer/LLM-based assistants using Intent, NER, Context Management, and RAG.
- **Text Generation:** Uses **autoregressive next-token prediction** $P(x_1 \dots x_T) = \prod_t P(x_t \mid x_{<t})$ paired with Greedy, Beam Search, Temperature, Top-$k$, or **Top-$p$ (Nucleus)** decoding.
- **BERT vs. GPT in NLP Apps:** **BERT** dominates understanding tasks (Classification, Sentiment, NER); **GPT** dominates generative tasks (Chatbots, Text/Code Generation).

---

## 7. Practice Questions (With Answers)

### Conceptual Questions
1. **How is Sentiment Analysis related to Text Classification?**  
   *Answer:* Text Classification is the general task of categorizing text into labels; Sentiment Analysis is a **specialized subset** focused specifically on identifying emotional polarity or opinions.
2. **Why is Top-$p$ (Nucleus) Sampling preferred over fixed Top-$k$ Sampling in modern text generation?**  
   *Answer:* Top-$p$ dynamically chooses the smallest set of tokens whose cumulative probability reaches $p$—keeping just 1–2 tokens when confident and expanding cleanly when uncertain—whereas fixed $k$ cannot adapt.
3. **Which Transformer family (BERT vs. GPT) is naturally suited for Email Spam Classification vs. Open-Ended Chatbot Generation?**  
   *Answer:* **BERT** (bidirectional encoder) for Email Spam Classification; **GPT** (causal decoder) for Open-Ended Chatbot Generation.

### Practical Question
**Given raw unnormalized logits $z = [2.0, 1.0, 0.0]$ for three sentiment classes (`Positive`, `Neutral`, `Negative`), compute the Softmax probabilities:**

$$
e^{2.0} \approx 7.389, \qquad e^{1.0} \approx 2.718, \qquad e^{0.0} = 1.000, \qquad \sum e^{z_j} \approx 11.107
$$

$$
P(\text{Positive}) = \frac{7.389}{11.107} \approx \boxed{0.665}, \quad
P(\text{Neutral}) = \frac{2.718}{11.107} \approx \boxed{0.245}, \quad
P(\text{Negative}) = \frac{1.000}{11.107} \approx \boxed{0.090}
$$
