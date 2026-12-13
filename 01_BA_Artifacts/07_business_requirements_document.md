# Business Requirements Document (BRD) — Digital Personal Loan Onboarding

| Document Metadata | Details |
| :--- | :--- |
| **Organization** | Deccan Retail Bank (Simulated) |
| **Program** | Digital Personal Loan Improvement Program |
| **Artifact ID** | BA-007 |
| **Version / Status** | 1.1 / Updated & Aligned to Day 2–3 Artifacts |
| **Author** | Kalyan Thota, Business Analyst |
| **Sponsor** | Head of Retail Lending |
| **Approvers** | Head of Retail Lending, Head of Credit Risk, Head of Compliance, Head of Banking Operations, Head of Technology |
| **Related Documents** | Problem Statement (`02_problem_statement.md`), Business Case (`03_business_case_v1.md`), Stakeholder Map & RACI (`04_stakeholder_map_and_raci.md`), Interviews & Requirements Log (`05_interviews_and_requirements_log.md`), Process Maps & Gap Analysis (`06_process_maps_and_gap_analysis.md`) |
| **Last Updated** | December 13, 2026 |

---

## 1. Document Purpose & Background
This Business Requirements Document (BRD) defines the functional, non-functional, regulatory, and reporting requirements for Deccan Retail Bank’s **Digital Personal Loan Improvement Program**. 

Currently, only **55%** (~22,000) of the ~40,000 monthly mobile loan applicants complete their applications, and approved borrowers wait a median of **6 days** for disbursement (versus ~2 days at peer digital banks). This BRD translates the approved Business Case (Option C), Stakeholder Interviews (`05_interviews_and_requirements_log.md`), and Gap Analysis (`06_process_maps_and_gap_analysis.md`) into testable requirements aimed at lifting completion to **70%** and cutting median disbursement turnaround time (TAT) to **3 days or less** within six months of launch—without altering credit policy or weakening RBI compliance controls.

---

## 2. Business Objectives & Guardrails

| Objective ID | Objective Statement | Target Metric | Accountable Owner (RACI) |
| :--- | :--- | :--- | :--- |
| **OBJ-01** | Reduce mid-funnel customer abandonment during onboarding and KYC. | Increase completion rate from **55% to 70%**. | Head of Retail Lending |
| **OBJ-02** | Accelerate post-approval loan booking and fund transfer. | Reduce median TAT (submitted application to disbursement) from **6 days to ≤ 3 days**. | Head of Technology / Head of Operations |
| **OBJ-03** | Eliminate avoidable manual KYC rework and enforce queue SLAs. | Resolve ≥ 90% of manual KYC cases within a **4-hour SLA**. | Head of Banking Operations |
| **OBJ-04** | Stabilize core banking loan booking and reduce incident recovery time. | Reduce batch booking failures and bring incident MTTR under **2 hours**. | Head of Technology |
| **OBJ-05** | Maintain strict credit quality and regulatory compliance. | **Zero increase** in channel NPA rate; full RBI KYC/KFS compliance. | Head of Credit Risk / Head of Compliance |

---

## 3. Scope Summary

* **In Scope:** Mobile app loan onboarding journey (application start through e-Sign/e-NACH), automated and manual KYC workflows, pre-booking payload validation, intraday core banking loan booking batches, L3 batch alerting/rerun workflows, and executive/operational KPI reporting.
* **Out of Scope (`REQ-011`):** Home loans, vehicle loans, credit cards, branch/RM-assisted loans, changes to CIBIL/FOIR underwriting rules, post-disbursement collections, and core banking platform replacement.

---

## 4. Functional Requirements (FR)

### 4.1 Digital Onboarding & KYC Experience
* **FR-001 (Step-Level Auto-Save & Resume) `[Traces to: REQ-001]`:** The mobile app must automatically save applicant progress after each completed step and retain draft applications for 7 calendar days, allowing customers to resume from their exact drop-off point via app notification or SMS deep link. *(Priority: Must Have | Source: Digital Product Manager)*
* **FR-002 (Real-Time Selfie & Document Quality Check) `[Traces to: REQ-002]`:** Before uploading a selfie or KYC document, the app must perform client-side checks for blur, glare, framing, and file readability, displaying plain-language corrective prompts (e.g., *"Move to brighter lighting and hold steady"*) prior to API submission. *(Priority: Must Have | Source: Digital Product Manager)*
* **FR-003 (Smart e-KYC Retry & V-KYC Fallback) `[Traces to: REQ-003]`:** When automated Aadhaar/CKYC verification fails due to a transient vendor timeout or mismatch, the system must allow up to 3 immediate retries before offering a seamless one-tap switch to Video KYC (V-KYC) or assisted manual review. *(Priority: Must Have | Source: Digital Product Manager / Head of Compliance)*
* **FR-004 (Transparent Progress Tracker) `[Traces to: REQ-004]`:** The app must display a clear 5-stage progress tracker (*Application → KYC → Credit Check → Offer & e-Sign → Disbursement*) with expected completion timelines at each stage. *(Priority: Should Have | Source: Digital Product Manager)*

