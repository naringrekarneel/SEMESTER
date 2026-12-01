# Topic 11: Evaluation Metrics for Image Models

---

## 1. Simple Explanation

### ELI5 Intuition
How you grade an AI model depends completely on what job you gave it:
- **Classification (Sorting Photos):** *"Out of 100 photos, how many did you label correctly? And when you yelled 'Cancer!', were you actually right (Precision) or did you miss real cases (Recall)?"*
- **Object Detection (Drawing Boxes):** *"You can't just say 'Dog'—did your predicted box actually overlap the real dog tightly (IoU)? Across all confidence settings, how reliable are your boxes (mAP)?"*
- **Image Segmentation (Coloring Pixels):** *"If the road covers 90% of the photo and a tiny pedestrian covers 1%, guessing 'Road everywhere' gives 90% Pixel Accuracy! So instead, check pixel overlap per class (Mean IoU / Dice)."*

### Technical Explanation
Selecting the wrong evaluation metric hides catastrophic failure modes (especially under **class imbalance** or **spatial localization tasks**). Image model evaluation is divided into task-specific mathematical frameworks:
1. **Image Classification:** Confusion Matrix, Precision, Recall, $F_1$-Score, ROC-AUC, Top-$k$ Accuracy.
2. **Object Detection:** Intersection over Union (IoU), Precision-Recall Curve, Average Precision ($\text{AP}$), Mean Average Precision ($\text{mAP}@0.5$, $\text{mAP}@[0.5:0.95]$).
3. **Image Segmentation:** Pixel Accuracy, Mean IoU ($\text{mIoU}$), Dice Coefficient ($F_1$ per mask).

---

## 2. Real-World Intuition & Examples

- **Medical Diagnosis (Recall Priority):** Missing a malignant tumor (False Negative) is fatal; an extra follow-up scan (False Positive) is cheap. Prioritize **high Recall / Sensitivity** and check **ROC-AUC** / **Dice Score**.
- **ImageNet Benchmark (Top-1 vs Top-5 Accuracy):** When an image contains both a *dog* and a *tennis ball*, or two very similar terrier breeds, Top-5 checks whether the ground-truth label sits inside the model's top 5 highest-probability predictions.
- **Autonomous Driving (COCO mAP):** Evaluating at strict IoU thresholds ($0.75$ or averaged over $0.50:0.95$) penalizes sloppy bounding boxes that could misjudge a pedestrian's lane distance.

---

## 3. Key Formulas & Metric Breakdowns

### A. Image Classification Metrics (From the Confusion Matrix)
- **Accuracy:** $\frac{TP + TN}{TP + TN + FP + FN}$ *(Misleading on imbalanced datasets!)*
- **Precision (How trustworthy are positive predictions?):**
  $$\text{Precision} = \frac{TP}{TP + FP}$$
- **Recall / Sensitivity (How many real positives did we catch?):**
  $$\text{Recall} = \frac{TP}{TP + FN}$$
- **$F_1$-Score (Harmonic mean of Precision & Recall):**
  $$F_1 = 2 \cdot \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN}$$
- **Top-$k$ Accuracy:** Percentage of test images where the true label falls within the model's top-$k$ highest-probability predictions (e.g., Top-1, Top-5).

---

### B. Object Detection Metrics (IoU, AP, and mAP)

1. **When is a Predicted Box a True Positive ($TP$)?**
   A detection is a **$TP$** for class $c$ ONLY if:
   - Class label matches Ground Truth, **AND**
   - $\text{IoU}(B_p, B_{gt}) \ge \text{threshold}$ (commonly $0.5$), **AND**
   - It is the highest-confidence match (duplicate boxes matching the same GT object count as **$FP$**!).

2. **Average Precision ($\text{AP}$):**
   Sort all predicted boxes by descending confidence score, compute cumulative Precision and Recall at every detection rank, and compute the **Area Under the Precision-Recall Curve (AUC-PR)**:
   $$\text{AP} = \int_0^1 p_{\text{interp}}(r)\,dr$$
   *(Pascal VOC 2010+ / COCO uses all-point interpolation, taking $\max_{\tilde{r} \ge r} p(\tilde{r})$).*

