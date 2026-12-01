# Topic 11: Deep Learning in Speech & Audio

> **Topic 11 of 12** $\cdot$ **High Industry & Interview Importance**

---

## 1. What Is Deep Learning in Speech & Audio? (ELI5 Intuition)

When you tell your phone *"Hey Google, play my favourite song"*, neural networks convert sound waves into text, interpret intent, and respond naturally. **Deep Learning in Speech & Audio** uses neural networks to listen to, transcribe, understand, classify, and synthesize audio signals.

---

## 2. How Computers Represent Audio Signals

Sound travels as continuous acoustic waves. Microphones digitize them into discrete amplitude samples over time:
- Digital audio array: `[0.1, 0.3, 0.7, 0.4, -0.2, -0.5, ...]`

| Term | Meaning |
| :--- | :--- |
| **Amplitude** | Strength / loudness of the wave |
| **Frequency** | Wave cycles per second (pitch, in Hz) |
| **Sampling Rate** | Samples captured per second (e.g., $16\text{ kHz}$ for speech, $44.1\text{ kHz}$ / $48\text{ kHz}$ for music) |
| **Spectrogram** | Visual 2D representation of **frequency (Y-axis) vs. time (X-axis)** with **energy (color)** |
| **Mel Spectrogram** | Spectrogram warped onto the **Mel scale** matching human pitch perception |

*(Spectrograms let CNNs and Vision Transformers treat audio like 2D images!)*

---

## 3. Five Major Speech & Audio Applications

| Application | What It Does | Popular Models / Examples |
| :--- | :--- | :--- |
| **A. Automatic Speech Recognition (ASR)** | Converts spoken audio $\to$ written text | **Whisper**, Wav2Vec 2.0, Voice typing, Live subtitles |
| **B. Text-to-Speech (TTS)** | Synthesizes natural spoken audio from text | Tacotron, VITS, Audiobooks, Screen readers |
| **C. Speaker Recognition** | **Identification** (*who is speaking?*) vs **Verification** (*does voice match claimed ID?*) | Voice biometrics & banking authentication |
| **D. Speech Emotion Recognition** | Estimates vocal emotion cues (Happy, Sad, Angry, Neutral) | Support-call frustration flagging *(uncertain; advisory only)* |
| **E. Music & Audio Generation** | Generates music, sound effects, and denoises audio | Diffusion/Transformers (`Suno`, `AudioLDM`), Noise suppression |

---

## 4. Deep Learning Architectures Used in Speech & Audio

| Architecture | Role in Audio & Speech |
| :--- | :--- |
| **CNN** | Processes 2D **Mel Spectrograms** for sound classification & acoustic feature extraction |
| **RNN / LSTM** | Models sequential temporal dependencies across speech frames |
| **Transformers** | Long-range self-attention for multilingual ASR (`Whisper`) and audio generation |
| **Autoencoders** | Audio compression and background noise reduction |
| **GANs / Diffusion** | High-fidelity speech synthesis (vocoders) and music generation |

---

## 5. ASR (Speech-to-Text) Workflow

```
Audio Input ──> Preprocessing ──> Feature Extraction ──> Deep Model ──> Text Output
(Mic wave)      (Denoising)      (Mel Spectrogram)     (Whisper /       ("I am learning
                                                        Transformer)     deep learning.")
```

---

## 6. Essential Evaluation Metrics (Completed)

### A. Word Error Rate (WER) — Primary ASR Metric
Measures minimum word-level edits needed to turn predicted text into reference ground truth (**lower is better**):

$$
\text{WER} = \frac{S + D + I}{N}
$$

- $S$: Substitutions
- $D$: Deletions
- $I$: Insertions
- $N$: Total words in the **reference** transcription

**Worked Example:**  
- Reference: `"I love deep learning"` ($N = 4$)
- Predicted: `"I like deep learning"` ($S = 1$ [`love` $\to$ `like`], $D = 0$, $I = 0$)

$$
\text{WER} = \frac{1 + 0 + 0}{4} = \frac{1}{4} = 0.25 = \boxed{25\%}
$$

### B. Signal-to-Noise Ratio (SNR)
Measures desired signal power relative to background noise power in decibels (**higher is cleaner**):

$$
\text{SNR (dB)} = 10 \log_{10}\!\left(\frac{P_{\text{signal}}}{P_{\text{noise}}}\right)
$$

---

## 7. Real-World Systems, Advantages & Challenges

- **Real-World Systems:** OpenAI **Whisper** (multilingual transcription), Google Assistant, Amazon Alexa, Apple Siri.

| Advantages | Challenges |
| :--- | :--- |
| Hands-free accessibility & automation | Background noise & poor microphones |
| Real-time multilingual transcription | Accents, dialects & varying speaking speeds |
| Natural conversational voice interfaces | Overlapping multi-speaker audio ("cocktail party problem") |
| Automates call-center & meeting notes | Low-resource languages & **voice deepfake / impersonation risks** |

---

## 8. Quick Revision Sheet

- **ASR:** Speech $\to$ Text (**Whisper**, Wav2Vec 2.0); **TTS:** Text $\to$ Speech.
- **Mel Spectrogram:** Converts 1D audio waves into 2D time-frequency visuals matching human hearing.
- **WER Formula:** $\frac{S + D + I}{N}$ (lower = better).
- **SNR Formula:** $10 \log_{10}(P_{\text{signal}} / P_{\text{noise}})$ (higher = cleaner).

---

## 9. Practice Questions (With Answers)

### Conceptual Questions
1. **Which technology converts spoken language into written text?**  
   *Answer:* **Automatic Speech Recognition (ASR)**.
2. **Which metric measures errors in speech transcription?**  
   *Answer:* **Word Error Rate (WER)**.
3. **What does a spectrogram represent?**  
   *Answer:* **Frequency content over time** (with color intensity showing energy/magnitude).

### Practical Problem (Q4)
**A speech recognition system produces:**  
- **Reference transcription:** `"I love deep learning today"` ($N = 5$)
- **Predicted transcription:** `"I like deep learning"`

- **Substitutions ($S$):** $1$ (`love` $\to$ `like`)
- **Deletions ($D$):** $1$ (`today` omitted)
- **Insertions ($I$):** $0$
- **Word Error Rate (WER):**

$$
\text{WER} = \frac{S + D + I}{N} = \frac{1 + 1 + 0}{5} = \frac{2}{5} = 0.40 = \boxed{40\%}
$$
