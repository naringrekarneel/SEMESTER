# Deep Learning (Unit 5) — Advanced Training Strategies: Final Revision Sheet & Exam Guide

> **Unit:** Advanced Training Strategies (Topics 01–08)  
> **Repository:** [`SEMESTER/deeplearning/unit5/`](file:///c:/viptopics/SEMESTER/deeplearning/unit5/)

---

## 1. Complete Topic Overview & Key Definitions (Topics 01–08)

| No. | Topic | Core Exam Definition & Must-Remember Insight |
| :---: | :--- | :--- |
| **01** | **Challenges in Deep Network Training** | Optimization, generalization, compute & tuning hurdles: **Vanishing** ($\sigma'(x) \le 0.25$) & **Exploding Gradients**, **Overfitting** (Train $\gg$ Test), **Underfitting** (Train & Test low), Compute Cost, Hyperparameter Sensitivity. |
| **02** | **Gradient Clipping** | Prevents **exploding gradients** (`NaN` / divergence) by bounding gradients **between `loss.backward()` and `optimizer.step()`** via Value clamping or **Norm scaling** (preserves direction). |
| **03** | **Transfer Learning** | Reuses pretrained source weights (`ResNet50`, `BERT`). **Feature Extraction** freezes backbone & trains new head only; **Fine-Tuning** unfreezes top/all layers with a **small learning rate** to avoid catastrophic forgetting. |
| **04** | **Model Ensembling** | Combines diverse models for lower variance & higher generalization: **Bagging** (parallel bootstrap, lowers variance), **Boosting** (sequential error-fixing, lowers bias), **Stacking** (meta-learner), **Hard/Soft Voting**. |
| **05** | **Mixed Precision Training** | Combines fast **FP16 / BF16** matrix math with **FP32** master weights & stability reductions. Uses **Loss Scaling (`GradScaler`)** in FP16 to stop small gradients underflowing to `0`. |
| **06** | **Model Compression & Pruning** | Shrinks models for mobile/edge deployment: **Pruning** (unstructured vs structured), **Quantization** (`FP32` $\to$ `INT8` = $4\times$ smaller), **Knowledge Distillation** (Teacher soft labels $\to$ Student), **Low-Rank Factorization** ($W \approx UV$). |
| **07** | **Computational Complexity** | Measures **Time (FLOPs/MACs)** and **Space (VRAM)**. Note **FLOPs vs FLOPS**: `FLOPs` = total floating-point operations (workload); `FLOPS` = floating-point operations *per second* (hardware throughput). Training with Adam in FP32 needs $\ge 16P$ bytes + cached activations. |
| **08** | **Experimental Design & Performance Analysis** | Ensures fair, reproducible evaluation via proper **Train/Val/Test splits**, preventing **data leakage**, running **ablation studies**, diagnosing Bias/Variance curves, and computing Precision, Recall, $F_1$. |

---

## 2. All Must-Remember Formulas

### Topic 01 — Sigmoid Derivative (Vanishing Gradient Root)

$$
\sigma'(x) = \sigma(x)\big(1 - \sigma(x)\big) \le 0.25
$$

### Topic 02 — Gradient Clipping (Value & Norm)

$$
g_{\text{val}} = \max\!\big(-c,\; \min(g, c)\big), \qquad g_{\text{norm}} = g \times \min\!\left(1,\; \frac{c}{\|g\|_2}\right)
$$

### Topic 05 — FP16 Loss Scaling & Unscaling

$$
L_{\text{scaled}} = S \times L, \qquad g_{\text{unscaled}} = \frac{g_{\text{scaled}}}{S}
$$

### Topic 06 — Knowledge Distillation Loss & Low-Rank Factorization

$$
L_{\text{total}} = \alpha L_{\text{CE}} + (1 - \alpha)\, T^2 L_{\text{KD}}
$$

$$
W \in \mathbb{R}^{m \times n} \approx U V \quad (U \in \mathbb{R}^{m \times r}, V \in \mathbb{R}^{r \times n}) \implies \text{Params: } m n \longrightarrow r(m + n)
$$

### Topic 07 — Parameters, MACs, and FLOPs

$$
\text{Conv2d Params} = (k_H \cdot k_W \cdot C_{\text{in}} + 1) \cdot C_{\text{out}}
$$

$$
\text{Conv2d MACs} = H_{\text{out}} \cdot W_{\text{out}} \cdot C_{\text{out}} \cdot (k_H \cdot k_W \cdot C_{\text{in}}), \qquad \text{FLOPs} \approx 2 \times \text{MACs}
$$

### Topic 08 — Classification Evaluation Metrics

$$
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}, \qquad \text{Precision} = \frac{TP}{TP + FP}, \qquad \text{Recall} = \frac{TP}{TP + FN}, \qquad F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}
$$

