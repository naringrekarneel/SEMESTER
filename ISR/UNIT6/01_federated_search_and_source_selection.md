# Topic 01: Federated Search & Source Selection

> **Topic 1 of 12** $\cdot$ **Module 1: Distributed & Multimedia Retrieval**

---

## 1. Simple Explanation (ELI5 Intuition)

Imagine searching for a textbook across three separate college libraries:
- Library A: Computer Science
- Library B: Mathematics
- Library C: Electronics

Instead of walking to each library one by one, you type **"Machine Learning"** into one unified search portal. The system queries all relevant libraries simultaneously and presents the combined results in a single ranked list. That is **Federated Search**.

> **Exam-Ready Definition:**  
> **Federated Search** is an information retrieval technique that allows a single search interface to distribute a user's query to multiple independent, distributed information sources, retrieve their results, and merge them into one unified ranked result list.

---

## 2. How Federated Search Works (5-Step Pipeline)

```
User Query ──> Source Selection ──> Query Distribution ──> Result Retrieval ──> Result Merging ──> Unified List
```

1. **User Query:** User submits a search query through one unified search bar.
2. **Source Selection:** System identifies which subset of available databases is most relevant.
3. **Query Distribution (Routing):** Query is translated/dispatched to the selected independent sources.
4. **Result Retrieval:** Each selected database executes local retrieval and returns its ranked hits.
5. **Result Merging (Rank Aggregation):** Returned results are normalized, deduplicated, re-ranked, and displayed as one list.

---

## 3. Source Selection

If a system connects to $100+$ databases, querying every single one wastes bandwidth, increases latency, and returns noisy off-topic results. **Source Selection** chooses only the most promising databases for the query.

**Example:** User searches `"Neural Networks"`:

| Database | Estimated Relevance | Selected? |
| :--- | :---: | :---: |
| Computer Science | Very High | **Yes** |
| Mathematics | High | **Yes** |
| Electronics | Medium | Optional |
| Sports | Very Low | **No** |

---

## 4. Key Techniques in Federated Search

| Technique | Explanation |
| :--- | :--- |
| **Database Selection** | Chooses the top-$k$ most relevant sources for the query |
| **Query Routing** | Translates and dispatches queries to selected source schemas |
| **Collection Statistics** | Uses term frequencies / sample summaries from each DB to estimate relevance |
| **Result Merging** | Combines heterogeneous result lists into one normalized ranking |
| **Rank Aggregation** | Fuses rankings from multiple sources (e.g., Reciprocal Rank Fusion) |

---

## 5. Federated Search vs. Traditional Search

| Feature | **Federated Search** | **Traditional Centralized Search** |
| :--- | :--- | :--- |
| **Data Location** | Remains **distributed** across independent sources | Crawled and stored in **one centralized index** |
| **Source Selection** | **Required** (must pick relevant databases) | Not needed (queries its own single index) |
| **Result Merging** | **Required** (merges & normalizes multiple lists) | Returns results directly from one unified ranking |
| **Freshness & Access** | Queries live private/external repositories directly | Depends on crawl/index refresh frequency |

---

## 6. Real-World Applications

- **Library Portals:** Searching books, journals, and thesis repositories across multiple universities simultaneously.
- **Travel Aggregators:** Querying multiple airline and hotel providers in real time for one unified itinerary list.
- **Enterprise Search:** Searching across Slack, Google Drive, Jira, and Confluence from one company search box.
- **Scholarly Search:** Aggregating research papers across multiple publishers and repositories.

---

## 7. Quick Revision Sheet

- **Federated Search:** One query $\to$ multiple independent sources $\to$ unified merged list.
- **Source Selection:** Picks only relevant databases to cut latency and cost.
- **Workflow:** `Query -> Source Selection -> Query Distribution -> Retrieval -> Result Merging`.

---

## 8. Practice Questions (With Answers)

1. **Conceptual: What is Federated Search? Explain with a real-world example.**  
   *Answer:* A retrieval approach where one search interface sends a query to multiple independent distributed sources and merges their outputs into one ranked list—for example, an enterprise search bar querying Jira, Confluence, and Google Drive simultaneously.

2. **Conceptual: Why is Source Selection necessary instead of searching all databases?**  
   *Answer:* Querying every database increases network latency, server load, and noise from irrelevant collections; Source Selection routes the query only to high-relevance databases.

3. **Conceptual: Differentiate Federated Search and Traditional Search (any two points).**  
   *Answer:* (1) Federated Search queries distributed independent sources in real time, whereas Traditional Search queries a single centralized index; (2) Federated Search requires **Source Selection** and **Result Merging**, whereas Traditional Search does not.

4. **Practical:**  
   **Given DB1 – Medical ($95\%$), DB2 – Sports ($10\%$), DB3 – Computer Science ($85\%$), DB4 – Entertainment ($15\%$), user searches `"Artificial Intelligence in Healthcare"`:**
   - **Which two databases should be selected?** **DB1 – Medical ($95\%$)** and **DB3 – Computer Science ($85\%$)**.
   - **What happens after source selection?** **Query Distribution** routes the query to DB1 and DB3, which execute local **Result Retrieval**.
   - **Final step before showing results:** **Result Merging / Rank Aggregation** combines and ranks both lists into one unified output.
