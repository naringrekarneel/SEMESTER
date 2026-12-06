# Topic 03: Knowledge Graphs & Semantic Search

> **Topic 3 of 12** $\cdot$ **Module 2: AI & Semantic Retrieval**

---

## 1. Simple Explanation (ELI5 Intuition)

Imagine searching Google: *"Who is the CEO of Microsoft?"*
- A **keyword search engine** scans webpages looking for exact matches of `"CEO"` and `"Microsoft"`.
- A **semantic search system** understands *meaning* and *relationships*: it knows `Microsoft` is a company, `Satya Nadella` is a person, and the relationship linking them is `CEO_of`.

> **Exam-Ready Definition:**  
> **Semantic Search** is an information retrieval technique that interprets the **meaning, context, and intent** of a user's query rather than relying strictly on exact keyword matching.

---

## 2. Knowledge Graphs (KG)

A **Knowledge Graph** is a structured representation of real-world **entities** and their **relationships**, stored as interconnected **nodes** and **edges**.

| Component | Meaning | Example |
| :--- | :--- | :--- |
| **Node** | Represents an entity | `Satya Nadella`, `Microsoft` |
| **Edge** | Represents a relationship between entities | `CEO_of` |
| **Attribute** | Property describing an entity | `Founded: 1975` |

### Knowledge Graph Triples
Knowledge graphs store facts as **(Subject, Predicate, Object)** triples:

```
[ Subject: Satya Nadella ] ───( Predicate: CEO of )───> [ Object: Microsoft ]
```

**Real-World Applications:** Google Knowledge Graph (info panels), Medical ontologies, Recommendation engines, Question-answering systems, GraphRAG.

---

## 3. How Semantic Search Works

```
User Query ──> Query Understanding (Intent/NER) ──> Semantic Representation (Embeddings/KG) ──> Similarity Matching ──> Ranking & Retrieval
```

### Traditional Keyword Search vs. Semantic Search

| Feature | **Traditional Keyword Search** | **Semantic Search** |
| :--- | :--- | :--- |
| **Focus** | Exact lexical word matching | **Meaning, context, and user intent** |
| **Synonyms** | Often misses synonyms (`fix` vs `troubleshoot`) | Understands related concepts automatically |
| **Core Data Structure** | Inverted Index (`BM25` / `TF-IDF`) | **Embeddings, Transformers, Knowledge Graphs** |
| **Example Query** (`"fix my laptop"`) | Matches pages containing `"fix"` and `"laptop"` | Understands intent: laptop troubleshooting guides |

---

## 4. Technologies Powering Semantic Search

| Technology | Role |
| :--- | :--- |
| **NLP & Transformers** | Parses syntax, context, and multi-word semantics |
| **Word / Sentence Embeddings** | Maps text into dense numerical vectors capturing meaning |
| **Knowledge Graphs** | Stores structured entity relationships & facts |
| **Named Entity Recognition (NER)** | Identifies people, organizations, and locations in queries |

---

## 5. Knowledge Graph vs. Semantic Search & Trade-Offs

| **Knowledge Graph** | **Semantic Search** |
| :--- | :--- |
| Structured **data representation** | **Retrieval methodology** |
| Uses nodes, edges, and triples | Uses meaning, embeddings, and/or KGs |
| Stores explicit factual relationships | Matches user query intent to relevant results |

*(Note: Knowledge Graphs support Semantic Search, but Semantic Search can also run purely via neural embeddings without a KG).*

| Advantages | Limitations |
| :--- | :--- |
| Understands user intent & handles synonyms | Requires high-quality structured data or heavy compute |
| Improves QA and discovers related entities | Knowledge graphs are expensive to build and maintain |
| Delivers context-aware results | Ambiguous queries & training-data biases can affect accuracy |

---

## 6. Quick Revision Sheet

- **Knowledge Graph:** Entities (**Nodes**) + Relationships (**Edges**) stored as **`Subject -> Predicate -> Object`** triples.
- **Semantic Search:** Retrieves results based on **meaning and intent** rather than exact keyword overlap.
- **Core Stack:** NLP, Embeddings, Transformers, NER, Knowledge Graphs.

---

## 7. Practice Questions (With Answers)

1. **Conceptual: What is a Knowledge Graph? Explain its three main components.**  
   *Answer:* A structured graph of real-world facts consisting of **Nodes** (entities), **Edges** (relationships between entities), and **Attributes** (properties describing entities).

2. **Conceptual: What is Semantic Search, and how does it differ from keyword search?**  
   *Answer:* Semantic Search retrieves results by understanding query intent, context, and synonyms using embeddings/KGs, whereas traditional keyword search relies on exact word matching via inverted indexes.

3. **Conceptual: What is a triple in a Knowledge Graph? Give an example.**  
   *Answer:* A fundamental fact unit structured as **(Subject, Predicate, Object)**—e.g., `(Satya Nadella, CEO_of, Microsoft)`.

4. **Practical: Represent these facts as three Subject–Predicate–Object triples:**
   - `(Rahul, studies_at, Mumbai University)`
   - `(Mumbai University, located_in, Mumbai)`
   - `(Rahul, studies, Computer Science)`
