# Final Revision Checkpoint (Topics 09–11 & Complete Unit 3 Wrap-Up)

> **Covers:** `09_image_segmentation_and_unet` $\cdot$ `10_visualization_of_cnn` $\cdot$ `11_evaluation_for_image_models` $\cdot$ **Full Unit 3 Synthesis**

---

## 1. How Topics 09–11 Connect Together

1. **Topic 09 (Image Segmentation & U-Net)** extends CNNs from bounding boxes to **pixel-dense prediction** using an Encoder-Decoder U-Net where concatenation skip connections preserve crisp boundaries.
2. **Topic 10 (Visualization of CNNs)** provides the diagnostic lens (**DeconvNet**, **Saliency Maps**, **Occlusion**, **Grad-CAM**) to verify *which pixels* drove classification or segmentation predictions and catch dataset shortcuts.
3. **Topic 11 (Evaluation for Image Models)** gives the rigorous mathematical yardsticks—**$F_1$/Top-$k$** (Classification), **$\text{mAP}@0.5$ / COCO $\text{mAP}$** (Detection), and **$\text{mIoU}$ / Dice** (Segmentation)—so accuracy claims never mislead under class imbalance.

---

## 2. Full Unit 3 Architecture-to-Task Master Map

| Task | Output Type | Flagship Architectures | Core Loss / Mechanism | Primary Evaluation Metric |
| :--- | :--- | :--- | :--- | :--- |
| **Image Classification** | Single class label per image | LeNet, AlexNet, VGG, GoogLeNet, ResNet, EfficientNet | Cross-Entropy + GAP + Softmax | Top-1 / Top-5 Accuracy, $F_1$, ROC-AUC |
| **Object Detection** | Bounding boxes $(x,y,w,h)$ + class | Faster R-CNN (2-stage), YOLO (1-stage) | Classification + BBox Regression + NMS | $\text{IoU}$, $\text{mAP}@0.5$, $\text{mAP}@[0.5:0.95]$ |
| **Semantic / Medical Segmentation** | Dense class mask ($H\times W$) | U-Net (Encoder-Decoder + Concat Skips) | Pixel Cross-Entropy + Dice Loss | $\text{mIoU}$, Dice Coefficient |
| **Interpretability** | Spatial heatmap over input | DeconvNet, Saliency Maps, Grad-CAM | $\text{ReLU}\!\left(\sum_k \alpha_k^c A^k\right)$ | Visual alignment & Faithfulness checks |

---

## 3. Master Formula Quick-Reference (Unit 3 Complete)

1. **Conv / Pool Spatial Output:** $W_{\text{out}} = \left\lfloor \frac{W - K + 2P}{S} \right\rfloor + 1$
2. **Conv Parameters:** $(k_H \cdot k_W \cdot C_{\text{in}} + 1) \cdot C_{\text{out}}$ (Pool params $= 0$)
3. **Residual Block:** $y = \mathcal{F}(x) + x$
4. **Compound Scaling (EfficientNet):** $d = \alpha^\phi,\; w = \beta^\phi,\; r = \gamma^\phi$ with $\alpha\beta^2\gamma^2 \approx 2$
5. **IoU:** $\frac{\text{Area}(B_p \cap B_{gt})}{\text{Area}(B_p \cup B_{gt})}$
6. **Dice Score:** $\frac{2|P \cap G|}{|P| + |G|} = \frac{2\,\text{IoU}}{1 + \text{IoU}}$
7. **Grad-CAM:** $\alpha_k^c = \frac{1}{Z}\sum_{i,j}\frac{\partial y^c}{\partial A_{ij}^k}$, $\quad L_{\text{Grad-CAM}}^c = \text{ReLU}\!\left(\sum_k \alpha_k^c A^k\right)$

---

## 4. High-Yield Exam Self-Check (With Solutions)

1. **Q: Why does U-Net concatenate encoder features with decoder features instead of adding them like ResNet?**  
   **A:** ResNet adds features inside a forward-only stream primarily to preserve gradient flow across ultra-deep layers. U-Net concatenates early high-resolution encoder maps with upsampled coarse decoder maps so the downstream $3\times 3$ convolutions have full access to *both* crisp spatial edge coordinates and deep semantic context simultaneously.

2. **Q: Why is Grad-CAM computed on the *last* Convolutional layer rather than Layer 1 or the final FC layer?**  
   **A:** Layer 1 retains spatial coordinates but lacks high-level object semantics (only sees edges); FC layers carry high-level class semantics but completely destroy 2D spatial layout. The **last Conv layer** is the optimal sweet spot balancing rich semantic meaning with preserved 2D spatial geometry.

3. **Q: Explain why Pixel Accuracy can read $98\%$ on a brain-tumor MRI segmentation task even if the model fails completely.**  
   **A:** Healthy background pixels make up $\sim 98\%$ of the scan. Predicting "background" for every single pixel achieves $98\%$ Pixel Accuracy while getting **$0.0$ Tumor IoU** and **$0.0$ Dice Score**. Always use **Mean IoU** or **Dice Score** for segmentation.
