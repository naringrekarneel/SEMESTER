# Topic 03: CNN Architecture Design

---

## 1. Simple Explanation

### ELI5 Intuition
Building a CNN is like organizing an assembly line in a factory:
1. **Early Stations (Conv + ReLU):** Look for tiny raw parts (lines, corners, colors) across the whole blueprint.
2. **Compression Stations (Pooling / Strided Conv):** Shrink the blueprint while keeping the important part locations, so later workers can see bigger patterns.
3. **Deep Stations (More Conv + ReLU):** Assemble tiny parts into engines, doors, and wheels.
4. **Decision Office (GAP / Flatten + Fully Connected + Softmax):** Reads the summary sheet and decides: *"This is 94% a Car, 5% a Truck."*

### Technical Explanation
Standard **CNN Architecture Design** follows a structured hierarchical pattern:

$$\text{Input} \longrightarrow \Big[\text{Conv} \to \text{BatchNorm} \to \text{ReLU} \to (\text{Pool})\Big] \times N \longrightarrow \text{Flatten or GAP} \longrightarrow \text{FC / Classifier} \longrightarrow \text{Softmax}$$

As data flows deeper through a well-designed CNN:
- **Spatial dimensions ($H, W$) monotonically decrease** (via pooling or `stride=2` convs) to expand the receptive field and reduce compute.
- **Channel depth ($C$) monotonically increases** (commonly doubling at each stage: $3 \to 64 \to 128 \to 256 \to 512$) so the network can encode a richer vocabulary of complex semantic concepts.

---

## 2. Real-World Intuition & Examples

- **Balanced Compute Budget across Stages:** When spatial resolution halves ($H/2, W/2$), total spatial locations drop by $4\times$. Doubling the channels ($2C$) increases filter compute by only $2\times$—meaning doubling channels every time spatial size halves keeps FLOPs per layer roughly balanced!
- **$1 \times 1$ Convolutions (Network-in-Network / Bottlenecks):** A $1 \times 1$ filter does not look at neighboring pixels at all; instead, it performs a learned **linear combination across channels** at every single pixel, acting as a cheap per-pixel MLP to compress or expand channel depth ($C_{\text{in}} \to C_{\text{out}}$) without changing $H \times W$.

---

## 3. Key Formulas, Concepts, and Algorithms

### A. Canonical Layer Ordering Best Practice
1. **Conv2d** (`bias=False` if followed immediately by BatchNorm)
2. **Batch Normalization (BatchNorm2d):** Normalizes activations across the mini-batch to stabilize gradients and accelerate convergence.
3. **Non-Linearity (ReLU / GELU):** Introduces non-linearity (`max(0, x)`); without it, stacked convolutions collapse into a single linear transformation.
4. **Downsampling (MaxPool2d or `stride=2` Conv):** Shrinks spatial grid.

### B. Computational Cost: FLOPs / MACs Formula
Multiply-Accumulate operations (MACs) for one Conv2d layer (ignoring bias):

$$\text{MACs} = H_{\text{out}} \times W_{\text{out}} \times C_{\text{out}} \times (k_H \times k_W \times C_{\text{in}})$$

$$\text{FLOPs} \approx 2 \times \text{MACs}$$

*(1 multiply + 1 add = 2 floating-point operations).*

> **Must-Remember Design Rule (Why $3\times 3$ Won):**  
> Two stacked $3 \times 3$ convolutions have the **exact same effective receptive field ($5 \times 5$)** as one $5 \times 5$ convolution, yet use **fewer parameters** ($2 \times 3^2 = 18 C^2$ vs $5^2 = 25 C^2$, a $28\%$ reduction) and inject **2 non-linearities (ReLUs)** instead of 1!

### C. Why Replace `Flatten + Dense` with `Global Average Pooling (GAP)`?
Suppose the final Conv feature map is $7 \times 7 \times 512$ and we have $1,000$ output classes:
- **`Flatten` + `Linear(25088, 1000)`:** Creates **$25,088 \times 1,000 = 25.08\text{ million}$ parameters** in a single layer (huge memory & overfitting risk, fixed input image size required).
- **`GAP` + `Linear(512, 1000)`:** Creates **$512 \times 1,000 = 512,000$ parameters** ($49\times$ reduction!) AND makes the CNN **input-resolution agnostic**.

