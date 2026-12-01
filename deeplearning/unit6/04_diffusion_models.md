# Topic 04: Diffusion Models

> **Topic 4 of 12** $\cdot$ **Core Modern Generative AI Architecture**

---

## 1. What Is a Diffusion Model? (ELI5 Intuition)

Imagine taking a crystal-clear photograph of a cat and sprinkling tiny grains of random static onto it—step by step—until the entire picture turns into pure TV snow (Gaussian noise).

Now imagine training an artist (a neural network, typically a **U-Net**) to look at a noisy photo and predict *which exact static grains were added*, subtracting them step by step until a crisp, brand-new cat emerges out of pure random noise!

> **Exam Definition:**  
> A **Diffusion Model** (e.g., DDPM — Denoising Diffusion Probabilistic Model) is a likelihood-based generative model that destroys training data through a fixed **Forward Noising Process** and learns a neural **Reverse Denoising Process** to generate high-fidelity data from random Gaussian noise.

---

## 2. Two Core Processes in Diffusion Models

```
FORWARD PROCESS (Fixed — adds noise):
   x_0 (Clean Image) ──> x_1 ──> x_2 ──> ... ──> x_T (Pure Gaussian Noise)

REVERSE PROCESS (Learned by U-Net ε_θ — removes noise step by step):
   x_T (Pure Noise)  ──> x_{T-1} ──> ... ──> x_1 ──> x_0 (Generated Clear Image)
```

### A. Forward Diffusion Process ($q$)
- **Fixed Markov Chain** (no learnable neural weights!).
- Gradually corrupts clean image $x_0$ over $T$ timesteps (commonly $T = 1,000$) by adding small Gaussian noise according to variance schedule $\beta_t \in (0, 1)$:

| Timestep | Image State |
| :---: | :--- |
| Step $0$ | Clean original photograph ($x_0$) |
| Step $1$ | Slight grain / mild noise |
| Step $t$ | Heavy snow; coarse outlines only |
| Step $T$ | Pure isotropic Gaussian noise $\mathcal{N}(0, I)$ |

### B. Reverse Diffusion Process ($p_\theta$)
- **Learned Markov Chain** parameterized by a neural network (usually a **U-Net** with time-step embeddings $t$).
- Starts from pure random noise $x_T \sim \mathcal{N}(0, I)$ and iteratively predicts & strips away noise step by step ($x_T \to x_{T-1} \to \dots \to x_0$) until a sharp image appears.

---

## 3. Essential Mathematical Formulation (Completed)

### A. Forward Diffusion Transition Step
Adds scaled Gaussian noise from step $t - 1$ to step $t$:

$$
q(x_t \mid x_{t-1}) = \mathcal{N}\!\left(x_t;\; \sqrt{1 - \beta_t}\, x_{t-1},\; \beta_t I\right)
$$

- $x_t$: Noisy image at timestep $t$
- $x_{t-1}$: Image from previous step
- $\beta_t$: Noise variance schedule ($\beta_1 < \beta_2 < \dots < \beta_T$)

**Closed-Form Direct Jump (Training Speedup!):** Defining $\alpha_t = 1 - \beta_t$ and $\bar{\alpha}_t = \prod_{s=1}^t \alpha_s$, we can sample $x_t$ *directly* from clean image $x_0$ in **one step** without looping $t$ times:

$$
x_t = \sqrt{\bar{\alpha}_t}\, x_0 + \sqrt{1 - \bar{\alpha}_t}\, \epsilon, \qquad \epsilon \sim \mathcal{N}(0, I)
$$

### B. Reverse Denoising Step
At each reverse step, the neural network estimates noise $\epsilon_\theta(x_t, t)$ and recovers a cleaner image:

$$
x_{t-1} = \text{Denoise}_\theta(x_t, t)
$$

### C. Noise Prediction Training Loss (Ho et al., DDPM 2020)
Instead of directly predicting $x_0$, the network $\epsilon_\theta(x_t, t)$ learns to predict the **exact Gaussian noise $\epsilon$** that was added at step $t$:

$$
L_{\text{simple}} = \mathbb{E}_{t, x_0, \epsilon}\!\left[\left\|\epsilon - \epsilon_\theta(x_t, t)\right\|^2\right]
$$

- $\epsilon$: True Gaussian noise added
- $\epsilon_\theta(x_t, t)$: Noise predicted by the U-Net given noisy image $x_t$ and timestep $t$

> **Must Remember:** The core training objective of a DDPM is simply **MSE between actual noise $\epsilon$ and predicted noise $\epsilon_\theta(x_t, t)$**!

---

## 4. Worked Numerical Example (Completed)

**Simplified Denoising Intuition:**  
Suppose original clean pixel intensity $= 100$, and noise added $= 20$:

$$
x_t = 100 + 20 = 120
$$

The trained denoising network predicts $\hat{\epsilon} = 20$:

$$
x_{\text{denoised}} = 120 - 20 = \boxed{100}
$$

