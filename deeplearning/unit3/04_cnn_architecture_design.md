# Topic 04: CNN Architecture Design

> **Topic 4 of 14** $\cdot$ **Very Important for Exams**

---

## 1. What Is CNN Architecture? (ELI5 Intuition)

Imagine building an AI system to recognize whether an image shows a cat or a dog. You cannot simply hand raw pixel integers to a computer and expect immediate comprehension—instead, you build a **pipeline of specialized layers** where each stage extracts progressively higher-level meaning:
- **Layer 1:** Detects simple edges and lines.
- **Layer 2:** Combines edges into textures and geometric shapes.
- **Layer 3:** Combines shapes into complex parts (eyes, ears, whiskers).
- **Final Layers:** Weigh all detected parts and decide: **Cat (90%) vs. Dog (10%)**.

> **Exam Definition:**  
> **CNN Architecture** is the structured arrangement of convolutional, activation, pooling, flattening, and fully connected layers that work together hierarchically to extract spatial features from images and perform tasks such as classification, detection, or segmentation.

---

## 2. Basic Architecture Flow of a CNN

```
Input Image (32x32x3)
       │
       ▼
[ Convolution Layer ] ---> Extracts spatial features
       │
       ▼
[ ReLU Activation ]   ---> Introduces non-linearity
       │
       ▼
[ Pooling Layer ]     ---> Downsamples spatial dimensions
       │
       ▼
(Repeat Conv -> ReLU -> Pool for deeper hierarchy)
       │
       ▼
[ Flatten Layer ]     ---> Reshapes 3D maps into a 1D vector
       │
       ▼
[ Fully Connected ]   ---> Combines features for reasoning
       │
       ▼
[ Output (Softmax) ]  ---> Class probabilities (Cat: 90%, Dog: 10%)
```

---

## 3. Core Layers in a CNN Architecture

### A. Input Layer
Receives the image tensor represented in three dimensions:

$$
H \times W \times C
$$

- $H$: Height in pixels
- $W$: Width in pixels
- $C$: Number of color channels ($C = 1$ for grayscale, $C = 3$ for RGB)

*Example:* $32 \times 32 \times 3$ represents a $32 \times 32$ RGB color image.

---

### B. Convolution Layer
Extracts spatial patterns using learnable filters (kernels):
- **Early layers:** Edges, color blobs, corners.
- **Middle layers:** Textures, grids, curves.
- **Deeper layers:** Semantic object parts and full objects.

*(Contains the learnable filter weights updated via backpropagation).*

---

### C. ReLU Activation Function
Applied immediately after convolution to introduce non-linearity. **ReLU (Rectified Linear Unit)** is the standard choice:

$$
f(x) = \max(0, x)
$$

| Input ($x$) | $-5$ | $-2$ | $0$ | $3$ | $8$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **ReLU Output** | $0$ | $0$ | $0$ | $3$ | $8$ |

**Why ReLU?**
- Introduces essential non-linearity (without it, stacked convolutions collapse into one linear mapping).
- Fast and computationally trivial.
- Mitigates saturation/vanishing gradients on positive inputs compared to Sigmoid and $\tanh$.

---

### D. Pooling Layer
Downsamples spatial resolution ($H \times W$) while retaining strong activations:

$$
32 \times 32 \longrightarrow 16 \times 16 \quad (\text{using } 2 \times 2 \text{ Max Pooling, Stride } = 2)
$$

- Cuts downstream FLOPs and activation memory footprint.
- Preserves dominant feature responses.

---

### E. Flatten Layer
After the final convolution/pooling block, the network holds a 3D tensor of stacked 2D feature maps. Since a standard Fully Connected (Dense) layer expects a **1D vector**, **Flatten** reshapes the 3D volume into a single column vector without altering its values:

$$
4 \times 4 \times 8 = 128 \text{ elements}
$$

> **Remember:** Flatten only changes the **shape** of the tensor, not the number of elements or learnable weights ($0$ trainable params).

---

### F. Fully Connected Layer (Dense Layer)
Connects every flattened feature neuron to every neuron in the dense layer to combine extracted spatial evidence (eyes + ears + fur $\to$ Cat):

$$
y = f(Wx + b)
$$

| Symbol | Meaning |
| :---: | :--- |
| $W$ | Learnable weight matrix |
| $x$ | Flattened input vector |
| $b$ | Bias vector |
| $f$ | Activation function |
| $y$ | Output activation vector |

---

