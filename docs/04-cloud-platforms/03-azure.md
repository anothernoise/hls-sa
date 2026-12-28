# Azure for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Use Azure Health Data Services as the interoperability layer of an Azure HLS design, and name what is in it today.
- Explain what changed in 2025-2026 (MedTech, Azure API for FHIR, healthcare data solutions in Fabric) and design around those changes.
- Call `$convert-data` correctly and explain why its default templates are not a production answer.
- Reason about when Azure is the right platform, without relying on arguments that apply equally to other clouds.

## Azure's HLS positioning

Microsoft's HLS offer has a transactional layer and an analytics layer. The transactional layer is **Azure Health Data Services (AHDS)**: managed FHIR and DICOM services plus a de-identification service. The analytics layer is **Microsoft Fabric** with OneLake and Power BI. Around them sit Microsoft's AI platform (**Microsoft Foundry**, where Azure OpenAI models are listed) and the clinician-facing **Dragon Copilot**.

Azure's strongest pull is institutional. Many health systems already run Microsoft identity and productivity tools (Entra ID, Teams, Microsoft 365) and report in Power BI, so identity, licensing and skills are in place. That is a real advantage. Two arguments that are often made alongside it are weaker than they sound:

- **"Epic runs on Azure."** It can, and Microsoft publishes an Epic on Azure offering. AWS publishes an Epic on AWS offering too. Where the EHR is hosted matters for network placement of integration traffic; it does not by itself pick the analytics cloud.
- **"Azure has a managed service for device data."** It did. The MedTech service is deprecated (see below).

> Microsoft makes its HIPAA BAA available through the Microsoft Product Terms by default to customers that are covered entities or business associates; there is no separate contract to sign. The BAA covers in-scope services, and your configuration (encryption, RBAC, network isolation, audit) remains your responsibility. See [HIPAA](../03-compliance/00-hipaa.md).

## What changed in 2025-2026

Both pillars of the earlier Azure story moved. Know these before you read any Microsoft healthcare slide deck dated before mid-2026.

