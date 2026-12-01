# Topic 05: Mixed Precision Training

> **Topic 5 of 8** $\cdot$ **High Exam & Modern GPU Training Importance**

---

## 1. ELI5 — What Is Mixed Precision Training?

Imagine solving everyday arithmetic: calculating a rocket trajectory needs $10+$ decimal places (`3.1415926535`), whereas splitting a dinner bill needs only `3.14`.

Deep neural networks perform billions of matrix multiplications during training. Traditionally, everything runs in **32-bit floating-point (FP32)** precision—which consumes huge GPU VRAM and memory bandwidth. **Mixed Precision Training** combines fast **16-bit (`FP16` or `BF16`)** computations for heavy matrix multiplications/convolutions with **32-bit (`FP32`)** storage/accumulation where numerical precision is critical.

> **Exam Definition:**  
> **Mixed Precision Training** uses lower-precision floating-point formats (`FP16` / `BF16`) alongside single-precision (`FP32`) during training to double memory capacity and accelerate GPU Tensor Core throughput while maintaining FP32-level model accuracy.

---

## 2. Floating-Point Precision Formats (`FP32`, `FP16`, `BF16`)

| Format | Total Bits | Bit Allocation (Sign \| Exponent \| Mantissa/Fraction) | Key Characteristics |
| :--- | :---: | :---: | :--- |
| **FP32** (Single Precision) | $32$ | `1 | 8 | 23` | Highest precision & wide range; heavy memory & slower compute |
| **FP16** (Half Precision) | $16$ | `1 | 5 | 10` | Cuts memory in half; fast on Tensor Cores; **narrow range $\implies$ underflow/overflow risk** |
| **BF16** (Brain Float 16) | $16$ | `1 | 8 | 7` | Same **8-bit exponent range as FP32**; far more overflow/underflow-resistant than FP16 |

> **Why Exponent Bits Matter:**  
> **Range** comes from **exponent bits**; **precision** comes from **fraction (mantissa) bits**. Because `BF16` preserves FP32's $8$ exponent bits, it matches FP32's huge dynamic range (often eliminating the need for loss scaling on Ampere/Hopper GPUs and TPUs!).

---

## 3. How Mixed Precision Training Works

