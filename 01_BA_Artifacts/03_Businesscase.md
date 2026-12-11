# Business Case: Digital Personal Loan Onboarding Improvement

Deccan Retail Bank (fictional) | Draft v0.1 | Prepared by [Your name] | December 2026

*All figures in this document are illustrative assumptions for a portfolio exercise. They are to be replaced with real findings from the analysis phase.*

## 0. Document control

| Item | Detail |
|---|---|
| Title | Digital Personal Loan Onboarding Improvement |
| Version / status | 0.1 / Draft for review |
| Author | [Your name], Business Analyst |
| Sponsor | Head of Retail Lending |
| Approvers | Head of Retail Lending, Head of Credit Risk, Head of Compliance, Head of Operations, Head of Technology, Finance Business Partner |
| Related documents | Problem Statement v2, Stakeholder Map and RACI (to follow) |

## 1. Executive summary

Of the 40,000 customers who start a personal loan application on our mobile app each month, only 55% finish, and those who do wait a median of 6 days for their money, against about 2 days at competitors. We believe two problems drive this: identity verification (KYC) failures and manual review backlogs, and overnight core banking batch jobs that fail and delay loan booking. These are hypotheses that the analysis phase will test.

We compared three options: do nothing, a minimal fix, and a full redesign of the KYC journey and batch stabilisation. We recommend the full redesign, delivered in phases with quick wins first. On our current assumptions it raises completion from 55% to 70% and cuts median disbursement to 3 days or less, for a one-time cost of about ₹6 crore and ₹1.5 crore a year to run, with a year-1 net benefit of about ₹8.7 crore at full run rate (about ₹0.6 crore if benefits ramp up over the year). It does this without changing credit policy or KYC controls.

We ask the steering committee to approve the recommended option in principle and release ₹1.5 crore for the first phase (discovery, quick wins and detailed design).

## 2. Business need

**Context.** Deccan Retail Bank offers personal loans to retail customers through its mobile app. This case covers the digital journey only, from application start to money received. The journey includes KYC, credit check, underwriting and loan booking in the core banking system.

**Current state.** In Q2, 40,000 customers started an application each month and 22,000 (55%) completed it. The other 18,000 (45%) left partway, mostly around the KYC and document upload steps. For customers who complete and are approved, the median time from submitted application to funds received is 6 days. Competitors typically take about 2 days. (Source: Q2 digital lending report; figures are assumptions.)

**Impact.** If half of the 18,000 monthly drop-offs would have qualified, about 9,000 loans a month are never written. At an assumed lifetime net interest income of ₹9,000 per loan, that is roughly ₹8.1 crore of income missed every month. Slow disbursement also pushes customers to faster lenders, and manual KYC reviews and batch failures add workload, missed service targets and complaints.

**Suspected drivers (to be validated).**

- Drop-offs: selfie and document verification failures in KYC, and friction at document upload.
- Slow disbursement: a backlog of cases waiting for manual KYC review, and overnight batch jobs that fail or miss their cutoff, delaying loan booking.

We will test these using application funnel data and production incident data before detailed design.

## 3. Objectives and success measures

Targets are measured within six months of go-live.

| # | Objective | KPI | Baseline | Target |
|---|---|---|---|---|
| 1 | Reduce abandonment | Application completion rate | 55% | 70% |
| 2 | Speed up disbursement | Median days, submitted application to funds received | 6 days | 3 days or less |
| 3 | Remove avoidable manual work | Share of KYC cases needing manual review | To be set from analysis | Target set after analysis |
| 4 | Stabilise loan booking | Loan-booking batch failures and SLA breaches per month | To be set from incident data | Target set after analysis |
| 5 | Protect risk controls | NPA rate on loans from this channel | Current rate | No increase above current rate |

Objectives 3 and 4 have no baseline yet because we have not analysed the data. Setting them is part of the next phase.

## 4. Options analysis

**Option A: Do nothing.** No spend, but the problem continues. The bank keeps missing the income described above, complaints continue, and the gap to competitors is likely to widen. This is the baseline every other option is compared against.

**Option B: Minimal fix.** Clearer guidance on the selfie step, a retry option, temporary extra staff on the manual KYC queue, and basic alerts when batch jobs fail. Quick and cheap, but it treats symptoms and does not redesign the journey.

