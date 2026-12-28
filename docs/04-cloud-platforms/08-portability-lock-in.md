# Cloud portability & avoiding lock-in

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Weigh vendor lock-in against the productivity of managed services, deliberately.
- Use open standards (FHIR, OMOP, Iceberg or Delta, DICOM) as the portability layer across the platforms in this part.
- Say which parts of a platform are not portable even when the data is.
- Produce an exit-cost estimate for a platform decision and recognise when repatriation is engineering and when it is fashion.

## Lock-in is a trade-off, not automatically a mistake

Having read the [AWS](./01-aws.md), [GCP](./02-gcp.md), [Azure](./03-azure.md), [Databricks](./04-databricks.md) and [Snowflake](./05-snowflake.md) chapters, you know that each platform's proprietary managed services (HealthLake, the Cloud Healthcare API, Azure Health Data Services, Unity Catalog, Cortex) are what make it valuable and what make leaving it expensive. Lock-in is not automatically wrong. In the build-versus-buy terms of [Trade-offs, TCO & cost](../01-foundations/03-tradeoffs-tco.md), you are trading portability for velocity and lower operational burden. The job is to make that trade deliberately, not to discover it when a contract renewal, an executive mandate or a vendor's retirement notice forces a move.

Three developments make this a live question in 2026:

- **Workloads are moving in both directions.** Foundry's 2026 Cloud Computing Study, as reported by CIO.com in November 2026, found that 66% of IT decision-makers had moved or planned to move some workloads out of public cloud, while 74% said their organisations had accelerated cloud migration in the previous year. Respondents cited security, cost, performance and sovereignty as reasons. Read these as survey responses about "some workloads", not as evidence of a general exit.
- **Regulators have targeted switching costs.** The EU Data Act has applied since 12 September 2025; from 12 January 2027 cloud providers may not charge customers for switching, including data egress charges for the switch. In the UK, the Competition and Markets Authority's cloud market investigation published its final decision on 31 July 2025, analysed egress fees and other switching barriers, and recommended that the CMA consider designating AWS and Microsoft with strategic market status. What followed, [announced on 31 March 2026](https://www.gov.uk/government/news/cma-announces-package-of-actions-on-business-software-and-cloud-services), was not a cloud designation: AWS and Microsoft committed to voluntary steps on egress fees and interoperability, which the CMA keeps under review, and the CMA opened an investigation into Microsoft's business software instead. In that case it [proposed designating Microsoft on 16 October 2026](https://www.gov.uk/government/consultations/proposed-decision-sms-investigation-into-microsofts-business-software-ecosystem), with a final decision due by 13 February 2027.
- **Vendors withdraw services.** The [capability map](./00-overview-capability-map.md) lists eleven health-specific cloud services or features that were retired, deprecated or closed to new customers between January 2025 and December 2026. For an HLS architect this, more than price, is the practical reason to care about portability: the vendor may leave you before you leave the vendor.

An HLS SA should be able to answer "what would it cost us to leave this platform, and how long would it take?" for any major design decision.

## The portability layer: open standards over proprietary services

The lowest-lock-in HLS architecture uses open standards at the layers where data and contracts live, with cloud-specific managed services as an implementation choice behind them.

```mermaid
flowchart TB
  subgraph Portable["Portable layer (same everywhere)"]
    FHIR["FHIR R4 (clinical API and bulk NDJSON)"]
    OMOP["OMOP CDM (analytics model)"]
    Tables["Apache Iceberg or Delta (open table formats)"]
    DICOM["DICOM and DICOMweb (imaging)"]
  end
  subgraph Vendor["Vendor-specific (replaceable underneath)"]
    AWS["HealthLake, S3 Tables"]
    GCP["Cloud Healthcare API, BigQuery"]
    Azure["Health Data Services, Fabric"]
    DBX["Unity Catalog"]
    SF["Cortex, Horizon"]
  end
  Portable -.->|"implemented on"| Vendor
```

- **FHIR R4** as the clinical API contract means consumers depend on the FHIR shape, not on a specific managed store (see [FHIR](../02-interoperability/01-fhir.md)). Replacing the store is then a migration project, not a rewrite of every consumer. It is not free: managed FHIR servers differ in supported search parameters, operations, authorisation set-up and bulk-export behaviour. Compare their `CapabilityStatement` documents and test your actual queries before assuming equivalence.
- **OMOP CDM** as the analytics model (see [OMOP on cloud](../05-data-platforms/01-omop-on-cloud.md)) means cohort definitions and the OHDSI tools carry across engines. SQL dialect differences remain, which is why OHDSI tooling translates SQL per platform.
- **Iceberg or Delta** as the table format keeps data readable by more than one engine. All five platforms in this part now read or write Iceberg in some form (S3 Tables on AWS, Iceberg tables in BigQuery, OneLake shortcuts in Fabric, managed Iceberg tables in Unity Catalog, Iceberg tables in Snowflake). See [Variant store on AWS](../07-genomics/03-variant-store-aws.md) for a worked example.
- **DICOM and DICOMweb** for imaging: keep the original DICOM objects, not only a vendor's derived representation.
- **Terraform or OpenTofu** make the workflow and language portable. The resource definitions are still provider-specific: a HealthLake data store and an Azure FHIR service are different resources. Portable IaC lowers the cost of a move; it does not remove it.

## What is not portable

Being honest about this list is most of the value of the exercise.

| Layer | Portable? | What a move costs |
| --- | --- | --- |
| Data in open formats (NDJSON, Parquet, Iceberg or Delta, DICOM) | Yes | Transfer time and validation |
| Data in proprietary storage (native warehouse tables, managed stores without bulk export) | Only through export | Export jobs, format conversion, reconciliation |
| API contract (FHIR, DICOMweb) | Mostly | Conformance differences, client re-testing |
| Transformation code (SQL, Spark, dbt) | Partly | Dialect and runtime differences, re-testing |
| Governance policies (masks, row filters, tags, IAM) | No | Re-implementation and re-audit on the new platform |
| Orchestration, monitoring, CI/CD | No | Rebuild |
| Identity integration and network (private links, circuits) | No | Rebuild and security review |
| AI layer (prompts, evaluations, fine-tuned models, vendor model IDs) | Prompts and evaluation sets yes; hosted model behaviour no | Re-evaluation against the new model; possible revalidation |
| Compliance evidence (BAA scope, HITRUST inheritance, validation records) | No | New contracts, new evidence, GxP revalidation where it applies |

Two rows are routinely forgotten. **Governance policies** are the PHI controls; moving the data without re-creating and re-testing them is a privacy incident waiting to happen. **Compliance evidence** is tied to a platform: a validated GxP system or a HITRUST scope does not transfer with the data. See [HITRUST](../03-compliance/01-hitrust.md) and [GxP and 21 CFR Part 11](../03-compliance/02-gxp-part11.md).

## Worked example: pricing the exit

A provider runs a clinical analytics platform on one cloud: a managed FHIR store, 40 TB of lakehouse tables in an open format, 120 transformation jobs, 30 governed tables with masking policies, and one generative-AI feature on a hosted model. The effort figures below are **illustrative planning assumptions**; replace them with your own. The structure is what you reuse.

| Exit item | Basis | Estimate |
| --- | --- | --- |
| Data transfer, 40 TB | 3.2 × 10^14 bits at 70% of a 1 Gbps link (method in [On-premises & hybrid](./06-on-prem-hybrid.md)) | about 5.3 days of link time |
| Data transfer charges | Provider's exit programme or, in the EU from 12 January 2027, no switching charge | Request the waiver in writing; budget list-price egress if it is refused |
| FHIR store migration | Bulk export, import, reconcile counts and references, re-test clients | 4 person-weeks |
| Transformation jobs | 120 jobs × 1.5 days average to port and re-test | 180 person-days |
| Governance policies | 30 tables × 1 day to re-create and verify masks, filters and grants | 30 person-days |
| Orchestration, monitoring, CI/CD | Rebuild | 6 person-weeks |
| AI feature | Re-run the evaluation set on the new model, adjust prompts, clinical sign-off | 4 person-weeks |
| Compliance | New BAA, updated risk analysis, re-collected evidence | 4 person-weeks |
| Parallel run | Two platforms for 3 months | 3 months of duplicate platform cost |

Summing the labour: 180 + 30 person-days is 210 days, or 42 person-weeks; the other four labour items add 18 person-weeks; total about 60 person-weeks, a little over a person-year, plus three months of duplicate run cost. Three things follow:

1. **Egress is not the main cost.** AWS, Google Cloud and Microsoft Azure all run programmes that waive data-transfer charges for customers leaving, and the EU Data Act removes switching charges from January 2027. Read the conditions first: [Azure's](https://azure.microsoft.com/en-us/pricing/details/data-transfers/), for example, is claimed through a support request and was announced in March 2024 with [a 60-day transfer window and cancellation of all the account's subscriptions](https://www.itpro.com/cloud/cloud-computing/microsoft-scraps-egress-fees-for-azure-was-its-hand-forced-by-google-and-aws). People and parallel running dominate.
2. **The estimate is sensitive to one line.** Transformation jobs are 180 of 210 days in the first sum. Keeping that code in portable SQL with tests is the cheapest lock-in reduction available.
3. **The number is useful even if you never leave.** It goes in the platform ADR (see [C4 and ADRs](../01-foundations/02-c4-and-adrs.md)) as a risk disclosure and is a factual basis for renewal negotiations.

## When repatriation or multi-cloud is the right call

- **Cost at scale, for steady workloads.** The best-known public example is 37signals, which originally projected about $7 million in savings over five years from moving its applications off AWS onto owned hardware and in October 2024 raised the projection to more than $10 million. Note what kind of evidence this is: a company's own projection, for a software business with stable load and an experienced operations team, with no PHI and no clinical uptime obligations. It shows that repatriation can pay; it does not show that it would for a hospital.
- **Regulatory or residency requirements** that a provider cannot satisfy in a region (see [Regional compliance](../03-compliance/05-regional-compliance.md)) can force a second provider or on-premises deployment.
- **Negotiating position.** A credible, costed ability to move changes the renewal conversation. This is an argument from experience; we know of no public, quantified study of its effect, so do not quote a savings figure for it.
- **Service withdrawal.** When a vendor retires the service you built on, portability decides whether the response is a component swap or a re-platforming.
- **When it is the wrong call.** Repatriating or adding a second cloud without the operational maturity to run it usually costs more than it saves. Read the trade-offs in [On-premises & hybrid](./06-on-prem-hybrid.md) first.

## Failure modes

- **Portability theatre.** A design that claims to be cloud-agnostic by avoiding every managed service, and so rebuilds a FHIR server, a scheduler and a catalogue badly. You pay the cost of portability every day to avoid a cost you might pay once.
- **Lowest-common-denominator multi-cloud.** Running the same workload on two clouds doubles the security, compliance and skills burden. Multi-cloud by workload (each workload on one platform) is usually the sane form.
- **Open format, closed features.** Iceberg tables written with one engine's extensions, or FHIR resources that depend on one server's custom operations, are only nominally portable. Test a read from a second engine or server.
- **No tested export.** A bulk export that has never been run at full volume is an assumption, not an exit path. Run it once a year and time it.
- **Forgetting the model.** A prompt tuned to one hosted model behaves differently on another. Without a kept evaluation set, an AI feature is locked to its model. See [The GenAI application stack](../06-ai-ml/10-genai-app-stack.md).
- **Contract terms.** Committed-spend agreements and termination clauses can bind more tightly than any technology. Have procurement read the exit terms before signature.

## Lab

A desk exercise using a design you know.

1. List every managed service in the design. For each, write the open format or standard API through which its data can leave, or "none".
2. Fill in the "What is not portable" table for your design, replacing the generic cost column with your own estimate.
3. Compute transfer time for your largest dataset on the link you actually have.
4. Produce the exit-cost table as in the worked example and total it in person-weeks.
5. Identify the single line that dominates and write one design change that would halve it.

Success criterion: an exit estimate with a total, a dominant line item, and one concrete change, short enough to paste into an ADR.

## Design guidance

1. **Keep proprietary services at the edges, not in the core.** Let the FHIR store, the warehouse engine and the compute layer be replaceable; keep the data model (FHIR, OMOP), the stored formats and the transformation logic portable.
2. **Price the exit even if you do not plan to leave**, and record it in the ADR with the date.
3. **Test the exit path.** Run a full bulk export and a read from a second engine on a schedule.
4. **Treat governance policies and evaluation sets as migratable assets**: keep them as code in version control, not only as platform configuration.
5. **Do not multi-cloud for its own sake.** Two platforms neither team can run well is a worse trade than accepted lock-in.
6. **Revisit at renewal and at every vendor deprecation notice**, not on every design decision.

## Check yourself

1. Why is choosing a proprietary managed service not automatically a mistake, even knowing it creates lock-in?
2. Name four open standards or formats this chapter identifies as the portability layer, and one caveat that applies to FHIR portability.
3. Which two rows of the "What is not portable" table are most often forgotten, and why do they matter for PHI and for regulated systems?
4. In the worked example, which line item dominates the labour estimate, and what is the cheapest way to reduce it?
5. What does the EU Data Act change on 12 January 2027?
6. Give one legitimate reason to repatriate a workload and explain why the 37signals example does not transfer directly to a hospital.

## Further reading

- [Data Act explained (European Commission)](https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained) and [Regulation (EU) 2023/2854](https://eur-lex.europa.eu/eli/reg/2023/2854/oj/eng)
- [CMA cloud services market investigation (GOV.UK case page)](https://www.gov.uk/cma-cases/cloud-services-market-investigation)
- [Cloud repatriation on the rise, but tricky questions remain (CIO.com, November 2026)](https://www.cio.com/article/4245967/cloud-repatriation-on-the-rise-but-tricky-questions-remain.html)
- [Our cloud-exit savings will now top ten million over five years (37signals, October 2024)](https://world.hey.com/dhh/our-cloud-exit-savings-will-now-top-ten-million-over-five-years-c7d9b5bd)
- [Free data transfer out when moving out of AWS](https://aws.amazon.com/blogs/aws/free-data-transfer-out-to-internet-when-moving-out-of-aws/) and [Google Cloud exit free data transfer](https://cloud.google.com/exit-cloud)
- [Apache Iceberg](https://iceberg.apache.org/), [Delta Lake](https://delta.io/) and [OpenTofu](https://opentofu.org/)
- [FHIR R4 CapabilityStatement](https://www.hl7.org/fhir/R4/capabilitystatement.html) and [OMOP Common Data Model](https://ohdsi.github.io/CommonDataModel/)
- [Failure-mode case studies](../10-sa-craft/05-failure-mode-case-studies.md) and [Vendor and RFP evaluation](../10-sa-craft/06-vendor-rfp-evaluation.md)
