# Topic 02: Padding and Stride

> **Topic 2 of 14** $\cdot$ **High Exam Importance**

---

## 1. What Are Padding and Stride? (ELI5 Intuition)

In Topic 01, we placed a small filter over an image and slid it step by step to extract features. However, raw unpadded convolution creates two immediate issues:
1. **Border Information Loss:** Pixels along the border and corners are touched far fewer times by the filter than center pixels.
2. **Continuous Spatial Shrinkage:** Every convolution shrinks the image dimensions—making deep multi-layer networks collapse rapidly to $1 \times 1$.

CNNs solve both problems using **Padding** and **Stride**:
- **Padding:** Adds extra border pixels around the image.
- **Stride:** Controls how many pixels the filter jumps at each step.

---

## 2. Padding

### What Is Padding?
**Padding** is the process of adding extra pixels around the boundary of an input image before applying convolution. Most commonly, we add zeros—known as **Zero Padding**.

### Visual Example
Suppose our original image is $3 \times 3$, and we apply **Zero Padding $P = 1$** around all four borders:

$$
\text{Original } (3 \times 3) =
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{bmatrix}
\quad \xrightarrow{\text{Zero Pad } P=1} \quad
\text{Padded } (5 \times 5) =
\begin{bmatrix}
0 & 0 & 0 & 0 & 0 \\
0 & 1 & 2 & 3 & 0 \\
0 & 4 & 5 & 6 & 0 \\
0 & 7 & 8 & 9 & 0 \\
0 & 0 & 0 & 0 & 0
\end{bmatrix}
$$

- Original size $= 3 \times 3$
- Padding $= 1$ (adds $2P = 2$ rows and $2P = 2$ columns)
- New padded size $= 5 \times 5$

### Types of Padding

| Padding Type | Value of $P$ | Effect on Spatial Dimensions ($S = 1$) |
| :--- | :--- | :--- |
| **Valid Padding** | $P = 0$ (No border pixels added) | Output size **shrinks**: $O = N - F + 1$ (for $F > 1$). |
| **Same Padding** | $P = \frac{F - 1}{2}$ (for odd $F$) | Output size **equals input size**: $O = N$ when Stride $S = 1$. |

### Why Is Padding Important?
- Preserves spatial dimensions across layers.
- Ensures border and corner pixels contribute equally to feature extraction.
- Prevents rapid shrinkage of feature maps, enabling deeper CNN architectures.

---

## 3. Stride

### What Is Stride?
**Stride ($S$)** is the number of pixels by which the filter moves (horizontally and vertically) during each convolution step:
- **Stride $= 1$:** Filter moves $1$ pixel at a time (dense coverage, larger output).
- **Stride $= 2$:** Filter jumps $2$ pixels at a time (skips pixels, cuts width & height roughly in half).
- **Stride $= 3$:** Filter jumps $3$ pixels at a time.

### Why Is Stride Important?
- Directly controls output feature-map resolution.
- Larger stride produces smaller feature maps (**spatial downsampling**).
- Reduces computational cost and memory footprint in deeper layers.

---

## 4. Mathematical Formula — Output Size (Must-Remember!)

For a square input dimension $N$, filter size $F$, padding $P$, and stride $S$:

$$
O = \left\lfloor \frac{N - F + 2P}{S} \right\rfloor + 1
$$

| Symbol | Meaning |
| :---: | :--- |
| $O$ | Output spatial dimension |
| $N$ | Input spatial dimension |
| $P$ | Padding added to each side |
| $F$ | Filter / Kernel size |
| $S$ | Stride |
| $\lfloor \cdot \rfloor$ | Floor function (round down to nearest integer) |

*(Note: For rectangular inputs $H \times W$ or asymmetric kernels/strides, apply the formula separately for height and width).*

---

## 5. Step-by-Step Numerical Examples

### Example 1: Valid Padding
**Given:** Input size $N = 5$, Filter size $F = 3$, Padding $P = 0$, Stride $S = 1$:

$$
O = \left\lfloor \frac{5 - 3 + 2(0)}{1} \right\rfloor + 1 = \frac{2}{1} + 1 = 2 + 1 = \boxed{3}
$$

**Output size:** $3 \times 3$

### Example 2: Same Padding
**Given:** Input size $N = 5$, Filter size $F = 3$, Padding $P = 1$, Stride $S = 1$:

$$
O = \left\lfloor \frac{5 - 3 + 2(1)}{1} \right\rfloor + 1 = \frac{4}{1} + 1 = 4 + 1 = \boxed{5}
$$

**Output size:** $5 \times 5$ (matches the input size!)

### Example 3: Stride = 2
**Given:** Input size $N = 7$, Filter size $F = 3$, Padding $P = 0$, Stride $S = 2$:

$$
O = \left\lfloor \frac{7 - 3 + 2(0)}{2} \right\rfloor + 1 = \left\lfloor \frac{4}{2} \right\rfloor + 1 = \lfloor 2 \rfloor + 1 = \boxed{3}
$$

**Output size:** $3 \times 3$

---

## 6. Padding vs. Stride Comparison

| Parameter | **Padding ($P$)** | **Stride ($S$)** |
| :--- | :--- | :--- |
| **Meaning** | Adds border pixels around the input | Controls step size of filter movement |
| **Main Purpose** | Preserve dimensions & border features | Control spatial downsampling & compute cost |
| **Effect of Increasing** | Usually **increases** output size | Usually **decreases** output size |
| **Typical Values** | $0, 1, 2$ | $1, 2$ |
| **Common Use** | Retaining spatial size & edge information | Shrinking feature maps cleanly |

### Key Relationships
- More **padding** $\to$ generally **larger** output.
- Larger **stride** $\to$ generally **smaller** output.
- $S = 1$ with Same Padding ($P = \frac{F-1}{2}$) $\to$ output size equals input size ($O = N$).

---

## 7. Quick Revision Sheet

- **Padding:** Adds extra border pixels (typically zeros $\to$ Zero Padding).
  - **Valid Padding ($P = 0$):** No extra border pixels; output shrinks.
  - **Same Padding:** Preserves input dimensions when $S = 1$.
- **Stride:** Controls how many pixels the filter jumps per step ($S = 1$ moves 1 pixel; $S = 2$ moves 2 pixels and downsamples).
- **Must-Memorize Output Size Formula:**

$$
O = \left\lfloor \frac{N - F + 2P}{S} \right\rfloor + 1
$$

---

## 8. Practice Questions (With Answers)

### Conceptual Questions
1. **What is the main purpose of padding?**  
   *Answer:* To add pixels around the image border to preserve spatial dimensions and border information.
2. **What happens when stride increases?**  
   *Answer:* Output spatial dimensions generally **decrease**.
3. **Which padding type does not add extra pixels?**  
   *Answer:* **Valid Padding** ($P = 0$).

### Practical Question (Q4)
**Given:** Input size $N = 8 \times 8$, Filter size $F = 3 \times 3$, Padding $P = 1$, Stride $S = 2$.

**Solution:**

$$
O = \left\lfloor \frac{8 - 3 + 2(1)}{2} \right\rfloor + 1 = \left\lfloor \frac{7}{2} \right\rfloor + 1 = 3 + 1 = \boxed{4}
$$

**Output feature-map dimensions:** $4 \times 4$.
