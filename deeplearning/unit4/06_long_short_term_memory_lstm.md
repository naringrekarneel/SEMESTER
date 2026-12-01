# Topic 06: Long Short-Term Memory (LSTM)

> **Topic 6 of 11** $\cdot$ **Very High Exam & Interview Importance**

---

## 6.1 ELI5 — What Is LSTM?

Imagine reading a $100$-page novel. You don't memorize every single word; instead, you hold onto key details across chapters (the protagonist's name, main plot events) while dropping trivial filler details.

Traditional RNNs suffer from short-term memory loss over long sequences. **LSTM (Long Short-Term Memory)** solves this using an uninterrupted **Cell State ($C_t$)** acting as a long-term memory conveyor belt, guarded by **three specialized gates**.

> **Simple Summary:**  
> $\text{LSTM} = \text{RNN} + \text{Long-Term Cell State } (C_t) + \text{3 Smart Gates}$

---

## 6.2 Why Do We Need LSTM?

Consider the sentence:  
*"**The student** who had been studying computer science for three years finally completed **his** degree."*

Linking *"his"* or verb agreement back to *"The student"* across many intervening clauses is difficult for Vanilla RNNs due to **vanishing gradients**. LSTM solves this by providing an additive **Cell State highway** so gradients and context flow cleanly across dozens or hundreds of timesteps.

---

## 6.3 LSTM Architecture: States & Gates

An LSTM cell carries **two states** and uses **three multiplicative gates**:

| Component | Symbol | Role |
| :--- | :---: | :--- |
| **Cell State** | $C_t$ | **Long-term memory** running across time with additive updates |
| **Hidden State** | $h_t$ | **Short-term working representation / output** passed to next step |
| **Forget Gate** | $f_t$ | Decides what old information to discard from $C_{t-1}$ |
| **Input Gate** | $i_t$ | Decides what new candidate information to write into $C_t$ |
| **Output Gate** | $o_t$ | Decides what filtered part of $C_t$ to expose as $h_t$ |

---

## 6.4 Forget Gate ($f_t$)

**Definition:** Decides how much information from the previous cell state $C_{t-1}$ should be kept or erased.  
*(ELI5: Clearing phone storage—deleting junk screenshots while keeping family photos).*

$$
f_t = \sigma\!\left(W_f [h_{t-1}, x_t] + b_f\right)
$$

- $[h_{t-1}, x_t]$: Concatenation of previous hidden state and current input
- $\sigma$: Sigmoid activation outputting values in $(0, 1)$
- **$f_t \to 0$:** Forget / erase old information
- **$f_t \to 1$:** Retain / keep old information

---

## 6.5 Input Gate ($i_t$) & Candidate Cell State ($\tilde{C}_t$)

