# Topic 10: Sequence-to-Sequence (Seq2Seq) Models

> **Topic 10 of 11** $\cdot$ **High Exam & Interview Importance**

---

## 1. ELI5 — Understand the Idea

Imagine translating a sentence from English to French:
- **English:** `"I love programming."` ($3$ words)
- **French:** `"J'aime programmer."` ($2$ words)

Notice that the input and output sequences can have **different lengths** and **different word orders**. A **Sequence-to-Sequence (Seq2Seq)** model takes an input sequence of length $T_x$ and converts it into a corresponding target output sequence of length $T_y$.

---

## 2. Why Do We Need Seq2Seq?

Traditional networks expect fixed-size inputs and fixed-size outputs. Seq2Seq architectures handle variable-length sequence-to-sequence mappings cleanly across many real-world NLP tasks:
- **Machine Translation:** English sentence $\to$ French / Hindi sentence
- **Text Summarization:** Long article $\to$ Concise headline summary
- **Chatbots / Dialogue:** User prompt $\to$ Assistant reply
- **Speech Recognition:** Variable-length audio sequence $\to$ Text transcript

---

## 3. Architecture of Seq2Seq (Encoder–Decoder)

```
Input: "I" ─> "love" ─> "AI"  ══> [ Context Vector (h_T) ] ══> "<SOS>" ─> "J'aime" ─> "l'IA" ─> "<EOS>"
         ( ENCODER )                                                      ( DECODER )
```

### A. Encoder
Reads the input sequence token by token and compresses its meaning into a **Context Vector** (its final hidden state $h_T$ in a basic Seq2Seq model):

$$
h_t = f(x_t, h_{t-1}), \qquad \text{Context} = h_T
$$

- $x_t$: Input token at timestep $t$
- $h_{t-1}$: Previous encoder hidden state
- $h_T$: Final encoder hidden state serving as the context vector

### B. Decoder
Initialized with the Context Vector, the Decoder generates target tokens one step at a time until emitting `<EOS>`:

$$
s_t = f(y_{t-1}, s_{t-1}, \text{Context})
$$

$$
P(y_t) = \text{Softmax}(W s_t + b)
$$

- $s_t$: Decoder hidden state at step $t$
- $y_{t-1}$: Previous target output token
- $\text{Context}$: Representation passed from the Encoder

---

## 4. Step-by-Step Working (`"I love AI"` $\to$ `"J'aime l'IA"`)

1. **Input Sequence:** Feed tokens `["I", "love", "AI"]` sequentially into the Encoder.
2. **Encoder Pass:** Updates hidden states $h_1 \to h_2 \to h_3$.
3. **Context Vector:** Transfers $h_3$ from Encoder to Decoder.
4. **Decoder Pass:** Starts with `<SOS>` and predicts `"J'aime"` $\to$ feeds `"J'aime"` back in $\to$ predicts `"l'IA"` $\to$ predicts `<EOS>`.
5. **Output Sequence:** Emits `["J'aime", "l'IA"]`.

---

## 5. Key Concepts in Seq2Seq

### 1. Start Token (`<SOS>`) & End Token (`<EOS>`)
- **`<SOS>` (Start-of-Sequence):** Special token fed at step 1 to trigger Decoder generation.
- **`<EOS>` (End-of-Sequence):** Special token emitted by the Decoder to signal that generation is complete.

### 2. Teacher Forcing (During Training)
During training, instead of feeding the Decoder's own (possibly wrong) previous prediction $\hat{y}_{t-1}$ into the next step, **Teacher Forcing** feeds the **ground-truth previous word $y_{t-1}^*$**!

*Target sentence:* `"I love AI"`

| Step | Decoder Input (Teacher Forcing) | Target Output |
| :---: | :---: | :---: |
| $1$ | `<SOS>` | `I` |
| $2$ | `I` | `love` |
| $3$ | `love` | `AI` |
| $4$ | `AI` | `<EOS>` |

