# Domain Glossary — Digital Personal Loan Improvement Program

| Document Metadata | Details |
| :--- | :--- |
| **Organization** | Deccan Retail Bank (Simulated) |
| **Program** | Digital Personal Loan Improvement Program |
| **Artifact ID** | BA-001 |
| **Version** | 1.0 |
| **Status** | Draft — Baseline |
| **Last Updated** | December 11, 2026 |

---

## 1. Purpose
This glossary establishes a shared vocabulary across Business, Operations, Data Analytics, and Core Banking IT teams for the Digital Personal Loan Improvement Program. Standardized definitions ensure consistent KPI tracking, requirement documentation, and stakeholder reporting.

---

## 2. Lending & Risk Terminology

| Term | Acronym | Plain-Language Definition | Program Relevance |
| :--- | :--- | :--- | :--- |
| **Know Your Customer** | KYC | Verifying a customer's identity and address through Officially Valid Documents like Aadhaar, PAN, Driving Licence, or Passport, as required under RBI guidelines. The digital flow uses selfie and Aadhaar authentication; if verification fails or is unclear, the case routes to a human agent for manual review. | Primary friction point in the digital onboarding funnel; high manual review routing drives drop-offs and queue delays. |
| **Anti-Money Laundering** | AML | A continuous monitoring system used by banks to detect and investigate suspicious financial activities, such as transferring illegal funds across accounts or countries. While KYC is the front-door identity check, AML is ongoing surveillance for suspicious activity. | Mandatory regulatory check that must remain intact during onboarding speed improvements. |
| **Credit Information Bureau (India) Limited** | CIBIL Score | A 3-digit credit score ranging from 300 to 900, where a higher score reflects stronger repayment history and credit discipline. Lenders generally treat 750 and above as a strong score. | Primary input used by the underwriting engine to assess borrower creditworthiness. |
| **Underwriting** | — | The stage where the credit risk decision is taken. The bank reviews existing debt, income, and CIBIL score to decide whether to approve the loan, how much to sanction, and at what interest rate. | Distinguishes fast Straight-Through Processing (STP) approvals from slower manual credit reviews. |
| **Equated Monthly Instalment** | EMI | A fixed monthly payment made by the borrower that covers both loan principal and interest across the loan tenure. | Core repayment commitment calculated during offer generation and disclosed in the Key Fact Statement. |
| **Disbursement** | — | The final step where the customer receives funds—after loan approval and agreement signing, the bank transfers the sanctioned amount directly into the customer's bank account. | Marks the completion of the lending lifecycle and end point for Turnaround Time (TAT) measurement. |
| **Turnaround Time** | TAT | The total elapsed time taken to complete a process from start to finish. | Tracked at two levels: **end-to-end TAT** (application start to payout) and **disbursement TAT** (approval to payout, currently ~6 days vs. ~2 days for peer digital lenders). |
| **Drop-Off Rate** | — | A KPI measuring the percentage of customers who start an application but abandon it midway. For example, if 100 applicants start and 55 finish, the remaining 45 left midway—giving a 45% drop-off rate. | Primary funnel leakage metric (~45% baseline) targeted for reduction in Phase 1–3. |
| **Non-Performing Asset** | NPA | A loan where the borrower has stopped repaying EMIs for more than 90 days. | Guardrail metric monitored closely to ensure faster loan approvals do not increase credit defaults. |

---

## 3. Operations & IT Service Management (ITSM) Terminology

| Term | Acronym | Plain-Language Definition | Program Relevance |
| :--- | :--- | :--- | :--- |
| **Service Level Agreement** | SLA | The committed time limit to resolve an operational task or IT incident—for example, resolving a priority production issue within 4 hours. Crossing that window is recorded as an SLA breach. | Tracks operational discipline across manual KYC review queues and core banking L3 incident resolution. |
| **Mean Time to Resolution** | MTTR | The average time taken by support teams to diagnose and resolve an incident from the moment it is reported. | Measures L3 recovery efficiency when overnight core banking or integration jobs fail. |
| **Batch Job** | — | A scheduled automated program that processes records in bulk overnight rather than one by one in real time. | Core banking relies on End-of-Day (EOD) batch jobs to book approved loans and trigger bulk NEFT/IMPS payouts; batch failures delay disbursements until the next cycle. |

---

## 4. Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | Dec 11, 2026 | Kalyan Thota | Initial baseline domain glossary covering BFSI lending and ITSM terms. |