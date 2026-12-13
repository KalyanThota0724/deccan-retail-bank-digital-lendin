# Stakeholder Interviews and Requirements Log

| Document Metadata | Details |
| :--- | :--- |
| **Organization** | Deccan Retail Bank (Simulated) |
| **Program** | Digital Personal Loan Improvement Program |
| **Artifact ID** | BA-005 |
| **Version / Status** | 1.0 / Baseline |
| **Author** | Kalyan Thota, Business Analyst |
| **Related Documents** | Stakeholder Map (`04_stakeholder_map_and_raci.md`) |
| **Last Updated** | December 13, 2026 |

> **Simulation Note:** Interview summaries below synthesize realistic operational pain points from retail digital lending and core banking support environments to establish traceable requirements for this case study.

---

## 1. Discovery Interview Summaries

### Interview 1: Digital Onboarding & Funnel Drop-Offs
* **Interviewee:** Digital Product Manager (Mobile App)
* **Focus Area:** Mobile loan journey UX, session drop-offs, and customer feedback
* **Key Pain Points Reported:**
  * Nearly half of applicants drop off between starting the form and completing KYC/document upload.
  * When an applicant's internet drops or they switch apps to find their PAN/salary slip, the session expires and forces them to re-enter all details from scratch.
  * The KYC screen returns a generic *"Verification Failed"* message without telling the customer whether the photo was too dark, cropped, or timed out.
* **Elicited Needs:** Step-level draft auto-save with resume links, real-time camera quality prompts before upload, retry options, and a visible progress tracker.

### Interview 2: Manual KYC Queue & Review Bottlenecks
* **Interviewee:** KYC Operations Team Lead
* **Focus Area:** Exception handling, queue aging, and turnaround SLAs
* **Key Pain Points Reported:**
  * Failed automated e-KYC cases land in a single unsorted queue with no tags explaining *why* automation failed—agents spend 5–7 minutes per case just diagnosing the issue.
  * There is no formal SLA timer or aging alert; during month-end spikes, applications sit in the manual queue for 24–48 hours before first touch.
* **Elicited Needs:** Automatic failure reason codes on manual tickets and a 4-hour SLA timer with aging alerts at 75% elapsed.

### Interview 3: Core Banking Loan Booking & Batch Incidents
* **Interviewee:** Core Banking / L3 Batch Support Lead
* **Focus Area:** Overnight EOD batch booking, failure patterns, and MTTR
* **Key Pain Points Reported:**
  * Approved loans are written to a staging table and picked up only once per day during the 11:30 PM End-of-Day (EOD) batch window; loans approved after cutoff automatically lose a full day.
  * Badly formatted fields from upstream digital payloads (invalid IFSCs, missing mandate flags) cause the entire batch job to abend overnight, stalling hundreds of valid loans until L3 manually fixes the record and reruns the job the next cycle.
* **Elicited Needs:** Real-time pre-booking payload validation, multiple intraday booking windows, automated failure alerts within 10 minutes, and checkpoint-based batch restartability.

### Interview 4: Regulatory & Credit Policy Guardrails
* **Interviewees:** Head of Compliance & Head of Credit Risk
* **Focus Area:** RBI compliance boundaries and NPA protection
* **Key Constraints Confirmed:**
  * Any e-KYC retry or Video KYC fallback must maintain full RBI audit trails and explicit Key Fact Statement (KFS) consent timestamps.
  * Credit policy rules (minimum CIBIL thresholds and FOIR debt-to-income caps) cannot be loosened to hit completion targets.

---

## 2. Requirements Log (MoSCoW Prioritized)

Every requirement below traces directly to a discovery interview or regulatory constraint and maps 1-to-1 to the Functional Requirements in `07_business_requirements_document.md`.

| Req ID | BRD Ref | Category | Requirement Summary | Source | MoSCoW |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **REQ-001** | FR-001 | Onboarding UX | Auto-save applicant progress after each step and retain drafts for 7 days with SMS/push resume links. | Digital Product Manager | **Must Have** |
| **REQ-002** | FR-002 | Digital KYC | Validate selfie and document image quality (blur, glare, framing) on-device before API upload with clear corrective guidance. | Digital Product Manager | **Must Have** |
| **REQ-003** | FR-003 | Digital KYC | Allow up to 3 instant e-KYC retries on transient failure before offering seamless routing to Video KYC (V-KYC) or manual review. | Digital Product Manager / Compliance | **Must Have** |
| **REQ-004** | FR-004 | Onboarding UX | Display a 5-stage application progress tracker with estimated stage timelines in the mobile app. | Digital Product Manager | **Should Have** |
| **REQ-005** | FR-005 | KYC Operations | Tag all manual KYC queue items with structured failure reason codes (`BLURRY_DOC`, `NAME_MISMATCH`, `API_TIMEOUT`). | KYC Ops Team Lead | **Must Have** |
| **REQ-006** | FR-006 | KYC Operations | Enforce a 4-hour SLA timer on manual KYC reviews with a warning flag at 3 hours and auto-escalation at breach. | KYC Ops Team Lead | **Must Have** |
| **REQ-007** | FR-007 | Core Booking | Run automated schema and field validation on approved loan payloads before queuing for core banking batch booking. | Core Banking L3 Lead | **Must Have** |
| **REQ-008** | FR-008 | Core Booking | Execute core banking loan booking and payout file generation across 3 intraday windows (10:00 AM, 3:00 PM, 9:00 PM IST). | Core Banking L3 Lead | **Must Have** |
| **REQ-009** | FR-009 | ITSM / Batch | Trigger automated L3 alerts within 10 minutes of batch abend/delay and enable checkpoint restart without duplicate bookings. | Core Banking L3 Lead | **Must Have** |
| **REQ-010** | FR-010 | Reporting | Deliver a Power BI dashboard tracking funnel conversion, drop-offs, TAT, KYC SLA compliance, and batch incident MTTR. | Head of Retail Lending | **Must Have** |
| **REQ-011** | — | Scope Boundary | Automated instant credit policy overrides or CIBIL threshold adjustments will not be built in this release. | Head of Credit Risk | **Won't Have** |
| **REQ-012** | — | Analytics | Predictive AI scoring to pre-flag applications likely to drop off mid-KYC could be explored in a future release. | Digital Product Manager | **Could Have** |

---

## 3. Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | Dec 13, 2026 | Kalyan Thota | Initial discovery interview synthesis and MoSCoW-prioritized Requirements Log. |