# OMOP on the cloud

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Implement the OMOP CDM as the gold layer of a cloud lakehouse or warehouse, on a stated CDM version.
- Write the source-to-standard mapping step and measure the unmapped rate.
- Design incremental loads, vocabulary refreshes and data-quality gates.
- Choose a platform with the OHDSI tool support of each SQL dialect in mind.

## From the specification to a running platform

The [OMOP CDM](../02-interoperability/04-omop-cdm.md) chapter defines what the model is. This
chapter is about building and operating it as the gold layer of a
[lakehouse](./00-lakehouse-vs-warehouse.md). The schema is given. The work is ETL, vocabulary
mapping and data quality.

```mermaid
flowchart LR
  Bronze["Bronze<br/>FHIR, claims, labs"] --> Stage["Silver<br/>conformed"]
  Vocab["OMOP vocabularies<br/>(Athena download)"] --> Map
  Stage --> Map["Source to standard<br/>concept mapping"]
  Map --> CDM["Gold: OMOP CDM tables"]
  CDM --> DQ["Data Quality Dashboard<br/>and Achilles"]
  DQ -->|"pass"| Analytics["ATLAS, HADES, SQL"]
  DQ -->|"fail"| Stage
```

## Which CDM version (as of December 2026)

| Version | Status | Use it when |
| --- | --- | --- |
| **v5.4** | Previous version; the one the OHDSI tools fully support | You need every tool to work today; still the safe default for a network study |
| **v5.5** | Current version, released 25 August 2026. Adds 7 optional fields and 3 vocabulary-metadata tables; removes and renames nothing | You need the new fields (for example `value_as_source_concept_id` on `measurement`) |

