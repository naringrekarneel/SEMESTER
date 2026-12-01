# Topic 02: Padding, Stride, and Pooling

---

## 1. Simple Explanation

### ELI5 Intuition
- **Padding:** Suppose you are tracing a stencil near the edge of a sheet of paper, and the stencil hangs off the border. If you tape blank scrap paper around all four edges first, you can trace the corners properly without shrinking your drawing. That extra border of zeros is **padding**.
- **Stride:** Instead of sliding your flashlight 1 millimeter at a time, you take bigger 2-inch jumps across the painting. Bigger jumps (**stride > 1**) finish faster and produce a smaller summary map.
- **Pooling:** Imagine summarizing a high-resolution photo of a crowd into a smaller grid by keeping only the loudest person (Max Pooling) or average height (Average Pooling) in every $2 \times 2$ block. You shrink the size while keeping the most important information.

### Technical Explanation
Raw convolution without padding or pooling has two practical issues:
1. **Border Information Loss & Spatial Shrinkage:** Corner and edge pixels are touched by the sliding kernel far fewer times than center pixels, and every unpadded $k \times k$ ($k > 1$) convolution shrinks the spatial map ($H, W$). Deep networks would shrink to $1 \times 1$ after just a few layers.
2. **Spatial Sensitivity & Compute Cost:** Convolutional feature maps remain large and sensitive to tiny pixel shifts. **Stride** and **Pooling** perform controlled **spatial downsampling**, reducing memory/FLOPs, expanding the **effective receptive field**, and introducing **local translation invariance**.

---

## 2. Real-World Intuition & Examples

- **Zero Padding (`SAME`) in ResNet / VGG:** Keeps spatial dimensions constant across dozens of layers so deeper networks don't collapse spatially before extracting semantic features.
- **Strided Convolutions in Modern CNNs:** Modern architectures (e.g., ResNet, YOLO) frequently replace pooling layers with `stride=2` convolutions so the network *learns* how to downsample instead of using a fixed rule.
- **Max Pooling vs. Global Average Pooling (GAP):**
  - *Max Pooling* preserves strong edge/feature activations (great for object classification).
  - *Global Average Pooling* collapses each $H \times W$ feature map directly to a single number ($1 \times 1 \times C$), replacing huge Fully Connected layers at the end of modern CNNs.

---

## 3. Key Formulas, Concepts, and Algorithms

### A. Output Spatial Dimension Formula (Must-Remember!)
Given input size $W$ (or $H$), kernel size $K$, padding $P$, and stride $S$:

$$W_{\text{out}} = \left\lfloor \frac{W - K + 2P}{S} \right\rfloor + 1$$

*(Note: For dilated convolution with dilation factor $d$, replace $K$ with effective kernel $K_{\text{eff}} = K + (K - 1)(d - 1)$).*

### B. Padding Modes
| Mode | Formula / Value | Effect on Size ($S = 1$) | Usage |
| :--- | :--- | :--- | :--- |
| **Valid Padding** | $P = 0$ | Shrinks: $W_{\text{out}} = W - K + 1$ | When border artifacts are unwanted or shrinking is desired |
| **Same Padding** | $P = \frac{K - 1}{2}$ (for odd $K$, $S=1$) | Preserves size: $W_{\text{out}} = W$ | Standard default in VGG, ResNet, U-Net (`3x3` $\to P=1$) |
| **Full Padding** | $P = K - 1$ | Expands: $W_{\text{out}} = W + K - 1$ | Signal processing / transposed convolutions |

### C. Stride ($S$)
- Step size in pixels by which the kernel moves horizontally and vertically.
- $S = 2$ roughly halves both height and width ($\frac{1}{4}$ total pixels $\to$ $4\times$ compute savings in subsequent layers).

### D. Pooling Operations (Zero Trainable Parameters!)
Pooling operates **independently on each channel** ($C_{\text{out}} = C_{\text{in}}$):
$$\text{Parameters in ANY Pooling Layer} = \mathbf{0}$$

| Pooling Type | Operation | Key Characteristics |
| :--- | :--- | :--- |
| **Max Pooling** | $\max(\text{window})$ | Preserves sharpest feature activations (edges/textures); most common in early/mid layers. |
| **Average Pooling** | $\frac{1}{k^2}\sum \text{window}$ | Smooths features; captures background/context better than max pooling. |
| **Global Average Pooling (GAP)** | Averages entire $H \times W$ map per channel | Converts $(H, W, C) \to (1, 1, C)$; prevents overfitting by replacing massive FC layers. |
| **Global Max Pooling** | Takes single max over entire $H \times W$ map | Captures presence of strongest feature anywhere in image. |

