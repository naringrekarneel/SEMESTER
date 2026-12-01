# Topic 06: Width and Depth of Neural Networks

---

## 1. Simple Explanation

### ELI5 Intuition
Imagine organizing a detective agency to solve a complex mystery:
- **Increasing Depth (More Layers):** Adding more stages to an investigation chain—clue collector $\to$ pattern analyst $\to$ motive profiler $\to$ chief detective. Each stage discovers **higher-level abstract concepts**.
- **Increasing Width (More Channels / Filters per Layer):** Hiring more detectives at the *same* stage so they look for **more diverse clues simultaneously** (one checks footprints, another checks fibers, another checks handwriting).
- **Increasing Resolution:** Printing sharper, higher-definition crime scene photos so small details don't blur out.

### Technical Explanation
In neural network scaling, capacity and accuracy depend on three architectural dimensions:
1. **Depth ($d$):** Number of sequential layers.
2. **Width ($w$):** Number of channels / filters per layer (or hidden units).
3. **Input Resolution ($r$):** Spatial dimensions ($H \times W$) of the input image.

Understanding the theoretical and practical trade-offs between **deep-and-narrow** vs **wide-and-shallow** networks—and how **Compound Scaling (EfficientNet)** balances all three—is critical for modern architecture design.

---

## 2. Real-World Intuition & Examples

- **Deep Networks (e.g., ResNet-152):** Excel at **hierarchical composition** (edges $\to$ textures $\to$ parts $\to$ objects), representing exponentially complex functions with far fewer parameters than wide single-layer networks.
- **Wide Networks (e.g., WideResNet / Zagoruyko & Komodakis):** Sometimes making a 16-layer ResNet $8\times$ wider (**WRN-16-8**) outperforms a thin 1000-layer ResNet on CIFAR-10 because parallel channels are easier to optimize and far faster on GPUs!
- **Mobile & Edge Deployment (MobileNet / EfficientNet):** On smartphones, scaling only depth creates terrible memory/latency stalls; **EfficientNet** scales depth, width, and resolution together under a strict FLOPs budget.

---

## 3. Key Concepts, Trade-offs & Algorithms

### A. Depth vs. Width Trade-off Matrix

| Dimension | Advantages | Risks & Bottlenecks |
| :--- | :--- | :--- |
| **Scaling Depth ($d \uparrow$)** | Captures **rich hierarchical abstractions**; exponentially more expressive per parameter; larger **receptive field**. | **Vanishing/exploding gradients**, **degradation problem** (mitigated by ResNet skips/BatchNorm), **sequential latency** (cannot parallelize layers). |
| **Scaling Width ($w \uparrow$)** | Captures **more fine-grained features** per scale; **easier optimization**; highly **parallelizable on GPUs**. | Parameter count & FLOPs grow **quadratically** with width ($O(w^2)$); accuracy saturates quickly on very shallow nets. |
| **Scaling Resolution ($r \uparrow$)** | Preserves **tiny object details** and edges (crucial for medical imaging & object detection). | Activation memory & FLOPs grow **quadratically** with resolution ($O(r^2)$). |

### B. Wide Residual Networks (WideResNet, 2016)
- Notation: **WRN-$n$-$k$**, where $n$ = total depth and $k$ = widening factor multiplying base channel counts.
- **Key Finding:** Deep thin ResNets suffer from **diminishing feature reuse** (only a small fraction of residual blocks actively learn useful representations). Widening residual blocks ($k = 4, 8, 10$) and adding Dropout inside blocks achieved higher accuracy than $1,001$-layer thin ResNets at a fraction of the training time!

### C. Compound Scaling (EfficientNet — Tan & Le, 2019)
Scaling only *one* dimension saturates quickly (e.g., deeper networks need wider channels to pass information and higher resolution to feed finer features).

EfficientNet introduces a single **compound coefficient $\phi$** to scale all three dimensions uniformly:

$$\text{Depth: } d = \alpha^\phi, \qquad \text{Width: } w = \beta^\phi, \qquad \text{Resolution: } r = \gamma^\phi$$

Subject to the FLOPs budget constraint:

$$\alpha \cdot \beta^2 \cdot \gamma^2 \approx 2, \qquad (\alpha \ge 1,\; \beta \ge 1,\; \gamma \ge 1)$$

> **Must-Remember Exam Point — Why $\beta^2$ and $\gamma^2$?**  
> Doubling **depth** ($\alpha = 2$) doubles FLOPs ($\times 2$).  
> Doubling **width** ($\beta = 2$) scales BOTH $C_{\text{in}}$ and $C_{\text{out}}$, quadrupling FLOPs ($\times 2^2 = 4$).  
> Doubling **resolution** ($\gamma = 2$) scales BOTH $H$ and $W$, quadrupling FLOPs ($\times 2^2 = 4$).  
> Thus, total FLOPs scale proportionally to $(\alpha \cdot \beta^2 \cdot \gamma^2)^\phi \approx 2^\phi$!

*(Empirical values found via grid search on EfficientNet-B0: $\alpha = 1.2$, $\beta = 1.1$, $\gamma = 1.15$, where $1.2 \times 1.1^2 \times 1.15^2 \approx 1.92 \approx 2$).*

---

## 4. Step-by-Step Worked Comparison: Parameter & FLOP Growth

Suppose a base $3\times 3$ Conv layer has input & output channels $C = 64$, spatial output $H = W = 56$:

$$\text{Base Params} = 3 \times 3 \times 64 \times 64 = 36,864$$
$$\text{Base MACs} = 56 \times 56 \times 64 \times (3 \times 3 \times 64) = 115,605,504 \approx 115.6\text{M}$$

Now compare **2$\times$ Depth** vs **2$\times$ Width** vs **2$\times$ Resolution**:

1. **Double Depth ($2$ sequential layers, $C=64, H=56$):**
   - Params $= 2 \times 36,864 = \mathbf{73,728}$ ($2\times$)
   - MACs $= 2 \times 115.6\text{M} = \mathbf{231.2\text{M}}$ ($2\times$)

2. **Double Width ($1$ layer, $C=128, H=56$):**
   - Params $= 3 \times 3 \times 128 \times 128 = \mathbf{147,456}$ (**$4\times$!**)
   - MACs $= 56 \times 56 \times 128 \times (3 \times 3 \times 128) = \mathbf{462.4\text{M}}$ (**$4\times$!**)

3. **Double Resolution ($1$ layer, $C=64, H=112$):**
   - Params $= \mathbf{36,864}$ ($1\times$, unchanged!)
   - MACs $= 112 \times 112 \times 64 \times (3 \times 3 \times 64) = \mathbf{462.4\text{M}}$ (**$4\times$!**)

---

## 5. Quick Revision Bullets

* **Depth** builds **hierarchical abstractions** and grows the receptive field, but hits gradient/degradation limits and sequential GPU bottlenecks.
* **Width** boosts **fine-grained feature diversity** and GPU parallelism, but parameters & FLOPs grow quadratically ($O(w^2)$).
* **Universal Approximation Theorem** says a 1-hidden-layer *infinitely wide* net can approximate any continuous function—but in practice, **depth is exponentially more parameter-efficient** than width.
* **WideResNet (WRN-$n$-$k$):** Showed wider shallower ResNets can outperform ultra-deep thin ResNets while training much faster.
* **Compound Scaling (EfficientNet):** Scales depth ($\alpha^\phi$), width ($\beta^\phi$), and resolution ($\gamma^\phi$) jointly under $\alpha \cdot \beta^2 \cdot \gamma^2 \approx 2$.