### D. $1 \times 1$ Convolution (Pointwise Convolution)
- Kernel size $k_H = k_W = 1$, $P = 0$, $S = 1$.
- Output $H, W$ remains unchanged; channel depth changes from $C_{\text{in}} \to C_{\text{out}}$.
- Params $= (1 \cdot 1 \cdot C_{\text{in}} + 1) \cdot C_{\text{out}}$.
- **Uses:** Dimensionality reduction (bottlenecks in GoogLeNet/ResNet), cross-channel feature mixing, replacing FC layers (Fully Convolutional Networks).

---

## 4. Step-by-Step Worked Example: Full CNN Shape & Parameter Audit

Design & trace an image classifier for **$32 \times 32 \times 3$ CIFAR-10 images ($10$ classes)**:

| Layer | Configuration | Output Shape $(H \times W \times C)$ | Trainable Parameters (with bias) |
| :--- | :--- | :--- | :--- |
| **Input** | RGB Image | $32 \times 32 \times 3$ | $0$ |
| **Conv1 + ReLU** | $32$ filters, $3\times 3$, $P=1, S=1$ | $32 \times 32 \times 32$ | $(3\cdot 3\cdot 3 + 1)\cdot 32 = \mathbf{896}$ |
| **Pool1** | MaxPool $2\times 2, S=2$ | $16 \times 16 \times 32$ | $0$ |
| **Conv2 + ReLU** | $64$ filters, $3\times 3$, $P=1, S=1$ | $16 \times 16 \times 64$ | $(3\cdot 3\cdot 32 + 1)\cdot 64 = \mathbf{18,496}$ |
| **Pool2** | MaxPool $2\times 2, S=2$ | $8 \times 8 \times 64$ | $0$ |
| **Conv3 + ReLU** | $128$ filters, $3\times 3$, $P=1, S=1$ | $8 \times 8 \times 128$ | $(3\cdot 3\cdot 64 + 1)\cdot 128 = \mathbf{73,856}$ |
| **GAP** | Global Avg Pool ($8\times 8 \to 1\times 1$) | $1 \times 1 \times 128$ | $0$ |
| **FC (Classifier)** | Linear $128 \to 10$ | $10$ | $(128 + 1)\cdot 10 = \mathbf{1,290}$ |
| **Total** | | | **$94,538$ parameters** |

```python
import torch
import torch.nn as nn

class SimpleCNN(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 32, kernel_size=3, padding=1, bias=False),
            nn.BatchNorm2d(32),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),

            nn.Conv2d(32, 64, kernel_size=3, padding=1, bias=False),
            nn.BatchNorm2d(64),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),

            nn.Conv2d(64, 128, kernel_size=3, padding=1, bias=False),
            nn.BatchNorm2d(128),
            nn.ReLU(inplace=True),
            nn.AdaptiveAvgPool2d((1, 1)),
        )
        self.classifier = nn.Linear(128, num_classes)

    def forward(self, x):
        x = self.features(x)
        x = torch.flatten(x, 1)  # (B, 128)
        return self.classifier(x)
```

---

## 5. Quick Revision Bullets

* **Pyramid Design Rule:** As depth increases, **spatial size ($H, W$) shrinks** while **channel depth ($C$) grows** ($64 \to 128 \to 256 \to 512$).
* **Receptive Field Efficiency:** Stack small $3 \times 3$ filters instead of large $5 \times 5$ or $7 \times 7$ filters $\implies$ fewer parameters + deeper non-linearity.
* **$1 \times 1$ Convolution:** Acts as a per-pixel cross-channel MLP; essential for **channel bottleneck reduction** ($C_{\text{in}} \to C_{\text{out}}$) without changing $H, W$.
* **Memory vs Params Bottleneck:** Early layers have **huge activation memory** (large $H \times W$) and few parameters; deep/FC layers have **huge parameters** and tiny activation maps.
* **GAP Advantage:** Eliminates rigid input size constraints and cuts millions of classifier parameters compared to `Flatten + Linear`.
