# Topic 08: Hybrid Filtering

> **Topic 8 of 12** $\cdot$ **Module 3: Recommender Systems** $\cdot$ **10-Mark Exam Favorite**

---

## 1. ELI5 — Simple Explanation

Suppose Netflix wants to recommend your next movie using two separate engines:
- **Content-Based Filtering:** Suggests sci-fi movies similar to ones you already watched.
- **Collaborative Filtering:** Suggests action-comedies enjoyed by users with similar watch histories.

**Hybrid Filtering** combines **two or more recommendation techniques** into one unified engine—getting the best of both worlds (higher accuracy, better diversity, and fewer cold-start blind spots).

> **Exam-Ready Definition:**  
> **Hybrid Filtering** is a recommendation strategy that integrates two or more recommendation techniques (most commonly Content-Based + Collaborative Filtering) to overcome individual limitations and deliver more accurate, diverse, and personalized recommendations.

---

## 2. Working Architecture of Hybrid Filtering

```
                 ┌──> [ Content-Based Engine ] ──┐
User & Item Data ┤                               ├──> [ Hybrid Combiner ] ──> Top-K Recommendations
                 └──> [ Collaborative Engine ] ──┘
```

---

## 3. Five Major Types of Hybrid Filtering (Must-Know!)

### 1. Weighted Hybrid
Combines numerical prediction scores from multiple recommenders using learned or tuned weights:

$$
S = w_1 S_1 + w_2 S_2
$$

**Worked Example:** Content-based score $S_1 = 0.8$ ($w_1 = 0.4$), Collaborative score $S_2 = 0.6$ ($w_2 = 0.6$):

$$
S = (0.4 \times 0.8) + (0.6 \times 0.6) = 0.32 + 0.36 = \boxed{0.68}
$$

### 2. Switching Hybrid
Dynamically switches between algorithms depending on user/item conditions:
- *New user (cold start)* $\to$ Content-based or popularity-based recommendations.
- *Active user with rich history* $\to$ Collaborative filtering.

### 3. Mixed Hybrid
Runs multiple recommenders independently and merges their output lists side-by-side on the same screen (e.g., Amazon showing *"Similar to your purchases"* alongside *"Customers also bought"*).

### 4. Feature Combination Hybrid
Feeds features extracted by one method (e.g., content-based genre/director tags) directly as input features into another model (e.g., a collaborative neural recommender).

### 5. Cascade Hybrid
A multi-stage pipeline where System 1 generates an initial candidate pool and System 2 refines/reranks it:
- *Stage 1:* Content-based retrieves $100$ matching movies.
- *Stage 2:* Collaborative filtering reranks them down to the **Top $10$**.

---

## 4. Comparison of Hybrid Approaches

| Hybrid Type | Core Mechanism |
| :--- | :--- |
| **Weighted** | Combines numerical scores ($w_1 S_1 + w_2 S_2$) |
| **Switching** | Picks one recommender based on context/cold-start conditions |
| **Mixed** | Displays combined lists from multiple engines together |
| **Feature Combination** | Uses features from one method inside another model |
| **Cascade** | One system generates candidates; the second refines/reranks |

---

## 5. Content-Based vs. Collaborative vs. Hybrid

| Feature | **Content-Based** | **Collaborative** | **Hybrid** |
| :--- | :---: | :---: | :---: |
| **Uses Item Metadata?** | Yes | Not necessarily | **Yes** |
| **Uses Other Users' Behavior?** | No | Yes | **Yes** |
| **Cold-Start Handling** | Handles new items; weak on new users | Weak on both new users & items | **Significantly reduces cold start** |
| **Implementation Complexity** | Moderate | Moderate–High | **Highest** |

---

## 6. Real-World Applications, Advantages & Limitations

- **Real-World Systems:** **Netflix** (genre/cast metadata + viewing-history CF), **Amazon** (product attributes + co-purchase CF), **YouTube** (video tags/embeddings + watch-history signals).

| Advantages | Limitations |
| :--- | :--- |
| Higher accuracy & better diversity | More complex architecture & maintenance |
| Mitigates cold-start & sparsity | Higher training & serving compute cost |
| Combines complementary signals cleanly | Requires tuning combination weights/thresholds |

---

## 7. Quick Revision Sheet

- **Hybrid Filtering** = Combining $\ge 2$ recommendation methods (e.g., Content-Based + CF).
- **5 Types:** **Weighted** (scores), **Switching** (conditions), **Mixed** (lists), **Feature Combination** (features), **Cascade** (candidate gen $\to$ rerank).
- **Exam Blueprint (10 Marks):** Definition $\to$ Need $\to$ Diagram $\to$ 5 Types $\to$ Comparison Table $\to$ Apps + Pros/Cons.

---

## 8. Practice Questions (With Answers)

1. **What is hybrid filtering, and why is it required?**  
   *Answer:* Combining two or more recommendation techniques (like Content-Based and Collaborative Filtering) to overcome individual weaknesses such as cold start, data sparsity, and narrow/repetitive suggestions.

2. **Differentiate between weighted hybrid and switching hybrid.**  
   *Answer:* **Weighted hybrid** always runs multiple recommenders and blends their numerical scores ($w_1 S_1 + w_2 S_2$); **switching hybrid** selects *only one* recommender at a time based on conditions (e.g., switching from popularity/content to CF once a user has enough history).

3. **Explain cascade hybrid with an example.**  
   *Answer:* A two-stage refinement pipeline where the first recommender generates a broad candidate list (e.g., $100$ relevant movies) and the second recommender reranks/filters them down to the final top $10$.

4. **Practical Question: An online shopping system first finds $50$ products using content-based filtering and then uses collaborative filtering to rank the best $10$ products. Identify the hybrid approach and explain why.**  
   *Answer:* **Cascade Hybrid** — because the first model (content-based) acts as a coarse candidate generator ($50$ items), and the second model (collaborative filtering) refines and reranks those candidates down to the final top $10$.
