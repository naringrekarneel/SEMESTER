# Topic 11: Object Detection — YOLO and R-CNN

> **Topic 11 of 14** $\cdot$ **Very High Exam & Interview Importance**

---

## 1. ELI5 — What Is Object Detection?

Suppose a photo contains $2$ people, $1$ car, $1$ dog, and $1$ bicycle.
- **Image Classification** only gives an image-level tag: *"This image contains a dog."*
- **Object Detection** finds **every object** and answers two questions simultaneously:
  1. **What** object is present? (Class label)
  2. **Where** is it located? (Rectangular **Bounding Box**)

> **Exam Definition:**  
> **Object Detection** is a computer vision task that localizes and classifies multiple objects within an image by predicting class labels paired with rectangular bounding boxes.

---

## 2. Image Classification vs. Object Detection

| Feature | **Image Classification** | **Object Detection** |
| :--- | :--- | :--- |
| **Main Purpose** | Assign a label to the whole image | Locate and classify all target objects |
| **Output** | Single class label / probabilities | Multiple class labels + bounding boxes |
| **Number of Objects** | Typically one primary prediction | Multiple objects per image |
| **Example** | `"Dog"` | `"Dog at (x, y, w, h)"`, `"Car at (x, y, w, h)"` |

---

## 3. Bounding Boxes

A **bounding box** is a rectangular box tightly enclosing an object, commonly parameterized as:

$$
B = (x, y, w, h)
$$

- $x$: Horizontal center coordinate
- $y$: Vertical center coordinate
- $w$: Box width
- $h$: Box height

In normalized YOLO format, $(x, y, w, h) \in [0, 1]$ are normalized relative to image width and height:

$$
B = (0.5, 0.4, 0.3, 0.2)
$$

Meaning: center at $(50\%\text{ width}, 40\%\text{ height})$, box width $= 30\%$ of image width, height $= 20\%$ of image height.

---

## 4. Intersection over Union (IoU)

**IoU** measures how well a predicted bounding box overlaps the actual ground-truth box:

$$
\text{IoU} = \frac{\text{Area of Intersection}}{\text{Area of Union}}
$$

### Worked Example
Suppose:
- Area of predicted box $= 100$
- Area of ground-truth box $= 100$
- Overlapping (intersection) area $= 60$

1. **Compute Union Area:**

$$
\text{Union} = 100 + 100 - 60 = 140
$$

2. **Compute IoU:**

$$
\text{IoU} = \frac{60}{140} \approx \boxed{0.429}
$$

| IoU Score | Interpretation |
| :---: | :--- |
| $0.00$ | No overlap |
| $0.25$ | Poor / low overlap |
| $0.50$ | Moderate overlap (common VOC threshold) |
| $0.75$ | Good / tight overlap |
| $1.00$ | Perfect overlap |

---

# PART A: The R-CNN Family (Two-Stage Detectors)

## 5. R-CNN (2014)

**R-CNN (Region-based Convolutional Neural Network)**, introduced by Ross Girshick et al. (2014), uses a **two-stage approach**: first propose candidate regions, then classify them.

### 4 Steps of R-CNN
1. **Region Proposal (Selective Search):** Generates $\sim 2,000$ candidate object regions on the image.
2. **CNN Feature Extraction:** Warps each of the $2,000$ cropped regions and passes them **separately** through a CNN.
3. **Classification (SVM):** Classifies each region's feature vector using class-specific Support Vector Machines.
4. **Bounding Box Regression:** Refines bounding box coordinates cleanly.

**Limitations of R-CNN:**
- Runs a heavy CNN forward pass **2,000 times per image** $\to$ painfully slow ($\sim 47\text{s}$/image).
- Multi-stage training (CNN + SVM + regressor not trained cleanly end-to-end).

---

## 6. Fast R-CNN (2015)

Introduced by Ross Girshick (2015), **Fast R-CNN** fixed R-CNN's redundant computation by running the CNN **only ONCE over the entire image**:
1. Pass full image through CNN once $\to$ **shared feature map**.
2. Extract $\sim 2,000$ proposals using Selective Search.
3. Apply **RoI Pooling (Region of Interest Pooling)** to convert variable-sized proposal regions on the feature map into fixed-size vectors.
4. Feed fixed vectors into FC layers for joint Softmax classification + Bounding Box regression.

- **Advantage:** Orders of magnitude faster than R-CNN; end-to-end multi-task training.
- **Remaining Bottleneck:** Still depends on slow CPU-bound **Selective Search** to generate region proposals.

---

## 7. Faster R-CNN (2015)

Introduced by Shaoqing Ren et al. (2015), **Faster R-CNN** eliminated Selective Search completely by introducing a learned neural **Region Proposal Network (RPN)**:
1. Image passes through CNN backbone $\to$ feature map.
2. **RPN** scans the shared feature map on GPU to propose candidate boxes automatically.
3. **RoI Pooling** extracts fixed-size features for each proposal.
4. Classifier + Bounding Box regressor produce final labels and refined boxes.

### R-CNN Family Comparison

