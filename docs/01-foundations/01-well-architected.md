# Well-Architected frameworks

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain what a Well-Architected framework is and use it as a design-review tool, not a blueprint.
- Apply the six AWS pillars to an HLS system, with the healthcare-specific question on each.
- Say how the Google Cloud, Azure, Databricks, and Snowflake frameworks differ in their pillars.
- Add the healthcare controls the generic frameworks leave out: a standard audit record, break-glass access, and clinical downtime.
- Produce a review record with findings, risk, and owners.

## What a Well-Architected framework is (and is not)

A Well-Architected framework (WAF) is a **structured set of design principles and review questions** that a platform vendor publishes. It is a checklist your design must survive. It is not a recipe that produces a design.

> WAFs do not tell you *what* to build. They tell you *what to review* once you have a design.

After you have a candidate architecture, you take it through the framework pillar by pillar. Each pillar raises questions such as "what happens if this component fails?" or "who can read this data store, and why?" The answers confirm the design or expose gaps before they become incidents.

## The AWS framework: six pillars through an HLS lens

AWS's framework has six pillars. AWS also publishes a [Healthcare Industry Lens](https://docs.aws.amazon.com/wellarchitected/latest/healthcare-industry-lens/healthcare-industry-lens.html) (first published November 2022) that adds healthcare practices to each pillar and can be added to a review in the AWS Well-Architected Tool.

```mermaid
flowchart LR
  OE["Operational<br/>excellence"] --> HLS1["Runbooks, interface monitoring,<br/>change windows agreed with clinical staff"]
  Sec["Security"] --> HLS2["PHI encryption, least privilege,<br/>audit record, BAA surface"]
  Rel["Reliability"] --> HLS3["RTO and RPO for care continuity,<br/>tested restore, downtime procedure"]
  Perf["Performance<br/>efficiency"] --> HLS4["FHIR query latency,<br/>genomics pipeline throughput"]
  Cost["Cost<br/>optimization"] --> HLS5["Hourly floors and storage meters,<br/>imaging and genomics egress"]
  Sus["Sustainability"] --> HLS6["Data tiering,<br/>batch scheduling"]
```

### Operational excellence

Design for operations from day one.

- Is there a runbook for the three most likely failure modes?
- Can you deploy without downtime? If not, is the maintenance window agreed with clinical staff in advance?
- Are interfaces monitored as interfaces: queue depth, age of the oldest message, acknowledgement error rate, time since the last message on each feed? A silent ADT feed is an incident even when every server is healthy. See [observability for clinical platforms](../10-sa-craft/07-observability-for-clinical-platforms.md).

### Security — the dominant pillar in HLS

A system that touches PHI must pass this pillar before anything else.

