# Health system operations, clinical workflows & care economics

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Describe how a hospital or health system is organized and run day to day.
- Explain the payment mechanisms (DRGs, APCs, RVUs, episode payment, capitation) that decide who is paid what for an encounter, and who carries the financial risk under each.
- Put a rough dollar figure on a workflow change using the published Medicare conversion factor.
- Say what a clinical unit and a billing office do when a system is down, and why your design must answer that question.
- Map a health system's stakeholders to their incentives, and frame one design that holds up against all of them.

## Why this belongs before you design anything

A design that is technically correct and operationally naive still fails. A system that adds two clicks to a nurse's workflow, that a department cannot afford to run, or that helps the wrong stakeholder gets quietly abandoned. This chapter deepens the [industry map](./01-hls-industry-map.md) and the [SA operating model](./02-sa-operating-model.md) by going one level down: how the *provider* segment runs, spends, and decides.

```mermaid
flowchart TB
  Ops["How the org runs<br/>(service lines, staffing, capacity)"] --> Workflow
  Workflow["Clinical workflows<br/>(admission → care team → discharge)"] --> Economics
  Economics["Care delivery economics<br/>(DRG / APC / RVU / capitation)"] --> Incentives
  Incentives["Stakeholder incentives<br/>(CFO / CMO / CNO / CIO)"] --> Design["Your design decision"]
  Design -.->|"feeds back"| Ops
```

## How a health system is organized

A hospital or health system is not one monolith. It is a set of semi-autonomous **service lines** (cardiology, oncology, orthopedics, behavioral health, primary care), each with its own volume, margin, staffing, and often its own shadow IT. Above them sits an executive layer that divides responsibility in a way every SA should recognize before proposing anything:

| Role | Owns | Cares most about |
| --- | --- | --- |
| **CEO** | Overall strategy, growth, community reputation | Market share, margin, high-visibility risk |
| **CFO** | Revenue cycle, cost accounting, capital allocation | Days to collect, cost per case, capital return |
| **CMO / CMIO** | Clinical quality, physician relations, EHR clinical content | Safety risk, clinician burden, quality metrics |
| **CNO** | Nursing operations, staffing ratios | Patient safety, nurse retention, workload |
| **CIO / CISO** | IT infrastructure, security, integration debt | Uptime, breach risk, technical debt, HIPAA and HITRUST posture |
| **Service-line leaders** | One service line's volume, staffing, and P&L | Their line's margin and referral volume |

**Capacity is the constraint everything else sits on.** Staffed beds (not physical beds), operating-room block schedules, provider hours, and nurse-to-patient ratios set what the organization can do on a given day. A new intake workflow that ignores bed capacity just moves the bottleneck. The request an SA receives is rarely "add a system"; it is "fit inside an already-constrained operation".

## Clinical workflows beyond the interface diagram

The standards chapters ([HL7v2](../02-interoperability/00-hl7v2.md), [FHIR](../02-interoperability/01-fhir.md), and the [LIS order-to-result lifecycle](../08-integration/05-lis-architecture.md)) show the *data* flow of a clinical event. The *human* workflow around it is broader, and it is where most adoption failures happen.

