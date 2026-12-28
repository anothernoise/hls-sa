# Discovery & requirements

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Run a discovery interview with clinical, IT, data and compliance stakeholders and extract requirements a design can be tested against.
- Convert vague statements into measurable non-functional requirements (NFRs), and label each one with its true source: regulation, organizational policy or stakeholder need.
- Size the workload from a handful of numbers gathered in discovery.
- Produce a one-page requirements summary that a design can be traced back to.

## Why discovery comes before design

The biggest mistake an SA makes is solving the problem they imagined rather than the one that exists. In HLS, the cost of this error is amplified: a control missed in discovery becomes a finding in the [security review](./02-security-review.md) or, worse, in an audit. Who to interview and which committees approve what is covered in [stakeholder management](./01-stakeholders.md); this chapter is about what to ask and what to write down.

**Discovery is the Discover + Frame steps of the SA operating loop** (see [The SA operating model](../00-orientation/02-sa-operating-model.md)):

```mermaid
flowchart LR
  Discover["Discover<br/>Understand problem,<br/>users, data, constraints"] --> Frame["Frame<br/>Write down NFRs,<br/>name the forces"] --> Design["Design<br/>Only now draw boxes"]
```

Resist the pull to design during discovery. You are listening, not proposing.

## Who to talk to — and what to ask

A discovery engagement touches at least four stakeholder types. Each knows something the others do not.

### Clinical / scientific stakeholders

**Goal:** understand the workflow and what "wrong" looks like at the patient or researcher level.

| Question | Why it matters |
| --- | --- |
| "Walk me through what you do today, step by step." | Surfaces the real workflow — not the documented one. |
| "What breaks most often?" | Identifies integration points and reliability requirements. |
| "What worries you at 3am?" | Uncovers the failure mode the stakeholder is most afraid of — often a hidden requirement. |
| "If this system were down for an hour, what would you do?" | Reveals the real RTO tolerance — often stricter than IT knows. |
| "What data do you need that you can't get today?" | Surfaces the actual value proposition. |

### IT / security stakeholders

**Goal:** understand the current technical landscape and what the architecture must integrate with or avoid.

| Question | Why it matters |
| --- | --- |
| "What's already in place that we must connect to or not replace?" | Existing EHR, FHIR server, identity provider — these are constraints. |
| "What has broken badly in the past?" | Prior incidents reveal fragility and non-obvious constraints. |
| "Who owns the network and firewall rules?" | Tells you whether a cloud-native architecture is feasible or whether on-prem stays in the path. |
| "What is your patching and deployment cadence?" | Constrains the deployment model. |
| "What monitoring and alerting do you have today?" | Shapes the Operational Excellence pillar. |

### Compliance / regulatory / privacy stakeholders

**Goal:** identify the regulations, certifications, and past audit findings that constrain the design.

| Question | Why it matters |
| --- | --- |
| "Which regulations and frameworks apply: HIPAA, 42 CFR Part 2, state law, GxP, GDPR, a HITRUST commitment?" | Determines the control set. Do not assume; see the [compliance decision guide](../03-compliance/06-compliance-decision-guide.md). |
| "Have you had a HIPAA breach or audit finding in the last 3 years?" | Prior findings often recur; surface them now. |
| "Is there a BAA with your cloud provider, and which services does it cover?" | Without one you cannot put ePHI there, and providers limit the BAA to a published list of eligible services. |
| "Where must the data stay, and who says so?" | GDPR restricts transfers of personal data out of the EEA; contracts, provincial or national rules and some government programmes can require in-country or dedicated regions. Ask for the document, not the folklore. See [GDPR and residency](../03-compliance/03-gdpr-residency.md). |
| "Who approves a new business associate?" | Signals the BAA approval process and timeline. |

### Data and volume

**Goal:** get the numbers that size the design, and find out how trustworthy the data is.

| Question | Why it matters |
| --- | --- |
| "How many patients, encounters per year and messages per day?" | Drives storage, throughput and cost. Ask for the peak hour, not the average. |
| "Which system is the source of truth for each data class?" | Prevents a second, conflicting copy. |
| "Which codes are local, and which are standard?" | Local lab and medication codes mean mapping work ([terminologies](../02-interoperability/03-terminologies.md)). |
| "How fresh does the data have to be for the user's decision?" | Separates real-time needs from nightly ones, which changes the architecture. |
| "How long must it be kept, under which rule or policy?" | Retention is mostly state law and organizational policy, not a single federal number. |

## Converting vague requirements to NFRs

