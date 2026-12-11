# Business Case: Digital Personal Loan Onboarding Improvement

| Document Metadata | Details |
| :--- | :--- |
| **Organization** | Deccan Retail Bank (Simulated) |
| **Program** | Digital Personal Loan Improvement Program |
| **Artifact ID** | BA-003 |
| **Version / Status** | 0.1 / Draft for Review |
| **Author** | Kalyan Thota, Business Analyst |
| **Sponsor** | Head of Retail Lending |
| **Approvers** | Head of Retail Lending, Head of Credit Risk, Head of Compliance, Head of Operations, Head of Technology, Finance Business Partner |
| **Related Documents** | Problem Statement (`02_problem_statement.md`), Stakeholder Map & RACI (to follow) |
| **Last Updated** | December 11, 2026 |

> **Note on Figures:** All figures in this document are illustrative assumptions for a portfolio simulation. They are to be replaced with empirical findings from the Phase 2 data analysis.

---

## 1. Executive Summary
Of the **40,000** customers who start a personal loan application on Deccan Retail Bank's mobile app each month, only **55%** finish, and those who do wait a median of **6 days** for their money—against about **2 days** at competing lenders. We believe two primary bottlenecks drive this gap:
1. Identity verification (KYC) failures and manual review backlogs.
2. Overnight core banking batch jobs that fail or miss cutoffs, delaying loan booking.

These remain working hypotheses that the analysis phase will test before detailed design.

We compared four strategic options: doing nothing, a minimal symptom fix, a full redesign of the KYC journey alongside batch stabilization, and replacing the core banking system. **We recommend Option C (full redesign and batch stabilization), delivered in phases with quick wins first.** On current assumptions, Option C raises application completion from **55% to 70%** and cuts median disbursement turnaround time (TAT) to **3 days or less**, for a one-time cost of about **₹6.0 crore** and **₹1.5 crore/year** to run. At full run rate, it delivers a Year-1 net benefit of about **₹8.7 crore** (or **₹0.6 crore** under a conservative Year-1 ramp-up scenario) without changing credit policy or weakening KYC controls.

We ask the Steering Committee to **approve Option C in principle** and **release ₹1.5 crore for Phase 1** (discovery, quick wins, and detailed design).

---

## 2. Business Need

* **Context:** Deccan Retail Bank offers personal loans to retail customers through its mobile app. This business case covers the digital journey only—from application start to funds credited—spanning KYC, credit bureau check, underwriting, and loan booking in the core banking system.
* **Current State:** In Q2, an average of **40,000** customers started an application each month and **22,000 (55%)** completed it. The remaining **18,000 (45%)** abandoned partway, mostly around the KYC and document upload steps. For approved applicants, median time from submitted application to funds received is **6 days**, compared to roughly **2 days** at peer lenders *(Source: Q2 Digital Lending Report; illustrative baseline assumptions)*.
* **Business Impact:** If half of the 18,000 monthly drop-offs would have qualified for a loan, approximately **9,000 loans per month** are never written. At an assumed lifetime net interest income of **₹9,000 per loan**, the bank misses roughly **₹8.1 crore** in income every month. Slow disbursement also pushes urgent borrowers toward faster competitors, while manual KYC reviews and batch failures inflate operational workload, SLA breaches, and customer complaints.
* **Suspected Drivers (To Be Validated):**
  * *Application Drop-Offs:* Selfie and document verification failures during digital KYC, and friction at the document upload step.
  * *Slow Disbursement:* A backlog of cases waiting for manual KYC review, and overnight core banking batch jobs that fail or miss processing cutoffs, delaying loan booking.
  * *Validation Plan:* Both hypotheses will be tested using application funnel data and production incident logs prior to detailed design.

---

## 3. Objectives and Success Measures
Targets are measured within **six months of go-live**:

