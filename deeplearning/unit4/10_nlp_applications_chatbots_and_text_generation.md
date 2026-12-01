# Topic 10: NLP Applications II — Chatbots & Text Generation

---

## 1. Simple Explanation

### ELI5 Intuition
- **Text Generation:** Think of your phone's keyboard autocomplete on steroids—given a starting prompt (*"Once upon a time..."*), the AI predicts probabilities for the next word, picks one, glues it onto the sentence, and repeats thousands of times to write stories, essays, or Python code!
- **Chatbots:** A conversational loop built around text understanding + generation. Early chatbots just followed **rigid decision trees** (like pressing 1 for Billing on a phone menu); modern chatbots use **Generative LLMs + Retrieval (RAG)** to hold fluid, knowledgeable, multi-turn conversations.

### Technical Explanation
**Autoregressive Text Generation** models the joint probability of a token sequence $Y = (y_1, \dots, y_T)$ conditioned on prompt/context $X$ via the **Chain Rule of Probability**:

$$P(Y \mid X) = \prod_{t=1}^{T} P(y_t \mid y_1, \dots, y_{t-1}, X; \theta)$$

At each step, a **Causal Decoder Transformer (GPT / LLaMA)** outputs raw logits $z \in \mathbb{R}^{|V|}$ over the vocabulary, and a **Decoding Strategy** converts those logits into the next chosen token $y_t$.

---

## 2. Evolution of Chatbot Architectures

| Generation | Mechanism | Strengths | Weaknesses |
| :--- | :--- | :--- | :--- |
| **1. Rule-Based / Pattern Matching** | Regex, ELIZA templates, Finite-State flowcharts | $100\%$ predictable, deterministic, zero hallucination | Brittle; fails on slightly rephrased queries |
| **2. Retrieval-Based (IR / Intent + NLU)** | Embeds query (BERT), retrieves best scripted reply from KB | Safe, grammatically clean, domain-bounded | Cannot synthesize novel answers or handle open chatter |
| **3. Generative (Seq2Seq / LLM)** | Autoregressive Transformer generates tokens dynamically | Fluent, creative, handles arbitrary unseen queries | **Hallucinations**, high compute cost, stale pretraining cutoff |
| **4. RAG (Retrieval-Augmented Generation)** | Searches vector DB for live docs $\to$ injects into LLM prompt | Grounded in **live factual sources**, cites evidence, reduces hallucination | Latency of retrieval step + sensitive to retrieval quality |

> **Must-Remember Architecture Pattern (Modern Enterprise Chatbots):**  
> Modern production chatbots combine **RAG + Causal LLM + Conversation Memory + Safety Guardrails** (and **RLHF** alignment during training so the bot stays helpful, honest, and harmless).

---

## 3. Text Generation Decoding Strategies (Huge Exam & Interview Topic!)

Once the Transformer outputs logits $z_i$ at step $t$, *how* we sample the next token dramatically alters coherence vs creativity:

### A. Deterministic Decoding (Search-Based)
1. **Greedy Search:** Picks $\arg\max_i P(y_t = i \mid y_{<t})$ every step.
   - *Flaw:* Generic, repetitive loops (*"I don't know. I don't know. I don't know."*).
2. **Beam Search ($B$ hypotheses):** Tracks top-$B$ cumulative log-prob sequences.
   - *Use Case:* Great for **bounded tasks** (Translation, Summarization), **poor for open-ended chat/stories** (still produces bland, repetitive text).

### B. Stochastic Decoding (Sampling-Based — Used in LLMs!)
1. **Temperature Scaling ($T$):** Divides logits by $T > 0$ inside Softmax before sampling:
   $$P_i = \frac{\exp(z_i / T)}{\sum_{j} \exp(z_j / T)}$$
   - **$T \to 0$ (e.g., $0.1$):** Sharpens distribution $\to$ deterministic, factual, safe (good for code/math).
   - **$T = 1.0$:** Unmodified model probabilities.
   - **$T > 1.0$ (e.g., $1.5$):** Flattens distribution $\to$ creative/diverse, higher risk of nonsense!

2. **Top-$k$ Sampling:** Restricts sampling strictly to the **$k$ most likely tokens** (e.g., $k = 50$), zeroing out the long tail of gibberish words and re-normalizing probabilities.
   - *Flaw:* $k$ is static! When the model is confident (`"New ___"` $\to$ `"York"` has $95\%$), $k=50$ still lets 49 bad tokens compete; when uncertain, $k=50$ cuts off valid alternatives.

