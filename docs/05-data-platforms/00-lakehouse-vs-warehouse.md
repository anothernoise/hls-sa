# Lakehouse vs warehouse

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish data lake, data warehouse and lakehouse, and say when each fits a health or life-science workload.
- Explain what an open table format adds to files in object storage, and what it costs to operate.
- Apply the medallion (bronze, silver, gold) pattern with an explicit contract for each layer.
- Choose a model for the gold layer and justify an architecture from the shape of the data.

## Three architectures, one decision

| | Data warehouse | Data lake | Lakehouse |
| --- | --- | --- | --- |
| Stores | Structured, modeled tables | Files in any format | Files plus transactional tables over them |
| Schema | On write | On read | Both |
| Strength | Fast SQL and BI on clean data | Cheap storage of everything | One governed copy for SQL, ML and files |
| Weakness | Not designed or priced to process pixels or reads as rows; native storage is usually a vendor format | No transactions, weak governance, easily becomes a swamp | More moving parts to operate: compaction, catalogs, engine compatibility |
| Health fit | Claims and financial reporting | Genomics, imaging, raw FHIR and HL7v2 | Real-world data, OMOP, ML on mixed data |
| Examples | Snowflake, Amazon Redshift, BigQuery | Amazon S3, Azure Data Lake Storage, Google Cloud Storage | Delta Lake or Apache Iceberg tables on object storage, queried by Databricks, Snowflake and other engines |

The lakehouse idea was set out by Armbrust and colleagues in 2021: keep data in open file formats
on object storage, and add a metadata layer that gives warehouse features such as transactions and
schema enforcement. It suits health data because the domain mixes very large binary and
semi-structured data with a need for governed, query-ready models such as OMOP, and you do not
want to copy data between a separate lake and warehouse. The line has blurred: warehouses now
read and write open tables (see [Snowflake](../04-cloud-platforms/05-snowflake.md)) and lakehouse
platforms offer serverless SQL (see [Databricks](../04-cloud-platforms/04-databricks.md)). The
decision today is less "which product" than "where does the durable copy live, in what format,
and which catalog governs it".

The catalog choice usually follows the platform: Unity Catalog (Databricks), Horizon Catalog
(Snowflake), Glue Data Catalog with Lake Formation (AWS), the Lakehouse runtime catalog (Google
Cloud), the OneLake catalog (Microsoft Fabric), or Apache Polaris where you want an open,
engine-neutral Iceberg REST catalog. Compare them on which engines can write through them, which
row and column policies other engines honour, and how you would move the table metadata out.

## What a table format adds

A directory of Parquet files is not a table. **Apache Iceberg** and **Delta Lake** add a
transaction log or metadata tree on top of the files, which provides:

- **Atomic commits**, so a reader never sees half of a load.
- **Schema evolution**, so adding a column does not rewrite the data.
- **Time travel**, so a study can be re-run against the table as it was. Retention is finite. In
  Delta Lake, table history is kept 30 days and removed data files 7 days by default, so once
  `VACUUM` runs you can rely on only 7 days. To extend the window, raise both
  `delta.logRetentionDuration` and `delta.deletedFileRetentionDuration`.
- **Row-level updates and deletes**, needed for late corrections and for erasure requests. A
  delete is logical until old files are purged (see
  [Data lineage and provenance](./07-data-lineage-provenance.md)).

The costs are operational. Tables need compaction and snapshot expiry. The catalog that tracks
them becomes a critical service. Fine-grained policies set in one engine's catalog are not
automatically enforced by another engine reading the same files (see
[Governance](./03-governance-contracts.md)).

## The medallion pattern

```mermaid
flowchart LR
  subgraph Bronze["Bronze: raw, append-only"]
    B["FHIR NDJSON, HL7v2, X12 claims,<br/>lab feeds, DICOM pointers"]
  end
  subgraph Silver["Silver: cleaned, conformed"]
    S["Parsed, validated, deduplicated,<br/>terminology-mapped"]
  end
  subgraph Gold["Gold: analytics-ready"]
    G["OMOP CDM, dimensional marts,<br/>feature tables"]
  end
  B --> S --> G
  G --> Use["BI, ML, RWE"]
```

Each layer is a contract, not just a folder.

| Layer | Guarantees | Typical readers | Changes allowed |
| --- | --- | --- | --- |
| **Bronze** | Exactly what the source sent, with source, load time and file pointer | Pipelines; engineers in a break-glass session | Append only; deletion through the erasure process |
| **Silver** | Parsed, typed, deduplicated; one identity per patient; source codes preserved beside mapped codes | Pipelines; data engineers with masked identifiers | Upserts; reproducible from bronze |
| **Gold** | A documented model with quality checks and a [data contract](./03-governance-contracts.md) | Analysts, researchers, models, through masks and row filters | Rebuilt or incrementally refreshed from silver |

Bronze is the audit trail and the insurance for reprocessing. When a mapping bug is found a year
later, you fix the code and replay. It also supports the traceability that
[GxP data integrity](../03-compliance/02-gxp-part11.md) and regulatory-grade
[RWE](./02-rwd-rwe.md) expect.

## Modeling the gold layer

