# Data lineage & provenance

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish provenance from lineage, and FHIR Provenance from FHIR AuditEvent.
- Carry record-level provenance from a clinical source into a lakehouse table.
- Choose a lineage backend, and read an OpenLineage event with column-level lineage.
- Reconcile an immutable raw layer with a legal duty to erase personal data.

## Two related but different questions

- **Provenance** is the origin and chain of custody of **one fact**. Where did this value come
  from: which instrument result, which message, which version of which resource? It answers "can
  I trust this data point?"
- **Lineage** is the map of **transformations between datasets and columns**. How was table X
  derived from tables Y and Z? It answers "what breaks downstream if I change this?" and "where do
  I look when this number is wrong?"

```mermaid
flowchart LR
  subgraph Prov["Provenance: one fact"]
    Src["Analyzer result"] --> Msg["HL7v2 message"] --> Val["This value"]
  end
  subgraph Lin["Lineage: transformations"]
    T1["Table Y"] --> T3["Table X"]
    T2["Table Z"] --> T3
    T3 --> T4["Gold OMOP table"]
  end
```

Health platforms need both. An [RWE](./02-rwd-rwe.md) submission must show traceability from
result to source, which the FDA treats as part of data reliability. A
[regulated AI artifact](../06-ai-ml/07-regulated-ai-artifacts.md) must trace a model to its
training data ([MLOps](../06-ai-ml/04-mlops-governance.md)). [GxP](../03-compliance/02-gxp-part11.md)
records need an audit trail. A genomics result must name the workflow version and inputs that
produced it ([workflow orchestration](../07-genomics/05-workflow-orchestration.md)).

## Record-level provenance in FHIR

FHIR has two resources that are often confused. The specification bases Provenance on the W3C
PROV model and draws the line this way: Provenance covers the generation of a record, and
AuditEvent covers its use and other activity.

| | Provenance | AuditEvent |
| --- | --- | --- |
| Question | Who or what produced this version of the record, from what? | Who did what to which record, and when? |
| Written by | Usually the application that creates or updates the resource | Usually the system that responds to the request |
| Required elements (R4) | `target`, `recorded`, `agent.who` | `type`, `recorded`, `agent.requestor`, `source.observer` |
| Useful optional elements | `entity.role` and `entity.what` (the source), `activity`, `signature` | `action`, `outcome`, `purposeOfEvent`, `entity.what`, `entity.query` |
| Typical consumer | Clinician or analyst judging trust; data pipeline | Privacy and security officers; see [governance](./03-governance-contracts.md) |

**US Core 6.1.0**, the certification baseline, requires each US Core Provenance to carry the
target and the date and time of the activity, and to support the author organization and the
transmitter. Expect an EHR's API to supply that much, and little more.

### Worked example: a lab result that arrived as HL7v2

An interface engine receives an ORU message from a reference laboratory and creates an Observation.
The Provenance it writes alongside:

```json
{
  "resourceType": "Provenance",
  "target": [{ "reference": "Observation/hba1c-778/_history/1" }],
  "occurredDateTime": "2026-11-03T08:41:00Z",
  "recorded": "2026-11-03T08:41:07Z",
  "activity": { "coding": [{
    "system": "http://terminology.hl7.org/CodeSystem/v3-DataOperation", "code": "CREATE" }] },
  "agent": [
    { "type": { "coding": [{
        "system": "http://terminology.hl7.org/CodeSystem/provenance-participant-type",
        "code": "author" }] },
      "who": { "reference": "Organization/reference-lab" } },
    { "type": { "coding": [{
        "system": "http://terminology.hl7.org/CodeSystem/provenance-participant-type",
        "code": "assembler" }] },
      "who": { "reference": "Device/interface-engine-01" } }
  ],
  "entity": [{
    "role": "source",
    "what": { "identifier": {
      "system": "urn:example:hl7v2:message-control-id", "value": "MSG00012345" } }
  }]
}
```

Three details matter. The target is version-specific, so a later correction gets its own
Provenance. The `entity` points to the source message by its control ID (MSH-10), which the raw
layer also stores. The agents separate who is responsible for the content from which system
assembled the resource.

### Carrying provenance into the lakehouse

Most analytic tables cannot hold a Provenance resource per row. Carry a small fixed set of columns
through every layer:

| Column | Example | Purpose |
| --- | --- | --- |
| `source_system` | `lab_ref_hl7` | Which feed |
| `source_record_id` | `MSG00012345` or `Observation/hba1c-778/_history/1` | The fact's identity at source |
| `raw_object` and `raw_offset` | Object path and line or byte offset in the raw layer | Byte-level trace back |
| `ingest_batch_id`, `ingested_at` | Run identifier and load time | Ties the row to a pipeline run and its lineage event |
| `transform_version` | Git commit of the mapping code | Reproduces the transformation |

