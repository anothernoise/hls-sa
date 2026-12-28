# Building a health data lake & lakehouse: a practical guide

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish a managed FHIR service from a general-purpose lakehouse, and design how the two combine.
- Choose an ingestion pattern for each modality: HL7v2, FHIR, DICOM, genomics, claims and notes.
- Lay out bronze, silver and gold tables, including how to partition or cluster each, and explain why OMOP gold tables are clustered by person and concept.
- Run an incremental FHIR Bulk Data load that handles duplicates and deletes, and follow a build order that avoids the common early mistakes.

## Two things the industry calls "health lake"

[Lakehouse vs warehouse](./00-lakehouse-vs-warehouse.md) explains why health data platforms
converge on a lakehouse and what the medallion layers do. This chapter is the build guide. First,
"health lake" means two different things, and most platforms need both.

1. **A managed FHIR service**: AWS HealthLake, the FHIR service in Azure Health Data Services, or
   the Google Cloud Healthcare API. It stores FHIR R4, answers REST search and exports in bulk.
2. **A general-purpose lakehouse**: the platform that takes everything (FHIR, HL7v2, claims,
   imaging metadata, genomics, notes) and refines it into governed, query-ready tables.

The managed service is the transactional and interoperability layer for clinical data. It feeds the
lakehouse through Bulk Data `$export`, exactly as an EHR's FHIR endpoint would. The lakehouse also
ingests what the managed service was never meant to hold: pixel data, genomic files, claims files.

```mermaid
flowchart TB
  HL7["HL7v2 feeds"] -->|"interface engine"| Bronze
  FHIRsrc["FHIR sources<br/>(EHR or managed service, bulk export)"] --> Bronze
  DICOM["DICOM imaging"] --> Bronze
  Genomics["Genomics files"] --> Bronze
  Claims["Claims (X12)"] --> Bronze
  Notes["Clinical notes"] --> Bronze
  Bronze["Bronze: raw, as received"] --> Silver["Silver: cleaned, conformed"]
  Silver --> Gold["Gold: OMOP CDM, marts, features"]
```

## Ingestion patterns per modality

A health lake fails when every source is forced through one pipeline shape. Respect each
modality's transport and landing format at ingest, and normalize downstream.

| Modality | Transport | Ingestion pattern | See |
| --- | --- | --- | --- |
| **HL7v2** (ADT, ORU, ORM) | MLLP over TCP | Interface engine to a message bus; land each message unmodified with its MSH fields extracted as columns | [HL7v2](../02-interoperability/00-hl7v2.md) |
| **FHIR** | REST and Bulk Data `$export` | Scheduled NDJSON export, incremental with `_since` | [FHIR](../02-interoperability/01-fhir.md) |
| **DICOM** | DICOMweb STOW-RS or DIMSE | Keep objects as native DICOM in object storage or an imaging store; index the metadata in a table | [DICOM](../02-interoperability/02-dicom-imaging.md) |
| **Genomics** | Workflow engine output | FASTQ, BAM, CRAM and VCF stay as files referenced by URI; called variants go to a variant store | [Variant stores](../07-genomics/02-variant-stores.md) |
| **Claims** | X12 files (837, 835) | Parse into bronze, then map toward OMOP cost and visit tables | [CDA, X12 and claims](../02-interoperability/09-cda-x12-claims.md) |
| **Notes** | Document feeds | Land raw text; run NLP downstream, never at ingest | [Clinical NLP](../06-ai-ml/00-clinical-nlp.md) |

The common element is the **bronze convention**, not the pipeline mechanics: every source lands
unmodified, tagged with source system, load time and a pointer to the raw object (the provenance
columns in [Data lineage and provenance](./07-data-lineage-provenance.md)).

## Where the managed FHIR service fits (as of December 2026)

