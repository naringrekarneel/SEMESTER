# Topic 08: Object Detection (R-CNN Family & YOLO)

---

## 1. Simple Explanation

### ELI5 Intuition
Image classification answers: *"Is there a cat in this picture?"*  
**Object Detection** answers two harder questions for *every* object in the scene: **"WHAT is each object, and WHERE is its exact bounding box?"**

There are two main ways detectives search a crowded room:
- **Two-Stage Detectors (R-CNN family):** First, walk around putting sticky notes on every suspicious spot (*Region Proposals*). Second, examine each sticky note closely with a magnifying glass to classify what's inside and tighten the box. (**Very accurate, slower**).
- **Single-Stage Detectors (YOLO — You Only Look Once):** Take a single glance over a grid laid across the room and predict all object labels and bounding boxes simultaneously in one shot! (**Blazingly fast, real-time**).

### Technical Explanation
Object detection combines **multi-object classification** (categorical labels) and **spatial localization** (continuous bounding-box regression: $x, y, w, h$). Modern deep learning detectors split into:
1. **Two-Stage Region-Based Detectors:** `R-CNN` $\to$ `Fast R-CNN` $\to$ `Faster R-CNN`
2. **One-Stage Regression Detectors:** `YOLO` (v1–v8+), `SSD`, `RetinaNet`

---

## 2. Real-World Intuition & Examples

- **Autonomous Driving & Drones (YOLO):** Needs **30–100+ FPS** real-time inference to detect pedestrians, cars, and traffic lights instantaneously on edge GPUs.
- **Medical Pathology / Precision Satellite Inspection (Faster R-CNN):** When tiny overlapping targets and maximum detection accuracy matter more than millisecond speed, two-stage detectors shine.

---

## 3. Core Algorithms & Evolution

### A. Shared Building Blocks (Must-Know!)

1. **Intersection over Union (IoU):** Measures box overlap between Predicted box $B_p$ and Ground-Truth box $B_{gt}$:
   $$\text{IoU} = \frac{\text{Area}(B_p \cap B_{gt})}{\text{Area}(B_p \cup B_{gt})} \in [0, 1]$$
   *(Typically $\text{IoU} \ge 0.5$ counts as a valid detection).*

2. **Non-Maximum Suppression (NMS):** Detectors often predict multiple overlapping boxes for the *same* object. NMS cleans duplicates:
   - Step 1: Discard boxes below confidence threshold (e.g., $< 0.5$).
   - Step 2: Pick the box with the **highest confidence score** and keep it.
   - Step 3: Suppress (delete) all remaining same-class boxes whose $\text{IoU}$ with the kept box exceeds a threshold (e.g., $\text{IoU} > 0.5$).
   - Step 4: Repeat until no boxes remain.

3. **Anchor Boxes (Prior Boxes):** Predefined aspect-ratio/scale template boxes (tall-thin for pedestrians, wide-flat for cars) placed at every grid cell so the network only predicts small offsets $(\Delta x, \Delta y, \Delta w, \Delta h)$ rather than regressing arbitrary coordinates from scratch.

---

### B. The Two-Stage Family: Evolution of R-CNN

| Model | Year | How Regions Are Proposed | Feature Extraction | Speed Bottleneck / Key Breakthrough |
| :--- | :---: | :--- | :--- | :--- |
| **R-CNN** | 2014 | **Selective Search** ($\sim 2,000$ warped crops) | Runs CNN **2,000 separate times** per image | Painfully slow (~47s/img); used separate SVM + BBox regressor (not end-to-end). |
| **Fast R-CNN** | 2015 | **Selective Search** ($\sim 2,000$ proposals) | Runs CNN **ONCE** over full image; uses **RoI Pooling** | ~200$\times$ faster testing (~2s/img), **End-to-End multi-task loss**; bottleneck became Selective Search on CPU! |
| **Faster R-CNN** | 2015 | **Region Proposal Network (RPN)** (learned CNN on GPU!) | Shared backbone + RPN + **RoI Pooling** | Eliminated Selective Search completely; full GPU end-to-end training (~5–7 FPS). |

> **Must-Remember Exam Point — What is RoI Pooling?**  
> Region of Interest (RoI) Pooling takes variable-sized proposed boxes on the shared CNN feature map and divides each into a fixed grid (e.g., $7 \times 7$), max-pooling each bin so every proposal becomes a fixed-size $7 \times 7 \times C$ tensor compatible with downstream FC layers. *(Mask R-CNN later improved this to **RoIAlign** using bilinear interpolation to eliminate quantization misalignment).*