**Definition:** Controls what new information from the current step should be written into long-term memory $C_t$.  
*(ELI5: Deciding whether a new acquaintance's phone number is important enough to save into contacts).*

1. **Input Gate Activation** (scales how much to write):

$$
i_t = \sigma\!\left(W_i [h_{t-1}, x_t] + b_i\right)
$$

2. **Candidate Cell State** (proposes new values in $(-1, 1)$ via $\tanh$):

$$
\tilde{C}_t = \tanh\!\left(W_C [h_{t-1}, x_t] + b_C\right)
$$

---

## 6.6 Cell State Update ($C_t$) — The Most Important LSTM Equation!

The LSTM updates its long-term memory using **element-wise addition** rather than destructive matrix squashing:

$$
C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t
$$

| Symbol | Meaning |
| :---: | :--- |
| $C_t$ | Updated long-term cell state |
| $C_{t-1}$ | Previous cell state |
| $f_t \odot C_{t-1}$ | Retained portion of old long-term memory |
| $i_t \odot \tilde{C}_t$ | Selected new information added to memory |
| $\odot$ | Element-wise (Hadamard) multiplication |

> **Formula Intuition:** $\text{New Memory} = \text{Retained Old Memory} + \text{Selected New Memory}$.  
> Because $C_t$ updates **additively**, backpropagation through $C_t \to C_{t-1}$ passes cleanly via $f_t$ without repeated $W_{hh}$ squashing—mitigating vanishing gradients!

### Worked Numerical Example
Given: $C_{t-1} = 10$, $f_t = 0.8$, $i_t = 0.5$, $\tilde{C}_t = 4$:

$$
C_t = f_t C_{t-1} + i_t \tilde{C}_t = (0.8)(10) + (0.5)(4) = 8 + 2 = \boxed{10}
$$

---

## 6.7 Output Gate ($o_t$) & Hidden State ($h_t$)

**Definition:** Controls which parts of the updated cell state $C_t$ are relevant to emit as the current working hidden state $h_t$.  
*(ELI5: Knowing hundreds of facts in your head, but only speaking the ones relevant to the current question).*

1. **Output Gate Activation:**

$$
o_t = \sigma\!\left(W_o [h_{t-1}, x_t] + b_o\right)
$$

2. **Updated Hidden State:**

$$
h_t = o_t \odot \tanh(C_t)
$$

---

## 6.8 Complete LSTM Step-by-Step Working

1. Receive current input $x_t$ and previous states $(h_{t-1}, C_{t-1})$.
2. **Forget Gate ($f_t$)** decides what to drop from $C_{t-1}$.
3. **Input Gate ($i_t$)** and **Candidate ($\tilde{C}_t$)** prepare new information to store.
4. **Cell State ($C_t$)** updates long-term memory additively.
5. **Output Gate ($o_t$)** filters $\tanh(C_t)$ to produce working hidden state $h_t$.
6. Pass $(C_t, h_t)$ to timestep $t + 1$.

---

## 6.9 RNN vs. GRU vs. LSTM Comparison (Must-Know Exam Table!)

| Parameter | **Vanilla RNN** | **GRU** | **LSTM** |
| :--- | :---: | :---: | :---: |
| **Memory Mechanism** | Hidden state ($h_t$) | Hidden state ($h_t$) | **Cell state ($C_t$) + Hidden state ($h_t$)** |
| **Number of Gates** | $0$ | **$2$** (Update, Reset) | **$3$** (Forget, Input, Output) |
| **Separate Cell State?** | No | No | **Yes ($C_t$)** |
| **Long-Term Dependencies** | Poor ($\sim 10$ steps) | Strong | **Strong** |
| **Parameter Multiplier** | $1\times$ | $3\times$ | **$4\times$** |
| **Complexity & Training Speed** | Simplest / Fastest per step | Moderate / Faster than LSTM | Highest / Slower per step |

---

## 6.10 Advantages, Disadvantages & Applications

| Advantages | Disadvantages |
| :--- | :--- |
| Captures long-term dependencies effectively | More complex architecture than RNN or GRU |
| Mitigates vanishing gradient problems via additive $C_t$ | Highest parameter count ($4\times$ RNN weights) |
| Fine-grained 3-gate memory regulation | Slower training & higher memory footprint |
| Strong baseline across classic sequence tasks | Sequential nature still blocks parallel training across time |

**Real-World Applications:** Speech recognition, Machine translation, Language modeling / Text generation, Sentiment analysis, Financial & sensor time-series forecasting, Handwriting recognition.

---

## 6.11 Quick Revision Sheet

- **LSTM** = Long Short-Term Memory (**3 gates**: Forget, Input, Output + **2 states**: Cell $C_t$, Hidden $h_t$).
- **Forget Gate ($f_t$):** Erases irrelevant past memory.
- **Input Gate ($i_t$)** + **Candidate ($\tilde{C}_t$):** Writes new information.
- **Cell State ($C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$):** Stores long-term memory safely.
- **Output Gate ($o_t$):** Exposes filtered memory into $h_t = o_t \odot \tanh(C_t)$.
- **Activations:** **Sigmoid** for all 3 gates $(0,1)$; **$\tanh$** for candidate $\tilde{C}_t$ and cell output scaling.

> **One-Line Interview Answer:**  
> *LSTM is a gated recurrent architecture that pairs a persistent additive Cell State with Forget, Input, and Output gates to control information flow and learn long-term dependencies without severe vanishing gradients.*

---

## 6.12 Practice Questions (With Answers)

### Conceptual Questions
1. **How many gates are present in a standard LSTM?**  
   *Answer:* **$3$** gates (Forget, Input, and Output gates).
2. **Which component stores long-term information in an LSTM?**  
   *Answer:* The **Cell State ($C_t$)**.
3. **What is the main function of the forget gate?**  
   *Answer:* To decide **what old information in the previous cell state $C_{t-1}$ should be retained or discarded**.

### Practical Question
**Given $C_{t-1} = 12$, $f_t = 0.5$, $i_t = 0.4$, and $\tilde{C}_t = 5$, calculate the updated cell state $C_t$:**

$$
C_t = f_t C_{t-1} + i_t \tilde{C}_t = (0.5)(12) + (0.4)(5) = 6 + 2 = \boxed{8}
$$
