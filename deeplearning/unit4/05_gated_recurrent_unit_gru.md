# Topic 05: Gated Recurrent Unit (GRU)

> **Topic 5 of 11** $\cdot$ **High Exam & Interview Importance**

---

## 5.1 ELI5 — What Is a GRU?

Imagine reading a long story:  
*"Rahul is a computer science student. He loves **Python**. He lives in Mumbai. Yesterday, he ate pizza."*

If someone asks which programming language Rahul loves, your brain keeps `"Python"` and ignores `"pizza"`. Basic RNNs struggle to protect critical older memories over long spans. **GRU (Gated Recurrent Unit)** fixes this by adding **learned gates** that decide what to remember and what to overwrite.

> **Simple Summary:**  
> $\text{GRU} = \text{RNN} + \text{2 Smart Gates} + \text{Selective Long-Term Memory}$

---

## 5.2 Why Do We Need GRU?

Traditional RNNs suffer severely from vanishing gradients over long sequences. GRUs introduce multiplicative gates so relevant information flows smoothly across dozens or hundreds of timesteps:
- Handles long-term dependencies far better than Vanilla RNNs.
- Reduces the vanishing gradient problem via additive state interpolation.
- Has **fewer parameters** ($3\times$ RNN vs LSTM's $4\times$) and **trains faster** than LSTM.

---

## 5.3 GRU Architecture & Gates

A GRU maintains a single hidden state $h_t$ regulated by **two gates**:

| Gate | Symbol | Purpose |
| :--- | :---: | :--- |
| **Update Gate** | $z_t$ | Controls how much past state $h_{t-1}$ vs new candidate $\tilde{h}_t$ to keep |
| **Reset Gate** | $r_t$ | Controls how much past state $h_{t-1}$ to ignore when proposing new candidate info |

---

## 5.4 Update Gate ($z_t$)

**Definition:** Determines how much information from the previous hidden state $h_{t-1}$ should be carried forward into the new hidden state $h_t$.  
*(ELI5: Updating your contacts list—deciding how many old contacts to keep vs replace).*

$$
z_t = \sigma\!\left(W_z x_t + U_z h_{t-1} + b_z\right)
$$

- $z_t \in (0, 1)$ via Sigmoid $\sigma$
- $x_t$: Current input
- $h_{t-1}$: Previous hidden state
- $W_z, U_z$: Weight matrices; $b_z$: Bias

**Interpretation (Under This Convention):**
- $z_t \to 1$: Retains **more previous memory** $h_{t-1}$.
- $z_t \to 0$: Overwrites with **more new candidate information** $\tilde{h}_t$.  
*(Note: Some textbooks/PyTorch invert the $(1-z_t)$ and $z_t$ placement in the final update; the gating interpolation role is identical).*

---

## 5.5 Reset Gate ($r_t$)

**Definition:** Controls how much of the past hidden state $h_{t-1}$ should be ignored when generating the candidate hidden state.  
*(ELI5: Starting a brand-new conversation topic and dropping irrelevant earlier chatter).*

$$
r_t = \sigma\!\left(W_r x_t + U_r h_{t-1} + b_r\right)
$$

- $r_t \to 1$: Past state contributes strongly to the candidate.
- $r_t \to 0$: Ignores past state (lets the cell reset cleanly as if starting fresh).

---

## 5.6 Candidate Hidden State ($\tilde{h}_t$)

Using the Reset Gate $r_t$ to filter $h_{t-1}$, the GRU computes a candidate memory update using $\tanh$:

$$
\tilde{h}_t = \tanh\!\big(W_h x_t + U_h (r_t \odot h_{t-1}) + b_h\big)
$$

Where $\odot$ denotes **element-wise (Hadamard) multiplication**.

---

## 5.7 Final Hidden State ($h_t$) — Must-Remember Equation!

The Update Gate $z_t$ linearly interpolates between the old hidden state $h_{t-1}$ and the candidate hidden state $\tilde{h}_t$:

$$
h_t = z_t \odot h_{t-1} + (1 - z_t) \odot \tilde{h}_t
$$

### Worked Numerical Check
Suppose $z_t = 0.8$, $h_{t-1} = 10$, and $\tilde{h}_t = 5$:

$$
h_t = (0.8)(10) + (1 - 0.8)(5) = 8 + 1 = \boxed{9}
$$

Because $z_t = 0.8$ is close to $1$, the GRU preserves most of the previous memory ($10$).

---

## 5.8 Complete GRU Step-by-Step Flow

1. Receive current input $x_t$ and previous hidden state $h_{t-1}$.
2. Compute **Reset Gate ($r_t$)** and **Update Gate ($z_t$)** via Sigmoid.
3. Compute **Candidate State ($\tilde{h}_t$)** via $\tanh$ using $r_t \odot h_{t-1}$.
4. Compute **New Hidden State ($h_t$)** by blending $h_{t-1}$ and $\tilde{h}_t$ via $z_t$.
5. Repeat across every timestep $t = 1, \dots, T$.

---

## 5.9 GRU vs. Traditional RNN vs. LSTM

### GRU vs. Traditional RNN

| Parameter | **Traditional RNN** | **GRU** |
| :--- | :--- | :--- |
| **Memory Mechanism** | Single overwriting hidden state | Gated selective memory |
| **Gates** | $0$ | **$2$** (Update & Reset) |
| **Long-Term Dependencies** | Poor ($\sim 10$ steps) | Strong |
| **Vanishing Gradients** | Severe | Significantly mitigated |

### GRU vs. LSTM (High-Yield Exam Comparison!)

| Parameter | **GRU** | **LSTM** |
| :--- | :---: | :---: |
| **Full Form** | Gated Recurrent Unit | Long Short-Term Memory |
| **Number of Gates** | **$2$** (Update, Reset) | **$3$** (Forget, Input, Output) |
| **Memory States** | **$1$** ($h_t$ only) | **$2$** ($h_t$ + separate cell state $c_t$) |
| **Parameter Count** | Fewer ($\sim 3\times$ RNN) | More ($\sim 4\times$ RNN) |
| **Training Speed** | Generally **faster** | Slightly slower |
| **Memory Control** | Simpler, coupled update/forget | Explicit, independent gating |

---

## 5.10 Advantages, Disadvantages & Applications

| Advantages | Disadvantages |
| :--- | :--- |
| Captures long-term dependencies cleanly | More complex than Vanilla RNN |
| Mitigates vanishing gradients | Slightly less expressive than LSTM on some huge sequence tasks |
| Fewer parameters & faster training than LSTM | Still sequential across time $\implies$ limited parallelization |

**Real-World Applications:** Speech recognition, Sentiment analysis, Chatbots, Time-series forecasting, Language modeling.

---

## 5.11 Quick Revision Sheet

- **GRU** = Gated Recurrent Unit (**2 gates**: Update $z_t$, Reset $r_t$; **1 memory state** $h_t$).
- Gates use **Sigmoid ($\sigma$)** $\in (0, 1)$; candidate memory uses **$\tanh$** $\in (-1, 1)$.
- **Fewer parameters** and faster training than LSTM because it merges Forget + Input into $z_t$ and drops the separate cell state $c_t$.

> **One-Line Interview Answer:**  
> *A Gated Recurrent Unit (GRU) is a streamlined gated RNN that uses Update and Reset gates to balance retaining past context and integrating new inputs, mitigating vanishing gradients with fewer parameters than an LSTM.*

---

## 5.12 Practice Questions (With Answers)

### Conceptual Questions
1. **How many gates does a standard GRU have?**  
   *Answer:* **$2$** gates (Update gate and Reset gate).
2. **What is the main function of the update gate?**  
   *Answer:* Controls the **balance between retaining previous hidden-state information and incorporating new candidate information**.
3. **Which activation function is commonly used for GRU gates?**  
   *Answer:* **Sigmoid ($\sigma$)** (outputs values in $(0, 1)$).

### Practical Question
**Given $z_t = 0.7$, $h_{t-1} = 8$, and $\tilde{h}_t = 4$, calculate the new hidden state $h_t$ using $h_t = z_t h_{t-1} + (1 - z_t)\tilde{h}_t$:**

$$
h_t = (0.7)(8) + (1 - 0.7)(4) = 5.6 + (0.3)(4) = 5.6 + 1.2 = \boxed{6.8}
$$
