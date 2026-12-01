# Topic 01: Recurrent Neural Networks (RNNs)

---

## 1. Simple Explanation

### ELI5 Intuition
Imagine reading a mystery novel word by word: *"The butler hid the knife inside the..."*  
A standard neural network (MLP or CNN) reads each word in **total amnesia**—by the time it sees *"the"*, it has already forgotten *"butler"* and *"knife"*.

A **Recurrent Neural Network (RNN)** carries a **scratchpad (hidden state)** in its hand as it reads left-to-right. At every word:
1. It reads the **new word** ($x_t$),
2. Checks **what it already wrote on the scratchpad** from previous words ($h_{t-1}$),
3. Updates the **scratchpad** ($h_t$) with the combined summary before moving to the next word!

### Technical Explanation
Feedforward networks (MLPs) and standard CNNs assume **fixed-size inputs** and **temporal independence**—they cannot naturally handle variable-length sequential data where **order and context** determine meaning (e.g., *"dog bites man"* vs *"man bites dog"*).

An **RNN** introduces a **directed feedback loop** over time steps $t = 1, 2, \dots, T$. By maintaining a continuous latent state vector $h_t$ and **sharing the exact same weight matrices** $(W_{xh}, W_{hh}, W_{hy})$ across every timestep, an RNN processes sequences of arbitrary length while preserving parameter efficiency.

---

## 2. Real-World Intuition & Examples

- **Language Modeling / Autocomplete:** Predicting the next word given prior words (*"I grew up in France, so I speak fluent ___"* $\to$ *"French"*).
- **Stock Price / Sensor Forecasting:** Predicting tomorrow's temperature or power grid load using the last 30 days of continuous time-series readings.
- **Speech Recognition & Music Generation:** Mapping variable-length audio spectrograms to text transcripts or generating sequential musical notes.

---

## 3. Key Formulas, Concepts, and Topologies

### A. Forward Pass Equations (Vanilla / Elman RNN)
At each timestep $t$:

$$h_t = \tanh(W_{hh} h_{t-1} + W_{xh} x_t + b_h)$$

$$\hat{y}_t = \text{softmax}(W_{hy} h_t + b_y) \quad \text{(for classification / language modeling)}$$

Where:
- $x_t \in \mathbb{R}^d$: Input vector at timestep $t$.
- $h_{t-1} \in \mathbb{R}^h$: Previous hidden state ($h_0$ usually initialized to $\mathbf{0}$).
- $W_{xh} \in \mathbb{R}^{h \times d}$: Input-to-hidden weight matrix.
- $W_{hh} \in \mathbb{R}^{h \times h}$: Hidden-to-hidden recurrent weight matrix.
- $W_{hy} \in \mathbb{R}^{k \times h}$: Hidden-to-output weight matrix.
- **Activation Function:** Almost always **$\tanh$** (zero-centered in $[-1, 1]$ to keep state values bounded across repeated steps).

### B. Parameter Sharing Across Time ("Unrolling")
When we **unroll** an RNN across $T$ timesteps, it looks like a $T$-layer deep network—**EXCEPT** every timestep uses the **exact same weights $(W_{xh}, W_{hh}, W_{hy})$**.
- **Trainable Parameters:** Independent of sequence length $T$:
  $$\text{Params} = \underbrace{(d \cdot h + h \cdot h + h)}_{\text{Recurrent Cell}} + \underbrace{(h \cdot k + k)}_{\text{Output Head}}$$

### C. Sequence Architecture Topologies (Must-Know Exam Table!)

| Topology | Input $\to$ Output | How It Works | Real-World Applications |
| :--- | :---: | :--- | :--- |
| **One-to-One** | $1 \to 1$ | Standard Feedforward / CNN (no recurrence). | Image classification. |
| **One-to-Many** | $1 \to T$ | Single input vector initializes $h_0$; generates sequence step-by-step. | **Image Captioning**, Music generation. |
| **Many-to-One** | $T \to 1$ | Reads entire sequence; predicts ONLY from final state $h_T$. | **Sentiment Analysis**, Spam detection, Video activity classification. |
| **Many-to-Many (Synced)** | $T \to T$ | Predicts an output $\hat{y}_t$ at **every** single timestep. | **POS Tagging**, Named Entity Recognition (NER), Frame-level video labeling. |
| **Many-to-Many (Delayed / Seq2Seq)** | $T_x \to T_y$ | Encoder reads full input first, then Decoder generates variable-length output. | **Machine Translation** (English $\to$ Hindi), Chatbots, Summarization. |

