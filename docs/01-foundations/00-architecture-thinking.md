# Architecture thinking

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Define an architecture as a set of decisions about elements, relationships, and properties.
- Separate functional requirements from the non-functional requirements that shape design.
- Reason about a design in terms of *quality attributes* and the trade-offs between them.
- Write an NFR as a testable quality-attribute scenario, and turn an availability target into minutes.
- State an interoperability requirement at a named level instead of "must be interoperable".

## What "architecture" means

> The architecture of a system is the set of **significant decisions** about its structure —
> the elements, how they relate, and the properties of both — where "significant" means
> *hard and expensive to change later*.

That definition has a useful corollary: **if a decision is cheap to reverse, it is not
architecture** — let the team make it. Architects spend their scarce attention on the
decisions that are load-bearing and sticky: data models, trust boundaries, the integration
style between systems, where state lives, and which regulations bind which components.

## Functional vs non-functional requirements

- **Functional requirements (FRs)** say *what* the system does: "clinicians can search a
  patient's medications."
- **Non-functional requirements (NFRs)** say *how well*: available 99.9% of the time,
  p95 latency < 500 ms, all PHI encrypted at rest and in transit, access logs retained for a
  stated period (six years is a common convention, not a HIPAA log-retention rule; see
  [HIPAA](../03-compliance/00-hipaa.md)).

Architecture is mostly driven by **NFRs**. Two systems with identical features can have
completely different architectures because one must be HIPAA-compliant and multi-region and
the other is an internal prototype. **Write the NFRs down early** — they are the forces your
design must balance.

```mermaid
flowchart TB
  FR["Functional requirements<br/>(what it does)"] --> System
  NFR["Non-functional requirements<br/>(security, latency,<br/>availability, cost, compliance)"] --> System
  System["System architecture"]
  NFR -.->|"drives most structure"| System
```

## Quality attributes and trade-offs

NFRs map to **quality attributes** — measurable properties of the system. The architect's
craft is that these attributes **trade off against each other**: you cannot maximize all of
them, so you make explicit, defensible choices.

| Quality attribute | Example NFR | Common tension |
| --- | --- | --- |
| Security | PHI encrypted, least privilege | vs. developer velocity, latency |
| Availability | 99.9% uptime, multi-AZ | vs. cost, complexity |
| Performance | p95 < 500 ms | vs. cost, consistency |
| Scalability | 10× load with no redesign | vs. simplicity |
| Cost | < \$X/month to run | vs. nearly everything |
| Compliance | HITRUST-certifiable | vs. speed to market |
| Operability | one team can run it | vs. feature breadth |
| **Interoperability** | conforms to a named FHIR IG (e.g. US Core) | vs. schema flexibility, delivery speed |

Interoperability earns its own row in HLS: it is rarely optional (regulatory mandates force
it — see [FHIR profiles & regulation](../02-interoperability/06-fhir-profiles-us-ca.md)) and
it trades directly against how freely you can shape your own data model.

### An interoperability maturity model

Because "interoperable" is not binary, HIMSS defines four levels — a useful way to state
*how* interoperable an NFR actually requires a system to be, rather than leaving it vague:

```mermaid
flowchart TB
  L1["1. Foundational<br/>can send and receive a payload<br/>(receiver need not understand it)"] --> L2
  L2["2. Structural<br/>shared message format and syntax<br/>(HL7v2, FHIR resource shape)"] --> L3
  L3["3. Semantic<br/>shared coded meaning<br/>(SNOMED CT, LOINC, RxNorm value sets)"] --> L4
  L4["4. Organizational<br/>governance, consent, trust,<br/>shared workflow across orgs"]
```

- **Foundational** — you can move bytes from A to B. A PDF discharge summary emailed to another
  system is foundational: the receiver can store and display it but not parse it.
- **Structural** — both sides agree on message shape. An [HL7v2](../02-interoperability/00-hl7v2.md)
  ADT feed or a bare [FHIR](../02-interoperability/01-fhir.md) resource achieves this: fields are
  in known places, but a code might still be locally meaningful only.
- **Semantic** — codes carry shared meaning via standard vocabularies
  ([terminologies](../02-interoperability/03-terminologies.md)): a LOINC-coded Observation means
  the same thing to every conformant system, not just to the sender.
