# Topic 9: Introduction to Fair Ranking

---

## 1. What Is Ranking? (ELI5 Intuition)

When you search Google for *"Best computer science courses online"*, the engine doesn't dump results randomly—it orders them from most relevant (`1st`) to least relevant (`10th`).

| Rank | Search Result | Relevance Score |
| :---: | :--- | :---: |
| $1$ | Python Programming Course | $0.98$ |
| $2$ | Java Programming Course | $0.91$ |
| $3$ | Web Development Course | $0.85$ |
| $4$ | Cooking Course | $0.20$ |

**Ranking** is the process of ordering retrieved documents, products, or candidates by relevance to a user query.

---

## 2. What Is Fair Ranking?

Now imagine a job-search platform ranking applicants. Even when candidates from different colleges or demographics have identical qualifications, the algorithm consistently places one group at the top.

> **Exam Definition:**  
> **Fair Ranking** is the design of ranking algorithms that order retrieved items by relevance while ensuring individuals or protected groups are **not unfairly disadvantaged** in exposure, opportunity, or visibility.

---

## 3. Why Do We Need Fair Ranking?

- **Historical Bias Amplification:** If a company historically hired mostly male engineers, a model trained on past hiring logs learns to score male applicants higher—perpetuating discrimination.
- **Position Bias (Exposure Inequality):** Users overwhelmingly click only the top $1\text{--}3$ search results; unfair ranking starves qualified minorities of visibility.
- **Benefits:** Reduces discrimination, ensures equal opportunity, improves result diversity, and builds user trust and accountability.

---

## 4. How a Fair Ranking System Works (6-Step Pipeline)

```
User Query ──> Retrieve Candidates ──> Relevance Scoring ──> Fairness Audit ──> Fair Re-ranking ──> Final Ranked List
```

1. **Input:** User submits query (e.g., `"Find software engineers"`).
2. **Retrieve Candidates:** Fetch matching items from the index/database.
3. **Relevance Scoring:** Compute baseline scores based on skills and qualifications.
4. **Fairness Evaluation:** Check whether top positions disproportionately exclude or disadvantage protected groups.
5. **Re-ranking:** Adjust ordering using fairness constraints while preserving high relevance.
6. **Final Results:** Deliver balanced, relevant results to the user.

---

## 5. Relevance vs. Fairness Trade-Off

A ranking system balances two competing goals:
- **Relevance:** Put the highest-utility results first.
- **Fairness:** Prevent unjustified discrimination across groups/individuals.

| Candidate | Qualification Score | Group |
| :---: | :---: | :---: |
| `A` | $95$ | Group X |
| `B` | $92$ | Group X |
| `C` | $91$ | Group Y |
| `D` | $90$ | Group Y |

- **Pure Score Ranking:** `A, B, C, D` (Group X gets positions 1 & 2, receiving far more clicks/exposure).
- **Fairness-Aware Re-ranking:** May interleave `A (X), C (Y), B (X), D (Y)` to equalize top-position exposure with negligible relevance loss (`92` vs `91`).

*(Note: Fairness does **not** blindly mean forcing 50/50 quotas everywhere—the right fairness definition depends on domain context).*

---

## 6. Key Mathematical Concept (Completed)

Standard relevance ranking scores each item $d$ for query $q$:

$$
\text{Score}(d, q) = \text{Similarity}(d, q)
$$

A conceptual **fairness-aware ranking optimization** balances utility against unfairness using trade-off parameter $\lambda \ge 0$:

$$
\max \big(\text{Relevance} - \lambda \times \text{Unfairness}\big)
$$

- $\text{Relevance}$: Overall utility/quality of the ranked list (e.g., NDCG).
- $\text{Unfairness}$: Measured disparity in exposure or selection across groups.
- $\lambda$: Hyperparameter controlling how strongly fairness is weighted ($\lambda = 0$ recovers pure relevance).

---

## 7. Quick Revision Sheet

- **Ranking:** Ordering retrieved items by relevance score.
- **Fair Ranking:** Ordering items while preventing unjustified discrimination against groups or individuals.
- **Re-ranking:** Post-processing step adjusting raw scores to satisfy fairness constraints.
- **Core Objective:** Maximize $\text{Relevance} - \lambda \times \text{Unfairness}$.
- **Exam Rule:** Fairness $\neq$ blindly forcing equal numbers; it depends on merit, exposure, and context.

---

## 8. Practice Questions (With Answers)

### Conceptual Questions
1. **Define fair ranking. Why is it important in Information Retrieval?**  
   *Answer:* Ordering search results by relevance without unfairly disadvantaging protected groups or individuals—essential because top search positions receive most user attention (exposure bias), directly affecting jobs, opportunities, and visibility.
2. **Differentiate between relevance and fairness.**  
   *Answer:* **Relevance** measures how well an item matches the user's query intent; **fairness** ensures ranking exposure and treatment do not unjustly discriminate across groups or individuals.
3. **Explain how historical data can create unfair ranking results.**  
   *Answer:* Models trained on biased historical click/hiring logs learn past human prejudices as statistical patterns, automatically ranking historically favored groups higher even when qualifications are equal.

### Practical Question
**Given candidates: `A (98, X)`, `B (95, X)`, `C (94, Y)`, `D (92, Y)`, `E (89, X)`, `F (87, Y)`:**
- **Original ranking:** `A -> B -> C -> D -> E -> F`.
- **Top 4 group counts:** **$2$ from Group X** (`A, B`) and **$2$ from Group Y** (`C, D`).
- **How re-ranking helps when imbalanced:** If raw scores placed 3 or 4 from Group X at the top, re-ranking swaps/interleaves the highest-scoring Group Y candidate into the top 4 while minimizing relevance drop.
- **Does equal representation automatically guarantee fairness?** **No** — equal counts ignore underlying qualifications and position-exposure bias (e.g., placing both X candidates at Ranks 1–2 and both Y candidates at Ranks 3–4 still gives X far more clicks).
