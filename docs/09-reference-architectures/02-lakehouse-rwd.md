# RWD lakehouse

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Set measurable requirements for a real-world-data platform that must support regulatory-grade studies.
- Lay out the containers from raw sources to released study results, and name the platform for each.
- Make a study reproducible by pinning data, vocabulary and code, and explain why table time travel is not enough.
- Estimate the storage and query bill and identify what moves it.

## Context and requirements

An organization runs real-world-evidence (RWE) studies over EHR, claims and lab data from several sources, each with its own schema and vocabulary. Access to identified data is restricted, and a result may be challenged by a regulator or journal years later.

The targets are starting values to adjust with the customer.

| ID | Requirement | Starting target |
| --- | --- | --- |
| NFR-1 | One analytic model across sources | OMOP CDM |
| NFR-2 | Column and row control over PHI, with access audit | Enforced on every query path |
| NFR-3 | Reproducibility | Any released result re-runs to the same numbers for the retention period in the protocol |
| NFR-4 | Incremental loading | EHR daily, claims monthly; no routine full reload |
| NFR-5 | Collaboration | Partners receive aggregates, not rows |
| NFR-6 | Data quality | Data Quality Dashboard run on every CDM release; failures block it |
| NFR-7 | Recovery | Rebuild the current CDM within 72 hours; study snapshots never lost |

## Architecture

```mermaid
flowchart TB
  Src["Sources<br/>FHIR export, claims files, labs"] --> Br["Bronze<br/>[raw, immutable]"]
  Br --> Si["Silver<br/>[conformed, identity resolved]"]
  Voc["Vocabulary releases<br/>[versioned]"] --> ETL["OMOP ETL<br/>[versioned code]"]
  Si --> ETL
  ETL --> Gold["Gold<br/>[OMOP CDM + key map]"]
  Gold --> DQ["Quality gate<br/>[Achilles, DQD]"]
  DQ --> Snap["Study schemas<br/>[pinned copies]"]
  Snap --> Run["Study runner<br/>[ATLAS cohorts, HADES]"]
  Run --> Out["Output review<br/>[small-cell suppression]"]
  Out --> Partner["Partners and sponsors"]
  Gov["Catalog: grants, masks, lineage, audit"] -.-> Br
  Gov -.-> Gold
  Gov -.-> Snap
```

Concepts are covered elsewhere: [medallion lakehouse](../05-data-platforms/00-lakehouse-vs-warehouse.md), [OMOP on cloud](../05-data-platforms/01-omop-on-cloud.md), [building a health lakehouse](../05-data-platforms/08-building-health-lakehouse.md), [tokenized linkage and RWE guidance](../05-data-platforms/02-rwd-rwe.md) and [governance](../05-data-platforms/03-governance-contracts.md).

### Platform choices

| Role | Databricks | Snowflake | AWS native |
| --- | --- | --- | --- |
| Storage and tables | Delta or Iceberg | Native or Iceberg tables | S3 or S3 Tables with Iceberg |
| Governance | Unity Catalog | Horizon: masking and row access policies | Lake Formation |
| Engine for HADES | Spark dialect (supported, not CI-tested) | Snowflake dialect (supported, not CI-tested) | Redshift (supported and tested) |
| Collaboration | Sharing and Clean Rooms | Secure shares and Data Clean Rooms | AWS Clean Rooms |

