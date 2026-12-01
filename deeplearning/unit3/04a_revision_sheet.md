# Revision Checkpoint I (Topics 01–04)

> **Covers:** `01_convolution_operation` $\cdot$ `02_padding_stride_and_pooling` $\cdot$ `03_cnn_architecture_design` $\cdot$ `04_classic_architectures_part1`

---

## 1. How These 4 Topics Connect Together

1. **Topic 01 (Convolution Operation)** explains *how* a single sliding 3D kernel extracts spatial patterns using **local connectivity** and **parameter sharing**, independent of image size.
2. **Topic 02 (Padding, Stride & Pooling)** shows *how to control spatial resolution*: **padding** preserves border geometry (`Same` vs `Valid`), **stride** & **pooling** downsample spatial size ($H, W$) with **0 pooling parameters**, expanding the receptive field.
3. **Topic 03 (CNN Architecture Design)** combines Convs, BatchNorm, ReLU, Pooling, **$1 \times 1$ convolutions**, and **GAP** into multi-stage pyramids where spatial size shrinks ($H, W \downarrow$) as channel depth grows ($C \uparrow$).
4. **Topic 04 (LeNet, AlexNet, ZF-Net)** demonstrates the historical validation of these exact rules—moving from $\tanh$/AvgPool (LeNet) to ReLU/Dropout/GPUs (AlexNet), and then using visualization (ZF-Net) to shrink coarse `11x11, S=4` filters into finer `7x7, S=2` filters.

---

## 2. Master Formula & Reference Cheat Sheet

| Concept | Essential Formula / Rule | Must-Remember Fact |
| :--- | :--- | :--- |
| **Output Spatial Size** | $W_{\text{out}} = \left\lfloor \frac{W - K + 2P}{S} \right\rfloor + 1$ | Works identically for both `Conv2d` and `Pool2d`. |
| **Same Padding ($S=1$)** | $P = \frac{K - 1}{2}$ (odd $K$) | $K=3 \implies P=1$; $K=5 \implies P=2$. |
| **Conv Layer Parameters** | $(k_H \cdot k_W \cdot C_{\text{in}} + 1) \cdot C_{\text{out}}$ | **Independent** of input $H, W$. |
| **Pool Layer Parameters** | $0$ | Pooling never mixes channels ($C_{\text{out}} = C_{\text{in}}$). |
| **Conv Layer MACs** | $H_{\text{out}} \cdot W_{\text{out}} \cdot C_{\text{out}} \cdot k_H \cdot k_W \cdot C_{\text{in}}$ | $\text{FLOPs} \approx 2 \times \text{MACs}$. |
| **Two $3\times 3$ vs One $5\times 5$** | Same $5\times 5$ Receptive Field | $28\%$ fewer parameters ($18C^2$ vs $25C^2$) + 2 ReLUs. |

---

## 3. Classic Architectures Quick Snapshot (Part 1)

| Model | Year | First Layer | Activation | Pooling | Major Contribution |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **LeNet-5** | 1998 | $5\times 5, S=1$ | $\tanh$ | AvgPool ($2\times 2, S=2$) | First successful end-to-end digit CNN |
| **AlexNet** | 2012 | $11\times 11, S=4$ | ReLU | Overlapping MaxPool ($3\times 3, S=2$) | ReLU, Dropout, GPUs, ImageNet breakthrough |
| **ZF-Net** | 2013 | $7\times 7, S=2$ | ReLU | Overlapping MaxPool ($3\times 3, S=2$) | DeconvNet debugging; smaller early filters/strides |

---

## 4. High-Yield Exam Self-Check (With Solutions)

1. **Q: Why do early CNN layers hold most of the GPU activation memory, while FC layers hold most of the parameters?**  
   **A:** Early feature maps have huge spatial dimensions (e.g., $224 \times 224 \times 64 \approx 3.2\text{M}$ values per image) but tiny $3\times 3$ kernels (few weights). Conversely, FC layers connect thousands of flattened neurons densely ($9216 \times 4096 \approx 37.7\text{M}$ weights) while holding only a tiny 1D vector of activations.

2. **Q: Calculate the output shape and parameter count when a $64 \times 64 \times 16$ volume enters a `Conv2d` with $48$ filters of $3\times 3$, $P=1, S=2$ (with bias).**  
   **A:**
   - Spatial size: $\lfloor (64 - 3 + 2)/2 \rfloor + 1 = \lfloor 63/2 \rfloor + 1 = 31 + 1 = 32$.
   - Output shape: **$32 \times 32 \times 48$**.
   - Parameters: $(3 \times 3 \times 16 + 1) \times 48 = 145 \times 48 = \mathbf{6,960}$.
