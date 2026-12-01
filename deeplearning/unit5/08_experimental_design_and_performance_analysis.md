# Topic 08: Experimental Design & Performance Analysis

> **Topic 8 of 8** $\cdot$ **Final Topic of Advanced Training Strategies** $\cdot$ **High Exam Importance**

---

## 1. ELI5 — What Is Experimental Design?

Suppose you train two deep learning models to classify cats and dogs: **Model A (Custom CNN)** and **Model B (ResNet)**. You want to know which architecture is genuinely better.

Can you simply compare their test accuracy if Model A trained for $10$ epochs and Model B trained for $100$ epochs, or if they used different train/test splits? **No—the comparison would be unfair!**

- **Experimental Design:** The systematic process of planning controlled, reproducible, unbiased experiments (fair splits, fixed seeds, matched baselines, controlled hyperparameters).
- **Performance Analysis:** Measuring, comparing, and diagnosing model behavior using appropriate metrics, learning curves, and error analysis.

---

## 2. Seven Steps in Deep Learning Experimental Design

1. **Define the Objective:** Specify task type (classification, regression, detection) and success metric upfront (e.g., Recall for medical diagnosis, Latency for mobile edge).
2. **Collect & Audit the Dataset:** Ensure balanced, representative, uncorrupted data free of duplicates.
3. **Split the Dataset Fairly:** Partition into non-overlapping **Training / Validation / Test** splits (using **Stratified Splitting** if classes are imbalanced, and strictly avoiding **Data Leakage**!).
4. **Establish a Simple Baseline:** Train a fast, simple model (e.g., Logistic Regression or small CNN) before building complex architectures.
5. **Train with Controlled Variables:** Fix random seeds; change **only one factor at a time** (architecture, optimizer, or augmentation) to isolate true improvements (**Ablation Study**).
6. **Evaluate on Validation Metrics & Learning Curves:** Monitor loss/accuracy across epochs to diagnose bias vs. variance.
7. **Final Unbiased Test & Error Analysis:** Evaluate the finalized model **once** on the held-out Test set and inspect failure cases.

---

## 3. Dataset Splitting & Data Leakage Prevention

| Split | Purpose | Typical Ratio (10,000 Images) |
| :--- | :--- | :---: |
| **Training Set** | Updates model weights via backpropagation | $70\%$ ($7,000$) |
| **Validation Set** | Hyperparameter tuning, early stopping & model selection | $15\%$ ($1,500$) |
| **Test Set** | Unbiased final evaluation of generalization | $15\%$ ($1,500$) |

> **Golden Rules:**
> - **Never tune hyperparameters on the Test set!** Repeatedly checking test accuracy leaks test information into design choices.
> - **Prevent Data Leakage:** Always compute normalization statistics (mean/std), PCA, or oversampling (SMOTE) on the **Training split only**, then transform Validation and Test using those training statistics.
> - **Small Datasets ($k$-Fold Cross-Validation):** Split data into $k$ folds (e.g., $k=5$ or $10$), train $k$ times holding each fold out as validation, and report **mean $\pm$ standard deviation** across folds.

---

## 4. Performance Evaluation Metrics (Worked Classification Example)

### A. Confusion Matrix
Suppose a disease detection model evaluates $100$ test scans:

| | **Predicted: Positive** | **Predicted: Negative** |
| :--- | :---: | :---: |
| **Actual: Positive** | **$TP = 40$** | **$FN = 10$** |
| **Actual: Negative** | **$FP = 5$** | **$TN = 45$** |

- **$TP$ (True Positive):** Sick patient correctly diagnosed as sick ($40$).
- **$TN$ (True Negative):** Healthy patient correctly cleared as healthy ($45$).
- **$FP$ (False Positive — Type I Error):** Healthy patient falsely flagged as sick ($5$).
- **$FN$ (False Negative — Type II Error):** Sick patient missed by the test ($10$).

---

### B. Classification Metrics Calculations (Step-by-Step!)

1. **Accuracy** (percentage of all predictions correct):

$$
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN} = \frac{40 + 45}{40 + 45 + 5 + 10} = \frac{85}{100} = \boxed{85.0\%}
$$

2. **Precision** (when the model predicts Positive, how often is it right?):

$$
\text{Precision} = \frac{TP}{TP + FP} = \frac{40}{40 + 5} = \frac{40}{45} \approx \boxed{0.889\ (88.9\%)}
$$

3. **Recall / Sensitivity** (out of all actually sick patients, how many did we catch?):

