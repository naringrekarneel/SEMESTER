# Topic 04: Truncated Backpropagation Through Time (Truncated BPTT)

> **Topic 4 of 11** $\cdot$ **High Exam & Practical Importance**

---

## 4.1 ELI5 — What Is Truncated BPTT?

Imagine an RNN reading an entire book or a very long sequence containing $10,000$ words. In **standard (full) BPTT**, the network must unfold all $10,000$ time steps in memory before calculating a single backward pass across the entire sequence:
- Consumes massive GPU VRAM ($O(T)$ activations cached).
- Forces long wait times before each parameter update.
- Amplifies vanishing/exploding gradient issues.

**Solution: Truncated BPTT (TBPTT).**  
Instead of backpropagating all the way to timestep $1$, we **split the sequence into fixed-size chunks** and limit backward gradient flow strictly to each local chunk ($K$ steps).

> **Exam Definition:**  
> **Truncated BPTT** is a memory- and compute-efficient variant of BPTT that runs forward hidden-state propagation continuously across a long sequence while restricting backward error propagation to a fixed window of $K$ recent timesteps.

---

## 4.2 Visual Comparison: Full BPTT vs. Truncated BPTT

Consider a sequence of $12$ time steps:

- **Full BPTT (Backpropagates across all 12 steps at once):**

```
Forward:   t1 ─> t2 ─> t3 ─> t4 ─> t5 ─> t6 ─> t7 ─> t8 ─> t9 ─> t10 ─> t11 ─> t12
Backward:  <───────────────────────────────────────────────────────────────────── (All 12 steps)
```

- **Truncated BPTT (Chunk / Truncation length $K = 4$):**

```
Chunk 1:   t1 ─> t2 ─> t3 ─> t4   ──(pass h4 value, detach graph)──┐
           <───────────────── (Backprop 4 steps)                   │
                                                                   ▼
Chunk 2:                                                           t5 ─> t6 ─> t7 ─> t8  ──(pass h8, detach)──┐
                                                                   <──────────────────── (Backprop 4 steps)   │
                                                                                                              ▼
Chunk 3:                                                                                                      t9 ─> t10 ─> t11 ─> t12
                                                                                                              <────────────────────── (Backprop 4 steps)
```

---

## 4.3 How Does Truncated BPTT Work? (Step-by-Step)

Given Total Sequence Length $T = 12$ and Truncation Length $K = 4$:

1. **Step 1 — Divide the Sequence into Chunks:**
   - Chunk 1: $t_1$ to $t_4$
   - Chunk 2: $t_5$ to $t_8$
   - Chunk 3: $t_9$ to $t_{12}$
2. **Step 2 — Forward Propagation:** Process the current chunk forward to compute hidden states and predictions.
3. **Step 3 — Backward Propagation (Bounded):** Compute loss for the chunk and propagate gradients backward **only across the $K = 4$ steps inside that chunk**.
4. **Step 4 — Update Weights:** Apply optimizer update immediately after each chunk.
5. **Step 5 — Carry Hidden State Forward & Detach:** Pass the numerical final hidden state ($h_4$) into Chunk 2 as its starting state, while **detaching** its gradient history (`h.detach()`) so backward gradients stop at the chunk boundary!

---

## 4.4 Mathematical Understanding

In **Full BPTT**, gradients accumulate across the entire sequence of length $T$:

$$
\frac{\partial L}{\partial W} = \sum_{t=1}^{T} \frac{\partial L_t}{\partial W}
$$

In **Truncated BPTT**, for a current timestep $t$, backward gradient propagation is restricted strictly to previous steps $j$ within a fixed window of size $K$:

$$
t - K + 1 \le j \le t
$$

| Symbol | Meaning |
| :---: | :--- |
| $T$ | Total sequence length |
| $K$ | Truncation length (chunk / backward window size) |
| $t$ | Current timestep |
| $j$ | Earlier timesteps included in backward gradient pass |

> **Critical Detail:** Forward **hidden state values** carry across chunks ($h_4 \to t_5$), preserving some long-range context—**only backward gradient tracking stops** at the truncation boundary!

---

## 4.5 Worked Example

**Given:**
- Total sequence length $T = 20$
- Truncation length $K = 5$

**Step 1: Calculate the Number of Chunks:**

$$
\text{Number of chunks} = \frac{\text{Total sequence length}}{\text{Truncation length}} = \frac{20}{5} = \boxed{4\text{ chunks}}
$$

**Step 2: Identify Each Chunk Range & Updates:**
- **Chunk 1:** $t_1$ to $t_5$ $\to$ backward across $5$ steps $\to$ Weight Update 1 (pass detached $h_5$)
- **Chunk 2:** $t_6$ to $t_{10}$ $\to$ backward across $5$ steps $\to$ Weight Update 2 (pass detached $h_{10}$)
- **Chunk 3:** $t_{11}$ to $t_{15}$ $\to$ backward across $5$ steps $\to$ Weight Update 3 (pass detached $h_{15}$)
- **Chunk 4:** $t_{16}$ to $t_{20}$ $\to$ backward across $5$ steps $\to$ Weight Update 4

*(Result: Constant **$O(5)$ memory** instead of $O(20)$, and **$4\times$ more frequent weight updates**!)*

---

## 4.6 Full BPTT vs. Truncated BPTT (Advantages & Trade-Offs)

| Feature | **Full BPTT** | **Truncated BPTT ($K$ steps)** |
| :--- | :--- | :--- |
| **Memory Usage** | $O(T)$ — grows linearly with sequence length | **$O(K)$ — constant bounded memory** |
| **Update Frequency** | Once per full sequence | Once every chunk ($K$ steps) $\to$ faster convergence |
| **Gradient Exactness** | Exact sequence gradients | **Biased approximation** (ignores dependencies $> K$ steps) |
| **Long-Range Dependencies** | Can theoretically trace back $T$ steps | Cannot learn credit assignments spanning $> K$ steps |

---

## 4.7 Quick Revision Sheet

- **Truncated BPTT** divides a long sequence of length $T$ into chunks of truncation length $K$.
- Forward pass carries hidden states continuously across chunks; **backward pass truncates at $K$ steps** (`h = h.detach()` in PyTorch).
- **Benefits:** Saves GPU memory ($O(K)$ vs $O(T)$), speeds up training, and updates weights more frequently.
- **Limitation:** Produces **biased gradients** that cannot learn dependencies longer than $K$ steps.

---

## 4.8 Practice Questions (With Answers)

### Conceptual Questions
1. **What is the primary motivation for using Truncated BPTT?**  
   *Answer:* To drastically **reduce memory usage and training time** on very long sequences by bounding backpropagation to $K$ steps.
2. **In Truncated BPTT, what happens to the final hidden state of Chunk 1 when starting Chunk 2?**  
   *Answer:* Its **numerical value is passed forward** as Chunk 2's initial hidden state, while its **computational gradient graph is detached** so gradients do not flow backward across the boundary.
3. **What is the main drawback of Truncated BPTT compared to Full BPTT?**  
   *Answer:* It yields **biased gradient estimates** and struggles to learn dependencies spanning more than $K$ timesteps.

### Practical Question
**A time-series sequence has $T = 120$ timesteps and uses Truncated BPTT with truncation length $K = 15$. How many weight updates occur per sequence pass, and what backward memory horizon is used per update?**

$$
\text{Weight updates per sequence} = \frac{120}{15} = \boxed{8\text{ updates}}, \qquad \text{Memory horizon} = \boxed{15\text{ steps}}
$$