| # | Objective | KPI | Baseline | Target |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Reduce funnel abandonment | Application completion rate | 55% | **70%** |
| 2 | Speed up disbursement | Median days from submitted application to funds received | 6 days | **3 days or less** |
| 3 | Remove avoidable manual work | Share of KYC cases needing manual review | To be set from analysis | Set after analysis |
| 4 | Stabilize loan booking | Loan-booking batch failures and SLA breaches per month | To be set from incident data | Set after analysis |
| 5 | Protect risk controls | NPA rate on loans from this channel | Current channel rate | **No increase above current rate** |

*Note: Objectives 3 and 4 have no baseline yet because historical log analysis occurs in the next phase; establishing these baselines is an explicit Phase 1 deliverable.*

---

## 4. Options Analysis

* **Option A — Do Nothing (Baseline):** Zero investment, but revenue leakage (~₹8.1 crore/month missed), customer complaints, and the competitive TAT gap continue to widen.
* **Option B — Minimal Fix:** Clearer guidance on the selfie step, an in-app retry option, temporary extra staff on the manual KYC queue, and basic alerting when batch jobs fail. Quick and inexpensive, but treats surface symptoms without fixing structural journey or batch dependency flaws.
* **Option C — Redesign KYC Journey & Stabilize Batch Processing (Recommended):** Redesigned KYC and document upload UX with smart fallback when e-KYC fails, a structured manual review queue with defined SLAs, and core banking batch stabilization (job dependency fixes, proactive monitoring, and a standardized rerun procedure so failures resolve in hours rather than the next day).
* **Option D — Replace Core Banking System (Rejected):** Out of scope; prohibitively expensive and multi-year timeline for a targeted onboarding and batch-booking problem.

### Quantitative Comparison (Options A–C)

| Evaluation Metric | Option A (Do Nothing) | Option B (Minimal Fix) | Option C (Recommended) |
| :--- | :--- | :--- | :--- |
| **Completion rate (assumed)** | 55% | 60% | **70%** |
| **Extra loans per month** | 0 | 1,000 | **3,000** |
| **Extra loans per year** | 0 | 12,000 | **36,000** |
| **Gross lifetime income of extra loans (at ₹9,000 each)** | ₹0 | ₹10.8 crore | **₹32.4 crore** |
| **Realized benefit (50% realization factor)** | ₹0 | ₹5.4 crore | **₹16.2 crore** |
| **Median disbursement time** | 6 days | ~4.5 days | **~3 days or less** |
| **One-time cost** | ₹0 | ₹1.2 crore | **₹6.0 crore** |
| **Annual running cost** | ₹0 | ₹0.3 crore | **₹1.5 crore** |
| **Year-1 net benefit (at full run rate)** | ₹0 | ₹3.9 crore | **₹8.7 crore** |
| **Year-1 ROI** | n/a | 260% | **116%** |
| **Payback period (at full run rate)** | n/a | ~3 months | **~5 months** |
| **Meets completion target (70%)?** | No | No | **Yes** |
| **Meets disbursement target (≤3 days)?** | No | No | **Yes** |

**Selection Rationale:** Although Option B shows a higher percentage ROI due to its small outlay, it fails both core strategic targets and leaves the majority of the revenue opportunity uncaptured. Option C generates more than double the net financial return and is the only viable option that meets both business objectives. Decisions are anchored against strategic objectives first, with ROI serving as a secondary financial check.

---

## 5. Scope

* **In Scope:** Personal loans applied for via the mobile app; end-to-end digital journey from application start to disbursement; automated and manual KYC workflows; credit bureau check and underwriting handoff; loan booking via the core banking batch process; and production incident handling on those batch jobs.
* **Out of Scope:** Other retail products (home loans, vehicle loans, credit cards); loans originated through branches or relationship managers; changes to credit policy or underwriting risk rules; collections and post-disbursement servicing; replacing the core banking platform.
* **Key Deliverables (Option C):** Redesigned KYC and document upload experience; manual review workflow with defined time limits; batch monitoring, job dependency fixes, and standard rerun procedure; operational & executive KPI dashboard; staff training and standard operating procedures (SOPs).

