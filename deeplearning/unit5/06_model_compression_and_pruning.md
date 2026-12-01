# Topic 06: Model Compression & Pruning

> **Topic 6 of 8** $\cdot$ **High Exam & Edge Deployment Importance**

---

## 1. ELI5 — What Is Model Compression?

Imagine packing a massive suitcase for a flight with strict weight limits: you remove things you barely wear and fold the essentials tighter so everything fits into a carry-on bag without losing what actually matters.

Large deep networks often contain millions or billions of parameters requiring expensive GPUs, massive storage, and high battery drain. **Model Compression** shrinks a trained neural network's size, memory footprint, and inference latency while preserving as much accuracy as possible.

> **Exam Definition:**  
> **Model Compression** is a family of optimization techniques—including **Pruning**, **Quantization**, **Knowledge Distillation**, and **Low-Rank Factorization**—that reduce model storage size and computational FLOPs to enable efficient deployment on mobile, IoT, and edge hardware.

---

## 2. Why Do We Need Model Compression?

Deploying billion-parameter networks directly onto **smartphones, smartwatches, drones, IoT sensors, and embedded automotive chips** hits strict hardware barriers:
- Limited RAM / flash storage
- Strict inference latency budgets (real-time FPS)
- Tight battery & thermal limits

---

## 3. Four Major Techniques of Model Compression

### A. Model Pruning
- **ELI5:** Trimming dead or unnecessary branches off an overgrown tree while keeping the healthy trunk and main limbs intact.
- **Why It Works:** Neural networks are heavily over-parameterized—many weights sit near zero and contribute minimally to predictions.

#### Types of Pruning
1. **Weight Pruning (Unstructured Pruning):** Sets individual small-magnitude weights below threshold $\tau$ to zero.
   - *Example:* Original weights $W = [0.8,\; 0.01,\; 0.6,\; 0.002]$, threshold $\tau = 0.05$:

$$
W' = [0.8,\; 0,\; 0.6,\; 0] \quad (50\% \text{ sparsity})
$$

2. **Neuron / Unit Pruning:** Deletes entire neurons whose incoming/outgoing weights are negligibly small.
3. **Structured Pruning:** Removes entire hardware-friendly blocks—complete **Conv filters, channels, layers, or attention heads**.

| Advantages of Pruning | Disadvantages of Pruning |
| :--- | :--- |
| Removes redundant parameters and reduces model size | Aggressive pruning can degrade accuracy (usually requires fine-tuning) |
| **Structured pruning** directly delivers real GPU/CPU speedups | **Unstructured sparsity** leaves irregular zero matrices that rarely accelerate ordinary hardware without sparse kernels |

---

### B. Quantization
- **ELI5:** Instead of writing someone's height as `172.483729 cm`, recording `172 cm` takes far less paper while staying practically accurate.
- **Technical Mechanism:** Reduces numerical bit-width used to store weights and activations (e.g., **`FP32` $\to$ `FP16`** or **`FP32` $\to$ `INT8`** / `INT4`).

#### Worked Storage Compression Example
Suppose a model has **$1,000,000$ ($1\text{M}$) parameters**:
- **Using FP32 ($32$ bits / $4$ bytes per param):**

$$
\text{Storage}_{\text{FP32}} = 1,000,000 \times 32\text{ bits} = 32,000,000\text{ bits} = \boxed{4\text{ MB}}
$$

- **Using INT8 ($8$ bits / $1$ byte per param):**

$$
\text{Storage}_{\text{INT8}} = 1,000,000 \times 8\text{ bits} = 8,000,000\text{ bits} = \boxed{1\text{ MB}}
$$

Quantization immediately shrinks storage & memory bandwidth by **$4\times$**! *(Two main flavors: **Post-Training Quantization (PTQ)** and **Quantization-Aware Training (QAT)**).*

| Advantages | Disadvantages |
| :--- | :--- |
| Dramatic $2\times$–$8\times$ storage & bandwidth savings | Introduces slight rounding / quantization noise |
| Accelerates integer MAC throughput on mobile NPUs/CPUs | Extreme low-bit (`INT4`/binary) may drop accuracy without QAT |

---

### C. Knowledge Distillation (Teacher–Student Learning)
- **ELI5:** A wise senior professor (Teacher) boils down complex insights into clear lessons so a bright young student (Student) scores nearly as high without carrying decades of heavy textbooks.
- **Working:**
  1. Train a large, high-accuracy **Teacher model** (e.g., `ResNet-152` or `BERT-Large`).
  2. Have the Teacher generate **soft probability outputs** (soft labels) on the training data.
  3. Train a compact **Student model** (e.g., `MobileNet` or `DistilBERT`) to match *both* true hard labels and the Teacher's soft probability distribution.

#### Why Soft Labels Help ("Dark Knowledge")
- **Hard label:** `[1, 0, 0]` (`Cat: 100%, Dog: 0%, Car: 0%`)
- **Teacher soft label:** `[0.85, 0.14, 0.01]` — teaches the Student *similarity structure* (cats resemble dogs much more than cars!).

#### Knowledge Distillation Loss Function

$$
L = \alpha L_{\text{CE}} + (1 - \alpha)\, T^2 L_{\text{KD}}
$$

