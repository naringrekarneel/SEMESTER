# Topic 02: Backpropagation Through Time (BPTT) & Truncated BPTT

---

## 1. Simple Explanation

### ELI5 Intuition
- **Backpropagation Through Time (BPTT):** Suppose you baked a 50-step recipe and the final cake tastes salty. To find out *which step* ruined the cake, you trace backwards from step 50 $\to$ 49 $\to$ 48 $\dots$ all the way back to step 1, blaming each shared spoonful proportionally.
- **Truncated BPTT:** Now imagine a **10,000-step** recipe! Walking all the way back to step 1 before ever adjusting your cooking takes way too much memory and time. Instead, you taste and update every **20 steps** (carrying your taste memory forward, but stopping the blame-tracing after 20 steps back!).

### Technical Explanation
Because an unrolled RNN reuses the **same weights** $(W_{hh}, W_{xh}, W_{hy})$ across all timesteps $t = 1 \dots T$, standard backpropagation cannot simply treat each step independently.

**BPTT** unfolds the recurrent computation graph over $T$ timesteps, computes the total sequence loss $\mathcal{L} = \sum_{t=1}^T \mathcal{L}_t$, and applies the **multivariable chain rule backward through time**—**summing** the parameter gradients contributed at every timestep. **Truncated BPTT (TBPTT)** bounds this backward pass to a fixed window of $k_2$ steps to make training long sequences computationally feasible.

---

## 2. Real-World Intuition & Examples

- **Full BPTT (Short Sequences):** Works cleanly for 15-word sentiment classification sentences or short audio commands because storing 15 activations in GPU VRAM is cheap.
- **Truncated BPTT (Long Text Streams & Character Language Models):** When training an RNN on a whole novel (*War and Peace*, $1\text{M}$ characters), full BPTT would require storing $1\text{M}$ copies of hidden states in RAM and taking 1 gradient update per book! **TBPTT** chunks the book into segments of length $k_1 = k_2 = 50\text{--}100$, runs forward/backward per chunk, and **detaches** the hidden state graph (`h.detach()`) between chunks so forward context persists without infinite backward memory!

---

## 3. Key Formulas, Concepts, and Algorithms

### A. Full BPTT Gradient Equations
Total loss across sequence of length $T$: $\mathcal{L} = \sum_{t=1}^T \mathcal{L}_t$.

1. **Output Weights $W_{hy}$ (No temporal dependency):**
   $$\frac{\partial \mathcal{L}}{\partial W_{hy}} = \sum_{t=1}^T \frac{\partial \mathcal{L}_t}{\partial \hat{y}_t} \frac{\partial \hat{y}_t}{\partial W_{hy}}$$

2. **Recurrent Weights $W_{hh}$ (Must-Remember Temporal Chain Rule!):**
   Loss $\mathcal{L}_t$ depends on $W_{hh}$ through *every* earlier hidden state $h_1, \dots, h_t$:
   $$\frac{\partial \mathcal{L}_t}{\partial W_{hh}} = \sum_{k=1}^{t} \frac{\partial \mathcal{L}_t}{\partial \hat{y}_t} \frac{\partial \hat{y}_t}{\partial h_t} \left( \prod_{j=k+1}^{t} \frac{\partial h_j}{\partial h_{j-1}} \right) \frac{\partial^+ h_k}{\partial W_{hh}}$$
   *(where $\frac{\partial^+ h_k}{\partial W_{hh}}$ denotes the immediate derivative holding $h_{k-1}$ constant, and the product $\prod_{j=k+1}^t \frac{\partial h_j}{\partial h_{j-1}}$ propagates error backward from step $t$ down to step $k$).*

   Total gradient summed over all timesteps $t$:
   $$\frac{\partial \mathcal{L}}{\partial W_{hh}} = \sum_{t=1}^T \frac{\partial \mathcal{L}_t}{\partial W_{hh}}$$

### B. Computational Cost of Full BPTT
- **Memory Complexity:** **$O(T \cdot h)$** — must cache *every* intermediate hidden state $h_1 \dots h_T$ during the forward pass to compute backward Jacobians.
- **Time Complexity per Weight Update:** **$O(T)$** sequential passes — **cannot** execute just one update without traversing all $T$ steps forward and backward!

### C. Truncated BPTT (TBPTT) Algorithm (`TBPTT(k1, k2)`)
Parametrized by two integers:
- **$k_1$ (Forward frequency):** Number of forward steps run between consecutive parameter updates.
- **$k_2$ (Backward horizon / truncation length):** Maximum number of timesteps back through which gradients are propagated.

