# Topic 07: Computational Complexity in Deep Learning

> **Topic 7 of 8** $\cdot$ **High Exam, Numerical & System Design Importance**

---

## 1. ELI5 — What Is Computational Complexity?

Imagine two students solving the exact same math problem: Student A finishes in $2$ minutes while Student B takes $20$ minutes. Both get the right answer, but Student A is $10\times$ more efficient.

In Deep Learning, **Computational Complexity** measures how much **time (compute operations)** and **memory (VRAM / RAM)** a neural network consumes as the input size, batch size, or parameter count grows. It splits into two fundamental dimensions:
1. **Time Complexity** (compute operations & execution speed)
2. **Space Complexity** (memory footprint)

---

## 2. Time Complexity & Big-O Notation

**Time Complexity** measures how the number of operations scales during forward propagation, backpropagation, training, and inference as problem dimensions grow.

### Common Big-O Growth Rates in Deep Learning

| Big-O | Name | Deep Learning / Algorithm Example |
| :---: | :--- | :--- |
| $O(1)$ | Constant | Tensor index lookup; parallel ops across Transformer tokens |
| $O(\log n)$ | Logarithmic | Binary search; tree-based index lookup |
| $O(n)$ | Linear | Element-wise activation (ReLU, Softmax); RNN sequence steps |
| $O(n^2)$ | Quadratic | **Self-Attention matrix ($Q K^T$)** across $n$ tokens; dense $n \times n$ layer |
| $O(n^3)$ | Cubic | Standard matrix multiplication of two $n \times n$ matrices |

*(Remember: Big-O measures **scaling growth rate**, not exact wall-clock seconds, which also depend on hardware parallelism and memory bandwidth).*

### Worked Example: Fully Connected Network Connection Count
Suppose an MLP has:
- Input layer: $1,000$ neurons
- Hidden layer: $500$ neurons
- Output layer: $10$ neurons

1. **Input $\to$ Hidden weights:** $1,000 \times 500 = 500,000$
2. **Hidden $\to$ Output weights:** $500 \times 10 = 5,000$
3. **Total connection weights (excluding biases):**

$$
500,000 + 5,000 = \boxed{505,000}
$$

Each forward pass (batch size $1$) requires $\sim 505,000$ multiply-accumulate operations ($\approx 1.01\text{M}$ FLOPs), plus bias additions and activations. *(Backpropagation costs roughly **$2\times$ the forward pass**—one pass for activation gradients and one pass for weight gradients—making a full training step $\approx 3\times$ forward FLOPs!)*

---

## 3. Space Complexity (Memory Footprint)

**Space Complexity** measures total RAM / GPU VRAM required by a model. Deep learning memory breaks down into **five components**:
1. **Model Parameters:** Weights and biases ($\theta$)
2. **Gradients:** Parameter gradients ($\nabla \theta$) stored during training
3. **Optimizer States:** Extra buffers (e.g., Adam keeps **2 states** per parameter: first moment $m$ and second moment $v$!)
4. **Intermediate Activations:** Forward-pass tensors cached in VRAM until backpropagation finishes (**often the biggest memory hog at large batch sizes!**)
5. **Input/Output Batches & Workspace**

### Worked Storage Example (Completed)
Suppose a model contains **$1,000,000$ ($1\text{M}$) parameters** stored in **FP32 ($4$ bytes per parameter)**:

$$
\text{Parameter Memory} = 1,000,000 \times 4\text{ bytes} = 4,000,000\text{ bytes} = \boxed{4\text{ MB}} \quad (\approx 3.81\text{ MiB})
$$

### Inference vs. Training Memory (Exam & Interview Favorite!)

| Component (FP32, $P$ Parameters) | **Inference Memory** | **Training Memory (Adam)** |
| :--- | :---: | :---: |
| **Weights ($\theta$)** | $4P$ bytes | $4P$ bytes |
| **Gradients ($\nabla \theta$)** | $0$ | $4P$ bytes |
| **Adam States ($m$ and $v$)** | $0$ | $8P$ bytes ($2 \times 4P$) |
| **Cached Activations** | Minimal (1 layer at a time) | **$O(B \cdot L \cdot \text{dim})$** — all layers cached! |
| **Minimum Static State Total** | **$4P$ bytes** | **$16P$ bytes ($4\times$ weights alone!)** + Activations |

---

## 4. FLOPs & MACs Across Layer Types (Must-Remember Formulas!)

- **MAC (Multiply-Accumulate):** Computes $a \leftarrow a + (w \times x)$.
- **FLOP (Floating-Point Operation):** Counts multiplication and addition separately:

$$
\text{FLOPs} \approx 2 \times \text{MACs}
$$

