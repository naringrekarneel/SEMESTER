# Topic 05: Classic CNN Architectures — LeNet-5 and AlexNet

> **Topic 5 of 14** $\cdot$ **Very Important for Exams**

---

## 1. Introduction to Classic CNN Architectures

Before modern deep learning frameworks existed, researchers experimented with combining convolution, pooling, and fully connected layers to solve real vision problems. Two landmark breakthroughs launched the field:
- **LeNet-5 (1998):** One of the earliest successful end-to-end CNNs, developed by **Yann LeCun** and colleagues for handwritten digit recognition.
- **AlexNet (2012):** A deep GPU-trained CNN developed by **Alex Krizhevsky, Ilya Sutskever, and Geoffrey Hinton** that won the 2012 ImageNet competition (ILSVRC) and sparked the modern deep learning revolution.

---

# PART A: LeNet-5 Architecture (1998)

## 2. What Is LeNet-5? (ELI5 Intuition)

Imagine building an AI system to read handwritten digits on postal zip codes or bank checks (`0` $\to$ `0`, `5` $\to$ `5`, `9` $\to$ `9`).

> **Exam Definition:**  
> **LeNet-5** is an early convolutional neural network architecture introduced by Yann LeCun et al. in 1998 specifically for grayscale handwritten digit recognition (MNIST).

---

## 3. LeNet-5 Architecture Breakdown

LeNet-5 accepts a **$32 \times 32 \times 1$ grayscale input image** and contains **7 trainable layers** (excluding the input layer):

```
Input (32x32x1)
   │
   ▼
[ C1: Conv (6 filters, 5x5) ]          ---> 28x28x6
   │
   ▼
[ S2: Subsampling (2x2, Stride 2) ]    ---> 14x14x6
   │
   ▼
[ C3: Conv (16 filters, 5x5) ]         ---> 10x10x16
   │
   ▼
[ S4: Subsampling (2x2, Stride 2) ]    ---> 5x5x16
   │
   ▼
[ C5: Conv (120 filters, 5x5) ]        ---> 1x1x120 (120 units)
   │
   ▼
[ F6: Fully Connected ]                ---> 84 units
   │
   ▼
[ Output Layer ]                       ---> 10 classes (Digits 0–9)
```

### Layer-by-Layer Summary Table

| Layer | Operation | Output Dimensions |
| :--- | :--- | :---: |
| **Input** | Grayscale image | $32 \times 32 \times 1$ |
| **C1** | Convolution ($6$ filters, $5 \times 5$, $S=1, P=0$) | $28 \times 28 \times 6$ |
| **S2** | Subsampling / Avg Pooling ($2 \times 2$, $S=2$) | $14 \times 14 \times 6$ |
| **C3** | Convolution ($16$ filters, $5 \times 5$, $S=1, P=0$) | $10 \times 10 \times 16$ |
| **S4** | Subsampling / Avg Pooling ($2 \times 2$, $S=2$) | $5 \times 5 \times 16$ |
| **C5** | Convolution ($120$ filters, $5 \times 5$) | $1 \times 1 \times 120$ |
| **F6** | Fully Connected | $84$ |
| **Output** | Euclidean RBF / Softmax ($10$ digit classes) | $10$ |

> **Technical Note:** Original LeNet-5 used **$\tanh$/sigmoid activations**, trainable **subsampling** layers (average + learnable scale and bias), and a Euclidean **RBF output layer**. Modern implementations commonly replace them with ReLU, standard Average Pooling, and Softmax.

---

## 4. Key Features, Advantages & Limitations of LeNet-5

### Important Features
- Introduced the classic **`Conv -> Pool -> Conv -> Pool -> FC`** CNN design template.
- Built specifically for small **$32 \times 32$ grayscale** digit classification ($\sim 60\text{K}$ parameters).

| Advantages | Limitations |
| :--- | :--- |
| Simple and lightweight architecture | Insufficient capacity for complex RGB natural images |
| Highly efficient for small digit recognition tasks | Not designed for large-scale datasets like ImageNet |
| Pioneered practical backpropagation in CNNs | Too shallow compared with modern deep CNNs |

---

# PART B: AlexNet Architecture (2012)

## 5. What Is AlexNet? (ELI5 Intuition)

If LeNet-5 is a nimble scooter built for quiet neighborhood streets (grayscale digits), **AlexNet** is a twin-engine supercar engineered for complex highways—capable of distinguishing **1,000 high-resolution RGB object categories** (dogs, cars, mushrooms, airplanes) across **1.2 million ImageNet photos**.

> **Exam Definition:**  
> **AlexNet** is a deep 8-layer CNN introduced in 2012 (Krizhevsky, Sutskever, Hinton) that won the ILSVRC 2012 ImageNet challenge by combining deeper convolutional stacks, **ReLU activations**, **Dropout**, **Data Augmentation**, **Overlapping Max Pooling**, and **multi-GPU training**.

---

## 6. AlexNet Architecture Breakdown

AlexNet has **8 learnable layers**: **$5$ Convolutional layers** + **$3$ Fully Connected layers** ($\approx 60\text{M}$ parameters total):

