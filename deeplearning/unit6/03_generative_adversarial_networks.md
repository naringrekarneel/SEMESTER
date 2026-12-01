# Topic 03: Generative Adversarial Networks (GANs)

> **Topic 3 of 12** $\cdot$ **Very High Exam & Interview Importance**

---

## 1. What Is a GAN? (ELI5 Intuition)

Imagine a game between two rivals:
- **Generator ($G$):** A counterfeiter / art forger creating fake paintings.
- **Discriminator ($D$):** An art detective trained to spot whether a painting is **Real** or **Fake**.

At first, the forger paints clumsy fakes and the detective easily rejects them. Through feedback, the forger paints sharper details to fool the detective, while the detective sharpens their eye to catch subtler flaws. At equilibrium, the forger's paintings look indistinguishable from real masterpieces!

> **Exam Definition:**  
> A **Generative Adversarial Network (GAN)**, introduced by Ian Goodfellow et al. (2014), is a generative framework in which two neural networks—a **Generator ($G$)** and a **Discriminator ($D$)**—are trained simultaneously in an adversarial minimax game to synthesize realistic data matching the real distribution.

---

## 2. Architecture of a GAN

```
Random Noise (z) ──> [ Generator (G) ] ──> Fake Data G(z) ──┐
                                                            ├──> [ Discriminator (D) ] ──> Real (1) / Fake (0)
Real Training Data (x) ─────────────────────────────────────┘             │
                                                                 (Adversarial Feedback / Gradients)
```

### A. Generator ($G$)
- Takes a random latent vector $z \sim p_z(z)$ (Gaussian or Uniform noise).
- Maps $z$ through transposed convolutions / decoder layers into a synthetic sample $G(z)$.
- **Goal:** Produce realistic data that tricks the Discriminator into predicting **Real ($1$)**.

### B. Discriminator ($D$)
- A binary classifier (e.g., CNN) receiving either real samples $x \sim p_{\text{data}}$ or fake samples $G(z)$.
- Outputs a probability $D(\cdot) \in (0, 1)$ estimating the chance the input is real.
- **Goal:** Output $D(x) \to 1$ for real samples and $D(G(z)) \to 0$ for fake samples.

---

## 3. Step-by-Step Training Loop (Alternating Optimization)

GANs train in **two alternating phases** per batch (never updating $G$ and $D$ blindly on the same objective):

1. **Train Discriminator ($D$) (Freeze $G$):**
   - Feed a batch of **real** images $x$ (target $= 1$) and **fake** images $G(z)$ (target $= 0$).
   - Update $D$'s weights via gradient ascent on $V(D, G)$ to sharpen real-vs-fake detection.
2. **Train Generator ($G$) (Freeze $D$):**
   - Sample fresh noise $z$, generate $G(z)$, and pass through $D$.
   - Update $G$'s weights to push $D(G(z))$ closer to **$1$** (maximally fooling $D$).
3. Repeat until $G$ matches the real data distribution ($p_G \approx p_{\text{data}}$).

---

## 4. Mathematical Formulation: The Minimax Game (Completed)

GAN training formalizes a **two-player zero-sum minimax game** with value function $V(D, G)$:

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{\text{data}}(x)}\big[\log D(x)\big] + \mathbb{E}_{z \sim p_z(z)}\big[\log\!\big(1 - D(G(z))\big)\big]
$$

| Player | Objective | Ideal Behavior |
| :--- | :--- | :--- |
| **Discriminator ($D$)** | $\max_D V(D, G)$ | Push $D(x) \to 1$ (so $\log D(x) \to 0$) and $D(G(z)) \to 0$ (so $\log(1 - D(G(z))) \to 0$) |
| **Generator ($G$)** | $\min_G V(D, G)$ | Push $D(G(z)) \to 1$ so $\log(1 - D(G(z))) \to -\infty$ |

> **Practical Training Trick (Non-Saturating Loss):**  
> Early in training when $G$ is weak, $D(G(z)) \approx 0$ causes the gradient of $\log(1 - D(G(z)))$ to vanish flatly. In practice, $G$ minimizes **$-\log D(G(z))$** (maximizing $\log D(G(z))$) instead!

### Theoretical Nash Equilibrium
When $G$ perfectly captures the true distribution ($p_G = p_{\text{data}}$), the Discriminator cannot tell real from fake—outputting a pure coin flip everywhere:

$$
D^*(x) = \frac{p_{\text{data}}(x)}{p_{\text{data}}(x) + p_G(x)} = \boxed{0.5}
$$

---

## 5. Worked Numerical Example

Evaluate $V(D, G)$ for one real sample $x$ and one fake sample $G(z)$ under two training snapshots (using natural $\ln$):

