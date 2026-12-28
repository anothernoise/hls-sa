# Databricks for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain the lakehouse model and why it suits HLS data engineering and ML.
- Place dbignite, Glow and Unity Catalog in an HLS reference architecture, and say how mature each is.
- Write the Unity Catalog row filter and column mask that protect PHI in an OMOP table.
- Decide when Databricks is the right layer, independently of the underlying cloud, and state the conditions for running PHI on it.

## Databricks's HLS positioning

Databricks is not a cloud. It runs on AWS, Azure and Google Cloud, so you choose it for the **lakehouse and ML layer**, not for managed clinical endpoints: it has no FHIR server, DICOM store or HL7v2 interface. Its HLS offer is a general data platform (Delta Lake, Unity Catalog, Spark, SQL, model serving) plus open-source accelerators for healthcare data. It is the strongest fit when the centre of gravity is data engineering, OMOP and real-world evidence, genomics at scale, or ML.

Product names have moved several times. Databricks keeps a [table of current and former names](https://docs.databricks.com/aws/en/resources/product-name-changes); the ones you will meet in older HLS material are:

| Name as of December 2026 | Former names you will see |
| --- | --- |
| Data + AI Platform | Lakehouse Platform, Data Intelligence Platform ("Lakehouse for Healthcare and Life Sciences" was the industry packaging of it) |
| Model Serving | Mosaic AI Model Serving |
| Databricks AI Search | Mosaic AI Vector Search |
| Lakeflow pipelines | Delta Live Tables (DLT), Lakeflow Declarative Pipelines |
| Lakeflow Jobs | Databricks Workflows |
| OpenSharing | Delta Sharing |
| Unity Gateway | Mosaic AI Gateway, AI Gateway |

The "Mosaic AI" brand that earlier editions of this chapter used is no longer the current name of any of these.

## The lakehouse model

A lakehouse combines the cheap, open storage of a data lake with the reliability of a warehouse through **Delta Lake** (ACID transactions, schema enforcement and time travel on object storage). For HLS this matters because you have petabyte-scale raw data (genomics, imaging) and governed, query-ready tables (OMOP) in one place, without copying between a lake and a separate warehouse.

```mermaid
flowchart TB
  FHIR["FHIR bulk export (NDJSON) or bundles"] -->|"dbignite or SQL"| Bronze["Bronze: raw"]
  Genomics["VCF / BGEN / PLINK"] -->|"Glow"| Bronze
  Bronze --> Silver["Silver: conformed"]
  Silver --> Gold["Gold: OMOP CDM and features"]
  Gold --> ML["MLflow and Model Serving"]
  Gold --> BI["Databricks SQL and BI"]
  UC["Unity Catalog: access, masks, lineage, audit"] -.-> Gold
```

See [Lakehouse vs warehouse](../05-data-platforms/00-lakehouse-vs-warehouse.md) for the comparison and [Building a health data lake & lakehouse](../05-data-platforms/08-building-health-lakehouse.md) for the build.

## The key HLS components

| Component | Role | Status and maturity (as of December 2026) |
| --- | --- | --- |
| **Delta Lake** | Storage format: ACID tables, time travel, schema evolution on object storage. | Core product. Unity Catalog can also create managed Apache Iceberg tables, readable by external Iceberg engines. |
| **Unity Catalog** | Governance: grants, row filters, column masks, attribute-based (ABAC) policies driven by governed tags, lineage, audit logs in system tables. | Core product. |
| **dbignite** | Open-source library that extracts and flattens resources from FHIR bundles into Spark tables, with FHIR R4 and R5 schemas and an OMOP mapping module. | Open-source repository under `databricks-industry-solutions`, last updated February 2026. Its README states no support commitment, so pin a commit and test it against your data. Set `schema_version` to `r4` or `r5`: the default is `ci-build`, which holds unfinalised FHIR changes. |
| **Glow** | Open-source toolkit for large-scale genomic analysis on Spark; reads VCF, BGEN and PLINK. | Active open-source project. |
| **MLflow and Model Serving** | Experiment tracking, model registry and serving next to the governed data. | Core product. |
| **Foundation Model APIs** | Databricks-hosted foundation models through pay-per-token or provisioned-throughput endpoints. | Core product. Databricks states provisioned-throughput endpoints are available with compliance certifications such as HIPAA; check the mode you intend to use. |
| **Clean Rooms** | Multi-party analysis: collaborators run approved notebooks over each other's shared tables in an isolated environment and cannot read each other's rows. | Core product. Every collaborator must use Databricks. |
| **Solution accelerators** | Example notebooks for OMOP, FHIR and other HLS patterns. | Starting points you own after cloning, not maintained products. |

## Reference architecture: RWD and OMOP lakehouse

```mermaid
flowchart TB
  EHR["FHIR bulk export from a managed FHIR service"] --> Bronze["Bronze (Delta)"]
  Claims["Claims (X12 837/835, parsed upstream)"] --> Bronze
  Labs["Lab feeds"] --> Bronze
  Bronze --> Silver["Silver (conformed, de-duplicated)"]
  Silver --> OMOP["Gold: OMOP CDM"]
  OMOP --> RWE["Cohorts and RWE studies"]
  OMOP --> Pred["Risk models (MLflow, Model Serving)"]
  UC["Unity Catalog: PHI governance"] -.-> OMOP
```

A managed FHIR service (HealthLake, Azure Health Data Services or the Cloud Healthcare API) handles transactional interoperability; Databricks handles the analytical lakehouse downstream of its bulk export. Bronze holds the raw NDJSON exactly as received, Silver holds one conformed row per resource version, and Gold holds OMOP tables and model features. See [OMOP on cloud](../05-data-platforms/01-omop-on-cloud.md) and [Real-world data and evidence](../05-data-platforms/02-rwd-rwe.md).

## Worked example: governing PHI in a Gold table

Two requirements are typical: analysts must not see direct identifiers, and site-restricted users must only see their own care site's visits. In Unity Catalog both are SQL functions attached to the table.

```sql
-- Column mask: only members of phi_readers see the medical record number
CREATE OR REPLACE FUNCTION gov.mask_mrn(mrn STRING)
  RETURNS STRING
  RETURN CASE WHEN is_account_group_member('phi_readers') THEN mrn ELSE '***' END;

ALTER TABLE clinical.gold.person_identity
  ALTER COLUMN mrn SET MASK gov.mask_mrn;

-- Row filter: members of all_sites see everything; others see care site 101 only
CREATE OR REPLACE FUNCTION gov.site_filter(care_site_id BIGINT)
  RETURNS BOOLEAN
  RETURN is_account_group_member('all_sites') OR care_site_id = 101;

ALTER TABLE clinical.gold.visit_occurrence
  SET ROW FILTER gov.site_filter ON (care_site_id);
```

What an experienced reviewer will ask next:

- **Does it scale past a few tables?** Per-table masks and filters are managed by each table owner. For consistent rules across an OMOP schema, Databricks recommends ABAC policies, which attach at catalog or schema level and apply through governed tags (tag a column `phi`, and the mask follows).
- **What bypasses it?** Anyone who reads the underlying files directly with cloud storage credentials is outside Unity Catalog, so lock those down. A copy (`CREATE TABLE AS SELECT`, an export) made by someone who sees clear values is an ordinary object with no mask unless you add one.
- **What is merely restricted?** These [limitations](https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/) refuse access rather than leak it. Table-level filters and masks cannot be applied to views; tables that carry them do not support path-based access, time travel or clones, and cannot be read through the Iceberg REST catalog or Unity REST APIs (except for cross-engine ABAC). Runtimes below 12.2 LTS return no data.
- **Which compute can read it?** On dedicated access mode, common for ML clusters, reading these tables needs Databricks Runtime 15.4 LTS or later and serverless compute enabled in the workspace; writing needs 16.3 or later.
- **Is the real filter hard-coded?** The literal `101` is for illustration. In practice the function looks up the caller's permitted sites in a mapping table.
- **Where is the evidence?** Audit logs are queryable as a system table and Unity Catalog records lineage. That is what you hand a [HITRUST](../03-compliance/01-hitrust.md) assessor, with the caveat that you must set and document their retention.

## Loading FHIR: dbignite or plain SQL

There are two reasonable on-ramps for FHIR data, and the choice is a trade-off.

- **dbignite** understands bundles (and bulk-export NDJSON) and FHIR resource schemas, and gets you flattened tables quickly. Name the FHIR version, `FhirSchemaModel(schema_version="r4")`; never rely on the default. You take a dependency on an open-source library whose release cadence you do not control.
- **Plain SQL or Lakeflow pipelines** over bulk-export NDJSON (one resource per line) need no extra library: read the files with `read_files`, keep the raw JSON in Bronze, and project the elements you need in Silver. You write more mapping code and own all of it.

For a bulk-export-driven platform the second is often the lower-risk default; dbignite earns its place when the source delivers bundles (for example messages or documents), when you need many resource types flattened at once, or when you want its OMOP mappings as a starting point. Either way, keep the raw payload so that a mapping fix can be replayed. See [SQL on FHIR](../02-interoperability/07-sql-on-fhir.md).

## Governance and HIPAA on Databricks

- **The BAA is tied to a setting.** HIPAA controls require enabling the **compliance security profile** on the workspace; doing so is how you accept Databricks's BAA if you have no separately negotiated one. The profile adds monitoring agents and a hardened compute image.
- **The profile is intended to be permanent.** If a workspace has ever processed regulated data, the profile cannot be removed; you would have to delete the workspace. Decide the workspace layout (PHI and non-PHI workspaces) before you turn it on.
- **Not every feature is in scope.** Only specific preview features are supported for regulated data, and feature availability differs by compliance standard and region. Check the feature you plan to use, especially serverless and AI features.
- **Your cloud account still matters.** Data sits in your cloud storage, so the hyperscaler's BAA, encryption keys, network controls and storage policies are part of the same control set. See [HIPAA](../03-compliance/00-hipaa.md).

## Sharing and clean rooms

OpenSharing (formerly Delta Sharing) gives another organisation read access to tables without copying them into a vendor-specific format, and Clean Rooms build on it for joint analysis through approved notebooks. Two limits to state up front: every clean-room collaborator needs a Databricks workspace with serverless compute, and a clean room controls what code runs, not whether the collaboration is lawful. The data use agreement or BAA still has to exist. Snowflake and AWS offer comparable clean-room products; see [Snowflake for HLS](./05-snowflake.md).

## Failure modes and trade-offs

- **Treating accelerators as products.** A solution accelerator is a notebook you now maintain. Budget for it.
- **Naming drift in documents.** A design that says "Mosaic AI Model Serving" or "DLT" is not wrong, but it signals stale sources. Use the current names and keep the mapping table handy.
- **Cluster and serverless cost.** All-purpose clusters left running, and SQL warehouses sized for peak, are the usual overruns. Use job compute for pipelines, auto-termination, and serverless usage policies.
- **Small-file and skew problems in genomics.** Variant tables partitioned too finely produce millions of small files. Partition by chromosome or a coarse bucket and test with real cohort sizes. See [Variant stores](../07-genomics/02-variant-stores.md).
- **Assuming portability.** Delta and Iceberg data is portable; jobs, Unity Catalog policies, notebooks and serving endpoints are not. See [Portability and lock-in](./08-portability-lock-in.md).
- **Governance bypass through direct storage access.** See the worked example.

## When Databricks is the right call

- The use case is OMOP and RWD, genomics at scale, or ML, not transactional FHIR serving.
- The team already runs Databricks for data engineering.
- You need fine-grained PHI governance across a multi-modal estate and are prepared to run it through Unity Catalog.
- You want the same data platform on more than one cloud.

Lean towards Snowflake when the team is SQL-only and wants less to operate, and towards a hyperscaler's native stack when the organisation is standardised on it and has no Spark skills.

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a scaffold (README and architecture note); its build-out is planned, so it is not a working lab yet. Use this self-contained exercise in any Databricks workspace with Unity Catalog, using synthetic data only.

1. Generate a small synthetic population with [Synthea](https://github.com/synthetichealth/synthea) and export FHIR R4 as bulk NDJSON.
2. Load the `Patient` and `Encounter` files into Bronze tables as raw JSON strings, then build Silver tables that project `id`, `birthDate`, `gender`, and the encounter `period` and `class`.
3. Create a `person_identity` table with a made-up medical record number per patient. Apply the column mask from the worked example and query it as a member and a non-member of `phi_readers`.
4. Apply a row filter on a care-site column and verify it with two users.
5. Find your own queries in the audit system table and note which columns you would show an assessor.

Success criterion: you can show masked and unmasked results for the same query from two identities, and point to the audit rows that record both.

## Design guidance

- Use Databricks for the analytical layer; keep transactional FHIR and DICOM in a managed service or dedicated server.
- Enable the compliance security profile on PHI workspaces from the start and separate PHI from non-PHI workspaces.
- Express PHI rules as ABAC policies on governed tags, not as one-off masks, once you have more than a handful of tables.
- Keep raw source payloads in Bronze so mappings can be replayed.
- Treat open-source accelerators as code you own: pin versions, add tests, and plan for their maintenance.
- Deny direct access to the underlying storage paths for anyone who should be subject to Unity Catalog policies.

## Check yourself

1. Why do you choose Databricks for a layer, not as a cloud, and which layer is that?
2. Give the current names for "Mosaic AI Model Serving", "Delta Live Tables" and "Delta Sharing".
3. Which setting must be enabled on a workspace before PHI is processed, and why should you decide on it before the workspace holds regulated data?
4. In the worked example, name two ways unmasked data can still reach someone despite the mask and row filter, and one limitation that refuses access instead of leaking.
5. When would you choose dbignite over plain SQL on bulk-export NDJSON, and what dependency do you accept?
6. What does every collaborator in a Databricks clean room need?

## Further reading

- [Databricks product name changes](https://docs.databricks.com/aws/en/resources/product-name-changes)
- [What is Unity Catalog?](https://docs.databricks.com/aws/en/data-governance/unity-catalog/) and [row filters and column masks](https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/)
- [HIPAA compliance controls](https://docs.databricks.com/aws/en/security/privacy/hipaa) and [enhanced security and compliance settings](https://docs.databricks.com/aws/en/security/privacy/enhanced-security-compliance)
- [Databricks Foundation Model APIs](https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/)
- [What is Databricks Clean Rooms?](https://docs.databricks.com/aws/en/clean-rooms/)
- [Medallion architecture](https://docs.databricks.com/aws/en/lakehouse/medallion)
- [dbignite (GitHub)](https://github.com/databricks-industry-solutions/dbignite) and [OMOP CDM solution accelerator (GitHub)](https://github.com/databricks-industry-solutions/omop-cdm)
- [Glow: genomics on Spark](https://projectglow.io/)
- [Databricks for Healthcare and Life Sciences](https://www.databricks.com/solutions/industries/healthcare-and-life-sciences)