| Service | Status (as of December 2026) | What to do |
| --- | --- | --- |
| **Azure API for FHIR** (the first-generation managed FHIR server) | Retired and no longer available, except in Azure Government, where it retires on 29 October 2027. | Use the FHIR service in Azure Health Data Services. |
| **MedTech service** (device data to FHIR) | Deprecation began 3 May 2025. Support for active instances in the listed regions ends 3 May 2028. Its documentation has moved to Microsoft's "previous versions" site. | Do not design new work on it. Build device ingestion yourself (see below). |
| **Healthcare data solutions in Microsoft Fabric**, managed delivery | From 3 August 2026 Microsoft offers a downloadable source-code and documentation package for customer-managed deployment. From 1 October 2026 only existing customers can deploy the managed solution. Support for the managed solution ends 31 December 2027. | New customers deploy the customer-managed package and own its upgrades. |
| **Unstructured clinical notes enrichment** and **Discover and build cohorts** (Fabric previews) | Discontinued in November 2025; Microsoft asks customers to remove the artefacts. | Call Text Analytics for health or a model from your own pipeline. |
| **Azure AI Health Insights** (preview: Radiology Insights, Clinical Trials Matcher) | [Retired 31 December 2025](https://github.com/Azure/azure-sdk-for-js/issues/37163). Older Microsoft material still shows it. | No replacement is named in the notice. Do not design on it. |
| **Microsoft Genomics** | Retired January 2025. | Run pipelines on Azure Batch or CycleCloud. |

Pages to re-check: [MedTech service overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/iot/overview), [healthcare data solutions overview](https://learn.microsoft.com/en-us/industry/healthcare/healthcare-data-solutions/overview), [Azure API for FHIR overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/azure-api-for-fhir/overview).

## Azure Health Data Services (transactional layer)

AHDS is deployed as a **workspace** that holds the service instances and their access configuration.

| Component | What it does | Status (as of December 2026) |
| --- | --- | --- |
| **FHIR service** | Managed FHIR R4 server: REST API, search, Bulk `$export` to Azure Data Lake Storage Gen2, high-throughput `$import` of NDJSON, `$convert-data`, SMART on FHIR, Microsoft Entra RBAC, audit logs. | Generally available. |
| **DICOM service** | DICOMweb-native managed imaging store; can keep image data in your own Data Lake Storage account. | Generally available. |
| **De-identification service** | Tags, redacts or surrogates PHI in unstructured text using machine-learning models. Synchronous API and batch jobs over Blob Storage. | Generally available. |
| **Events** | Publishes FHIR resource and DICOM image created, updated and deleted notifications through Azure Event Grid. | Generally available. |

Points an architect should know that the marketing page does not lead with:

- **SMART on FHIR needs more than Entra ID.** Microsoft's guidance is Entra ID plus an orchestration layer, or a SMART-aware third-party identity provider. Plan and budget for that layer. See [SMART on FHIR](../02-interoperability/05-smart-on-fhir.md).
- **`$export` writes NDJSON to a storage account you configure**, and Microsoft warns that patient- and group-level exports can contain duplicate resources. De-duplicate downstream.
- **The de-identification service has hard limits**: synchronous requests up to 50 KB, batch jobs up to 10,000 documents of at most 2 MB each. It works on unstructured text; structured FHIR data uses the FHIR service's de-identified export. Like every ML redactor it can miss identifiers, which is why Microsoft recommends surrogation over plain redaction. See [De-identification and consent](../03-compliance/04-deidentification-consent.md).
- **Device data is now your build.** A workable replacement for MedTech is Azure Event Hubs or IoT Hub for ingestion, a function that maps device messages to FHIR `Observation` resources, and a batch or transaction `Bundle` posted to the FHIR service. The open-source MedTech repository (`microsoft/iomt-fhir`) is archived, so treat it as a reference for the mapping approach, not as a supported component.

## Worked example: converting an HL7v2 message with `$convert-data`

`$convert-data` turns HL7v2, C-CDA, JSON or FHIR STU3 input into a FHIR R4 `Bundle` using Liquid templates from the open-source FHIR Converter project. The request is a FHIR `Parameters` resource:

```http
POST {{fhirurl}}/$convert-data
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "resourceType": "Parameters",
  "parameter": [
    { "name": "inputData",
      "valueString": "MSH|^~\\&|ADT1|GHH|LAB|GHH|20261201103000||ADT^A01|MSG0001|P|2.5\rEVN|A01|20261201103000\rPID|1||12345^^^GHH^MR||DOE^JANE||19800214|F\rPV1|1|I|4N^401^1" },
    { "name": "inputDataType", "valueString": "Hl7v2" },
    { "name": "templateCollectionReference",
      "valueString": "myregistry.azurecr.io/hl7v2templates@sha256:<digest>" },
    { "name": "rootTemplate", "valueString": "ADT_A01" }
  ]
}
```

What comes back is a `Bundle` of type `batch` whose entries carry `PUT` requests. Three things follow from that:

1. **Nothing is stored.** `$convert-data` only converts. To persist, you post the returned bundle to the FHIR service root yourself, usually after validation with `$validate`. Microsoft describes it as one step inside an ETL pipeline that you build with Logic Apps or Data Factory.
2. **Do not ship the default templates.** The example above references a template image in your own Azure Container Registry, pinned by digest. Microsoft releases the default templates (`microsofthealth/hl7v2templates:default` and similar) under the MIT licence, does not support them, says they are not intended for production, and may change them with service updates. Copy them, register your copy with the FHIR service, version them, and test them against your real message variants.
3. **The root template must match the message.** Templates exist per message type (`ADT_A01`, `ORU_R01`, `VXU_V04`, `SIU_S12` and others). You pass the root template explicitly on every call, so an interface engine or router in front has to read `MSH-9` and choose it.

In the sample message, `MSH-9` is `ADT^A01`, `PID-3` is the medical record number, `PID-5` the name, `PID-7` the birth date and `PID-8` the administrative sex. See [HL7v2](../02-interoperability/00-hl7v2.md) for the field reference and [EHR integration](../08-integration/00-ehr-integration.md) for where the interface engine sits.

## Microsoft Fabric (analytics layer)

**Fabric** is a SaaS analytics platform on **OneLake**; it stores tables in Delta Parquet and exposes them to Spark, SQL (Fabric Data Warehouse) and Power BI.

**Healthcare data solutions in Microsoft Fabric** is a set of pipelines and notebooks on top of it. As of December 2026 its listed capabilities are healthcare data foundations (flattening ingested FHIR JSON into Delta tables), FHIR data export from AHDS into OneLake, DICOM data transformation, OMOP transformations, CMS claims (CCLF) transformations, SDOH dataset transformations, care management and patient outreach analytics, and a preview that ingests Dragon (DAX) Copilot data. Clinical-notes enrichment is no longer one of them.

The delivery model is the decision point:

- **Existing customers** can keep using the managed solution until support ends on 31 December 2027, and should plan a transition.
- **New customers** get source code and deployment guides from the Microsoft Download Center and run it as their own code. You gain control and lose managed upgrades: schema changes, Fabric runtime updates and security fixes to those notebooks become your backlog.
- **The alternative** is to skip the package: export from the FHIR service to Data Lake Storage, attach it to OneLake with a shortcut, and write your own transformations (or use Databricks on Azure, see [Databricks for HLS](./04-databricks.md)). For a team that already has an OMOP pipeline this is often less work than adopting and maintaining someone else's notebooks. See [OMOP CDM](../02-interoperability/04-omop-cdm.md) and [Building a health data lake & lakehouse](../05-data-platforms/08-building-health-lakehouse.md).

## Clinical NLP, generative AI and Dragon Copilot

- **Text Analytics for health** (part of Azure Language in Foundry Tools) performs named entity recognition, relation extraction, entity linking to UMLS vocabularies and assertion detection, and can return FHIR-structured output. It is also available as a container for on-premises use. Microsoft states it is provided as-is and is not intended for use as a medical device or as a substitute for clinical judgement, and the customer must separately license the source vocabularies. See [Clinical NLP](../06-ai-ml/00-clinical-nlp.md).
- **Azure OpenAI in Microsoft Foundry** provides hosted foundation models. Confirm the specific model and deployment type are within your BAA scope and region before sending PHI. See [The GenAI application stack](../06-ai-ml/10-genai-app-stack.md).
- **Healthcare foundation models in Foundry** cover imaging: [MedImageInsight (embeddings), MedImageParse (segmentation) and CXRReportGen (grounded chest X-ray findings)](https://www.microsoft.com/en-us/research/project/multimodal-hls-foundation-models/hls-model-catalog/). The open-weight versions are for research and prototyping and run from the model catalogue; closed-weight Premium versions of MedImageInsight and CXRReportGen are serverless endpoints under enterprise terms with BAA coverage. Microsoft states the models are not designed or intended for clinical deployment as-is, so validation and any regulatory clearance are yours. Check the licence on each model card. See [Medical imaging AI](../06-ai-ml/01-medical-imaging.md).
- **Dragon Copilot** (announced 3 March 2025) combines Dragon Medical One dictation with DAX Copilot ambient documentation. It is a clinician-facing product bought by clinical operations. For the platform architect the question is how its output reaches the analytics estate.

## Reference architecture: interoperability and analytics on Azure

```mermaid
flowchart TB
  EHR["EHR (HL7v2 / C-CDA)"] --> IE["Interface engine or Logic Apps"]
  IE -->|"convert-data, then POST bundle"| FHIR["AHDS FHIR service"]
  PACS["Imaging (DICOMweb)"] --> DICOM["AHDS DICOM service"]
  Devices["Devices"] --> EH["Event Hubs and mapping function"]
  EH --> FHIR
  FHIR -->|"bulk export NDJSON"| ADLS["Data Lake Storage Gen2"]
  DICOM --> ADLS
  ADLS -->|"shortcut"| OneLake["OneLake (Fabric)"]
  OneLake --> OMOP["OMOP transformations"]
  OneLake --> PBI["Power BI"]
  OneLake --> AI["Microsoft Foundry models"]
```

AHDS is the transactional clinical layer; Data Lake Storage is the hand-off; Fabric and OneLake are the analytics lakehouse; Foundry adds models. Azure Monitor diagnostic settings on the FHIR and DICOM services provide the access audit trail.

## Compute and batch

For genomics, imaging AI and large ETL: **Azure Batch** schedules batch and HPC jobs, and **Azure CycleCloud** orchestrates Slurm-style clusters, which is useful for [hybrid](./06-on-prem-hybrid.md) bursting from an on-premises cluster. **AKS** runs containerised services; **Azure Machine Learning** handles model training and [MLOps](../06-ai-ml/04-mlops-governance.md). There is no managed genomics service since Microsoft Genomics was retired; see [Sequencing pipelines](../07-genomics/00-sequencing-pipelines.md). Co-locate compute with storage and prefer Spot capacity for fault-tolerant steps.

## HIPAA and governance posture on Azure

- **Entra ID** for identity, MFA and conditional access; data access to the FHIR service is granted through Microsoft Entra role-based access control, configured in the AHDS workspace.
- **Private Link** private endpoints to keep PHI traffic off the public internet.
- **Customer-managed keys** for the FHIR and DICOM services.
- **Microsoft Purview** for classification and lineage across the estate.
- **Diagnostic logs** routed to Azure Monitor or storage for the audit trail; decide retention explicitly (see [HIPAA](../03-compliance/00-hipaa.md) for what the rule does and does not require).

## Failure modes and trade-offs

- **Designing on a deprecated or closed service.** MedTech and the managed Fabric healthcare solution both appear in current-looking diagrams. Check the status table first.
- **Treating `$convert-data` defaults as an interface.** Default templates change with service updates; an unpinned template reference is an unversioned production dependency.
- **Assuming Fabric healthcare solutions are still managed for you.** For a new customer they are source code. Staff for it or choose a different path.
- **Underestimating SMART on FHIR identity work.** The orchestration layer between Entra ID and SMART scopes is a project in its own right.
- **Azure Government lag.** Retirement and availability dates differ in sovereign clouds (Azure API for FHIR is the example). Verify per cloud.
- **Archived reference code.** The `microsoft/health-architectures` and `Azure/ahds-reference-architecture` repositories are archived (last pushed in 2022 and 2023). Do not present them as current patterns.

## When Azure is the right call

- The customer is Microsoft-first for identity, productivity and BI, and wants the analytics estate in the same tenant.
- The requirement is managed FHIR and DICOM with events, plus a managed text de-identification service.
- The analytics strategy already centres on Fabric and Power BI, and the team accepts owning the healthcare transformation code.

It is a weaker choice if the main requirement is a turnkey device-ingestion service or a managed genomics service; neither exists on Azure today.

## Lab

There is no dedicated Azure lab repository. The [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) repository is public and contains a runnable SMART on FHIR app in `smart-app/` (it runs against a public SMART launcher); its per-cloud deployment folders, including Azure, are planned and not yet built. Use this self-contained exercise instead.

1. Take the HL7v2 message from the worked example and write, by hand, the FHIR R4 `Patient` and `Encounter` resources you expect from it. Record which HL7v2 field feeds each element.
2. List three ways a real feed will differ from the sample (for example repeated `PID-3` identifiers, local codes in `PV1-2`, a missing birth date) and say what the template should do in each case.
3. If you have an Azure subscription: deploy an AHDS workspace and FHIR service, call `$convert-data` with the default HL7v2 template for `ADT_A01`, compare the output with your hand-written resources, then post the bundle and read the `Patient` back. Delete the workspace afterwards.
4. Write a one-paragraph note on how you would version and test the templates.

Success criterion: you can point to at least one difference between your expected resources and the default template's output, and say whether you would change the template or the downstream consumer.

## Design guidance

- Build on the AHDS FHIR and DICOM services; treat everything healthcare-branded above them as something you may have to own or replace.
- Pin and version conversion templates in your own registry; never reference `:default` in production.
- Hand data from AHDS to analytics through open formats in Data Lake Storage (NDJSON, Delta Parquet), so the analytics engine remains a choice.
- Decide early who builds the SMART on FHIR authorisation layer and the device-ingestion path; neither is provided.
- Date every status statement in the design and re-check Microsoft's lifecycle pages at each review.

## Check yourself

1. Which three services does Azure Health Data Services comprise today, and which former component is deprecated?
2. From what date can only existing customers deploy the managed healthcare data solutions in Fabric, and what do new customers use instead?
3. What does `$convert-data` return, and what two steps must you add to get a validated resource stored in the FHIR service?
4. Why should a production system not reference the default conversion templates?
5. A customer says "we chose Azure because Epic runs on Azure." What is the more accurate way to state the role of EHR hosting in the platform decision?
6. Why does Microsoft recommend surrogation over plain redaction in the de-identification service?

## Further reading

- [What is Azure Health Data Services?](https://learn.microsoft.com/en-us/azure/healthcare-apis/healthcare-apis-overview)
- [FHIR service overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/fhir/overview) and [`$convert-data`](https://learn.microsoft.com/en-us/azure/healthcare-apis/fhir/convert-data-overview)
- [SMART on FHIR in Azure Health Data Services](https://learn.microsoft.com/en-us/azure/healthcare-apis/fhir/smart-on-fhir)
- [De-identification service overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/deidentification/overview)
- [Events in Azure Health Data Services](https://learn.microsoft.com/en-us/azure/healthcare-apis/events/events-overview)
- [MedTech service overview (deprecation notice)](https://learn.microsoft.com/en-us/azure/healthcare-apis/iot/overview)
- [Healthcare data solutions in Microsoft Fabric](https://learn.microsoft.com/en-us/industry/healthcare/healthcare-data-solutions/overview)
- [Text Analytics for health](https://learn.microsoft.com/en-us/azure/ai-services/language-service/text-analytics-for-health/overview)
- [Azure HIPAA offering](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-hipaa-us)
- [Microsoft for Healthcare reference architectures](https://learn.microsoft.com/en-us/industry/healthcare/architecture/overview) and [FHIR-based PHI store workloads](https://learn.microsoft.com/en-us/industry/healthcare/architecture/fhir-workloads)
- [FHIR Converter (open source)](https://github.com/microsoft/FHIR-Converter) and [FHIR server for Azure (open source)](https://github.com/microsoft/fhir-server)
- [Microsoft Genomics lifecycle page](https://learn.microsoft.com/en-us/lifecycle/products/microsoft-genomics)
