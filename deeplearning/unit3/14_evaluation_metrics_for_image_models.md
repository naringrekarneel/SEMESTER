# Topic 14: Evaluation for Image Models

> **Topic 14 of 14** $\cdot$ **Final Topic in CNN Syllabus** $\cdot$ **High Exam Importance**

---

## 1. What Is Image Model Evaluation?

After training a CNN to classify images (Cat, Dog, Horse), detect objects, or segment tumors, we use **evaluation metrics** to quantify how accurately and reliably the model performs on unseen test data.

Different computer vision tasks require fundamentally different evaluation metrics:

| Vision Task | Common Evaluation Metrics |
| :--- | :--- |
| **Image Classification** | Accuracy, Precision, Recall, $F_1$-Score, Top-$k$ Accuracy |
| **Object Detection** | Intersection over Union (IoU), Precision, Recall, AP, **mAP** |
| **Image Segmentation** | Pixel Accuracy, IoU / **Mean IoU ($\text{mIoU}$)**, **Dice Coefficient** |

---

## 2. Confusion Matrix (Foundation of Classification Metrics)

A **confusion matrix** evaluates classification by comparing actual ground-truth labels against predicted labels.

| | **Predicted: Positive** | **Predicted: Negative** |
| :--- | :---: | :---: |
| **Actual: Positive** | **TP** (True Positive) | **FN** (False Negative) |
| **Actual: Negative** | **FP** (False Positive) | **TN** (True Negative) |

- **True Positive (TP):** Model correctly predicts positive (Cat image $\to$ Cat).
- **True Negative (TN):** Model correctly predicts negative (Non-cat image $\to$ Not Cat).
- **False Positive (FP):** Model wrongly predicts positive (Dog image $\to$ Cat).
- **False Negative (FN):** Model wrongly predicts negative (Cat image $\to$ Not Cat).

---

## 3. Image Classification Metrics

### A. Accuracy
Measures the overall percentage of correct predictions:

$$
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}
$$

**Example:** Model classifies $90$ images correctly out of $100$:

$$
\text{Accuracy} = \frac{90}{100} \times 100\% = \boxed{90\%}
$$

> **Major Limitation (Class Imbalance Trap):**  
> If $95$ images are Cats and only $5$ are Dogs, a dummy model that blindly predicts `"Cat"` every time gets **$95\%$ accuracy** while achieving **$0\%$** detection on Dogs!

---

### B. Precision
Measures how trustworthy the model's positive predictions are (*"Out of all predicted positives, how many are actually positive?"*):

$$
\text{Precision} = \frac{TP}{TP + FP}
$$

**Example:** $TP = 80$, $FP = 20$:

$$
\text{Precision} = \frac{80}{80 + 20} = \frac{80}{100} = 0.80 = \boxed{80\%}
$$

- **High Precision $\implies$ Few False Positives.**
- **Use Case:** Spam filtering or copyright strikes (avoid flagging genuine items as spam).

---

### C. Recall (Sensitivity)
Measures how completely the model captures actual positives (*"Out of all real positives, how many did we catch?"*):

$$
\text{Recall} = \frac{TP}{TP + FN}
$$

**Example:** $TP = 80$, $FN = 20$:

$$
\text{Recall} = \frac{80}{80 + 20} = \frac{80}{100} = 0.80 = \boxed{80\%}
$$

- **High Recall $\implies$ Few False Negatives.**
- **Use Case:** Medical cancer/tumor screening (missing a real disease case is far more dangerous than a false alarm).

---

### D. $F_1$-Score
The **harmonic mean** of Precision and Recall, penalizing extreme imbalance between the two:

$$
F_1 = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN}
$$

**Example:** If $\text{Precision} = 0.80$ and $\text{Recall} = 0.80$:

$$
F_1 = 2 \times \frac{0.80 \times 0.80}{0.80 + 0.80} = \boxed{0.80\ (80\%)}
$$

---

### E. Top-$1$ vs. Top-$5$ Accuracy (Multi-Class Benchmarks)
- **Top-1 Accuracy:** The single highest-probability predicted class must equal the ground-truth label.
- **Top-5 Accuracy:** Standard on large-vocabulary datasets like **ImageNet (1,000 classes)**—counts as correct if the true label appears anywhere inside the model's **top 5** highest-probability predictions.

---

## 4. Object Detection Evaluation Metrics

Object detection must judge both **class correctness** AND **bounding box tightness**.

### A. Intersection over Union (IoU)

$$
\text{IoU} = \frac{\text{Area}(B_p \cap B_{gt})}{\text{Area}(B_p \cup B_{gt})}
$$

A predicted box counts as a **True Positive ($TP$)** only if the predicted class matches AND $\text{IoU} \ge \tau$ (commonly $\tau = 0.5$), and duplicate boxes for the same ground-truth object count as **False Positives ($FP$)**.

### B. Average Precision ($\text{AP}$) and Mean Average Precision ($\text{mAP}$)
1. Sort all detections for class $c$ by descending confidence score.
2. Plot the **Precision-Recall (PR) curve** across confidence ranks.
3. **$\text{AP}_c$** is the Area Under the Precision-Recall curve for class $c$.
4. **$\text{mAP}$** averages $\text{AP}_c$ across all $N$ object classes:

$$
\text{mAP} = \frac{1}{N} \sum_{c=1}^{N} \text{AP}_c
$$