$$
\text{Recall} = \frac{TP}{TP + FN} = \frac{40}{40 + 10} = \frac{40}{50} = \boxed{0.800\ (80.0\%)}
$$

4. **$F_1$-Score** (harmonic mean balancing Precision & Recall):

$$
F_1 = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2TP}{2TP + FP + FN} = \frac{2(40)}{80 + 5 + 10} = \frac{80}{95} \approx \boxed{0.842\ (84.2\%)}
$$

---

### C. Regression Metrics Quick Reference

| Metric | Formula | Behavior |
| :--- | :--- | :--- |
| **MSE** | $\frac{1}{N}\sum_{i=1}^N (y_i - \hat{y}_i)^2$ | Heavily penalizes large outlier errors |
| **RMSE** | $\sqrt{\text{MSE}}$ | Same units as target variable $y$ |
| **MAE** | $\frac{1}{N}\sum_{i=1}^N \|y_i - \hat{y}_i\|$ | Robust to outliers |

---

## 5. Learning Curves, Ablation Studies & Error Analysis

### Diagnosing Training via Learning Curves

| Train Error | Validation Error | Diagnosis | Best Next Action |
| :--- | :--- | :--- | :--- |
| High | High (close to Train) | **High Bias (Underfitting)** | Larger model, train longer, lower regularization |
| Very Low | High (big gap!) | **High Variance (Overfitting)** | More data, **Data Augmentation**, Dropout, $L_2$, Early Stopping |
| Low | Low | **Well-Generalized** | Ready for final Test evaluation! |

### Ablation Studies
An **Ablation Study** systematically removes or disables one component of a deep learning pipeline at a time (e.g., *ResNet with BatchNorm vs without BatchNorm*, or *with Augmentation vs without Augmentation*) while holding everything else fixed—proving empirically which components truly contribute to performance.

---

## 6. Quick Revision Sheet

- **Experimental Design** guarantees fair, controlled, reproducible comparisons (fixed seeds, fair splits, baselines, ablations).
- **Train / Validation / Test:** Train fits weights $\cdot$ Validation tunes hyperparameters $\cdot$ Test reports unbiased final accuracy **once**.
- **Data Leakage:** Never compute normalization stats or augmentations across the Test split.
- **Confusion Matrix Metrics:**
  - $\text{Accuracy} = \frac{TP+TN}{\text{Total}}$ (avoid on imbalanced data!)
  - $\text{Precision} = \frac{TP}{TP+FP}$ (lowers False Alarms)
  - $\text{Recall} = \frac{TP}{TP+FN}$ (lowers Missed Positives)
  - $F_1 = \frac{2TP}{2TP+FP+FN}$ (balances both)
- **Ablation Study:** Change **one component at a time** to measure its causal contribution.

---

## 7. Practice Questions (With Answers)

1. **Why should the Test set never be used to tune learning rates or choose model architectures?**  
   *Answer:* Repeatedly tuning decisions against the Test set leaks information about test samples into your design choices, producing **optimistically biased metrics** that overstate true real-world generalization. Always use the **Validation set** (or $k$-Fold CV) for tuning.

2. **What is an Ablation Study, and why is it critical in Deep Learning research?**  
   *Answer:* An experiment where individual components (e.g., residual connections, dropout, or loss scaling) are removed or swapped **one at a time** while keeping all other variables identical, proving which design choices genuinely improve results.

3. **In a cancer screening classifier, which metric matters more: Precision or Recall? Explain why.**  
   *Answer:* **Recall** ($\frac{TP}{TP+FN}$), because a **False Negative** (missing a real cancer patient) can be fatal, whereas a False Positive only triggers a secondary follow-up test.

4. **Practical Calculation:**  
   **A fraud detector evaluates $200$ transactions and records $TP = 30$, $FP = 10$, $FN = 20$, $TN = 140$. Compute Accuracy, Precision, Recall, and $F_1$-Score.**
   - **Accuracy:** $\frac{30 + 140}{200} = \frac{170}{200} = \boxed{85.0\%}$
   - **Precision:** $\frac{30}{30 + 10} = \frac{30}{40} = \boxed{0.75\ (75.0\%)}$
   - **Recall:** $\frac{30}{30 + 20} = \frac{30}{50} = \boxed{0.60\ (60.0\%)}$
   - **$F_1$-Score:** $2 \times \frac{0.75 \times 0.60}{0.75 + 0.60} = \frac{0.90}{1.35} \approx \boxed{0.667\ (66.7\%)}$