### 4.2 Manual KYC Operations & Queue Governance
* **FR-005 (Reason-Coded Exception Routing) `[Traces to: REQ-005]`:** Applications routed to manual KYC must be automatically tagged with a structured failure reason code (e.g., `BLURRY_DOC`, `NAME_MISMATCH`, `API_TIMEOUT`) so operations agents do not have to re-inspect the entire file from scratch. *(Priority: Must Have | Source: KYC Ops Team Lead)*
* **FR-006 (SLA Timer & Escalation Rules) `[Traces to: REQ-006]`:** Every manual KYC ticket must carry a **4-hour business-hour SLA** timer, triggering a warning flag in the operations queue at 3 hours (75% elapsed) and auto-escalating to the KYC Team Lead upon breach. *(Priority: Must Have | Source: KYC Ops Team Lead)*

### 4.3 Core Banking Loan Booking & Batch Stabilization
* **FR-007 (Pre-Booking Schema & Data Validation) `[Traces to: REQ-007]`:** Before queuing an approved loan for Core Banking System (CBS) booking, an automated validation gate must verify mandatory fields (PAN format, IFSC, account number, sanctioned amount, e-Mandate status) and reject malformed payloads back to the source system immediately rather than letting them crash the batch job. *(Priority: Must Have | Source: Core Banking L3 Lead)*
* **FR-008 (Intraday Loan Booking Windows) `[Traces to: REQ-008]`:** Core banking loan booking and NEFT/IMPS disbursement file generation must run across **three scheduled daily windows** (10:00 AM, 3:00 PM, and 9:00 PM IST) instead of a single overnight EOD batch, preventing afternoon approvals from waiting 24+ hours. *(Priority: Must Have | Source: Core Banking L3 Lead)*
* **FR-009 (Automated Batch Alerting & Restartability) `[Traces to: REQ-009]`:** If a loan-booking batch job abends or exceeds its runtime window, automated monitoring must trigger a high-priority alert to L3 Support within 10 minutes, and the batch job must support checkpoint-based restart without duplicating already-booked loan accounts. *(Priority: Must Have | Source: Core Banking L3 Lead)*

### 4.4 Reporting & Analytics
* **FR-010 (Program KPI Dashboard) `[Traces to: REQ-010]`:** The bank must deploy a Power BI reporting suite tracking stage-by-stage funnel conversion, drop-off rates, median TAT, manual KYC SLA compliance, and batch incident MTTR across executive and operations views. *(Priority: Must Have | Source: Head of Retail Lending)*

---

## 5. Non-Functional Requirements (NFR)

* **NFR-001 (Performance & Latency):** Client-side document/selfie quality validation should complete within ~2 seconds on standard 4G mobile connections; status tracker updates should reflect within ~5 minutes of backend state changes.
* **NFR-002 (Availability):** The mobile onboarding portal and pre-booking staging queue must maintain high availability (target ~99.5%) during peak hours (8:00 AM – 11:00 PM IST), queuing applications gracefully during scheduled CBS maintenance windows.
* **NFR-003 (Security & Privacy):** All Aadhaar, PAN, selfie, and bank account data must be encrypted in transit (TLS 1.2+) and at rest (AES-256), with PII masked in operational queues and analytics views per bank InfoSec standards.
* **NFR-004 (Auditability):** Every KYC retry, manual override, KFS acceptance timestamp, and batch rerun action must write an immutable audit log entry retained for regulatory inspection.

---

## 6. Regulatory & Risk Constraints

* **CON-001 (RBI KYC & Digital Lending Adherence):** All digital KYC, Video KYC, Key Fact Statement (KFS) disclosures, and direct borrower-account disbursements must comply with current Reserve Bank of India (RBI) Master Directions on KYC and Digital Lending *(Accountable: Head of Compliance)*.
* **CON-002 (Credit Policy Freeze):** CIBIL score cutoffs, FOIR limits, and underwriting decision rules are locked for this release; no requirement may alter credit approval criteria *(Accountable: Head of Credit Risk)*.
* **CON-003 (Core Banking Platform Constraint):** All booking enhancements must work within the existing Core Banking System architecture using scheduled batch/file interfaces rather than core replacement *(Accountable: Head of Technology)*.

---

## 7. Key Assumptions & Dependencies

* **ASM-01:** Phase 2 data analysis will validate KYC friction and batch failures as primary drivers and establish exact baselines for manual KYC share and batch failure counts.
* **DEP-01:** Core Banking IT infrastructure team allocates release capacity for adding the 10:00 AM and 3:00 PM intraday batch windows.
* **DEP-02:** Head of Compliance provides formal sign-off on the smart retry and V-KYC fallback flows prior to build freeze.

---

## 8. Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | Dec 13, 2026 | Kalyan Thota | Initial baseline Business Requirements Document (FR-001 to FR-010, NFRs, Constraints). |
| 1.1 | Dec 13, 2026 | Kalyan Thota | Added explicit traceability tags (`REQ-001`–`011`), interview sources, and RACI owners. |