*(And using the closed-form forward equation with $\bar{\alpha}_t = 0.64$, $x_0 = 100$, $\epsilon = 10$:*
$$
x_t = \sqrt{0.64}(100) + \sqrt{1 - 0.64}(10) = 0.8(100) + 0.6(10) = 80 + 6 = \boxed{86}
$$
*)*

---

## 5. Latent Diffusion & Text-to-Image (Stable Diffusion)

Running diffusion directly on $1024 \times 1024$ RGB pixels is slow and GPU-intensive. **Latent Diffusion Models (Stable Diffusion)** combine three ideas from Topics 01–04 and Unit 4:
1. **VAE Encoder/Decoder:** Compresses high-res images into a compact $64 \times 64$ latent space ($48\times$ smaller!).
2. **U-Net Denoiser:** Runs the diffusion steps cheaply inside that latent space.
3. **Text Cross-Attention (CLIP / Transformer):** Injects text prompt embeddings (`"astronaut riding a horse"`) into the U-Net via **Cross-Attention** (plus **Classifier-Free Guidance** for prompt fidelity).

---

## 6. VAE vs. GAN vs. Diffusion Models (Exam Comparison!)

| Feature | **VAE** | **GAN** | **Diffusion Model** |
| :--- | :--- | :--- | :--- |
| **Core Mechanism** | Probabilistic Encoder-Decoder | Adversarial Generator vs Discriminator | Iterative Forward Noise + Reverse Denoising |
| **Sample Sharpness / Quality** | Slightly blurry | Very sharp | **State-of-the-art photorealism** |
| **Sample Diversity (Mode Coverage)** | High | Lower (prone to **Mode Collapse**) | **Very high** (covers full distribution) |
| **Training Stability** | High | Difficult / Unstable | **Very stable** (simple MSE noise loss) |
| **Generation (Inference) Speed** | Fast ($1$ pass) | Fast ($1$ pass) | **Slow** (requires $20\text{--}1000$ sequential steps; sped up by DDIM / Consistency Models) |

---

## 7. Real-World Applications, Advantages & Limitations

### Applications
- **Text-to-Image Generation:** Stable Diffusion, Midjourney, DALL-E, Imagen.
- **Image Editing & Inpainting:** Removing objects, outpainting borders, super-resolution.
- **Video & Audio Synthesis:** Sora / Runway video generation, DiffWave audio synthesis.
- **Science:** AlphaFold 3 / protein & molecule structure generation.

| Advantages | Limitations |
| :--- | :--- |
| Unmatched photorealism & prompt controllability | **Slow sampling speed** (many sequential denoising steps) |
| Stable training without adversarial mode collapse | High GPU VRAM & compute cost for training/inference |
| Seamless conditioning via text Cross-Attention | Deepfake / copyright / safety misuse risks |

---

## 8. Quick Revision Sheet

- **Forward Process:** Fixed Markov chain adding scheduled Gaussian noise until image becomes pure $\mathcal{N}(0, I)$ noise.
- **Reverse Process:** Learned U-Net predicts added noise $\epsilon_\theta(x_t, t)$ and iteratively subtracts it.
- **Noise Loss:** $L = \mathbb{E}\big[\|\epsilon - \epsilon_\theta(x_t, t)\|^2\big]$.
- **Latent Diffusion (Stable Diffusion):** Runs diffusion inside a **VAE latent space** guided by **text Cross-Attention**.
- **Main Trade-Off:** Beats GANs on diversity & stability; slower at inference due to multi-step denoising.

---

## 9. Practice Questions (With Answers)

1. **Does the Forward Diffusion process require training a neural network? Explain.**  
   *Answer:* **No** — the forward process applies a fixed, closed-form Gaussian noise schedule $\beta_t$ directly to $x_0$; only the **Reverse Denoising** network $\epsilon_\theta(x_t, t)$ is learned.

2. **What is the primary architectural advantage of Latent Diffusion (like Stable Diffusion) over pixel-space DDPM?**  
   *Answer:* Compressing images via a pretrained **VAE encoder** before running U-Net diffusion cuts spatial dimensions drastically, making training and generation vastly faster and cheaper on consumer GPUs.

3. **Why do Diffusion Models generate more diverse images than standard GANs?**  
   *Answer:* GANs optimize an adversarial minimax game prone to **mode collapse**, whereas Diffusion Models explicitly cover all modes of the data distribution using a stable likelihood-based denoising MSE objective.

4. **Practical Problem:**  
   **Using the closed-form forward equation $x_t = \sqrt{\bar{\alpha}_t}\, x_0 + \sqrt{1 - \bar{\alpha}_t}\, \epsilon$, calculate $x_t$ when $x_0 = 50$, $\bar{\alpha}_t = 0.36$, and noise $\epsilon = 10$.**

$$
x_t = \sqrt{0.36}(50) + \sqrt{1 - 0.36}(10) = 0.6(50) + \sqrt{0.64}(10) = 30 + 0.8(10) = 30 + 8 = \boxed{38}
$$
