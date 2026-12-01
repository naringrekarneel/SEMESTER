# Topic 12: Image Segmentation — Introduction to U-Net

> **Topic 12 of 14** $\cdot$ **High Exam & Medical Vision Importance**

---

## 1. ELI5 — What Is Image Segmentation?

Compare the three levels of computer vision granularity on an X-ray containing a tumor:
- **Image Classification:** *"There is a tumor in this X-ray."* (Whole-image label)
- **Object Detection:** *"Here is a rectangular bounding box around the tumor."*
- **Image Segmentation:** *"Here are the exact individual pixels belonging to the tumor!"*

In simple terms, imagine coloring a photo of a dog on grass under a sky: every dog pixel blue, every grass pixel green, every sky pixel yellow. **Image Segmentation** divides an image into meaningful regions by assigning a **class label to every individual pixel**.

---

## 2. Types of Image Segmentation

| Feature | **Semantic Segmentation** | **Instance Segmentation** | **Panoptic Segmentation** |
| :--- | :---: | :---: | :---: |
| **Pixel-level classification?** | Yes | Yes | Yes |
| **Distinguishes separate objects of the same class?** | **No** (`Car 1` & `Car 2` = same `Car` mask) | **Yes** (`Car 1`, `Car 2`, `Car 3` = separate masks) | **Yes** |
| **Labels background "stuff" (`road`, `sky`)?** | Yes | Not primary focus | **Yes** |
| **Main Purpose** | Categorize every pixel by class | Isolate individual countable object masks | Complete unified scene understanding |

> **Memory Trick:**  
> **Semantic** = *What category?*  
> **Instance** = *Which individual object?*  
> **Panoptic** = *Both combined!*

---

# PART A: U-Net Architecture (2015)

## 3. What Is U-Net?

**U-Net** is a symmetric **Encoder-Decoder** Convolutional Neural Network introduced by **Olaf Ronneberger, Philipp Fischer, and Thomas Brox (2015)**, originally designed for **biomedical image segmentation**. It is named **U-Net** because its architecture diagram forms the letter **U**:

```
Input Image ──> [ Encoder Level 1 ] ─────────── Skip Concat ───────────> [ Decoder Level 1 ] ──> 1x1 Conv ──> Mask
                       │ Pool                                                  ▲ Up-Conv
                       ▼                                                       │
                [ Encoder Level 2 ] ─────── Skip Concat ───────> [ Decoder Level 2 ]
                       │ Pool                                          ▲ Up-Conv
                       ▼                                               │
                [ Encoder Level 3 ] ─── Skip Concat ───> [ Decoder Level 3 ]
                       │ Pool                                  ▲ Up-Conv
                       └──────────> [ Bottleneck ] ────────────┘
```

---

## 4. Encoder and Decoder Paths

### A. Encoder — Contracting Path (Left Side of the U)
- **ELI5:** Like stepping farther back from a photo—you lose tiny pixel details, but clearly recognize *what* the overall object is.
- **Operations:** Repeated **`Conv -> ReLU -> Conv -> ReLU -> 2x2 Max Pooling (Stride 2)`**.
- **Effect:** Spatial dimensions ($H \times W$) halve at each stage while feature channels double:

| Stage | Feature Map Spatial Size |
| :--- | :---: |
| Input | $256 \times 256$ |
| Encoder 1 | $128 \times 128$ |
| Encoder 2 | $64 \times 64$ |
| Encoder 3 | $32 \times 32$ |
| Encoder 4 (Bottleneck) | $16 \times 16$ |

**Main Purpose:** Extract high-level **contextual & semantic features** (*"What is in the image?"*).

---

### B. Decoder — Expanding Path (Right Side of the U)
- **ELI5:** Zooming back into the image to reconstruct exact boundaries and pinpoint *where* every pixel belongs.
- **Operations:** Repeated **`2x2 Up-Conv (Transposed Conv / Upsampling) -> Concatenate Encoder Skip -> Conv -> ReLU -> Conv -> ReLU`**.
- **Effect:** Spatial dimensions gradually double back up to full input resolution ($32 \to 64 \to 128 \to 256$).

**Main Purpose:** Recover spatial localization and construct the pixel-wise segmentation mask (*"Where are the boundaries?"*).

---

## 5. Skip Connections — The Signature Innovation of U-Net

During Encoder pooling, fine-grained spatial edge coordinates (such as exact tumor or blood vessel boundaries) are lost. **Skip connections** build direct bridges across the **U**, copying crisp early Encoder feature maps straight into matching Decoder stages!