3. **Top-$p$ (Nucleus) Sampling (Holtzman et al., 2019 — Industry Standard!):**
   Dynamically picks the **smallest set of top tokens whose cumulative probability $\ge p$** (e.g., $p = 0.9$):
   $$\sum_{w \in V^{(p)}} P(w \mid y_{<t}) \ge p$$
   - Adapts automatically! Narrow distribution $\implies$ keeps only 1–3 safe tokens; flat uncertain distribution $\implies$ keeps dozens of valid creative tokens.

4. **Repetition Penalty / KV Caching (Speed Optimization):**
   - **Repetition Penalty:** Downscales logits of already-generated tokens to prevent infinite text loops.
   - **KV Cache:** At step $t$, caches previously computed $K, V$ attention vectors for tokens $1 \dots t-1$ so inference takes **$O(t)$ per token instead of $O(t^2)$ recomputation!**

### C. Perplexity (Standard Intrinsic Metric for Text Generation / LMs)
Measures how "surprised" a language model is by true test text (**lower is better**):

$$\text{PPL}(W) = \exp\!\left( -\frac{1}{N} \sum_{t=1}^{N} \log P(w_t \mid w_{<t}) \right)$$

*(Intuition: A perplexity of $15$ means the model is roughly as uncertain at each word as choosing uniformly among $15$ candidates).*

---

## 4. Step-by-Step Worked Examples

### Example 1: Top-$k$ ($k=2$) vs. Top-$p$ ($p=0.85$) on Sorted Tokens
Suppose next-token probabilities sorted descending are:
`[("Paris": 0.60), ("London": 0.20), ("Berlin": 0.10), ("Rome": 0.06), ("banana": 0.04)]`

- **Greedy:** Always picks **`"Paris"`**.
- **Top-$k$ ($k=2$):** Keeps top 2: `{"Paris": 0.60, "London": 0.20}`, re-normalizes:
  $$P(\text{Paris}) = \frac{0.60}{0.80} = \mathbf{0.75}, \qquad P(\text{London}) = \frac{0.20}{0.80} = \mathbf{0.25}$$
- **Top-$p$ ($p=0.85$):** Accumulate until sum $\ge 0.85$:
  - `Paris`: $0.60 < 0.85$
  - `+ London`: $0.60 + 0.20 = 0.80 < 0.85$
  - `+ Berlin`: $0.60 + 0.20 + 0.10 = \mathbf{0.90} \ge 0.85$ $\implies$ STOP!
  Keeps **3 tokens** `{"Paris", "London", "Berlin"}` (normalizing by $0.90$), smoothly trimming `"Rome"` and `"banana"`.

### Example 2: Temperature Scaling Effect in PyTorch
```python
import torch
import torch.nn.functional as F

logits = torch.tensor([4.0, 2.0, 0.5])  # Raw scores for 3 vocab tokens

for T in [0.2, 1.0, 2.0]:
    probs = F.softmax(logits / T, dim=-1)
    print(f"T={T}: {probs.tolist()}")
# T=0.2 (Sharp/Factual): [0.99995, 0.00005, 0.00000]
# T=1.0 (Balanced):      [0.858,   0.116,   0.026]
# T=2.0 (Flat/Creative): [0.648,   0.238,   0.113]
```

---

## 5. Quick Revision Bullets

* **Autoregressive Generation:** Models $P(y_1 \dots y_T) = \prod_t P(y_t \mid y_{<t})$ using **Causal Decoder Transformers**.
* **Chatbot Evolution:** Rule-Based $\to$ Retrieval-Based $\to$ Generative LLM $\to$ **RAG (Retrieval-Augmented Generation)** to stop hallucinations with live grounded sources.
* **Best Sampling Combo in LLMs:** **Temperature ($T \approx 0.7$) + Top-$p$ Nucleus Sampling ($p \approx 0.9$)**—dynamically adapts candidate pool size without cutting valid words.
* **KV Cache:** Stores past Keys & Values during autoregressive generation to speed up decoding dramatically.
* **Perplexity (PPL):** Exponentiated average negative log-likelihood ($\exp(\text{CrossEntropyLoss})$); **lower perplexity = better language model**.
