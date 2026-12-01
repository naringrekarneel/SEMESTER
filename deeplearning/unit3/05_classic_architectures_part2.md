# Topic 05: Classic CNN Architectures — Part 2 (VGGNet, GoogLeNet, ResNet)

---

## 1. Simple Explanation

### ELI5 Intuition
Once AlexNet and ZF-Net showed CNNs work, researchers tried making networks much deeper. Think of three clever architectural upgrades:
- **VGGNet (2014):** Realized that instead of using huge $7\times 7$ or $11\times 11$ filters, using tiny **$3\times 3$ Lego bricks** stacked uniformly makes the network deep, simple, and effective.
- **GoogLeNet / Inception (2014):** Instead of guessing whether an object looks better through a $1\times 1$, $3\times 3$, or $5\times 5$ lens, run **all three lenses in parallel** at the same time and let the network concatenate the results!
- **ResNet (2015):** When researchers stacked 50+ layers, training actually got *worse* (not because of overfitting, just pure gradient degradation). ResNet added **highway bypass ramps (skip connections)**: *"Learn only the small correction $\mathcal{F}(x)$ on top of the identity $x$."* That unlocked 152+ layers!

### Technical Explanation
Between 2014 and 2015, ImageNet Top-5 error dropped from **14.8% (ZF-Net)** down to **3.57% (ResNet)**—surpassing human-level benchmark error ($\sim 5.1\%$). This leap came from solving three structural problems:
1. **Uniform Small-Kernel Modularity (VGG):** Replacing large filters with deep stacks of $3\times 3$ convolutions.
2. **Multi-Scale Feature Extraction + Bottleneck Efficiency (GoogLeNet):** Parallel Inception branches with $1\times 1$ dimensionality reduction and GAP instead of giant FC layers.
3. **Deep Optimization & Gradient Highway (ResNet):** Residual identity mappings $y = \mathcal{F}(x) + x$ solving the **degradation problem** in ultra-deep networks.

---

## 2. Real-World Intuition & Examples

- **VGG-16 / VGG-19:** Still widely used as a **perceptual loss / style transfer backbone** (e.g., Neural Style Transfer, SRGAN) because its uniform $3\times 3$ feature hierarchy captures rich textures cleanly.
- **GoogLeNet (Inception-v1):** Proved you can achieve **22 layers** with **12$\times$ fewer parameters than AlexNet** ($5\text{M}$ vs $60\text{M}$) by eliminating massive FC layers via Global Average Pooling and inserting $1\times 1$ bottleneck layers.
- **ResNet-50:** Remains the **industry workhorse backbone** for object detection (Faster R-CNN), segmentation (Mask R-CNN), and transfer learning baselines.

---

## 3. Detailed Architecture Breakdown & Key Math

### A. VGGNet (Simonyan & Zisserman, 2014 — VGG-16 / VGG-19)
- **Core Rule:** Exclusively **$3 \times 3$ convolutions ($S=1, P=1$)** and **$2 \times 2$ MaxPool ($S=2$)**, doubling channel depth after every pool ($64 \to 128 \to 256 \to 512 \to 512$).
- **Why Stack $3 \times 3$ Filters?**
  - **2 stacked $3\times 3$ convs** = effective receptive field of **$5\times 5$**, parameters $2 \times 9C^2 = 18C^2$ vs $25C^2$ ($28\%$ savings).
  - **3 stacked $3\times 3$ convs** = effective receptive field of **$7\times 7$**, parameters $3 \times 9C^2 = 27C^2$ vs $49C^2$ ($45\%$ savings) + **3 ReLU non-linearities** instead of 1!
- **Drawback:** VGG-16 has **138 Million parameters**, and **~123 Million** of them sit inside the last three FC layers (`FC-4096 -> FC-4096 -> FC-1000`), making it heavy in memory.

### B. GoogLeNet / Inception-v1 (Szegedy et al., 2014)
- **Core Idea (Inception Module):** Objects appear at varying scales in images. Rather than picking one kernel size, apply **$1\times 1$, $3\times 3$, $5\times 5$ Convs and $3\times 3$ MaxPool in parallel** and concatenate depth-wise.
- **The $1\times 1$ Bottleneck Trick (Crucial!):** Running $5\times 5$ conv directly on $192$ input channels is prohibitively expensive. Adding a cheap **$1\times 1$ conv before $3\times 3$ and $5\times 5$ branches** compresses channels first (e.g., $192 \to 16 \to 5\times 5 \to 32$), slashing FLOPs by $>10\times$!
- **Other Key Innovations:**
  - **22 layers deep**, yet only **~5 Million parameters** (eliminated FC layers using **Global Average Pooling**!).
  - **2 Auxiliary Classifiers** attached to intermediate layers during training to inject extra gradient flow and combat vanishing gradients (discarded at inference time).

