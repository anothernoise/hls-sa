# The SA & SE skills matrix

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish the Solution Architect (SA) and Solution Engineer (SE) roles in HLS.
- Assess yourself on seven competency domains using observable evidence, not self-belief.
- Apply a four-level rubric (Associate to Principal) to the HLS skill set.
- Turn the gaps into a dated plan tied to chapters and labs.
- Place certifications where they belong: as a signal, not a substitute.

## SA vs SE: two roles, one spectrum

"Solution Architect" and "Solution Engineer" overlap and are titled inconsistently across companies, but the center of gravity differs:

- **Solution Architect (SA)** *owns the design.* Translates a business problem into a defensible architecture, makes the hard-to-reverse decisions, and is accountable for it being buildable, compliant, operable, and affordable. Works at the [C4](./02-c4-and-adrs.md) context and container level and in ADRs.
- **Solution Engineer (SE)** *makes it real and makes it land.* Often a customer-facing technical role (demos, proofs of concept, scoping), or a hands-on integration and implementation engineer, or both. Closer to the keyboard, the customer, and the constraints.

```mermaid
flowchart LR
  Biz["Business problem"] --> SA["SA: design and decide"]
  SA --> SE["SE: demo, build, integrate"]
  SE --> Live["Working solution"]
  Live -.->|"feedback"| SA
```

In practice it is a spectrum. **Pre-sales** SAs shape and sell the technical vision; **post-sales** SAs deliver inside legacy constraints; **full-cycle** roles, common in smaller HLS firms, own the whole journey. Most people move along this line over a career.

## Competency domains (HLS-tuned)

The bootcamp's three strands (SA craft, HLS domain, platforms) expand into seven assessable domains. Emphasis differs by role (●●● core, ●● strong, ● working knowledge):

| Competency domain | SA | SE | Where in this book |
| --- | --- | --- | --- |
| **Architecture craft**: NFRs, trade-offs, C4 and ADRs, TCO | ●●● | ●● | [Part 1](./00-architecture-thinking.md), [Part 9](../09-reference-architectures/00-overview.md) |
| **HLS interoperability**: FHIR, HL7v2, DICOM, terminologies, OMOP | ●●● | ●●● | [Part 2](../02-interoperability/01-fhir.md), [Part 8](../08-integration/00-ehr-integration.md) |
| **Compliance & security**: HIPAA, GxP, HITRUST, regional rules, threat modeling | ●●● | ●● | [Part 3](../03-compliance/00-hipaa.md) |
| **Cloud & data platforms**: the clouds, Databricks, Snowflake, lakehouse, genomics | ●●● | ●●● | [Parts 4–5](../04-cloud-platforms/00-overview-capability-map.md), [Part 7](../07-genomics/00-sequencing-pipelines.md) |
| **AI/ML in HLS**: clinical AI, governance, SaMD | ●● | ●● | [Part 6](../06-ai-ml/00-clinical-nlp.md) |
| **Delivery & communication**: discovery, stakeholders, security review | ●●● | ●● | [Part 10](../10-sa-craft/00-discovery-requirements.md) |
| **Hands-on build & demo**: IaC, code, proofs of concept, customer enablement | ●● | ●●● | The labs and exercises |

**SAs go deeper on design, compliance, and stakeholder communication; SEs go deeper on hands-on build, demos, and customer-facing problem-solving.** Both need strong interoperability and platform skills. Those two are the HLS core.

## Leveling rubric

| Level | What it looks like |
| --- | --- |
| **Associate** | Executes within a defined design; knows the vocabulary; needs review on significant decisions |
| **Mid** | Owns a component or a lab end to end; applies known patterns; flags the right risks |
| **Senior** | Owns a whole solution; makes and defends trade-offs; engages compliance and clinical stakeholders unaided |
| **Principal** | Sets patterns across solutions; handles the multi-jurisdiction, multi-cloud, ambiguous brief; develops others |

The bootcamp aims to move you from Associate toward Senior. The [capstone](../10-sa-craft/03-capstone.md) is a Senior-level exercise: own and defend a whole design.

