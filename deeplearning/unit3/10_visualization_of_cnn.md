# Topic 10: Visualization of CNNs

---

## 1. Simple Explanation

### ELI5 Intuition
A trained CNN often feels like a "black box"—you feed in a photo of a husky and it outputs *"Husky (98%)"*. But *why* did it say Husky? Did it look at the dog's pointy ears and eyes, or did it cheat by looking only at the **snow in the background**?

**CNN Visualization** gives us X-ray goggles to inspect the black box:
- **Filter Visualization:** Prints what patterns individual flashlight kernels look for (stripes, circles, fur).
- **Feature Map Visualization:** Shows which parts of *your photo* lit up inside Layer 1 vs Layer 5.
- **Occlusion / Saliency / Grad-CAM:** Draws a glowing heatmap over the input photo showing **exact pixels the CNN relied on** to make its decision!

### Technical Explanation
Interpretability and debugging techniques in CNNs fall into two major categories:
1. **Activation & Filter Inspection (What has the network learned?):** Visualizing weights directly, inspecting intermediate activation maps, and **DeconvNet** / Activation Maximization.
2. **Attribution / Localization Methods (Why did the network predict class $c$ for image $x$?):** **Occlusion Sensitivity**, **Vanilla Saliency Maps** (input gradients), and **Grad-CAM** (class-discriminative localization heatmaps).

---

## 2. Real-World Intuition & Examples

- **Catching "Clever Hans" Shortcuts:** A classic study found a wolf-vs-husky classifier had 95% accuracy solely because wolf photos had snow! **Grad-CAM** immediately exposed the bug by highlighting the *snowy background* instead of the animal's face.
- **Clinical AI Trust (Healthcare):** Radiologists will not trust a black-box COVID/pneumonia predictor unless **Grad-CAM** visibly highlights the exact lung region showing lesions.
- **Architecture Tuning:** Zeiler & Fergus used **DeconvNet** visualizations in 2013 to spot aliasing in AlexNet's Layer 1 (`11x11, S=4`) and fix it in **ZF-Net**.

---

## 3. Core Visualization Methods & Math

### 1. Direct Weight / Filter Visualization
- Only human-interpretable in **Layer 1**, because Layer 1 weights connect directly to RGB pixels ($k_H \times k_W \times 3$), resembling Gabor filters (oriented edges) and color blobs.
- Deeper weights ($k_H \times k_W \times 512$) cannot be viewed directly as RGB images.

### 2. Intermediate Feature Map (Activation) Visualization
- Pass an image forward and plot each channel $A^k$ of layer $l$ as a 2D grayscale heatmap.
- Reveals hierarchical progression: Layer 1 shows crisp outlines; deep layers look sparse, activating only on high-level parts (e.g., dog noses or car wheels).

### 3. DeconvNet (Zeiler & Fergus, 2013)
Reconstructs which pixels in the input image triggered a specific deep activation by reversing the CNN operations backward to pixel space:
- **Unpooling:** Uses stored **"switch" locations** (positions of max values from forward MaxPooling) to place activations back cleanly.
- **Rectification:** Applies ReLU to keep positive reconstructions.
- **Deconvolution:** Multiplies by the **transposed filter weights** ($W^T$).

### 4. Occlusion Sensitivity (Model-Agnostic)
- Slide a gray square patch over different regions $(x, y)$ of the input image and record how much the predicted probability $P(\text{class } c)$ drops.
- If covering the dog's face causes $P(\text{dog})$ to crash from $0.95 \to 0.05$, that region is critical!
- **Drawback:** Extremely slow (requires hundreds of forward passes per image).

### 5. Saliency Maps (Simonyan et al., 2013)
Compute the gradient of the **unnormalized class score $y^c$** (before softmax) with respect to the **input pixels $I$**:

$$S(I) = \left| \frac{\partial y^c}{\partial I} \right|$$

- Takes only **1 backward pass**! Pixels with large gradient magnitudes strongly influence the score.
- **Drawback:** Visually noisy/grainy and **not strongly class-discriminative**.

### 6. Grad-CAM (Gradient-weighted Class Activation Mapping — Selvaraju et al., 2017)
The **gold-standard CNN heatmap method**. Uses gradients flowing into the **final convolutional layer** (which preserves spatial 2D layout + high-level semantics):