Discovery interviews produce statements like "it needs to be secure" and "it should be HIPAA-compliant." These are not requirements — they are goals. Your job is to translate goals into **measurable NFRs** that a design can be tested against.

| Vague statement | Measurable NFR |
| --- | --- |
| "It needs to be secure." | PHI is encrypted at rest with customer-managed keys and in transit with TLS 1.2 or later. Every read and write of PHI is logged. Log retention follows the organization's policy (state the number). |
| "It should be HIPAA-compliant." | All ePHI is stored only in cloud services covered by the signed BAA. Workforce access to ePHI requires MFA and is logged. The system is added to the organization's risk analysis before go-live. |
| "It should be fast." | FHIR read API P95 latency < 500 ms at 1 k requests/minute. |
| "It should be reliable." | System availability ≥ 99.9% per calendar month (excluding scheduled maintenance). RTO ≤ 4 hours, RPO ≤ 1 hour. |
| "It should scale." | The system must handle 10× current patient volume (from 100 k to 1 M patients) without architectural change. |
| "We need an audit trail." | Every PHI read and write is logged with user, time, action, patient and resource. Logs are written to storage the application cannot alter and are kept for the period the organization's policy sets. |

**Push until you can measure it.** "HIPAA-compliant" is not testable. "PHI encrypted at rest and in transit, every access logged, logs reviewed weekly" is.

### Label the source honestly

An NFR's source decides who can change it. Three kinds get confused:

| Kind | Example | Who can relax it |
| --- | --- | --- |
| **Regulatory text** | Mechanisms that record and examine activity in systems holding ePHI (45 CFR 164.312(b)) | Nobody in the room |
| **Organizational policy or common practice** | Audit logs kept six years; AES-256; write-once log storage | The policy owner, with a documented reason |
| **Stakeholder need** | Medication list loads within half a second | The stakeholder, in a trade-off discussion |

HIPAA's audit-controls standard sets no retention period and does not require immutability. The six-year figure comes from the rule on retaining required *documentation* (164.316(b)(2)(i)), and applying it to logs is a policy choice. Encryption is an addressable specification, and the Rule names no algorithm. Writing "HIPAA requires AES-256 and six-year immutable logs" in a requirements document is wrong, and a careful reviewer will stop trusting the rest of the page. See [HIPAA](../03-compliance/00-hipaa.md).

### Write the hard ones as scenarios

For the two or three NFRs that will shape the architecture, a one-line target is not enough. Write a quality scenario with the six parts taught in [architecture thinking](../01-foundations/00-architecture-thinking.md): who or what causes the event, what happens, which part of the system it hits, under which conditions, what the system does, and how you measure it.

| Part | Example |
| --- | --- |
| Source | A clinician on morning rounds |
| Stimulus | Opens a patient's chart |
| Artifact | The medication list in the FHIR API |
| Environment | Peak hour, 1,000 FHIR reads per minute, one availability zone degraded |
| Response | The medication list is returned from the FHIR API |
| Response measure | 95% of reads complete within 500 ms; none fail |

The environment line is where most real requirements hide. "Fast" on a quiet afternoon and "fast during a zone failure" are different designs.

### Worked example: turning answers into numbers

Discovery at a regional health system produced these answers: 400,000 active patients; about 30,000 HL7v2 messages an hour at peak; clinicians say "it can never be down"; the downtime procedure is paper; data must be "a few minutes" fresh.

- **Availability.** "Never down" becomes a number by asking what the unit does during an outage and for how long that is safe. Suppose the answer is "paper is fine for an hour, painful after that". An availability target of 99.9% allows 43.2 minutes of downtime in a 30-day month (43,200 minutes × 0.001). 99.99% allows 4.3 minutes and usually means multi-zone or multi-region design. The clinical answer supports 99.9% with a recovery time objective of one hour, not 99.99%.
- **Throughput.** 30,000 messages an hour is about 8.3 a second on average at peak. Size for bursts: ask what happens after an interface outage, when a backlog of hours arrives at once. A queue that absorbs a four-hour backlog (120,000 messages) and drains it at three times the normal rate clears in two hours while new messages keep arriving.
- **Freshness.** "A few minutes" rules out nightly batch and does not require sub-second streaming. Write it as "an ADT event is visible in the application within 5 minutes, 99% of the time".
- **Growth.** Ask for the forecast. "Ten times" is a guess; "two acquisitions planned, each about 100,000 patients" is a requirement.

Each line now has a number, a source (a named stakeholder) and a test.

## The discovery output: a one-page requirements summary

