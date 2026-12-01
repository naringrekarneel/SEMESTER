# Revision Checkpoint I (Topics 01–04)

> **Covers:** `01_recurrent_neural_networks` $\cdot$ `02_bptt_and_truncated_bptt` $\cdot$ `03_vanishing_and_exploding_gradients` $\cdot$ `04_lstm_and_gru`

---

## 1. How These 4 Topics Connect Together

1. **Topic 01 (RNNs)** introduced the recurrent feedback loop $h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t)$ with **shared weights** across time to process arbitrary-length sequences.
2. **Topic 02 (BPTT & TBPTT)** explained *how* RNNs train by unrolling across $T$ steps and summing parameter gradients, and why long sequences require **Truncated BPTT** (`h.detach()`) to cap memory at $O(k_2)$.
3. **Topic 03 (Vanishing & Exploding Gradients)** proved *why* long unrolled BPTT fails: multiplying the Jacobian $\text{diag}(1-h_j^2)W_{hh}$ exponentially blows up ($\sigma > 1 \implies$ fixed by **Gradient Clipping**) or vanishes ($\sigma < 1 \implies$ **short-term amnesia**).
4. **Topic 04 (LSTMs & GRUs)** solved vanishing gradients architecturally by introducing **multiplicative sigmoid gates** and an **additive memory highway ($c_t$)** so error signals flow back cleanly across $100+$ timesteps.

---

## 2. Master Formula & Parameter Quick Reference

| Architecture / Concept | Core Equation / Formula | Key Insight |
| :--- | :--- | :--- |
| **Vanilla RNN** | $h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t + b_h)$ | $1\times$ params; fails $> 10\text{--}20$ steps |
| **Gradient Norm Clipping** | If $\|\mathbf{g}\| > \theta$: $\mathbf{g} \leftarrow \frac{\theta}{\|\mathbf{g}\|}\mathbf{g}$ | Solves **exploding gradients**; preserves direction |
| **LSTM Cell Highway** | $c_t = f_t \odot c_{t-1} + i_t \odot \tilde{c}_t$ | $3$ gates, $2$ states, **$4\times$ params** |
| **GRU State Update** | $h_t = (1-z_t)\odot h_{t-1} + z_t \odot \tilde{h}_t$ | $2$ gates, $1$ state, **$3\times$ params** |

---

## 3. High-Yield Exam Self-Check (With Solutions)

1. **Q: Why does PyTorch require `h = h.detach()` in Truncated BPTT instead of resetting `h = None` at every chunk?**  
   **A:** Resetting `h = None` throws away all learned forward context at chunk boundaries. Calling `h.detach()` preserves the numerical values of the hidden state forward into the next chunk while severing the autograd history backward so BPTT stops at $k_2$ steps.

2. **Q: Explain why gradient clipping fixes exploding gradients cleanly, yet cannot fix vanishing gradients.**  
   **A:** Gradient clipping only shrinks overly huge gradient vectors back down to a safe norm $\theta$. Vanishing gradients are already exponentially tiny ($10^{-12}$); scaling or amplifying them indiscriminately amplifies floating-point noise rather than restoring real distant signal. Fixing vanishing gradients requires additive skip/cell paths (LSTM/GRU/ResNet/Attention).

3. **Q: How many trainable parameters does a single-layer LSTM with `input_size=64` and `hidden_size=128` have (standard 1 bias per gate)?**  
   **A:** $4 \times (64 + 128 + 1) \times 128 = 4 \times 193 \times 128 = \mathbf{98,816}$ parameters.
