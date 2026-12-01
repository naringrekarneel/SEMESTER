# Topic 03: Vanishing and Exploding Gradients

> **Topic 3 of 11** $\cdot$ **Very High Exam & Interview Importance**

---

## 3.1 ELI5 — What Is the Gradient Problem?

Imagine playing a game of Chinese whispers across a line of $20$ people:
- Each person either whispers **softer** than the previous person $\implies$ after $20$ people, the message fades into complete silence (**Vanishing**).
- Or each person shouts **louder** than the previous person $\implies$ after $20$ people, it blows out into distorted screaming (**Exploding**).

Something identical happens during Backpropagation Through Time (BPTT) in RNNs. Because error gradients are **repeatedly multiplied** backward through time steps:
- **Vanishing Gradient:** Gradients shrink exponentially toward zero.
- **Exploding Gradient:** Gradients grow exponentially huge (`NaN` / `Inf`).

---

## 3.2 What Is a Gradient?

A gradient measures how sensitive the loss $L$ is to small changes in weight $W$, guiding updates via gradient descent:

$$
W_{\text{new}} = W_{\text{old}} - \eta \frac{\partial L}{\partial W}
$$

- $W$: Trainable weight parameter
- $\eta$: Learning rate
- $\frac{\partial L}{\partial W}$: Gradient of loss with respect to $W$ (controls step size and direction)

---

## 3.3 Vanishing Gradient Problem

> **Exam Definition:**  
> **Vanishing gradient** occurs when error gradients shrink exponentially toward zero during backpropagation through time, preventing earlier layers or timesteps from learning long-term dependencies.

### Numerical Decay Intuition
Suppose a gradient starts at $1.0$ and gets multiplied by $0.1$ at every step back:

| Steps Back | Gradient Value |
| :---: | :---: |
| Step 1 | $1.0$ |
| Step 2 | $0.1$ |
| Step 3 | $0.01$ |
| Step 4 | $0.001$ |
| Step 5 | $0.0001$ |

Soon the learning signal approaching early words becomes virtually **zero**.

### Why Does It Happen?
During BPTT, propagating gradients back from step $t$ to step $k$ involves repeated Jacobian multiplication:

$$
\frac{\partial h_t}{\partial h_k} = \prod_{j=k+1}^{t} \frac{\partial h_j}{\partial h_{j-1}}
$$

When each factor has magnitude $< 1$ (common with $\tanh' \le 1$, $\sigma' \le 0.25$, or small weights), repeated multiplication drives the product rapidly toward $0$:

$$
0.5 \times 0.5 \times 0.5 \times 0.5 = 0.0625
$$

### Effects & Real-World Example
- Earlier timesteps receive negligible weight updates.
- Network develops **short-term memory**, focusing only on the most recent words.
- **Example:** *"After studying computer science for three years, Rahul finally understood that **Python** was his favourite programming language."* — A basic RNN forgets the early context across long clauses.

---

## 3.4 Exploding Gradient Problem

> **Exam Definition:**  
> **Exploding gradient** occurs when error gradients grow exponentially large during backpropagation, causing huge destabilizing weight updates and training divergence.

### Numerical Explosion Intuition
Suppose a gradient starts at $1$ and multiplies by $10$ at every backward step:

| Steps Back | Gradient Value |
| :---: | :---: |
| Step 1 | $1$ |
| Step 2 | $10$ |
| Step 3 | $100$ |
| Step 4 | $1,000$ |
| Step 5 | $10,000$ |

Similarly, multiplying even by $2$ across steps compounds quickly ($2^5 = 32$, $2^{20} > 10^6$).

### Effects of Exploding Gradients
- Training loss oscillates wildly or overflows to **`NaN` / `Inf`**.
- Weight updates overshoot optimal minima completely.
- Model fails to converge.

---

## 3.5 Vanishing vs. Exploding Gradients (Exam Classic!)

| Parameter | **Vanishing Gradient** | **Exploding Gradient** |
| :--- | :--- | :--- |
| **Gradient Magnitude** | Extremely small ($\to 0$) | Extremely large ($\to \infty$) |
| **Root Cause** | Repeated multiplication by factors $< 1$ | Repeated multiplication by factors $> 1$ |
| **Training Behavior** | Stalled / very slow learning | Unstable oscillations / `NaN` divergence |
| **Weight Updates** | Negligibly small | Oversized destructive jumps |
| **Primary Failure** | Fails to learn **long-term dependencies** | Training fails to converge |
| **Standard Solution** | **LSTM, GRU**, Residual paths, ReLU/Orthogonal init | **Gradient Clipping** |

---

## 3.6 Solutions to Gradient Problems

1. **LSTM (Long Short-Term Memory):** Introduces an additive **cell state** and forget/input/output gates to carry long-range gradients smoothly.
2. **GRU (Gated Recurrent Unit):** Lightweight gated architecture using update and reset gates to preserve long-term memory.
3. **Gradient Clipping (For Exploding Gradients):** Caps the gradient vector norm to a threshold $\tau$ without changing its direction:

$$
g_{\text{clipped}} = g \cdot \min\!\left(1, \frac{\tau}{\|g\|}\right)
$$

   - $g$: Original gradient vector
   - $\|g\|$: $L_2$ norm of gradient vector
   - $\tau$: Maximum allowed threshold

   **Example:** If $\|g\| = 10$ and threshold $\tau = 5$:

$$
g_{\text{clipped}} = g \times \frac{5}{10} = 0.5\, g
$$

   The gradient magnitude becomes **$5$** instead of $10$, preserving direction safely.

4. **Proper Weight Initialization:** Techniques like **Xavier (Glorot)**, **He**, or **Orthogonal initialization** keep initial singular values near $1$ to stabilize early gradient flow.

---

## 3.7 Simple Distinction

```
Vanishing Gradient  ===>  Signal disappears toward 0   ===>  Solved by LSTM / GRU
Exploding Gradient  ===>  Signal blows up toward Inf   ===>  Solved by Gradient Clipping
```

---

## 3.8 Quick Revision Sheet

- **Vanishing Gradients:** Repeated BPTT multiplication by values $< 1$ shrinks gradients toward $0$, blocking long-range memory.
- **Exploding Gradients:** Repeated BPTT multiplication by values $> 1$ causes gradients to blow up, producing unstable updates and `NaN` loss.
- **Fixes:**
  - Vanishing $\to$ **LSTM / GRU**, proper initialization (Xavier/He/Orthogonal), skip connections.
  - Exploding $\to$ **Gradient Norm Clipping**.

> **One-Line Interview Answers:**  
> - *Vanishing Gradient:* Gradients shrink exponentially during backpropagation, preventing early layers/timesteps from learning long-term dependencies.  
> - *Exploding Gradient:* Gradients grow exponentially during backpropagation, causing unstable weight jumps and training divergence.

---

## 3.9 Practice Questions (With Answers)

### Conceptual Questions
1. **What happens during the vanishing gradient problem?**  
   *Answer:* Gradients become **extremely small** ($\to 0$), so early timesteps stop learning.
2. **Which technique is commonly used to control exploding gradients?**  
   *Answer:* **Gradient Clipping**.
3. **Which architectures help address the vanishing gradient problem in sequences?**  
   *Answer:* **LSTM and GRU**.

### Practical Question
**A gradient starts at $1$.**  
1. **If multiplied by $0.2$ five times:**

$$
1 \times (0.2)^5 = \boxed{0.00032} \quad (\text{Vanishing Gradient})
$$

2. **If multiplied by $3$ five times instead:**

$$
1 \times 3^5 = \boxed{243} \quad (\text{Exploding Gradient})
$$
