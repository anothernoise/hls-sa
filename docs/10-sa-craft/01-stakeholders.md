# Stakeholder management

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Map the people and committees that can approve, delay or stop a health or life-science design, and say what each decides.
- Build a RACI chart and an engagement plan for a real project.
- Explain one architecture to a clinician, a privacy officer, a CISO, an operations lead and a CFO.
- Recognize the stakeholder failure modes that sink technically sound designs.

## Why this is core architecture work

An architecture that cannot be explained, funded or approved does not ship. In a hospital, a payer or a pharmaceutical company the number of parties with a legitimate veto is unusually large, and most of them sit outside IT. Managing them is not a soft skill added to the role. It is how requirements are found ([discovery](./00-discovery-requirements.md)) and how the [operating model](../00-orientation/02-sa-operating-model.md) moves from "design" to "validated".

[Health system operations](../00-orientation/04-health-system-operations.md) describes the executive lenses (CEO, CFO, CMO, CNO, CIO). This chapter goes one level down, to the people and committees you will actually meet.

## Who decides what in a health system

| Stakeholder | Decides or controls | Their question | Bring them |
|---|---|---|---|
| **Executive sponsor** | Funding and priority | Is it worth it, and compared with what? | Options with cost, benefit and risk |
| **CMIO** (chief medical information officer) | Clinical content in the EHR, physician workflow | Will it be right, and will physicians use it? | Workflow walk-through, alert volume, evidence |
| **CNIO** or nursing informatics | Nursing documentation and workflow | What does it add to a nurse's shift? | Task and click counts for nursing roles |
| **Clinical informatics and EHR analysts** | EHR build, order sets, interfaces | Can it be built and maintained in our EHR? | Integration points, build effort, upgrade impact |
| **Privacy officer** | Permitted uses and disclosures, patient rights | Is this use of PHI allowed, and is it the minimum? | Data elements, purpose, recipients |
| **CISO and security architecture** | Security review, risk acceptance | What can go wrong, and who can reach the data? | Threat model and evidence ([security review](./02-security-review.md)) |
| **Compliance and legal** | Regulatory position, contracts, BAAs | What are we promising, and to whom? | Regime mapping, vendor list |
| **Revenue cycle** | Registration, coding, billing, claims | Does it change charge capture or denials? | Effect on billing data and workflows |
| **IT operations and integration** | Run, monitor, patch, support | Who gets called at 3 a.m.? | Runbooks, [observability](./07-observability-for-clinical-platforms.md), support model |
| **Data and analytics** | Data platform, definitions, reports | Does it break or duplicate our data? | Data contracts and lineage |
| **Procurement and vendor risk** | Sourcing process, vendor assessments | Is the vendor viable and assessed? | Requirements, shortlist ([vendor evaluation](./06-vendor-rfp-evaluation.md)) |
| **Front-line clinicians and patients** | Adoption | Does it help me today? | A prototype, not a slide |

Two of these roles exist by regulation. HIPAA requires a covered entity to designate a **privacy official** (45 CFR 164.530(a)(1)) and a **security official** (45 CFR 164.308(a)(2)). Find out who they are in the first week. Titles vary; the duties do not.

## The committees are the real gates

People advise. Committees approve. Names differ between organizations, so ask early which of these exist, how often each meets and what it wants submitted.

```mermaid
flowchart TB
  Idea["Idea and sponsor"] --> Intake["IT intake and<br/>steering committee"]
  Intake --> ARB["Architecture<br/>review board"]
  ARB --> Sec["Security and<br/>privacy review"]
  ARB --> Clin["Clinical content or<br/>decision-support committee"]
  Sec --> Buy["Procurement, legal,<br/>vendor risk"]
  Clin --> Buy
  Buy --> CAB["Change advisory board"]
  CAB --> Live["Go-live"]
```