### Case 1: Early Training ($D$ easily spots fake: $D(x) = 0.9$, $D(G(z)) = 0.1$)

$$
V(D, G) = \ln(0.9) + \ln(1 - 0.1) = -0.105 + (-0.105) = \boxed{-0.210}
$$

$V(D, G)$ is high (close to $0$), meaning **Discriminator is winning**.

### Case 2: Strong Generator ($G$ fools $D$: $D(x) = 0.9$, $D(G(z)) = 0.8$)

$$
V(D, G) = \ln(0.9) + \ln(1 - 0.8) = -0.105 + \ln(0.2) = -0.105 - 1.609 = \boxed{-1.714}
$$

$V(D, G)$ drops sharply, meaning **Generator is succeeding** at fooling $D$!

---

## 6. Major Challenges & Popular GAN Variants

### Classic GAN Failure Modes
1. **Mode Collapse:** Generator discovers one output (e.g., digit `8`) that reliably fools $D$ and outputs *only* variations of `8`, ignoring digits `0–7, 9` (loses diversity!).
2. **Training Instability & Non-Convergence:** $G$ and $D$ oscillate endlessly instead of reaching equilibrium.
3. **Vanishing Gradients:** An overly dominant Discriminator stops giving $G$ useful gradients.

### Important GAN Variants
- **DCGAN (Deep Convolutional GAN):** Replaced FC layers with strided/transposed convolutions + BatchNorm + LeakyReLU for sharp image generation.
- **Conditional GAN (cGAN):** Feeds class label $y$ to both $G(z, y)$ and $D(x, y)$ to control *what* is generated (e.g., "generate digit 7").
- **CycleGAN:** Unpaired image-to-image translation (Horses $\leftrightarrow$ Zebras, Summer $\leftrightarrow$ Winter) using cycle-consistency loss.
- **WGAN (Wasserstein GAN):** Replaces Jensen-Shannon divergence with Earth Mover's (Wasserstein) distance + Critic gradient penalty for stable training.
- **StyleGAN:** High-resolution photorealistic face synthesis with disentangled style controls.

---

## 7. VAE vs. GAN Comparison (Exam Classic!)

| Feature | **VAE (Variational Autoencoder)** | **GAN (Generative Adversarial Network)** |
| :--- | :--- | :--- |
| **Architecture** | Encoder + Probabilistic Latent Space + Decoder | **Generator ($G$) + Discriminator ($D$)** |
| **Training Objective** | Minimize Reconstruction Loss + KL Divergence | **Adversarial Minimax Game** |
| **Output Sharpness** | Often slightly **blurry** | Very **sharp, photorealistic** |
| **Training Stability** | High & stable | Harder (mode collapse, oscillation) |
| **Explicit Latent Inference?** | **Yes** (Encoder maps $x \to z$) | **No** (standard GAN maps $z \to x$ only) |

---

## 8. Quick Revision Sheet

- **GAN (Goodfellow et al., 2014):** Adversarial game between **Generator ($G$)** (creates fakes from noise $z$) and **Discriminator ($D$)** (classifies real vs fake).
- **Minimax Objective:** $\min_G \max_D \mathbb{E}[\log D(x)] + \mathbb{E}[\log(1 - D(G(z)))]$.
- **Optimal Equilibrium:** $D^*(x) = 0.5$ when $p_G = p_{\text{data}}$.
- **Key Failure Mode:** **Mode Collapse** (low sample diversity).
- **Major Advantage vs VAE:** Produces much **sharper, higher-fidelity images** (later surpassed in text-to-image stability by **Diffusion Models** in Topic 04!).

---

## 9. Practice Questions (With Answers)

1. **What are the two networks in a GAN, and what are their opposing goals?**  
   *Answer:* The **Generator ($G$)** transforms random noise $z$ into synthetic samples to fool $D$ (minimizing $V(D,G)$); the **Discriminator ($D$)** acts as a binary classifier distinguishing real samples from fakes (maximizing $V(D,G)$).

2. **What is Mode Collapse in GANs?**  
   *Answer:* A failure mode where the Generator collapses to producing only a tiny subset of valid outputs (or a single image) that repeatedly fools the Discriminator, destroying output diversity.

3. **At theoretical Nash Equilibrium ($p_G = p_{\text{data}}$), what value does the optimal Discriminator $D^*(x)$ output?**  
   *Answer:* **$0.5$** everywhere—meaning real and generated samples are completely indistinguishable.

4. **Practical Calculation:**  
   **Suppose at one training step, $D(x) = 0.8$ and $D(G(z)) = 0.5$. Compute $V(D, G) = \ln D(x) + \ln(1 - D(G(z)))$.**

$$
V(D, G) = \ln(0.8) + \ln(1 - 0.5) = -0.223 + (-0.693) = \boxed{-0.916}
$$
