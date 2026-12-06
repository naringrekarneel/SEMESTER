# Topic 8: Privacy-aware Search & Anonymization

---

## 1. What Is Privacy-aware Search? (ELI5 Intuition)

Imagine searching Google: *"Best hospitals near me for diabetes treatment."*  
The search engine receives not only your query text, but potentially your **location**, **IP address**, and **long-term search history**—which together can reveal deeply personal medical, financial, or safety details.

> **Exam Definition:**  
> **Privacy-aware Search** is the design of Information Retrieval (IR) systems that deliver accurate, relevant search results while protecting user identity, sensitive query intent, and personal data.

---

## 2. Why Privacy Matters in Information Retrieval

User queries frequently expose highly sensitive personal information:

| Search Query Example | Privacy Risk |
| :--- | :--- |
| *"Symptoms of HIV"* | Sensitive medical / health condition |
| *"How to escape domestic violence"* | Personal safety risk |
| *"Bank account recovery"* | Financial vulnerability |
| *"My home address"* | Direct Personally Identifiable Information (PII) |
| *"Nearby political organizations"* | Sensitive political beliefs |

### Five Major Privacy Threats in Search Engines
1. **Identity Disclosure:** Linking search logs back to a real person's identity.
2. **Query Disclosure:** Exposing sensitive raw search queries publicly or to third parties.
3. **Location Tracking:** Inferring home/work addresses and daily movement from GPS/IP logs.
4. **Search History Profiling:** Building detailed behavioral profiles from accumulated queries.
5. **Data Leakage:** Unauthorized exposure of stored user search logs (breaches or poorly anonymized releases, e.g., the 2006 AOL search log leak).

---

## 3. What Is Anonymization? & PII

Suppose $100$ students submit course feedback. Replacing `"Rahul - Poor teaching"` with `"Student 1 - Poor teaching"` hides names—that is basic **anonymization**.

> **Exam Definition:**  
> **Anonymization** is the irreversible process of removing or modifying **Personally Identifiable Information (PII)** so that individuals cannot be readily identified from released data.

### Direct vs. Indirect Identifiers (Quasi-Identifiers)

| Direct Identifiers | Indirect Identifiers (Quasi-Identifiers) |
| :--- | :--- |
| Full Name | Age / Age Bracket |
| Phone Number | Gender |
| Email Address | ZIP / PIN Code |
| Aadhaar / SSN | Date of Birth |
| IP Address | City / Location Patterns |

> **Critical Exam Warning:** Removing names alone does **not** guarantee anonymity! Combining indirect identifiers (e.g., `Age + Gender + ZIP Code`) can uniquely re-identify individuals.

---

## 4. Five Core Anonymization Techniques (Exam Classics!)

| Technique | How It Works | Example |
| :--- | :--- | :--- |
| **1. Data Masking** | Hides sensitive characters with placeholders (`X`, `*`) | `9876543210` $\longrightarrow$ `XXXXXX3210` |
| **2. Generalization** | Replaces exact values with broader ranges/categories | Age `21` $\longrightarrow$ `20–25` |
| **3. Suppression** | Completely removes/deletes sensitive attributes | `Name = Rahul` $\longrightarrow$ `[Removed]` |
| **4. Pseudonymization** | Replaces real IDs with artificial tokens (`User_101`) | `Neel -> User_101`, `Rahul -> User_102` *(reversible if lookup table exists!)* |
| **5. Differential Privacy** | Adds calibrated mathematical noise to query results/data | Protects individual presence while preserving aggregate statistics |

> **Key Distinction:** **Pseudonymization $\neq$ Anonymization**—pseudonymized data can still be re-identified using mapping tables or auxiliary data.

---

## 5. How Privacy-aware Search Works

```
User Query ──> Query Processing ──> Anonymization / PII Scrubbing ──> Search Index ──> Result Retrieval ──> User
```

1. **User Submits Query:** Enters search request.
2. **Query Processing:** Detects potential PII or sensitive attributes.
3. **Anonymization:** Strips, masks, or generalizes identifying metadata (IP, location, name).
4. **Search Execution & Retrieval:** Processes protected query against the document index.
5. **Result Delivery:** Returns relevant ranked results without logging raw identity.

*(Advanced systems also employ **Private Information Retrieval (PIR)**, **Encrypted Search**, or **On-device local processing**).*

---

## 6. Quick Revision Sheet

- **Privacy-aware Search:** Balances retrieval relevance with user privacy protection.
- **PII:** Direct (Name, Phone, Aadhaar, IP) + Indirect (Age, ZIP, Gender).
- **Anonymization Techniques:** Masking (`XXXXXX3210`), Generalization (`20–25`), Suppression (`Removed`), Pseudonymization (`User_101`), Differential Privacy (mathematical noise).
- **Exam Rule:** Removing direct identifiers alone is insufficient; **Pseudonymization is reversible**, whereas true anonymization is not.

---

## 7. Practice Questions (With Answers)

### Conceptual Questions
1. **What is privacy-aware search, and why is it important in Information Retrieval?**  
   *Answer:* Designing search systems that return relevant results while protecting user identity and sensitive query data—essential because search queries frequently reveal private health, financial, location, and personal safety details.
2. **What is the difference between anonymization and pseudonymization?**  
   *Answer:* **Anonymization** irreversibly removes/transforms identifying information so individuals cannot be re-identified; **pseudonymization** swaps real IDs for artificial tokens (`User_101`) and can still be reversed using mapping tables or auxiliary data.
3. **Explain any three privacy threats in search engines.**  
   *Answer:* (1) **Identity Disclosure** (linking logs to a real person), (2) **Search History Profiling** (building behavioral profiles from past queries), and (3) **Location Tracking** (inferring home/work from IP/GPS).

### Practical Question (Q4)
**Apply Data Masking on phone numbers, Generalization on age (`20–25`), and Suppression on names to the college database:**

| Name (Suppressed) | Age (Generalized) | City | Phone (Masked) |
| :--- | :---: | :--- | :--- |
| `[Removed]` | `20–25` | Mumbai | `XXXXXX3210` |
| `[Removed]` | `20–25` | Pune | `XXXXXX2109` |
| `[Removed]` | `20–25` | Mumbai | `XXXXXX1098` |