### What counts as evidence

A level is a claim about what you have *done*. Rate each domain by the strongest evidence you can show someone, using the table below. "I have read about it" is Associate in every row.

| Domain | Mid: you have… | Senior: you have… |
| --- | --- | --- |
| Architecture craft | Written measurable NFRs and an ADR for a component | Carried a design through review, with rejected options and a cost model, and it shipped |
| HLS interoperability | Read an HL7v2 ADT message field by field; queried a FHIR server; validated a resource against a profile | Designed an interface between two organizations, including identity matching and code mapping, and handled its failures in production |
| Compliance & security | Mapped a design's controls to the HIPAA Security Rule safeguards | Led a security and privacy review; answered a customer's security questionnaire; contributed to a risk analysis |
| Cloud & data platforms | Deployed a PHI-ready workload on one platform with IaC and torn it down | Compared two platforms for a real workload with costs, and defended the choice |
| AI/ML in HLS | Built and evaluated a retrieval or NLP pipeline on synthetic clinical data | Taken an AI feature through clinical, privacy, and regulatory review, with monitoring after launch |
| Delivery & communication | Run a discovery interview and produced a problem statement the stakeholder accepted | Explained one design to a clinician, a CISO, and a CFO, and changed it because of what they said |
| Hands-on build & demo | Built a working proof of concept from a starter | Built a demo a customer's engineers extended, or a reference implementation others reuse |

Principal evidence is the same thing at one remove: patterns, standards, and people you developed that others now rely on.

## The HLS-specific must-haves

Whatever your title or level, these separate an HLS architect or engineer from a generic one:

- **Compliance as a design input**, not an afterthought ([HIPAA](../03-compliance/00-hipaa.md), [GxP](../03-compliance/02-gxp-part11.md)).
- **Fluency in clinical data.** You can read an HL7v2 message and a FHIR profile.
- **PHI instincts.** You reason about the BAA surface, de-identification, and data residency by reflex.
- **Workflow respect.** You ask what the nurse or the coder does today before proposing a change ([health system operations](../00-orientation/04-health-system-operations.md)).
- **Stakeholder range.** You can talk to a clinician, a CISO, and a CFO ([stakeholders](../10-sa-craft/01-stakeholders.md)).

## Worked example: a self-assessment and a 90-day plan

A data engineer with five years on a cloud lakehouse team wants to move into an SA role at a health-tech company. Scores are 1 (Associate) to 4 (Principal); the target is the level the SA role needs within a year.

| Domain | Evidence today | Score | Target | Gap |
| --- | --- | --- | --- | --- |
| Architecture craft | Has implemented designs; never written an ADR or an NFR table | 1 | 3 | 2 |
| HLS interoperability | Has loaded FHIR NDJSON exports; never read an HL7v2 message | 1 | 3 | 2 |
| Compliance & security | Knows the team's encryption and IAM setup; has not read the Security Rule | 1 | 3 | 2 |
| Cloud & data platforms | Runs production pipelines on one cloud and Databricks | 3 | 3 | 0 |
| AI/ML in HLS | Supported a model team's feature pipelines | 2 | 2 | 0 |
| Delivery & communication | Presents to engineers; has not run discovery or met a clinician | 1 | 3 | 2 |
| Hands-on build & demo | Strong | 3 | 2 | 0 |

Reading: three domains are already at target, and the four gaps are the ones this book's foundational parts cover. The plan orders the gaps by what unlocks the others, and attaches evidence to each step.

| Weeks | Focus | Chapters | Evidence produced |
| --- | --- | --- | --- |
| 1–2 | Architecture craft | Module 0, Part 1 | NFR table, C4 diagrams, one ADR, and a cost model for the team's current pipeline |
| 3–6 | Interoperability | Part 2 | An annotated HL7v2 message; the SMART on FHIR lab running; one FHIR-to-OMOP mapping worked by hand |
| 7–9 | Compliance | Part 3 | A control mapping of the current pipeline to the Security Rule safeguards, reviewed by the security team |
| 10–12 | Delivery | Part 10 | One discovery interview with a clinical user; a stakeholder brief in three versions |
| 13 | Re-assess | — | New scores against the evidence table; capstone started |