---

## 6. Benefits

### Financial Benefits (Option C, at Full Run Rate)
* **Incremental Volume:** 3,000 additional disbursed loans per month (36,000 per year) driven by the 15-percentage-point completion uplift.
* **Realized Revenue Uplift:** ₹32.4 crore in gross annual lifetime net interest income, conservative-adjusted to **₹16.2 crore/year** using a **50% realization factor** (accounting for multi-year income recognition, cost of funds, and expected credit losses).
* **Unquantified Operational Savings (To Be Sized in Phase 2):** Reduced overtime and manual effort from fewer manual KYC reviews and fewer overnight batch incidents.

### Non-Financial Benefits
* Faster loan payout and higher customer satisfaction/NPS.
* Fewer SLA breaches across KYC operations and core banking batch cycles.
* Stronger digital KYC audit trail and regulatory compliance posture.
* Real-time operational visibility via a standardized KPI dashboard.

---

## 7. Costs
*All figures are illustrative estimates to be validated jointly by Finance and Technology during Phase 1.*

| Cost Category | Option B (Minimal Fix) | Option C (Recommended) |
| :--- | :--- | :--- |
| **One-Time Cost** (design, build, integration, testing, training) | ₹1.2 crore | **₹6.0 crore** |
| **Annual Running Cost** (support, licenses, monitoring, maintenance) | ₹0.3 crore | **₹1.5 crore** |

---

## 8. Financial Analysis

* **Methodology:**
  * $\text{Year-1 Net Benefit} = \text{Realized Benefit} - \text{One-Time Cost} - \text{Annual Running Cost}$
  * $\text{ROI} = \frac{\text{Year-1 Net Benefit}}{\text{One-Time Cost} + \text{Annual Running Cost}}$
  * $\text{Payback Period (months)} = \frac{\text{One-Time Cost}}{\text{Monthly Net Benefit at Full Run Rate}}$
* **Option C Base Case:** ₹16.2 crore realized benefit minus ₹6.0 crore one-time cost and ₹1.5 crore running cost yields **₹8.7 crore** Year-1 net benefit (**116% ROI**). At a steady-state monthly net benefit of **₹1.225 crore** (`(₹16.2 Cr − ₹1.5 Cr) / 12`), payback occurs in approximately **5 months**.

### Sensitivity Analysis (Option C)

| Scenario | Realized Benefit | Year-1 Net Benefit | Commentary |
| :--- | :--- | :--- | :--- |
| **Base Case (50% realization, full run rate)** | ₹16.2 crore | **₹8.7 crore** | Assumes immediate steady-state volume post-launch |
| **Low Realization (30%)** | ₹9.7 crore | **₹2.2 crore** | Remains positive even under steep unit-margin haircuts |
| **High Realization (70%)** | ₹22.7 crore | **₹15.2 crore** | Upside if credit quality and retention outperform |
| **Year-1 Ramp-Up (50% of steady-state volume)** | ₹8.1 crore | **₹0.6 crore** | Recovers full Year-1 outlay despite gradual rollout |

*Takeaway:* Even under a conservative Year-1 ramp-up, Option C breaks even within Year 1 and generates approximately **₹14.7 crore/year** (`₹16.2 Cr − ₹1.5 Cr`) in net benefit from Year 2 onward. Because results are most sensitive to the completion uplift and realization factor, both will be tested first against historical funnel and underwriting data.

---

## 9. Risks, Assumptions, Constraints, and Dependencies

### Risk Register