| Feature | **R-CNN (2014)** | **Fast R-CNN (2015)** | **Faster R-CNN (2015)** |
| :--- | :--- | :--- | :--- |
| **CNN Feature Extraction** | Repeated ($\sim 2,000\times$/img) | **Shared ($1\times$/img)** | **Shared ($1\times$/img)** |
| **Region Proposal Method** | Selective Search (CPU) | Selective Search (CPU) | **RPN (Learned on GPU)** |
| **RoI Pooling** | No | **Yes** | **Yes** |
| **Speed** | Very Slow | Much Faster | **Near Real-Time / End-to-End** |
| **Key Breakthrough** | CNN features for region proposals | Shared feature map + RoI Pooling | Learned Region Proposal Network (RPN) |

---

# PART B: YOLO — You Only Look Once (Single-Stage Detector)

## 8. What Is YOLO? (2016)

Introduced by Joseph Redmon et al. (2016), **YOLO (You Only Look Once)** frames object detection as a **single regression problem** evaluated in **one forward pass**—detecting all objects and boxes simultaneously without a separate proposal stage!

### How Original YOLOv1 Works
1. Divides the input image into an **$S \times S$ grid** (e.g., $7 \times 7$).
2. The grid cell containing an object's **center** is responsible for detecting that object.
3. Each cell predicts bounding box coordinates $B = (x, y, w, h)$, confidence score, and class probabilities:

$$
\text{Confidence} = P(\text{Object}) \times \text{IoU}
$$

*(Note: Later YOLO versions—YOLOv3 through YOLOv10+—refined anchor boxes, multi-scale FPN heads, and anchor-free prediction heads).*

---

## 9. Non-Maximum Suppression (NMS)

Detectors frequently output multiple overlapping boxes around the *same* object. **NMS** cleans duplicates:
1. Sort all candidate boxes by descending **confidence score**.
2. Pick the **highest-confidence box** and keep it.
3. Compare it against all remaining same-class boxes; **delete any box whose $\text{IoU}$ exceeds a chosen threshold** (e.g., $0.5$).
4. Repeat with the next highest remaining box.

---

## 10. YOLO vs. Faster R-CNN Comparison

| Feature | **YOLO (Single-Stage)** | **Faster R-CNN (Two-Stage)** |
| :--- | :--- | :--- |
| **Detection Pipeline** | Single forward pass (direct grid regression) | Two stages (RPN proposals $\to$ RoI classify/refine) |
| **Speed** | **Much faster (Real-Time FPS)** | Slower |
| **Small / Crowded Objects** | Historically weaker (improved in modern versions) | **Strong localization & small-object accuracy** |
| **Best Use Cases** | Autonomous driving, live video, robotics | Precision medical/aerial detection |

### Real-World Applications
- **Autonomous Vehicles:** Real-time pedestrian, car, and traffic sign detection.
- **Surveillance & Security:** Tracking people and suspicious objects in live CCTV feeds.
- **Retail:** Automated shelf-stock and checkout item recognition.
- **Medical Imaging:** Localizing lesions or nodules in X-rays/CTs.

---

## 11. Exam-Ready Quick Revision

| Term | Crisp Meaning |
| :--- | :--- |
| **Object Detection** | Classifying multiple objects + predicting bounding boxes |
| **Bounding Box** | $B = (x, y, w, h)$ enclosing a detected object |
| **IoU** | $\frac{\text{Area of Overlap}}{\text{Area of Union}}$ |
| **R-CNN** | Selective Search + $2,000$ separate CNN passes + SVM |
| **Fast R-CNN** | Shared single CNN pass + **RoI Pooling** + Selective Search |
| **Faster R-CNN** | Shared CNN + **Region Proposal Network (RPN)** + RoI Pooling |
| **YOLO** | Single-stage real-time grid detector (`You Only Look Once`) |
| **NMS** | Removes redundant overlapping bounding boxes via IoU filtering |

### Must-Remember Formulas

$$
B = (x, y, w, h), \qquad \text{IoU} = \frac{\text{Area of Overlap}}{\text{Area of Union}}, \qquad \text{Confidence} = P(\text{Object}) \times \text{IoU}
$$

---

## 12. Practice Questions (With Answers)

### Conceptual Questions
1. **What is the primary purpose of a bounding box?**  
   *Answer:* To **indicate the spatial location and size** of a detected object inside an image.
2. **Which R-CNN version introduced the Region Proposal Network (RPN)?**  
   *Answer:* **Faster R-CNN**.
3. **What does YOLO stand for?**  
   *Answer:* **You Only Look Once**.

### Practical Question
**Suppose an object detector predicts two overlapping bounding boxes for the same car with confidence scores of $0.95$ and $0.70$. Which box will NMS keep first, and why?**  
*Answer:* NMS will keep the **$0.95$ confidence box** first. Non-Maximum Suppression sorts boxes in **descending order of confidence score**, selects the highest-confidence prediction, and suppresses overlapping same-class boxes (like the $0.70$ box) whose IoU with it exceeds the threshold.