**Option C: Redesign the KYC journey and stabilise batch processing (recommended).** A redesigned KYC and document upload experience with a smarter fallback when e-KYC fails, a manual review queue with defined time limits, and batch stabilisation (job dependency fixes, monitoring, and a standard rerun procedure so failures are fixed in hours, not the next day).

**Option D: Replace the core banking system (rejected).** Out of scope, far too costly and too slow for the problem at hand.

| | Option A | Option B | Option C |
|---|---|---|---|
| Completion rate (assumed) | 55% | 60% | 70% |
| Extra loans per month | 0 | 1,000 | 3,000 |
| Extra loans per year | 0 | 12,000 | 36,000 |
| Lifetime income of extra loans (at ₹9,000 each) | 0 | ₹10.8 crore | ₹32.4 crore |
| Realised benefit (50% realisation factor) | 0 | ₹5.4 crore | ₹16.2 crore |
| Median disbursement time | 6 days | about 4.5 days | about 3 days |
| One-time cost | 0 | ₹1.2 crore | ₹6 crore |
| Annual running cost | 0 | ₹0.3 crore | ₹1.5 crore |
| Year-1 net benefit at full run rate | 0 | ₹3.9 crore | ₹8.7 crore |
| Year-1 ROI | n/a | 260% | 116% |
| Payback at full run rate | n/a | about 3 months | about 5 months |
| Meets completion target (70%)? | No | No | Yes |
| Meets disbursement target (3 days or less)? | No | No | Yes |

**Reasoning.** Option B has the higher percentage return, but it misses both targets and leaves most of the opportunity untouched. Option C creates far more value and is the only option that meets the objectives. We therefore decide against the objectives first and use ROI as a secondary check.

## 5. Scope

**In scope:** personal loans applied for through the mobile app; the journey from application start to disbursement; KYC (automated and manual); the credit check and underwriting handoff; loan booking through the core banking batch process; and incident handling on those batch jobs.

**Out of scope:** other products (home loans, vehicle loans, credit cards); loans arranged through branches or relationship managers; changes to credit policy or underwriting rules; collections and post-disbursement servicing; replacing the core banking system.

**Key deliverables (Option C):** redesigned KYC and document upload journey; manual review workflow with time limits; batch monitoring, dependency fixes and rerun procedure; reporting dashboard for the KPIs above; training and operating procedures.

## 6. Benefits

**Financial (Option C, at full run rate).**

- Additional loans: 3,000 a month (36,000 a year) from the higher completion rate.
- Lifetime income of ₹32.4 crore a year, of which ₹16.2 crore is counted after a 50% realisation factor. The factor is a deliberate haircut because the ₹9,000 is lifetime income, earned over the life of the loan, and is before credit losses and cost of funds.
- Not yet counted: savings from less manual KYC review and fewer batch incidents to fix. These will be estimated once the analysis gives volumes and effort.

**Non-financial.**

- Faster disbursement and a better customer experience.
- Fewer SLA breaches on KYC and batch processing.
- A stronger KYC audit trail and compliance posture.
- Better monitoring through a KPI dashboard.

## 7. Costs

All costs are assumptions for the exercise and would be validated by Finance and Technology.

| Category | Option B | Option C |
|---|---|---|
| One-time (design, build, integration, testing, training) | ₹1.2 crore | ₹6 crore |
| Annual running (support, licences, monitoring, maintenance) | ₹0.3 crore | ₹1.5 crore |

## 8. Financial analysis

**Method.** Year-1 net benefit equals realised benefit minus one-time cost minus annual running cost. ROI equals net benefit divided by total cost. Payback equals one-time cost divided by monthly net benefit at full run rate.

**Option C base case.** Realised benefit ₹16.2 crore, less ₹6 crore one-time and ₹1.5 crore running, gives a year-1 net benefit of ₹8.7 crore. ROI is 8.7 / 7.5, or 116%. Monthly net benefit is about ₹1.225 crore, so payback is about 5 months.

**Sensitivity.** The base case is optimistic because it assumes full benefits from day one. Here is how Option C changes under different assumptions.