Two things make this plan credible. Each row ends in an artifact someone else can inspect, and two of the artifacts (the control mapping and the discovery interview) force contact with the people an SA has to work with. A plan made only of reading would move no score past 1.

## External validation: certifications

Certifications signal knowledge to people who cannot inspect your work. None is required.

| Certification | Validates | Domain |
| --- | --- | --- |
| Cloud architect certifications ([AWS](https://aws.amazon.com/certification/certified-solutions-architect-associate/), [Google Cloud](https://cloud.google.com/learn/certification/cloud-architect), [Azure](https://learn.microsoft.com/en-us/credentials/certifications/azure-solutions-architect/)) | Platform depth on one cloud | Cloud & data platforms |
| [HL7 FHIR certification](https://www.hl7.org/certification/fhir.cfm): the FHIR Foundational Implementer Exam and the FHIR Advanced Developer Exam (as of December 2026; these follow the earlier R4 Proficiency Exam) | Standards-level FHIR knowledge | HLS interoperability |
| CPHIMS (HIMSS) | Broad healthcare-IT and management knowledge | Domain breadth, delivery |

Exam names, versions, and prerequisites change; check the issuer's page before you plan around one. Treat a certification as a checkpoint. An exam samples knowledge; the [capstone](../10-sa-craft/03-capstone.md) and your portfolio show judgment.

## Failure modes

- **Rating by familiarity.** Recognizing the vocabulary is Associate, however fluent it feels.
- **Growing only the strong domain.** A platform expert who adds a third cloud instead of learning to read an HL7v2 message.
- **Certification collecting** in place of shipped designs.
- **Title matching.** Assuming "Senior" in a previous role maps to Senior on this matrix. HLS domains reset the count.
- **Skipping the people domains.** Delivery and communication are where SA candidates most often fall short, and they cannot be learned from documentation alone.
- **Never re-assessing.** A plan without a re-score date is a reading list.

## Lab

A self-contained exercise; allow an hour.

1. Copy the self-assessment table. For each domain write the strongest evidence you can show, then score it against the evidence table.
2. Choose your role vector (SA-leaning, SE-leaning, full-cycle) and set a target per domain.
3. Pick the two largest gaps. For each, name the chapters and one artifact you will produce, with a date.
4. Ask a colleague who has seen your work to score you independently. Discuss any domain where you differ by more than one level.
5. Put a re-assessment date in your calendar.

## Design guidance

1. **Score on evidence someone else can inspect.**
2. **Fix the HLS core first**: interoperability and compliance, then everything else.
3. **Attach an artifact and a date to every gap.**
4. **Include at least one step that puts you in front of a clinician, a privacy officer, or a security reviewer.**
5. **Use certifications as checkpoints**, and verify the current exam on the issuer's page.
6. **Re-assess after the capstone**, and get a second scorer. For formal HR leveling, a general framework such as [SFIA](https://www.sfia-online.org/en) can sit alongside this matrix.

## Check yourself

1. What is the core difference in accountability between an SA and an SE?
2. Which two competency domains are core for *both* roles in HLS, and why?
3. At which level should you be able to engage compliance and clinical stakeholders unaided?
4. What evidence would move "HLS interoperability" from Mid to Senior?
5. In the worked example, why does the plan include a control mapping reviewed by the security team rather than only reading Part 3?
6. Give two reasons a certification is not enough evidence of Senior-level skill.

## Further reading

- [The SA operating model](../00-orientation/02-sa-operating-model.md) and [Bootcamp format & labs](../00-orientation/03-bootcamp-format.md)
- [HL7 FHIR certification](https://www.hl7.org/certification/fhir.cfm) — current exams and prerequisites
- [SFIA — Skills Framework for the Information Age](https://www.sfia-online.org/en) — a general, levelled skills framework
- [Capstone](../10-sa-craft/03-capstone.md) — the Senior-level exercise this matrix points to
