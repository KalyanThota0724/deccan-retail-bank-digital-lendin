# Process Maps (AS-IS & TO-BE) and Gap Analysis

| Document Metadata | Details |
| :--- | :--- |
| **Organization** | Deccan Retail Bank (Simulated) |
| **Program** | Digital Personal Loan Improvement Program |
| **Artifact ID** | BA-006 |
| **Version / Status** | 1.1 / Updated & Aligned to Day 2 Governance |
| **Author** | Kalyan Thota, Business Analyst |
| **Sponsor** | Head of Retail Lending |
| **Related Documents** | Problem Statement (`02_problem_statement.md`), Business Case (`03_business_case_v1.md`), Stakeholder Map & RACI (`04_stakeholder_map_and_raci.md`), Interviews & Requirements Log (`05_interviews_and_requirements_log.md`) |
| **Last Updated** | December 13, 2026 |

> **Simulation Note:** Process timings, queue behaviors, and overnight batch cutoff patterns below reflect typical Indian retail banking workflows and operational failure modes synthesized for this portfolio simulation.

---

## 1. Purpose
This document maps the current (**AS-IS**) and target (**TO-BE**) digital personal loan journeys for Deccan Retail Bank, identifies the operational and technical bottlenecks between them (**Gap Analysis**), and links each gap directly to the discovery interview findings (`05_interviews_and_requirements_log.md`) and Business Requirements Document (`07_business_requirements_document.md`).

---

## 2. AS-IS Process Flow (Current State)
Today, the digital loan journey spans two loosely coupled layers: a mobile app front end owned by Digital Channels and an overnight End-of-Day (EOD) batch-driven Core Banking System (CBS) managed by Retail & Core Banking IT.

1. **Application Start (Mobile App):** Customer enters mobile number, PAN, monthly income, and desired loan amount/tenure.
   * *Pain Point (Digital Product Manager Interview):* No session draft is saved; if the app times out or the user switches apps to locate documents, all entered data is lost and they must restart from Step 1.
2. **Digital KYC & Document Upload:** Customer completes Aadhaar/CKYC verification, uploads address/income proofs, and captures a live selfie.
   * *Pain Point (Digital Product Manager Interview):* Generic *"Verification Failed"* errors give zero guidance on glare, blur, or timeouts, contributing to the ~45% funnel drop-off (~18,000 abandoned applications/month).
3. **Manual KYC Fallback Queue:** Any application failing automated checks routes to an unsorted manual queue managed by Retail Operations.
   * *Pain Point (KYC Ops Team Lead Interview):* Cases arrive without structured failure reason codes or SLA timers; agents spend 5–7 minutes per file diagnosing the failure, and backlogs sit untouched for 24–48 hours during peak periods.
4. **Credit Bureau & Underwriting:** System pulls the CIBIL report and runs Business Rules Engine (BRE) checks (CIBIL score cutoff + FOIR debt-to-income cap). Clean cases auto-approve; borderline cases route to credit underwriters.
5. **Offer Acceptance & e-Sign:** Customer reviews the Key Fact Statement (KFS), accepts terms, e-signs the agreement, and registers an e-NACH auto-debit mandate.
6. **Core Banking Loan Booking (Overnight Batch):** Approved loans sit in a staging table until the single 11:30 PM IST End-of-Day (EOD) batch run.
   * *Pain Point (Core Banking L3 Lead Interview):* Applications approved after cutoff lose a full day, and malformed payload fields (invalid IFSCs, missing mandate flags) cause the entire overnight batch to abend—stalling hundreds of valid disbursements until the next cycle and driving median TAT to ~6 days.

---

## 3. TO-BE Process Flow (Target State)
The target workflow preserves existing credit underwriting rules and RBI compliance gates while removing front-end friction and decoupling loan booking from single-point overnight batch failures.

1. **Application Start with Auto-Save (`REQ-001`):** Applicant inputs save automatically at each completed step and remain recoverable for 7 days via SMS/push deep links.
2. **Guided Digital KYC + Smart Retry (`REQ-002`, `REQ-003`, `REQ-004`):** Client-side image quality checks guide the user on lighting, glare, and framing *before* upload, offering up to 3 instant in-app retries and a compliant one-tap fallback to Video KYC (V-KYC), supported by a 5-stage progress tracker.
3. **SLA-Driven Manual KYC Triage (`REQ-005`, `REQ-006`):** Genuine exception cases route to the manual queue pre-tagged with failure reason codes (`BLURRY_DOC`, `NAME_MISMATCH`, `API_TIMEOUT`) and governed by a **4-hour SLA** with warning flags at 3 hours (75% elapsed).
4. **Credit Bureau & Underwriting (`REQ-011` — Unchanged Policy):** Existing CIBIL and FOIR thresholds remain frozen under Head of Credit Risk oversight to protect the channel NPA guardrail.
5. **Offer Acceptance, KFS & e-Sign:** Streamlined single-screen KFS review, e-Sign, and e-NACH mandate registration with full RBI audit logging.
6. **Pre-Validated Booking & Intraday Disbursement (`REQ-007`, `REQ-008`, `REQ-009`):** A real-time schema validator blocks malformed payloads before staging; clean loans book across **3 intraday windows** (10:00 AM, 3:00 PM, 9:00 PM IST) with automated 10-minute L3 alerts and checkpoint restartability—reducing median TAT to **3 days or less**.

---

## 4. Gap Analysis Matrix

| Process Area | AS-IS (Current State) | TO-BE (Target State) | Identified Gap | Traceable Req & BRD Ref | Process Owner (RACI) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Session Persistence** | Session timeout forces applicants to restart from Step 1. | Step-level auto-save allows resuming within 7 days via deep link. | No draft state saved mid-journey. | `REQ-001` / `FR-001` | Digital Product Manager |
| **Digital KYC UX** | Generic "Verification Failed" error; immediate drop to manual queue or abandonment. | On-device quality prompts, 3 instant retries, V-KYC fallback, and 5-stage progress bar. | Lack of client-side validation, retry paths, and stage visibility. | `REQ-002`–`004` / `FR-002`–`004` | Digital Product Manager / Head of Compliance |
| **Manual KYC Queue** | Unsorted FIFO queue with no SLA tracking, reason codes, or aging alerts. | Reason-coded queue with 4-hour SLA, 75% warning flag, and breach escalation. | Zero operational visibility or SLA governance on manual reviews. | `REQ-005`–`006` / `FR-005`–`006` | Head of Banking Operations |
| **Core Banking Booking** | Single overnight EOD batch; malformed records crash the entire batch run. | Pre-booking payload validation + 3 intraday booking runs + checkpoint auto-retry. | Tight coupling to one nightly batch with no pre-validation or restartability. | `REQ-007`–`009` / `FR-007`–`009` | Head of Technology |
| **Incident & KPI Visibility** | Fragmented logs across app, ops, and core banking; no unified SLA tracking. | End-to-end funnel, KYC SLA, and batch incident KPI dashboard (Power BI). | Inability to link batch failures and manual queues directly to TAT delays. | `REQ-010` / `FR-010` | Head of Retail Lending |

---

## 5. Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | Dec 13, 2026 | Kalyan Thota | Initial baseline AS-IS/TO-BE process flows and Gap Analysis. |
| 1.1 | Dec 13, 2026 | Kalyan Thota | Linked every gap to Day 2 interview findings (`REQ-001`–`010`), BRD IDs, and RACI owners. |