| Service | Gives you | Does not give you |
| --- | --- | --- |
| **AWS HealthLake** | FHIR R4 store, REST search, Bulk Data export, SMART on FHIR, SQL access through Athena | HL7v2 or MLLP ingestion (run an interface engine); the lakehouse layers |
| **Azure Health Data Services, FHIR service** | FHIR R4 store, `$export` to Data Lake Storage, bulk `$import`, `$convert-data`, SMART on FHIR | Device ingestion (the MedTech service is deprecated); the lakehouse layers |
| **Google Cloud Healthcare API** | FHIR, HL7v2 and DICOM stores; streaming of FHIR resources and DICOM metadata to BigQuery | HL7v2 streaming to BigQuery; OMOP mapping |

Details and status tables are in [AWS](../04-cloud-platforms/01-aws.md),
[Azure](../04-cloud-platforms/03-azure.md) and [Google Cloud](../04-cloud-platforms/02-gcp.md).
Treat the service's output like any EHR's FHIR endpoint: export to bronze and let the same silver
and gold pipeline handle it. A special-cased pipeline for the managed service is avoidable complexity.

## Worked example: an incremental FHIR bulk load

**1. Export.** Start a system-level or group-level export with `_since` set to the previous run's
`transactionTime`. Poll the status URL. The completion manifest lists `output` files (NDJSON, one
resource per line), an optional `deleted` array and an `error` array. Store the manifest's
`transactionTime`; it is the `_since` of the next run. As of December 2026 the published Bulk Data
Access guide is v4.0.0 (18 December 2026), and many servers implement an earlier version, so read
the server's CapabilityStatement before relying on a parameter.

**2. Land in bronze, unparsed.** The DDL below is Apache Iceberg on Spark.

```sql
CREATE TABLE lake.bronze.fhir_resource (
  source_system   STRING,
  resource_type   STRING,
  ingested_at     TIMESTAMP,
  export_txn_time TIMESTAMP,   -- transactionTime of the export run
  raw_object      STRING,      -- object path of the NDJSON file
  raw_line        BIGINT,
  body            STRING,      -- the resource or deletion Bundle JSON, unmodified
  deleted_id      STRING       -- set only on deletion rows (tombstones): the deleted resource id
) USING iceberg
PARTITIONED BY (source_system, resource_type, day(ingested_at));
```

**3. Upsert into silver, newest version wins.** Exports overlap and can contain duplicates, so the
load must be idempotent. A deletion row (step 4) competes with the resource versions, so a replay of
bronze cannot bring a deleted record back. `meta.lastUpdated` is optional in FHIR, so the query
falls back to the export's transaction time. Silver keeps deleted ids as flagged rows.

```sql
MERGE INTO lake.silver.observation AS t
USING (
  SELECT source_system, id, last_updated, is_deleted, body, raw_object, raw_line
  FROM (
    SELECT *, ROW_NUMBER() OVER (
             PARTITION BY source_system, id ORDER BY last_updated DESC, is_deleted DESC) AS rn
    FROM (
      SELECT source_system, raw_object, raw_line, body,
             COALESCE(deleted_id, get_json_object(body, '$.id')) AS id,
             COALESCE(CAST(get_json_object(body, '$.meta.lastUpdated') AS TIMESTAMP),
                      export_txn_time) AS last_updated,
             deleted_id IS NOT NULL AS is_deleted
      FROM lake.bronze.fhir_resource
      WHERE resource_type = 'Observation' AND ingested_at >= TIMESTAMP '2026-12-20 00:00:00'
    )
  ) WHERE rn = 1
) AS s
ON t.source_system = s.source_system AND t.id = s.id
WHEN MATCHED AND s.last_updated > t.last_updated THEN UPDATE SET
  t.last_updated = s.last_updated, t.is_deleted = s.is_deleted, t.body = s.body,
  t.raw_object = s.raw_object, t.raw_line = s.raw_line
WHEN NOT MATCHED THEN
  INSERT (source_system, id, last_updated, is_deleted, body, raw_object, raw_line)
  VALUES (s.source_system, s.id, s.last_updated, s.is_deleted, s.body, s.raw_object, s.raw_line);
```