The dialect status comes from the [HADES supported platforms list](https://ohdsi.github.io/Hades/supportedPlatforms.html) as of December 2026. Athena is not on it: use it for ad hoc SQL, not for running OHDSI packages. Platform detail is in [Databricks](../04-cloud-platforms/04-databricks.md), [Snowflake](../04-cloud-platforms/05-snowflake.md) and [AWS](../04-cloud-platforms/01-aws.md).

### Critical path: a study run

```mermaid
sequenceDiagram
  participant A as Analyst
  participant R as Study runner
  participant G as Gold CDM
  participant S as Study schema
  participant V as Reviewer
  A->>R: Submit protocol and manifest
  R->>G: Check quality gate for this release
  G-->>R: Passed
  R->>S: Copy CDM and vocabulary tables of this release
  R->>S: Generate cohorts and run analyses
  R->>R: Apply minimum cell count
  R->>V: Aggregates and diagnostics
  alt diagnostics acceptable
    V-->>A: Release results
  else small cells or failed diagnostics
    V-->>A: Return with reasons
  end
```

The protocol is fixed before outcomes are examined. The diagnostics (covariate balance, negative controls, cohort counts) decide whether an estimate is shown at all.

## Worked example: pinning a study

The manifest is the record that lets someone re-run the study later. It lives in version control beside the analysis code.

```yaml
study_id: hf001
protocol_commit: 9f3c2ab
cdm:
  version: "5.4"                 # cdm_source.cdm_version
  vocabulary_version: "v5.0 <release date>"
  snapshot_label: study-hf001    # also the table tag where the engine has one
  study_schema: study_hf001      # read-only copy, vocabulary tables included
code:
  etl_commit: 41be07d
  r_lockfile: renv.lock          # exact HADES package versions
output:
  min_cell_count: 11
linkage:
  token_type: "<vendor token id>"
```

Materialise the study schema by copying each table the study reads. This form works on Databricks, Snowflake and Redshift:

```sql
CREATE TABLE study_hf001.condition_occurrence AS
SELECT * FROM omop.condition_occurrence;

-- The vocabulary is part of the study: copy it too
CREATE TABLE study_hf001.concept AS SELECT * FROM omop.concept;
CREATE TABLE study_hf001.concept_ancestor AS SELECT * FROM omop.concept_ancestor;
```

Repeat for every clinical and vocabulary table in scope, plus `source_to_concept_map`; a version string alone does not let a study re-run. (Pointing the manifest at an immutable, retained copy of that exact vocabulary release also works.) Run the copy as a principal that sees the rows the protocol needs, and apply masks and filters to the copy.

Apache Iceberg in open-source Spark can also [tag each table](https://iceberg.apache.org/docs/latest/branching/) (`ALTER TABLE ... CREATE TAG`) and copy from the tag with `VERSION AS OF`. Do not plan on that elsewhere: Databricks states that [branching and tagging are not supported](https://docs.databricks.com/aws/en/iceberg/), and Snowflake [does not support creating Iceberg tags from external engines](https://docs.snowflake.com/en/user-guide/tables-iceberg).

Two traps. Copies and tags are per table, so **pause the CDM load while taking them** or the tables will not be consistent with each other. And table history is not an archive: Databricks [advises against using it as one](https://docs.databricks.com/aws/en/delta/history). Deleted files are kept 7 days by default, and recent runtimes block time travel beyond that setting.

At output, suppress small cells. The CMS rule for its data is that [no cell of 1 to 10 may be shown](https://resdac.org/articles/cms-cell-size-suppression-policy); some OHDSI packages default to 5, so set the value from your data use agreement:

```sql
SELECT cohort_name, age_band,
       CASE WHEN COUNT(DISTINCT person_id) BETWEEN 1 AND 10 THEN NULL
            ELSE COUNT(DISTINCT person_id) END AS persons
FROM study_hf001.cohort_demographics
GROUP BY cohort_name, age_band;
```

Masking one cell is not enough when a total lets the reader subtract it back; suppress a second cell or merge bands.

## Decision records

**ADR-1: OMOP CDM as the gold model.**
*Context:* cross-source studies and shared methods. *Decision:* OMOP, with source values kept beside standard concepts. *Alternatives:* source-specific marts; Sentinel or PCORnet models when a network requires them. *Consequences:* mapping cost up front and an unmapped-code backlog; access to OHDSI tooling.

**ADR-2: lakehouse rather than warehouse only.**
*Context:* raw files, images and ML alongside SQL. *Decision:* open table format over object storage. *Alternatives:* load everything into a warehouse. *Consequences:* one durable copy and replay from raw; you own compaction, layout and more governance surface. A SQL-only team with structured sources should choose the warehouse.

**ADR-3: materialised study schemas.**
*Context:* NFR-3 over years. *Decision:* copy the CDM and vocabulary tables of one release into a read-only schema per study. *Alternatives:* tags alone (cheaper, but the package's SQL must be rewritten to read a version); time travel (expires). *Consequences:* storage grows with every study; any engine can re-run it.

**ADR-4: move analysis to data for partners.**
*Context:* NFR-5. *Decision:* partners' code runs here, or ours runs there, and only reviewed aggregates leave. *Alternatives:* pooled de-identified extract. *Consequences:* slower iteration; lower disclosure risk. A clean room controls which code runs; it does not supply the legal basis.

## Security and compliance

| Concern | Control | Reference |
| --- | --- | --- |
| HIPAA minimum necessary | Role-scoped views, masks, row filters; no direct storage access for people | [HIPAA](../03-compliance/00-hipaa.md), [governance](../05-data-platforms/03-governance-contracts.md) |
| De-identification | Tokenized linkage is not Safe Harbor; plan Expert Determination for linked sets | [De-identification](../03-compliance/04-deidentification-consent.md) |
| Research permission | Consent, waiver or data use agreement recorded per dataset | [Consent architecture](../03-compliance/09-consent-management-architecture.md) |
| EU data | Lawful basis, residency, European Health Data Space timeline | [GDPR](../03-compliance/03-gdpr-residency.md) |
| Regulatory submission | Traceability, validated transformations, electronic records controls | [Part 11](../03-compliance/02-gxp-part11.md), [lineage](../05-data-platforms/07-data-lineage-provenance.md) |

## Failure modes, recovery and operations

| Failure | Symptom | Response |
| --- | --- | --- |
| Surrogate keys regenerated | Saved cohorts point at the wrong people | Persist the source-to-OMOP key map; back it up |
| Vocabulary refreshed in place | Old counts cannot be reproduced | Load releases side by side; diff the mappings you use |
| Snapshot expired by maintenance | Re-run fails | Exclude study schemas from retention jobs; test restores |
| Claims lag read as a fall in events | Recent months look safer | Publish a completeness date per source; censor at it |
| Masked column copied unmasked | PHI in a derived table | Propagate tags through lineage and fail the pipeline |

**Recovery.** Most of gold can be rebuilt from bronze, code and vocabulary releases. Four things cannot: the key map, the local `source_to_concept_map`, the token crosswalk and the study schemas. Replicate those to a second Region or account and restore them in a drill.

**Operate** with load freshness per source, unmapped-code rate, quality-check trend, query cost per team and access reviews for identified zones.

## Cost model

Volumes are **assumptions**; prices are AWS list prices for US East (N. Virginia) from the [S3](https://aws.amazon.com/s3/pricing/) and [Athena](https://aws.amazon.com/athena/pricing/) price lists, December 2026. Assume 10 TB bronze, 4 TB silver, 2 TB gold (1 TB = 1,000 GB) and 8 retained study copies of 2 TB.

| Line | Calculation | USD per month |
| --- | --- | --- |
| Working storage, S3 Standard | 16,000 GB × $0.023 | 368 |
| Study copies, S3 Standard | 16,000 GB × $0.023 | 368 |
| Study copies, Glacier Instant Retrieval instead | 16,000 GB × $0.004 (plus retrieval fees and minimum duration) | 64 |
| Ad hoc SQL, well clustered | 16,800 queries × 5 GB = 84 TB × $5 | 420 |
| Ad hoc SQL, poorly laid out | 16,800 queries × 50 GB = 840 TB × $5 | 4,200 |

The query count assumes 40 analysts running 20 queries on each of 21 days. Layout and query discipline swing the bill by ten times; storage is minor. ETL and study compute is not priced here: estimate it as job hours × (instance rate + platform unit rate) from one measured load, using the vendor's current price page. Then add vocabulary and data licences, which often exceed infrastructure. See [TCO](../01-foundations/03-tradeoffs-tco.md).

## Lab

[`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) is a scaffold (build-out planned), not a working lab. Use this exercise; the [OMOP on cloud](../05-data-platforms/01-omop-on-cloud.md) exercise gives you a loaded local CDM first.

1. Write a manifest like the one above for a study on your Synthea CDM, with real version strings from `cdm_source`.
2. Copy `person`, `condition_occurrence`, `concept` and `concept_ancestor` into a study schema, change the live tables, and show that the study counts do not move.
3. Run the suppression query with 5 and with 11 and record which cells disappear. Construct one case where a total reveals a suppressed cell.
4. List what you would lose if the gold schema were dropped now, and how you would rebuild each item.

## Design guidance

- **Decide the retention period for study snapshots before the first study**; it drives layout and cost.
- **Treat the key map and token crosswalk as primary data**, not as ETL by-products.
- **Test the OHDSI packages you need on your engine early.** "Supported" without continuous-integration testing means you are the test.
- **Trade-off:** materialised snapshots cost storage and can preserve data that a patient or source later asks you to remove. Write down how withdrawal interacts with reproducibility.
- **Choose the collaboration mechanism where partners already keep data**, not by feature list.

## Check yourself

1. Why is table time travel not a reproducibility mechanism?
2. Why must the CDM load pause while the study snapshot is taken?
3. Which four artifacts cannot be rebuilt from raw data and code?
4. Why does suppressing one small cell sometimes fail to protect it?
5. In the cost model, what changes the bill more: storage tier or query layout?
6. What does a clean room control, and what does it not supply?

## Further reading

- [The Book of OHDSI](https://ohdsi.github.io/TheBookOfOhdsi/)
- [OMOP CDM specification](https://ohdsi.github.io/CommonDataModel/)
- [HADES supported database platforms](https://ohdsi.github.io/Hades/supportedPlatforms.html)
- [Apache Iceberg: branching and tagging](https://iceberg.apache.org/docs/latest/branching/)
- [CMS cell size suppression policy (ResDAC)](https://resdac.org/articles/cms-cell-size-suppression-policy)
- [FDA real-world evidence programme](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence)