Because v5.5 is additive, a v5.5 database still answers v5.4 queries. The CDM site lists the Data
Quality Dashboard, Achilles, ATLAS and CohortDiagnostics as supporting v5.5 at the legacy level,
with support for the new fields in progress. Check the
[support table](https://ohdsi.github.io/CommonDataModel/) before you depend on a new field, and
record the version in `cdm_source.cdm_version`.

## The build, step by step

1. **Profile the sources.** WhiteRabbit scans source tables and Rabbit-in-a-Hat documents the
   table-to-table design. The output is the ETL specification, which you keep in version control.
2. **Load vocabularies.** Download from [Athena](https://athena.ohdsi.org/) and load `concept`,
   `concept_relationship`, `concept_ancestor` and the rest. Some vocabularies require a licence
   before Athena includes them in the download.
3. **Stage and conform (silver).** Parse sources, resolve patients to one `person`, and derive
   `observation_period`, the span in which a person's events can be expected to be recorded.
4. **Map source codes to standard concepts.** See the worked example below.
5. **Populate the CDM tables**, keeping the source value and source concept beside the standard concept.
6. **Run data quality.** [Achilles](https://github.com/OHDSI/Achilles) characterizes the database.
   The [Data Quality Dashboard](https://github.com/OHDSI/DataQualityDashboard) runs more than 3,500
   checks and must be run before a database joins an OHDSI network study. Treat failures as blocking.
7. **Exercise it with the tools.** Build a cohort in ATLAS and run a HADES package. A schema that
   loads but cannot run a cohort is not done.

## Worked example: the mapping step

Silver holds one row per diagnosis with the source code. The standard concept is found through the
vocabulary tables: look up the source concept, then follow its `Maps to` relationship.

```sql
INSERT INTO omop.condition_occurrence
  (condition_occurrence_id, person_id, condition_concept_id, condition_start_date,
   condition_type_concept_id, condition_source_value, condition_source_concept_id)
SELECT d.diagnosis_key,
       d.person_id,
       COALESCE(std.concept_id, 0)   AS condition_concept_id,       -- 0 means unmapped
       d.diagnosis_date,
       :ehr_type_concept_id          AS condition_type_concept_id,  -- record provenance
       d.icd10cm_code                AS condition_source_value,
       COALESCE(src.concept_id, 0)   AS condition_source_concept_id
FROM silver.diagnosis d
LEFT JOIN omop.concept src
       ON src.vocabulary_id = 'ICD10CM' AND src.concept_code = d.icd10cm_code
LEFT JOIN omop.concept_relationship cr
       ON cr.concept_id_1 = src.concept_id
      AND cr.relationship_id = 'Maps to' AND cr.invalid_reason IS NULL
LEFT JOIN omop.concept std
       ON std.concept_id = cr.concept_id_2 AND std.standard_concept = 'S'
WHERE COALESCE(std.domain_id, 'Condition') = 'Condition';   -- unmapped rows stay here
```

Points an experienced reviewer will check:

- **Unmapped rows are kept with concept 0**, never dropped. Dropping them hides the problem.
- **A source code can have more than one `Maps to` target.** The join then produces one row per
  target, so the surrogate key must be generated after the join, not copied from the source as in
  this simplified example.
- **Domain routing.** The standard concept's `domain_id` decides the destination table, so the
  `WHERE` clause keeps only the Condition domain. Diagnosis codes that map to the Measurement,
  Observation or Procedure domain need their own inserts from the same joins into `measurement`,
  `observation` or `procedure_occurrence`; those statements are not shown.
- **Local codes** that are not in the standard vocabularies go through `source_to_concept_map`,
  which you maintain. Usagi helps create those mappings.

Then measure, on every load:

```sql
SELECT condition_source_value, COUNT(*) AS n
FROM omop.condition_occurrence
WHERE condition_concept_id = 0
GROUP BY condition_source_value
ORDER BY n DESC
LIMIT 50;
```

Mapping effort follows frequency. A short list of high-volume local codes usually accounts for
most unmapped records, so fix the list from the top. Put the unmapped percentage in the table's
[data contract](./03-governance-contracts.md) so a regression fails the load.

## Operating it

**Incremental loads.** Full reloads stop being practical as history grows. Upsert from silver on a
stable source key, and keep a mapping from source keys to OMOP surrogate keys so ids do not change
between runs. Cohorts and study results refer to those ids. Derived tables (`observation_period`,
`drug_era`, `condition_era`) must be recomputed for every person whose events changed.

**Vocabulary refresh.** Athena releases change mappings. A refresh can move existing source codes
to different standard concepts, so it is a data migration, not a file update:

1. Load the new release next to the old one.
2. Diff the `Maps to` targets for the source codes you actually use.
3. Re-map affected rows and rebuild the derived tables.
4. Record the release in `cdm_source.vocabulary_version`.

Pin the vocabulary release for any study that must be reproduced, and keep a snapshot of the CDM
as it was when the study ran.

**PHI.** OMOP is not de-identified by construction. `person`, `location`, exact dates and source
values can identify people. Apply masks and row filters, and publish a separate de-identified
instance for research where required (see [Governance](./03-governance-contracts.md) and
[De-identification](../03-compliance/04-deidentification-consent.md)).

**Layout.** Cluster the large event tables by `person_id` and the concept column; see
[Building a health lakehouse](./08-building-health-lakehouse.md).

## Platform options

The OHDSI tools generate SQL per dialect, so the dialect's support status matters as much as the
platform's features.

| Platform | HADES dialect status (December 2026) | Notes |
| --- | --- | --- |
| **Databricks** | Spark dialect supported; not marked as tested in HADES continuous integration | Strong for large ETL and ML; see [Databricks](../04-cloud-platforms/04-databricks.md) |
| **Snowflake** | Supported; not marked as tested | SQL-centric teams; masking policies; see [Snowflake](../04-cloud-platforms/05-snowflake.md) |
| **BigQuery** | Supported; not marked as tested | Serverless; see [Google Cloud](../04-cloud-platforms/02-gcp.md) |
| **Amazon Redshift** | Supported and tested | See [AWS](../04-cloud-platforms/01-aws.md) |
| **PostgreSQL, SQL Server** | Supported and tested | Practical for smaller CDMs and for local development |
| **Azure Synapse Analytics (dedicated pools)** | Supported; not marked as tested | An Azure warehouse option; see [Azure](../04-cloud-platforms/03-azure.md) |
| **Microsoft Fabric** | Not on the HADES platform list | Do not assume the OHDSI packages run on it; keep the CDM on a listed platform, or prove your packages first |

"Supported but not tested in continuous integration" means you should run your own smoke test of
the packages you plan to use, and budget time for dialect issues. Re-check the
[platform list](https://ohdsi.github.io/Hades/supportedPlatforms.html).

## Failure modes

| Failure | Symptom | Prevention |
| --- | --- | --- |
| Unmapped codes dropped | Cohorts are silently too small | Keep concept 0 rows; monitor the unmapped rate |
| `observation_period` set to all time | Incidence rates are diluted by time with no data capture | Derive it from enrollment or encounter activity |
| Surrogate keys regenerated on each load | Saved cohorts point to the wrong people | Persist the key mapping |
| Vocabulary refreshed in place | Old studies cannot be reproduced | Version releases; snapshot per study |
| Everything forced into `observation` | Data is present but no standard analysis finds it | Route by the standard concept's domain |
| Data quality run once | Later source changes go unnoticed | Run the dashboard on every release of the CDM |

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a
scaffold (build-out planned), not a working lab. Use this self-contained exercise.

1. Generate CSV data with [Synthea](https://github.com/synthetichealth/synthea) and load it to
   OMOP in a local PostgreSQL database with OHDSI's
   [ETL-Synthea](https://github.com/OHDSI/ETL-Synthea) package, after downloading vocabularies from Athena.
2. Run the unmapped-codes query on `condition_occurrence`, `drug_exposure` and `measurement`.
3. Run the Data Quality Dashboard and list the five failed checks with the most affected rows.
4. Delete the `Maps to` rows for ten source concepts, reload, and observe what the unmapped query
   and the dashboard report.
5. Write the runbook for a vocabulary refresh on this database.

## Design guidance

1. **State the CDM version** and move to v5.5 fields only when the tools you rely on support them.
2. **Keep source values and source concepts**, and keep unmapped rows as concept 0.
3. **Make the unmapped rate a contract metric**, checked on every load.
4. **Persist surrogate keys** across incremental loads.
5. **Treat a vocabulary refresh as a migration** with a diff and a recorded version.
6. **Smoke-test the OHDSI packages on your dialect** before committing to a platform.
7. **Gate release on data quality**, and re-run it for every CDM release.

## Check yourself

1. Why are the vocabulary tables loaded before any clinical table?
2. In the mapping SQL, what happens to a diagnosis code with no standard mapping, and why is it kept?
3. What decides whether a mapped diagnosis row belongs in `condition_occurrence` or another table?
4. What changed between CDM v5.4 and v5.5, and why can a v5.4 study still run on v5.5?
5. Why is a vocabulary refresh a data migration, and where is the version recorded?
6. What does "supported but not tested" mean for a platform decision?

## Further reading

- [OMOP CDM documentation](https://ohdsi.github.io/CommonDataModel/) · [v5.4 specification](https://ohdsi.github.io/CommonDataModel/cdm54.html) · [changes in v5.5](https://ohdsi.github.io/CommonDataModel/cdm55Changes.html)
- [The Book of OHDSI: Extract, Transform, Load](https://ohdsi.github.io/TheBookOfOhdsi/ExtractTransformLoad.html)
- [WhiteRabbit and Rabbit-in-a-Hat](https://github.com/OHDSI/WhiteRabbit) · [Usagi](https://github.com/OHDSI/Usagi) · [ETL-Synthea](https://github.com/OHDSI/ETL-Synthea)
- [HADES supported platforms](https://ohdsi.github.io/Hades/supportedPlatforms.html)
- [OHDSI end-to-end](./06-ohdsi-study-package.md) · [Data lineage and provenance](./07-data-lineage-provenance.md)