- **$\text{mAP}@0.5$ (PASCAL VOC):** Evaluates mAP using a single IoU threshold of $0.5$.
- **$\text{mAP}@[0.5:0.95]$ (MS COCO):** Averages mAP across **10 IoU thresholds** ($0.50, 0.55, \dots, 0.95$), rewarding tight, precise localization.

**Worked Example:** For 3 classes with $\text{AP}_{\text{Car}} = 0.85$, $\text{AP}_{\text{Person}} = 0.75$, $\text{AP}_{\text{Dog}} = 0.65$:

$$
\text{mAP}@0.5 = \frac{0.85 + 0.75 + 0.65}{3} = \boxed{0.75\ (75\%)}
$$

---

## 5. Image Segmentation Evaluation Metrics

### A. Pixel Accuracy
Percentage of total pixels across the image classified correctly:

$$
\text{Pixel Accuracy} = \frac{\text{Correctly Classified Pixels}}{\text{Total Pixels}}
$$

*(Warning: Like classification Accuracy, Pixel Accuracy fails severely under class imbalance—a tiny 2% tumor can be completely missed while Pixel Accuracy reads $98\%$!)*

### B. IoU & Mean IoU ($\text{mIoU}$)
Computes pixel overlap for each class $c$ separately, then averages across all $C$ classes:

$$
\text{IoU}_c = \frac{|P_c \cap G_c|}{|P_c \cup G_c|} = \frac{TP_c}{TP_c + FP_c + FN_c}
$$

$$
\text{mIoU} = \frac{1}{C} \sum_{c=1}^{C} \text{IoU}_c
$$

### C. Dice Coefficient (Medical Segmentation Standard — U-Net)
Mathematically equivalent to the pixel-wise $F_1$-Score; heavily used in biomedical imaging:

$$
\text{Dice} = \frac{2|P \cap G|}{|P| + |G|} = \frac{2TP}{2TP + FP + FN} = \frac{2 \cdot \text{IoU}}{1 + \text{IoU}}
$$

**Worked Example:** If predicted mask $P$ has $50$ pixels, ground-truth $G$ has $50$ pixels, and overlap $|P \cap G| = 40$ pixels:

$$
\text{IoU} = \frac{40}{50 + 50 - 40} = \frac{40}{60} \approx \boxed{0.667}, \qquad
\text{Dice} = \frac{2 \times 40}{50 + 50} = \frac{80}{100} = \boxed{0.80}
$$

---

## 6. Exam-Ready Quick Revision Sheet

| Metric | Task | Must-Remember Formula | When to Prioritize |
| :--- | :--- | :--- | :--- |
| **Accuracy** | Classification | $\frac{TP + TN}{TP + TN + FP + FN}$ | Balanced datasets only |
| **Precision** | Classification | $\frac{TP}{TP + FP}$ | Costly False Positives (Spam) |
| **Recall** | Classification | $\frac{TP}{TP + FN}$ | Costly False Negatives (Cancer screening) |
| **$F_1$-Score** | Classification | $2 \cdot \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$ | Imbalanced classes |
| **mAP** | Detection | $\frac{1}{N}\sum_{c=1}^N \text{AP}_c$ | Standard YOLO / Faster R-CNN score |
| **Mean IoU ($\text{mIoU}$)** | Segmentation | $\frac{1}{C}\sum_{c=1}^C \frac{TP_c}{TP_c + FP_c + FN_c}$ | Scene / Road parsing |
| **Dice Coefficient** | Segmentation | $\frac{2|P \cap G|}{|P| + |G|}$ | Medical U-Net tumor masks |

---

## 7. Practice Questions (With Answers)

### Conceptual Questions
1. **Why is Accuracy unreliable on an imbalanced dataset (e.g., 95% healthy, 5% tumor)?**  
   *Answer:* Predicting the majority class for every image yields $95\%$ Accuracy while completely missing all $5\%$ minority tumor cases ($0\%$ Recall on the positive class).
2. **Which evaluation metric is the standard benchmark for comparing object detectors like YOLO and Faster R-CNN?**  
   *Answer:* **Mean Average Precision ($\text{mAP}$)** (such as $\text{mAP}@0.5$ or COCO $\text{mAP}@[0.5:0.95]$).
3. **Why are Mean IoU or Dice Coefficient preferred over Pixel Accuracy in medical segmentation?**  
   *Answer:* Foreground organs or tumors often occupy $<5\%$ of pixels; Pixel Accuracy is dominated by background pixels, whereas $\text{mIoU}$ and **Dice** directly measure overlap with the target mask.

### Practical Question
**A binary pneumonia classifier on $100$ X-rays produces $TP = 40$, $FP = 10$, $FN = 10$, $TN = 40$. Calculate Accuracy, Precision, Recall, and $F_1$-Score.**

- **Accuracy:** $\frac{40 + 40}{100} = \boxed{0.80\ (80\%)}$
- **Precision:** $\frac{40}{40 + 10} = \frac{40}{50} = \boxed{0.80\ (80\%)}$
- **Recall:** $\frac{40}{40 + 10} = \frac{40}{50} = \boxed{0.80\ (80\%)}$
- **$F_1$-Score:** $2 \times \frac{0.80 \times 0.80}{0.80 + 0.80} = \boxed{0.80\ (80\%)}$