- **Organizational** — the governance layer: consent, trust agreements, and workflow integration
  across organizational boundaries (exchange through a
  [TEFCA](../02-interoperability/16-uscdi-tefca-labs.md) QHIN, or a
  [health information exchange](../08-integration/06-hie-architecture.md)) — the hardest level,
  because it's mostly non-technical.

**Use it to write a precise NFR.** "The system must be interoperable" is not testable; "the
system must achieve semantic interoperability for lab results via LOINC-coded FHIR
Observations" is. Most HLS integration problems trace back to a mismatch in *level* — one side
assumes semantic interoperability while the other has only shipped structural.

There is no free lunch. When you "improve" one attribute you usually spend another. The job
is not to avoid trade-offs — it is to **make them on purpose and record why** (that is what an
ADR is for; see [C4 diagrams & ADRs](./02-c4-and-adrs.md)).

## Worked example: from a vague NFR to a decision

A digital-health startup wants a patient-facing API over PHI. The first draft of its NFRs reads "secure, fast, reliable, cheap". None of that is testable.

**Step 1 — turn each NFR into a scenario.** A quality-attribute scenario has six parts: source, stimulus, artifact, environment, response, and response measure (Bass, Clements, Kazman).

| Attribute | Stimulus and environment | Response | Measure |
| --- | --- | --- | --- |
| Performance | A patient opens the medication list at peak load | The API returns the list | p95 under 300 ms at 200 requests per second |
| Availability | One availability zone fails during clinic hours | Traffic moves to the remaining zones | No more than 0.1% of requests fail in the month; recovery without manual action |
| Recoverability | The primary database is corrupted by a bad deployment | Restore to a point before the change | RPO 5 minutes, RTO 4 hours, proven by a quarterly restore test |
| Security | A support engineer tries to read a patient record without a ticket | Access is denied and recorded | 100% of PHI reads produce an audit record naming user, patient, and purpose |
| Interoperability | A partner EHR requests lab results | The API returns conformant resources | US Core `Observation` profile, LOINC-coded; validated in CI |
| Operability | A 3-person team is on call | One person can diagnose and roll back | Rollback under 15 minutes; no more than one page per week |
| Cost | Steady state at 50,000 patients | — | Under \$2,000 a month, list price, with the model attached |

The values are this example's targets, chosen by its stakeholders. The discipline is that each row can be tested and each row can fail.

The table condenses the six parts. Written out in full, the performance row reads: **source** a patient using the app; **stimulus** opens the medication list; **artifact** the patient-facing API and its data store; **environment** peak load, 200 requests per second; **response** the API returns the list; **response measure** p95 under 300 ms.

**Step 2 — turn the availability target into minutes.** Availability targets are easier to argue about as allowed downtime. For a 30-day month (43,200 minutes):

| Target | Allowed downtime per month | Arithmetic |
| --- | --- | --- |
| 99% | 432 minutes (7.2 hours) | 43,200 × 0.01 |
| 99.9% | 43.2 minutes | 43,200 × 0.001 |
| 99.95% | 21.6 minutes | 43,200 × 0.0005 |
| 99.99% | 4.3 minutes | 43,200 × 0.0001 |

Components in series multiply. If the API depends on three services that each meet 99.9%, the best it can promise is 0.999 × 0.999 × 0.999 = 99.7%, about 130 minutes a month. Decide also whether planned maintenance counts; in a hospital a "planned" outage at 02:00 still lands on the night shift.

**Step 3 — find the tension and decide.**

- Tension: multi-region active-active would improve the availability row and break the cost and operability rows for a 3-person team.
- Decision: single-region, multi-AZ, managed services, automated backups with a tested restore, plus immutable backup copies in a second region (same jurisdiction) and a separate account. Accept a longer outage if a whole region fails, in exchange for cost and operability: for that case the example targets an RPO of 24 hours and an RTO of 72 hours. The copies also cover a compromised account or ransomware; without them a region or account loss can mean unrecoverable PHI, against the Security Rule's contingency plan standard ([45 CFR 164.308(a)(7)](https://www.ecfr.gov/current/title-45/section-164.308)).
- That sentence, *what you chose and what you traded*, is the architecture. It goes into an ADR.

## Failure modes

