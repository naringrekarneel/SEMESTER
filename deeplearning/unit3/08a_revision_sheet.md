# Revision Checkpoint II (Topics 05–08)

> **Covers:** `05_classic_architectures_part2` $\cdot$ `06_width_and_depth_of_neural_networks` $\cdot$ `07_transfer_learning_and_data_augmentation` $\cdot$ `08_object_detection_yolo_and_rcnn`

---

## 1. How These 4 Topics Connect Together

1. **Topic 05 (VGGNet, GoogLeNet, ResNet)** scaled CNNs to extreme depth by replacing large filters with stacked $3\times 3$ blocks (VGG), introducing parallel multi-scale $1\times 1$ bottlenecks (GoogLeNet), and inventing **residual skip connections** (ResNet) to solve deep gradient degradation.
2. **Topic 06 (Width & Depth)** formalized *how* scaling depth ($d$), width ($w$), and resolution ($r$) trades off expressiveness, optimization ease, and quadratic FLOPs/memory growth—culminating in **WideResNet** and **EfficientNet Compound Scaling**.
3. **Topic 07 (Transfer Learning & Data Augmentation)** showed how to *reuse* pretrained backbones (like ResNet-50 / EfficientNet) on smaller target datasets via feature extraction, differential-LR fine-tuning, and label-preserving augmentations (including Mixup/CutMix).
4. **Topic 08 (Object Detection: R-CNN & YOLO)** repurposed those pretrained CNN backbones as **feature extractors** inside **Faster R-CNN** (RPN + RoI Pooling) and **YOLO** (single-shot grid regression + NMS) to localize and classify multiple objects per image.

---

## 2. Master Formula & Concept Matrix

| Concept | Core Formula / Mechanism | High-Yield Takeaway |
| :--- | :--- | :--- |
| **Residual Block** | $y = \mathcal{F}(x) + x$ | Gradient has an additive $+1$ highway $\implies$ trains 152+ layers. |
| **EfficientNet Compound Scaling** | $d=\alpha^\phi,\; w=\beta^\phi,\; r=\gamma^\phi$ under $\alpha\beta^2\gamma^2 \approx 2$ | Width & resolution scale FLOPs **quadratically**; depth scales **linearly**. |
| **Mixup Augmentation** | $\tilde{x} = \lambda x_i + (1-\lambda)x_j$, $\tilde{y} = \lambda y_i + (1-\lambda)y_j$ | Softens labels & smooths decision boundaries. |
| **IoU (Jaccard Index)** | $\text{IoU} = \frac{\text{Area}(B_p \cap B_{gt})}{\text{Area}(B_p \cup B_{gt})}$ | Measures predicted vs ground-truth box alignment. |
| **YOLOv1 Output Grid** | $S \times S \times (B \cdot 5 + C)$ | Single-pass grid detection + NMS cleanup. |

---

## 3. Architecture & Strategy Quick Decisions

- **Small Target Dataset + Domain Similar to ImageNet:** Freeze pretrained ResNet/EfficientNet backbone; train only the new linear classifier head.
- **Large Target Dataset or Different Domain (e.g., X-rays):** Unfreeze top/all backbone layers + use $10\times$ smaller LR on backbone + strong augmentation.
- **Need Real-Time Video Detection ($>30\text{ FPS}$):** Use **YOLO** (one-stage detector).
- **Need Maximum Precision on Tiny/Crowded Objects:** Use **Faster R-CNN** (two-stage with RPN + FPN).

---

## 4. High-Yield Exam Self-Check (With Solutions)

1. **Q: Why didn't ResNet's degradation problem go away simply by adding Dropout or BatchNorm?**  
   **A:** Degradation is an *optimization* issue, not overfitting—plain 56-layer nets showed higher **training** error than 20-layer nets. Unconstrained non-linear stacks struggle to learn identity mappings ($H(x)=x$). Skip connections re-parameterize layers to learn residuals ($\mathcal{F}(x)=H(x)-x \approx 0$), making identity easy to preserve.

2. **Q: Explain the difference between Fast R-CNN and Faster R-CNN in one sentence.**  
   **A:** Fast R-CNN still depended on slow CPU-bound **Selective Search** for region proposals, whereas Faster R-CNN replaced Selective Search with a fast, end-to-end trainable **Region Proposal Network (RPN)** running directly on GPU feature maps.