OMOP already has provenance fields; populate them. `*_source_value` keeps the original code,
`*_source_concept_id` keeps its concept, and each `*_type_concept_id` records whether the row came
from an EHR, a claim or another kind of source. See the [OMOP CDM](../02-interoperability/04-omop-cdm.md).

## Dataset-level lineage: how it is captured

```mermaid
flowchart TB
  Job["Pipeline or workflow run"] -->|"emits run event"| Store["Lineage store"]
  Eng["Query inside a governed engine"] -.->|"captured automatically"| Store
  Raw["Immutable raw layer"] -->|"anchors"| Store
```

1. **Automatic capture inside a platform.** The engine records lineage from the queries it runs,
   with no work by the pipeline author. It sees only what runs inside that platform.
2. **Emitted events.** Each job reports "this run read A and B and wrote C" to a store. This needs
   instrumentation, but it spans engines.
3. **The raw layer as anchor.** Every lineage path should end at an unmodified copy of what the
   source sent (the bronze layer in [Building a health lakehouse](./08-building-health-lakehouse.md)).

### Choosing a backend (as of December 2026)

| Backend | Capture | Column level | Limits to plan for |
| --- | --- | --- | --- |
| Databricks Unity Catalog | Automatic for workloads governed by the catalog; external assets can be registered | Yes | No column lineage when a table is referenced by path or through a user-defined function. Lineage system tables keep a rolling 395 days by default |
| Snowflake lineage | Automatic; `GET_LINEAGE` function for programmatic access | Yes | Enterprise edition or higher. Object and column lineage are retained for one year |
| Google Cloud Knowledge Catalog (formerly Dataplex) | Automatic for supported BigQuery jobs; accepts OpenLineage events from other systems | Yes for BigQuery queries; not for load jobs, routines or custom OpenLineage events sent to the Data Lineage API | All lineage is retained for only 30 days. Spark workloads need the OpenLineage Spark integration |
| OpenLineage with Marquez | Emitted events from integrations such as Airflow and Spark; Marquez is the reference implementation of a store | Yes, through the column-lineage facet | You operate the store and instrument every tool |

The retention limits matter. A study may be questioned years after it ran, and neither a one-year
window nor Google's 30 days will answer. **Export lineage to your own storage on a schedule** and
keep it under the same retention policy as the study records. On Google Cloud the export must run
more often than every 30 days.

**W3C PROV** is the general model (entity, activity, agent) beneath FHIR Provenance.
**OpenLineage** is the operational event format: a run event carries a job, a run, and input and
output datasets, each extensible with facets.

### Worked example: an OpenLineage event with column lineage

```json
{
  "eventType": "COMPLETE",
  "eventTime": "2026-11-03T09:02:11Z",
  "producer": "https://example.org/pipelines/omop-etl/4f2c9e1",
  "schemaURL": "https://openlineage.io/spec/2-0-2/OpenLineage.json#/$defs/RunEvent",
  "run": { "runId": "0193a1c2-7b1e-7c3a-9a55-2f6d8e4b1c07" },
  "job": { "namespace": "omop-etl", "name": "silver_lab_to_measurement" },
  "inputs": [{ "namespace": "lakehouse", "name": "silver.lab_result" }],
  "outputs": [{
    "namespace": "lakehouse", "name": "gold.measurement",
    "facets": { "columnLineage": {
      "_producer": "https://example.org/pipelines/omop-etl/4f2c9e1",
      "_schemaURL": "https://openlineage.io/spec/facets/1-2-0/ColumnLineageDatasetFacet.json",
      "fields": {
        "measurement_concept_id": { "inputFields": [{
          "namespace": "lakehouse", "name": "silver.lab_result", "field": "loinc_code",
          "transformations": [{ "type": "DIRECT", "subtype": "TRANSFORMATION",
            "description": "LOINC to standard concept via vocabulary join", "masking": false }]
        }] }
      }
    } }
  }]
}
```

The `producer` URL names the code version, so the event answers "which mapping produced this
column?" as well as "from what?". Check the `schemaURL` values against the specification version
your client library emits.

## Immutable raw data versus the right to erasure

An immutable raw layer is the provenance anchor. Under [GDPR](../03-compliance/03-gdpr-residency.md),
Article 17 gives a person the right to have personal data erased when a listed ground applies.
The two collide unless you design for both.

**First decide whether erasure applies.** Article 17(3) excludes processing that is necessary,
among other things, for compliance with a legal obligation, for public-health purposes, for
scientific research under Article 89(1) where erasure would make the research impossible or
seriously impair it, and for legal claims. That is a legal determination per dataset and purpose.
It is not a blanket exemption for anything called research, and US rules such as HIPAA create no
general erasure right at all.

**When it applies, "immutable" must mean append-only with controlled deletion.**

- **Know where the person is.** Keep a subject index from person key to raw objects and tables.
  Without it, erasure is a full scan.
