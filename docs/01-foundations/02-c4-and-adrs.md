# C4 diagrams & ADRs

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Draw C4 Level 1 (system context) and Level 2 (container) diagrams for an HLS system.
- Explain when to stop at Level 2, and which supporting diagram a security review needs.
- Annotate a container diagram with the PHI and trust-boundary facts a healthcare reviewer asks for.
- Write an Architecture Decision Record (ADR) in the MADR 4.0.0 format, and tell it apart from the older Nygard format.
- Run the ADR lifecycle: propose, accept, supersede.

## The C4 model

The C4 model (Simon Brown) organizes diagrams into four levels of zoom. Each level answers a different question for a different audience.

```mermaid
flowchart TB
  L1["Level 1: System context<br/>What does the system do and who uses it?<br/>Audience: everyone"] --> L2
  L2["Level 2: Container<br/>What are the deployable units?<br/>Audience: architects, senior engineers"] --> L3
  L3["Level 3: Component<br/>What are the major blocks inside a container?<br/>Audience: engineers"] --> L4
  L4["Level 4: Code<br/>How is a component implemented?<br/>Audience: developers"]
```

The C4 site itself says you do not need all four levels, and that the system context and container diagrams are enough for most teams ([c4model.com](https://c4model.com/diagrams)). **As a Solution Architect you live at Levels 1 and 2.** Hand Level 3 to the engineering lead and leave Level 4 to the IDE. C4 also defines three supporting diagrams: system landscape, dynamic, and deployment. In HLS the **deployment diagram** earns its place, because it shows regions, accounts, and network boundaries, which is where data-residency and PHI questions are settled.

### Level 1: system context diagram

A context diagram shows your system as one box, with the people and external systems around it. Nothing inside the box. It answers: "What problem does this solve, and who are the actors?"

**HLS example — FHIR interoperability platform:**

```mermaid
flowchart LR
  Clinician["Clinician<br/>[Person]"] -->|"searches patients<br/>(SMART on FHIR)"| Sys["FHIR Interop Platform<br/>[Software System]"]
  EHR["Hospital EHR<br/>[External System]"] -->|"ADT events<br/>(HL7v2 over MLLP)"| Sys
  Sys -->|"FHIR $export<br/>(NDJSON)"| Lake["Analytics Lakehouse<br/>[External System]"]
```

Four boxes, three relationships. Anyone in the room can read it: the CTO, the CISO, the clinical informatics lead.

### Level 2: container diagram

A container diagram opens the system box and shows its **deployable units**: web apps, APIs, databases, queues, functions. A C4 "container" is anything that runs or stores data separately; it is not a Docker container. The diagram answers: "What are the technical building blocks, and how do they talk?"

**HLS example — the same platform, zoomed in:**

```mermaid
flowchart TB
  EHR["Hospital EHR<br/>[External]"] -->|"HL7v2 over MLLP"| IE["Interface engine<br/>[MLLP listener, routing]"]
  IE -->|"HL7v2 message"| Conv["HL7v2-to-FHIR converter<br/>[Python function]"]
  Conv -->|"FHIR R4 transaction Bundle<br/>(HTTPS)"| Store["Managed FHIR store<br/>[AWS HealthLake]"]
  Clinician["Clinician<br/>[Person]"] -->|"uses"| App["SMART on FHIR app<br/>[Web app]"]
  App -->|"FHIR REST, OAuth 2.0<br/>(HTTPS)"| GW["API gateway<br/>[authorization, audit]"]
  GW --> Store
  GW -->|"AuditEvent per request"| Audit["Audit store<br/>[append-only, separate account]"]
  Store -->|"$export NDJSON"| Lake["Analytics lakehouse<br/>[External]"]
```

The interface engine is drawn on purpose. A managed FHIR store such as HealthLake has no MLLP listener, so something else must terminate the HL7v2 connection ([AWS](../04-cloud-platforms/01-aws.md)). Leaving it off the diagram hides a component someone has to buy, run, and monitor.

This is the diagram you bring to the security review, the cost session, and the engineering kickoff. Keep it in version control as Mermaid or Structurizr text next to the ADRs.

### Worked example: the PHI annotation table

A container diagram alone does not answer a healthcare reviewer's questions. Pair it with one row per container:

| Container | Holds or passes PHI? | Operated by | BAA needed? | Encrypted at rest / in transit | Writes audit record? | Region |
| --- | --- | --- | --- | --- | --- | --- |
| Interface engine | Passes; queues on disk | Us | With the engine vendor if hosted | Yes / TLS or VPN to the EHR | Message log | us-east-1 |
| Converter function | Passes | Us, on AWS | AWS BAA | n/a / TLS | Application log, no payloads | us-east-1 |
| Managed FHIR store | Holds | AWS | AWS BAA | KMS key / TLS | CloudTrail records FHIR interactions | us-east-1 |
| API gateway | Passes | Us, on AWS | AWS BAA | n/a / TLS | `AuditEvent` per request | us-east-1 |
| Audit store (append-only) | Holds (patient and user identifiers) | Us, on AWS, separate account | AWS BAA | KMS key / TLS | Its own access is logged | us-east-1 |
| SMART app | Displays; no local store | Us | AWS BAA for hosting | n/a / TLS | Through the gateway | us-east-1 |
| Analytics lakehouse | Holds a copy | Data team | With the platform vendor | Yes / TLS | Platform query log | us-east-1 |

The values are this example's design choices, not defaults. What matters is that every cell is filled: an empty cell is a finding. The table also drives the [Well-Architected review](./01-well-architected.md), the [security review](../10-sa-craft/02-security-review.md), and the list of vendors that need a Business Associate Agreement.

### Practical tips

- **One diagram per audience.** Keep PHI annotations off the Level 1 diagram; they belong with Level 2.
- **Keep it honest.** A diagram that omits the queue or the interface engine "because it complicates things" will cost you in the review.
- **Label every arrow** with what flows and the protocol. An unlabeled arrow hides an interface specification nobody has written.
- **Version it.** Diagrams as code age gracefully; screenshots do not.
- **Name actors precisely.** "User" is not a person. "Admitting nurse" or "research analyst" is.

## Architecture Decision Records (ADRs)

An ADR captures one significant, hard-to-reverse architectural decision: the problem, the options, what you chose, and what you gave up.

### When to write one

Write an ADR when:

- you are choosing between two or more real options;
- the decision is hard to reverse (data model, messaging protocol, managed vs. self-hosted, region);
- future engineers, auditors, or a customer's reviewer will need to know *why*, not only *what*.

Do not write one for easily reversed choices or for decisions with only one reasonable option.

### Two formats: Nygard and MADR

| | Nygard (2011) | MADR 4.0.0 (September 2024) |
| --- | --- | --- |
| Sections | Title, Status, Context, Decision, Consequences | Context and Problem Statement; Decision Drivers; Considered Options; Decision Outcome (with Consequences and Confirmation); Pros and Cons of the Options; More Information |
| Metadata | A "Status" line in the body | Optional YAML front matter: `status`, `date`, `decision-makers`, `consulted`, `informed` |
| Location | `doc/arch/adr-NNN.md` as proposed; `doc/adr/` is also common | `docs/decisions/`, files named `NNNN-title-with-dashes.md` |
| Strength | Shortest; easy to adopt | Forces the options and their trade-offs onto the page |

Either works. This book uses **MADR** (Markdown Architectural Decision Records), because listing the considered options is exactly what a design review asks for. In the template, Decision Drivers, Consequences, Confirmation, Pros and Cons of the Options, and More Information are marked optional. MADR also ships a minimal template with only Context and Problem Statement, Considered Options, and Decision Outcome with its Consequences.

### A complete MADR example

File: `docs/decisions/0001-use-managed-fhir-store.md`

```markdown
---
status: accepted
date: 2026-12-21
decision-makers: solution architect, platform lead, security lead
consulted: clinical informatics lead, privacy officer
informed: integration team, data team
---

# Use a managed FHIR store instead of self-hosting HAPI FHIR

## Context and Problem Statement

The interop platform needs a FHIR R4 server holding about 1 TB of PHI,
with 150,000 operations a day. Which server do we run, and who operates it?

## Decision Drivers

* The team has no experience operating a FHIR server.
* PHI: the service must be covered by a BAA and produce an access audit trail.
* Cost must be predictable for the next two years.

## Considered Options

* Self-hosted HAPI FHIR on Kubernetes with managed PostgreSQL
* AWS HealthLake (managed)
* Google Cloud Healthcare API (managed)

## Decision Outcome

Chosen option: "AWS HealthLake", because the rest of the platform is on
AWS, it is a HIPAA-eligible service under the AWS BAA, and the modelled
cost is about three engineer-weeks a year (see the cost model, December 2026).

### Consequences

* Good, because there is no FHIR server to patch, back up, or scale.
* Good, because CloudTrail records FHIR interactions for the audit trail.
* Bad, because cost grows with stored volume: about 27% of an
  engineer-year at 10 TB.
* Bad, because there is no MLLP listener; we still run an interface engine.
* Bad, because search behaviour and quotas are the vendor's, not ours.

### Confirmation

Load test at twice the expected volume against published quotas before
go-live. Re-run the cost model every six months or when storage passes 5 TB.

## Pros and Cons of the Options

### Self-hosted HAPI FHIR

* Good, because full control of version, search parameters, and data location.
* Bad, because upgrades, patching, backups, and on-call fall to a team
  with no FHIR operations experience.

### Google Cloud Healthcare API

* Good, because it is a comparable managed service.
* Bad, because it adds a second cloud, a second BAA, and cross-cloud egress.

## More Information

Cost model: docs/cost/2026-12-fhir-store.md. Revisit if stored volume
exceeds 5 TB or a required FHIR feature is missing.
```

The figures come from the worked model in [Trade-offs, TCO & cost](./03-tradeoffs-tco.md). Note what the ADR does that a slide does not: it names rejected options, states the bad consequences, and says how the decision will be checked and when it will be revisited.

### The ADR lifecycle

- **Propose** with `status: proposed` in a pull request, so the discussion is recorded with the decision.
- **Accept** by merging. From then on the text is not edited, apart from the status.
- **Supersede**, do not delete. Write a new ADR and change the old one's status to `superseded by ADR-0007`. The history is the point.
- **Number sequentially** and keep an index. Keep ADRs in the repository of the code they govern.

## Failure modes

- **Diagrams that lie by omission**: the missing interface engine, queue, or third-party API.
- **Mixed levels**: Lambda function names on a context diagram, or business actors on a component diagram.
- **Retrospective ADRs** written to justify a choice already made, with strawman alternatives. A reviewer can tell.
- **ADR as meeting minutes**: long context, no decision sentence, no consequences.
- **No "bad" consequences.** Every real decision has some. An ADR without them has not been thought through.
- **Stale ADRs.** A decision based on prices or regulations carries a date; put a revisit trigger in it.

## Lab

A self-contained exercise; no repository is needed.

1. Draw Level 1 and Level 2 diagrams in Mermaid for a system you know, or for a remote patient-monitoring service (device, mobile app, ingestion API, FHIR store, clinician dashboard).
2. Fill in the PHI annotation table, one row per container. Mark each empty cell as a finding.
3. Write one MADR-format ADR for its hardest decision, with at least two rejected options and two "Bad, because" consequences.
4. Ask a colleague to read only the ADR and tell you what was decided and why. If they cannot, revise it.

## Design guidance

1. **Draw Level 1 and Level 2 for every design**; add a deployment diagram when residency or network boundaries matter.
2. **Pair the container diagram with the PHI annotation table.**
3. **Label every arrow** with payload and protocol.
4. **Write an ADR for each hard-to-reverse choice**, in MADR, with the rejected options.
5. **State bad consequences and a revisit trigger.**
6. **Keep diagrams and ADRs as text in the repository**, reviewed like code.

## Check yourself

1. A stakeholder asks, "What does your system do?" Which C4 level do you show, and what goes in it?
2. Why does the container diagram in this chapter include an interface engine in front of the managed FHIR store?
3. Name three columns of the PHI annotation table and what an empty cell means.
4. Which MADR sections are optional, and where does MADR put status and date?
5. Your team picks Delta Lake over Iceberg for the lakehouse. Should this be an ADR? Why?
6. A decision is replaced a year later. What happens to the original ADR?

## Further reading

- [c4model.com](https://c4model.com/) — the C4 reference (Simon Brown), including the [deployment diagram](https://c4model.com/diagrams/deployment)
- [MADR](https://adr.github.io/madr/) — Markdown Architectural Decision Records, version 4.0.0, with templates
- [Michael Nygard — Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — the original format
- [adr.github.io](https://adr.github.io/) — ADR templates and tooling
- [Structurizr](https://structurizr.com/) — C4 diagrams as code