- $L_{\text{CE}}$: Standard Cross-Entropy loss with ground-truth hard labels
- $L_{\text{KD}}$: Distillation loss (KL Divergence between softened Teacher & Student probability distributions)
- $T$: Temperature parameter ($T > 1$ softens probabilities to expose subtle inter-class relationships)
- $\alpha \in [0, 1]$: Weight balancing hard-label loss vs distillation loss

---

### D. Low-Rank Factorization
- **ELI5:** Rewriting one huge multiplication table as two thin tables whose product reconstructs nearly the identical table with far fewer numbers stored.
- **Technical Mechanism:** Decomposes a large dense weight matrix $W \in \mathbb{R}^{m \times n}$ into the product of two skinny low-rank matrices (commonly via **SVD — Singular Value Decomposition**):

$$
W \approx U V, \qquad U \in \mathbb{R}^{m \times r},\; V \in \mathbb{R}^{r \times n}, \quad r \ll \min(m, n)
$$

- **Original Parameters:** $m \times n$
- **Factorized Parameters:** $r(m + n)$

#### Worked Compression Example
Suppose $W \in \mathbb{R}^{1000 \times 1000}$ and we choose rank $r = 50$:
- **Original params:** $1000 \times 1000 = \mathbf{1,000,000}$
- **Factorized params:** $50 \times (1000 + 1000) = 50 \times 2000 = \mathbf{100,000}$ (**$10\times$ parameter compression!**)

*(Bonus connection: MobileNet's depthwise separable convolutions and LoRA fine-tuning adapters apply low-rank decomposition principles directly!).*

---

## 4. Master Comparison of Compression Techniques

| Technique | Core Mechanism | Compression / Speed Gain | Accuracy Impact | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Pruning** | Zeroes small weights or deletes channels/filters | High size cut; structured gives real speedup | Needs fine-tuning after pruning | Removing network redundancy |
| **Quantization** | Lowers bit precision (`FP32` $\to$ `INT8`/`INT4`) | **$4\times$ storage cut (`INT8`)** + fast NPU ops | Minimal with QAT | Smartphone / Edge NPUs |
| **Knowledge Distillation** | Small Student mimics large Teacher soft labels | Arbitrary (depends on Student size) | Retains high Teacher accuracy | Compact deployment models (`DistilBERT`) |
| **Low-Rank Factorization** | Splits matrix $W$ into $U \cdot V$ ($r \ll m,n$) | Cuts params & FLOPs cleanly | Slight loss if $r$ too small | Heavy Dense / Linear / Conv layers |

> **Memory Trick:**  
> **Pruning** = Remove weights $\cdot$ **Quantization** = Shrink bits $\cdot$ **Distillation** = Teacher $\to$ Student $\cdot$ **Low-Rank** = Split matrix.

---

## 5. Quick Revision Sheet

- **Model Compression** makes large deep nets compact, fast, and energy-efficient for edge hardware.
- **Unstructured Pruning** removes individual weights (sparse matrix); **Structured Pruning** removes entire filters/channels (direct hardware speedup).
- **Quantization (`FP32` $\to$ `INT8`)** compresses weights by **$4\times$** ($32\text{ bits} \to 8\text{ bits}$).
- **Knowledge Distillation** transfers Teacher "dark knowledge" via temperature-softened logits ($L = \alpha L_{\text{CE}} + (1 - \alpha) T^2 L_{\text{KD}}$).
- **Low-Rank Factorization** reduces $m \times n$ weights down to $r(m + n)$ parameters.

---

## 6. Practice Questions (With Answers)

1. **Why is structured pruning generally more effective at accelerating inference on standard GPUs/CPUs than unstructured weight pruning?**  
   *Answer:* Unstructured pruning leaves scattered zeros inside existing dense matrices, requiring specialized sparse matrix hardware to run faster; **structured pruning removes whole filters/channels**, directly shrinking tensor dimensions so dense matrix hardware executes fewer operations immediately.

2. **What is the role of "soft labels" and Temperature $T$ in Knowledge Distillation?**  
   *Answer:* Raising temperature $T > 1$ softens the Teacher's probability distribution, revealing relative similarities across wrong classes (e.g., dog vs cat vs car) that hard one-hot `[1, 0, 0]` labels hide—giving the Student richer supervisory signal.

3. **A weight vector is $W = [0.42,\; -0.02,\; 0.15,\; 0.008,\; -0.31]$. Using unstructured magnitude pruning with threshold $|w| < 0.05$, write the pruned weight vector and calculate its sparsity percentage.**  
   - Weights with $|w| < 0.05$: `-0.02` and `0.008` $\to$ set to $0$.
   - **Pruned vector:** $W' = [0.42,\; 0,\; 0.15,\; 0,\; -0.31]$.
   - **Sparsity:** $\frac{2}{5} \times 100\% = \boxed{40\%}$.

4. **Practical Problem:**  
   **A mobile app uses a $20\text{M}$-parameter model stored in `FP32`. (a) Calculate its weight storage size in MB in `FP32`. (b) If quantized to `INT8`, what is the new storage size in MB?**
   - **(a) FP32 ($4$ bytes/param):** $20,000,000 \times 4\text{ bytes} = 80,000,000\text{ bytes} = \boxed{80\text{ MB}}$ *(or $\approx 76.29\text{ MiB}$)*.
   - **(b) INT8 ($1$ byte/param):** $20,000,000 \times 1\text{ byte} = 20,000,000\text{ bytes} = \boxed{20\text{ MB}}$ (**$4\times$ smaller!**).