| Body | Approves | Typical trap |
|---|---|---|
| IT steering or portfolio committee | Whether the project starts, and its budget | Arriving with a solution and no problem statement |
| Architecture review board | Fit with standards and the roadmap | An unrecorded exception to a standard |
| Security review and privacy review | Controls, data use, residual risk | Treating the two as one meeting |
| Clinical decision-support or clinical content committee | Alerts, order sets, anything that interrupts a clinician | Asking after the build is finished |
| Pharmacy and therapeutics committee | Medication-related content | Not realizing a dosing rule needs its approval |
| AI governance committee | Predictive and generative tools | No validation evidence for the local population; see [regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md) |
| Institutional review board | Research involving human subjects (45 CFR Part 46; 21 CFR Part 56 for FDA-regulated studies) | Calling a study "quality improvement" without asking |
| Data governance council | Definitions, data sharing, secondary use | Building a new copy of a governed data set |
| Change advisory board | Production release date | Colliding with an EHR upgrade freeze |

Lead times are set by meeting calendars, not by effort. A committee that meets monthly and needs papers two weeks ahead adds six weeks if you miss one cycle. Put the calendar in the project plan.

## Prioritize with a power and interest grid

You cannot give everyone equal time. Place each stakeholder on two axes, power over the outcome and interest in it, and act accordingly:

| | Low interest | High interest |
|---|---|---|
| **High power** | Keep satisfied: brief short and early, no surprises (CFO, legal) | Manage closely: co-design, weekly contact (CMIO, CISO, sponsor) |
| **Low power** | Monitor (adjacent teams) | Keep informed and listen: they know the workflow (unit nurses, analysts) |

Revisit the grid at each phase. Procurement has little interest until a contract is needed, and then it sets the schedule.

## Worked example: a deterioration alert

A health system wants a predictive alert for inpatient deterioration, fed by vital signs and lab results, shown in the EHR. A RACI chart assigns each activity one accountable role (A), the roles that do the work (R), those consulted before a decision (C) and those informed after it (I).

| Activity | Sponsor (CMO) | CMIO | CNIO | Architect | CISO | Privacy officer | Regulatory / legal | EHR team | Data science |
|---|---|---|---|---|---|---|---|---|---|
| Define the clinical goal and success measure | A | R | C | C | I | I | C | I | C |
| Determine regulatory status (device or non-device CDS) | I | C | I | C | I | I | A/R | I | C |
| Choose the alert threshold and target volume | I | A | R | C | I | I | C | C | R |
| Design the response workflow (who acts, how fast) | I | C | A | C | I | I | I | R | I |
| Architecture and integration design | I | C | C | A/R | C | C | I | R | C |
| Security review | I | I | I | R | A | C | I | C | I |
| Decide permitted data use | I | C | I | C | C | A/R | C | I | C |
| Local validation of the model | C | A | C | C | I | I | C | I | R |
| Go-live decision | A | R | R | C | C | C | C | R | C |

What the chart exposes:

- **The architect is accountable for one row.** Everything else is someone else's decision that you must make possible.
- **Nursing owns the response workflow.** Alerts that fire to nurses without the CNIO's design work produce alarm fatigue (case 2 in the [failure-mode case studies](./05-failure-mode-case-studies.md)).
- **Regulatory status comes before design.** FDA's January 2026 [clinical decision support guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software) gives software that analyzes hourly pulse oximetry and heart rate to flag deterioration and alert a clinician as an example of a device function. Settle the status in writing before design starts ([FDA SaMD](../06-ai-ml/05-fda-samd.md)).
- **Threshold and volume are a clinical decision** with an engineering consequence; see [real-time streaming analytics](../08-integration/04-realtime-streaming-analytics.md).
- **No row has two A's.** If a row needs two, split the activity.

The engagement plan follows from the chart and the grid: weekly working sessions with the CMIO, CNIO and EHR team; security, privacy and regulatory counsel at discovery and again with the design; the decision-support and AI governance committees booked two cycles ahead; the sponsor briefed monthly with one page.

## One architecture, five translations

The same FHIR-based platform, explained to each audience:

| Audience | What they need to hear |
|---|---|
| **Clinician** | "The medication list appears in the chart view you already use. No extra sign-in, no new clicks." |
| **Privacy and compliance** | "Only these data elements, for treatment. Access is logged and reviewed, every vendor has a BAA, and here is the control mapping." |
| **CISO** | "Least-privilege scopes, private endpoints, no public stores, audited access, a tested incident runbook. Here is the threat model." |
| **Operations** | "Managed services, infrastructure as code, runbooks. A three-person team can run it, and here is the on-call design." |
| **CFO** | "Monthly run cost at current volume, how it scales, the one-time build cost, and what it replaces." |

Lead with the listener's concern. The [C4 context diagram](../01-foundations/02-c4-and-adrs.md) works as a common opener; then go deeper only for the audience that needs it. Never give a number you cannot source: a retention period is the organization's policy, a cost is an estimate with stated assumptions ([trade-offs and TCO](../01-foundations/03-tradeoffs-tco.md)).

## Outside the hospital

| Setting | Stakeholders with a veto | Gate to plan for |
|---|---|---|
| **Pharma and biotech** | Quality assurance, regulatory affairs, clinical operations, biostatistics, computer-system validation | Validation plan and change control ([GxP and Part 11](../03-compliance/02-gxp-part11.md)) |
| **Payer** | Medical management, claims operations, actuarial, compliance, provider relations | Regulatory API deadlines ([payer and value-based care](../02-interoperability/11-payer-value-based-care.md)) |
| **Research institute** | Principal investigators, IRB, data access committee, research computing | Data use agreements and consent scope |

## How stakeholder work fails

- **The champion is mistaken for governance.** An enthusiastic physician is not the decision-support committee.
- **Nursing is invited late.** Most inpatient workflow change lands on nurses.
- **Security and privacy are engaged at the end.** A control missed in discovery becomes a redesign.
- **Procurement is discovered at contract time.** Vendor risk assessment and legal review take weeks.
- **The informal veto is ignored.** A respected clinician or a senior analyst who was not consulted can stall adoption without a vote.
- **Everyone is consulted on everything.** Too many C's slow every decision. Use the grid.
- **Agreement lives in a hallway.** Without a decision log, it is reopened at the next meeting.

## Lab

A self-contained exercise:

1. Take a project you know, or the [capstone scenario](./03-capstone.md).
2. List at least ten stakeholders and place them on the power and interest grid.
3. Build a RACI chart with at least six activities. Check that every row has exactly one A.
4. List the committees that must approve it, with meeting frequency and submission lead time, and compute the earliest go-live date.
5. Write the five translations for one design decision.

## Design guidance

1. **Identify the privacy and security officials, the CMIO and nursing informatics in week one.**
2. **Map committees and their calendars before promising a date.**
3. **Give every decision one accountable owner** and record it in an [ADR](../01-foundations/02-c4-and-adrs.md) or decision log.
4. **Find the skeptic early.** The person asking "what happens at 3 a.m.?" is describing your hardest requirement.
5. **Present options and what each trades**, so the owner decides and the decision holds.
6. **Translate; do not simplify.** Each audience gets the same design and a true answer to its own question.

## Check yourself

1. Which two roles does HIPAA require an organization to designate, and where are those requirements?
2. In the worked RACI chart, who is accountable for the alert threshold, and who for the response workflow? Why does that split matter?
3. Why do committee calendars, not effort, often set the schedule?
4. Where do procurement and a unit nurse sit on the power and interest grid, and how do you treat each?
5. Name three stakeholder failure modes and the habit that prevents each.

## Further reading

- 45 CFR [164.530](https://www.ecfr.gov/current/title-45/section-164.530) (privacy official) and [164.308](https://www.ecfr.gov/current/title-45/section-164.308) (security official)
- 45 CFR [Part 46](https://www.ecfr.gov/current/title-45/part-46) and 21 CFR [Part 56](https://www.ecfr.gov/current/title-21/part-56) — institutional review boards
- ONC [SAFER Guides](https://healthit.gov/clinical-quality-and-safety/safer-guides) — organizational responsibilities for safe EHR use
- [Health system operations](../00-orientation/04-health-system-operations.md) · [Discovery and requirements](./00-discovery-requirements.md) · [Vendor and RFP evaluation](./06-vendor-rfp-evaluation.md)