1. Maintain an **FP32 Master Copy** of model weights (plus optimizer states like Adam's $m, v$) so tiny learning-rate updates don't vanish.
2. Cast weights/activations to **FP16 / BF16** for heavy forward & backward matrix multiplications (`Conv2d`, `Linear`, Attention).
3. Compute sensitive reductions (Softmax, LayerNorm/BatchNorm, Loss) in **FP32** for stability.
4. For **FP16**, apply **Loss Scaling** during backpropagation, then unscale gradients and update the FP32 master weights.

### Why Is FP32 Still Necessary?
- **Underflow (FP16):** Tiny gradients ($< 6 \times 10^{-5}$ subnormal/minimum normal threshold) round straight to **`0`**, stopping weight updates!
- **Overflow (FP16):** Values $> 65,504$ become **`Inf` / `NaN`**.
- Keeping master weights, accumulators, and sensitive reductions in FP32 prevents silent gradient loss.

---

## 4. Loss Scaling (Critical for FP16)

Because many gradients in deep networks are very small ($10^{-6}$–$10^{-4}$), they underflow to zero in FP16. **Loss Scaling** shifts gradient magnitudes upward into FP16's safe representable window:

1. **Before Backward Pass:** Multiply the FP32 loss $L$ by a large scaling factor $S$:

$$
L_{\text{scaled}} = S \times L
$$

2. **After Backpropagation (Before Optimizer Step):** Divide the resulting gradients by $S$ in FP32 so the true weight update magnitude stays unchanged:

$$
g_{\text{unscaled}} = \frac{g_{\text{scaled}}}{S}
$$

### Worked Example
Given original loss $L = 0.5$ and scaling factor $S = 1000$:

$$
L_{\text{scaled}} = 0.5 \times 1000 = \boxed{500}
$$

All backpropagated gradients are automatically scaled by $1000\times$ via the chain rule, surviving FP16 arithmetic safely, and then divided back down by $1000$ before updating master weights.

> **Dynamic Loss Scaling:** Modern frameworks (`GradScaler`) automatically increase $S$ over stable steps and immediately halve $S$ (skipping the update) if any `Inf` or `NaN` overflow is detected!

---

## 5. Advantages & Disadvantages

| Advantages | Disadvantages |
| :--- | :--- |
| **Faster Training:** $2\text{--}3\times$ speedup via GPU Tensor Cores | Lower numerical precision in FP16/BF16 layers |
| **Lower Memory Usage:** Activations & gradients use $50\%$ less VRAM | Risk of FP16 **overflow / underflow** without scaling |
| **Larger Batch Sizes:** Fits bigger batches or larger models on the same GPU | Requires compatible GPU hardware (Volta/Ampere+ for Tensor Cores) |
| **Reduced Memory Bandwidth Bottleneck** | Sensitive ops (Softmax, Loss, Norms) still need FP32 casting |

---

## 6. Real-World Application

When training a Vision Transformer or ResNet on **$10\text{ million}$ images**, activations consume massive GPU memory. Enabling mixed precision (`FP16`/`BF16`) halves activation memory, lets you double the batch size, and accelerates Tensor Core matrix math—cutting training time from days to hours without hurting final test accuracy.

---

## 7. PyTorch Automatic Mixed Precision (AMP) Implementation

```python
import torch

model = model.cuda()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)
scaler = torch.amp.GradScaler("cuda")  # Dynamic loss scaler for FP16

for inputs, targets in dataloader:
    inputs, targets = inputs.cuda(), targets.cuda()
    optimizer.zero_grad()

    # 1. Mixed precision forward pass (auto-selects FP16 vs FP32 per op)
    with torch.autocast(device_type="cuda", dtype=torch.float16):
        outputs = model(inputs)
        loss = criterion(outputs, targets)

    # 2. Scale loss & backpropagate
    scaler.scale(loss).backward()

    # 3. Unscale gradients, skip step if Inf/NaN, else update FP32 weights
    scaler.step(optimizer)

    # 4. Adjust dynamic scaling factor for next iteration
    scaler.update()
```

---

## 8. Quick Revision Sheet

- **Mixed Precision:** Combines `FP16`/`BF16` compute speed with `FP32` master weights & numerical stability.
- **Bit Splits:** `FP32` (`1|8|23`), `FP16` (`1|5|10`), `BF16` (`1|8|7` — matches FP32 range!).
- **Loss Scaling (FP16):** $L_{\text{scaled}} = S \times L$ prevents small gradients from underflowing to $0$; unscaled via $g_{\text{unscaled}} = \frac{g_{\text{scaled}}}{S}$.
- **PyTorch Tools:** `torch.autocast` + `torch.amp.GradScaler`.

> **Memory Trick:**  
> `FP32` = Precision $\cdot$ `FP16` = Memory/Speed (needs Loss Scaling) $\cdot$ `BF16` = Wide Range like FP32.

---

## 9. Practice Questions (With Answers)

1. **What is mixed precision training, and why is it used?**  
   *Answer:* Combining lower-precision arithmetic (`FP16`/`BF16`) for heavy matrix operations with `FP32` for master weights and sensitive reductions—cutting VRAM usage roughly in half and accelerating Tensor Core training speed while preserving accuracy.

2. **Differentiate between `FP32`, `FP16`, and `BF16`.**  
   *Answer:* `FP32` uses 32 bits (`1` sign, `8` exponent, `23` fraction) giving high precision and wide range; `FP16` uses 16 bits (`1|5|10`) saving memory but risking underflow/overflow due to only 5 exponent bits; `BF16` uses 16 bits (`1|8|7`) retaining FP32's full 8-bit dynamic range at slightly lower fractional precision.

3. **What is loss scaling, and why is it important?**  
   *Answer:* Multiplying the loss by a scale factor $S$ before FP16 backpropagation and dividing gradients by $S$ afterward—preventing small gradients from rounding down to $0$ (underflow) in FP16's narrow exponent range.

4. **Numerical Problem:**  
   **Suppose the original loss is $L = 0.25$ and the scaling factor is $S = 512$.**
   - **Scaled loss:**

$$
L_{\text{scaled}} = S \times L = 512 \times 0.25 = \boxed{128}
$$

   - **If a scaled gradient is $g_{\text{scaled}} = 256$, original unscaled gradient:**

$$
g_{\text{unscaled}} = \frac{256}{512} = \boxed{0.5}
$$
