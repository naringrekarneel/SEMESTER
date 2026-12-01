# Topic 06: Prompt Engineering Basics

> **Topic 6 of 12** $\cdot$ **High Practical & Interview Importance**

---

## 1. What Is Prompt Engineering? (ELI5 Intuition)

Compare two instructions given to a friend:
- **Poor instruction:** *"Explain computers."*
- **Well-engineered instruction:** *"Explain how computers work in simple language with one real-world example."*

The second instruction produces a far clearer, more useful answer. **Prompt Engineering** is the practice of designing, structuring, and refining instructions (prompts) given to an LLM to reliably obtain accurate, relevant, and properly formatted outputs.

> **Simple Rule:** $\text{Better Instructions} \longrightarrow \text{Better Outputs}$

---

## 2. Five Building Blocks of a Strong Prompt

| Component | Purpose | Example |
| :--- | :--- | :--- |
| **1. Role** | Assigns an expert persona or perspective | *"Act as an experienced Python teacher."* |
| **2. Task** | States the exact action to perform | *"Teach me Python `for` and `while` loops."* |
| **3. Context** | Supplies background about user or goal | *"I am a complete beginner with zero coding experience."* |
| **4. Constraints** | Sets length, tone, or scope boundaries | *"Use plain English and avoid advanced OOP jargon."* |
| **5. Output Format** | Specifies exact structure of the reply | *"Provide step-by-step explanations, 2 code examples, and a 3-question quiz."* |

---

## 3. Core Prompting Techniques (Exam & Interview Classics!)

### A. Zero-Shot Prompting
Gives the model a task **with zero examples**, relying purely on its pretraining.
- *Prompt:* `"Classify this review as Positive or Negative: 'The movie was amazing!'"`
- *Output:* `"Positive"`

### B. One-Shot Prompting
Gives **exactly one example** to demonstrate the expected pattern/format.
- *Prompt:*
  ```text
  Review: The food was delicious. -> Sentiment: Positive
  Review: The service was terrible. -> Sentiment:
  ```
- *Output:* `"Negative"`

### C. Few-Shot Prompting
Gives **two or more examples** in the prompt so the model learns the pattern via in-context learning.

| Technique | Examples Provided |
| :--- | :---: |
| **Zero-Shot** | $0$ |
| **One-Shot** | $1$ |
| **Few-Shot** | $2$ or more |

### D. Chain-of-Thought (CoT) Prompting
Explicitly encourages the model to reason **step by step** before emitting the final answer—dramatically boosting math, logic, and multi-step accuracy.
- *Prompt:* `"Solve step by step: A shop sells 3 pens for ₹30. What is the price of 7 pens?"`
- *Model Reasoning:* `3 pens = ₹30 -> 1 pen = ₹10 -> 7 pens = ₹70`

### E. Role-Based, Contextual & Instruction-Based Prompting
- **Role-Based:** *"Act as a cybersecurity expert and explain SQL injection to a beginner."*
- **Contextual:** *"I am preparing for a BTech CS exam; explain neural networks in a 10-mark answer format."*
- **Instruction-Based:** *"Summarize this article in exactly 5 bullet points using simple English."*

---

## 4. Advanced Workflow Techniques

- **Prompt Chaining:** Breaks a complex pipeline into sequential prompts where output $N$ feeds into prompt $N+1$ (e.g., `Prompt 1: Research facts -> Prompt 2: Analyze Pros/Cons -> Prompt 3: Draft final report`).
- **Iterative Prompting:** Refining a vague prompt over multiple passes based on output quality (`"Explain AI"` $\to$ `"Explain AI to a beginner using 3 real-world examples and a summary"`).
- **Structured Output Prompting:** Enforces machine-readable outputs like JSON, CSV, or Markdown tables:
  ```json
  { "name": "Rahul", "age": 21, "marks": 85 }
  ```
- **Constraint-Based Prompting:** Enforces strict limits (`"Explain ML in under 100 words without math"`).

---

## 5. Key LLM Generation Parameters

| Parameter | Meaning | Effect |
| :--- | :--- | :--- |
| **Temperature ($T$)** | Scales softmax randomness | Low ($0.1$) $\to$ deterministic/factual; High ($1.0$) $\to$ creative/varied |
| **Top-$K$** | Limits sampling to top $K$ highest-probability tokens | Cuts long-tail nonsense |
| **Top-$P$ (Nucleus)** | Samples from smallest token set whose cumulative probability $\ge P$ | Adaptive candidate pool |
| **Max Tokens** | Hard ceiling on output response length | Prevents overly long / runaway outputs |

---

## 6. Applications, Advantages & Limitations

- **Applications:** Education (quizzes & notes), Software Engineering (code generation & debugging), Customer Support (context-aware chatbots), Business Analytics (report drafting & summarization).

| Advantages | Limitations |
| :--- | :--- |
| Improves accuracy & relevance without retraining weights | Poorly phrased prompts yield weak outputs |
| Saves development time & enables rapid prototyping | Does **not** eliminate **hallucinations** |
| Enforces clean structured formats (JSON, tables) | Optimal prompts can vary across different LLM families |

---

## 7. Quick Revision Sheet

- **Prompt Engineering:** Crafting structured instructions (**Role + Task + Context + Constraints + Output Format**) to guide LLM behavior.
- **Zero-Shot ($0$ examples)** vs **One-Shot ($1$ example)** vs **Few-Shot ($2+$ examples)**.
- **Chain-of-Thought (CoT):** Step-by-step reasoning before final answer.
- **Prompt Chaining:** Multi-step pipeline splitting complex workflows across prompts.
- **Temperature:** Controls generation randomness (low = deterministic, high = creative).

---

## 8. Practice Questions (With Answers)

### Conceptual Questions
1. **Which prompting technique provides no examples?**  
   *Answer:* **Zero-Shot Prompting**.
2. **Providing multiple examples to guide an LLM is called?**  
   *Answer:* **Few-Shot Prompting**.
3. **Which parameter controls randomness in generated responses?**  
   *Answer:* **Temperature**.

### Practical Problem (Q4)
**Write a prompt asking an AI to act as a Python teacher and teach loops to a complete beginner, including Role, Task, Context, Constraints, and Output Format:**

> **Model Prompt:**  
> *"Act as an experienced Python programming teacher (**Role**). Teach me how `for` and `while` loops work in Python (**Task**). I am a complete beginner with zero prior coding experience (**Context**). Use simple everyday language, keep the explanation under 300 words, and avoid advanced topics like list comprehensions or decorators (**Constraints**). Format your response with a brief analogy, 2 commented code examples, and a 3-question quick check (**Output Format**)."*