| # | Risk | Likelihood | Impact | Mitigation |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Faster approvals admit riskier borrowers, increasing NPAs | Medium | High | Keep credit and KYC policy thresholds unchanged; monitor channel NPA monthly against a Credit Risk guardrail |
| 2 | Core banking batch failures persist due to deep legacy code or interface flaws | Medium | High | Include batch root-cause analysis in Discovery; establish a documented rerun SOP and clear L3 ownership with Technology |
| 3 | Actual completion uplift is smaller than the +15 percentage point assumption | Medium | High | Validate drop-off drivers with funnel data before detailed design; deliver in phased increments and measure after each |
| 4 | Regulatory or vendor constraints on digital KYC require design changes | Low | High | Engage Compliance from Discovery; confirm current RBI Master Directions on KYC/Digital Lending prior to design freeze |
| 5 | Operations staff resist new manual KYC review workflows and SLAs | Medium | Medium | Involve Operations leads in workflow design and UAT; provide role-based training and realistic SLA targets |
| 6 | Delivery delays caused by Core Banking team release calendar constraints | Medium | Medium | Book core release slots early; decouple front-end KYC quick wins from core banking release cycles |
| 7 | Year-1 financial benefits lag projections due to phased rollout ramp-up | High | Medium | Present ramp-up sensitivity case to Steering Committee; track realized benefits monthly post-launch |

### Key Assumptions (To Be Validated)

| # | Assumption | Value | Source / Status |
| :-: | :--- | :--- | :--- |
| 1 | Applications started per month | 40,000 | Q2 Digital Lending Report (assumed) |
| 2 | Current application completion rate | 55% | Q2 Digital Lending Report (assumed) |
| 3 | Share of drop-offs who would have qualified | 50% | Estimate; to be validated with underwriting data |
| 4 | Lifetime net interest income per loan | ₹9,000 | Estimate; Finance Business Partner to confirm |
| 5 | Benefit realization factor | 50% | Conservative haircut; Finance to validate |
| 6 | Completion uplift under Option C | +15 percentage points | Estimate; to be tested in Phase 1 analysis |
| 7 | Median disbursement time today | 6 days | Q2 Report (assumed), submitted application to funds credited |
| 8 | One-time and running costs | ₹6.0 Cr / ₹1.5 Cr | Estimates; Finance and Technology to validate |

* **Constraints:** Credit policy and underwriting rules remain fixed. All KYC flows must comply with current RBI guidelines. The existing core banking platform remains in place.
* **Dependencies:** Technology capacity for core banking batch changes; Compliance sign-off on KYC design; Credit Risk agreement on the NPA guardrail; timely access to historical funnel and incident data.

---

## 10. High-Level Timeline

| Phase | Indicative Duration | Main Output |
| :--- | :--- | :--- |
| **1. Discovery, Analysis & Quick Wins** | Weeks 1 to 8 | Validated drivers, baselines, initial low-cost fixes |
| **2. Detailed Requirements & Design** | Weeks 9 to 14 | BRD, functional specification (FSD-lite), solution design |
| **3. Build & Test** | Weeks 15 to 26 | Working solution, system integration testing, UAT sign-off |
| **4. Pilot & Rollout** | Weeks 27 to 34 | Phased rollout across mobile app user base |
| **5. Hypercare & Benefits Tracking** | Weeks 35 to 46 | Production stabilization, live KPI dashboard, benefits report |

*Note: Durations are indicative and will be firmed up at the end of Phase 1 Discovery.*

---

## 11. Recommendation and Decision Requested
We recommend **Option C**, executed in phases starting with low-cost quick wins from Option B to capture early value and validate assumptions with live data.

**Decisions requested from the Steering Committee:**
1. **Approve Option C in principle** as the target strategic direction.
2. **Release ₹1.5 crore (assumed)** to fund Phase 1 (discovery, data analysis, quick wins, and detailed design).
3. **Confirm the Executive Sponsor** and named functional leads from Credit Risk, Compliance, Operations, and Technology.
4. **Approve a Phase-1 stage-gate review** to re-baseline the business case using empirical funnel and incident data before releasing build funds.