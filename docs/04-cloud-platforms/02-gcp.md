# GCP for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Use the Cloud Healthcare API as the interoperability hub of a Google Cloud HLS architecture, and say precisely what it does and does not do for HL7v2.
- Configure FHIR-to-BigQuery streaming and estimate what the Healthcare API part of a design costs.
- Name the Google health services that were withdrawn in 2025-2026 and design without them.
- Reason about Google Cloud's HIPAA posture and when Google Cloud is the right platform.

## Google Cloud's HLS positioning

Google Cloud's HLS offer rests on three durable pieces: the **Cloud Healthcare API** for clinical data ingestion and interoperability, **BigQuery** for analytics, and Google's ML and generative-AI platform for models. That platform was called Vertex AI until 22 April 2026, when Google announced **Gemini Enterprise Agent Platform** as its evolution; Google's documentation now calls it the **Gemini platform**. Expect all three names in customer conversations and older material.

What has changed most since 2024 is the healthcare-specific AI layer. Of the services earlier editions of this chapter listed, Google has shut down four and deprecated one (see the status table below). The remaining pattern is: Google-managed stores for FHIR, HL7v2 and DICOM; general Gemini models for language tasks; and **MedGemma** as an open model family you host and validate yourself.

> Google signs a BAA that covers a published list of products, and states that HIPAA compliance is a shared responsibility: you remain responsible for configuring and securing your environment. Check that every product in your design is on the [covered list](https://docs.cloud.google.com/docs/security/compliance/hipaa). See [HIPAA](../03-compliance/00-hipaa.md).

## The key services

| Service | Role | Status (as of December 2026) |
| --- | --- | --- |
| **Cloud Healthcare API** | One API with FHIR (DSTU2, STU3, R4, R5), HL7v2 and DICOM (DICOMweb) stores, de-identification, Pub/Sub notifications and export to BigQuery. | Generally available; on the BAA list. |
| **BigQuery** | Serverless warehouse and the analytics engine. FHIR resources and DICOM metadata can be streamed into it. | Generally available; on the BAA list. |
| **Gemini platform** (formerly Vertex AI, then Gemini Enterprise Agent Platform) | Model training and hosting, Gemini models, Model Garden, agent runtime and governance. | Generally available; "Generative AI in Gemini platform" is on the BAA list. |
| **MedGemma** | Open models for medical text and image comprehension, on Hugging Face and in Model Garden. The current release is MedGemma 2. | Available. Google states it is not clinical-grade and needs adaptation and validation by the developer. |
| **Batch** | Managed batch scheduling for genomics and large ETL; supports Nextflow and dsub. | Generally available; on the BAA list. |
| **[Gemini for healthcare](https://cloud.google.com/blog/products/ai-machine-learning/gemini-for-healthcare)** | Packaged agent skills for providers and payers (record synthesis, appointment preparation, prior authorisation, utilisation review, benefits). Its EHR connectors are read-only: no write-back. | **Preview** in the US, announced 10 November 2026. Treat as roadmap, not a design dependency. |

### What was retired and what replaced it

| Withdrawn service | Status | What to use instead |
| --- | --- | --- |
| Healthcare Natural Language API | Deprecated 27 May 2025; shut down 27 May 2026 | Google points to a generally available Gemini model. You now own the prompt, the output schema and the evaluation. |
| MedLM | Access ended 29 September 2025 | No named successor. Gemini models for hosted use; MedGemma for self-hosted and fine-tuned use. |
| Healthcare Data Engine | Deprecated; unavailable from 30 September 2025 | No named successor. Build harmonisation with Dataflow and BigQuery, or a partner product. |
| Cloud Life Sciences | Shut down July 2025 | Batch. |
| Agent Search for healthcare (formerly Vertex AI Search for Healthcare) | Deprecated; unavailable after 15 May 2027 | No named successor. Do not start new builds on it. |

Re-check these on the [Cloud Healthcare API deprecations page](https://docs.cloud.google.com/healthcare-api/docs/deprecations), the [MedLM page](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/medlm/overview) and the [healthcare search page](https://docs.cloud.google.com/generative-ai-app-builder/docs/create-app-hc). The practical lesson: on Google Cloud, build clinical NLP and clinical search as your own application on general models, with your own evaluation set, and do not depend on a healthcare-branded AI API being there in three years. See [Clinical NLP](../06-ai-ml/00-clinical-nlp.md) and [RAG over clinical corpora](../06-ai-ml/02-rag-clinical.md).

## Reference architecture: clinical analytics and AI on Google Cloud

```mermaid
flowchart TB
  EHR["EHR (HL7v2 over MLLP)"] --> MLLP["MLLP adapter on GKE"]
  MLLP --> V2["HL7v2 store"]
  V2 -->|"Pub/Sub notification"| DF["Dataflow mapping job"]
  DF --> FHIR["FHIR store (R4)"]
  APP["FHIR API clients"] --> FHIR
  PACS["Imaging (DICOMweb)"] --> DCM["DICOM store"]
  FHIR -->|"streaming"| BQ["BigQuery"]
  DCM -->|"metadata streaming"| BQ
  BQ --> BI["Looker / BI"]
  BQ --> AI["Gemini platform (models and agents)"]
```

Read the diagram with three facts in mind, because each is commonly misstated:

1. **There is no built-in HL7v2-to-FHIR conversion.** An HL7v2 store ingests, parses (optionally against a schema) and stores messages, and publishes a Pub/Sub notification for each one. Converting them to FHIR is a pipeline you run. Google's reference pattern uses Dataflow with the open-source Whistle mapping language, and its own documentation notes that the published sample uses Whistle 1, a legacy version that is no longer supported. Budget for owning the mappings. See [HL7v2](../02-interoperability/00-hl7v2.md).
2. **BigQuery streaming exists for FHIR resources and DICOM metadata, not for HL7v2.** HL7v2 messages can be exported to Cloud Storage or Pub/Sub. If you want raw HL7v2 in BigQuery, you build that path.
3. **The MLLP adapter is a component you deploy.** It is an open-source container (`GoogleCloudPlatform/mllp`) that you run, typically on GKE behind an internal load balancer, with Cloud VPN to the hospital network. It receives MLLP, calls `messages.ingest`, and returns the store's acknowledgement to the sender. You operate its availability and scaling.

## Worked example: FHIR-to-BigQuery streaming and what it costs

**Configure streaming.** Streaming is set on the FHIR store with a `streamConfigs` entry. There is no gcloud flag for it; you patch the store through the REST API:

```bash
cat > request.json <<'EOF'
{
  "streamConfigs": [
    {
      "bigqueryDestination": {
        "datasetUri": "bq://my-project.fhir_stream",
        "schemaConfig": { "schemaType": "ANALYTICS_V2" },
        "writeDisposition": "WRITE_APPEND"
      },
      "resourceTypes": ["Patient", "Encounter", "Observation", "Condition"]
    }
  ]
}
EOF

curl -X PATCH \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d @request.json \
  "https://healthcare.googleapis.com/v1/projects/my-project/locations/us-central1/datasets/clinical/fhirStores/ehr-r4?updateMask=streamConfigs"
```

Each streamed resource type gets a table (for example `Patient`, holding every version) and a view (`Patientview`, holding only the current version). Query the view:

```sql
SELECT gender, COUNT(*) AS patients
FROM `my-project.fhir_stream.Patientview`
GROUP BY gender;
```

**Things that bite in production.**

- Resources loaded with a FHIR **import** from Cloud Storage are not streamed. After a bulk load, run a batch export to BigQuery to backfill.
- You cannot switch a dataset from the `ANALYTICS` schema to `ANALYTICS_V2` in place (extension columns change mode). Choose `ANALYTICS_V2` at the start if you use extensions with repeated URLs or contained resources; otherwise plan a new dataset and a backfill.
- Streaming errors go to Cloud Logging, not to the API caller. Alert on them, or the warehouse silently drifts from the store.
- The Cloud Healthcare Service Agent needs BigQuery permissions on the destination dataset before streaming works.

**Estimate the Healthcare API cost.** Assume a mid-size provider: 200 GiB of FHIR data, 5 million standard API requests a month, and 20 GiB a month streamed to BigQuery. Using Google's published list prices (USD, as of December 2026):

| Item | Calculation | Monthly cost |
| --- | --- | --- |
| Structured storage | (200 − 1 free) GiB × $0.000328767 per GiB-hour × 730 hours | about $47.76 |
| Standard requests | (5,000,000 − 25,000 free) ÷ 100,000 × $0.39 | about $19.40 |
| Streaming export | 1 GiB × $0.34 + 19 GiB × $0.29 | about $5.85 |
| **Healthcare API subtotal** | | **about $73** |

This excludes BigQuery storage and query charges, Pub/Sub, Dataflow, GKE for the MLLP adapter, and networking, which together will be larger. The useful conclusion for a customer is that the managed store is rarely the cost driver; the conversion pipeline, warehouse queries and people are. Re-run the numbers from the [pricing page](https://cloud.google.com/healthcare-api/pricing) before you quote them.

## Generative AI on clinical data

A retrieval-augmented design on Google Cloud today is assembled from general parts: documents and embeddings in BigQuery (it has a `VECTOR_SEARCH` function), a Gemini model for generation, and your application code for retrieval, citation and evaluation. Three cautions:

- **MedGemma is a starting point, not a product.** Google states it is not clinical-grade. Using it means you host it, adapt it and validate it, and you own the regulatory analysis if the output informs care. See [FDA SaMD](../06-ai-ml/05-fda-samd.md).
- **Google's generative AI terms restrict clinical use.** The [Service Specific Terms](https://cloud.google.com/terms/service-terms) (section 20(e), "Healthcare Restrictions", as of December 2026) bar using the Generative AI Services in three ways: for clinical purposes (non-clinical research, scheduling and other administrative tasks are not restricted); as a substitute for professional medical advice; or in any manner that is overseen by or requires clearance or approval from a regulatory authority. The third rules out a Gemini model as part of a regulated medical device (SaMD). Read the current terms with legal counsel before designing any clinical or point-of-care feature.
- **Do not start on Agent Search for healthcare.** It is deprecated with an end date.

The [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) repository is a general-purpose RAG starter (FastAPI service, grounded answers with citations, evaluation scaffolding, Terraform, and an offline mode that runs without Google Cloud credentials). Its sample corpus is not clinical; the lab below adapts it.

## Compute and batch

For genomics, imaging AI and large ETL, **Batch** schedules jobs on Compute Engine and is the successor to Cloud Life Sciences. Nextflow uses it through the `google-batch` executor:

```groovy
profiles {
  'google-batch' {
    process.executor = 'google-batch'
    workDir          = 'gs://my-bucket/work'
    google.project   = 'my-project'
    google.location  = 'us-central1'   // where the jobs run
    google.batch.serviceAccountEmail = 'nf-runner@my-project.iam.gserviceaccount.com'
  }
}
```

Set `google.location`. The [Nextflow Google plugin](https://github.com/nextflow-io/nextflow/blob/master/plugins/nf-google/src/main/nextflow/cloud/google/GoogleOpts.groovy) reads that option, defaults to `us-central1` and has no `google.region` option, although [Google's own Batch guide](https://docs.cloud.google.com/batch/docs/nextflow) shows `google.region`. Copying that into an EU or Canadian profile would leave jobs running in the United States, a data-residency breach. After the first run, confirm where the jobs ran (for example `gcloud batch jobs list --location=REGION`).

The job's service account needs the Batch Agent Reporter role and access to the work bucket; the user who submits needs Batch Job Editor and Service Account User on that account. Use a dedicated service account, not the Compute Engine default, which is shared and may carry the Editor role in older organisations (those created after 3 May 2024 [block the automatic grant by default](https://docs.cloud.google.com/iam/docs/service-account-types)). **GKE** runs long-lived services such as the MLLP adapter. Keep compute in the same region as the storage it reads. See [Sequencing pipelines](../07-genomics/00-sequencing-pipelines.md).

## HIPAA posture on Google Cloud

- **VPC Service Controls.** A service perimeter blocks API access from outside authorised networks and blocks copying data to resources outside the perimeter. This protects against two things IAM alone does not: use of stolen credentials from an unauthorised network, and exposure through a misconfigured IAM policy. Use dry-run mode first, and use ingress and egress rules in preference to perimeter bridges.
- **CMEK.** Customer-managed keys are set **when a Healthcare API dataset is created**. You cannot enable, change or disable them on an existing dataset, so decide before the first load.
- **IAM.** Use the predefined Healthcare roles at store level (for example `roles/healthcare.fhirResourceReader` for readers and `roles/healthcare.hl7V2Ingest` for the MLLP adapter's service account) instead of project-level Editor.
- **Audit logs.** Data Access audit logs, the ones that record who read PHI, are **disabled by default** for services other than BigQuery. Enable them for the Healthcare API explicitly and plan for their volume and cost.
- **De-identification.** The Healthcare API can de-identify at dataset, FHIR store or DICOM store level. It is a tool that supports a de-identification method; it does not by itself make a dataset de-identified under HIPAA. See [De-identification and consent](../03-compliance/04-deidentification-consent.md).

## Failure modes and trade-offs

- **Lifecycle risk is the main Google-specific risk.** Four health-related services were shut down between July 2025 and May 2026, and a fifth is deprecated with an end date. Mitigate by keeping the durable layer on the stores and BigQuery, and by putting anything built on a healthcare-branded AI service behind your own interface.
- **Naming churn hides capability.** A feature can look missing because it moved from "Vertex AI" documentation to "Gemini platform" documentation. Search the current documentation by capability and use the naming-change table in the platform's release notes.
- **The HL7v2 path has more moving parts than the diagram suggests**: adapter, store, Pub/Sub, Dataflow and mappings. Azure's FHIR service offers a `$convert-data` operation, but its default templates are not intended for production. Azure Logic Apps does have an [MLLP connector](https://learn.microsoft.com/en-us/azure/logic-apps/connectors/integrate-healthcare-systems), in public preview and for hybrid deployment only, so it runs on infrastructure you operate. On every cloud, plan to own the MLLP endpoint and the mappings.
- **Schema depth in BigQuery.** The analytics schemas cap recursive structures and can hit BigQuery's column limit on wide resources. Test with your real profiles and extensions, not with sample data.

## When Google Cloud is the right call

- The team is data-science-heavy and already uses BigQuery.
- You want one managed API across FHIR, HL7v2 and DICOM with warehouse streaming for FHIR and DICOM metadata.
- The AI use case can be built on general Gemini models with your own evaluation, does not depend on a healthcare-specific API, and is allowed by the generative AI terms above.

It is a weaker fit when the customer wants a turnkey clinical NLP API (AWS and Azure still have one) or a managed genomics service.

## Lab

The [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) repository is public and runnable. It is a general RAG starter, so the exercise is to adapt it to a clinical corpus.

1. Clone it and run the offline path from its README (`make setup`, `make test`, `make run`); no Google Cloud project is needed.
2. Follow the offline lab in [clinical RAG](../06-ai-ml/02-rag-clinical.md): it builds a small synthetic
   clinical-operations corpus and scores retrieval in one process. Do not use the repository's
   `scripts/eval.py` for this: it asks real-estate questions of the built-in documents and computes no
   retrieval hit rate. Do not use real patient data.
3. Replace the lab's corpus and cases with your own ten to twenty public guideline excerpts and ten
   questions, and record how often the expected passage is retrieved.
4. Optional, with a Google Cloud project: deploy with the included Terraform, enable Data Access audit logs, and confirm a query appears in the logs.

Success criterion: you can state the retrieval hit rate on your ten questions and name one failure you would fix before showing it to a clinician.

## Design guidance

- Anchor the design on the Healthcare API stores and BigQuery; treat healthcare-branded AI services as replaceable.
- Own the HL7v2-to-FHIR mappings as code in your repository, with tests on real message variants.
- Decide CMEK and the BigQuery schema type before the first load; neither can be changed in place.
- Put the stores, BigQuery and the model endpoints inside one VPC Service Controls perimeter and enable Data Access audit logs on day one.
- State product status with a date in every design document, and re-check the deprecations page at each architecture review.

## Check yourself

1. What does an HL7v2 store do with an incoming message, and which components convert that message to FHIR in Google's reference pattern?
2. Which two data types can the Cloud Healthcare API stream into BigQuery, and what happens to resources loaded through a bulk FHIR import?
3. MedLM and the Healthcare Natural Language API are no longer available. What does Google point to for clinical text extraction, and what caveat does Google attach to MedGemma?
4. What does VPC Service Controls protect against that IAM alone does not?
5. In the worked cost example, which line item is the largest, and which costs are excluded from the subtotal?
6. Why must you decide on CMEK before creating a Healthcare API dataset?

## Further reading

- [Cloud Healthcare API introduction](https://docs.cloud.google.com/healthcare-api/docs/introduction) and [feature deprecations](https://docs.cloud.google.com/healthcare-api/docs/deprecations)
- [Streaming FHIR resource changes to BigQuery](https://docs.cloud.google.com/healthcare-api/docs/how-tos/fhir-bigquery-streaming)
- [Reference patterns (HL7v2 to FHIR with Dataflow and Whistle)](https://docs.cloud.google.com/healthcare-api/docs/reference-patterns)
- [Transmitting HL7v2 messages over TCP/IP (MLLP adapter)](https://docs.cloud.google.com/healthcare-api/docs/how-tos/mllp-adapter)
- [Cloud Healthcare API pricing](https://cloud.google.com/healthcare-api/pricing)
- [Google Cloud Service Specific Terms (generative AI restrictions)](https://cloud.google.com/terms/service-terms)
- [CMEK for Cloud Healthcare API datasets](https://docs.cloud.google.com/healthcare-api/docs/cmek)
- [VPC Service Controls overview](https://docs.cloud.google.com/vpc-service-controls/docs/overview)
- [HIPAA compliance on Google Cloud](https://docs.cloud.google.com/docs/security/compliance/hipaa)
- [Introducing Gemini Enterprise Agent Platform](https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform)
- [MedGemma (Health AI Developer Foundations)](https://developers.google.com/health-ai-developer-foundations/medgemma)
- [Orchestrate jobs by running Nextflow pipelines on Batch](https://docs.cloud.google.com/batch/docs/nextflow)
- [Gemini for healthcare announcement](https://cloud.google.com/blog/products/ai-machine-learning/gemini-for-healthcare)
- [Open Health Stack](https://developers.google.com/open-health-stack)