### C. ResNet (He et al., 2015 — ResNet-34 / 50 / 101 / 152)
- **The Degradation Problem:** Simply stacking plain layers beyond ~20 layers caused *both training and test error* to rise (not overfitting—an optimization failure where deep layers struggle to approximate the simple identity mapping).
- **The Residual Block Solution:**
  Instead of learning a direct mapping $H(x)$, force stacked layers to learn the **residual mapping**:
  $$\mathcal{F}(x) = H(x) - x \implies H(x) = \mathcal{F}(x) + x$$
  - **Gradient Flow Advantage:** During backpropagation:
    $$\frac{\partial \mathcal{L}}{\partial x} = \frac{\partial \mathcal{L}}{\partial H} \left(1 + \frac{\partial \mathcal{F}(x)}{\partial x}\right)$$
    The additive **`+ 1`** creates an unimpeded **gradient superhighway** directly back to early layers, eliminating vanishing gradients even at $152+$ layers!
- **Two Block Designs:**
  1. **Basic Block (ResNet-18, ResNet-34):** Two $3\times 3$ Conv layers + identity skip.
  2. **Bottleneck Block (ResNet-50, 101, 152):** **`1x1` (reduce channels) $\to$ `3x3` (spatial conv) $\to$ `1x1` (expand channels $4\times$)** + identity skip.
- **Projection Shortcut ($W_s x$):** When spatial dimensions change (`stride=2`) or channel count changes, pass $x$ through a $1\times 1$ conv with `stride=2` so dimensions match before addition: $y = \mathcal{F}(x) + W_s x$.

---

## 4. Side-by-Side Comparison & Worked Calculation

### Architecture Comparison Matrix

| Metric | **VGG-16 (2014)** | **GoogLeNet (2014)** | **ResNet-50 (2015)** | **ResNet-152 (2015)** |
| :--- | :---: | :---: | :---: | :---: |
| **Depth (Layers)** | $16$ | $22$ | $50$ | $152$ |
| **Parameters** | $\sim 138\text{M}$ | $\sim 5\text{M}$ (or $6.8\text{M}$ w/ aux) | $\sim 25.6\text{M}$ | $\sim 60.2\text{M}$ |
| **Core Building Block** | Stacked $3\times 3$ Convs | Inception ($1\times 1$ bottleneck + parallel) | Residual Bottleneck + Skip | Residual Bottleneck + Skip |
| **Classifier Head** | $3$ Heavy FC Layers | Global Avg Pool + Linear | Global Avg Pool + Linear | Global Avg Pool + Linear |
| **ImageNet Top-5 Error** | $7.3\%$ | $6.7\%$ | $3.57\%$ (ensemble) | $3.57\%$ |

### Worked Example: How Much Does GoogLeNet's $1\times 1$ Bottleneck Save?
Suppose input shape is **$28 \times 28 \times 192$**, and we want **$32$ output channels** using **$5 \times 5$ convolution ($P=2$)**.

1. **Naïve Direct $5\times 5$ Conv:**
   $$\text{MACs} = 28 \times 28 \times 32 \times (5 \times 5 \times 192) = 25,088 \times 4,800 = \mathbf{120,422,400\text{ (\sim 120.4M)}}$$

2. **With GoogLeNet $1\times 1$ Bottleneck ($192 \to 16 \to 32$):**
   - Step 1 ($1\times 1$ conv, $192 \to 16$): $28 \times 28 \times 16 \times (1 \times 1 \times 192) = \mathbf{2,408,448}$
   - Step 2 ($5\times 5$ conv, $16 \to 32$): $28 \times 28 \times 32 \times (5 \times 5 \times 16) = \mathbf{10,035,200}$
   - **Total MACs:** $2.41\text{M} + 10.04\text{M} = \mathbf{12.44\text{M}}$

**Compute Reduction:** Almost **$10\times$ fewer operations** ($\sim 120.4\text{M} \to 12.4\text{M}$) for the exact same output spatial & channel shape!

---

## 5. Quick Revision Bullets

* **VGGNet:** Proved **depth + uniform $3\times 3$ filters** beat large filters; huge **$138\text{M}$ params** mostly in FC layers.
* **GoogLeNet:** Introduced **Inception parallel multi-scale branches**, **$1\times 1$ bottleneck compression** ($\sim 10\times$ compute drop), **GAP**, and **auxiliary classifiers**; only **$5\text{M}$ params**.
* **ResNet:** Solved the **degradation problem** via **residual skip connections ($H(x) = \mathcal{F}(x) + x$)**, giving backpropagation an additive `+1` gradient highway to train 152+ layers.
* **ResNet-50 Bottleneck:** Uses **`1x1 -> 3x3 -> 1x1`** (shrink channels $\to$ process spatially $\to$ expand channels) to keep deeper ResNets computationally efficient.
