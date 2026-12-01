# Topic 04: LSTMs and GRUs (Gated Recurrent Architectures)

---

## 1. Simple Explanation

### ELI5 Intuition
A Vanilla RNN has only **one tiny scratchpad** where every new word overwrites everything you wrote before.
- **LSTM (Long Short-Term Memory):** Gives the network **two notebooks** and **three smart gatekeepers**:
  1. **Long-Term Conveyor Belt (Cell State $c_t$):** A clean express lane running uninterrupted across time.
  2. **Forget Gate ($f_t$):** Decides *"What old info should I erase?"* (e.g., when a new sentence starts with a new subject).
  3. **Input Gate ($i_t$):** Decides *"What new info from this word is important enough to write down?"*
  4. **Output Gate ($o_t$):** Decides *"What part of my long-term notes should I put on my short-term working desk ($h_t$) right now?"*
- **GRU (Gated Recurrent Unit):** A streamlined, lightweight cousin of LSTM that merges the two notebooks into one ($h_t$) and uses just **two gates** (**Update** + **Reset**), training faster with ~25% fewer parameters!

### Technical Explanation
Introduced by Hochreiter & Schmidhuber (1997), **LSTMs** solve the **vanishing gradient problem** of Vanilla RNNs by decoupling internal memory into an **additive Cell State ($c_t$)** modulated by learned multiplicative gates ($\sigma \in (0, 1)$). **GRUs** (Cho et al., 2014) simplify this gating mechanism while preserving constant-error-carousel gradient paths.

---

## 2. Real-World Intuition & Examples

