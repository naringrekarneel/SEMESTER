# Topic 01: Recurrent Neural Networks (RNNs)

> **Topic 1 of 11** $\cdot$ **High Exam Importance**

---

## 1.1 ELI5 — What Is an RNN?

Imagine reading this sentence word by word:  
*"I love machine learning because **it** is very interesting."*

When you reach the word **"it"**, your brain remembers the earlier words (*"machine learning"*) to understand what **"it"** refers to. You never interpret each word in complete isolation—you carry context forward.

Traditional feedforward neural networks (MLPs) and standard CNNs do not maintain built-in memory across sequential steps. **Recurrent Neural Networks (RNNs)** solve this by adding a feedback loop across time:

> **Simple Formula:**  
> $\text{RNN} = \text{Neural Network} + \text{Memory (Hidden State)}$

An RNN processes sequential data **one step at a time** while carrying forward a summary of previous inputs inside its **hidden state ($h_t$)**.

---

## 1.2 Why Do We Need RNNs?

| Traditional (Tabular / Static) Data | Sequential Data |
| :--- | :--- |
| House area & rooms $\to$ price | Text sentences & paragraphs |
| Student test marks | Audio & speech waveforms |
| Single static image pixels | Stock price time series |
| Customer age | Video frame sequences |

In static data, inputs can be processed independently. In **sequential data, order determines meaning**:
- *"Dog bites man."*
- *"Man bites dog."*

Both sentences contain the exact same words, yet swapping their order completely flips the meaning! Standard fixed-size networks cannot handle variable-length sequences or temporal order naturally—RNNs are specifically built to capture sequential dependencies.

---

## 1.3 RNN Architecture & Components

An RNN has three core components at each timestep $t$:

| Component | Symbol | Meaning |
| :--- | :---: | :--- |
| **Input** | $x_t$ | Current element of the sequence at timestep $t$ |
| **Hidden State** | $h_t$ | Memory vector combining current input $x_t$ with past context $h_{t-1}$ |
| **Output** | $y_t$ | Prediction generated at timestep $t$ |

For the sentence *"I love AI"*:
- $t = 1 \implies x_1 = \text{"I"}$
- $t = 2 \implies x_2 = \text{"love"}$
- $t = 3 \implies x_3 = \text{"AI"}$

---

## 1.4 How Does an RNN Work? (Step-by-Step)

```
x1 ("I") ───> [ RNN Cell ] ───h1───> [ RNN Cell ] ───h2───> [ RNN Cell ] ───h3───> Output y3
                                          ▲                      ▲
                                     x2 ("love")             x3 ("AI")
```

1. **Receive the first input:** The network reads $x_1$ (`"I"`) along with initial state $h_0$ (typically zeros) to compute $h_1$.
2. **Update hidden state:** At $t = 2$, the cell combines new word $x_2$ (`"love"`) with previous memory $h_1$ to produce $h_2$.
3. **Repeat across the sequence:** Using the **exact same shared weights** at every step, the network marches forward to $t = T$.
4. **Generate output:** Output predictions can be emitted at every step (e.g., POS tagging) or once at the end $h_T$ (e.g., sentiment classification).

---

## 1.5 Mathematical Representation of an RNN (Must-Remember!)

At every timestep $t$, an RNN updates its hidden state using:

$$
h_t = f\!\left(W_{xh} x_t + W_{hh} h_{t-1} + b_h\right)
$$

| Symbol | Meaning |
| :---: | :--- |
| $h_t$ | Current hidden state at timestep $t$ |
| $h_{t-1}$ | Previous hidden state from timestep $t - 1$ |
| $x_t$ | Current input vector at timestep $t$ |
| $W_{xh}$ | Input-to-hidden weight matrix |
| $W_{hh}$ | Hidden-to-hidden recurrent weight matrix |
| $b_h$ | Hidden layer bias vector |
| $f$ | Activation function (commonly $\tanh$) |

The output prediction $\hat{y}_t$ is computed from the hidden state:

$$
\hat{y}_t = g\!\left(W_{hy} h_t + b_y\right)
$$

- $W_{hy}$: Hidden-to-output weight matrix
- $b_y$: Output bias vector
- $g$: Output activation function (e.g., **Softmax** for multi-class classification, **Sigmoid** for binary classification)

