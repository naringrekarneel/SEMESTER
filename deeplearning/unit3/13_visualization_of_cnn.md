# Topic 13: Visualization of CNN

> **Topic 13 of 14** $\cdot$ **High Exam & Interpretability Importance**

---

## 1. What Is CNN Visualization? (ELI5 Intuition)

Suppose you train a CNN to recognize cats and dogs, and it predicts *"Cat (95%)"*. How did it reach that conclusion? Did it look at the cat's ears and whiskers, or did it cheat by looking at the carpet?

**CNN Visualization** opens the "black box" by revealing:
- The **filters (kernels)** learned by convolutional layers.
- The **feature maps** produced when an image flows through layers.
- The **exact input pixels or regions** driving a specific class prediction.
- Synthetic patterns that strongly trigger specific neurons.

> **Exam Definition:**  
> **CNN Visualization** is a set of interpretability and diagnostic techniques used to display and understand the internal weights, intermediate activations, and decision-making regions of a Convolutional Neural Network.

---

## 2. Hierarchical Feature Learning in CNNs

As an image flows deeper through a CNN, learned representations become progressively more abstract:

| Layer Stage | What It Learns | Examples |
| :--- | :--- | :--- |
| **Early Layers** | Low-level visual primitives | Horizontal/vertical edges, corners, orientations, color blobs |
| **Middle Layers** | Intermediate structures | Textures, repeating patterns, simple shapes, object parts (eyes, wheels) |
| **Deeper Layers** | High-level semantics | Faces, animal poses, complete object concepts |

---

## 3. Six Important CNN Visualization Techniques

### A. Filter / Kernel Visualization
Displays the raw learned weight matrices of convolutional filters directly.
- **What it shows:** Horizontal edge detectors, vertical edge detectors, diagonal filters, and color contrast blobs.
- **Note:** Directly human-readable mainly in **Layer 1** (since weights have RGB depth $3$).

---

### B. Feature Map (Activation) Visualization
Passes a real image through the network and renders each output channel from a Conv layer as a 2D grayscale image.
- **Example (Cat Image):** Filter 1's map highlights fur edges; Filter 2 highlights textures; Filter 3 highlights curved contours. Bright activations pinpoint where that pattern occurred.
- **Purpose:** Inspect which features fire across spatial regions at different depths.

---

### C. Activation Maximization
Synthesizes an artificial input image that **maximally activates** a chosen neuron, filter, or class score:
1. Pick a target neuron or filter.
2. Start from random noise input.
3. Use **gradient ascent** to iteratively adjust input pixels to maximize that neuron's activation.
- **Purpose:** Reveals the idealized visual pattern a specific neuron prefers.

---

### D. Saliency Maps
Measures pixel-level sensitivity by computing the gradient of the target class score $y^c$ with respect to the input image pixels $I$:

$$
S = \left| \frac{\partial y^c}{\partial I} \right|
$$

| Symbol | Meaning |
| :---: | :--- |
| $S$ | Saliency map (pixel importance) |
| $y^c$ | Unnormalized prediction score for target class $c$ |
| $I$ | Input image matrix |
| $\partial y^c / \partial I$ | Gradient of class score with respect to input pixels |

- **Example:** For class `"Dog"`, highlights the dog's eyes, snout, and body contours where tiny pixel changes alter the score most.

---

### E. Grad-CAM (Gradient-weighted Class Activation Mapping)
**Grad-CAM** is the gold-standard CNN heatmap technique. It produces a crisp **class-discriminative localization heatmap** using gradients flowing into the **final convolutional layer** (preserving both spatial layout and high-level semantics).

**Step-by-Step Working:**
1. Pass image through trained CNN and pick target class $c$ (e.g., `"Dog"`).
2. Compute gradients of class score $y^c$ wrt each feature map $A^k$ of the last convolutional layer.
3. Global-average-pool gradients over width and height ($Z = H \times W$) to compute importance weight $\alpha_k^c$:

$$
\alpha_k^c = \frac{1}{Z} \sum_{i} \sum_{j} \frac{\partial y^c}{\partial A_{ij}^k}
$$

4. Compute the weighted sum of forward feature maps and apply **ReLU** (discarding negative pixels that argue *against* class $c$):