- **Subject-Verb Agreement Across Clauses (Forget + Input Gates):**  
  *"**She** bought three red apples at the store, and **he** ___"*  
  - When reading *"She"*, the **Input Gate** opens to store `gender = female` in $c_t$.
  - While reading *"bought three red apples at the store"*, the **Forget Gate** stays near **`1.0`** (keep memory!) and **Input Gate** stays near `0` (don't overwrite gender!).
  - When reading *"he"*, the **Forget Gate** drops near **`0.0`** (erase female!) and the **Input Gate** writes `gender = male`!
- **When to Pick GRU vs LSTM:** On smaller datasets or mobile/edge voice wake-word detectors, **GRU** achieves similar accuracy with $25\%$ fewer parameters and faster epoch times. On very complex, huge-scale sequence modeling (before Transformers), **LSTM** often had slightly higher expressive capacity.

---

## 3. Exact Mathematical Equations & Comparisons

### A. LSTM Equations (4 Learned Transformations!)
Given input $x_t \in \mathbb{R}^d$ and previous hidden state $h_{t-1} \in \mathbb{R}^h$:

1. **Forget Gate** (What to erase from $c_{t-1}$):
   $$f_t = \sigma(W_f [h_{t-1}, x_t] + b_f) \in (0, 1)^h$$
2. **Input Gate** (Which cell dimensions to update):
   $$i_t = \sigma(W_i [h_{t-1}, x_t] + b_i) \in (0, 1)^h$$
3. **Candidate Cell Memory** (New candidate content to add):
   $$\tilde{c}_t = \tanh(W_c [h_{t-1}, x_t] + b_c) \in (-1, 1)^h$$
4. **Cell State Update (The Additive Conveyor Belt!):**
   $$c_t = f_t \odot c_{t-1} + i_t \odot \tilde{c}_t$$
5. **Output Gate & Hidden State:**
   $$o_t = \sigma(W_o [h_{t-1}, x_t] + b_o) \in (0, 1)^h$$
   $$h_t = o_t \odot \tanh(c_t)$$

> **Must-Remember Point — Why LSTM Fixes Vanishing Gradients:**  
> Differentiate the cell state update wrt $c_{t-1}$:
> $$\frac{\partial c_t}{\partial c_{t-1}} = f_t + (\text{small cross terms})$$
> Because $c_t$ uses **element-wise addition** instead of squashing $W_{hh} h_{t-1}$ inside $\tanh$ at every step, when the forget gate $f_t \approx 1$, gradients flow backward across hundreds of timesteps almost untouched (**Constant Error Carousel**)!

---

### B. GRU Equations (3 Learned Transformations!)
GRU eliminates the separate cell state $c_t$ and merges **Forget + Input** into a single **Update Gate $z_t$**:

1. **Update Gate** (Acts like *both* $f_t$ and $i_t$: how much old state vs new candidate to keep):
   $$z_t = \sigma(W_z [h_{t-1}, x_t] + b_z)$$
2. **Reset Gate** (How much of $h_{t-1}$ to ignore when proposing new candidate state):
   $$r_t = \sigma(W_r [h_{t-1}, x_t] + b_r)$$
3. **Candidate Hidden State:**
   $$\tilde{h}_t = \tanh\!\big(W_h [r_t \odot h_{t-1},\; x_t] + b_h\big)$$
4. **Final Hidden State Update:**
   $$h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$$
   *(Notice $(1 - z_t)$ acts like Forget Gate $f_t$, and $z_t$ acts like Input Gate $i_t$—forcing Forget + Input to sum to $1$!)*

---

### C. Vanilla RNN vs. GRU vs. LSTM Comparison

| Feature | **Vanilla RNN** | **GRU** | **LSTM** |
| :--- | :---: | :---: | :---: |
| **States Carried** | $1$ ($h_t$) | $1$ ($h_t$) | **$2$** ($h_t$ and $c_t$) |
| **Number of Gates** | $0$ | **$2$** (Update $z_t$, Reset $r_t$) | **$3$** (Forget $f_t$, Input $i_t$, Output $o_t$) |
| **Parameter Multiplier vs RNN** | $1\times$ | **$3\times$** | **$4\times$** |
| **Handles Long Dependencies?** | Poorly ($\sim 10$ steps) | Well ($\sim 100+$ steps) | Well ($\sim 100+$ steps) |
| **Training Speed & Data Need** | Fastest (weak memory) | Faster, less prone to overfit small data | Slightly slower, highest flexibility on large data |

---

## 4. Step-by-Step Worked Examples

### Example 1: Parameter Count Comparison (Interview Classic!)
Suppose input dimension $d = 100$ and hidden state size $h = 256$ (single layer, PyTorch/standard convention with single bias vector per gate):
- **Vanilla RNN ($1$ matrix block):**
  $$(d + h + 1) \times h = (100 + 256 + 1) \times 256 = 357 \times 256 = \mathbf{91,392}$$
- **GRU ($3$ matrix blocks: $z, r, \tilde{h}$):**
  $$3 \times (100 + 256 + 1) \times 256 = 3 \times 91,392 = \mathbf{274,176}$$
- **LSTM ($4$ matrix blocks: $f, i, \tilde{c}, o$):**
  $$4 \times (100 + 256 + 1) \times 256 = 4 \times 91,392 = \mathbf{365,568}$$
  *(Note: PyTorch `nn.LSTM` uses separate `bias_ih` and `bias_hh`, adding $4h$ extra bias parameters $= 366,592$).*

### Example 2: PyTorch LSTM & GRU Shapes
```python
import torch
import torch.nn as nn

x = torch.randn(4, 20, 100)  # (Batch=4, Seq_Len=20, Dim=100)

lstm = nn.LSTM(input_size=100, hidden_size=256, batch_first=True)
gru  = nn.GRU(input_size=100, hidden_size=256, batch_first=True)

lstm_out, (h_n, c_n) = lstm(x)  # LSTM returns a 2-tuple (h_n, c_n)!
gru_out, h_gru       = gru(x)   # GRU returns a single hidden tensor h_gru

print("LSTM output:", lstm_out.shape, "h_n:", h_n.shape, "c_n:", c_n.shape)
# torch.Size([4, 20, 256]) | torch.Size([1, 4, 256]) | torch.Size([1, 4, 256])
```

---

## 5. Quick Revision Bullets

* **LSTM Secret Weapon:** The **additive cell state ($c_t = f_t \odot c_{t-1} + i_t \odot \tilde{c}_t$)** enables unimpeded gradient flow when $f_t \approx 1$, defeating vanishing gradients.
* **3 LSTM Gates:** **Forget** (erase $c_{t-1}$), **Input** (write new $\tilde{c}_t$), **Output** (expose $c_t$ to $h_t$); **4 weight sets** total $\implies 4\times$ Vanilla RNN parameters.
* **2 GRU Gates:** **Update ($z_t$)** couples forgetting and updating via $(1-z_t)$ and $z_t$; **Reset ($r_t$)** gates past state before computing $\tilde{h}_t$; **3 weight sets** $\implies 3\times$ Vanilla RNN parameters.
* **Initialization Trick:** Initialize LSTM Forget Gate bias **$b_f = 1.0$** at start of training so the network remembers early information by default!
* **Important Limitation Remaining:** Even LSTMs/GRUs are **inherently sequential** ($h_t$ waits for $h_{t-1}$) $\implies$ cannot parallelize across timesteps during training, which motivates **Transformers** (Topic 07).
