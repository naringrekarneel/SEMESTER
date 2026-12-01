# Deep Learning — Unit IV: Sequence Models and Transformers Roadmap

> **Target Directory:** `SEMESTER/deeplearning/unit4/`  
> **Syllabus Scope:** Recurrent Neural Networks, Backpropagation Through Time (BPTT), Vanishing and Exploding Gradients, Truncated BPTT, GRU, LSTMs, Attention Mechanism, Transformer Architecture (High-Level), BERT & GPT Overview, Sequence-to-Sequence Models, Applications in NLP (Text Classification, Sentiment Analysis, Chatbots, Text Generation).

---

## Complete Learning Sequence

| Order | File Name | Topic Title | Core Focus Areas |
| :---: | :--- | :--- | :--- |
| **00** | `00_roadmap.md` | **Unit IV Syllabus Roadmap** | Complete study sequence & checkpoints |
| **01** | `01_recurrent_neural_networks.md` | **Recurrent Neural Networks (RNNs)** | Sequential memory, hidden state recurrence, unrolling in time, Many-to-One/Many-to-Many topologies |
| **02** | `02_bptt_and_truncated_bptt.md` | **BPTT & Truncated BPTT** | Temporal chain rule, gradient accumulation across timesteps, TBPTT memory/speed optimization |
| **03** | `03_vanishing_and_exploding_gradients.md` | **Vanishing & Exploding Gradients** | Repeated Jacobian products, spectral radius bounds, gradient clipping vs architectural gating |
| **04** | `04_lstm_and_gru.md` | **LSTMs and GRUs** | LSTM cell state & 3 gates (Forget/Input/Output), GRU 2 gates (Update/Reset), param count & comparison |
| **04a** | `04a_revision_sheet.md` | **Revision Checkpoint I (Topics 01–04)** | Recurrent sequence basics synthesis, formula box & solved exam check |
| **05** | `05_sequence_to_sequence_models.md` | **Sequence-to-Sequence (Seq2Seq) Models** | Encoder-Decoder architecture, context vector bottleneck, Teacher Forcing, Beam Search |
| **06** | `06_attention_mechanism.md` | **Attention Mechanism** | Dynamic context alignment, Bahdanau vs Luong attention, Query-Key-Value & Scaled Dot-Product |
| **07** | `07_transformer_architecture.md` | **Transformer Architecture (High-Level)** | Self-Attention, Multi-Head Attention, Positional Encoding, Residual+LayerNorm, Causal Masking |
| **08** | `08_bert_and_gpt_overview.md` | **BERT & GPT Overview** | Bidirectional Encoder (MLM/NSP) vs Autoregressive Decoder (Causal LM), pretraining & fine-tuning |
| **08a** | `08a_revision_sheet.md` | **Revision Checkpoint II (Topics 05–08)** | Seq2Seq $\to$ Attention $\to$ Transformer $\to$ Foundation Models comparison & exam review |
| **09** | `09_nlp_applications_classification_and_sentiment.md` | **NLP Apps I: Classification & Sentiment** | Tokenization, embeddings, `[CLS]` pooling, polarity/aspect sentiment, negation & class imbalance |
| **10** | `10_nlp_applications_chatbots_and_text_generation.md` | **NLP Apps II: Chatbots & Text Generation** | Retrieval vs Generative/RAG chatbots, decoding: Greedy, Beam, Temperature, Top-$k$, Top-$p$ (Nucleus) |
| **10a** | `10a_revision_sheet.md` | **Final Revision Checkpoint (Unit IV Complete)** | Master architecture-to-application map, all formulas & high-yield 10-mark exam guide |
