# Unit VI Final Revision Sheet: Advanced & Emerging Retrieval Systems

> **Covers:** Topics 01–12 (`01_federated_search_and_source_selection` through `12_data_privacy_consent_and_responsible_personalization`)

---

## 1. Complete 12-Topic Summary

| No. | Topic | Most Important Concept |
| :---: | :--- | :--- |
| **1** | **Federated Search & Source Selection** | Single query routed to multiple independent distributed sources + result merging |
| **2** | **Multimedia Retrieval** | Image (CBIR), Audio (MFCC/Fingerprinting), Video (Keyframes/Shots) + Semantic Gap |
| **3** | **Knowledge Graphs & Semantic Search** | Entities & relationships (`Subject -> Predicate -> Object`) + meaning-based search |
| **4** | **Vector Databases & Dense Retrieval** | Neural embeddings, Cosine/Dot/$L_2$ similarity, ANN indexing (`HNSW`/`IVF`) |
| **5** | **RAG** | External retrieval + prompt augmentation + LLM generation |
| **6** | **AI-Powered Search** | NLP query understanding + Hybrid retrieval + ML ranking + LLM answers |
| **7** | **Collaborative Filtering** | Recommending via similar users (User-Based) or items (Item-Based) + Matrix Factorization |
| **8** | **Hybrid Filtering** | Combining methods (Weighted, Switching, Mixed, Feature Combination, Cascade) |
| **9** | **Context-Aware Recommendations** | $R = f(\text{User}, \text{Item}, \text{Context})$ via Pre-filtering, Post-filtering, Contextual Modeling |
| **10** | **Bias & Fairness** | Data, Popularity, Position, Algorithmic, Representation bias + debiasing |
| **11** | **Filter Bubbles & Transparency** | Over-personalization cocoons vs XAI, ranking explanations & audits |
| **12** | **Privacy & Responsible Personalization** | Consent, Data Minimization, Differential Privacy, Federated Learning, GDPR / DPDP 2023 |

---

## 2. Key Differences Cheat Sheet (Exam Favorites!)

| Concepts | Key Difference |
| :--- | :--- |
| **Federated vs. Centralized Search** | Multiple independent distributed sources vs. one centralized index |
| **Sparse vs. Dense Retrieval** | Exact keyword matching (`BM25`) vs. semantic neural vector similarity |
| **Knowledge Graph vs. Semantic Search** | Structured knowledge representation (triples) vs. meaning-based retrieval approach |
| **RAG vs. Standalone LLM** | Live external retrieval + generation vs. static parametric weights only |
| **User-Based vs. Item-Based CF** | Similar user profiles vs. similar item co-interaction patterns |
| **Hybrid vs. Context-Aware** | Combines multiple algorithms vs. integrates situational context (time, location) |
| **Filter Bubble vs. Echo Chamber** | Algorithmic filtering cocoon vs. social community reinforcement |
| **Anonymization vs. Differential Privacy** | Removing/masking identifiers vs. mathematical noise bounding information leakage |

---

## 3. Unit VI Final Self-Assessment Quiz (With Answers)

1. **Which technique searches multiple independent databases?** $\to$ **Federated Search**
2. **Which technique retrieves semantically similar vectors?** $\to$ **Dense Retrieval**
3. **What combines retrieval with LLM generation?** $\to$ **RAG (Retrieval-Augmented Generation)**
4. **Which CF method finds users with similar preferences?** $\to$ **User-Based Collaborative Filtering**
5. **Which hybrid method combines recommendation scores?** $\to$ **Weighted Hybrid** ($S = w_1 S_1 + w_2 S_2$)
6. **Which approach uses time and location in recommendations?** $\to$ **Context-Aware Recommendation (CARS)**
7. **Which bias favors already popular items?** $\to$ **Popularity Bias**
8. **What is a filter bubble?** $\to$ **Repeated exposure to personalized information matching existing interests**
9. **Which technique adds statistical noise for privacy?** $\to$ **Differential Privacy**
10. **What does data minimization mean?** $\to$ **Collect only the data strictly necessary for the intended purpose**
