# Module 2 Revision Sheet: AI & Semantic Retrieval (Topics 03–06)

> **Covers:** `03_knowledge_graphs_and_semantic_search` $\cdot$ `04_vector_databases_and_dense_retrieval` $\cdot$ `05_retrieval_augmented_generation_rag` $\cdot$ `06_ai_powered_search_systems`

---

## 1. Core Ideas Summary

| Topic | Remember This Core Idea |
| :--- | :--- |
| **Knowledge Graphs** | Structured **Entities (Nodes) + Relationships (Edges)** stored as `(Subject, Predicate, Object)` triples |
| **Semantic Search** | Retrieves information by **meaning, context, and intent** rather than exact keyword overlap |
| **Vector Databases & Dense Retrieval** | Stores high-dimensional **neural embeddings** and retrieves via **Cosine / Dot / $L_2$ similarity** + **ANN (HNSW/IVF)** |
| **RAG** | **Retrieves** external context (e.g., from a Vector DB) and **augments** the LLM prompt to generate grounded answers |
| **AI-Powered Search** | Combines **NLP, Hybrid Search, ML Ranking, Knowledge Graphs, and LLMs** for intelligent search |

---

## 2. How These Technologies Connect Together

```
[ Knowledge Graphs ] ──> Represent structured entity relationships
[ Semantic Search ]  ──> Understand query meaning & intent
[ Vector Databases ] ──> Store & fast-search dense embeddings
[ RAG ]              ──> Feed retrieved chunks into LLM prompt
[ AI-Powered Search ]──> Unify retrieval, ML ranking, and answer generation
```

*(Note: These are complementary building blocks—a system can use Hybrid Search + RAG without a Knowledge Graph, or Semantic Search using a Knowledge Graph without an LLM).*
