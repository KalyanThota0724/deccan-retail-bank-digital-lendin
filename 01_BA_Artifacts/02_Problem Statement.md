# Problem Statement — Digital Personal Loan Onboarding

| Document Metadata | Details |
| :--- | :--- |
| **Organization** | Deccan Retail Bank (Simulated) |
| **Program** | Digital Personal Loan Improvement Program |
| **Artifact ID** | BA-002 |
| **Version** | 1.0 |
| **Status** | Draft — Baseline |
| **Author** | Kalyan Thota |
| **Last Updated** | December 11, 2026 |

---

## 1. Context
Deccan Retail Bank offers personal loans to retail customers through its mobile app. This project covers the digital journey only, from the moment a customer starts an application to the moment the money reaches their account. The journey includes identity verification (KYC), a credit check, underwriting, and loan booking in the core banking system.

---

## 2. Current State
In Q2, an average of **40,000** customers started a personal loan application each month, and **22,000 (55%)** completed it. The remaining **18,000 (45%)** abandoned the process partway, mostly around the KYC and document upload steps. 

For customers who complete the journey and get approved, the median turnaround time (TAT) from submitted application to money received is **6 days**, whereas competitors typically take about **2 days** *(Source: Q2 Digital Lending Report; figures are illustrative assumptions for this simulation)*.

---

## 3. Business Impact
* **Missed Revenue Opportunity:** If half of the 18,000 monthly drop-offs would have qualified for a loan, that represents roughly **9,000 lost loans per month**. At an assumed lifetime net interest income of **₹9,000 per loan**, the bank is missing approximately **₹8.1 crore** in income every month.
* **Customer Attrition:** Slow disbursement pushes borrowers with immediate funding needs toward faster competing lenders.
* **Operational Overhead & SLA Breaches:** Manual KYC review backlogs and overnight batch failures drive high operational rework, missed service targets, and rising customer complaints.

---

## 4. Suspected Drivers (Hypotheses to Validate)
*Note: The drivers below are working hypotheses, not proven conclusions, and will be tested using application funnel data and production incident logs during Phase 2 (Data Analysis).*

* **Application Drop-Offs:** Selfie and document verification failures during digital KYC, alongside friction at the document upload step.
* **Slow Disbursement TAT:** A backlog of applications waiting for manual KYC review, combined with overnight core banking batch jobs that fail or miss processing cutoffs and delay loan booking.

---

## 5. Desired Outcome (Proposed Targets)
Within six months of go-live (pending sponsor sign-off):
1. Raise the application completion rate from **55% to 70%**.
2. Reduce the median TAT from submitted application to disbursement from **6 days to 3 days or less**, moving toward the **2-day** market benchmark.
3. Achieve these gains **without weakening KYC or credit controls**, and **without raising the Non-Performing Asset (NPA) rate** above its current baseline.

---

## 6. Project Scope

| In Scope | Out of Scope |
| :--- | :--- |
| Personal loans applied for through the mobile app | Other retail products (home loans, vehicle loans, credit cards) |
| End-to-end digital journey from application start to disbursement | Loans originated through physical branches or relationship managers |
| Digital and manual KYC verification workflows | Changes to credit policy or underwriting risk thresholds |
| Credit bureau check and underwriting handoff | Collections and post-disbursement loan servicing |
| Loan booking via the core banking batch process and batch incident handling | Replacing the core banking platform |

---

## 7. Key Assumptions (Illustrative Baseline)
* **Monthly Volume:** 40,000 applications started per month; 55% completion rate (22,000 completed; 18,000 dropped).
* **Qualification Rate on Drop-Offs:** 50% of abandoned applications (~9,000/month) would have met credit eligibility criteria.
* **Unit Economics:** Lifetime net interest income of ₹9,000 per disbursed personal loan.
* **TAT Benchmark:** Baseline median TAT of 6 days measured from submitted application to funds credited, compared against a ~2-day peer benchmark.

---

## 8. Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | Dec 11, 2026 | Kalyan Thota | Initial baseline Problem Statement approved for Business Case development. |