1. Compute gradient of class score $y^c$ wrt each feature map channel $A^k$ of the last Conv layer, then Global Average Pool over spatial $(i, j)$ to get importance weights $\alpha_k^c$:
   $$\alpha_k^c = \frac{1}{Z} \sum_{i} \sum_{j} \frac{\partial y^c}{\partial A_{ij}^k}$$
   *(where $Z = H \times W$ is the number of pixels in feature map $A^k$).*

2. Take a weighted combination of forward feature maps and apply **ReLU** (keeping only pixels that *positively* boost class $c$):
   $$L_{\text{Grad-CAM}}^c = \text{ReLU}\!\left( \sum_{k} \alpha_k^c A^k \right)$$

3. Upsample the coarse heatmap (e.g., $7\times 7$ or $14\times 14$) via bilinear interpolation to input resolution ($224 \times 224$) and overlay it on the original image.

> **Must-Remember Exam Comparison:**  
> Unlike original **CAM** (which forced networks to end in `GAP -> Linear` and needed retraining if they had FC layers), **Grad-CAM generalizes CAM to ANY CNN architecture** without modifying or retraining the model!

---

## 4. Comparison Table & Worked Example

### Method Comparison Summary

| Method | Access Needed | Speed | Class-Discriminative? | Spatial Quality |
| :--- | :--- | :--- | :---: | :--- |
| **Occlusion Sensitivity** | Black-box (forward only) | Very Slow | Yes | Coarse (patch size dependent) |
| **Vanilla Saliency Maps** | Gradients to input | Fast ($1$ pass) | Weak | Noisy / pixel-scattered |
| **DeconvNet** | Switches + weights | Fast ($1$ pass) | Moderate | Sharp object contours |
| **Grad-CAM** | Gradients to last Conv | Fast ($1$ pass) | **Strong** | Smooth, semantic region heatmap |

### Worked Grad-CAM Calculation (Tiny Example)
Suppose the last Conv layer outputs $2$ feature maps ($K = 2$) of size $2 \times 2$ ($Z = 4$):
$$A^1 = \begin{bmatrix} 2 & 4 \\ 0 & 2 \end{bmatrix}, \qquad A^2 = \begin{bmatrix} 1 & 0 \\ 3 & 0 \end{bmatrix}$$

And backward pass gives gradients $\frac{\partial y^{\text{cat}}}{\partial A^1} = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$, $\frac{\partial y^{\text{cat}}}{\partial A^2} = \begin{bmatrix} -2 & 0 \\ -1 & -1 \end{bmatrix}$:
1. **Channel weights $\alpha_k^{\text{cat}}$:**
   - $\alpha_1 = \frac{1 + 1 + 0 + 2}{4} = \mathbf{1.0}$
   - $\alpha_2 = \frac{-2 + 0 - 1 - 1}{4} = \mathbf{-1.0}$
2. **Weighted Sum:**
   $$\alpha_1 A^1 + \alpha_2 A^2 = 1.0 \begin{bmatrix} 2 & 4 \\ 0 & 2 \end{bmatrix} + (-1.0) \begin{bmatrix} 1 & 0 \\ 3 & 0 \end{bmatrix} = \begin{bmatrix} 1 & 4 \\ -3 & 2 \end{bmatrix}$$
3. **Apply $\text{ReLU}$:**
   $$L_{\text{Grad-CAM}}^{\text{cat}} = \begin{bmatrix} 1 & 4 \\ 0 & 2 \end{bmatrix}$$
   *(Negative score `-3` is suppressed to `0`; top-right quadrant (`4`) strongly drove the "Cat" prediction!)*

---

## 5. Quick Revision Bullets

* **Layer 1 Weights:** Directly inspectable as RGB edges/color blobs; deeper filters require indirect visualization.
* **DeconvNet:** Reconstructs activations backward using **MaxPool switches**, ReLU, and transposed filters; famously exposed AlexNet's Layer-1 bug.
* **Occlusion Sensitivity:** Model-agnostic black-box patch masking; accurate but computationally expensive.
* **Saliency Maps:** Uses $\left|\frac{\partial y^c}{\partial I}\right|$; fast ($1$ backprop) but visually noisy.
* **Grad-CAM:** Gold standard—pools gradients wrt the **last Conv layer**, takes a ReLU-gated weighted sum of feature maps, and works on **any** CNN without retraining.