```
Input (227x227x3)
   │
   ▼
[ Conv1: 96 filters, 11x11, S=4 ] ---> 55x55x96 ---> [ MaxPool 3x3, S=2 ] ---> 27x27x96
   │
   ▼
[ Conv2: 256 filters, 5x5, P=2 ]  ---> 27x27x256 --> [ MaxPool 3x3, S=2 ] ---> 13x13x256
   │
   ▼
[ Conv3: 384 filters, 3x3, P=1 ]  ---> 13x13x384
   │
   ▼
[ Conv4: 384 filters, 3x3, P=1 ]  ---> 13x13x384
   │
   ▼
[ Conv5: 256 filters, 3x3, P=1 ]  ---> 13x13x256 --> [ MaxPool 3x3, S=2 ] ---> 6x6x256
   │
   ▼
[ Flatten ] ---> 9,216 ---> [ FC6 (4096) ] ---> [ FC7 (4096) ] ---> [ FC8 (1000) + Softmax ]
```

> **Dimension Note:** The original paper writes $224 \times 224$ in text, but mathematically $227 \times 227$ yields exact $55 \times 55$ after `11x11, stride=4`: $\lfloor (227 - 11)/4 \rfloor + 1 = 55$.

### Major Components & Innovations in AlexNet

1. **ReLU Activation:** Replaced slow saturating $\tanh$/sigmoid with:

$$
f(x) = \max(0, x)
$$

   - Accelerated training convergence dramatically (~6$\times$ faster than $\tanh$) by avoiding vanishing gradients on positive activations.

2. **Dropout ($p = 0.5$):** Randomly zeroes out $50\%$ of neurons in `FC6` and `FC7` during each training pass.
   - Prevents co-adaptation of neurons and sharply reduces overfitting.

3. **Data Augmentation:** Applied random crops/translations, horizontal reflections, and PCA RGB color jittering on the fly to expand training diversity.

4. **Overlapping Max Pooling:** Used $3 \times 3$ pooling with $\text{Stride} = 2$ ($F > S$), reducing error slightly better than non-overlapping $2 \times 2, S=2$.

5. **Multi-GPU Training:** Split channels across two NVIDIA GTX 580 GPUs (3GB VRAM each), proving GPU compute is essential for deep vision models.

6. **Local Response Normalization (LRN):** Normalized neuron activity across adjacent channels (inspired by biological lateral inhibition; later superseded by Batch Normalization).

---

## 7. LeNet-5 vs. AlexNet Comparison

| Feature | **LeNet-5 (1998)** | **AlexNet (2012)** |
| :--- | :--- | :--- |
| **Developers** | Yann LeCun et al. | Krizhevsky, Sutskever, Hinton |
| **Input Size** | $32 \times 32 \times 1$ (Grayscale) | $227 \times 227 \times 3$ (RGB) |
| **Conv Layers** | $2$ (plus C5 $5\times 5$ conv/dense) | **$5$** |
| **FC Layers** | $2$ (F6 + Output) | **$3$** (`FC6`, `FC7`, `FC8`) |
| **Activation Function** | $\tanh$ / Sigmoid | **ReLU** |
| **Pooling** | Average / Trainable Subsampling | **Overlapping Max Pooling ($3\times 3, S=2$)** |
| **Regularization** | Minimal | **Dropout ($0.5$)** + Data Aug + LRN |
| **Hardware** | CPU | **Dual GPUs** |
| **Primary Dataset / Task** | MNIST Handwritten Digits | **ImageNet (1,000 classes)** |

---

## 8. Major Innovations Summary (Exam Checklist)

| Innovation in AlexNet | Exam Contribution |
| :--- | :--- |
| **ReLU** | Much faster convergence and better gradient flow |
| **Dropout** | Controls overfitting in massive FC layers |
| **Data Augmentation** | Increases effective training diversity without extra labels |
| **GPU Parallel Training** | Scaled CNNs to 60M+ parameters and 1.2M images |
| **Overlapping Max Pooling** | Downsamples while reducing overfitting |
| **LRN** | Local cross-channel normalization (historical milestone) |

> **Must-Remember Exam Fact:** AlexNet's dominant ILSVRC 2012 victory launched the modern era of Deep Learning in Computer Vision.

---

## 9. Quick Revision Sheet (One-Minute Review)

- **LeNet-5 (1998):** Yann LeCun; $32\times 32$ grayscale; handwritten digits; $2$ Conv + Subsampling + FC; $\tanh$ activation; small & fast.
- **AlexNet (2012):** Krizhevsky/Sutskever/Hinton; won ImageNet 2012; RGB images; **$5$ Conv + $3$ FC**; introduced **ReLU, Dropout, Overlapping MaxPool, Data Augmentation, LRN, and GPU training**.
- **One-Line Difference:** *LeNet-5 proved CNNs work on small grayscale digits; AlexNet scaled CNNs onto GPUs to dominate large-scale RGB ImageNet recognition.*

---

## 10. Practice Questions (With Answers)

### Conceptual Questions
1. **Who developed LeNet-5?**  
   *Answer:* **Yann LeCun** and colleagues (1998).
2. **How many convolutional layers does AlexNet have?**  
   *Answer:* **$5$** convolutional layers (plus $3$ fully connected layers).
3. **Which technique does AlexNet use to reduce overfitting?**  
   *Answer:* **Dropout** (along with Data Augmentation).

### Practical / Application Question (Q4)
**Suppose you are developing a handwritten digit recognition system for digits 0–9. Which historical architecture is most suitable, and why?**  
*Answer:* **LeNet-5** — it was specifically designed for small grayscale ($32 \times 32$) handwritten digit recognition (`0–9`), uses far fewer parameters ($\sim 60\text{K}$ vs AlexNet's $\sim 60\text{M}$), and avoids massive unnecessary computation.