| Model | Use | Trade-off |
| --- | --- | --- |
| **OMOP CDM** | Observational research, RWE, multi-site studies ([OMOP on the cloud](./01-omop-on-cloud.md)) | Vocabulary mapping is the main cost; loses operational detail that has no OMOP home |
| **Dimensional (star schema)** | BI and operational or financial reporting | Fast and familiar; each mart answers a narrow set of questions |
| **Feature tables** | Model training and scoring | Must be point-in-time correct to avoid leakage |
| **FHIR-shaped** | Serving applications and APIs | Awkward for population analytics without flattening ([SQL on FHIR](../02-interoperability/07-sql-on-fhir.md)) |

Building more than one gold model from the same silver layer is normal: OMOP for research and a
star schema for finance.

## Worked example: deciding from the shape of the data

A regional health system plans a platform. The volumes below are planning assumptions for the
example; replace them with measured values.

| Data | Assumed volume | Shape |
| --- | --- | --- |
| EHR extract as FHIR, 10 years | 2 TB | Semi-structured, frequent schema drift |
| Claims and remittances | 300 GB | Structured |
| Imaging archive | 250 TB | Binary DICOM objects |
| Genomics pilot | 60 TB | Binary read files plus variant calls |
| OMOP gold derived from the above | 400 GB | Structured, modeled |

Reasoning:

1. More than 99 percent of the bytes are binary objects that no SQL engine should ingest as rows.
   They need object storage and a metadata table of pointers. A warehouse alone cannot be the platform.
2. The data analysts query (OMOP and claims marts) is under 1 TB. Engine choice for that part
   should follow team skills and governance, not raw scale. At this size the layout rule is
   "do not partition; cluster" (see [Building a health lakehouse](./08-building-health-lakehouse.md)).
3. The FHIR extract drifts and must be replayable, which argues for a raw bronze copy and schema
   evolution in silver.
4. Research wants OMOP and finance wants a star schema, from one conformed silver layer.

Decision: a lakehouse. Object storage holds the durable copy. Open tables hold bronze, silver and
gold. One catalog governs access. A warehouse-style SQL endpoint serves the gold layer. If the
scope were only the 300 GB of claims for BI, a warehouse would be the simpler and better answer.

## Choosing for a workload

| If the workload is | Prefer | Because |
| --- | --- | --- |
| Structured claims and BI, a SQL team, little platform staff | Warehouse | Least to operate |
| Mixed raw and modeled data, imaging or genomics, ML | Lakehouse | One governed copy across files and tables |
| Archive of raw genomics or DICOM with occasional batch use | Lake tier under either | Cheapest storage; add tables when query needs appear |
| Two engines already in place | Lakehouse on one open table format | Avoid maintaining the same data twice |

## Failure modes

| Failure | What happens | Prevention |
| --- | --- | --- |
| No bronze layer | A parsing bug cannot be corrected after the fact | Land raw data first, always |
| Lake without a catalog | Nobody knows what exists or who may read it | Register every table; classify on arrival |
| Policies in one engine only | A second engine reads unmasked files | Deny direct storage access; share through governed interfaces |
| Table maintenance skipped | Small files and long snapshot history slow every query | Schedule compaction and snapshot expiry |
| Gold copied into many marts by hand | Numbers disagree between reports | Derive every gold model from the same silver tables, in code |
| Vendor-format lock-in discovered late | Migration means re-exporting everything | Keep the durable copy in an open format ([portability](../04-cloud-platforms/08-portability-lock-in.md)) |

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a
scaffold (build-out planned), not a working lab. Use this self-contained exercise.

1. Write the volume table for an organization you know: each data type, its size and its shape.
2. Compute the share of bytes that is binary and the size of the data analysts will query.
3. Decide between warehouse, lake and lakehouse, and write three sentences defending the choice
   to a finance director.
4. For each medallion layer, write the contract: guarantees, readers and allowed changes.
5. Name the two gold models you would build first and the question each must answer.

## Design guidance

1. **Decide from the shape of the data**: where the bytes are, and what analysts actually query.
2. **Keep the durable copy in an open format** and treat the engine as replaceable.
3. **Give each layer a written contract**, and keep bronze append-only.
4. **Choose the gold model per question**; expect more than one.
5. **Budget for table maintenance and a catalog** as part of the platform, not as an afterthought.
6. **Do not build a lakehouse for a warehouse-sized problem.**

## Check yourself

1. What does a table format add to Parquet files, and name two operational costs it brings.
2. Why does the lakehouse suit health data better than a warehouse alone or a lake alone?
3. What does each medallion layer guarantee, and why is bronze append-only?
4. In the worked example, which two facts drove the decision, and when would a warehouse have been
   the better answer?
5. When would you build two gold models from the same silver layer?
6. Why is time travel not a substitute for an archived study dataset?

## Further reading

- Armbrust et al., [Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf), CIDR 2021
- [Apache Iceberg specification](https://iceberg.apache.org/spec/) · [Delta Lake protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md)
- [The medallion architecture](https://www.databricks.com/glossary/medallion-architecture)
- [Kimball dimensional modeling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)
- [Building a health data lake and lakehouse](./08-building-health-lakehouse.md) · [Portability and lock-in](../04-cloud-platforms/08-portability-lock-in.md)