- **Admission, rounding, discharge planning.** A stay is a daily cycle of multidisciplinary rounds (physician, nurse, case manager, pharmacist), each touching the chart differently and converging on a discharge plan that starts on **day one**. Systems that model discharge as a single terminal event misunderstand the workflow.
- **Referral loops.** A referral from primary care to a specialist is a loop: referral sent, prior-authorization cycle (see Da Vinci CRD and DTR in [payer & value-based care](../02-interoperability/11-payer-value-based-care.md)), specialist visit, consult note back to the referring provider. Each hop is a place where data and patients get lost. "Closing the referral loop" is a named operational metric.
- **Care-team communication.** Handoffs at shift change and on rounds transfer clinical judgment between people. **SBAR** (Situation, Background, Assessment, Recommendation) is a widely taught structure for those conversations, developed at Kaiser Permanente of Colorado ([IHI](https://www.ihi.org/library/tools/sbar-tool-situation-background-assessment-recommendation)). A design that moves data between systems but does not support the conversation will be worked around.

```mermaid
flowchart TB
  Admit["Admission"] --> Round["Daily multidisciplinary rounds<br/>(physician, nurse, case manager, pharmacist)"]
  Round --> DC["Discharge planning<br/>(starts on day 1)"]
  DC --> Transition["Care transition<br/>(skilled nursing, home health, follow-up)"]
  Ref["Referral sent"] --> PA["Prior-authorization cycle"]
  PA --> Visit["Specialist visit"]
  Visit --> Consult["Consult note back<br/>to referring provider"]
```

## Care delivery economics: how the money moves

How a hospital is paid for an encounter explains why some projects are funded at once and others never find budget. The mechanisms below are Medicare's; commercial contracts vary but mostly borrow the same units.

- **DRG (Diagnosis-Related Group).** Under Medicare's inpatient prospective payment system, each admission is grouped into a DRG from its diagnoses and procedures. The hospital's base rate, adjusted for the local wage index, is multiplied by the DRG's weight, with add-ons for teaching hospitals, hospitals serving many low-income patients, and unusually costly "outlier" cases ([CMS](https://www.cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps)). The amount does not depend on that stay's actual cost. Two consequences follow: the **hospital carries the cost risk of each admission**, so length of stay matters, and documentation and coding decide which DRG is assigned, so an under-coded stay is under-paid.
- **RVU (Relative Value Unit).** Medicare's physician fee schedule pays professional services in every setting, inpatient and outpatient. Each service has three RVU components (work, practice expense, malpractice), each multiplied by a geographic index for the locality ([CMS](https://www.cms.gov/medicare/physician-fee-schedule/search/overview)); the sum is multiplied by a dollar **conversion factor**. Many health systems still tie physician compensation to work RVUs produced, which is why clinicians resist any workflow change that costs time without producing billable work.
- **APC (Ambulatory Payment Classification).** Under the Outpatient Prospective Payment System (OPPS), hospital outpatient services such as surgery, emergency and clinic visits, and diagnostic imaging are grouped into APCs, each with a set rate (a relative weight times a conversion factor, wage-adjusted). Many supplies and drugs are packaged into that rate ([CMS](https://www.cms.gov/outreach-and-education/medicare-learning-network-mln/mlnproducts/html/medicare-payment-systems.html)). This pays the facility; the physician is still paid under the fee schedule. Ambulatory surgery centers have their own payment system built on the APC weights.
- **Episode payment.** One target price covers a procedure and the care after it. Medicare's current model is **TEAM** (Transforming Episode Accountability Model): mandatory for hospitals in selected areas from 1 January 2026 to 31 December 2030, covering five surgical episodes (lower-extremity joint replacement, hip and femur fracture surgery, spinal fusion, coronary artery bypass graft, major bowel procedure) through 30 days after discharge. Spending is reconciled against a risk-adjusted target with a quality adjustment ([CMS](https://www.cms.gov/priorities/innovation/innovation-models/team-model)). It follows BPCI Advanced, which ended on 31 December 2025.
- **Capitation and shared savings.** A fixed per-member-per-month payment regardless of utilization, or an Accountable Care Organization (ACO) contract that shares savings against a benchmark. The incentive **flips**: fewer, better-coordinated encounters raise margin. The payer-side view is in [payer & value-based care](../02-interoperability/11-payer-value-based-care.md).

| Payment model | Who bears the risk | What it rewards | Systems it funds |
| --- | --- | --- | --- |
| Professional fee-for-service (RVU) | Payer bears utilization risk | Volume of billable services | Scheduling, charge capture, documentation speed |
| Inpatient prospective payment (DRG) | Hospital bears cost per admission; payer bears the number of admissions | Complete coding, shorter stays | Clinical documentation improvement, discharge planning, capacity management |
| Outpatient prospective payment (APC) | Hospital bears cost of each outpatient service; payer bears volume | Complete coding, efficient throughput | Charge capture, coding, scheduling, supply and drug cost tracking |
| Episode payment (TEAM) | Hospital bears episode cost, including post-acute care it does not deliver | Coordination across the episode | Post-acute tracking, event notifications, episode analytics |
| Shared savings (ACO) | Shared between payer and provider group | Lower total cost with quality maintained | Attribution, care gaps, population analytics |
| Capitation | Provider | Fewer avoidable encounters | Care management, risk stratification |

**Service-line margin varies.** Procedural, surgical, and imaging lines are typically profit centers. The emergency department, primary care, and behavioral health often run at a loss and are kept because they are mission-critical or feed referrals. Which line sponsors your project tells you what "success" means: a surgical line wants throughput; an emergency department wants safety and shorter stays.

### Worked example: what two lost visits cost

Payment under the fee schedule is total adjusted RVUs × conversion factor. The CY 2027 conversion factor is \$32.63, or \$32.95 for qualifying participants in advanced payment models, down from \$33.40 and \$33.57 in 2026 ([CMS fact sheet, 4 November 2026](https://www.cms.gov/newsroom/fact-sheets/calendar-year-cy-2027-medicare-physician-fee-schedule-final-rule)).

Assume a new documentation tool slows a clinic enough that each physician sees two fewer follow-up visits a day. The inputs below are assumptions; take real RVU values from the [CMS fee schedule look-up](https://www.cms.gov/medicare/physician-fee-schedule/search/overview).

| Input | Value | Source |
| --- | --- | --- |
| Total RVUs per follow-up visit | 2.0 | Assumption for illustration |
| Conversion factor | \$32.63 | CMS, CY 2027 |
| Visits lost per physician per day | 2 | Assumption |
| Clinic days per year | 200 | Assumption |
| Physicians affected | 40 | Assumption |

- Per visit: 2.0 × \$32.63 = \$65.26 (before geographic adjustment).
- Per physician per year: 2 × \$65.26 × 200 = \$26,104.
- Across the clinic: 40 × \$26,104 = **\$1,044,160 a year** at Medicare rates.

The exact figure matters less than its order of magnitude. A tool that saves the billing office money and costs each clinician two visits a day has a seven-figure cost that never appears in the project budget, and if pay is tied to RVUs, the physicians carry it personally. This is the arithmetic behind "never add clinician-facing friction without a clinician-facing win".

## When the systems stop: downtime is an operational design input

Hospitals run around the clock, so every system a unit depends on needs an answer to "what do we do when it is unavailable?"

**Clinical downtime procedures.** Units keep paper order and administration forms, a periodically refreshed printed census and medication list, and a defined way to identify patients and label specimens. After recovery, staff back-enter what was documented on paper, and that back-entry is itself a patient-safety risk. ONC's [SAFER Guides](https://healthit.gov/clinical-quality-and-safety/safer-guides) include a Contingency Planning guide for planned and unplanned outages; [EHR migration](../08-integration/03-ehr-migration.md) walks through a planned downtime step by step.

**Business downtime: Change Healthcare.** On 21 February 2024 a ransomware attack took down much of Change Healthcare, a UnitedHealth Group clearinghouse that processes about 15 billion transactions a year. Eligibility checks, prior authorization, prescription routing, claims submission, and payment all stalled. In an American Hospital Association survey of nearly 1,000 hospitals the following month, 94% reported a financial impact, 74% a direct impact on patient care, and 33% said more than half their revenue was disrupted ([AHA](https://www.aha.org/change-healthcare-cyberattack-underscores-urgent-need-strengthen-cyber-preparedness-individual-health-care-organizations-and)). No hospital system had failed. A shared third party had, and cash stopped while care continued.

What this means for your design:

- **List the single points of dependency outside the organization**: clearinghouse, e-prescribing network, identity provider, cloud region, endpoint-security agent (see the CrowdStrike case in [failure-mode case studies](../10-sa-craft/05-failure-mode-case-studies.md)).
- **Ask three durations.** What does the unit do if this is down for four hours, four days, four weeks? The answers differ, and four weeks happened.
- **Design the degraded mode.** A read-only copy of the census and medication list, a queue that holds outbound claims, a second submission route. Each is cheaper to design in than to improvise.
- **Count the manual capacity.** Paper works only while staff remember how; drills are part of the system.

## Stakeholder incentives, worked example

A hospital wants a new clinical-documentation and decision-support tool. The same system means different things to different sponsors:

- **CFO** wants better HCC and DRG documentation capture, because it directly affects revenue (the mechanism is in [payer & value-based care](../02-interoperability/11-payer-value-based-care.md)).
- **CMIO** worries that it adds clicks and alert fatigue (see [real-time streaming analytics](../08-integration/04-realtime-streaming-analytics.md)) and raises burnout and turnover risk.
- **CNO** cares whether it changes nursing workflow at shift handoff.
- **CIO** cares whether it is one more system to integrate, secure, patch, and plan downtime for.

None of them is wrong; each optimizes a legitimate part of the organization. **The SA's job is to design and frame one system that is defensible against all four lenses.** For example: suggest codes inside the existing note at the point of documentation (CFO), without a new screen or interruptive alert (CMIO, CNO), on infrastructure the CIO already operates and with a stated degraded mode (CIO). See [EHR usability & documentation burden](../08-integration/07-ehr-usability-documentation-burden.md) for the full treatment.

Trade-offs to state openly: complete documentation raises revenue under DRGs and risk adjustment, and it also raises audit exposure if codes are not supported by the record; passive suggestions protect clinician time and capture less than hard stops.

## Lab

A self-contained exercise; no repository is needed.

1. Take a proposal you know, or use this one: "an AI scribe that drafts visit notes for a 40-physician primary-care group paid mostly by RVUs, with one ACO contract".
2. Fill in a five-row table (CFO, CMIO, CNO, CIO, service-line leader): what each gains, what each loses, and the metric each will judge it by.
3. Redo the worked example for the proposal: if the scribe *adds* one visit a day per physician, what is the annual figure? (1 × \$65.26 × 200 × 40 = \$522,080.) State which inputs you would measure before quoting it.
4. Write the downtime answer for four hours, four days, and four weeks.
5. Write a three-sentence framing that all five stakeholders could accept.

## Design guidance

1. **Ask which service line is sponsoring this and what its margin is.** It tells you what success is measured against.
2. **Model the human workflow as well as the data flow.** Rounds, handoffs, and referral loops are where adoption succeeds or fails.
3. **Never add clinician-facing friction without a clinician-facing win.** Put a number on the friction, as in the worked example.
4. **Identify the payment model behind the request.** A DRG-optimization request and a capitation request point to opposite designs: capture documented complexity, or reduce avoidable utilization.
5. **Write the downtime procedure as part of the design**, including external dependencies, and get the unit that will use it to rehearse it.
6. **State the case for the CFO, CMIO, CNO, and CIO before proposing anything.** If you cannot, the framing is not finished.

## Check yourself

1. Why might two service lines in the same hospital react differently to the same new system?
2. Under a DRG, who carries the risk that a stay costs more than expected, and why does that make a fee-for-service label misleading for inpatient care?
3. A hospital in a TEAM area performs a spinal fusion. For how long after discharge is it accountable for spending, and what data does it need that it does not produce itself?
4. Using the worked example, what would the annual figure be for a 10-physician clinic that loses one visit a day?
5. A hospital signs a capitation contract. What changes about "good design" for its care-coordination systems?
6. In the Change Healthcare incident, which hospital systems failed? What does the answer imply for your dependency list?

## Further reading

- [CMS — Acute Inpatient Prospective Payment System](https://www.cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps)
- [CMS — Physician Fee Schedule](https://www.cms.gov/medicare/payment/fee-schedules/physician) and the [CY 2027 final rule fact sheet](https://www.cms.gov/newsroom/fact-sheets/calendar-year-cy-2027-medicare-physician-fee-schedule-final-rule)
- [CMS — Transforming Episode Accountability Model (TEAM)](https://www.cms.gov/priorities/innovation/innovation-models/team-model)
- [CMS — Shared Savings Program](https://www.cms.gov/medicare/payment/fee-for-service-providers/shared-savings-program-ssp-acos)
- [AHA — Change Healthcare cyberattack: survey findings and lessons](https://www.aha.org/change-healthcare-cyberattack-underscores-urgent-need-strengthen-cyber-preparedness-individual-health-care-organizations-and)
- [ONC — SAFER Guides](https://healthit.gov/clinical-quality-and-safety/safer-guides), including Contingency Planning
- [IHI — SBAR tool](https://www.ihi.org/library/tools/sbar-tool-situation-background-assessment-recommendation)
- [Failure-mode case studies](../10-sa-craft/05-failure-mode-case-studies.md) — case 3 is a medication-safety incident rooted in workflow; case 6 is the July 2024 CrowdStrike outage