---

## 3. Commonly Confused Concepts (Exam Distinction Tables)

| Pair | Concept A | Concept B |
| :--- | :--- | :--- |
| **Clipping by Value vs. Norm** | Clamps elements individually; **can alter gradient direction** | Scales entire vector by $\frac{c}{\|g\|}$; **preserves direction** |
| **Feature Extraction vs. Fine-Tuning** | Backbone **frozen**; trains new head only (small data) | Selected/all layers **unfrozen** with small LR (more data/domain shift) |
| **Bagging vs. Boosting** | **Parallel** bootstrap subsets; primarily reduces **variance** | **Sequential** error correction; primarily reduces **bias** |
| **Hard Voting vs. Soft Voting** | Counts discrete class votes | Averages class probabilities (better calibrated) |
| **FP16 vs. BF16** | `1|5|10` bits — narrower range, **needs Loss Scaling** | `1|8|7` bits — matches FP32 range, **resistant to underflow** |
| **Unstructured vs. Structured Pruning** | Zeroes individual weights (needs sparse kernels for speedup) | Deletes entire filters/channels (**immediate GPU/CPU speedup**) |
| **FLOPs vs. FLOPS** | **Workload:** Total Floating-Point Operations of a model | **Speed:** Floating-Point Operations Per Second of hardware |
| **Validation Set vs. Test Set** | Used repeatedly to tune hyperparameters & select models | Used **once** at the very end for unbiased generalization reporting |

---

## 4. High-Yield 7–10 Mark Exam Questions (Model Outlines)

1. **Explain major challenges faced while training very deep neural networks and state practical solutions for each.** *(10 Marks)*  
   - Cover all 6 challenges: Vanishing Gradients (ReLU, He/Xavier init, BatchNorm, ResNet skips), Exploding Gradients (Gradient Clipping), Overfitting (Dropout, Data Augmentation, $L_1/L_2$, Early Stopping), Underfitting (Capacity, epochs), High Compute Cost (Mixed Precision, Pruning/Quantization), and Hyperparameters (Random/Bayesian search, LR scheduling).

2. **Compare Feature Extraction and Fine-Tuning in Transfer Learning. Discuss catastrophic forgetting and provide a PyTorch workflow.** *(10 Marks)*  
   - Contrast freezing vs unfreezing, explain why a $10\times$ smaller learning rate prevents catastrophic forgetting, give $2\times 2$ strategy table (Dataset Size $\times$ Domain Similarity), and write the 5-step `ResNet` code snippet.

3. **Describe the four major Model Compression techniques (Pruning, Quantization, Knowledge Distillation, Low-Rank Factorization) with formulas and edge-deployment trade-offs.** *(10 Marks)*  
   - Detail structured vs unstructured pruning, `FP32` $\to$ `INT8` $4\times$ compression math, Teacher soft labels + $L_{\text{CE}} + T^2 L_{\text{KD}}$, and $W \approx UV$ factorization.

4. **Explain Mixed Precision Training (`FP32`, `FP16`, `BF16`) and why Dynamic Loss Scaling is critical during FP16 backpropagation.** *(7–10 Marks)*  
   - Draw the `1|8|23`, `1|5|10`, `1|8|7` bit comparison, explain FP32 master weights, underflow of small gradients, and `GradScaler` workflow.

