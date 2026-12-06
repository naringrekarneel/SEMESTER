# Topic 10: Bias & Fairness in Search and Ranking

> **Topic 10 of 12** $\cdot$ **Module 4: Ethics & Responsible AI in IR** $\cdot$ **10-Mark Exam Favorite**

---

## 1. ELI5 — Simple Explanation

Suppose you search *"Best engineering colleges in India"*, and the engine only shows famous private universities while hiding equally strong smaller colleges—or a job portal ranks male candidates above equally qualified female candidates.

- **Bias in Search & Ranking:** Occurs when a search or recommendation system systematically favors or disadvantages certain users, items, or groups, producing unfair or skewed outcomes.
- **Fairness:** Ensures similar users or equally qualified items receive equitable treatment and exposure without unjustified discrimination.

---

## 2. Five Major Types of Bias in Search & Ranking

| Bias Type | Root Cause | Concrete Example |
| :--- | :--- | :--- |
| **1. Data Bias** | Incomplete, imbalanced, or historically skewed training data | Hiring model trained on male-dominated historical hires favors male applicants |
| **2. Popularity Bias** | Rich-get-richer feedback loop favoring already popular items | YouTube repeatedly promotes viral creators while new creators get zero exposure |
| **3. Position Bias** | Users disproportionately click top-ranked positions regardless of true quality | Top link gets clicked simply for being #1 $\to$ system mistakes click for higher relevance |
| **4. Algorithmic Bias** | Ranking objective, feature weighting, or model logic creates unfair disparities | Recruitment model penalizes non-traditional resume formats |
| **5. Representation Bias** | Certain demographics or viewpoints are missing from top results | Searching `"successful entrepreneurs"` shows only one demographic group |

---

## 3. How Bias Propagates in Search Systems

```
Biased Historical Data ──> Ranking Model Learns Skewed Patterns ──> Biased Top Results ──> Skewed User Clicks (Feedback Loop)
```

---

## 4. Fairness Principles & Debiasing Techniques

### Five Core Fairness Principles
1. **Equal Opportunity:** Equally qualified candidates/items deserve equal chance of top visibility.
2. **Non-Discrimination:** No unjustified penalty based on protected or irrelevant attributes.
3. **Representation:** Diverse relevant perspectives and groups are fairly represented.
4. **Transparency:** Clear understanding of how ranking signals work.
5. **Accountability:** Continuous monitoring and correction of unfair ranking outcomes.

### Five Techniques to Reduce Bias
1. **Balanced & Representative Training Data:** Audit and balance datasets across groups.
2. **Fair Ranking / Re-ranking Algorithms:** Apply exposure-fairness constraints (e.g., $\max(\text{Relevance} - \lambda \cdot \text{Unfairness})$).
3. **Regular Bias Auditing:** Measure subgroup exposure and click parity continuously.
4. **Diversity-Aware Ranking:** Ensure multiple valid viewpoints or lesser-known items appear in top results.
5. **Human Oversight (HITL):** Keep human reviewers in high-stakes domains like hiring, admissions, and healthcare.

---

## 5. Real-World Applications & Challenges

| Domain | Potential Bias | Fairness Mitigation |
| :--- | :--- | :--- |
| **Job Portals** | Demographic / college prestige skew | Subgroup ranking audits + blind feature screening |
| **E-Commerce** | Big brands dominate page 1 | Boost relevant niche / emerging sellers |
| **News & Search** | One-sided political/topic echo | Diversity-aware re-ranking |

**Key Challenges:** Defining a single universal fairness metric (different fairness criteria can mathematically conflict), detecting subtle proxy biases in huge logs, and balancing relevance vs. fairness.

---

## 6. Exam-Ready 10-Mark Answer Blueprint

1. Definition of **Bias** and **Fairness**
2. **Five Types of Bias** (Data, Popularity, Position, Algorithmic, Representation) with examples
3. **Bias Propagation Flowchart**
4. **Five Techniques to Reduce Bias**
5. **Real-World Applications + Challenges + Conclusion**

---

## 7. Quick Revision Sheet

- **Data Bias:** Skewed training data $\cdot$ **Popularity Bias:** Over-promoting famous items $\cdot$ **Position Bias:** Top slots get clicks regardless of merit.
- **Fairness $\neq$ identical outputs:** Means avoiding unjustified disadvantages in context.
- **Mitigations:** Balanced data, diversity-aware re-ranking, regular bias audits, and human oversight.

---

## 8. Practice Questions (With Answers)

1. **Define bias in search and ranking systems.**  
   *Answer:* Systematic, unjustified favoring or disadvantaging of specific users, items, or groups by a search/recommendation algorithm, leading to unfair exposure or outcomes.

2. **Differentiate between data bias and popularity bias.**  
   *Answer:* **Data bias** arises from unrepresentative or historically skewed training datasets; **popularity bias** arises when feedback loops over-expose already popular items at the expense of equally relevant lesser-known items.

3. **Explain any three techniques used to improve fairness.**  
   *Answer:* (1) **Balanced training data**, (2) **Fair / diversity-aware re-ranking algorithms**, and (3) **Regular bias auditing & human oversight**.

4. **Practical Question: A job portal consistently displays candidates from one college at the top, even when candidates from other colleges have similar qualifications. Identify the possible bias and suggest two ways to reduce it.**  
   *Answer:* This exhibits **Data Bias / Algorithmic Bias** (over-weighting college prestige from historical hiring data). Two mitigations: (1) **Remove or down-weight college-name proxy features** during scoring so ranking relies on skills/qualifications; (2) Apply **fairness-aware re-ranking & regular subgroup audits** across institutions.
