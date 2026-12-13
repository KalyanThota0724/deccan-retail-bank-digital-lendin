# Stakeholder Map and RACI Matrix — Digital Personal Loan Onboarding

| Document Metadata | Details |
| :--- | :--- |
| **Organization** | Deccan Retail Bank (Simulated) |
| **Program** | Digital Personal Loan Improvement Program |
| **Artifact ID** | BA-004 |
| **Version / Status** | 1.0 / Baseline |
| **Author** | Kalyan Thota, Business Analyst |
| **Sponsor** | Head of Retail Lending |
| **Related Documents** | Problem Statement (`02_problem_statement.md`), Business Case (`03_business_case_v1.md`) |
| **Last Updated** | December 13, 2026 |

> **Simulation Note:** Deccan Retail Bank is a simulated retail bank modeled on standard Indian BFSI governance structures. Stakeholder roles, power/interest classifications, and RACI assignments are derived directly from the scope, budget, and risk guardrails defined in the Problem Statement and Business Case.

---

## 1. Purpose
This artifact identifies all internal stakeholders impacted by or influencing the Digital Personal Loan Improvement Program, defines their engagement strategy based on decision-making authority and operational interest, and establishes clear accountability (**RACI**) across key program deliverables.

---

## 2. Stakeholder Register & Power/Interest Grid

Stakeholders are mapped using a standard **Power / Interest Grid** aligned to the program's two problem areas (45% digital drop-off and 6-day disbursement TAT) and its regulatory/credit guardrails.

| Stakeholder Role | Department | Power | Interest | Quadrant | Program Stake & Engagement Strategy |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Head of Retail Lending** | Retail Assets | High | High | **Manage Closely** | Executive Sponsor; owns the ₹8.1 Cr/month missed revenue recovery target, completion uplift (55% → 70%), and Phase-1 budget (₹1.5 Cr). *Engage via weekly steering reviews and stage-gate sign-offs.* |
| **Digital Product Manager** | Digital Channels | High | High | **Manage Closely** | Owns mobile app UX, selfie/document upload flows, and customer conversion metrics. *Engage in bi-weekly sprint reviews, design workshops, and UAT.* |
| **Head of Technology (Retail & Core)** | Information Technology | High | High | **Manage Closely** | Owns mobile engineering, middleware APIs, and core banking batch release calendars. *Engage in architecture reviews, batch dependency planning, and release sign-off.* |
| **Head of Banking Operations** | Retail Operations | High | High | **Manage Closely** | Owns manual KYC processing teams, turnaround SLAs, and operational staffing capacity. *Engage in workflow redesign, SLA definition, and operational readiness sign-off.* |
| **Head of Credit Risk** | Risk Management | High | Low | **Keep Satisfied** | Gatekeeper for the NPA guardrail; ensures faster approvals do not alter CIBIL or FOIR underwriting rules. *Consult at requirements freeze and UAT sign-off.* |
| **Head of Compliance** | Legal & Compliance | High | Low | **Keep Satisfied** | Gatekeeper for RBI Master Directions on KYC, V-KYC, Key Fact Statement (KFS), and direct disbursement. *Consult before KYC/retry design freeze and pre-launch audit.* |
| **Finance Business Partner** | Finance | High | Low | **Keep Satisfied** | Validates unit economics (₹9,000 lifetime net interest income, 50% realization haircut), tracks ₹6.0 Cr spend, and audits post-launch ROI. *Engage at Phase-1 gate and monthly benefits tracking.* |
| **KYC Operations Team Lead** | Retail Operations | Low | High | **Keep Informed** | Manages frontline agents handling failed e-KYC cases; holds practical insight into why selfies/documents fail. *Include in discovery interviews, queue UX testing, and SOP training.* |
| **Core Banking / L3 Batch Support Lead** | IT Production Support | Low | High | **Keep Informed** | Handles overnight End-of-Day (EOD) batch failures, job reruns, and MTTR tracking. *Include in discovery interviews, batch monitoring design, and rerun runbook validation.* |
| **Branch & RM Channel Leads** | Branch Banking | Low | Low | **Monitor** | Out of scope for digital journey changes, but informed so branch staff can guide customers on app updates. *Send summary release bulletin prior to rollout.* |

---

## 3. Program RACI Matrix

**Legend:**
* **R — Responsible:** Executes the task or produces the deliverable.
* **A — Accountable:** Holds final approval authority (**strictly one `A` per activity**).
* **C — Consulted:** Provides mandatory subject-matter expertise prior to sign-off.
* **I — Informed:** Kept updated on progress and approved outcomes.

| # | Program Activity / Deliverable | Business Analyst | Head of Retail Lending | Digital Product Mgr | Head of Operations | Head of Technology | Head of Credit Risk | Head of Compliance | Finance Partner | KYC & L3 Ops Leads |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Approve Business Case & Phase-1 Budget (₹1.5 Cr) | C | **A** | C | C | C | I | I | C | I |
| 2 | Conduct Discovery Interviews & Log Requirements | **R** | **A** | C | C | C | C | C | I | C |
| 3 | Approve AS-IS / TO-BE Process Maps & Gap Analysis | **R** | **A** | C | C | C | I | I | I | C |
| 4 | Sign Off on Business Requirements Document (BRD) | **R** | **A** | C | C | C | C | C | I | I |
| 5 | Approve KYC Retry & V-KYC Fallback Compliance | C | I | R | C | C | I | **A** | I | C |
| 6 | Confirm Underwriting Freeze & NPA Guardrail | C | I | I | I | I | **A** | I | I | I |
| 7 | Approve Manual KYC Queue Workflow & 4-Hr SLA | C | I | C | **A** | C | I | C | I | R |
| 8 | Approve Core Banking Batch Stabilization & Rerun SOP | C | I | I | C | **A** | I | I | I | R |
| 9 | Validate Phase-2 Funnel & Incident Data Findings | **R** | **A** | C | C | C | C | I | C | C |
| 10 | Sign Off on User Acceptance Testing (UAT) & Go-Live | R | **A** | R | C | C | C | C | I | R |
| 11 | Track Post-Launch Benefits & Realized ROI | C | **A** | I | I | I | I | I | R | I |

---

## 4. Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | Dec 13, 2026 | Kalyan Thota | Baseline Stakeholder Map and RACI Matrix aligned to Problem Statement and Business Case v0.1. |