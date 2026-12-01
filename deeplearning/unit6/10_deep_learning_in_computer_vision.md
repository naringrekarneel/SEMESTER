# Topic 10: Deep Learning in Computer Vision

> **Topic 10 of 12** $\cdot$ **Core Deep Learning Application Domain**

---

## 1. What Is Computer Vision? (ELI5 Intuition)

A human looking at a photo of a dog instantly recognizes *"dog, four legs, grass, ball"*. A computer, however, sees only a giant grid of numbers (pixel intensities). **Computer Vision (CV)** enables computers to interpret, analyze, and understand visual information from images and video using deep learning.

**Examples:** Face recognition, Object detection, Medical X-ray diagnosis, Self-driving perception, Video surveillance.

---

## 2. How Computers Represent Digital Images

A digital RGB image is a 3D numerical array of pixels with three color channels (**Red, Green, Blue**), each typically in $[0, 255]$:
- Pure Red pixel: $(255, 0, 0)$
- Standard $224 \times 224$ RGB image tensor:

$$
224 \times 224 \times 3 = \boxed{150,528\text{ numerical values}}
$$

---

## 3. Five Major Tasks in Computer Vision

| Task | What It Does | Output | Popular Models |
| :--- | :--- | :--- | :--- |
| **A. Image Classification** | Assigns a single label to the entire image | Class label (`Cat`) | ResNet, VGG, ViT |
| **B. Object Detection** | Finds multiple objects & their locations | Class labels + **Bounding Boxes** | **YOLO**, Faster R-CNN, SSD |
| **C. Image Segmentation** | Classifies **every pixel** (`Semantic` = class per pixel; `Instance` = separate masks per object) | Pixel-level mask | **U-Net**, Mask R-CNN |
| **D. Face Recognition** | Detects face $\to$ extracts embedding $\to$ matches against stored identity templates | Identity / Verification score | FaceNet, ArcFace |
| **E. Image Generation** | Synthesizes, edits, or restores brand-new images | Generated RGB image | **Diffusion**, GANs, VAEs |

---

## 4. CNN Architecture in Computer Vision

CNNs process 2D grid data hierarchically: early layers detect edges $\to$ middle layers detect textures/shapes $\to$ deep layers detect complete objects.

```
Input (224x224x3) ──> [ Conv2d ] ──> [ ReLU ] ──> [ MaxPool ] ──> ... ──> [ Flatten ] ──> [ FC ] ──> [ Softmax ]
```

- **Convolution:** Slides kernel $K$ over image $X$:

$$
Y(i, j) = \sum_m \sum_n X(i + m, j + n) K(m, n)
$$

- **ReLU Activation:** $f(x) = \max(0, x)$ introduces non-linearity.
- **Max Pooling ($2 \times 2$, Stride $2$):** Downsamples spatial dimensions while preserving strong activations:

$$
\begin{bmatrix}
1 & 3 & 2 & 4 \\
5 & 6 & 1 & 2 \\
7 & 2 & 8 & 3 \\
1 & 4 & 2 & 9
\end{bmatrix}
\xrightarrow{2 \times 2 \text{ MaxPool, } S=2}
\begin{bmatrix}
6 & 4 \\
7 & 9
\end{bmatrix}
$$

---

## 5. Landmark Vision Architectures

| Architecture | Key Contribution |
| :--- | :--- |
| **LeNet-5 (1998)** | Pioneered CNNs on handwritten grayscale digits |
| **AlexNet (2012)** | Scaled CNNs onto GPUs with ReLU, Dropout & ImageNet breakthrough |
| **VGG-16 (2014)** | Uniform stacked $3 \times 3$ convolutions |
| **ResNet (2015)** | Residual skip connections enabling $152+$ layer training |
| **Vision Transformer (ViT)** | Splits images into patches ($16 \times 16$) processed by Transformer Self-Attention |

---

## 6. Data Augmentation & Evaluation Metrics

- **Data Augmentation:** Rotation, horizontal flipping, random cropping, zooming, and brightness/contrast jitter reduce overfitting on limited image datasets.
- **Evaluation Metrics:**
  - *Classification:* Accuracy, Precision, Recall, $F_1$-Score.
  - *Detection / Segmentation:* **IoU** and **mAP** / **Dice**.

$$
\text{IoU} = \frac{\text{Area of Intersection}}{\text{Area of Union}} = \frac{60}{100} = \boxed{0.60\ (60\%)}
$$

---

## 7. Real-World Applications, Advantages & Challenges

- **Applications:** Healthcare (tumor segmentation), Automotive (lane/pedestrian detection), Manufacturing (production-line defect inspection), Retail (automated checkout).

| Advantages | Challenges |
| :--- | :--- |
| Automatic hierarchical feature extraction | Needs large labeled datasets & GPU compute |
| High accuracy across diverse visual tasks | Sensitive to poor lighting, blur, or weather |
| Enables real-time edge inference (`YOLO`, `MobileNet`) | Bias and privacy concerns in surveillance/biometrics |

---

## 8. Quick Revision Sheet

- **RGB Image:** $H \times W \times 3$ array of pixel values in $[0, 255]$.
- **5 Core Tasks:** Classification (label), Detection (boxes), Segmentation (pixel masks), Face Recognition (embeddings), Generation (Diffusion/GAN).
- **CNN Core:** `Conv` (extracts features) + `ReLU` (non-linearity) + `Pooling` (shrinks $H, W$) + `FC/Softmax` (predicts).
- **IoU:** $\frac{\text{Intersection}}{\text{Union}}$ measures box/mask overlap.

---

## 9. Practice Questions (With Answers)

### Conceptual Questions
1. **Which architecture is primarily designed for image processing?**  
   *Answer:* **CNN (Convolutional Neural Network)** *(and Vision Transformers / ViT)*.
2. **Which CNN operation reduces spatial dimensions?**  
   *Answer:* **Pooling** (or strided convolution).
3. **Which metric measures overlap between predicted and actual bounding boxes?**  
   *Answer:* **IoU (Intersection over Union)**.

### Practical Problem (Q4)
**You are developing a computer vision system to identify defective products on a factory production line.**
- **Architecture:** **CNN / ResNet50** (for pass/fail defect classification) or **YOLO** (real-time bounding-box localization of scratches/cracks).
- **Role of Convolution & Pooling:** Convolution filters automatically extract fine defect edges, cracks, and surface anomalies; Pooling reduces spatial dimensions and compute cost for fast real-time factory throughput.
- **Data Augmentation:** Small rotations, horizontal/vertical flips (if parts are symmetric), and brightness/contrast jitter to handle factory lighting variations.
- **Evaluation Metrics:** **Recall** (critical so defective items aren't shipped), **Precision & $F_1$-Score** (classification), and **IoU / mAP** (if localizing defect boxes).
