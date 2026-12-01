# Topic 07: Classic CNN Architectures — GoogLeNet and ResNet

> **Topic 7 of 14** $\cdot$ **Very High Exam Importance**

---

## 1. Motivation: Going Deeper Efficiently

Earlier architectures pushed depth progressively further (LeNet $\to$ AlexNet $\to$ ZF-Net $\to$ VGGNet), but researchers hit two critical roadblocks:
1. **Computational Explosion:** Deep uniform architectures (like VGG-16 with $138\text{M}$ parameters) required massive memory and FLOPs.
2. **Optimization Difficulty:** Simply stacking more layers beyond ~20 layers actually caused training accuracy to get *worse*!

**GoogLeNet (2014)** solved the **efficiency & multi-scale problem**, while **ResNet (2015)** solved the **deep optimization / degradation problem**.

---

# PART A: GoogLeNet / Inception v1 (2014)

## 2. What Is GoogLeNet? (ELI5 Intuition)

Imagine looking at a photo of a cat. You might identify it by examining:
- **Tiny details:** Eyes, whiskers ($1 \times 1$ / small filters)
- **Medium parts:** Ears, paws ($3 \times 3$ filters)
- **Broad shapes:** Overall body silhouette ($5 \times 5$ filters)

Instead of guessing which single filter size is best at a given layer, **what if the CNN applied ALL of them simultaneously in parallel?** That is the exact breakthrough behind **GoogLeNet (Inception v1)**, introduced by Google researchers in 2014 (ILSVRC 2014 Winner).

---

## 3. Why Was GoogLeNet Introduced?

