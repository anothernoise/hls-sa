# AWS for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Name the purpose-built AWS health services, what each one does, and its availability status as of December 2026.
- Assemble them into a reference architecture for a clinical data platform, including the parts AWS does not provide.
- Size a HealthLake load from the published quotas and choose between API writes and bulk import.
- Reason about the HIPAA shared-responsibility boundary and the GovCloud (US) gap on AWS.

## AWS's HLS positioning

AWS offers the broadest set of purpose-built managed health services of the three hyperscalers: a managed service for each clinical data modality (FHIR, imaging, genomics, clinical text), with the general AWS data and AI stack (S3, Glue, Athena, Redshift, SageMaker AI, Bedrock) underneath. Since March 2026 it also sells a packaged agent product, Amazon Connect Health. This makes AWS a strong default for providers, payers and pharma already on AWS.

> Not every AWS service is HIPAA-eligible. AWS publishes a [HIPAA-eligible services reference](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/) (last updated 14 December 2026 at the time of writing). Design PHI workloads only with services on it, and put the AWS BAA in place first. See [HIPAA](../03-compliance/00-hipaa.md).

## The purpose-built health services

| Service | Modality | What it does | Status (as of December 2026) |
| --- | --- | --- | --- |
| **AWS HealthLake** | FHIR | Managed FHIR R4 data store: REST API, search, FHIR Bulk Data export, SMART on FHIR authorisation, optional integrated medical NLP over text in the store (off by default), SQL access through Athena. | Generally available in eight Regions. The Data Transformation Agent (C-CDA and CSV to FHIR) and duplicate-record linking are **Preview**. |
| **AWS HealthImaging** | DICOM | Managed imaging store. Organises imported DICOM P10 data into image sets, offers DICOMweb-conformant APIs plus cloud-native APIs, returns frames in their stored transfer syntax ([most lossless images are transcoded to HTJ2K by default](https://docs.aws.amazon.com/healthimaging/latest/devguide/supported-transfer-syntaxes.html); lossy JPEG, JPEG XL and video keep their original encoding), and tiers storage automatically. | Generally available in five Regions. |
| **AWS HealthOmics** | Genomics | Managed workflow runs (WDL, Nextflow, CWL), sequence and reference stores. | Workflows and storage generally available. **Variant and annotation stores are closed to new customers since 7 November 2025.** |
| **Amazon Comprehend Medical** | Clinical NLP | Detects medical entities in English text and links them to ICD-10-CM, RxNorm and SNOMED CT. | Generally available. English (US) only. |
| **AWS HealthScribe** | Clinical documentation | Transcribes patient-clinician conversations and drafts clinical notes; an API for software vendors. | Available as part of Amazon Transcribe. Its documentation now points readers to the Amazon Connect Health ambient agent. |
| **Amazon Connect Health** | Agents for patient access and point of care | Five agents: patient verification, appointment management, patient insights, ambient documentation, medical coding. | Generally available since 5 March 2026 in US East (N. Virginia) and US West (Oregon). At launch, verification and ambient documentation were GA and the other three Preview; check each agent's current status. |

Underneath, the general stack:

- **S3** is the lake substrate (FHIR NDJSON exports, DICOM, genomics files). **S3 Tables** provide managed Apache Iceberg tables.
- **Glue, Athena, Redshift** for ETL and analytics; **Lake Formation** for table- and column-level permissions.
- **SageMaker AI** for custom model training and hosting.
- **Amazon Bedrock** for hosted foundation models, and **Bedrock AgentCore** for running agents (runtime, memory, gateway to tools, identity, observability) with any framework or model. Both are on the HIPAA-eligible list. See [Agentic AI](../06-ai-ml/03-agentic-ai.md).

### What was closed and what replaced it

AWS closed HealthOmics **variant stores and annotation stores** to new customers on 7 November 2025; existing customers can keep using them. AWS's stated alternatives are:

1. its reference Glue-based variant ETL (published in the `aws-samples/aws-healthomics-tutorials` repository) writing to **S3 table buckets** (managed Iceberg), queried with Athena, EMR or Redshift;
2. your own Glue jobs, or Hail or Glow on EMR, writing to S3 table buckets;
3. a partner product.

So a new design should not include a HealthOmics variant store. Model variants as Iceberg tables you own; [Variant stores](../07-genomics/02-variant-stores.md) and [Variant store on AWS](../07-genomics/03-variant-store-aws.md) cover the schema and partitioning choices. Re-check the [availability change notice](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html).

## Reference architecture: clinical data platform on AWS

```mermaid
flowchart TB
  EHR["EHR (HL7v2, C-CDA)"] --> IE["Interface engine and FHIR converter"]
  IE --> HL["HealthLake (FHIR R4)"]
  Apps["FHIR and SMART apps"] --> HL
  PACS["Imaging modalities"] --> HI["HealthImaging (DICOM)"]
  Seq["Sequencers"] --> HO["HealthOmics workflows"]
  HL -->|"bulk export NDJSON"| S3["S3 and S3 Tables"]
  HI --> S3
  HO -->|"variants as Iceberg"| S3
  S3 --> AN["Glue / Athena / Redshift"]
  S3 --> AI["SageMaker AI / Bedrock"]
```

Managed services ingest each modality, everything converges on S3, and analytics and AI build on top. Two things in the diagram are yours to provide:

- **HL7v2 ingestion.** HealthLake has no MLLP listener and no HL7v2 input. You run an interface engine (or a converter on Lambda or containers) that receives HL7v2, maps it to FHIR and writes to HealthLake. The preview Data Transformation Agent covers C-CDA and CSV, not HL7v2. See [EHR integration](../08-integration/00-ehr-integration.md).
- **The variant store**, as described above.

CloudTrail records HealthLake actions, including FHIR REST interactions such as read, search, create, update and delete, which is the basis of the access audit trail.

## Worked example: sizing a HealthLake load

A provider needs to backfill 60 million FHIR resources and then keep the store current. Assume an average resource of 4 KB (an assumption to check against your own data). The inputs below are HealthLake's default quotas; several are adjustable on request.

| Quota (default) | Value |
| --- | --- |
| Write requests per data store | 3,000 per second |
| Write capacity consumed | scales with payload size in 1 KB steps; a 4 KB payload uses four times the capacity |
| `transaction` Bundle | consumes twice the write capacity of a `batch` Bundle |
| Resources per `batch` Bundle | 500 |
| Resources per `transaction` Bundle | [100 synchronous](https://docs.aws.amazon.com/healthlake/latest/devguide/managing-fhir-resources-bundle.html) (HTTP 422 above that); 500 asynchronous (`Prefer: respond-async`), not processed in submission order |
| Search requests (GET) per data store | 100 per second |
| Import job | 5,000 GB in total, 50 GB per file, one concurrent import job |

**Backfill through the API.** At 4 KB each, 3,000 units per second is 3,000 ÷ 4 = 750 resources per second. 60,000,000 ÷ 750 = 80,000 seconds, about 22 hours at the full quota with no other writers. With `transaction` Bundles the rate halves to 375 resources per second, about 44 hours.

**Backfill through bulk import.** 60,000,000 × 4 KB is about 240 GB, well inside the 5,000 GB limit of a single import job. Use `StartFHIRImportJob` from S3 for the backfill and keep the API quota for live traffic.

**Steady state.** If the interface engine writes 200 resources per second at 4 KB, it consumes 800 of the 3,000 units, leaving headroom. Requesting strong history consistency doubles consumption per resource.

**Analytics.** A default of 100 search requests per second per data store tells you what the FHIR API is for: transactional access by applications. Population queries belong in Athena over the exported or integrated tables, not in FHIR search loops. Since [18 November 2026](https://docs.aws.amazon.com/healthlake/latest/devguide/releases.html) HealthLake also offers governed query paths from [Databricks](https://docs.aws.amazon.com/healthlake/latest/devguide/integrating-databricks.html) (OpenSharing) and [Snowflake](https://docs.aws.amazon.com/healthlake/latest/devguide/integrating-snowflake.html) (read-only). See [SQL on FHIR](../02-interoperability/07-sql-on-fhir.md).

The decision this produces: bulk import for history, `batch` Bundles for throughput where atomicity is not needed, `transaction` Bundles only where it is, and a quota-increase request filed before go-live if steady-state writes approach the default.

## Compute, batch and HPC

HLS has heavy batch workloads (genomics, imaging AI, large ETL) that need elastic compute beyond the managed services:

- **AWS Batch** schedules containers on EC2 or Fargate and is the common Nextflow executor. Use Spot capacity for steps that tolerate interruption, with on-demand for the critical path.
- **HealthOmics workflows or AWS Batch.** HealthOmics runs WDL, Nextflow and CWL without you operating a workflow engine; choose it when you want managed runs and can live within its quotas (for example a default of 25 concurrent tasks per run and a seven-day maximum run duration, both adjustable). Choose Batch when you need full control or already operate your own pipeline tooling. See [Sequencing pipelines](../07-genomics/00-sequencing-pipelines.md) and [AWS HealthOmics](../07-genomics/01-healthomics.md).
- **EC2 GPU instances and AWS ParallelCluster** for imaging AI, [Parabricks](./07-nvidia.md) and Slurm-style HPC that mirrors an on-premises cluster, useful in [hybrid](./06-on-prem-hybrid.md) bursting.
- **EKS, Fargate and Lambda** for the services tier and event handlers.

Keep batch compute in the same Region as the S3 data to avoid transfer charges on terabyte-scale files (see [Trade-offs and TCO](../01-foundations/03-tradeoffs-tco.md)).

## HIPAA shared responsibility on AWS

AWS's BAA covers the HIPAA-eligible services. Configuration remains yours:

- **Encryption.** S3 server-side encryption, KMS keys for HealthLake and HealthImaging, TLS in transit.
- **Access.** Least-privilege IAM, MFA, S3 Block Public Access, VPC endpoints for service traffic.
- **Audit.** CloudTrail enabled in all Regions, with S3 data events for buckets that hold PHI; logs written to a bucket with S3 Object Lock. HIPAA's six-year retention requirement applies to required documentation; keeping access logs for six years is a widely used convention, so set the retention period as an explicit policy decision.
- **Network.** Keep PHI workloads in private subnets and reach managed services through PrivateLink.

Codify this as infrastructure as code so the controls are uniform and can be evidenced, which is what a [HITRUST](../03-compliance/01-hitrust.md) assessor asks for. The Landing Zone Accelerator on AWS has a healthcare-specific deployment that gives a multi-account starting point.

## The GovCloud (US) gap

A common shortcut is "federal customer, therefore AWS GovCloud, therefore the AWS health services". The second step fails. As of December 2026 the published endpoint lists show:

| Service | Regions with endpoints | GovCloud (US) |
| --- | --- | --- |
| HealthLake | Eight commercial Regions (three US, Canada, Ireland, London, Mumbai, Sydney) | None listed |
| HealthImaging | Five commercial Regions (N. Virginia, Oregon, Ireland, London, Sydney) | None listed |
| HealthOmics | Ten commercial Regions; storage and analytics endpoints in a subset | None listed |
| Comprehend Medical | Commercial Regions and GovCloud | [Available in US-West](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-cmpm.html), with its own default throughput quotas |

A GovCloud customer can therefore use Comprehend Medical as it is, but builds the equivalent of the other three from general services: an open-source or commercial FHIR server on containers, DICOM on S3 with a third-party archive, and workflows on AWS Batch. The US commercial Regions do offer FIPS endpoints for HealthLake, HealthImaging and HealthOmics, which matters for some federal requirements but is not the same as a GovCloud authorisation. Confirm the customer's actual requirement (FedRAMP level, region restriction) before assuming either path, and check the [FedRAMP services-in-scope page](https://aws.amazon.com/compliance/services-in-scope/FedRAMP/).

## Failure modes and trade-offs

- **Designing on a closed or preview feature.** Variant stores are closed to new customers; the Data Transformation Agent and several Connect Health agents are or were Preview. Preview features are often outside compliance scope.
- **Region mismatch.** HealthImaging is in five Regions and HealthLake in eight. A data-residency requirement outside those Regions removes the service from the design.
- **Using the FHIR store as a warehouse.** See the search quota above.
- **Assuming integrated NLP is on, or free of consequences.** It is [off by default on every data store](https://docs.aws.amazon.com/healthlake/latest/devguide/integrating-nlp.html) and is enabled through an AWS support case. It writes extracted entities back as FHIR resources that you can read by id but not find with FHIR search; query the NLP output through Athena. Decide whether machine-extracted codes should sit beside clinician-entered data, and label their provenance. See [Clinical NLP](../06-ai-ml/00-clinical-nlp.md).
- **Service coupling.** The more of the purpose-built services you adopt, the more of your design depends on their roadmap. Keep the durable copy of data in open formats in S3 (NDJSON, Parquet or Iceberg, DICOM P10). See [Portability and lock-in](./08-portability-lock-in.md).
- **Egress on genomics and imaging.** Moving terabytes out of a Region is slow and billed. Bring compute to the data.

## When AWS is the right call

- The customer is already on AWS and the workload spans several modalities.
- They want managed genomics workflow runs; HealthOmics is the only such service left among the hyperscalers.
- Comprehend Medical's English-language entity extraction and ontology linking fits the NLP need.
- Not automatically for GovCloud (US) requirements; see above.

## Lab

- [`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws) is a public starter lab: four variant-store designs on S3 (S3 Tables, self-managed Iceberg, Delta Lake, Hail), joined to OMOP data, with a FastAPI service and a Dash explorer. It is the hands-on companion to the variant-store replacement described above.
- For a genomics pipeline, use the public upstream [`nf-core/rnaseq`](https://github.com/nf-core/rnaseq) and run its `test` profile locally before porting it to HealthOmics or Batch.
- Desk exercise: redo the sizing example with your own numbers (resource count, average size from a sample of NDJSON, peak writes per second) and state which quota you would ask AWS to raise.

## Design guidance

- Start from the HIPAA-eligible list and the per-service Region list, not from the service catalogue.
- Use HealthLake for transactional FHIR access and bulk interchange; run analytics on S3, Athena and Redshift.
- Bulk-import history, write live data in `batch` Bundles unless atomicity is required, and plan quota increases before go-live.
- Model variants and other derived data as Iceberg tables you own.
- Treat Preview agents and features as roadmap until they are generally available and in compliance scope.
- For federal work, confirm Region and authorisation requirements before proposing the purpose-built services.

## Check yourself

1. A provider wants FHIR APIs, an imaging archive and genomics workflows on AWS. Which three purpose-built services map to these, and where does the data converge?
2. What happened to HealthOmics variant and annotation stores on 7 November 2025, and what does AWS recommend instead?
3. In the sizing example, why is bulk import preferred for the backfill, and how does a `transaction` Bundle change write throughput?
4. HealthLake receives no HL7v2. What must you add to the architecture to ingest an ADT feed?
5. You enable HealthLake and assume HIPAA is "handled because AWS signed a BAA". Name three configuration responsibilities that are still yours.
6. Why can a customer restricted to AWS GovCloud (US) not adopt HealthLake, HealthImaging and HealthOmics as described?

## Further reading

- [What is AWS HealthLake?](https://docs.aws.amazon.com/healthlake/latest/devguide/what-is.html) and [HealthLake endpoints and quotas](https://docs.aws.amazon.com/healthlake/latest/devguide/quotas.html)
- [What is AWS HealthImaging?](https://docs.aws.amazon.com/healthimaging/latest/devguide/what-is.html) and [HealthImaging endpoints and quotas](https://docs.aws.amazon.com/healthimaging/latest/devguide/endpoints-quotas.html)
- [What is AWS HealthOmics?](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html) and [HealthOmics endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html)
- [HealthOmics variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)
- [What is Amazon Comprehend Medical?](https://docs.aws.amazon.com/comprehend-medical/latest/dev/comprehendmedical-welcome.html)
- [Introducing Amazon Connect Health](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-connect-health-agentic-ai-healthcare/)
- [Amazon Bedrock AgentCore overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [AWS HIPAA-eligible services reference](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)
- [Architecting for HIPAA Security and Compliance on AWS](https://docs.aws.amazon.com/whitepapers/latest/architecting-hipaa-security-and-compliance-on-aws/architecting-hipaa-security-and-compliance-on-aws.html)
- [AWS Well-Architected Healthcare Industry Lens](https://docs.aws.amazon.com/wellarchitected/latest/healthcare-industry-lens/healthcare-industry-lens.html)
- [Landing Zone Accelerator on AWS](https://docs.aws.amazon.com/solutions/landing-zone-accelerator-on-aws/)