| Layer Type | Parameters (with bias) | MACs (per single example) |
| :--- | :--- | :--- |
| **Fully Connected (`Linear`)** | $(N_{\text{in}} + 1) \cdot N_{\text{out}}$ | $N_{\text{in}} \cdot N_{\text{out}}$ |
| **2D Convolution (`Conv2d`)** | $(k_H \cdot k_W \cdot C_{\text{in}} + 1) \cdot C_{\text{out}}$ | $H_{\text{out}} \cdot W_{\text{out}} \cdot C_{\text{out}} \cdot (k_H \cdot k_W \cdot C_{\text{in}})$ |
| **Pooling (`MaxPool`/`AvgPool`)** | $0$ | $\sim H_{\text{out}} \cdot W_{\text{out}} \cdot C_{\text{in}} \cdot k_H \cdot k_W$ (comparisons/adds) |

---

## 5. Complexity Comparison Across Neural Architectures

For sequence length $n$, feature/hidden dimension $d$, and kernel width $k$:

| Layer / Model | Time Complexity per Layer | Sequential Ops (Parallelism) | Maximum Path Length | Space / Bottleneck |
| :--- | :---: | :---: | :---: | :--- |
| **Fully Connected (MLP)** | $O(N_{\text{in}} \cdot N_{\text{out}})$ | $O(1)$ | $O(1)$ | Huge parameter count on images |
| **Convolutional (CNN)** | $O(k \cdot n \cdot d^2)$ or $O(H W C_{\text{in}} C_{\text{out}} k^2)$ | $O(1)$ | $O(\log_k n)$ or $O(n/k)$ | High activation memory in early high-res layers |
| **Recurrent (RNN / LSTM)** | $O(n \cdot d^2)$ | **$O(n)$** (cannot parallelize time) | $O(n)$ | Sequential latency bottleneck |
| **Self-Attention (Transformer)** | **$O(n^2 \cdot d)$** | **$O(1)$** (fully parallel) | **$O(1)$** | **$O(n^2)$ attention matrix memory** on long contexts |

---

## 6. Worked Numerical Problems

### Problem 1: Conv2d Parameters, MACs, and FLOPs
A $32 \times 32 \times 3$ image passes into a `Conv2d` layer with $16$ filters of size $3 \times 3$, `padding=1`, `stride=1` (with bias):
1. Output spatial dimensions: $H_{\text{out}} = W_{\text{out}} = 32$.
2. **Parameters:**

$$
(3 \times 3 \times 3 + 1) \times 16 = 28 \times 16 = \boxed{448\text{ parameters}}
$$

3. **MACs & FLOPs:**

$$
\text{MACs} = 32 \times 32 \times 16 \times (3 \times 3 \times 3) = 16,384 \times 27 = \boxed{442,368\text{ MACs}}
$$

$$
\text{FLOPs} \approx 2 \times 442,368 = \boxed{884,736\text{ FLOPs}}
$$

---

## 7. Quick Revision Sheet

- **Time Complexity:** Estimates compute scaling (FLOPs/MACs) during forward, backward ($\approx 2\times$ forward), and inference passes.
- **Space Complexity:** Sum of **Parameters + Gradients + Optimizer States + Cached Activations**.
- **Training vs Inference:** Training with **Adam in FP32** consumes at least **$16\text{ bytes/param}$** before counting activations (vs **$4\text{ bytes/param}$** for inference).
- **Transformer Trade-Off:** Self-attention gives **$O(1)$ parallel depth** at **$O(n^2 \cdot d)$ quadratic time and $O(n^2)$ memory** in sequence length $n$.
- **Optimization Links:** **Mixed Precision** cuts memory $2\times$; **Pruning & Quantization** cut inference FLOPs/storage $4\times+$.

---

## 8. Practice Questions (With Answers)

1. **Why does backpropagation take roughly twice as many FLOPs as forward propagation?**  
   *Answer:* At each layer, backpropagation must compute two matrix multiplications: one for the **error gradient with respect to inputs/activations** ($\frac{\partial L}{\partial x}$) to pass further backward, and one for the **weight gradient** ($\frac{\partial L}{\partial W}$) to update parameters.

2. **Why does training a model with the Adam optimizer require significantly more VRAM than running inference on the same model?**  
   *Answer:* Inference only stores weights and current-layer activations; Adam training must simultaneously hold weights ($4P$), gradients ($4P$), **two optimizer state buffers $m$ and $v$ ($8P$)**, plus **cached intermediate activations** across all layers for backpropagation.

3. **Why does a Transformer's complexity jump sharply when processing a $32,000$-token document compared to a $512$-token document?**  
   *Answer:* Self-attention computes pairwise $Q K^T$ dot products between every pair of tokens, scaling quadratically as **$O(n^2)$** in sequence length $n$ (a $62.5\times$ longer sequence causes $\sim 3,900\times$ more attention pairs!).

4. **Practical Calculation:**  
   **A neural network has $5\text{ million}$ parameters stored in `FP32` ($4$ bytes/param). Ignoring activations, calculate the static VRAM needed for (a) Inference and (b) Adam Training.**
   - **(a) Inference (Weights only):** $5\text{M} \times 4\text{ bytes} = \boxed{20\text{ MB}}$
   - **(b) Adam Training (Weights + Gradients + 2 Adam states $= 16$ bytes/param):** $5\text{M} \times 16\text{ bytes} = \boxed{80\text{ MB}}$
