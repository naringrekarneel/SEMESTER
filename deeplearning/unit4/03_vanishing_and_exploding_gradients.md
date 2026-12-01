# Topic 03: Vanishing and Exploding Gradients in RNNs

---

## 1. Simple Explanation

### ELI5 Intuition
Imagine playing the game of "Telephone" in a line of 50 people, except each person **multiplies** the volume of the message by a fixed factor before whispering it to the next person:
- **Vanishing Gradients ($\text{factor} = 0.5$):** After 20 people, $0.5^{20} \approx \mathbf{0.000001}$. The whisper fades to **complete silence**! Early timesteps never receive any error signal, so the RNN develops **short-term memory loss** (forgets the start of a paragraph).
- **Exploding Gradients ($\text{factor} = 2.0$):** After 20 people, $2^{20} \approx \mathbf{1,048,576}$! The whisper turns into a deafening roar, blowing out weights into **`NaN` / `Inf`**!

### Technical Explanation
In BPTT (Topic 02), propagating an error gradient backward from timestep $t$ to an earlier timestep $k$ requires multiplying a chain of $(t - k)$ **Jacobian matrices** $\frac{\partial h_j}{\partial h_{j-1}}$. Because the *same* recurrent matrix $W_{hh}$ participates at every step, this product behaves exponentially like $(W_{hh}^T)^{t-k}$:
- If the largest eigenvalue (spectral radius) is **$> 1$**, gradients grow exponentially $\implies$ **Exploding Gradients**.
- If the largest singular value is **$< 1$**, gradients shrink exponentially toward zero $\implies$ **Vanishing Gradients**.

---

## 2. Real-World Intuition & Examples

- **Why Vanilla RNNs Fail Long-Range Dependencies:** Consider:  
  *"The **cats** that chased the mouse across the garden behind the old barn yesterday **were** hungry."*  
  To predict *"were"* instead of *"was"*, the network must connect a plural noun **14 words earlier** (*"cats"*). In a Vanilla RNN, gradients from *"were"* vanish almost completely before reaching *"cats"*, so weights never learn this long-distance dependency!
- **Training Crash (`loss: NaN`):** Suddenly seeing `NaN` loss mid-epoch on an RNN/LSTM almost always indicates **exploding gradients** on an unusually long or sharp batch sequence.

---

## 3. Mathematical Proof & Solutions

### A. Where the Exponential Term Comes From
Recall for $h_j = \tanh(W_{hh} h_{j-1} + W_{xh} x_j + b_h)$:

$$\frac{\partial h_j}{\partial h_{j-1}} = \text{diag}\!\big(1 - \tanh^2(z_j)\big) \cdot W_{hh}$$

Therefore, across $(t - k)$ timesteps:

$$\frac{\partial h_t}{\partial h_k} = \prod_{j=k+1}^{t} \frac{\partial h_j}{\partial h_{j-1}} = \prod_{j=k+1}^{t} \text{diag}\!\big(1 - h_j^2\big) \, W_{hh}$$

Let $\sigma_{\max}(W_{hh})$ be the **largest singular value** of $W_{hh}$, and note that $\max_z (1 - \tanh^2(z)) = 1$ (and for saturated $\tanh$, $1 - \tanh^2(z) \ll 1$, typically $\le 0.25$ for sigmoid!).

### B. Necessary vs Sufficient Conditions (Pascanu et al., 2013 — Interview Classic!)