$$
L_{\text{Grad-CAM}}^c = \text{ReLU}\!\left( \sum_{k} \alpha_k^c A^k \right)
$$

5. Upsample the heatmap to input image resolution and overlay it visually.

> **Important Note:** Grad-CAM provides a coarse region explanation—it reveals *where* the model looks, though it does not guarantee human-like causal understanding.

---

### F. Occlusion Sensitivity
Tests region importance by physically covering patches of the input image (model-agnostic, black-box):
1. Record baseline prediction confidence on the clean image.
2. Slide a gray or black occluding square over one patch.
3. Re-run forward inference and measure how much the confidence drops.
4. Repeat across all positions to build an importance map.

If masking the dog's face causes confidence to crash from $0.95 \to 0.05$, that patch is critical to the decision.

---

## 4. Comparison of CNN Visualization Techniques

| Technique | What It Visualizes | Speed / Access Needed |
| :--- | :--- | :--- |
| **Filter Visualization** | Learned weight matrices (mainly Layer 1) | Instant (inspect weights directly) |
| **Feature Map Visualization** | Intermediate layer activations for an input | Fast (1 forward pass) |
| **Activation Maximization** | Synthetic input maximizing a neuron's activation | Iterative gradient ascent |
| **Saliency Map** | Pixel-level sensitivity ($\|\partial y^c / \partial I\|$) | Fast (1 backward pass; somewhat noisy) |
| **Grad-CAM** | Class-specific region heatmap via last Conv gradients | **Fast (1 backward pass; crisp & class-discriminative)** |
| **Occlusion Sensitivity** | Prediction drop when input patches are masked | Slow (many forward passes; black-box) |

---

## 5. Why Is CNN Visualization Important? & Real-World Example

### Importance
- **Model Interpretation:** Understand what visual features drive predictions.
- **Debugging & Bias Detection:** Spot spurious correlations (e.g., relying on image watermarks, hospital tags, or grass backgrounds instead of objects).
- **Trust & Transparency:** Critical in medical imaging, finance, and autonomous systems.
- **Limitation:** Visualizations can occasionally appear plausible yet noisy—treat heatmaps as diagnostic evidence, not absolute proof of reasoning.

### Real-World Example (Shortcut / Bias Discovery)
Suppose a CNN predicts `"Dog"` accurately on test photos, and **Grad-CAM** highlights the **green grass** around the dog instead of the dog itself! That immediately alerts engineers that the model learned an unwanted **dataset bias** (`grass -> dog`) that will fail completely on indoor dog photos.

---

## 6. Exam-Oriented Revision

- **Likely 10-Mark Question:** *"Explain different visualization techniques used in CNN with suitable examples."* (Cover all 6 techniques + Comparison Table + Real-world bias detection example).
- **Likely 7-Mark Question:** *"Explain Grad-CAM and feature map visualization."*

### Must-Remember Formulas

$$
S = \left| \frac{\partial y^c}{\partial I} \right|, \qquad \alpha_k^c = \frac{1}{Z} \sum_{i} \sum_{j} \frac{\partial y^c}{\partial A_{ij}^k}, \qquad L_{\text{Grad-CAM}}^c = \text{ReLU}\!\left( \sum_{k} \alpha_k^c A^k \right)
$$

---

## 7. Practice Questions (With Answers)

### Conceptual Questions
1. **Which technique visualizes the output generated by convolution filters?**  
   *Answer:* **Feature Map Visualization**.
2. **Which technique uses gradients to generate a class-specific heatmap?**  
   *Answer:* **Grad-CAM** (Gradient-weighted Class Activation Mapping).
3. **What happens in occlusion sensitivity?**  
   *Answer:* **Image patches are masked/hidden** and the resulting drops in prediction confidence are measured to find crucial regions.

### Practical Question
**Your CNN correctly predicts a dog, but you suspect it is focusing on the grass rather than the dog. Which visualization technique would you use to investigate this, and why?**  
*Answer:* Use **Grad-CAM** (or **Occlusion Sensitivity**). Grad-CAM uses a single backward pass to produce a **class-specific spatial heatmap** showing exactly which image regions contributed positively to the `"dog"` score—immediately revealing if activations highlight the grass background rather than the dog itself.