### D. Vanilla RNN vs. Bidirectional RNN (Bi-RNN)
- **Standard RNN (Causal):** Only sees past context ($x_1 \dots x_t$). Required for real-time streaming or next-token text generation.
- **Bidirectional RNN:** Runs two independent RNNs—one forward ($\overrightarrow{h}_t$) and one backward ($\overleftarrow{h}_t$)—and concatenates them: $h_t = [\overrightarrow{h}_t ; \overleftarrow{h}_t]$. Crucial when the **entire sequence is available upfront** (e.g., *"He said, 'Teddy ___'"* — knowing whether *"Roosevelt"* or *"bear"* follows clarifies *"Teddy"*!).

---

## 4. Step-by-Step Worked Example

### Example 1: Manual 2-Timestep Forward Pass
Suppose hidden size $h = 2$, input size $d = 2$, initial state $h_0 = [0, 0]^T$, $b_h = [0, 0]^T$:
$$W_{xh} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad W_{hh} = \begin{bmatrix} 0.5 & 0 \\ 0 & 0.5 \end{bmatrix}, \quad x_1 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \quad x_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}$$

1. **Timestep $t = 1$:**
   $$z_1 = W_{hh} h_0 + W_{xh} x_1 = \begin{bmatrix} 0 \\ 0 \end{bmatrix} + \begin{bmatrix} 1 \\ 0 \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$$
   $$h_1 = \tanh\!\begin{bmatrix} 1 \\ 0 \end{bmatrix} = \begin{bmatrix} 0.7616 \\ 0 \end{bmatrix}$$

2. **Timestep $t = 2$:**
   $$z_2 = W_{hh} h_1 + W_{xh} x_2 = \begin{bmatrix} 0.5(0.7616) \\ 0 \end{bmatrix} + \begin{bmatrix} 0 \\ 1 \end{bmatrix} = \begin{bmatrix} 0.3808 \\ 1 \end{bmatrix}$$
   $$h_2 = \tanh\!\begin{bmatrix} 0.3808 \\ 1 \end{bmatrix} \approx \begin{bmatrix} 0.3634 \\ 0.7616 \end{bmatrix}$$
   Notice how $h_2$ retains decayed memory of $x_1$ (`0.3634`) while incorporating $x_2$ (`0.7616`)!

### Example 2: PyTorch RNN Shape Check
```python
import torch
import torch.nn as nn

# Input shape: (Batch=4, Seq_Len=10, Input_Dim=32)
x = torch.randn(4, 10, 32)
rnn = nn.RNN(input_size=32, hidden_size=64, batch_first=True)

outputs, h_final = rnn(x)
print("All hidden states:", outputs.shape)  # torch.Size([4, 10, 64]) -> Many-to-Many
print("Last hidden state:", h_final.shape)  # torch.Size([1, 4, 64])  -> Many-to-One
```

---

## 5. Quick Revision Bullets

* **Core Idea:** RNNs process variable-length sequences sequentially by maintaining a hidden state $h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t + b_h)$.
* **Weight Sharing:** The **exact same $(W_{xh}, W_{hh}, W_{hy})$ matrices** are reused at every timestep $\implies$ parameter count is **independent of sequence length $T$**.
* **Unrolling:** Visualizing an RNN over $T$ steps reveals a deep directed computational graph of depth $T$.
* **Bidirectional RNNs:** Process left-to-right AND right-to-left simultaneously; great for classification/NER, **cannot** be used for autoregressive text generation.
* **Limitation:** Vanilla RNNs struggle to retain information over long sequences ($>10\text{--}20$ steps) due to vanishing gradients (covered in Topics 02–04).