A production silver table also projects the elements you query (code, subject, effective time,
value) into typed columns.

**4. Land deletes in bronze.** The manifest's `deleted` array lists files, not ids. Each line in
those files is a transaction Bundle whose entries have `request.method` `DELETE` and a
`request.url` such as `Observation/456`. For each entry, write a bronze row with `resource_type`
and `deleted_id` parsed from the URL, the Bundle line as `body`, and the run's `export_txn_time`.
The merge in step 3 then flags the silver row, and gold excludes flagged rows. If the server does
not report deletes, an incremental load never removes anything: schedule a periodic full export,
compare ids, and write the same rows for the missing ones.

## File formats, partitioning and clustering

- **Tabular data** goes to Parquet under an open table format (Apache Iceberg or Delta Lake) for
  transactions, schema evolution and time travel.
- **Bronze: partition by source and load date, never by patient.** Data arrives by source and
  day, and reprocessing is by source and day.
- **Gold OMOP tables: cluster by `person_id` and the domain concept column.** Do not partition by
  event month.
- **Large binary objects stay as native files**, referenced by URI from a metadata table. Do not
  put pixel data, BAM or CRAM content into Parquet rows.
- **Plan for schema drift.** FHIR extensions and HL7v2 Z-segments appear without notice. Keep raw
  payloads in bronze, use a table format that accepts added columns, and put a
  [data contract](./03-governance-contracts.md) at the silver boundary so a breaking change fails loudly.

### Why not partition by patient? The arithmetic

Take a 200 GB table for 2 million patients (illustrative figures). Iceberg's default target file
size is 512 MB, so a well-compacted table has about 400 files. Partitioned by patient it has at
least 2 million files averaging 100 KB. Every query plan must list and open far more files for the
same bytes, and the table's metadata grows with the file count.

### Why OMOP gold is clustered, not date-partitioned

Partitioning `condition_occurrence` by start-date month is a tempting default and usually the wrong
one. Look at what OHDSI-generated cohort SQL does: it joins event tables to
a cohort or to `person` on `person_id`, filters on `*_concept_id` through a concept-set table, and
applies dates **relative to each person's index date**. There is rarely a constant calendar range
for the engine to prune on, so month partitions cost file fragmentation and give little back.

| Platform | Layout for `condition_occurrence` | Source guidance |
| --- | --- | --- |
| Databricks (Delta or managed Iceberg) | `CLUSTER BY (person_id, condition_concept_id)` | Liquid clustering is recommended for all new tables; do not partition tables under 1 TB; up to four clustering keys |
| Apache Iceberg (open engines) | `PARTITIONED BY (bucket(64, person_id))`, then `ALTER TABLE ... WRITE ORDERED BY person_id, condition_concept_id` | Hidden partitioning; bucket count is a tuning choice |
| BigQuery | `CLUSTER BY person_id, condition_concept_id` | Up to four clustering columns |

Date partitioning still has a place: bronze tables, calendar-bounded reporting marts, and very
large event tables where a coarse year partition aids retention and maintenance. Measure with your
own cohort queries before adding it.

## Failure modes

| Failure | Symptom | Prevention |
| --- | --- | --- |
| Transforming at ingest | A parser bug loses data that cannot be recovered | Land raw first; parse from bronze |
| Non-idempotent loads | Duplicates after a retried or overlapping export | Merge on source and resource id; keep the newest `meta.lastUpdated` |
| Deletes ignored | Withdrawn or merged records persist in gold | Land the `deleted` files as bronze tombstones; reconcile with periodic full exports |
| Small files | Slow planning, rising storage request costs | Partition coarsely; compact on a schedule |
| Patient identity not resolved | One person appears as several `person_id` values across sources | Resolve identity in silver before OMOP ([patient identity](../02-interoperability/13-patient-provider-identity.md)) |
| HL7v2 treated as rows too early | Later messages overwrite earlier state with no history | Keep every message; derive current state in silver using message time and event type |
| Governance added late | Unmasked copies already exist | Classify and mask from the first table ([governance](./03-governance-contracts.md)) |