3. **Mean Average Precision ($\text{mAP}$):**
   Average the $\text{AP}$ across all $N$ object classes:
   $$\text{mAP} = \frac{1}{N} \sum_{c=1}^{N} \text{AP}_c$$

   - **$\text{mAP}@0.5$ (PASCAL VOC standard):** $\text{mAP}$ evaluated at a single IoU cutoff of $0.5$.
   - **$\text{mAP}@[0.5:0.95]$ (MS COCO standard):** Averages $\text{mAP}$ across **10 IoU thresholds** ($0.50, 0.55, 0.60, \dots, 0.95$)—far stricter on box tightness!

---

### C. Image Segmentation Metrics

| Metric | Formula | Key Behavior & Pitfall |
| :--- | :--- | :--- |
| **Pixel Accuracy** | $\frac{\sum_i n_{ii}}{\sum_i t_i}$ | **Fails under class imbalance** (e.g., 95% background pixels dominate score). |
| **IoU (Jaccard Index) per class** | $\text{IoU}_c = \frac{TP_c}{TP_c + FP_c + FN_c} = \frac{\|P_c \cap G_c\|}{\|P_c \cup G_c\|}$ | Standard overlap metric; penalizes both over- and under-segmentation equally. |
| **Mean IoU ($\text{mIoU}$)** | $\text{mIoU} = \frac{1}{C} \sum_{c=1}^C \text{IoU}_c$ | **Primary benchmark metric** for semantic segmentation (Cityscapes, ADE20K). |
| **Dice Coefficient ($F_1$)** | $\text{Dice} = \frac{2\|P \cap G\|}{\|P\| + \|G\|} = \frac{2TP}{2TP + FP + FN}$ | Standard in **medical imaging (U-Net)**; closely tied to IoU via $\text{Dice} = \frac{2\,\text{IoU}}{1 + \text{IoU}}$. |

---

## 4. Step-by-Step Worked Examples

### Example 1: Why Pixel Accuracy Lies vs. Mean IoU
Consider a $10 \times 10$ ($100$ pixels) medical scan containing a **small tumor ($5$ pixels)** and **healthy background ($95$ pixels)**. Suppose a useless model predicts **every pixel as background**:
- **Pixel Accuracy:** $95 / 100 = \mathbf{95\%}$ (Looks amazing, totally useless!)
- **Background IoU:** $\frac{95}{95 + 5 + 0} = 0.95$
- **Tumor IoU:** $\frac{0}{0 + 0 + 5} = \mathbf{0.00}$
- **Mean IoU ($\text{mIoU}$):** $\frac{0.95 + 0.00}{2} = \mathbf{47.5\%}$ (Immediately exposes the model completely missed the tumor!)

### Example 2: Computing mAP from Per-Class Detections
Suppose a 3-class detector (`Car`, `Person`, `Bike`) achieves at $\text{IoU} \ge 0.5$:
- $\text{AP}_{\text{Car}} = 0.84$, $\text{AP}_{\text{Person}} = 0.72$, $\text{AP}_{\text{Bike}} = 0.60$:
$$\text{mAP}@0.5 = \frac{0.84 + 0.72 + 0.60}{3} = \frac{2.16}{3} = \mathbf{0.72\ (72.0\%)}$$

### Example 3: Converting IoU $\leftrightarrow$ Dice Score
If a U-Net lung segmentation model achieves $\text{IoU} = 0.80$:
$$\text{Dice} = \frac{2 \times 0.80}{1 + 0.80} = \frac{1.60}{1.80} \approx \mathbf{0.889\ (88.9\%)}$$
*(Notice: Dice score is always numerically $\ge$ IoU for any non-trivial overlap in $(0,1)$).*

---

## 5. Quick Revision Bullets

* **Never rely on Accuracy alone** when classes are imbalanced—use **Precision, Recall, $F_1$, or PR-AUC**.
* **Object Detection standard:** **$\text{mAP}$** averages the **Area Under the Precision-Recall Curve ($\text{AP}$)** across all classes at a given $\text{IoU}$ threshold ($\text{mAP}@0.5$ for VOC; $\text{mAP}@[0.5:0.95]$ for COCO).
* **Duplicate detections:** Two predicted boxes on one ground-truth object give **1 $TP$ and 1 $FP$** (lowering Precision)—which is why **NMS** directly boosts $\text{mAP}$.
* **Segmentation standards:** Use **$\text{mIoU}$** (general scenes) or **Dice Coefficient** (medical imaging)—never Pixel Accuracy alone.
* **IoU vs Dice relationship:** Both measure overlap monotonically; $\text{Dice} = \frac{2\,\text{IoU}}{1 + \text{IoU}}$.
