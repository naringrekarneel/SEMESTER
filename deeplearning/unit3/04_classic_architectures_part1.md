# Topic 04: Classic CNN Architectures — Part 1 (LeNet-5, AlexNet, ZF-Net)

---

## 1. Simple Explanation

### ELI5 Intuition
Think of these three networks as the first three generations of airplanes:
- **LeNet-5 (1998):** The Wright Flyer—small, simple, proved that sliding filters + pooling + backprop could read handwritten bank checks!
- **AlexNet (2012):** The first commercial jet—scaled up massively onto GPUs, swapped sluggish activations for **ReLU**, added **Dropout**, and crushed traditional computer vision on ImageNet.
- **ZF-Net (2013):** Engineers opened the jet engine with X-ray vision (**DeconvNet**) to inspect what AlexNet's filters were actually seeing, spotted blurry blind spots in Layer 1, fixed the filter size and stride, and beat AlexNet!

### Technical Explanation
The period from 1998 to 2013 transformed CNNs from niche digit classifiers into the dominant backbone of all modern computer vision. Studying **LeNet-5**, **AlexNet**, and **ZF-Net** reveals *why* specific architectural design choices (ReLU, smaller strides, GPUs, data augmentation, Dropout) unlocked deep learning at scale.

---

## 2. Real-World Intuition & Examples

- **LeNet-5:** Deployed commercially in ATMs and postal sorting systems in the late 1990s to read handwritten zip codes and bank checks (MNIST).
- **AlexNet:** Triggered the modern Deep Learning boom by winning **ILSVRC 2012** (ImageNet) with a **Top-5 error of 15.3%**, beating the runner-up handcrafted SIFT/FV model (26.2%) by over **10.8 percentage points**.
- **ZF-Net:** Won **ILSVRC 2013** (14.8% Top-5 error) not by inventing an entirely new paradigm, but by systematically diagnosing AlexNet's internal feature visualizations.

---

## 3. Architecture Breakdown & Key Innovations

### A. LeNet-5 (Yann LeCun, 1998)
- **Input:** $32 \times 32 \times 1$ grayscale digit images.
- **Architecture:** `Conv(5x5, 6) -> AvgPool(2x2, S=2) -> Conv(5x5, 16) -> AvgPool(2x2, S=2) -> Conv/FC(120) -> FC(84) -> Output(10)`
- **Total Parameters:** $\approx 60,000$ ($60\text{K}$).
- **Key Characteristics:**
  - Established the classic repeating **`Conv -> Pool -> Conv -> Pool -> FC`** blueprint.
  - Used **Tanh / Sigmoid** activations and **Average Pooling** (standard before ReLU & MaxPool became dominant).

### B. AlexNet (Krizhevsky, Sutskever, Hinton, 2012)
- **Input:** $227 \times 227 \times 3$ RGB images (often misquoted in the original paper as $224 \times 224$; mathematically $227$ produces exact $55\times 55$ output with $11\times 11, S=4$).
- **Architecture:** **8 learnable layers** ($5$ Conv + $3$ FC), ending in $1,000$-way Softmax.
- **Total Parameters:** $\approx \mathbf{60\text{ million}}$ (mostly concentrated in the huge `FC-4096` layers!).
- **5 Game-Changing Innovations:**
  1. **ReLU Activation ($\max(0, x)$):** Trained $\approx 6\times$ faster than $\tanh$ by avoiding saturation gradients for positive values.
  2. **Multi-GPU Training:** Split network channels across two GTX 580 GPUs (3GB VRAM each).
  3. **Overlapping Max Pooling:** Used $3 \times 3$ pooling with $S = 2$ ($k > S$), slightly reducing overfitting vs non-overlapping $2 \times 2, S=2$.
  4. **Dropout ($p = 0.5$) & Data Augmentation:** Prevented massive overfitting in the `FC` layers (random crops, horizontal flips, PCA color jittering).
  5. **Local Response Normalization (LRN):** Inspired by lateral inhibition in biological neurons (later replaced by BatchNorm).