## A build sequence

Build depth-first on one source.

1. **Stand up bronze with no business logic.** Land one source in its native format and prove
   that ingestion, replay and provenance columns work.
2. **Take that source end to end**: bronze, silver, OMOP gold, validated with Achilles and the
   Data Quality Dashboard ([OMOP on the cloud](./01-omop-on-cloud.md)).
3. **Add governance with the first table**: classification, masking, audit and
   [lineage events](./07-data-lineage-provenance.md).
4. **Add the managed FHIR service, if used, as another bronze source.**
5. **Add imaging and genomics as parallel tracks.** Their pointer-based tables do not depend on
   the clinical track.
6. **Gate gold on data-quality results** before any analysis uses it.

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a
scaffold (build-out planned), not a working lab. The
[`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws) repository does
contain working Iceberg table designs for variant data. For this chapter, use the following
self-contained exercise with any engine that reads newline-delimited JSON (DuckDB or Spark).

1. Generate synthetic patients with [Synthea](https://github.com/synthetichealth/synthea) with
   `exporter.fhir.bulk_data = true`, which writes NDJSON files per resource type.
2. Load the Observation file into a bronze table shaped like the DDL above, one row per line.
3. Load the same file a second time, then run the upsert. Confirm that silver has no duplicates.
4. Edit three lines to raise `meta.lastUpdated` and change a value, reload and upsert. Confirm
   that the three rows updated and that bronze still holds both versions.
5. Write the query "all HbA1c results for the people in a 1,000-person cohort" and inspect the plan
   on a layout sorted by person and on one partitioned by month. Note the files scanned.

## Design guidance

1. **Respect each modality's transport at ingest** and normalize downstream.
2. **Treat a managed FHIR service as one bronze source**, not as a replacement for the lakehouse.
3. **Keep large binary data as files with pointers.**
4. **Partition bronze by source and load date; cluster OMOP gold by person and concept.**
5. **Make every load idempotent and decide how deletes arrive** before the first production run.
6. **Build one source end to end** before adding breadth.
7. **State the platform's layout guidance with its date**; clustering features change quickly.

## Check yourself

1. Why is a managed FHIR service not a substitute for the lakehouse, and which modalities does it
   leave out?
2. In the incremental load, what value becomes the next run's `_since`, and why must the silver
   load be idempotent?
3. How do deletes reach the lakehouse, and what do you do when the server does not report them?
4. Using the chapter's arithmetic, how many files does the 200 GB table have when compacted, and
   how many at minimum when partitioned by patient?
5. Why does month partitioning of `condition_occurrence` rarely prune for OHDSI cohort queries,
   and what layout is the better default?
6. An engineer proposes storing DICOM pixel data in Parquet rows "for consistency". What do you
   answer?

## Further reading

- [FHIR Bulk Data Access](https://hl7.org/fhir/uv/bulkdata/)
- [Apache Iceberg partitioning](https://iceberg.apache.org/docs/latest/partitioning/) · [Iceberg table configuration](https://iceberg.apache.org/docs/latest/configuration/)
- [Databricks: liquid clustering](https://docs.databricks.com/aws/en/delta/clustering) · [when to partition tables](https://docs.databricks.com/aws/en/tables/partitions) · [BigQuery clustered tables](https://docs.cloud.google.com/bigquery/docs/clustered-tables)
- [AWS HealthLake](https://aws.amazon.com/healthlake/) · [Azure Health Data Services](https://learn.microsoft.com/en-us/azure/healthcare-apis/) · [Google Cloud Healthcare API](https://cloud.google.com/healthcare-api)
- [Lakehouse vs warehouse](./00-lakehouse-vs-warehouse.md) · [OMOP on the cloud](./01-omop-on-cloud.md) · [Governance and data contracts](./03-governance-contracts.md)