- Extract features at **multiple spatial scales** simultaneously.
- Drastically cut parameter count and FLOPs compared to VGGNet ($\sim 6\text{--}7\text{M}$ params vs VGG's $138\text{M}$).
- Support deeper architectures (**22 learnable layers**) efficiently by replacing giant Fully Connected layers with **Global Average Pooling**.

---

## 4. The Inception Module — Heart of GoogLeNet

An **Inception module** splits the input tensor into **four parallel branches** and concatenates their outputs along the channel dimension:

| Branch | Operations | Purpose |
| :---: | :--- | :--- |
| **1** | $1 \times 1$ Convolution | Extracts local cross-channel features directly |
| **2** | $1 \times 1 \text{ Conv} \longrightarrow 3 \times 3 \text{ Conv}$ | Reduces channels, then extracts medium-scale features |
| **3** | $1 \times 1 \text{ Conv} \longrightarrow 5 \times 5 \text{ Conv}$ | Reduces channels, then extracts large-scale features |
| **4** | $3 \times 3 \text{ MaxPool} \longrightarrow 1 \times 1 \text{ Conv}$ | Captures pooled spatial context + adjusts channels |

### Channel Concatenation Worked Example
Suppose the four branches produce outputs with matching $28 \times 28$ height and width:
- Branch 1: $28 \times 28 \times 64$
- Branch 2: $28 \times 28 \times 128$
- Branch 3: $28 \times 28 \times 32$
- Branch 4: $28 \times 28 \times 32$

After depth-wise concatenation:

$$
\text{Output Shape} = 28 \times 28 \times (64 + 128 + 32 + 32) = 28 \times 28 \times 256
$$

Spatial height and width remain $28 \times 28$, while channels sum cleanly to $256$.

---

## 5. Why Does GoogLeNet Use $1 \times 1$ Convolutions? (Bottleneck Layer)

At each spatial pixel $(i, j)$, a tensor of depth $C_{\text{in}}$ holds a $C_{\text{in}}$-dimensional channel vector. A **$1 \times 1$ convolution** computes a learned weighted combination across all channels at every pixel independently.

**Key Purposes:**
1. **Channel Dimensionality Reduction (Bottleneck):** Compresses channel count *before* expensive $3 \times 3$ and $5 \times 5$ convolutions, cutting FLOPs by up to $10\times$.
2. **Additional Non-Linearity:** Adds an extra ReLU activation stage cheaply.

**Example:**
- Input: $28 \times 28 \times 192$
- Apply $32$ filters of size $1 \times 1 \implies \mathbf{28 \times 28 \times 32}$ (spatial $28 \times 28$ preserved, channels compressed from $192 \to 32$).

---

## 6. Auxiliary Classifiers

Very deep networks (22 layers) can suffer from weak gradients reaching early layers during training. GoogLeNet attached **two intermediate auxiliary softmax classifiers** to mid-network feature maps during training to:
- Inject stronger gradient signals directly into early/middle layers.
- Provide extra intermediate supervision / regularization.
*(Auxiliary heads are removed at test/inference time).*

---

## 7. GoogLeNet Quick Summary

| Feature | Details |
| :--- | :--- |
| **Year / Alternative Name** | 2014 / **Inception v1** |
| **Core Innovation** | **Inception Module** (parallel multi-scale branches) |
| **Efficiency Secret** | **$1 \times 1$ bottleneck convolutions** + Global Average Pooling |
| **Depth & Parameters** | **22 learnable layers**, **$\sim 6\text{--}7\text{ million}$ parameters** |

---

# PART B: ResNet — Residual Network (2015)

## 8. What Is ResNet? (ELI5 Intuition)

Imagine climbing a staircase where every single step forces you to erase everything you know and re-learn from scratch—it quickly becomes impossible to climb high! **ResNet** (Kaiming He et al., 2015, ILSVRC 2015 Winner) lets information take an **express elevator shortcut** across layers so each block only needs to learn the small *adjustment* (**residual**) on top of what already exists.

---

## 9. The Degradation Problem in Very Deep Networks

Before ResNet, researchers observed a surprising failure:
- A 20-layer plain CNN trained cleanly.
- A 56-layer plain CNN performed **worse on both test error AND training error**!

This was **not overfitting** (training error itself degraded). It is called the **Degradation Problem**: deeper stacked non-linear layers struggle during optimization to even preserve a clean **identity mapping** ($H(x) = x$).

---

## 10. Skip Connections & Residual Learning (Must-Know!)

Normally, stacked weight layers try to learn a direct target mapping $H(x)$. ResNet re-parameterizes the block to learn the **residual function**:

$$
F(x) = H(x) - x
$$

And adds the original input $x$ back directly via an **identity skip (shortcut) connection**:

$$
\boxed{H(x) = F(x) + x}
$$

- $x$: Original input to the block.
- $F(x)$: Residual mapping learned by the stacked Conv layers.
- $H(x)$: Final output of the residual block.

### Numerical Intuition Example
Suppose input $x = 5$, and the residual layers learn a small adjustment $F(x) = 3$:

$$
H(x) = F(x) + x = 3 + 5 = 8
$$

The block only learns the change ($3$), while the original baseline signal ($5$) flows cleanly through the shortcut.

---

## 11. Why Do Skip Connections Solve Deep Training?

Look at the derivative of $y = F(x) + x$ with respect to $x$:

$$
\frac{\partial y}{\partial x} = \frac{\partial F(x)}{\partial x} + 1
$$

Even if $\frac{\partial F(x)}{\partial x}$ becomes tiny in a 100+ layer network, the additive **`+ 1`** guarantees an **unimpeded gradient highway** directly back to early layers, defeating vanishing gradients and the degradation problem!

---

## 12. ResNet Variants & Block Designs

| Architecture | Depth (Layers) | Block Type Used |
| :--- | :---: | :--- |
| **ResNet-18 / ResNet-34** | $18$ / $34$ | **Basic Residual Block** |
| **ResNet-50 / ResNet-101 / ResNet-152** | $50$ / $101$ / $152$ | **Bottleneck Residual Block** |

### Basic Block vs. Bottleneck Block

- **Basic Residual Block (ResNet-18, 34):**

```
x ──> [ 3x3 Conv ] ──> [ 3x3 Conv ] ──(+)──> ReLU ──> Output
└──────────────────────────────────────┘ (Skip Connection)
```

- **Bottleneck Residual Block (ResNet-50, 101, 152):** Uses $1 \times 1$ layers to compress channels before $3 \times 3$ Conv and expand back afterward:

```
x ──> [ 1x1 Conv (shrink) ] ──> [ 3x3 Conv ] ──> [ 1x1 Conv (expand) ] ──(+)──> ReLU
└─────────────────────────────────────────────────────────────────────────┘ (Skip)
```

> **Important Note (Projection Shortcut):** Whenever spatial resolution changes (e.g., `stride=2`) or channel depth changes between $x$ and $F(x)$, ResNet applies a **$1 \times 1$ projection convolution ($W_s x$)** on the shortcut path so dimensions match before element-wise addition: $y = F(x) + W_s x$.

---

## 13. GoogLeNet vs. ResNet Comparison

| Feature | **GoogLeNet (2014)** | **ResNet (2015)** |
| :--- | :--- | :--- |
| **Also Known As** | Inception v1 | Residual Network |
| **Core Building Block** | **Inception Module** (parallel filters) | **Residual Block** (skip connections) |
| **Primary Goal** | Multi-scale extraction + parameter efficiency | Training ultra-deep nets ($50$–$152+$ layers) |
| **Key Trick** | $1 \times 1$ bottleneck compression + GAP | Identity shortcut $H(x) = F(x) + x$ |
| **Famous Versions** | Inception v1–v4 | ResNet-18, 34, 50, 101, 152 |

---

## 14. Exam-Ready Quick Revision

- **GoogLeNet (2014):** Inception v1; 22 layers, $\sim 6\text{--}7\text{M}$ params; parallel $1\times 1, 3\times 3, 5\times 5$, and pooling branches; **$1\times 1$ bottleneck** cuts compute; auxiliary classifiers help gradient flow during training.
- **ResNet (2015):** Kaiming He et al.; solved the **degradation problem** via **skip connections**; supports 152+ layers; ResNet-50+ uses **`1x1 -> 3x3 -> 1x1` bottlenecks**.
- **Must-Remember Residual Formulas:**

$$
F(x) = H(x) - x, \qquad \boxed{H(x) = F(x) + x}
$$

---

## 15. Practice Questions (With Answers)

### Conceptual Questions
1. **What is the main idea behind the Inception module?**  
   *Answer:* Applying **multiple filter sizes ($1 \times 1, 3 \times 3, 5 \times 5$) and pooling in parallel** on the same input to capture multi-scale features simultaneously.
2. **Why does GoogLeNet use $1 \times 1$ convolutions?**  
   *Answer:* To **reduce channel dimensions (bottleneck)**, cut computational cost/FLOPs dramatically before $3 \times 3$ and $5 \times 5$ convs, and add extra non-linearity.
3. **What does a ResNet skip connection do?**  
   *Answer:* Adds the **original input $x$ directly to the learned residual $F(x)$** ($H(x) = F(x) + x$), preserving information and ensuring clean gradient flow.

### Practical Question
**A residual block receives an input value of $10$ and learns a residual value of $4$. What will its output be?**

$$
H(x) = F(x) + x = 4 + 10 = \boxed{14}
$$