| Condition | Result | Meaning |
| :--- | :--- | :--- |
| **$\sigma_{\max}(W_{hh}) < 1$** (specifically $< \frac{1}{\gamma}$ where $\gamma = \max \sigma'(\cdot)$) | **Guaranteed Vanishing Gradients** | Error decays exponentially: $\left\|\frac{\partial h_t}{\partial h_k}\right\| \to 0$ as $(t-k) \to \infty$. |
| **$\lambda_{\max}(W_{hh}) > 1$** (largest eigenvalue $> \frac{1}{\gamma}$) | **Possible Exploding Gradients** | Error can blow up exponentially along the dominant eigenvector direction. |

> **Must-Remember Exam Contrast:**  
> - **Exploding Gradients** are **easy to detect** (`NaN`s, huge jumps) and **easy to fix** (Gradient Clipping).  
> - **Vanishing Gradients** are **silent and much harder to fix**—the loss simply plateaus without ever learning long-term dependencies!

---

### C. Solutions Matrix

| Problem | Solution | How It Works |
| :--- | :--- | :--- |
| **Exploding Gradients** | **Gradient Clipping (by Norm)** | **Best & standard fix!** Scales the entire gradient vector $\mathbf{g}$ down if its $L_2$ norm exceeds threshold $\theta$: $\mathbf{g} \leftarrow \frac{\theta}{\|\mathbf{g}\|} \mathbf{g}$ (preserves gradient *direction*, shrinks *step size*). |
| **Vanishing Gradients** | **Gated Architectures (LSTM / GRU)** | **Best architectural fix!** Creates an additive **cell state highway** where $\frac{\partial c_t}{\partial c_{t-1}} = f_t$ (forget gate $\approx 1$), eliminating repeated multiplication by $W_{hh}$. |
| **Vanishing Gradients** | **Identity / Orthogonal Initialization** | Initialize $W_{hh} = I$ (or orthogonal matrix so singular values $= 1$) with ReLU (IRNN) to preserve gradient norms initially. |
| **Vanishing Gradients** | **Residual / Skip Connections & LayerNorm** | Add direct shortcut paths across layers/time and normalize activations so $\tanh$/sigmoid doesn't saturate. |
| **Vanishing Gradients** | **Replace RNNs with Transformers** | Self-attention connects *any* two tokens in **$O(1)$ path length**, completely bypassing sequential gradient decay! |

---

## 4. Step-by-Step Worked Examples

### Example 1: Numerical Decay vs Explosion Over 20 Steps
Assume a scalar recurrent weight $w$ and linear activation ($\tanh' = 1$) across $T = 20$ steps:
- **Case A ($w = 0.6 < 1$):** Gradient scale factor $= 0.6^{20} = \mathbf{3.65 \times 10^{-5}}$ $\implies$ **Vanished!** (Early words get $0.003\%$ of the gradient).
- **Case B ($w = 1.5 > 1$):** Gradient scale factor $= 1.5^{20} = \mathbf{3,325.26}$ $\implies$ **Exploded!** (Weight update shoots off the loss surface).

### Example 2: Gradient Norm Clipping Calculation
Suppose threshold $\theta = 5.0$, and after `loss.backward()` the gradient vector across model parameters is $\mathbf{g} = [6, 8]^T$:
1. Compute $L_2$ norm:
   $$\|\mathbf{g}\|_2 = \sqrt{6^2 + 8^2} = \sqrt{100} = 10.0$$
2. Check condition: Is $\|\mathbf{g}\|_2 > \theta$? Yes ($10.0 > 5.0$).
3. Rescale vector:
   $$\mathbf{g}_{\text{clipped}} = \frac{5.0}{10.0} \begin{bmatrix} 6 \\ 8 \end{bmatrix} = \begin{bmatrix} 3.0 \\ 4.0 \end{bmatrix}$$
   Notice $\|\mathbf{g}_{\text{clipped}}\|_2 = \sqrt{3^2 + 4^2} = 5.0$, and the unit direction $[0.6, 0.8]^T$ is **100% preserved**!

### Example 3: PyTorch Gradient Clipping Code
```python
loss.backward()
# Clip total L2 norm of all gradients to max_norm=1.0 BEFORE optimizer.step()
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
optimizer.step()
```

---

## 5. Quick Revision Bullets

* **Root Cause:** BPTT multiplies the Jacobian $\text{diag}(1-h_j^2)W_{hh}$ repeatedly $(t-k)$ times, causing exponential shrinkage or blowup.
* **Vanishing Gradient Symptom:** Loss converges slowly or stalls; model memorizes recent words (local context) and forgets distant words.
* **Exploding Gradient Symptom:** Wild loss oscillations or sudden **`NaN` / `Inf`** weights.
* **Fix for Exploding:** **Gradient Norm Clipping** (`clip_grad_norm_`) preserves gradient direction while capping magnitude.
* **Fix for Vanishing:** **LSTM / GRU additive memory gates** (Topic 04) or **Transformers / Attention** (Topics 06–07).
