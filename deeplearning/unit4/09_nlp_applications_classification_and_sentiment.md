# Topic 09: NLP Applications I — Text Classification & Sentiment Analysis

---

## 1. Simple Explanation

### ELI5 Intuition
- **Text Classification:** Sorting incoming mail into labeled folders—`Spam`, `Billing`, `Urgent`, or `Sports News`. A model reads the whole document and picks the right folder (**Many-to-One**).
- **Sentiment Analysis:** A specialized mood-detector inside text classification! It figures out *how the writer feels*: **Positive** (*"Best phone ever!"*), **Negative** (*"Battery died in 2 hours"*), **Neutral**, or even **Aspect-Based** (*"The camera is amazing, **but** the battery is terrible"* $\to$ Camera = Positive, Battery = Negative!).

### Technical Explanation
**Text Classification** maps variable-length natural language sequences $X = (w_1, \dots, w_T)$ to discrete categories $y \in \{1, \dots, K\}$ using **Many-to-One** architectures. Across deep learning evolution, pipelines evolved through three distinct generations:
1. **Static Word Embeddings + CNN / Bi-LSTM:** Pretrained Word2Vec/GloVe vectors pooled across time (1D-CNN max-over-time pooling or Bi-LSTM final hidden states).
2. **Pretrained Bidirectional Encoders (BERT / RoBERTa):** Subword tokenization (WordPiece/BPE) $\to$ contextual embeddings $\to$ **`[CLS]` token representation** $\to$ linear softmax head.
3. **Instruction-Tuned LLMs:** Zero-shot / few-shot prompt classification without gradient updates.

---

## 2. Real-World Intuition & Examples

- **Email Spam & Phishing Filtering:** Multi-class/binary classification over headers + body text; requires very low False Positive rate so genuine work emails aren't lost.
- **E-Commerce & Brand Monitoring (ABSA):** Amazon/Flipkart automatically separating *"Great screen, slow delivery"* into Product Quality (+), Logistics (-).
- **Financial News Sentiment:** Quant trading agents parse earnings calls and tweets in milliseconds to predict bullish vs bearish market shifts.

---

## 3. Pipelines, Key Concepts & Challenges

### A. Text-to-Tensor Preprocessing Pipeline
1. **Tokenization:** Splitting raw text into tokens:
   - *Word-level:* Fails on unseen slang/typos (`<UNK>` Out-Of-Vocabulary explosion).
   - *Subword-level (**BPE / WordPiece** used in GPT/BERT):* Breaks rare words cleanly (`"unhappiness"` $\to$ `["un", "##happiness"]`), eliminating OOV while keeping vocabulary size compact ($30\text{K}\text{--}100\text{K}$).
2. **Padding & Attention Masking:** Sequences in a mini-batch have varying lengths $\implies$ pad shorter ones with `<PAD>` and supply a binary `attention_mask` (`1` for real tokens, `0` for padding) so attention scores ignore `<PAD>`.
3. **Pooling Strategy into Fixed Vector $v$:**
   - *Bi-LSTM:* Concatenate final forward & backward states $[\overrightarrow{h}_T ; \overleftarrow{h}_1]$ or Global Max/Mean Pool over all timesteps.
   - *BERT:* Extract the final hidden state of the special **`[CLS]`** token ($h_{\text{[CLS]}} \in \mathbb{R}^{768}$), or mean-pool all non-padding token outputs.
4. **Classification Head:** $\hat{y} = \text{softmax}(W h_{\text{[CLS]}} + b)$ trained with **Cross-Entropy Loss** (or **BCEWithLogitsLoss + Sigmoid** for multi-label classification where one document can have multiple tags!).

### B. Text Classification vs. Sentiment Analysis Challenges

| Challenge | Example | Why Simple Models Fail & How DL Solves It |
| :--- | :--- | :--- |
| **Negation & Scope** | *"Not bad at all"* vs *"I thought it would be good, not!"* | Bag-of-Words sees `"bad"` and predicts Negative! **Bi-LSTM / Transformer self-attention** binds `"not"` directly to `"bad"`. |
| **Sarcasm & Irony** | *"Oh fantastic, my flight got delayed 6 hours again!"* | Positive keyword `"fantastic"` clashes with context `"delayed 6 hours"`. Contextual Transformers detect semantic contradiction. |
| **Aspect-Based Conflict (ABSA)** | *"Food was delicious, service was awful."* | Single sentence-level polarity averages out to Neutral! **ABSA** conditions attention/classification on each explicit aspect target. |
| **Class Imbalance** | Fraud/Toxicity ($1\%$ positive, $99\%$ normal). | Accuracy lies! Use **Macro-$F_1$**, **Focal Loss**, or class-weighted Cross-Entropy. |

---

## 4. Step-by-Step Worked Example: Bi-LSTM + PyTorch Classifier vs. BERT Flow

### Architecture Comparison
- **Classic Bi-LSTM Sentiment Classifier:**
  `Tokens -> Embedding(V, 128) -> BiLSTM(128, 64, bidirectional=True) -> Concat([h_fwd, h_bwd]) -> Dropout -> Linear(128, 2)`
- **BERT Sentiment Classifier:**
  `"[CLS] The camera is great [SEP]" -> BERT Encoder -> h_[CLS] (768-D) -> Dropout(0.1) -> Linear(768, 2) -> Softmax`

```python
import torch
import torch.nn as nn

class BiLSTMClassifier(nn.Module):
    def __init__(self, vocab_size, embed_dim=128, hidden_dim=64, num_classes=3):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim, padding_idx=0)
        self.lstm = nn.LSTM(
            embed_dim, hidden_dim, batch_first=True, bidirectional=True
        )
        self.dropout = nn.Dropout(0.3)
        # *2 because bidirectional concatenates forward and backward states
        self.fc = nn.Linear(hidden_dim * 2, num_classes)

    def forward(self, input_ids):
        emb = self.embedding(input_ids)               # (B, T, 128)
        _, (h_n, _) = self.lstm(emb)                  # h_n shape: (2, B, 64)
        # Concatenate final forward state h_n[-2] and final backward state h_n[-1]
        feat = torch.cat((h_n[-2], h_n[-1]), dim=1)   # (B, 128)
        return self.fc(self.dropout(feat))            # (B, 3) logits
```

---

## 5. Quick Revision Bullets

* **Topology:** Text classification and Sentiment Analysis are **Many-to-One** sequence tasks ($T \to 1$).
* **Subword Tokenization (BPE/WordPiece):** Solves out-of-vocabulary (OOV) words without exploding vocabulary size.
* **Best Backbone Choice:** **BERT / Encoder-only Transformers** excel because **bidirectional self-attention** resolves negation, polysemy, and sarcasm across the entire sentence simultaneously.
* **Multi-Class vs Multi-Label:** Mutually exclusive classes (`Pos/Neg/Neu`) use **Softmax + CrossEntropy**; overlapping tags (`Sports + Politics`) use **Sigmoid + BinaryCrossEntropy**.
* **Evaluation Caution:** On imbalanced datasets (spam/hate speech), evaluate with **Macro-$F_1$**, **Precision**, and **Recall**—never raw Accuracy alone.