- **Benefit:** Prevents early mistakes from derailing the rest of the sentence, accelerating and stabilizing training.
- **Note:** Creates a train-test gap called **exposure bias** (since ground truth isn't available at inference time).

### 3. Attention in Seq2Seq (Fixing the Bottleneck)
Basic Seq2Seq squeezes the *entire* source sentence into one fixed-size vector $h_T$, causing long sentences to lose information. Adding **Attention** lets the Decoder compute a fresh, step-specific context vector $\text{Context}_t$ by weighting **all** encoder hidden states $\{h_i\}$:

$$
\text{Context}_t = \sum_{i} \alpha_{t,i}\, h_i
$$

- $h_i$: Encoder hidden state at input word $i$
- $\alpha_{t,i}$: Attention weight assigned to input word $i$ while decoding output step $t$

---

## 6. Evolution of Seq2Seq Architectures

| Architecture Variant | Description |
| :--- | :--- |
| **1. RNN-based Seq2Seq** | Vanilla RNN Encoder + Decoder (struggles on long inputs) |
| **2. LSTM / GRU-based Seq2Seq** | Uses gated memory cells to capture longer source-target dependencies |
| **3. Attention-based Seq2Seq** | Bi-LSTM Encoder + Decoder with dynamic alignment weights $\alpha_{t,i}$ |
| **4. Transformer-based Seq2Seq** | Uses Self-Attention & Cross-Attention (T5, BART, mBART) with full parallel training |

---

## 7. Applications, Advantages & Limitations

### Real-World Applications
| Application | Input Sequence | Output Sequence |
| :--- | :--- | :--- |
| **Machine Translation** | English sentence | French / Hindi sentence |
| **Text Summarization** | Long news document | Concise multi-sentence summary |
| **Chatbots** | User message + history | Conversational reply |
| **Speech Recognition** | Audio spectrogram frames | Transcribed text |
| **Text / Code Generation** | Natural language prompt | Generated prose or code |

### Advantages & Limitations

| Advantages | Limitations |
| :--- | :--- |
| Cleanly maps variable-length input ($T_x$) to variable-length output ($T_y$) | Fixed context vector bottleneck loses info in long inputs (without Attention) |
| Supports end-to-end training across diverse sequence tasks | Recurrent Seq2Seq processes tokens sequentially (slow training) |
| Works seamlessly with Attention and Transformers | Error accumulation during autoregressive decoding (exposure bias) |

---

## 8. Quick Revision Sheet

- **Seq2Seq** = **Encoder** (reads input $\to$ context vector) + **Decoder** (context vector $\to$ output sequence).
- **`<SOS>`** starts decoding; **`<EOS>`** stops decoding.
- **Teacher Forcing:** Feeds true previous output token into Decoder during training for faster, stable convergence.
- **Context Vector Bottleneck:** Fixed $h_T$ degrades on long sentences $\implies$ solved by **Attention** ($\text{Context}_t = \sum_i \alpha_{t,i} h_i$).

---

## 9. Practice Questions (With Answers)

### Conceptual Questions
1. **What is the role of an encoder in Seq2Seq?**  
   *Answer:* It reads the variable-length input sequence step by step and encodes its semantic information into hidden states / a context representation passed to the decoder.
2. **What is Teacher Forcing?**  
   *Answer:* A training strategy where the **ground-truth previous output token** (rather than the model's own prediction) is fed as input to the decoder at the next timestep to speed up convergence.
3. **Why is Attention useful in traditional Seq2Seq models?**  
   *Answer:* It prevents information loss from compressing long inputs into one fixed vector by letting the decoder **dynamically attend to all encoder hidden states** at each output step.

### Practical Question
**A decoder generates the sentence `"Deep Learning is powerful."` Assuming each word is one token, how many output tokens does it generate before the `<EOS>` token?**  
*Answer:* The words are `["Deep", "Learning", "is", "powerful"]` $\implies$ **$\boxed{4}$ word tokens** before `<EOS>` *(followed by `<EOS>` as the $5\text{th}$ emitted step to terminate decoding)*.