Produce this document before touching a diagram tool. It is the contract between what the business asked for and what you design.

```markdown
# [Project name] — Requirements Summary

## Problem statement
[One paragraph: what is broken or missing today, and what does success look like?]

## In scope
- [System or process being changed]

## Out of scope
- [What is explicitly not being addressed]

## Stakeholders
| Name | Role | Interest |
| --- | --- | --- |
| | | |

## Functional requirements
1. [FR-01] The system shall allow clinicians to search patient medication lists by patient MRN.
2. ...

## Non-functional requirements
| ID | Requirement | Source |
| --- | --- | --- |
| NFR-01 | FHIR read API P95 < 500 ms at 1k req/min | Clinical stakeholder |
| NFR-02 | PHI encrypted at rest (customer-managed keys) and in transit (TLS 1.2+) | HIPAA Security Rule (addressable specifications) + security policy |
| NFR-03 | All PHI access logged and reviewed | HIPAA §164.312(b), §164.308(a)(1)(ii)(D) |
| NFR-04 | Audit logs kept 6 years on write-once storage | Organizational policy (not regulatory text) |

## Constraints
- Must integrate with existing Epic EHR (MLLP HL7v2 ADT feed available).
- Cloud budget: < $2k/month run cost.
- Must be operational by [quarter and year], because [the external date that drives it].

## Open questions
- [ ] Does the existing BAA with AWS cover HealthLake?
- [ ] What is the patient volume growth forecast for the next 3 years?
```

See [Vendor & RFP evaluation framework](./06-vendor-rfp-evaluation.md) for turning this
requirements summary into a structured vendor selection process, when the design decision is
which vendor to buy rather than what to build.

## What goes wrong in discovery

- **Interviewing only the sponsor.** The person funding the work rarely does the workflow. Shadow a shift.
- **Accepting the documented process.** Workarounds are the real process, and they are requirements.
- **Recording a solution as a requirement.** "We need Kafka" is a design. Ask what it is meant to achieve.
- **Copying NFRs from the last project.** A 99.99% target nobody asked for is paid for every month.
- **Leaving conflicts unresolved.** Security wants short sessions, clinicians want none. Write the conflict down and take it to the owner; do not pick silently.
- **Skipping the data.** A profile of one real extract finds more requirements than a week of meetings.

## Lab

A self-contained exercise; no repository is needed.

1. Pick a system you know, or the [capstone scenario](./03-capstone.md). Write ten interview questions, at least two for each of the four stakeholder groups.
2. Have a colleague answer in role, vaguely. Convert five vague answers into measurable NFRs.
3. Label each NFR as regulatory text, policy or stakeholder need, with the citation or the name.
4. Write one quality scenario with all six parts, and compute the monthly downtime your availability target allows.
5. Fill in the one-page summary. Give it to someone who was not in the interviews and ask what they would build.

## Design guidance

1. **Listen before you draw.** No diagrams until the summary is written.
2. **Push every adjective to a number**, with the conditions under which it must hold.
3. **Cite the true source of each requirement.** Do not attribute policy to a regulation.
4. **Ask what happens when it is down.** The downtime answer sets availability more reliably than the stated target.
5. **Get volumes at peak, plus the backlog case.**
6. **Keep open questions visible** with an owner and a date; an unanswered question is a risk.
7. **Re-confirm the summary with every stakeholder group** before design starts.

## Check yourself

1. A clinical stakeholder says "it needs to be always on". Which question turns that into a number, and how much downtime a month does 99.9% allow?
2. Does HIPAA require audit logs to be kept for six years on immutable storage? What does 164.312(b) actually require, and where does six years come from?
3. What are the six parts of a quality scenario, and which one hides most real requirements?
4. Why ask for peak volume and the backlog after an outage instead of the daily average?
5. Why write the requirements summary before drawing any architecture diagram?

## Further reading

- [arc42: requirements and quality goals](https://docs.arc42.org/section-1/) and [quality scenarios](https://docs.arc42.org/section-10/)
- 45 CFR [164.312](https://www.ecfr.gov/current/title-45/section-164.312) (technical safeguards) and [164.316](https://www.ecfr.gov/current/title-45/section-164.316) (documentation retention)
- [NIST SP 800-66 Rev. 2: Implementing the HIPAA Security Rule](https://csrc.nist.gov/pubs/sp/800/66/r2/final)
- [Stakeholder management](./01-stakeholders.md) · [Trade-offs and TCO](../01-foundations/03-tradeoffs-tco.md) · [Well-Architected pillars](../01-foundations/01-well-architected.md)