> **Key Property — Parameter Sharing Across Time:**  
> Unrolling an RNN across $T$ timesteps creates a graph of depth $T$, **but the exact same matrices $(W_{xh}, W_{hh}, W_{hy})$ are shared across every single timestep**. Total parameter count is completely independent of sequence length $T$.

---

## 1.6 Worked Numerical Example

**Given a simple scalar RNN:**
- Current input: $x_t = 2$
- Previous hidden state: $h_{t-1} = 1$
- Input weight: $W_{xh} = 0.5$
- Recurrent weight: $W_{hh} = 0.4$
- Bias: $b_h = 0$
- Activation function: $\tanh$

**Calculate the new hidden state $h_t$:**

1. **Apply the RNN state equation:**

$$
h_t = \tanh\!\left(W_{xh} x_t + W_{hh} h_{t-1} + b_h\right)
$$

2. **Substitute the given values:**

$$
h_t = \tanh\!\big((0.5)(2) + (0.4)(1) + 0\big)
$$

3. **Simplify inside $\tanh$:**

$$
h_t = \tanh(1 + 0.4) = \tanh(1.4)
$$

4. **Evaluate $\tanh(1.4) = \frac{e^{1.4} - e^{-1.4}}{e^{1.4} + e^{-1.4}}$:**

$$
h_t = \frac{4.0552 - 0.2466}{4.0552 + 0.2466} \approx \boxed{0.8854}
$$

---

## 1.7 RNN Architecture Topologies (Exam Classic)

| Architecture Type | Input $\to$ Output | Description & Example |
| :--- | :---: | :--- |
| **One-to-One** | $1 \to 1$ | Standard feedforward network (image classification) |
| **One-to-Many** | $1 \to T$ | Single input generates a sequence (**image captioning**) |
| **Many-to-One** | $T \to 1$ | Sequence compressed into one final label (**sentiment analysis**, spam detection) |
| **Many-to-Many (Synced)** | $T \to T$ | Emits an output at every timestep (**POS tagging**, **NER**, video frame labeling) |
| **Many-to-Many (Delayed)** | $T_x \to T_y$ | Reads full input first, then generates output (**machine translation**) |

---

## 1.8 Quick Revision Sheet

- **RNN Definition:** A neural network with recurrent feedback connections that processes sequential data step by step while preserving context in a **hidden state $h_t$**.
- **Core Equation:**

$$
h_t = \tanh\!\left(W_{xh} x_t + W_{hh} h_{t-1} + b_h\right)
$$

- **Why $\tanh$?** Zero-centered in $(-1, 1)$, keeping recurrent state values bounded across repeated steps.
- **Weight Sharing:** Identical $(W_{xh}, W_{hh}, W_{hy})$ weights are reused at every timestep $t = 1 \dots T$.
- **Main Limitation:** Struggles with long-term dependencies due to **vanishing and exploding gradients** (covered in Topic 03).

---

## 1.9 Practice Questions (With Answers)

### Conceptual Questions
1. **Why do traditional feedforward neural networks struggle with text and speech sequences?**  
   *Answer:* They expect fixed-size inputs, treat inputs independently without memory of earlier timesteps, and fail to capture temporal word order.
2. **What is the role of the hidden state $h_t$ in an RNN?**  
   *Answer:* It acts as the network's internal memory, summarizing information from all previous timesteps $x_1, \dots, x_{t-1}$ alongside the current input $x_t$.
3. **Which RNN topology ($1\to T$, $T\to 1$, or $T\to T$) is used for Sentiment Analysis?**  
   *Answer:* **Many-to-One ($T \to 1$)** — reads the whole review sequence and emits one sentiment label at the end.

### Practical Question
**Given $x_t = 1$, $h_{t-1} = 0.5$, $W_{xh} = 0.8$, $W_{hh} = 0.6$, $b_h = 0.1$, and $\tanh$ activation, compute the pre-activation $z_t$ and hidden state $h_t$.**

$$
z_t = (0.8)(1) + (0.6)(0.5) + 0.1 = 0.8 + 0.3 + 0.1 = 1.2
$$

$$
h_t = \tanh(1.2) \approx \boxed{0.8337}
$$
