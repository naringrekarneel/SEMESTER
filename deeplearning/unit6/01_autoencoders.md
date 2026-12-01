# Topic 01: Autoencoders (AE)

> **Topic 1 of 12** $\cdot$ **Foundation of Generative & Representation Learning**

---

## 1. What Is an Autoencoder? (ELI5 Intuition)

Imagine reading a $100$-page book and summarizing its key ideas onto just $5$ pages. Later, someone reads only your $5$-page summary and tries to reconstruct the full $100$-page story as faithfully as possible.

That is an **Autoencoder (AE)**: an **unsupervised / self-supervised** artificial neural network trained to compress input data into a compact lower-dimensional code and then reconstruct the original input from that code as closely as possible.

> **Simple Breakdown:**  
> - **Encoder** = Compresses raw input data  
> - **Latent Space (Bottleneck)** = Compact compressed code  
> - **Decoder** = Reconstructs original input from the compressed code

---

## 2. Architecture of an Autoencoder

```
Input Data (x: 784)
       │
       ▼
[ ENCODER: 784 -> 128 -> 64 -> 32 ]   (Compresses features)
       │
       ▼
[ LATENT SPACE / BOTTLENECK (z: 32) ] (Stores compact representation)
       │
       ▼
[ DECODER: 32 -> 64 -> 128 -> 784 ]   (Reconstructs input)
       │
       ▼
Reconstructed Output (x^: 784)
```

| Component | Role | Example (`28x28` MNIST Image) |
| :--- | :--- | :--- |
| **Encoder** | Extracts salient patterns and compresses dimensions | Compresses $784$ pixels $\to 128 \to 64 \to 32$ |
| **Latent Space ($z$)** | Low-dimensional **bottleneck** holding essential features | $32$ compressed latent features |
| **Decoder** | Expands $z$ back to original input shape | Reconstructs $32 \to 64 \to 128 \to 784$ pixels |

*(If the bottleneck didn't shrink dimensions or regularize capacity, the network could simply memorize the identity function $x \to x$ trivially!).*

---

## 3. Step-by-Step Training Workflow

1. Feed input sample $x$ (no external labels required—$x$ itself is the target!).
2. **Encoder** compresses $x$ into latent vector $z$.
3. **Decoder** reconstructs output $\hat{x}$ from $z$.
4. Compute **Reconstruction Loss** comparing original $x$ with reconstructed $\hat{x}$.
5. Backpropagate error to update both Encoder and Decoder weights jointly until $\hat{x} \approx x$.

---

## 4. Mathematical Formulation (Must-Remember!)

### A. Encoding
Maps high-dimensional input $x$ into lower-dimensional latent code $z$:

$$
z = f_\theta(x)
$$

- $x$: Original input vector
- $f_\theta$: Encoder network parameterized by weights $\theta$
- $z$: Latent bottleneck representation

### B. Decoding
Maps latent code $z$ back into reconstructed output $\hat{x}$:

$$
\hat{x} = g_\phi(z)
$$

- $g_\phi$: Decoder network parameterized by weights $\phi$
- $\hat{x}$: Reconstructed output

### C. Reconstruction Loss (Mean Squared Error — MSE)
Measures how accurately $\hat{x}$ matches original $x$:

$$
L(x, \hat{x}) = \frac{1}{n} \sum_{i=1}^{n} (x_i - \hat{x}_i)^2
$$

- $x_i$: $i$-th original feature
- $\hat{x}_i$: $i$-th reconstructed feature
- $n$: Total number of input features  
*(Binary Cross-Entropy is also used when input pixel values lie normalized in $[0, 1]$).*

> **Must Remember:** The objective of a standard Autoencoder is strictly to **minimize reconstruction loss** between $x$ and $\hat{x}$.

---

## 5. Step-by-Step Numerical Example

**Given:**
- Original input vector: $X = [1, 2, 3, 4]$ ($n = 4$)
- Reconstructed output vector: $\hat{X} = [1, 2, 2, 5]$

**Step 1: Compute squared error for each feature:**

| Feature ($i$) | Original ($x_i$) | Reconstructed ($\hat{x}_i$) | Error ($x_i - \hat{x}_i$) | Squared Error $(x_i - \hat{x}_i)^2$ |
| :---: | :---: | :---: | :---: | :---: |
| $1$ | $1$ | $1$ | $0$ | $0$ |
| $2$ | $2$ | $2$ | $0$ | $0$ |
| $3$ | $3$ | $2$ | $+1$ | $1$ |
| $4$ | $4$ | $5$ | $-1$ | $1$ |

**Step 2: Apply the MSE formula:**

$$
\text{MSE} = \frac{0 + 0 + 1 + 1}{4} = \frac{2}{4} = \boxed{0.5}
$$

The reconstruction loss is **$0.5$**; backpropagation pushes weights to shrink this error closer to $0$.

---

## 6. Real-World Applications & Variants

1. **Image Denoising (Denoising Autoencoder):** Train with noisy input ($x + \text{noise}$) while minimizing reconstruction loss against clean original $x$ $\implies$ learns to strip grain, blur, and corruption.
2. **Data Compression & Dimensionality Reduction:** Non-linear generalization of PCA (unlike linear PCA, deep autoencoders capture complex curved manifolds).
3. **Anomaly / Fraud Detection:** Train *only* on normal transactions or healthy medical scans. At test time, abnormal inputs produce a **high reconstruction error**, flagging anomalies automatically!
4. **Medical Imaging:** Feature extraction and noise cleanup on MRI/CT scans.

---

## 7. Advantages & Limitations

| Advantages | Limitations |
| :--- | :--- |
| Unsupervised learning (needs **no manual labels**) | Can discard fine details during aggressive compression |
| Learns powerful non-linear latent representations | Reconstructed images often appear slightly blurry |
| Effective for denoising & anomaly detection | **Cannot generate diverse new data:** standard AE latent space has unorganized gaps, so sampling a random $z$ produces garbage (solved by **VAEs** in Topic 02!) |

---

## 8. Must-Remember Exam Revision Points

- **Autoencoder** = **Self-supervised / Unsupervised** network with **Encoder + Latent Space + Decoder**.
- **Encoder ($z = f_\theta(x)$)** compresses; **Latent Space ($z$)** stores bottleneck summary; **Decoder ($\hat{x} = g_\phi(z)$)** reconstructs.
- **Loss:** Reconstruction loss (**MSE** or **BCE**).
- **Applications:** Image denoising, dimensionality reduction, anomaly detection.
- **Key Limitation:** Standard AE maps inputs to deterministic points, not a smooth continuous probability distribution—so it **cannot reliably sample brand-new synthetic data** (leading directly to **Variational Autoencoders**).

---

## 9. Practice Questions (With Answers)

### Conceptual Questions
1. **What is the primary purpose of an Autoencoder?**  
   *Answer:* To **compress high-dimensional input data into a compact latent representation and reconstruct the original input** accurately without labels.
2. **Which component stores compressed information?**  
   *Answer:* The **Latent Space (Bottleneck)**.
3. **What happens when reconstruction loss decreases?**  
   *Answer:* The decoded output $\hat{x}$ becomes **closer and more accurate** to the original input $x$.

### Practical Problem-Solving (Q4)
**An Autoencoder receives $1,000$ input features and compresses them into $50$ latent features.**
- **(a) Dimensionality reduction:** Compresses from $1,000 \to 50$ — removing **$950$ dimensions ($95\%$ reduction / $20\times$ compression ratio)**.
- **(b) Which component performs compression?** The **Encoder**.
- **(c) Which component reconstructs the original $1,000$ features?** The **Decoder**.