The Decoder combines:
1. **High-level semantic context** from the deep bottleneck ("this is a tumor"), AND
2. **Fine-grained spatial resolution** from early encoder layers ("its exact edge is here").

### Channel Concatenation Worked Example
Suppose at a matching resolution stage:
- Upsampled Decoder feature map $= 64 \times 64 \times 128$
- Encoder Skip feature map $= 64 \times 64 \times 128$

Concatenating along the channel dimension yields:

$$
64 \times 64 \times (128 + 128) = 64 \times 64 \times 256
$$

> **Critical Exam Distinction (U-Net vs. ResNet):**  
> - **U-Net skip connections** use **channel-wise concatenation** to preserve spatial edges.  
> - **ResNet skip connections** use **element-wise addition** ($F(x) + x$) to preserve gradient flow.

---

## 6. Final Output Layer & Probability Mapping

1. **Binary Segmentation (e.g., Tumor vs. Background):**
   - Applies a **$1 \times 1$ convolution** producing $1$ output channel per pixel ($H \times W \times 1$).
   - Applies **Sigmoid activation** at each pixel to output foreground probability in $(0, 1)$:

$$
\sigma(z) = \frac{1}{1 + e^{-z}}
$$

   - Example: Pixel probability $0.95 \to$ foreground (`1`); $0.10 \to$ background (`0`) using threshold $0.5$.

2. **Multi-Class Segmentation ($K$ Classes):**
   - Final $1 \times 1$ convolution produces $K$ channels ($H \times W \times K$), followed by pixel-wise **Softmax**.

---

## 7. Real-World Applications, Advantages & Limitations

### Applications
- **Medical Imaging:** Tumor, organ, and lesion segmentation in CT/MRI/X-ray scans.
- **Satellite & Remote Sensing:** Mapping roads, buildings, and deforestation from aerial imagery.
- **Cell Biology:** Counting and isolating microscopy cell boundaries.
- **Autonomous Driving:** Pixel-level road, lane, sidewalk, and obstacle parsing.

### Advantages & Limitations

| Advantages | Limitations |
| :--- | :--- |
| Produces crisp, accurate pixel-level masks | Requires expensive pixel-level manual ground-truth masks |
| Skip connections retain fine boundary precision | High GPU memory consumption on large high-resolution images |
| Works remarkably well even on **small medical datasets** | Output quality depends heavily on annotation consistency |
| Clean, symmetric, adaptable encoder-decoder design | Standard U-Net may need multi-scale enhancements for extreme scale variance |

---

## 8. Exam-Ready Quick Revision

| Concept | Key Exam Fact |
| :--- | :--- |
| **Image Segmentation** | Assigns a class label to **every individual pixel** |
| **Semantic vs Instance** | Semantic labels class per pixel; Instance separates individual objects of same class |
| **Panoptic Segmentation** | Combines both semantic background + instance foreground masks |
| **U-Net Authors / Year** | Ronneberger, Fischer, and Brox (**2015**) — biomedical segmentation |
| **Encoder (Contracting)** | `Conv + MaxPool` $\to$ shrinks $H, W$, expands channels, captures context |
| **Decoder (Expanding)** | `Up-Conv + Skip Concat + Conv` $\to$ restores $H, W$ for localization |
| **U-Net Skip Connections** | **Concatenates** encoder maps directly with decoder maps |
| **Final Layer** | **$1 \times 1$ Conv + Sigmoid** (binary) or **Softmax** (multi-class) |

---

## 9. Practice Questions (With Answers)

### Conceptual Questions
1. **What is the main purpose of image segmentation?**  
   *Answer:* To **assign a class label to every individual pixel** in an image.
2. **What is the main function of the U-Net encoder?**  
   *Answer:* To extract **high-level contextual/semantic features** while reducing spatial dimensions.
3. **Why does U-Net use skip connections?**  
   *Answer:* To **transfer fine-grained spatial details** from early encoder layers directly to the decoder to reconstruct sharp object boundaries.

### Practical Question
**Why does U-Net concatenate encoder feature maps with decoder feature maps instead of relying only on the decoder's upsampled features?**  
*Answer:* Repeated downsampling (Max Pooling) in the encoder discards fine spatial coordinates and boundary sharpness. If the decoder relied solely on upsampling low-resolution bottleneck features, the resulting segmentation masks would have **blurry, imprecise edges**. Concatenating high-resolution encoder maps gives the decoder access to **both deep semantic context and sharp spatial edge details** simultaneously.