### C. ZF-Net (Zeiler & Fergus, 2013)
- **Core Idea:** Used a **Deconvolutional Network (DeconvNet)** to project intermediate feature activations back into pixel space to audit AlexNet.
- **2 Critical Bugs Found in AlexNet via Visualization:**
  1. AlexNet's Layer 1 used a huge **`11x11` filter with `stride=4`**, which missed fine-grained details and produced aliased, noisy feature visualizations.
  2. Layer 2 had dead/dominated features due to excessive early downsampling.
- **ZF-Net Fixes:**
  - Shrunk Layer 1 filter from **$11 \times 11, S=4$ $\longrightarrow$ $7 \times 7, S=2$**.
  - Doubled/expanded filters in deeper Conv layers ($512, 1024, 512$ channels).
- **Lesson for CNN Design:** Large early strides destroy high-frequency spatial information; smaller filters + smaller strides preserve richer features.

---

## 4. Comparison Table & Worked Dimension Check

### Architectural Comparison

| Feature | **LeNet-5 (1998)** | **AlexNet (2012)** | **ZF-Net (2013)** |
| :--- | :--- | :--- | :--- |
| **Input Size** | $32 \times 32 \times 1$ | $227 \times 227 \times 3$ | $224 \times 224 \times 3$ |
| **Depth (Learnable Layers)** | $5$ ($2$ Conv + $3$ FC) | $8$ ($5$ Conv + $3$ FC) | $8$ ($5$ Conv + $3$ FC) |
| **First Conv Layer** | $5\times 5$, $S=1$, $6$ filters | $11\times 11$, $S=4$, $96$ filters | $7\times 7$, $S=2$, $96$ filters |
| **Activation Function** | $\tanh$ / Sigmoid | **ReLU** | **ReLU** |
| **Pooling Type** | Average Pooling ($2\times 2, S=2$) | Overlapping MaxPool ($3\times 3, S=2$) | Overlapping MaxPool ($3\times 3, S=2$) |
| **Regularization** | Minimal | **Dropout ($0.5$)** + Data Aug + LRN | Dropout + Data Aug + LRN |
| **Total Parameters** | $\sim 60\text{K}$ | $\sim 60\text{M}$ | $\sim 60\text{M}$ |
| **ImageNet Top-5 Error** | N/A (MNIST) | $15.3\%$ | $14.8\%$ |

### Worked Check: Why AlexNet Needed $227 \times 227$ (and ZF-Net's Fix)
Verify AlexNet's Conv1 output size:
- Input $W = 227$, Kernel $K = 11$, Padding $P = 0$, Stride $S = 4$:
  $$W_{\text{out}} = \left\lfloor \frac{227 - 11 + 0}{4} \right\rfloor + 1 = \frac{216}{4} + 1 = 54 + 1 = \mathbf{55}$$
  Output volume: **$55 \times 55 \times 96$**.
- Conv1 Parameters:
  $$(11 \times 11 \times 3 + 1) \times 96 = 364 \times 96 = \mathbf{34,944}$$
- Compare to AlexNet's **FC6** layer (`9216 -> 4096` after $6\times 6\times 256$ pool5):
  $$(9216 + 1) \times 4096 \approx \mathbf{37.7\text{ million}}$$
  Over **60% of AlexNet's total parameters** lived inside a single Fully Connected layer!

---

## 5. Quick Revision Bullets

* **LeNet-5 (1998):** Blueprint of CNNs (`Conv -> AvgPool -> Conv -> AvgPool -> FC`), $\tanh$ activation, $60\text{K}$ params, MNIST digits.
* **AlexNet (2012):** Sparked the DL revolution; introduced **ReLU**, **Dropout**, **Overlapping MaxPool**, **Data Augmentation**, and **GPU parallel training** ($60\text{M}$ params, $15.3\%$ Top-5 error).
* **ZF-Net (2013):** Introduced **DeconvNet** visualization to debug CNNs; proved AlexNet's `11x11, S=4` Conv1 was too coarse and refined it to **`7x7, S=2`** ($14.8\%$ Top-5 error).
* **Key Historical Takeaway:** Moving from AlexNet to ZF-Net established the golden rule: **use smaller filters and smaller strides in early layers** (which directly inspired VGGNet's $3\times 3, S=1$ design).
