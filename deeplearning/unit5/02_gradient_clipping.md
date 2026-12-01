# Topic 02: Gradient Clipping

> **Topic 2 of 8** $\cdot$ **High Exam & Numerical Problem Importance**

---

## 1. ELI5 — What Is Gradient Clipping?

Imagine driving a car down a steep hill: if speed climbs unchecked, you lose control completely. You need a speed limiter to keep driving safely.

Similarly, during deep neural network or RNN backpropagation, error gradients can suddenly shoot up exponentially, causing massive weight jumps and unstable training. **Gradient Clipping** caps the size of gradients before the optimizer applies weight updates.

> **Exam Definition:**  
> **Gradient Clipping** is a stabilization technique used during training that restricts gradient values or vector norms below a predefined threshold $c$ to prevent the **exploding gradient problem**.

---

## 2. Why Do We Need Gradient Clipping?

Inside a training iteration:
1. Forward pass generates predictions.
2. Loss computes prediction error.
3. Backpropagation computes parameter gradients.
4. **Gradient Clipping** caps oversized gradients (if exceeded).
5. Optimizer updates weights cleanly.

Without clipping, **exploding gradients** cause:
- Huge erratic weight jumps (overshooting loss minima)
- Wild loss spikes or **`NaN` / `Inf`** overflow
- Complete failure to converge (especially in RNNs/LSTMs/Transformers)

---

## 3. Two Types of Gradient Clipping

### A. Gradient Clipping by Value
Restricts every **individual element** of the gradient tensor strictly inside $[-c, c]$:

$$
g_{\text{clipped}} = \max\!\big(-c,\; \min(g, c)\big)
$$

- $g$: Original gradient component
- $c$: Clipping threshold
- Any component $> c$ becomes $c$; any component $< -c$ becomes $-c$.

**Worked Example:**  
Given $g = [2.5, -3.0, 0.5]$ and threshold $c = 1$:

$$
g_{\text{clipped}} = [1,\; -1,\; 0.5]
$$

*(Note: $2.5$ drops to $1$, $-3.0$ clamps to $-1$, and $0.5$ remains untouched inside $[-1, 1]$).*

---

### B. Gradient Clipping by Norm (Standard Practice!)
Computes the **$L_2$ norm (magnitude) $\|g\|$** of the entire gradient vector. If $\|g\| > c$, **every component is scaled down proportionally** so the total vector magnitude equals $c$:

$$
g_{\text{clipped}} = g \times \min\!\left(1,\; \frac{c}{\|g\|}\right)
$$

Where $\|g\| = \sqrt{\sum_i g_i^2}$ is the Euclidean norm of the gradient vector and $c$ is the maximum allowed norm.

**Step-by-Step Worked Example:**  
Given gradient vector $g = [3, 4]$ and maximum norm $c = 2$:

1. **Compute the $L_2$ norm:**

$$
\|g\| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5
$$

2. **Check threshold & compute scaling factor:** Since $\|g\| = 5 > 2$:

$$
\text{Scale Factor} = \frac{c}{\|g\|} = \frac{2}{5} = 0.4
$$

3. **Scale every component proportionally:**

$$
g_{\text{clipped}} = [3(0.4),\; 4(0.4)] = \boxed{[1.2,\; 1.6]}
$$

4. **Verify the new norm:**

$$
\|g_{\text{clipped}}\| = \sqrt{1.2^2 + 1.6^2} = \sqrt{1.44 + 2.56} = \sqrt{4.00} = \boxed{2}
$$

> **Visual Intuition:** Clipping by norm shrinks the arrow's length to $c$ while **100% preserving its pointing direction**!

---

## 4. Clipping by Value vs. Clipping by Norm

| Feature | **Clipping by Value** | **Clipping by Norm** |
| :--- | :--- | :--- |
| **How It Works** | Clamps each element independently to $[-c, c]$ | Scales entire gradient vector proportionally when $\|g\| > c$ |
| **Gradient Direction** | **Can distort/change** gradient direction | **Strictly preserves gradient direction** |
| **Usage in Practice** | Simple component-wise bounding | **Industry standard** (especially for RNNs, LSTMs, Transformers) |

---

## 5. PyTorch Implementation

```python
import torch
import torch.nn as nn

model = nn.Linear(10, 2)
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

# 1. Forward pass & loss
loss = calculate_loss(model)

# 2. Backward pass (compute gradients)
optimizer.zero_grad()
loss.backward()

# 3. Gradient clipping by L2 norm (MUST happen after backward & before step!)
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

# 4. Update weights safely
optimizer.step()
```

> **Must-Remember Order:** `loss.backward()` $\longrightarrow$ `clip_grad_norm_()` $\longrightarrow$ `optimizer.step()`.

---

## 6. Quick Revision Sheet

- **Purpose:** Prevents **exploding gradients** and `NaN` training divergence (does *not* solve vanishing gradients).
- **Two Methods:**
  - **By Value:** $g_{\text{clipped}} = \max(-c, \min(g, c))$ — clamps elements individually; can alter direction.
  - **By Norm:** $g_{\text{clipped}} = g \cdot \min\!\left(1, \frac{c}{\|g\|}\right)$ — scales whole vector proportionally; **preserves direction**.
- **PyTorch Hook:** `torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm)` called **between `loss.backward()` and `optimizer.step()`**.

---

## 7. Practice Questions (With Answers)

1. **What is gradient clipping, and why is it required?**  
   *Answer:* Gradient clipping caps oversized gradients below a threshold $c$ before weight updates, preventing exploding gradients, erratic step jumps, and `NaN` divergence (especially in RNNs and deep models).

2. **Differentiate between clipping by value and clipping by norm.**  
   *Answer:* **Clipping by value** restricts each gradient coordinate independently to $[-c, c]$, which can alter the update direction; **clipping by norm** rescales the entire gradient vector by $\frac{c}{\|g\|}$ whenever $\|g\| > c$, strictly **preserving the optimal descent direction**.

3. **Numerical Problem: Given gradients $g = [6, 8]$ and maximum norm $c = 5$, calculate the clipped gradient.**  
   - **Norm:** $\|g\| = \sqrt{6^2 + 8^2} = \sqrt{36 + 64} = \sqrt{100} = 10$
   - **Scaling factor:** $\frac{c}{\|g\|} = \frac{5}{10} = 0.5$
   - **Clipped gradient:**

$$
g_{\text{clipped}} = [6(0.5),\; 8(0.5)] = \boxed{[3,\; 4]}
$$