- **Encryption.** The Security Rule marks encryption at rest and in transit as *addressable* ([45 CFR 164.312](https://www.ecfr.gov/current/title-45/section-164.312)) and names no algorithm. OCR's January 2025 proposal to make encryption an explicit requirement is still not final as of December 2026. Treat it as required anyway: PHI encrypted to the standard in HHS guidance is not "unsecured", which decides whether a lost copy is a reportable breach. See [HIPAA](../03-compliance/00-hipaa.md).
- **Least privilege and unique identity.** Unique user identification is a *required* specification. Shared service logins on clinical workstations fail this.
- **Emergency access ("break-glass").** An emergency access procedure is also *required*. Design it: who may override, how the reason is captured, and who reviews each use afterwards.
- **Audit controls.** The rule requires mechanisms that record and examine activity (164.312(b)). It does not define the record, so use a standard one (next section).
- **BAA surface.** Count the vendors that touch PHI and must sign a Business Associate Agreement, including logging, monitoring, and model APIs. Fewer is better.
- **Breach notification.** A covered entity must notify affected individuals without unreasonable delay and no later than 60 calendar days after discovery. For a breach of 500 or more individuals it notifies HHS at the same time; for smaller breaches it logs them and reports to HHS within 60 days after the end of the calendar year ([45 CFR 164.408](https://www.ecfr.gov/current/title-45/section-164.408)). More than 500 residents of one state or jurisdiction also means notice to prominent media there ([45 CFR 164.406](https://www.ecfr.gov/current/title-45/section-164.406)). A business associate, which a vendor handling PHI is, must notify the covered entity without unreasonable delay and within 60 days of discovery ([45 CFR 164.410](https://www.ecfr.gov/current/title-45/section-164.410)); the BAA often sets a shorter deadline. The workflow needs a count of affected individuals, which depends on the audit record.
- **Risk analysis.** An accurate and thorough risk analysis is *required* (164.308(a)(1)). A WAF review feeds it; it does not replace it.

### Reliability

Downtime in healthcare has clinical consequences, and the Security Rule requires a contingency plan with a data backup plan, a disaster recovery plan, and an emergency-mode operation plan ([45 CFR 164.308(a)(7)](https://www.ecfr.gov/current/title-45/section-164.308)).

- What are the **RTO** (Recovery Time Objective) and **RPO** (Recovery Point Objective)? A medication-administration system tolerates far less than a reporting dashboard.
- Is it multi-AZ? Have you tested the *restore*, not only the backup?
- Does it **fail safe**? If a CDS Hooks service is slow or down, the EHR workflow must continue without the advice, not block.
- What is the **downtime procedure** for the people who use it: what they read, where they write, and how data is back-entered? [Health system operations](../00-orientation/04-health-system-operations.md) covers the operational side, including the 2024 Change Healthcare outage, where a third party failed and hospital cash flow stopped.
- Which external dependencies can stop you (clearinghouse, identity provider, a single cloud region)?

### Performance efficiency

- What is FHIR query latency at the 99th percentile under expected load, and what are the service quotas?
- Can the genomics pipeline finish within the clinical reporting turnaround?
- Are DICOM images on the storage tier that matches how often they are read?

### Cost optimization

- Have you read the meters? For AWS HealthLake the bill is driven by an hourly charge per data store and by storage, not by request volume. See the worked model in [Trade-offs, TCO & cost](./03-tradeoffs-tco.md).
- Are large genomics and imaging files tiered as they age?
- Do Snowflake warehouses and Databricks clusters suspend when idle?

### Sustainability

- Can batch workloads (genomics pipelines, nightly ETL) be scheduled and right-sized rather than run on always-on capacity?
- Is aged data moved to colder storage?

## The healthcare audit record the frameworks do not give you

Generic guidance says "enable logging". A privacy officer asks a narrower question: *who looked at which patient's record, when, from where, and for what purpose?* Infrastructure logs rarely answer it in one place. Two standards do:

- **FHIR `AuditEvent`** is the resource that carries one audit record.
- **IHE ATNA** (Audit Trail and Node Authentication) is the long-standing profile for secure audit transport, and **IHE BALP** (Basic Audit Log Patterns, a trial-implementation guide) defines `AuditEvent` profiles for common cases such as a RESTful read with an OAuth token.

A break-glass read, as an R4 `AuditEvent`:

```json
{
  "resourceType": "AuditEvent",
  "type": {
    "system": "http://terminology.hl7.org/CodeSystem/audit-event-type",
    "code": "rest"
  },
  "subtype": [{
    "system": "http://hl7.org/fhir/restful-interaction",
    "code": "read"
  }],
  "action": "R",
  "recorded": "2026-12-21T03:14:07Z",
  "outcome": "0",
  "purposeOfEvent": [{
    "coding": [{
      "system": "http://terminology.hl7.org/CodeSystem/v3-ActReason",
      "code": "BTG",
      "display": "break the glass"
    }],
    "text": "Patient unresponsive in ED; no treatment relationship on record"
  }],
  "agent": [{
    "who": { "reference": "Practitioner/dr-4411" },
    "requestor": true,
    "network": { "address": "10.20.4.17", "type": "2" }
  }],
  "source": { "observer": { "reference": "Device/fhir-gateway-1" } },
  "entity": [{ "what": { "reference": "Patient/pat-88213" } }]
}
```

`type`, `recorded`, `agent.requestor`, and `source.observer` are mandatory in R4. The `purposeOfEvent` code marks the read as an override, and its `text` carries the clinician's stated reason. R4 defines no search parameter for `purposeOfEvent` (or for `agent.purposeOfUse`), so a standard FHIR search cannot list last night's overrides: query the audit store directly or define a custom `SearchParameter` (R5 adds a `purpose` search parameter). Design decisions that follow: the gateway or FHIR server writes the record, not the client; the store is append-only and separate from the systems it audits; and someone is assigned to review break-glass events. Retention is your decision, because 164.312(b) sets no period (see [HIPAA](../03-compliance/00-hipaa.md)). [API management](../08-integration/02-api-management.md) shows where the record is produced.

## How the other frameworks compare

The frameworks overlap heavily, but they are not identical. Pillar names as of December 2026:

| Theme | AWS (6) | Google Cloud (6) | Azure (5) |
| --- | --- | --- | --- |
| Operations | Operational excellence | Operational excellence | Operational Excellence |
| Security | Security | Security, privacy, and compliance | Security |
| Reliability | Reliability | Reliability | Reliability |
| Performance | Performance efficiency | Performance optimization | Performance Efficiency |
| Cost | Cost optimization | Cost optimization | Cost Optimization |
| Sustainability | Sustainability | Sustainability | Not a pillar; separate sustainability guidance |

Google Cloud adds cross-pillar perspectives (AI and ML, agentic AI, financial services); it lists none for healthcare. AWS has the Healthcare Industry Lens.

Data platforms publish their own:

- **Databricks** has seven pillars: the five common ones (its security pillar is "Security, privacy, and compliance") plus **Data and AI governance** and **Interoperability and usability**. Those two are worth borrowing on any platform, because they name concerns the cloud frameworks leave implicit ([governance & data contracts](../05-data-platforms/03-governance-contracts.md); [FHIR profiles](../02-interoperability/06-fhir-profiles-us-ca.md)).
- **Snowflake** publishes a Well-Architected Framework with five pillars: security and governance, operational excellence, reliability, performance, and cost optimization.

For a multi-cloud design, review against the framework of the **primary** platform, then check the others for the pillars it lacks.

## Worked example: a review record

A review is useful only if it leaves a record. Below is an abridged record for the [FHIR interoperability platform](../09-reference-architectures/01-fhir-interop.md): an interface engine, a converter, a managed FHIR store, and an API gateway.

| Pillar | Question | Finding | Risk | Action and owner |
| --- | --- | --- | --- | --- |
| Security | Can we list who read one patient's record last month? | Gateway access logs exist; no `AuditEvent`, no patient identifier in the log | High | Emit BALP-style `AuditEvent` at the gateway — platform team |
| Security | Is break-glass designed? | Override exists in the app; no reason captured, no review | High | Capture reason code; weekly review — privacy officer |
| Reliability | What do nurses do if the FHIR store is down for four hours? | No downtime procedure; app shows an error | High | Read-only cached census; written procedure; drill — nursing informatics |
| Reliability | Has a restore been tested? | Backups enabled; never restored | Medium | Quarterly restore test with a measured RTO — operations |
| Operations | Would we notice a silent ADT feed? | Server metrics only | Medium | Alert on time since last message per feed — integration team |
| Cost | Which meter dominates? | Storage and three always-on stores | Low | Move documents to object storage; review dev stores — architect |
| Performance | Do quotas cover peak load? | Not checked | Medium | Load test against published quotas — platform team |

Three high-risk findings, each with an owner, are worth more than a completed questionnaire. Feed them into the risk analysis and the backlog.

## Failure modes

- **Review as ceremony.** Every question answered "yes" and no finding recorded.
- **Reviewing before there is a design**, or after it is built and cannot change.
- **Stopping at the generic pillars.** The audit record, break-glass, and clinical downtime are not prompted by default.
- **Treating the review as the HIPAA risk analysis.** They overlap, but the risk analysis is a required, documented process of its own.
- **Equating frameworks.** Assuming sustainability or governance is covered because "all the frameworks are the same".

## Lab

A self-contained exercise; no repository is needed.

1. Take a design you know, or the FHIR interoperability reference architecture.
2. Write one finding per pillar in the format of the review record: question, finding, risk, action, owner.
3. Add the three healthcare rows: audit record, break-glass, downtime.
4. Rewrite the `AuditEvent` above for a failed search by an app acting without a user. Which elements change? (At least `subtype`, `action`, `outcome`, `agent.who`, and `purposeOfEvent`.)

## Design guidance

1. **Review a candidate design, pillar by pillar, and write the findings down** with risk and owner.
2. **Do Security first.** A fast, cheap, reliable system that leaks PHI is not deployable.
3. **Add the healthcare rows** the frameworks omit: standard audit record, break-glass with review, downtime procedure, external dependencies.
4. **Use the primary platform's framework and tool**, plus the AWS Healthcare Industry Lens where it applies.
5. **Borrow governance and interoperability** from the Databricks framework on any platform.
6. **Re-run the review** when the design, the volume, or the regulations change.

## Check yourself

1. Why is Security the dominant pillar in HLS compared with a generic SaaS system?
2. A breach affects 120 patients. When must the individuals be told, and when must HHS be told? What changes at 500?
3. Which pillar exists in the AWS and Google Cloud frameworks but not in Azure's five?
4. Name the two pillars Databricks adds, and say why they matter outside Databricks.
5. Which four elements of an R4 `AuditEvent` are mandatory, and what does `purposeOfEvent` = `BTG` record?
6. What does "fail safe" mean for a CDS service called by an EHR?
7. A genomics pipeline runs for 6 hours and costs \$400 a run. Which pillars does that touch, and what question do you ask under each?

## Further reading

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and the [Healthcare Industry Lens](https://docs.aws.amazon.com/wellarchitected/latest/healthcare-industry-lens/healthcare-industry-lens.html)
- [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework)
- [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars)
- [Databricks well-architected framework](https://docs.databricks.com/aws/en/lakehouse-architecture/well-architected)
- [Snowflake Well-Architected Framework](https://www.snowflake.com/en/product/use-cases/well-architected-framework/)
- [FHIR R4 AuditEvent](https://hl7.org/fhir/R4/auditevent.html) and [IHE Basic Audit Log Patterns](https://profiles.ihe.net/ITI/BALP/index.html)
- [45 CFR 164.308](https://www.ecfr.gov/current/title-45/section-164.308), [164.312](https://www.ecfr.gov/current/title-45/section-164.312), and [164.408](https://www.ecfr.gov/current/title-45/section-164.408)
- [AWS HIPAA-eligible services reference](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)