| Scenario | Realised benefit | Year-1 net benefit |
|---|---|---|
| Base case (50% realisation, full run rate) | ₹16.2 crore | ₹8.7 crore |
| Low realisation (30%) | ₹9.7 crore | ₹2.2 crore |
| High realisation (70%) | ₹22.7 crore | ₹15.2 crore |
| Ramp-up (benefits at half of run rate in year 1) | ₹8.1 crore | ₹0.6 crore |

Even with a slow ramp-up, the option recovers its costs in year 1, and in later years, with only the running cost to cover, the net benefit would be about ₹14.7 crore a year at full run rate. The business case is most sensitive to the completion uplift and the realisation factor, so these will be tested first with real data.

## 9. Risks, assumptions, constraints and dependencies

**Risks**

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | Faster approvals let riskier customers through, raising bad loans (NPA) | Medium | High | Keep credit and KYC rules unchanged; track NPA monthly against a limit agreed with Credit Risk |
| 2 | Core banking batch failures persist because root causes sit in legacy code or interfaces | Medium | High | Include batch root-cause analysis in discovery; agree a rerun procedure and ownership with Technology |
| 3 | Completion uplift is smaller than assumed | Medium | High | Validate with funnel data before detailed design; deliver in phases and measure after each |
| 4 | Regulatory or vendor constraints on e-KYC change the design | Low | High | Involve Compliance from the start; confirm current regulatory guidance before design |
| 5 | Operations staff resist new manual review procedures | Medium | Medium | Involve Operations in design and UAT; provide training and clear service targets |
| 6 | Delivery delays from dependency on the core banking team's release calendar | Medium | Medium | Agree release slots early; keep early quick wins independent of core releases |
| 7 | Benefits are lower than modelled because of ramp-up time | High | Medium | Show a ramp-up scenario to the sponsor; track benefits monthly |

**Key assumptions** (to be validated)

| # | Assumption | Value | Source / status |
|---|---|---|---|
| 1 | Applications started per month | 40,000 | Q2 digital lending report (assumed) |
| 2 | Current completion rate | 55% | Q2 digital lending report (assumed) |
| 3 | Share of drop-offs who would have qualified | 50% | Estimate; to be validated with underwriting data |
| 4 | Lifetime net interest income per loan | ₹9,000 | Estimate; Finance to confirm |
| 5 | Realisation factor | 50% | Conservative haircut; Finance to set |
| 6 | Completion uplift (Option C) | +15 points | Estimate; to be tested in analysis |
| 7 | Median disbursement time today | 6 days | Q2 report (assumed), submitted application to funds received |
| 8 | Costs | See section 7 | Estimates; Finance and Technology to validate |

**Constraints.** Credit policy and underwriting rules are fixed for this project. KYC must remain fully compliant with current RBI guidance. The core banking platform stays in place.

**Dependencies.** Technology team capacity for core banking changes; Compliance sign-off on the KYC design; Credit Risk agreement on the NPA monitoring limit; access to funnel and incident data for the analysis phase.

## 10. High-level timeline

| Phase | Indicative duration | Main output |
|---|---|---|
| 1. Discovery, analysis and quick wins | Weeks 1 to 8 | Validated drivers, baselines, first low-cost fixes |
| 2. Detailed requirements and design | Weeks 9 to 14 | BRD, functional specification, solution design |
| 3. Build and test | Weeks 15 to 26 | Working solution, UAT sign-off |
| 4. Pilot and rollout | Weeks 27 to 34 | Phased rollout to all customers |
| 5. Hypercare and benefits tracking | Weeks 35 to 46 | Stabilisation, KPI dashboard, benefits report |

Durations are indicative and will be firmed up after discovery.

## 11. Recommendation and decision requested

We recommend **Option C**, delivered in phases, starting with the low-cost fixes from Option B to get early benefit and learn from real data.

**Decision requested from the steering committee:**

1. Approve Option C in principle.
2. Release ₹1.5 crore (assumed) for Phase 1: discovery, analysis, quick wins and detailed design.
3. Confirm the sponsor and the named owners from Credit Risk, Compliance, Operations and Technology.
4. Agree to review the business case again at the end of Phase 1, with real data replacing the assumptions above.