---

## 5. Worked Numerical & Interview Problems (With Solutions)

1. **Gradient Clipping by Norm:** Given $g = [8, 15]$ and threshold $c = 8.5$, find $g_{\text{clipped}}$.
   - $\|g\| = \sqrt{8^2 + 15^2} = \sqrt{64 + 225} = \sqrt{289} = 17$
   - Scale factor $= \frac{8.5}{17} = 0.5$
   - $g_{\text{clipped}} = [8(0.5),\; 15(0.5)] = \boxed{[4.0,\; 7.5]}$ *(verify: $\sqrt{4^2 + 7.5^2} = 8.5$)*

2. **Quantization + Compression Size:** A $12\text{M}$-parameter model is stored in `FP32`. Calculate its storage size in `FP32`, `FP16`, and `INT8`.
   - `FP32` ($4$ bytes/param): $12\text{M} \times 4 = \boxed{48\text{ MB}}$
   - `FP16` ($2$ bytes/param): $12\text{M} \times 2 = \boxed{24\text{ MB}}$
   - `INT8` ($1$ byte/param): $12\text{M} \times 1 = \boxed{12\text{ MB}}$

3. **Low-Rank Factorization:** Factorize a $500 \times 400$ weight matrix using rank $r = 25$. Calculate parameter savings.
   - Original params: $500 \times 400 = 200,000$
   - Factorized params: $r(m + n) = 25(500 + 400) = 25 \times 900 = \boxed{22,500}$ (**$88.75\%$ reduction / $\sim 8.9\times$ compression!**)

4. **Interview Question — Why does `BatchNorm` or `Softmax` stay in `FP32` inside `torch.autocast`?**  
   *Answer:* Reductions (sums/exponentials across batches or vocabularies) accumulate tiny rounding errors or overflow (`exp(12) > 65,504` in FP16!), so `autocast` automatically keeps `Softmax`, `LayerNorm`, `BatchNorm`, and loss functions in `FP32` while running heavy GEMMs (`Linear`/`Conv2d`) in `FP16`/`BF16`.

---

## 6. Final Unit 5 Mock Test (With Answer Key)

### Section A: Quick Concepts (2 Marks Each)
1. **Does Gradient Clipping fix the Vanishing Gradient problem?**  
   *Answer:* **No** — clipping only bounds overly large gradients (exploding gradients); it cannot amplify tiny vanishing gradients.
2. **Which 16-bit format matches FP32's dynamic range without needing Loss Scaling?**  
   *Answer:* **`BF16` (Brain Floating Point)**, because it allocates $8$ bits to the exponent just like `FP32`.
3. **Why does Soft Voting generally outperform Hard Voting?**  
   *Answer:* Soft voting incorporates each model's **probability confidence**, whereas hard voting throws away confidence scores by rounding every prediction to $0$ or $1$.
4. **What is an Ablation Study?**  
   *Answer:* Systematically removing or altering **one single component at a time** while holding all other training factors constant to measure its exact causal impact.

### Section B: Numerical Problem (5 Marks)
**A medical classifier evaluates $150$ patient scans and logs $TP = 54$, $FP = 6$, $FN = 18$, $TN = 72$. Compute Accuracy, Precision, Recall, and $F_1$-Score.**
- **Accuracy:** $\frac{54 + 72}{150} = \frac{126}{150} = \boxed{84.0\%}$
- **Precision:** $\frac{54}{54 + 6} = \frac{54}{60} = \boxed{0.90\ (90.0\%)}$
- **Recall:** $\frac{54}{54 + 18} = \frac{54}{72} = \boxed{0.75\ (75.0\%)}$
- **$F_1$-Score:** $2 \times \frac{0.90 \times 0.75}{0.90 + 0.75} = \frac{1.35}{1.65} \approx \boxed{0.818\ (81.8\%)}$
