# Topic 06: Classic CNN Architectures — ZF-Net and VGGNet

> **Topic 6 of 14** $\cdot$ **High Exam Importance**

---

# PART A: ZF-Net (2013)

## 1. What Is ZF-Net? (ELI5 Intuition)

Imagine AlexNet as a student learning to recognize images who occasionally misses fine details because its very first glance is too blurry and coarse. **ZF-Net** sharpens that first glance!

> **Exam Definition:**  
> **ZF-Net (Zeiler and Fergus Network)**, introduced by Matthew Zeiler and Rob Fergus in 2013, won ILSVRC 2013 by refining AlexNet's early hyperparameters and pioneering **DeconvNet** visualization to diagnose and interpret what intermediate CNN layers actually learn.

---

## 2. Improvements Introduced by ZF-Net Over AlexNet

By visualizing AlexNet's intermediate activations, Zeiler and Fergus discovered that AlexNet's large first-layer filter and stride caused aliasing and lost fine detail. They modified Layer 1 cleanly:

| Parameter (Conv1) | **AlexNet (2012)** | **ZF-Net (2013)** |
| :--- | :---: | :---: |
| **First Layer Filter Size** | $11 \times 11$ | **$7 \times 7$** |
| **First Layer Stride** | $4$ | **$2$** |
| **ImageNet Top-5 Error** | $15.3\%$ | **$14.8\%$** |

### Why Does This Matter?
- **Smaller filters ($7 \times 7$)** preserve finer, high-frequency visual details.
- **Smaller stride ($2$)** evaluates denser overlapping positions, retaining significantly more spatial information in early feature maps.

---

## 3. Special Feature: Deconvolutional Network (DeconvNet)

Normally, a CNN maps an image forward into abstract feature maps:

```
Input Image  --->  Convolution + ReLU + MaxPool  --->  Feature Maps
```

**ZF-Net's key contribution:** It attached a **DeconvNet** to reverse the flow from any intermediate activation back down to **input pixel space**, using:
- **Unpooling** (using stored max-location switches),
- **Rectification** (ReLU), and
- **Filtering** (transposed filter matrices).

This allowed researchers to literally see *what image patterns excited each layer*:
- **Early layers:** Edges, corners, and color blobs.
- **Middle layers:** Textures, meshes, and object parts (dog faces, wheels).
- **Deeper layers:** Complete semantic objects and poses.

> **Why ZF-Net Matters:** It shifted CNN design from blind trial-and-error to **visual diagnostics and architectural debugging**.

---

# PART B: VGGNet (2014)

## 4. What Is VGGNet? (ELI5 Intuition)

Instead of trying to inspect a face all at once using a massive magnifying glass, imagine examining small details layer by layer: first lines/edges $\to$ then eyes/nose/mouth $\to$ then facial geometry $\to$ finally the whole face.

**VGGNet** (Karen Simonyan and Andrew Zisserman, 2014) proved that **depth with small, uniform filters** outperforms shallower networks with huge filters.

---

## 5. Core Design Philosophy of VGGNet

VGGNet standardized a remarkably clean, uniform recipe:
- Exclusively **$3 \times 3$ convolution filters**
- **Stride $= 1$**, **Padding $= 1$** (Same Padding — preserves $H \times W$ inside each block)
- **$2 \times 2$ Max Pooling with Stride $= 2$** (halves $H, W$ after each block)
- Doubles filter count as depth grows ($64 \to 128 \to 256 \to 512$)

---

## 6. Why Stack Small $3 \times 3$ Filters Instead of Larger Filters? (Exam & Interview Favorite!)

Suppose we want an effective receptive field of **$5 \times 5$**:
- **Option A:** Use **one $5 \times 5$** convolution layer.
- **Option B:** Stack **two $3 \times 3$** convolution layers.

Both cover the exact same **$5 \times 5$** region of input pixels! Yet Option B wins on **two crucial metrics**:

1. **More Non-Linearity:** Two stacked $3 \times 3$ layers pass through **two ReLU activation layers** instead of one, making the decision function far more expressive.
2. **Fewer Parameters:** For a standard convolutional layer (ignoring bias):

$$
P = K \times K \times C_{\text{in}} \times C_{\text{out}}
$$

Where $K$ is kernel size, $C_{\text{in}}$ is input channels, and $C_{\text{out}}$ is output channels. Assuming $C_{\text{in}} = C_{\text{out}} = C$:

- **One $5 \times 5$ convolution:**

$$
P_{5\times 5} = 5 \times 5 \times C \times C = 25C^2
$$

- **Two stacked $3 \times 3$ convolutions:**

$$
P_{2 \times (3\times 3)} = 2 \times (3 \times 3 \times C \times C) = 18C^2
$$

> **Key Insight:** Stacking two $3 \times 3$ layers achieves the same $5 \times 5$ receptive field with **$28\%$ fewer parameters** ($18C^2$ vs $25C^2$) and **more non-linear transformations**! Similarly, **three $3 \times 3$ layers** match a $7 \times 7$ receptive field using only **$27C^2$ vs $49C^2$** ($45\%$ savings).

---

