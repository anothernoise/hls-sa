# Reference architectures: overview

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Pick the case study closest to a new brief and say what it does not cover.
- Use one structure to write and review any reference architecture.
- Compare the five designs by what constrains them, what can be lost and what drives cost.
- Adapt a case to a neighbouring problem without copying its assumptions.

## What this part is

Earlier parts teach the building blocks. This part assembles them into five worked designs, each for a realistic brief. Each is a starting argument, not a product blueprint: the requirement targets and volumes are adjustable assumptions, and prices are list prices read in December 2026.

## How each case study is structured

Reuse this shape for your own designs and the [capstone](../10-sa-craft/03-capstone.md):

1. **Context and requirements:** the problem, and measurable targets.
2. **Architecture:** a [C4-style](../01-foundations/02-c4-and-adrs.md) container view and a sequence diagram of the critical path.
3. **Worked example:** an artifact you could put in a repository (code, policy, manifest).
4. **Decision records:** context, decision, alternatives, consequences; short forms of [ADRs](../01-foundations/02-c4-and-adrs.md).
5. **Security and compliance:** each concern tied to a control.
6. **Failure modes, recovery and operations.**
7. **Cost model:** [drivers](../01-foundations/03-tradeoffs-tco.md) and a worked sizing.

Each ends with an exercise, design guidance and questions.

## The five case studies

```mermaid
flowchart TB
  FHIR["1. FHIR interoperability platform"] -->|"clinical data feed"| RWD["2. RWD lakehouse on OMOP"]
  FHIR -->|"chart access"| RAG["3. Clinical RAG assistant"]
  RAG -->|"guideline lookup"| Agent["4. Agentic assistant"]
  FHIR -->|"tools over FHIR"| Agent
  Gen["5. Genomics pipeline"] -->|"variants joined to OMOP"| RWD
```

| Case study | Central question | Lab, and its true state |
| --- | --- | --- |
| [FHIR interoperability platform](./01-fhir-interop.md) | How do HL7v2 events become a reliable FHIR API? | [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop): runnable SMART app; converter not built |
| [RWD lakehouse](./02-lakehouse-rwd.md) | How can a study be reproduced years later? | [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd): scaffold; self-contained exercise in the chapter |
| [Clinical RAG](./03-clinical-rag.md) | How are answers kept cited and within permissions? | [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP): general-purpose RAG starter to adapt |
| [Agentic AI assistant](./04-agentic-ai.md) | What may software do on a user's behalf? | No repository; self-contained exercise |
| [Genomics pipeline](./05-genomics.md) | How are volume, validation and storage growth handled? | [`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws): starter lab for the variant store; pipeline exercise uses `nf-core` |

## Side by side

| Case | Hardest requirement | Data you cannot regenerate | Failure that hurts most | What drives cost |
| --- | --- | --- | --- | --- |
| FHIR platform | No lost or duplicated clinical events | Raw HL7v2 archive | Silent drop or stale overwrite | Engine, people, resource writes |
| RWD lakehouse | Reproducibility | Key map, token crosswalk, study snapshots | Irreproducible released result | Query layout, licences |
| Clinical RAG | Permission-aware, supported answers | Audit record, evaluation set | Another patient's text in an answer | Model calls, clinician review |
| Agentic assistant | Bounded authority | Run state and audit | Action nobody approved | Human review time |
| Genomics | Validated, traceable results | Primary sequence data, manifests | Sample swap | Compute once, storage every year |

The pattern worth noticing: in every case the model or managed service is replaceable, and a small set of records is not. Find that set first; it decides backup, retention and exit.

## What is not covered here

No worked case exists for these. Use the chapters listed, and write the seven sections yourself.

| Adjacent problem | Where the book treats it |
| --- | --- |
| Imaging archive and imaging AI | [DICOM and imaging](../02-interoperability/02-dicom-imaging.md), [medical imaging AI](../06-ai-ml/01-medical-imaging.md) (its lab repository is a scaffold) |
| Payer APIs and CMS-0057-F | [Payer and value-based care](../02-interoperability/11-payer-value-based-care.md), [documents and claims](../02-interoperability/09-cda-x12-claims.md) |
| Hybrid and on-premises | [On-prem and hybrid](../04-cloud-platforms/06-on-prem-hybrid.md) |
| Real-time streaming analytics | [Real-time streaming](../08-integration/04-realtime-streaming-analytics.md) |
| Laboratory systems and health information exchange | [LIS architecture](../08-integration/05-lis-architecture.md), [HIE architecture](../08-integration/06-hie-architecture.md) |
| Canadian deployments | [Canadian HLS architecture](../02-interoperability/17-canadian-hls-architecture.md) |

## Worked example: adapting a case

A health plan asks for the four APIs that CMS-0057-F requires by 2027: Patient Access, Provider Access, Payer-to-Payer and Prior Authorization (for items and services, not drugs). [CMS-0062-P](https://www.cms.gov/newsroom/fact-sheets/2026-cms-interoperability-standards-prior-authorization-drugs-proposed-rule), proposed in April 2026 and not final as of December 2026, would extend prior authorization to drugs from 1 October 2027, so design the payer API to take them later. Start from case 1, then check each assumption.

| Case 1 assumption | Still true for the payer? | Change needed |
| --- | --- | --- |
| Source is an HL7v2 event feed | No | Claims, enrollment and utilization systems; batch and events |
| One organization's users | No | Members, providers and other payers, each with its own authorization and consent path |
| FHIR store as the read path | Yes | Add bulk export by member `Group` for provider and payer exchange |
| Read latency is the main target | Partly | Decision deadlines: 72 hours expedited, seven days standard |
| Profiles are a detail | No | FHIR 4.0.1, US Core, SMART and Bulk Data are required; Da Vinci guides are recommended |
| Audit of app access | Yes | Add the Patient Access API usage metrics reported to CMS |

The result is a different design that reuses the store, gateway, audit and replay patterns. The check takes an hour and stops a provider-shaped architecture being sold to a payer. Confirm which of these obligations apply to the plan's lines of business in [payer and value-based care](../02-interoperability/11-payer-value-based-care.md).

## Lab

Pick one case and one adjacent problem from the table above. In one page:

1. Write five requirements with numbers, marking which are assumptions.
2. Build the "still true?" table against your chosen case.
3. Name the records that cannot be regenerated.
4. Write one decision record where you choose differently from the case study.

## Design guidance

- **Borrow the questions, not the answers.** A service choice is valid only for the constraints that produced it.
- **Re-check status and price** before reusing any named service; several in earlier editions of this book have since been closed or retired.
- **Show the failure and cost sections to the customer early.** They surface assumptions that a diagram hides.
- **Trade-off:** a complete seven-part write-up takes days. For a discovery-stage answer, do requirements, one diagram and the irreplaceable-records list, and say what is missing.

## Check yourself

1. Which seven sections does a case study contain?
2. Which case would you start from for a payer API programme, and name two assumptions that stop being true.
3. For the RWD lakehouse, which records cannot be regenerated?
4. Which of the five cases is dominated by human review cost?
5. Which adjacent problems have no worked case here?

## Further reading

- [C4 diagrams and ADRs](../01-foundations/02-c4-and-adrs.md)
- [Well-Architected review](../01-foundations/01-well-architected.md)
- [Capstone exemplar](../10-sa-craft/04-capstone-exemplar.md)
- [C4 model](https://c4model.com/)
- [CMS interoperability and prior authorization final rule](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f)