- **Delete at the raw layer first, then propagate.** Databricks' guidance for Delta Lake follows
  this order: delete in bronze, then in silver and gold.
- **A logical delete is not a physical delete.** In Delta Lake a deleted row stays in older data
  files until they are removed. Table history is kept 30 days by default and deleted files 7 days.
  With deletion vectors you must run `REORG TABLE ... APPLY (PURGE)` and then `VACUUM`. In Apache
  Iceberg, data files remain until the snapshots that reference them are expired.
- **Raw files outside table formats** (HL7v2 batches, NDJSON exports) must be rewritten or removed.
  Per-subject encryption keys that can be destroyed, often called crypto-shredding, avoid the
  rewrite, at the cost of key management for every subject.
- **Record the erasure itself** (what, when, under which request) without keeping the erased
  data. This record is a provenance event.

**Trade-off.** Long time-travel retention helps reproducibility and hurts erasure deadlines. Pin
study datasets as explicit, governed snapshots with their own legal basis, and keep default table
history short.

## Where this fails in practice

| Failure | Consequence | Prevention |
| --- | --- | --- |
| Lineage captured only inside the warehouse | The genomics pipeline or the interface engine is a blind spot | Emit events at each platform boundary |
| Raw layer overwritten by a "cleanup" job | No way to prove what the source sent | Write-once storage for raw data; deletion only through the erasure process |
| Tables read by storage path | Column lineage is missing | Reference tables by catalog name |
| Lineage aged out of the platform | Cannot answer an audit of an old study | Scheduled export, retained by policy |
| Provenance columns dropped in a refactor | Gold rows cannot be traced | Make them part of the [data contract](./03-governance-contracts.md) |
| Vocabulary version not recorded | The same code maps differently on re-run | Store the vocabulary release with each run |

A well-known case of irreproducible analysis is described in
[failure-mode case studies](../10-sa-craft/05-failure-mode-case-studies.md).

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise.

1. Take one synthetic HL7v2 ORU message or FHIR Observation. Write the Provenance resource for it,
   and list the seven provenance columns you would store with the row.
2. Run [Marquez](https://marquezproject.ai/) locally from its quickstart and post the OpenLineage
   event above to its lineage endpoint with `curl`. Find `gold.measurement` in the UI.
3. Post a second event for a job that reads `gold.measurement` and writes a cohort table. Confirm
   that the graph shows both hops.
4. Write the erasure runbook for one person in a three-layer Delta or Iceberg design: the order of
   deletes, the maintenance commands, and how you verify that the bytes are gone.

## Design guidance

1. **Name the question first**: trust in one value (provenance) or impact of a change (lineage).
2. **Carry the seven provenance columns through every layer** and populate OMOP's source and type fields.
3. **Use automatic lineage where the platform provides it**, and emit OpenLineage events at the
   boundaries it cannot see.
4. **Export lineage** before the platform's retention window removes it.
5. **Keep the raw layer append-only**, with one controlled deletion path and a subject index.
6. **Decide the erasure position per dataset** with counsel, and document the Article 17(3) basis
   where you rely on one.
7. **Record code and vocabulary versions** with every run.

## Check yourself

1. Someone asks where a specific value in the OMOP `measurement` table came from. Is that
   provenance or lineage, and which columns answer it?
2. What is the difference between FHIR Provenance and AuditEvent, and which R4 elements are required in each?
3. In the Provenance example, why is the target version-specific and what does `entity` point to?
4. Name two situations in which Unity Catalog does not capture column-level lineage, and state the
   default retention of its lineage system tables.
5. Why is a `DELETE` on a Delta table with deletion vectors not enough for erasure?
6. Which Article 17(3) grounds might allow a research dataset to be kept, and why is that not automatic?

## Further reading

- [FHIR R4 Provenance](https://hl7.org/fhir/R4/provenance.html) · [FHIR R4 AuditEvent](https://hl7.org/fhir/R4/auditevent.html) · [US Core 6.1.0 Provenance](https://hl7.org/fhir/us/core/STU6.1/StructureDefinition-us-core-provenance.html)
- [W3C PROV overview](https://www.w3.org/TR/prov-overview/)
- [OpenLineage](https://openlineage.io/) · [column-lineage facet](https://openlineage.io/docs/spec/facets/dataset-facets/column_lineage_facet) · [Marquez](https://marquezproject.ai/)
- [Unity Catalog data lineage](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage) · [Snowflake data lineage](https://docs.snowflake.com/en/user-guide/ui-snowsight-lineage) · [Knowledge Catalog data lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage)
- [Databricks: prepare data for GDPR compliance](https://docs.databricks.com/aws/en/security/privacy/gdpr-delta) · [Apache Iceberg maintenance](https://iceberg.apache.org/docs/latest/maintenance/)
- [GDPR, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj), Article 17
