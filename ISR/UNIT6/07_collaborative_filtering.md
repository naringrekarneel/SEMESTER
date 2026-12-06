# Topic 07: Collaborative Filtering

> **Topic 7 of 12** $\cdot$ **Module 3: Recommender Systems** $\cdot$ **High Exam & Interview Importance**

---

## 1. ELI5 — Simple Explanation

Imagine you and your friend have nearly identical movie tastes: you both loved *Avengers* and *Iron Man*. Your friend just watched *Spider-Man* and loved it. A recommender system suggests *Spider-Man* to you because **people who agreed with you in the past tend to agree with you in the future**.

> **Exam-Ready Definition:**  
> **Collaborative Filtering (CF)** is a recommendation technique that predicts a user's interests by analyzing preferences, ratings, or interaction histories across a community of users—without needing explicit item content descriptions.

---

## 2. How Collaborative Filtering Works

```
1. Collect User-Item Data  ──>  2. Compute User/Item Similarities  ──>  3. Predict Missing Ratings  ──>  4. Recommend Top Items
   (Ratings, clicks, buys)         (Cosine / Pearson / SVD)               (Weighted average)             (Highest predicted score)
```

---

## 3. Types of Collaborative Filtering

### A. Memory-Based CF
1. **User-Based CF:** Finds users similar to Target User $u$ and recommends items those neighbors liked (*"Users like you also liked..."*).
2. **Item-Based CF:** Finds items similar to those Target User $u$ already liked based on co-interaction patterns (*"People who bought Laptop also bought Wireless Mouse"*).

| Feature | **User-Based CF** | **Item-Based CF** |
| :--- | :--- | :--- |
| **Similarity Computed Between** | Users | Items |
| **Core Idea** | Find similar users $\to$ recommend their liked items | Find similar items $\to$ recommend related items |
| **Stability & Scalability** | User tastes shift quickly; harder at millions of users | **More stable** (item-to-item relationships change slowly; used by Amazon) |

### B. Model-Based CF (Matrix Factorization / SVD)
Decomposes the sparse User–Item matrix $R \in \mathbb{R}^{m \times n}$ into two low-rank latent factor matrices:

$$
R \approx P Q^T, \qquad P \in \mathbb{R}^{m \times k},\; Q \in \mathbb{R}^{n \times k}
$$

*(Each user and item is represented by $k$ hidden preference dimensions, e.g., action vs romance).*

---

## 4. User–Item Rating Matrix

| User | Avengers | Iron Man | Spider-Man |
| :---: | :---: | :---: | :---: |
| **A** | $5$ | $5$ | **`?`** |
| **B** | $5$ | $4$ | $5$ |
| **C** | $1$ | $2$ | $1$ |

*(Note: `?` denotes a **missing/unseen rating**, NOT a zero rating!).*

---

## 5. Key Mathematical Formulas (Completed)

### 1. Cosine Similarity
Measures similarity between two rating vectors $u$ and $v$ over commonly rated items $I_{uv}$:

$$
\text{sim}(u, v) = \frac{\sum_{i \in I_{uv}} r_{ui}\, r_{vi}}{\sqrt{\sum_{i \in I_{uv}} r_{ui}^2}\,\sqrt{\sum_{i \in I_{uv}} r_{vi}^2}}
$$

### 2. Rating Prediction Formula
Predicts User $u$'s rating for unseen Item $i$ using top-$k$ neighbors $N(u)$:

$$
\hat{r}_{ui} = \frac{\sum_{v \in N(u)} \text{sim}(u, v) \cdot r_{vi}}{\sum_{v \in N(u)} |\text{sim}(u, v)|}
$$

---

## 6. Worked Numerical Example

Using the table in Section 4, compute Cosine Similarity between **User A** (`[5, 5]`) and **User B** (`[5, 4]`) on (*Avengers*, *Iron Man*):

$$
\text{sim}(A, B) = \frac{(5)(5) + (5)(4)}{\sqrt{5^2 + 5^2}\,\sqrt{5^2 + 4^2}} = \frac{25 + 20}{\sqrt{50}\,\sqrt{41}} = \frac{45}{7.071 \times 6.403} \approx \boxed{0.994}
$$

Since $\text{sim}(A, B) \approx 0.994$ (near $1.0$), User B is an extremely close neighbor—so predicting User A's rating for *Spider-Man* from User B gives $\approx \mathbf{5.0}$, and *Spider-Man* is recommended!

---

## 7. Major Challenges in Collaborative Filtering (Exam Classics!)

1. **Cold Start Problem:** Cannot recommend to a **brand-new user** (no history) or recommend a **brand-new item** (no ratings yet). *(Solved via Hybrid Filtering in Topic 08!).*
2. **Data Sparsity:** Real platforms (Netflix/Amazon) have millions of items; most users rate $< 1\%$, leaving $99\%+$ of the matrix empty (`?`).
3. **Scalability:** Computing pairwise similarities across millions of users/items is expensive.
4. **Popularity Bias:** Frequently rated blockbusters dominate recommendations while niche items get ignored.

---

## 8. Quick Revision Sheet

- **Collaborative Filtering:** Recommends items based on **user-item interaction patterns** (no item metadata needed).
- **User-Based CF** vs **Item-Based CF** (Item-based is more stable at scale).
- **Model-Based CF:** Matrix Factorization ($R \approx P Q^T$).
- **Top Limitations:** **Cold Start Problem** and **Data Sparsity**.

---

## 9. Practice Questions (With Answers)

1. **What is Collaborative Filtering, and what core assumption does it rely on?**  
   *Answer:* Predicting user preferences from community interaction data, assuming that users who agreed in the past will agree in the future.

2. **Why is Item-Based CF often preferred over User-Based CF in large e-commerce platforms?**  
   *Answer:* Item-to-item relationships remain far more stable over time than individual user tastes, allowing similarity matrices to be precomputed offline efficiently.

3. **Explain the Cold Start Problem in Collaborative Filtering.**  
   *Answer:* When a new user joins with zero interaction history or a new item is added with zero ratings, CF has no overlap data to compute similarities or make recommendations.

4. **Practical Calculation:**  
   **Given User X rated `[4, 0]` and User Y rated `[3, 4]` on two common items (both rated), compute their Cosine Similarity.**

$$
\text{sim}(X, Y) = \frac{(4)(3) + (0)(4)}{\sqrt{4^2 + 0^2}\,\sqrt{3^2 + 4^2}} = \frac{12}{4 \times 5} = \frac{12}{20} = \boxed{0.60}
$$