## 7. VGG-16 Architecture Breakdown

VGG-16 has **16 learnable weight layers**: **$13$ Convolutional layers** + **$3$ Fully Connected layers** across 5 blocks.

**Input Image:** $224 \times 224 \times 3$

| Block | Convolutional Layers ($3 \times 3, P=1, S=1$) | Output After $2 \times 2$ MaxPool ($S=2$) |
| :---: | :--- | :---: |
| **Block 1** | $2 \times \text{Conv}(64)$ | $112 \times 112 \times 64$ |
| **Block 2** | $2 \times \text{Conv}(128)$ | $56 \times 56 \times 128$ |
| **Block 3** | $3 \times \text{Conv}(256)$ | $28 \times 28 \times 256$ |
| **Block 4** | $3 \times \text{Conv}(512)$ | $14 \times 14 \times 512$ |
| **Block 5** | $3 \times \text{Conv}(512)$ | $7 \times 7 \times 512$ |

After Block 5, the $7 \times 7 \times 512$ volume is flattened:

$$
7 \times 7 \times 512 = 25,088 \text{ features}
$$

Followed by the classifier head:

```
Flatten (25,088) ---> FC (4096) + ReLU ---> FC (4096) + ReLU ---> FC (1000) + Softmax
```

---

## 8. VGG-16 vs. VGG-19 Comparison

| Feature | **VGG-16** | **VGG-19** |
| :--- | :---: | :---: |
| **Convolutional Layers** | $13$ | $16$ |
| **Fully Connected Layers** | $3$ | $3$ |
| **Total Weight Layers** | **$16$** | **$19$** |
| **Approximate Parameters** | $\sim 138\text{ million}$ | $\sim 144\text{ million}$ |

*(The extra 3 convolutional layers in VGG-19 are added to Blocks 3, 4, and 5—one extra $3 \times 3$ layer in each).*

---

## 9. Advantages and Disadvantages of VGGNet

| Advantages | Disadvantages |
| :--- | :--- |
| Clean, simple, uniform $3 \times 3$ modular design | Massive parameter count ($\sim 138\text{M}$–$144\text{M}$) |
| Captures rich hierarchical visual representations | Heavy memory consumption during training |
| Excellent general-purpose **transfer learning** & style-transfer backbone | Slow inference & high FLOPs; lacks skip connections for ultra-deep scaling |

---

## 10. ZF-Net vs. VGGNet Summary

| Feature | **ZF-Net (2013)** | **VGGNet (2014)** |
| :--- | :--- | :--- |
| **Researchers** | Matthew Zeiler & Rob Fergus | Karen Simonyan & Andrew Zisserman |
| **Core Basis** | Tuned & diagnosed AlexNet | Pure deep uniform CNN design |
| **Main Contribution** | **DeconvNet** visualization + smaller early filter/stride | Deep architecture with **stacked $3 \times 3$ filters** |
| **Early Layer Design** | $7 \times 7$, Stride $2$ | Uniform $3 \times 3$, Stride $1$, Padding $1$ |
| **Notable Variants** | ZF-5 | VGG-16, VGG-19 |

---

## 11. Exam-Ready Quick Revision

- **ZF-Net (2013):** Improved AlexNet by shrinking Conv1 from $11 \times 11, S=4 \to \mathbf{7 \times 7, S=2}$; introduced **DeconvNet** to visualize feature activations.
- **VGGNet (2014):** Simonyan & Zisserman; proved deeper networks with small **$3 \times 3$ filters** outperform large kernels.
- **VGG-16:** **$13$ Conv + $3$ FC $= 16$ weight layers** ($\sim 138\text{M}$ parameters, most inside `FC-4096`).
- **VGG-19:** **$16$ Conv + $3$ FC $= 19$ weight layers** ($\sim 144\text{M}$ parameters).
- **Main Limitation of VGG:** Very large memory & parameter footprint.

---

## 12. Practice Questions (With Answers)

### Conceptual Questions
1. **What was one major architectural improvement introduced by ZF-Net over AlexNet?**  
   *Answer:* Changing the first convolutional filter from **$11 \times 11$ (stride $4$)** to **$7 \times 7$ (stride $2$)** to retain finer spatial details.
2. **What was the main purpose of DeconvNet in ZF-Net?**  
   *Answer:* To **visualize what intermediate CNN filters/activations learn** by projecting feature maps back into pixel space.
3. **How many convolutional layers does VGG-16 contain?**  
   *Answer:* **$13$ convolutional layers** (plus $3$ fully connected layers $= 16$ total weight layers).

### Practical Question
**If a CNN stacks three consecutive $3 \times 3$ convolution layers (with $\text{Stride} = 1$ and no dilation), what is their theoretical effective receptive field?**

- Layer 1 covers $3 \times 3$.
- Layer 2 adds $k - 1 = 2 \implies 5 \times 5$.
- Layer 3 adds $k - 1 = 2 \implies \mathbf{7 \times 7}$.

Using the general formula $\text{RF} = 1 + n(k - 1)$ for $n = 3, k = 3$:

$$
\text{RF} = 1 + 3(3 - 1) = \boxed{7 \times 7}
$$