---

### C. Single-Stage: YOLO (You Only Look Once — Redmon et al., 2016)
- **Core Pipeline:**
  1. Divides the input image into an **$S \times S$ grid** (e.g., $7 \times 7$ in YOLOv1).
  2. The grid cell containing an object's **center** is responsible for detecting that object.
  3. Each grid cell predicts **$B$ bounding boxes** $(x, y, w, h, \text{confidence})$ + **$C$ class probabilities**:
     $$\text{Output Tensor Shape} = S \times S \times (B \cdot 5 + C)$$
     *(For YOLOv1 on PASCAL VOC: $S=7, B=2, C=20 \implies 7 \times 7 \times (2\cdot 5 + 20) = \mathbf{7 \times 7 \times 30}$).*
  4. Runs NMS to produce final detections in a **single forward pass** ($45\text{--}155\text{ FPS}$).

- **Two-Stage vs One-Stage Trade-off:**

| Criterion | Two-Stage (**Faster R-CNN**) | One-Stage (**YOLO**) |
| :--- | :--- | :--- |
| **Inference Speed** | Slower (~5–15 FPS) | **Real-time** (~45–150+ FPS) |
| **Small / Crowded Objects** | Stronger (dedicated RoI crop refinement) | Historically weaker (improved in YOLOv3+ via FPN multi-scale heads) |
| **Background False Positives** | Lower (RPN filters background first) | Higher (harder class imbalance, addressed by Focal Loss in RetinaNet / modern YOLO) |

---

## 4. Step-by-Step Worked Examples

### Example 1: IoU Calculation
Suppose Ground Truth Box $B_{gt} = [x_1=2, y_1=2, x_2=6, y_2=6]$ and Predicted Box $B_p = [x_1=4, y_1=4, x_2=8, y_2=8]$:
1. **Intersection coordinates:**
   - $x_{\text{left}} = \max(2, 4) = 4$, $y_{\text{top}} = \max(2, 4) = 4$
   - $x_{\text{right}} = \min(6, 8) = 6$, $y_{\text{bottom}} = \min(6, 8) = 6$
   - $\text{Area}_{\text{inter}} = (6 - 4) \times (6 - 4) = 2 \times 2 = \mathbf{4}$
2. **Individual Areas:**
   - $\text{Area}(B_{gt}) = (6-2)(6-2) = 16$
   - $\text{Area}(B_p) = (8-4)(8-4) = 16$
3. **Union Area & IoU:**
   - $\text{Area}_{\text{union}} = 16 + 16 - 4 = \mathbf{28}$
   - $\text{IoU} = \frac{4}{28} = \frac{1}{7} \approx \mathbf{0.143}$ (Poor match since $< 0.5$).

### Example 2: YOLOv1 Output Tensor Size
Suppose we customize YOLOv1 with a $13 \times 13$ grid, $B = 3$ bounding boxes per cell, and $C = 80$ COCO classes:
$$\text{Output Channels per Cell} = B \cdot 5 + C = 3(5) + 80 = 95$$
$$\text{Output Tensor Shape} = \mathbf{13 \times 13 \times 95}$$
*(Total bounding boxes proposed before NMS $= 13 \times 13 \times 3 = 507$).*

---

## 5. Quick Revision Bullets

* **R-CNN $\to$ Fast $\to$ Faster:** R-CNN ran CNN $2,000\times$ per image; Fast R-CNN ran CNN **once** + **RoI Pooling**; Faster R-CNN replaced slow CPU Selective Search with a learned **Region Proposal Network (RPN)**.
* **YOLO:** Frames detection as **one-shot spatial grid regression** outputting $S \times S \times (B \cdot 5 + C)$ in real time.
* **IoU:** $\frac{\text{Intersection}}{\text{Union}}$ measures box alignment; standard threshold $= 0.5$.
* **NMS (Non-Maximum Suppression):** Removes duplicate overlapping boxes for the same object by greedily keeping highest-confidence boxes and suppressing neighbors with high IoU.
* **Trade-off Rule:** **Faster R-CNN** prioritizes accuracy (especially small objects); **YOLO** prioritizes real-time speed.