> **Must-Remember Exam Point:**  
> Unlike `Conv2d` (which combines all $C_{\text{in}}$ channels into each output filter), **Pooling never mixes across channels** and has **0 learnable parameters**.

### E. Receptive Field Intuition
- **Receptive Field (RF):** The region in the original input image that influences a single activation in a deeper layer.
- Pooling ($2\times 2, S=2$) and strided convolutions ($S=2$) **double** the spatial footprint covered by subsequent $3\times 3$ kernels, allowing deep neurons to "see" entire objects rather than tiny edges.

---

## 4. Step-by-Step Worked Examples

### Example 1: Output Shape Tracking (Conv + Pool)
An input tensor has shape $32 \times 32 \times 3$ ($H \times W \times C$). It passes through:
1. **Layer 1:** `Conv2d` with $16$ filters of $5 \times 5$, $P = 2$, $S = 1$.
   $$H_1 = W_1 = \left\lfloor \frac{32 - 5 + 2(2)}{1} \right\rfloor + 1 = 31 + 1 = 32$$
   Output shape after Layer 1: **$32 \times 32 \times 16$**.

2. **Layer 2:** `MaxPool2d` with $2 \times 2$ window, $S = 2$, $P = 0$.
   $$H_2 = W_2 = \left\lfloor \frac{32 - 2 + 0}{2} \right\rfloor + 1 = 15 + 1 = 16$$
   Output shape after Layer 2: **$16 \times 16 \times 16$** (depth stays $16$, params $= 0$).

3. **Layer 3:** `Conv2d` with $32$ filters of $3 \times 3$, $P = 0$, $S = 2$.
   $$H_3 = W_3 = \left\lfloor \frac{16 - 3 + 0}{2} \right\rfloor + 1 = \lfloor 6.5 \rfloor + 1 = 7$$
   Output shape after Layer 3: **$7 \times 7 \times 32$**.

### Example 2: Manual Max Pooling vs. Average Pooling
Given a $4 \times 4$ single-channel feature map and a $2 \times 2$ window with stride $S = 2$:
$$X = \begin{bmatrix} 1 & 3 & 2 & 4 \\ 5 & 6 & 1 & 2 \\ 0 & 2 & 8 & 3 \\ 4 & 1 & 2 & 5 \end{bmatrix}$$

- **MaxPool ($2\times 2, S=2$):**
  $$\begin{bmatrix} \max(1,3,5,6) & \max(2,4,1,2) \\ \max(0,2,4,1) & \max(8,3,2,5) \end{bmatrix} = \begin{bmatrix} 6 & 4 \\ 4 & 8 \end{bmatrix}$$

- **AvgPool ($2\times 2, S=2$):**
  $$\begin{bmatrix} (1+3+5+6)/4 & (2+4+1+2)/4 \\ (0+2+4+1)/4 & (8+3+2+5)/4 \end{bmatrix} = \begin{bmatrix} 3.75 & 2.25 \\ 1.75 & 4.50 \end{bmatrix}$$

### Example 3: PyTorch Verification
```python
import torch
import torch.nn as nn

x = torch.randn(1, 3, 32, 32)
conv1 = nn.Conv2d(3, 16, kernel_size=5, padding=2, stride=1)
pool1 = nn.MaxPool2d(kernel_size=2, stride=2)
conv2 = nn.Conv2d(16, 32, kernel_size=3, padding=0, stride=2)
gap = nn.AdaptiveAvgPool2d((1, 1))  # Global Average Pooling

out = gap(conv2(pool1(conv1(x))))
print("Final shape:", out.shape)  # torch.Size([1, 32, 1, 1])
```

---

## 5. Quick Revision Bullets

* **Output Size Formula:** $\left\lfloor \frac{W - K + 2P}{S} \right\rfloor + 1$ (always apply floor division if non-integer).
* **Same Padding Rule:** For odd kernel size $K$ and $S=1$, use $P = \frac{K - 1}{2}$ ($K=3 \implies P=1$; $K=5 \implies P=2$; $K=7 \implies P=3$).
* **Pooling Parameters:** Always **0 trainable parameters**; preserves channel count ($C_{\text{out}} = C_{\text{in}}$).
* **Why Max Pooling works:** Highlights strongest local feature presence, reduces spatial size, fights overfitting, and creates small **translation invariance**.
* **Global Average Pooling (GAP):** Averages each $H \times W$ map into $1$ number; modern replacement for parameter-heavy Fully Connected layers.