- **Adjectives instead of measures.** "Fast", "secure", "scalable", "interoperable".
- **NFRs nobody will test.** A target with no test, no monitor, and no owner is a wish.
- **Every attribute at maximum.** If nothing is traded, the trade-offs were made by accident.
- **Availability quoted without its dependencies** or without saying whether maintenance counts.
- **Level mismatch in interoperability.** One side assumes semantic exchange; the other shipped structural.
- **Treating compliance as one NFR.** "HIPAA-compliant" hides a dozen separate, testable requirements: encryption, unique identity, audit record, retention, breach workflow.
- **Architecting the reversible.** Spending review time on choices the team could change in a sprint.

## Frameworks & methods (use them, don't worship them)

You don't have to invent the practice of architecture — mature frameworks give you vocabulary, checklists, and templates. Borrow what helps; skip the ceremony that doesn't.

| Framework / method | What it gives you | Use it for |
| --- | --- | --- |
| **TOGAF** | An enterprise-architecture method (ADM) and a way to organize business/data/application/technology architectures and governance | Large orgs with formal EA governance; aligning a solution to an enterprise landscape |
| **C4 model** | A simple, layered way to *diagram* a system (context, container, component, code) | Every design — your default diagramming approach ([C4 & ADRs](./02-c4-and-adrs.md)) |
| **ADRs / MADR** | A lightweight record of *why* a decision was made | Capturing significant, hard-to-reverse decisions |
| **arc42** | A pragmatic template for architecture *documentation* (incl. quality requirements) | Structuring a design document without TOGAF's weight |
| **Cloud Well-Architected** | Pillar-based *review* checklists (security, reliability, cost…) | Reviewing a candidate design ([Well-Architected](./01-well-architected.md)) |

Rule of thumb for an SA: **TOGAF/arc42 for the enterprise and documentation altitude, C4 for diagrams, ADRs for decisions, Well-Architected for review.** A two-person startup needs ADRs and a C4 sketch, not a full TOGAF ADM cycle; a hospital's enterprise architecture team may require TOGAF artifacts. Match the ceremony to the stakes — over-applying a heavyweight framework is its own failure mode.

## Lab

A self-contained exercise; no repository is needed.

1. Take a system you know, or a clinician-facing lab-results viewer for a 300-bed hospital.
2. Write seven NFRs, one per row of the scenario table, each with a measure and a way to test it.
3. Convert its availability target to minutes per month, then multiply through its three most important dependencies. Is the target still achievable?
4. State its interoperability requirement at a named level, with the standard and code system.
5. Name the dominant quality attribute, one tension, the decision, and what you traded. That paragraph is the seed of your first ADR.

## Design guidance

1. **Start from constraints, not solutions.** List what is fixed (regulation, budget, team,
   existing systems) before drawing boxes.
2. **Make the NFRs measurable.** "Fast" is not a requirement; "p95 < 500 ms" is.
3. **Name the dominant quality attribute.** Most systems have one or two that win ties.
4. **Generate at least two options.** A design with no considered alternative is a guess.
5. **Record the decision and its trade-off.** Future-you needs the *why*, not just the *what*. The tool for this is an ADR, covered two chapters on in [C4 diagrams & ADRs](./02-c4-and-adrs.md), after [Well-Architected frameworks](./01-well-architected.md).

## Check yourself

1. Why is a cheap-to-reverse decision *not* considered architecture?
2. Rewrite this NFR to be measurable: "the system should be fast and reliable."
3. Pick two quality attributes from the table and describe a realistic situation where
   improving one degrades the other.
4. Two systems both exchange FHIR `Observation` resources but a query across them returns
   inconsistent results. Which HIMSS interoperability level are they missing, and why?
5. How many minutes of downtime a month does 99.9% allow in a 30-day month, and what happens to
   the figure when the system depends on three services that each meet 99.9%?
6. Name the six parts of a quality-attribute scenario.

## Further reading

- Bass, Clements, Kazman — [*Software Architecture in Practice*, 4th edition](https://www.sei.cmu.edu/library/software-architecture-in-practice-fourth-edition/) (quality attributes and scenarios)
- [arc42 quality requirements](https://docs.arc42.org/section-10/)
- [HIMSS: the four levels of interoperability](https://www.himss.org/resources/interoperability-healthcare)
- [C4 diagrams & ADRs](./02-c4-and-adrs.md) and [Trade-offs, TCO & cost](./03-tradeoffs-tco.md) — recording the decision and pricing it
