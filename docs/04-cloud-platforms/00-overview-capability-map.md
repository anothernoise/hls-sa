# Cloud capability map for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Identify which platform has a first-party managed service for each major HLS capability area, and which cells are empty.
- Check the lifecycle status of a health-specific cloud service before you design around it.
- Apply selection heuristics, and a weighted decision table, to narrow five platforms to one or two realistic candidates.
- Know when to reach for Databricks or Snowflake independently of the underlying cloud.

## Why a capability map first

The next chapters cover each platform in depth. Before going there, you need a one-page model of what each platform specialises in for HLS, so you can narrow from five options to one or two realistic candidates for a given customer.

> No platform excels at everything. Your job is to match the platform to the problem, not to defend a favourite.

One warning before the table. Health-specific cloud services have a short shelf life. Between January 2025 and December 2026 the three hyperscalers retired, deprecated or closed to new customers eleven health-specific services or features (listed in [What was retired](#what-was-retired-and-what-replaced-it) below), and renamed their AI platforms along the way. Treat every cell in this chapter as a statement that was true in December 2026 and re-check the vendor page linked beside it before it goes into a proposal.

## The capability map

```mermaid
flowchart TB
  subgraph Managed["Managed clinical services"]
    FHIR["Managed FHIR store"]
    Genomics["Genomics pipeline"]
    NLP["Clinical NLP"]
    Imaging["Medical imaging / DICOM"]
  end
  subgraph Data["Data and analytics"]
    Lake["Data lakehouse"]
    DW["Data warehouse"]
    Gov["Data governance"]
  end
  subgraph AI["AI and ML"]
    ML["ML platform"]
    LLM["LLM / foundation models"]
  end
  subgraph Comp["Compliance"]
    BAA["HIPAA BAA"]
    HITRUST["HITRUST / FedRAMP"]
    GxP["GxP / 21 CFR Part 11"]
  end
```

Status of every cell is **as of December 2026**. "—" means no first-party service: you use open source, a partner product, or the underlying cloud's service.

| Capability | AWS | Google Cloud | Azure | Databricks | Snowflake |
| --- | --- | --- | --- | --- | --- |
| **Managed FHIR store** | AWS HealthLake (FHIR R4) | Cloud Healthcare API FHIR stores (DSTU2, STU3, R4, R5) | Azure Health Data Services FHIR service (R4) | — | — |
| **HL7v2 ingestion** | — (HealthLake takes no HL7v2; run an interface engine or converter) | Cloud Healthcare API HL7v2 stores (you run the MLLP adapter and the FHIR conversion) | — (FHIR service `$convert-data` converts messages; you run the MLLP endpoint) | — | — |
| **Genomics workflows** | AWS HealthOmics (workflows and sequence storage) | — (run Nextflow or dsub on Batch) | — (run pipelines on Azure Batch or CycleCloud) | — (runs on Spark clusters) | — |
| **Clinical NLP** | Amazon Comprehend Medical | — (Gemini models; open MedGemma) | Text Analytics for health (Azure Language) | — (partner libraries or hosted models) | — (Cortex AI functions, general purpose) |
| **Medical imaging / DICOM** | AWS HealthImaging | Cloud Healthcare API DICOM stores | Azure Health Data Services DICOM service | — | — |
| **De-identification** | Comprehend Medical `DetectPHI` (detects PHI; you redact) | Cloud Healthcare API de-identification (dataset, FHIR and DICOM stores) | Azure Health Data Services de-identification service (text); FHIR service de-identified export | — (partner libraries) | — (general-purpose `AI_REDACT` and masking) |
| **Data lakehouse** | S3 and S3 Tables (Iceberg) | BigQuery and Cloud Storage | OneLake (Microsoft Fabric) on ADLS Gen2 | Delta Lake (native) | Snowflake tables and Apache Iceberg tables |
| **Data warehouse** | Amazon Redshift | BigQuery | Fabric Data Warehouse | Databricks SQL | Snowflake (native) |
| **Data governance** | AWS Lake Formation | Knowledge Catalog (formerly Dataplex) | Microsoft Purview | Unity Catalog | Snowflake Horizon Catalog |
| **ML platform** | Amazon SageMaker AI | Gemini platform (formerly Vertex AI) | Azure Machine Learning | MLflow and Model Serving | Snowflake ML |
| **Foundation models** | Amazon Bedrock | Gemini platform (Gemini, Model Garden) | Azure OpenAI in Microsoft Foundry | Foundation Model APIs (Databricks-hosted) | Cortex AI functions |
| **HIPAA BAA** | Yes, eligible services only | Yes, covered products only | Yes, through the Product Terms | Yes, with the compliance security profile | Yes, signed BAA; Business Critical edition is the one built for PHI |

Three cells are places where an older slide deck will mislead you:

- **Google Cloud has no first-party clinical NLP API.** The Healthcare Natural Language API was shut down on 27 May 2026; Google points customers to a generally available Gemini model instead. See [GCP for HLS](./02-gcp.md).
- **Google Cloud and Azure have no managed genomics service.** Cloud Life Sciences was shut down in July 2025 (Batch is the successor) and Microsoft Genomics was retired in January 2025. Only AWS still sells a purpose-built genomics service, and its variant and annotation stores are closed to new customers.
- **Databricks hosts foundation models itself** through its Foundation Model APIs (pay-per-token and provisioned throughput); it is not a "via partner" cell.

### The compliance rows, stated precisely

A "Yes" in a compliance row hides the part that matters, so read these as conditions, not badges.

- **HIPAA.** All five vendors will act as a business associate, but each BAA covers a *list* of services. AWS and Google publish theirs; on Azure the BAA comes with the Product Terms; Databricks applies its BAA when you enable the compliance security profile; Snowflake requires a signed BAA before any PHI is stored and positions Business Critical edition (or higher) for PHI. A service that is not on the list is out of bounds for PHI even though the account has a BAA. See [HIPAA](../03-compliance/00-hipaa.md).
- **HITRUST.** Each vendor holds a HITRUST certification for a defined scope of services. What you inherit is a set of controls for those services, not a certification of your workload. See [HITRUST](../03-compliance/01-hitrust.md).
- **GxP / 21 CFR Part 11.** There is no GxP certification for a cloud provider; AWS says so explicitly on its GxP page. Vendors publish qualification guidance, and the regulated company validates its own system. See [GxP and Part 11](../03-compliance/02-gxp-part11.md).
- **FedRAMP and US government regions.** Authorisation is per service and per region. As of December 2026 AWS HealthLake, HealthOmics and HealthImaging list no GovCloud (US) endpoints, so a GovCloud customer has to assemble those three capabilities from general services. Amazon Comprehend Medical, also described in the [AWS chapter](./01-aws.md), [is available in AWS GovCloud (US-West)](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-cmpm.html).

## What was retired and what replaced it

| Service | Status (December 2026) | Vendor's stated path | Page to re-check |
| --- | --- | --- | --- |
| Google Healthcare Natural Language API | Deprecated 27 May 2025, shut down 27 May 2026 | A generally available Gemini model | [Cloud Healthcare API deprecations](https://docs.cloud.google.com/healthcare-api/docs/deprecations) |
| Google MedLM | Access ended 29 September 2025 | None named; MedGemma is the open model family | [MedLM overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/medlm/overview) |
| Google Healthcare Data Engine | Deprecated; unavailable from 30 September 2025 | None named | [HDE pricing page notice](https://cloud.google.com/healthcare-api/healthcare-data-engine/pricing) |
| Google Cloud Life Sciences | Shut down July 2025 | Batch | [Batch documentation](https://docs.cloud.google.com/batch/docs/get-started) |
| Google Agent Search for healthcare (formerly Vertex AI Search for Healthcare) | Deprecated; unavailable after 15 May 2027 | None named | [Healthcare search app page](https://docs.cloud.google.com/generative-ai-app-builder/docs/create-app-hc) |
| Azure API for FHIR | Retired (Azure Government until 29 October 2027) | Azure Health Data Services FHIR service | [Azure API for FHIR overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/azure-api-for-fhir/overview) |
| Azure AI Health Insights (preview: Radiology Insights, Clinical Trials Matcher) | Retired 31 December 2025 | None named | [Retirement notice in the Azure SDK repository](https://github.com/Azure/azure-sdk-for-js/issues/37163) |
| Azure MedTech service | Deprecation began 3 May 2025; support for active instances ends 3 May 2028 | Microsoft points to the open-source version, whose repository is now archived; in practice, build device ingestion yourself | [MedTech service overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/iot/overview) |
| Microsoft Genomics | Retired January 2025 | — | [Microsoft lifecycle page](https://learn.microsoft.com/en-us/lifecycle/products/microsoft-genomics) |
| Healthcare data solutions in Microsoft Fabric (managed) | Closed to new customers from 1 October 2026; support ends 31 December 2027 | Downloadable customer-managed package | [Healthcare data solutions overview](https://learn.microsoft.com/en-us/industry/healthcare/healthcare-data-solutions/overview) |
| AWS HealthOmics variant and annotation stores | Closed to new customers from 7 November 2025 | S3 table buckets plus a Glue-based variant ETL | [Availability change notice](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html) |

Two renames to know when you read older material: Google announced **Gemini Enterprise Agent Platform** on 22 April 2026 as the evolution of Vertex AI, and Google's documentation now calls it the **Gemini platform**. Dataplex Universal Catalog became **Knowledge Catalog** on 10 April 2026. Microsoft's AI platform is **Microsoft Foundry**, where Azure OpenAI models are now listed, and Amazon's ML service is **SageMaker AI**.

The pattern across this table is that the horizontal platform services (object storage, warehouse, ML platform, model hosting) persist while the thin healthcare-branded layers on top of them are the ones that get withdrawn. The managed FHIR and DICOM stores are the exception: all three hyperscalers still run them, because they hold transactional data that customers cannot easily move.

## Platforms and products outside the five columns

**Oracle.** A sixth column is justified for one group of customers: organisations that run **Oracle Health** (the Millennium platform and Oracle Health EHR). Oracle positions Oracle Cloud Infrastructure (OCI) as the infrastructure for its health applications and sells analytics (Oracle Health Data Intelligence) and clinical AI agents on top. If the EHR vendor is Oracle, ask where the vendor intends the analytics and AI workloads to run before assuming one of the five columns. Start from the [Oracle Health product pages](https://www.oracle.com/health/) and the [Oracle Health documentation](https://docs.oracle.com/en/industries/health/).

**Clinician-facing AI products.** Two vendor products sit above the platform layer and are bought by clinical operations, not by the data team:

- **Microsoft Dragon Copilot** (announced 3 March 2025) combines Dragon Medical One dictation with DAX Copilot ambient documentation.
- **Amazon Connect Health** (generally available 5 March 2026) is a set of five healthcare agents for patient verification, appointment management, patient insights, ambient documentation and medical coding; some were in preview at launch.

They matter to a platform decision in one way: both produce clinical documentation data that the customer will later want in its analytics platform, so ask how the data gets out.

## Selection heuristics

These are starting points, not rules. Validate each against the customer's actual constraints.

### Choose AWS when…

- The customer already runs on AWS and the workload spans several modalities (FHIR, imaging, genomics).
- They want a managed genomics **workflow** service; HealthOmics is the only one left among the hyperscalers.
- **Comprehend Medical** covers the clinical NLP need without a custom model.
- Caveat: if the requirement is GovCloud (US), check each service's endpoint list first. HealthLake, HealthImaging and HealthOmics are not there; Comprehend Medical is (US-West).

### Choose Google Cloud when…

- The team is data-science-heavy and already uses BigQuery.
- They want one API for FHIR, HL7v2 and DICOM with streaming of FHIR resources into the warehouse.
- The use case is generative AI over clinical text, it clears Google's generative AI terms (which [bar clinical purposes](./02-gcp.md#generative-ai-on-clinical-data)), and they accept building on general Gemini models plus their own evaluation, because the healthcare-specific AI services have been withdrawn. The [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) repository is a general RAG starter you can adapt.

### Choose Azure when…

- The customer is a health system committed to Microsoft identity and productivity tools (Entra ID, Teams, Microsoft 365) and to Power BI or Fabric for analytics.
- They need managed FHIR and DICOM services plus a separate managed text de-identification service in the Azure Health Data Services family. It is its own Azure resource, not part of the workspace, so set up its access, networking and infrastructure code separately.
- Do not choose Azure for device ingestion on the strength of the MedTech service; it is deprecated.
- Epic hosting is not a differentiator. Microsoft and AWS both publish offerings for hosting Epic.

### Choose Databricks when…

- The use case is a lakehouse (Delta Lake), real-world data and OMOP, or large-scale ML.
- The team already runs Databricks for data engineering; extending it is lower friction than adopting a new service.
- They need **Unity Catalog** for column- and row-level governance of PHI.

### Choose Snowflake when…

- The customer has a multi-cloud or cloud-agnostic data strategy and strong SQL skills.
- The primary use case is analytics and BI over OMOP or claims data.
- Governed sharing with partners is central. Note that clean rooms are not unique to Snowflake: Databricks and AWS both ship clean-room products.

### Don't forget on-premises

The five columns above are all cloud. In HLS, the system of record (EHR, PACS, genomics HPC) is frequently on-premises, and most real architectures are hybrid. Treat on-premises and hybrid as first-class options. See [On-premises & hybrid for HLS](./06-on-prem-hybrid.md).

### Multi-platform is the normal case

Most enterprise HLS estates use more than one platform: an on-premises EHR feeding a managed FHIR store, a Databricks or Snowflake layer for OMOP analytics, and one hyperscaler's model service for generative AI. The SA's job is to know where each platform wins and to keep the integration points few and standard (FHIR Bulk Data, Parquet or Iceberg tables, DICOMweb). See [Portability, lock-in & exit strategy](./08-portability-lock-in.md).

## Worked example: a weighted decision table

A regional health system (Epic on-premises, Microsoft 365, a six-person data team that writes SQL and some Python) wants a clinical analytics platform with OMOP, a FHIR API for a patient app, and a first generative-AI use case (discharge-summary drafting). The weights and 1-5 scores below are **illustrative**; the point is the method. You set the weights with the customer before you score, so the result cannot be reverse-engineered to a favourite.

| Criterion | Weight | AWS | Google Cloud | Azure (FHIR service and Fabric, own code) | Databricks on Azure |
| --- | --- | --- | --- | --- | --- |
| Existing contracts and identity | 25 | 2 | 2 | 5 | 4 |
| Managed FHIR API for the patient app | 15 | 4 | 4 | 4 | 4 (uses the Azure FHIR service) |
| OMOP analytics fit for a SQL-first team | 20 | 3 | 4 | 3 | 4 |
| Generative AI path with a BAA | 15 | 4 | 4, only if the use passes the terms gate | 4 | 4 |
| Lifecycle risk of the services in the design | 15 | 4 | 2 | 4 | 4 |
| Team skills and hiring | 10 | 2 | 2 | 4 | 3 |
| **Weighted total (out of 500)** | 100 | **310** | **300** | **405** | **390** |

How to read it:

- Check each vendor's terms of use as a pass/fail gate before scoring. Google's [generative AI terms](https://cloud.google.com/terms/service-terms) bar use for clinical purposes, and drafting a discharge summary may count. Get a written legal reading first: if it fails, the Google design is out for this use case, whatever its total.
- The arithmetic is weight times score, summed. For Azure: 25×5 + 15×4 + 20×3 + 15×4 + 15×4 + 10×4 = 405.
- "Lifecycle risk" is scored from the retirement table above, and only designs the customer can actually deploy are scored. A new customer cannot deploy the managed Fabric healthcare solution (closed to new customers from 1 October 2026), so the Azure column is a design on the FHIR service and plain Fabric with the team's own OMOP transformations.
- The two leading options are within 15 points. A gap that small is not a decision. It tells you the choice turns on one or two criteria, so run a proof of concept on those (here: OMOP transformation effort and the team's comfort with Spark) instead of arguing about the total.
- Record the table, the weights and the date in an [ADR](../01-foundations/02-c4-and-adrs.md). The lifecycle column goes stale fastest.

## Failure modes of a capability map

- **Stale cells.** A map like this goes out of date within months. Put a review date on any copy you hand to a customer.
- **Region and edition gaps.** A service that exists may not exist in the customer's region, sovereign cloud or contract edition. HealthOmics offers workflows in more regions than it offers storage; Snowflake positions Business Critical edition for PHI; Databricks needs the compliance security profile.
- **Designing around a thin layer.** A healthcare-branded accelerator saves weeks at the start and costs months when it is withdrawn. Prefer designs where the healthcare layer can be replaced by open formats and the platform's general services.
- **Confusing "has a service" with "fits the workload".** A managed FHIR store is built for transactional API access: HealthLake's default search quota, for example, is 100 requests per second per data store. That is fine for a patient app and wrong as an analytics engine. Read the quota page before the architecture review, not after.
- **Preview features in a PHI path.** Preview services are frequently outside the BAA scope or the vendor's compliance profile. Check the eligibility list for the exact feature.

## What to ask a customer before recommending

1. **What cloud contracts and enterprise agreements are already signed?** Switching costs matter.
2. **Where does your data team live?** A Databricks-native or SQL-first team is a strong signal.
3. **Is the data clinical (FHIR, HL7v2, DICOM) or life-science (genomics, trials)?** Clinical data makes managed FHIR and DICOM services matter; life-science data makes genomics tooling and GxP matter.
4. **What are the compliance and residency constraints?** Government regions, FedRAMP, GxP and data-residency rules narrow the field quickly.
5. **What is the AI and ML plan?** Hosted foundation models, custom model training and lakehouse ML each point to different services.
6. **Who is the EHR vendor, and where does it host?** That decides where the integration traffic terminates.

## Lab

There is no repository for this chapter; the exercise is a desk review you can complete in an hour.

1. Pick a real or imagined customer and write five to seven criteria with weights that sum to 100.
2. Score three platforms and compute the weighted totals as in the worked example.
3. For every health-specific service in your leading design, open the vendor documentation page and record: current name, any deprecation banner, the regions it runs in, and whether it is on the vendor's HIPAA list. Use the "Page to re-check" links in the retirement table as a starting set.
4. Write a one-paragraph recommendation that names the runner-up and the single condition under which you would switch to it.

Success criterion: every service in your design has a dated status line and a link, and the recommendation survives the question "what if this service is withdrawn in two years?"

## Design guidance

- Narrow to two candidates with the map, then decide with a weighted table agreed with the customer in advance.
- Verify lifecycle status, regions and BAA scope for every health-specific service on the day you propose it; date the check.
- Keep the durable data in open formats (FHIR NDJSON, Parquet, Delta or Iceberg, DICOM) so that a withdrawn service costs you a component, not the dataset.
- Anchor on the platform the customer already has identity, contracts and skills in unless a specific capability gap outweighs that.
- State compliance as scope and conditions ("BAA covers these services, with this configuration"), never as a bare "compliant".

## Check yourself

1. Which hyperscaler still offers a managed genomics workflow service as of December 2026, and what happened to the other two vendors' genomics services?
2. A customer wants to use Google Cloud for clinical NLP. What happened to the Healthcare Natural Language API, and what does Google recommend instead?
3. A federal customer requires AWS GovCloud (US). Why can they not simply adopt HealthLake, HealthImaging and HealthOmics?
4. In the worked example, the top two options are 15 points apart. What should you do next, and why does the table not score an Azure design built on the managed Fabric healthcare solution?
5. Why is "Yes" an insufficient answer in the HIPAA row of the capability table? Give the condition that applies to Databricks and the one that applies to Snowflake.

## Further reading

- [AWS for Health](https://aws.amazon.com/health/) and the [AWS HIPAA-eligible services reference](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)
- [HIPAA compliance on Google Cloud (covered products)](https://docs.cloud.google.com/docs/security/compliance/hipaa)
- [Azure Health Data Services overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/healthcare-apis-overview) and [Azure HIPAA offering](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-hipaa-us)
- [Databricks HIPAA compliance controls](https://docs.databricks.com/aws/en/security/privacy/hipaa) and [Databricks Foundation Model APIs](https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/)
- [Snowflake editions (Business Critical and PHI)](https://docs.snowflake.com/en/user-guide/intro-editions)
- [AWS GxP compliance page](https://aws.amazon.com/compliance/gxp-part-11-annex-11/)
- [Introducing Gemini Enterprise Agent Platform (Google Cloud blog, April 2026)](https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform)
- [Microsoft Dragon Copilot announcement](https://news.microsoft.com/source/2025/03/03/microsoft-dragon-copilot-provides-the-healthcare-industrys-first-unified-voice-ai-assistant-that-enables-clinicians-to-streamline-clinical-documentation-surface-information-and-automate-task/) and [Amazon Connect Health announcement](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-connect-health-agentic-ai-healthcare/)
- [Oracle Health](https://www.oracle.com/health/)