### G. Output Layer (Softmax)
For multi-class classification across $K$ classes, **Softmax** converts raw output scores (logits $z_i$) into probabilities summing to $1$:

$$
P(y_i) = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
$$

*Example:* Cat $= 0.90$ ($90\%$), Dog $= 0.10$ ($10\%$) $\implies$ Model predicts **Cat**.

---

## 4. Complete CNN Architecture — Worked Example

Design a CNN for **$32 \times 32 \times 3$ RGB image classification** across **$10$ classes**:

| Step | Layer | Configuration | Output Dimensions $(H \times W \times C)$ |
| :---: | :--- | :--- | :---: |
| **1** | **Input** | RGB image | $32 \times 32 \times 3$ |
| **2** | **Conv1** | $16$ filters, $3 \times 3$, Same Padding ($P=1, S=1$) | $32 \times 32 \times 16$ |
| — | **ReLU** | Element-wise $\max(0, x)$ | $32 \times 32 \times 16$ |
| **3** | **MaxPool1** | $2 \times 2$, Stride $= 2$ | $16 \times 16 \times 16$ |
| **4** | **Conv2** | $32$ filters, $3 \times 3$, Same Padding ($P=1, S=1$) | $16 \times 16 \times 32$ |
| — | **ReLU** | Element-wise $\max(0, x)$ | $16 \times 16 \times 32$ |
| **5** | **MaxPool2** | $2 \times 2$, Stride $= 2$ | $8 \times 8 \times 32$ |
| **6** | **Flatten** | Reshape $8 \times 8 \times 32$ | $2048$ |
| **7** | **Dense (FC)** | $128$ neurons + ReLU | $128$ |
| **8** | **Output** | $10$ classes + Softmax | $10$ |

Notice the hallmark CNN pattern: **spatial dimensions shrink** ($32 \to 16 \to 8$) while **feature channel depth grows** ($3 \to 16 \to 32$).

---

## 5. Architecture Design Considerations & Best Practices

| Design Factor | Role / Impact |
| :--- | :--- |
| **Input Size ($H \times W \times C$)** | Sets initial compute load and spatial detail |
| **Number of Filters** | Controls breadth of features learned per layer |
| **Kernel Size** | Sets local receptive field size (commonly $3 \times 3$) |
| **Padding & Stride** | Preserves spatial size or controls downsampling |
| **Network Depth** | Enables deeper hierarchical abstractions |
| **Regularization** | Dropout, BatchNorm, Data Augmentation prevent overfitting |

**Common Design Rules:**
- Pair `Conv` + `ReLU` + `Pooling` (or strided conv) repeatedly.
- Increase channel count as spatial dimensions shrink.
- Select output activation carefully: **Softmax** for multi-class, **Sigmoid** for binary / multi-label.

---

## 6. Advantages and Limitations of CNNs

| Advantages | Limitations |
| :--- | :--- |
| Automatically learns hierarchical visual features | Requires large labeled datasets for strong generalization |
| Preserves 2D spatial pixel relationships | Computationally heavy (GPUs typically required) |
| Far fewer parameters than equivalent MLPs | Prone to overfitting on small datasets without regularization |
| Supports modular transfer learning | Sensitive to large rotation/scale shifts unless augmented |

---

## 7. Quick Revision Sheet (One-Minute Review)

| Layer | Main Function |
| :--- | :--- |
| **Input** | Receives image tensor ($H \times W \times C$) |
| **Convolution** | Extracts spatial features via learnable kernels |
| **ReLU** | Adds non-linearity: $f(x) = \max(0, x)$ |
| **Pooling** | Reduces spatial dimensions ($H, W$) |
| **Flatten** | Reshapes 3D volume ($H \times W \times C$) into 1D vector ($N$) |
| **Fully Connected** | Combines extracted features: $y = f(Wx + b)$ |
| **Output (Softmax)** | Converts logits into normalized probabilities summing to $1$ |

---

## 8. Practice Questions (With Answers)

### Conceptual Questions
1. **Which layer extracts features from an image?**  
   *Answer:* **Convolution Layer**.
2. **What is the purpose of ReLU?**  
   *Answer:* To introduce **non-linearity** into the network.
3. **What does the Flatten layer do?**  
   *Answer:* Converts multidimensional 3D feature maps into a **1D vector** for the Fully Connected layer.

### Practical Question (Q4)
**A CNN produces a feature map of dimensions $4 \times 4 \times 8$. After applying Flatten, how many elements will the resulting vector contain?**

$$
\text{Vector Length} = 4 \times 4 \times 8 = \boxed{128}
$$
