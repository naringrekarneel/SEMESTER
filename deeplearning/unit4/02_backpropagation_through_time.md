# Topic 02: Backpropagation Through Time (BPTT)

> **Topic 2 of 11** $\cdot$ **High Exam Importance**

---

## 2.1 ELI5 — What Is BPTT?

Imagine an RNN reading the sentence: *"I love deep learning."* word by word: `I` $\to$ `love` $\to$ `deep` $\to$ `learning`.

Suppose the RNN predicts the wrong sentiment at the end. How does it learn from its mistake?
1. Measure how wrong the prediction was (**loss**).
2. Trace backward to see which weights at which timesteps contributed to that error (**gradients**).
3. Adjust those weights so future predictions improve (**gradient descent**).

Because an RNN unfolds across time, this training algorithm is called **Backpropagation Through Time (BPTT)**.

> **Simple Summary:**  
> **BPTT** is the training algorithm for RNNs that unfolds the recurrent network across time steps and propagates error gradients **backward from future steps to earlier steps** to update shared weights.

---

## 2.2 Why Do We Need BPTT?

In a standard feedforward network, information flows forward through layers and errors propagate backward through layers. An RNN introduces an extra dimension: **time**. Because each output $\hat{y}_t$ depends on all earlier hidden states $(h_1, \dots, h_t)$, the network must account for how earlier timesteps contributed to the final error—solved by unrolling across time and applying backpropagation.

---

## 2.3 Architecture & Flow of BPTT

| Direction | Flow | Purpose |
| :--- | :--- | :--- |
| **Forward Propagation** | Left $\to$ Right ($t = 1 \to T$) | Computes hidden states $h_t$ and predictions $\hat{y}_t$ |
| **Backward Propagation** | Right $\to$ Left ($t = T \to 1$) | Computes error gradients $\nabla h_t$ and accumulates parameter gradients |

```
Forward:   h1  --->  h2  --->  h3  --->  Loss (L)
Backward:  ∇h1 <---  ∇h2 <---  ∇h3 <───  ∂L/∂h3
```

---

## 2.4 Step-by-Step Working of BPTT

### Step 1: Unfold the RNN Across Time
Represent the single recurrent cell as $T$ connected copies across the input sequence:

$$
x_1 \longrightarrow x_2 \longrightarrow x_3 \longrightarrow \dots \longrightarrow x_T
$$

### Step 2: Forward Propagation
Compute hidden states and predictions step by step:

$$
h_t = f\!\left(W_{xh} x_t + W_{hh} h_{t-1} + b_h\right)
$$

### Step 3: Calculate Sequence Loss
Compare predictions $\hat{y}$ with true labels $y$ (e.g., Mean Squared Error or Cross-Entropy):

$$
L = \frac{1}{2}(y - \hat{y})^2
$$

### Step 4: Backward Propagation Through Time
Propagate error gradients backward from step $T$ down to step $1$, accumulating how much each shared weight $(W_{xh}, W_{hh}, W_{hy})$ contributed to the total loss across every timestep.

### Step 5: Update Shared Weights
Apply gradient descent using learning rate $\eta$:

$$
W_{\text{new}} = W_{\text{old}} - \eta \frac{\partial L}{\partial W}
$$

Where $\eta$ is the learning rate and $\frac{\partial L}{\partial W}$ is the total accumulated gradient of loss with respect to weight $W$.

---

## 2.5 Mathematical Formulation (Crucial for Exams!)

Consider the hidden state update:

$$
h_t = f(a_t), \qquad a_t = W_{xh} x_t + W_{hh} h_{t-1} + b_h
$$

Because the **same recurrent weight matrix $W_{hh}$** is shared across all $T$ timesteps, total sequence loss is the sum of per-step losses:

$$
L = \sum_{t=1}^{T} L_t
$$

The total gradient with respect to $W_{hh}$ **sums contributions from all timesteps**:

$$
\frac{\partial L}{\partial W_{hh}} = \sum_{t=1}^{T} \frac{\partial L_t}{\partial W_{hh}}
$$

### Gradient Flow Chain Rule Across Time
For any single step transition $h_{t-1} \to h_t$:

$$
\frac{\partial h_t}{\partial h_{t-1}} = \text{diag}\!\big(f'(a_t)\big)\, W_{hh}
$$

Propagating error back from timestep $t$ to an earlier timestep $k$ requires **repeated multiplication of these Jacobian terms**:

$$
\frac{\partial h_t}{\partial h_k} = \prod_{j=k+1}^{t} \left(\frac{\partial h_j}{\partial h_{j-1}}\right)
$$

> **Critical Connection to Topic 03:**  
> This repeated product $\prod_{j=k+1}^{t} \frac{\partial h_j}{\partial h_{j-1}}$ directly causes **Vanishing and Exploding Gradients** when sequences become long!

---

## 2.6 Advantages and Disadvantages of BPTT

| Advantages | Disadvantages |
| :--- | :--- |
| Enables end-to-end training of RNNs | High GPU memory cost ($O(T)$ activations stored) |
| Learns temporal sequential dependencies | Slow & expensive on very long sequences |
| Exact gradient calculation via chain rule | Prone to **vanishing & exploding gradients** |
| Cleanly updates shared recurrent weights | Sequential nature limits parallel training |

---

## 2.7 Traditional Backpropagation vs. BPTT

| Feature | **Traditional Backpropagation** | **BPTT** |
| :--- | :--- | :--- |
| **Network Type** | Feedforward MLPs / CNNs | Recurrent Neural Networks (RNNs) |
| **Error Direction** | Back through static **layers** | Back through **time steps** (and layers) |
| **Weight Sharing Across Steps** | None across layers | **Same weights shared across every timestep** |
| **Cost on Long Inputs** | Fixed compute | Memory & latency scale with sequence length $T$ |

---

## 2.8 Exam-Ready Quick Revision Sheet

- **BPTT** = Backpropagation Through Time, the core training algorithm for RNNs.
- Unfolds the RNN across $T$ timesteps and applies the **chain rule** backward.
- **Forward pass:** computes $h_t$ and $\hat{y}_t$ left-to-right.
- **Backward pass:** computes $\frac{\partial L}{\partial W}$ right-to-left, **summing gradients across all timesteps** for shared weights.
- **Key Bottleneck:** High memory + repeated Jacobian multiplication causes **vanishing/exploding gradients**.

> **One-Line Interview Answer:**  
> *Backpropagation Through Time (BPTT) trains RNNs by unfolding the recurrent graph across timesteps and applying the multivariable chain rule backward to accumulate gradients and update the shared weights.*

---

## 2.9 Practice Questions (With Answers)

### Conceptual Questions
1. **What is the primary purpose of BPTT?**  
   *Answer:* To **train RNNs by propagating errors backward through time steps** and updating shared weights.
2. **Which mathematical principle is used in BPTT?**  
   *Answer:* The **Chain Rule** of differentiation.
3. **In BPTT, how do gradients generally propagate?**  
   *Answer:* **Backward through previous time steps** ($t = T \to 1$).

### Practical Question
**An RNN uses the following gradient descent values:**  
- Old weight $W_{\text{old}} = 0.8$
- Learning rate $\eta = 0.1$
- Gradient $\frac{\partial L}{\partial W} = 0.5$

**Calculate the updated weight using $W_{\text{new}} = W_{\text{old}} - \eta \frac{\partial L}{\partial W}$:**

$$
W_{\text{new}} = 0.8 - (0.1)(0.5) = 0.8 - 0.05 = \boxed{0.75}
$$