*(Most common practical setup in PyTorch/TensorFlow: $k_1 = k_2 = K$, i.e., **chunked TBPTT**).*

**Algorithm Steps:**
1. Run forward pass for $k_1$ steps (keeping hidden state $h_t$ flowing continuously from previous chunk!).
2. Compute loss over those steps and run backward BPTT for **at most $k_2$ steps**.
3. Update weights via optimizer (`optimizer.step()`).
4. **Detach hidden state** from the autograd graph (`h = h.detach()`) before starting the next chunk so gradients do not flow across the boundary!

### D. Full BPTT vs. Truncated BPTT Comparison

| Property | **Full BPTT** | **Truncated BPTT ($k_2$ steps)** |
| :--- | :--- | :--- |
| **Memory Usage** | $O(T)$ — OOM risk on long sequences | **$O(k_2)$ — constant memory!** |
| **Update Frequency** | Once per full sequence ($T$ steps) | Frequent: once every $k_1$ steps |
| **Gradient Accuracy** | Exact gradients over full sequence | **Biased approximation** (ignores dependencies $> k_2$ steps) |
| **Best Used For** | Short sentences ($T < 100$) | Streaming / long sequences ($T > 1000$) |

---

## 4. Step-by-Step Worked Example

### Example 1: Tracing Temporal Paths for $T = 3$
Consider $h_1 \to h_2 \to h_3$ contributing to loss $\mathcal{L}_3$ only:
How does changing $W_{hh}$ affect $\mathcal{L}_3$? Via **three paths** summed together:
1. **Direct at $t=3$:** $\frac{\partial \mathcal{L}_3}{\partial h_3} \frac{\partial^+ h_3}{\partial W_{hh}}$
2. **Through $t=2 \to 3$:** $\frac{\partial \mathcal{L}_3}{\partial h_3} \left(\frac{\partial h_3}{\partial h_2}\right) \frac{\partial^+ h_2}{\partial W_{hh}}$
3. **Through $t=1 \to 2 \to 3$:** $\frac{\partial \mathcal{L}_3}{\partial h_3} \left(\frac{\partial h_3}{\partial h_2}\frac{\partial h_2}{\partial h_1}\right) \frac{\partial^+ h_1}{\partial W_{hh}}$

Notice the product chain $\frac{\partial h_3}{\partial h_2}\frac{\partial h_2}{\partial h_1}$! With **TBPTT($k_2 = 1$)**, paths (2) and (3) are truncated away.

### Example 2: PyTorch Truncated BPTT Pattern (`.detach()`)
```python
import torch
import torch.nn as nn

rnn = nn.RNN(input_size=16, hidden_size=32, batch_first=True)
fc = nn.Linear(32, 10)
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(list(rnn.parameters()) + list(fc.parameters()), lr=1e-3)

# Long sequence split into chunks of length k1 = k2 = 25
long_x = torch.randn(4, 500, 16)
long_y = torch.randint(0, 10, (4, 500))
chunk_size = 25

h = None  # Initial hidden state (zeros)
for t in range(0, long_x.size(1), chunk_size):
    x_chunk = long_x[:, t:t + chunk_size, :]
    y_chunk = long_y[:, t:t + chunk_size]

    # CRITICAL STEP: Keep hidden state VALUES, but cut gradient history!
    if h is not None:
        h = h.detach()

    out, h = rnn(x_chunk, h)
    logits = fc(out)
    loss = criterion(logits.reshape(-1, 10), y_chunk.reshape(-1))

    optimizer.zero_grad()
    loss.backward()  # Gradients backprop ONLY across these 25 steps!
    optimizer.step()
```

---

## 5. Quick Revision Bullets

* **BPTT Definition:** Unrolling an RNN over $T$ timesteps and applying the chain rule backward, **summing gradients** for the shared weights $(W_{hh}, W_{xh})$ across all timesteps.
* **Why Full BPTT Bottlenecks:** Requires $O(T)$ activation memory and waits $T$ sequential steps before performing a single weight update.
* **Truncated BPTT:** Runs forward continuously (passing $h_t$ values between chunks) while restricting backpropagation to **$k_2$ steps** via `h.detach()`.
* **Trade-off:** TBPTT buys constant $O(k_2)$ memory and faster convergence at the cost of **biased gradients** that cannot learn credit assignments longer than $k_2$ steps.
