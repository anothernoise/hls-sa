# Governance & data contracts

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Design fine-grained access to PHI (grants, masks, row filters, tags) and name the paths that bypass it.
- Separate what the HIPAA Security Rule requires for audit logging from what is organizational policy.
- Write a data contract in the Open Data Contract Standard and enforce it in continuous integration.
- Map each governance control to the requirement it supports, with the correct citation.

## Why governance is an architecture concern

On a health data platform, governance decides whether the platform can be deployed at all. Who can
see which PHI columns, how that access is recorded, and how data quality is guaranteed determine
whether the design survives a [HIPAA](../03-compliance/00-hipaa.md) risk analysis, a
[HITRUST](../03-compliance/01-hitrust.md) assessment or a [GxP](../03-compliance/02-gxp-part11.md)
audit, and whether a [real-world evidence](./02-rwd-rwe.md) study built on it can be defended.
Controls added after the tables exist tend to be per-table exceptions. Controls designed in are
policies that new tables inherit.

## The governance stack

```mermaid
flowchart TB
  subgraph Gov["Governance layer"]
    Class["Classification and tags"]
    AC["Access control<br/>(grants, masks, row filters)"]
    Audit["Access audit logs"]
    Lin["Lineage"]
    DQ["Data quality and contracts"]
  end
  Bronze["Bronze (raw)"] --> Silver["Silver (conformed)"] --> Gold["Gold (OMOP, marts)"]
  Gov -.-> Silver
```

The layer applies to every zone; the diagram shows one arrow to keep it readable.

- **Classification** tags columns as direct identifier, quasi-identifier or clinical content.
  Automated classifiers propose tags; a data steward confirms them.
- **Access control** is deny by default. Grants give access to objects. Column masks and row
  filters serve one table to several trust levels without copying it.
- **Audit logs** record who read or changed which data, and when.
- **Lineage** traces a gold column back to its sources. See
  [Data lineage and provenance](./07-data-lineage-provenance.md).
- **Data quality and contracts** make the expectations on each dataset explicit and testable.

### Where each control lives

| Control | Databricks Unity Catalog | Snowflake Horizon | BigQuery | AWS Lake Formation |
| --- | --- | --- | --- | --- |
| Column protection | Column masks | Masking policies | Policy tags, data masking | Column-level permissions |
| Row protection | Row filters | Row access policies | Row-level access policies | Data filters (row and cell level) |
| Policy by tag | ABAC policies on governed tags | Tag-based masking | Policy-tag taxonomies | LF-tags |

Feature names and editions change. The worked SQL for a column mask and a row filter is in
[Databricks](../04-cloud-platforms/04-databricks.md) and
[Snowflake](../04-cloud-platforms/05-snowflake.md). The platforms around Lake Formation and BigQuery
are described in [AWS](../04-cloud-platforms/01-aws.md) and [Google Cloud](../04-cloud-platforms/02-gcp.md).

**Prefer tag-driven policy over per-table policy.** With one mask per column, every new table is
unprotected until someone remembers it. With a policy bound to a `phi` tag, a new column is
protected as soon as it is classified, and the audit question becomes "is every column
classified?", which a query can answer.

### Worked example: an access matrix

Write the matrix before you write any grant. This one covers a provider organization's lakehouse.

| Role | Bronze (raw feeds) | Silver (identified) | Gold OMOP (identified) | Gold OMOP (de-identified view) | Audit logs |
| --- | --- | --- | --- | --- | --- |
| Pipeline identity (one per pipeline, scoped to its inputs and outputs) | Read, write | Read, write | Read, write | Write | None |
| Data engineer | Read in a break-glass session | Masked identifiers | Masked identifiers | Read | None |
| Clinical analyst (operations) | None | Masked identifiers, rows filtered by care site | Masked identifiers, rows filtered by care site | Read | None |
| Authorized clinician | None | Clear text, rows filtered by care site | Clear text, rows filtered by care site | Read | None |
| Researcher | None | None | None | Read, for an approved study | None |
| Privacy or security officer | Metadata only | Metadata only | Metadata only | Metadata only | Read |

Three decisions in this matrix deserve a sentence each. Engineers do not get standing access to
raw PHI. Researchers work only on the de-identified view, built by the methods in
[De-identification and consent](../03-compliance/04-deidentification-consent.md). The officer who
reviews access does not need the data itself.

### Who decides: the operating model

Policies need people who own them. Name these for each dataset:

- **Roles.** A *data owner*, accountable for the dataset, who approves access and sets its classification and retention. A *data steward*, who confirms tags and defines quality rules. The platform team implements the decisions as code; the privacy or security officer reviews them.
- **Access requests.** The request states the role, data and purpose. The owner approves it (research also needs its IRB approval, waiver or data use agreement), and the grant is made through group membership, with an expiry date.
- **Recertification.** Owners re-confirm grants on a fixed cycle, for example quarterly, including service identities, and remove what is unused. The cycle is your policy; keep the evidence.
- **Retention and disposal.** Give each dataset a retention period, legal-hold rule and disposal method that also reaches derived tables, extracts and backups, and record each disposal. §164.310(d)(2)(i) requires disposal procedures for ePHI and the media that hold it.

### Consent, purpose of use and sensitive categories

The matrix says who may see which rows and columns. It does not say for what purpose, or which
records carry extra legal limits. Add two controls:

- **Tag sensitive categories at ingestion**, such as substance use disorder records from a 42 CFR
  Part 2 program, genetic results and behavioral-health notes, on rows as well as columns, and let
  row filters read the tag. Part 2 does not require segmentation of records received under a single
  treatment, payment and operations consent, but its bar on using them in proceedings against the
  patient still applies, so you need to know which rows came from Part 2 (see
  [behavioral health data](../03-compliance/07-behavioral-health-data.md)).
- **Make purpose of use and consent inputs to the policy.** A research view should include only
  rows whose consent or waiver covers that study, read from a consent table that is kept current
  (see [consent management](../03-compliance/09-consent-management-architecture.md)).

### How fine-grained controls are bypassed

A mask is only as strong as the weakest path to the same bytes.

| Bypass | Why it happens | Control |
| --- | --- | --- |
| Direct read of the storage path | A role has object-store permissions as well as catalog grants | Deny storage access to people; only the catalog's identity reads files |
| An external engine reads the table | The second engine does not evaluate the first catalog's masks | Publish a governed view or share, or confirm that the engine enforces the policy |
| Extracts and notebooks | Clear-text results are saved to a personal workspace or laptop | Restrict export; keep work inside a governed workspace; log downloads |
| An unmasked derived table | A job copies a masked column into a new table as its privileged identity | Propagate tags through lineage; fail the pipeline when an untagged column derives from a tagged one |
| A broad service identity | One pipeline credential can read everything | One identity per pipeline, scoped to its inputs and outputs |

## Audit logging: what the rule says and what is policy

The Security Rule is shorter here than most design documents assume.

- **§164.312(b), audit controls**, requires mechanisms that record and examine activity in systems
  that contain or use electronic PHI. It names no retention period, no log format and no
  immutability requirement.
- **§164.308(a)(1)(ii)(D), information system activity review**, requires procedures to regularly
  review records such as audit logs and access reports. A log nobody reviews does not meet it.
- **§164.316(b)(2)(i)** requires keeping the documentation that the Security Rule calls for
  (policies, procedures, and records of required actions and assessments) for six years.
- Encryption at rest (§164.312(a)(2)(iv)) and in transit (§164.312(e)(2)(ii)) are *addressable*
  specifications, and the rule names no algorithm. Addressable means you assess and document, not
  that you may skip it. A Security Rule proposed in January 2025 would remove the
  required/addressable distinction; it was not final as of December 2026 (see the status table in
  the [HIPAA chapter](../03-compliance/00-hipaa.md)).

Keeping access logs for six years on write-once storage is therefore an **organizational policy**.
It is a sensible one, borrowed from the documentation rule and from the six-year look-back of the
accounting-of-disclosures right (§164.528), but it is your decision to make and record. State law,
a customer contract or a certification may set a different number. The
[HIPAA chapter](../03-compliance/00-hipaa.md) covers this in full.

A workable design: capture catalog-level access events (principal, object, columns, action, time,
purpose or ticket where known); ship them to a separate account or project that platform
administrators cannot alter; set retention by written policy; and run scheduled reviews, such as
access outside a user's care site, bulk exports, and break-glass use without a ticket.

Regulated GxP records are stricter. 21 CFR 11.10(e) requires secure, computer-generated,
time-stamped audit trails of actions that create, modify or delete electronic records. Changes
must not obscure earlier entries, and the trail is retained at least as long as the records it covers.

## Data contracts

A **data contract** is a versioned document, owned by the data producer, that states a dataset's
schema, semantics, quality rules and service levels. On a health platform the typical failure it
prevents is silent: an upstream feed changes, the pipeline still succeeds, and an OMOP table that
feeds a study is quietly wrong.

**Which format.** Use the **Open Data Contract Standard (ODCS)**, maintained by the Bitol project
under the LF AI & Data Foundation. As of December 2026 the current version is v3.2.0. The older
Data Contract Specification (datacontract.com) was deprecated when ODCS v3.1.0 was released. Its
maintainers recommend migrating and say their tooling supports the old format only until the end
of 2026. The open-source Data Contract CLI now works natively on ODCS.

### Worked example: a contract for an OMOP table

```yaml
apiVersion: v3.2.0
kind: DataContract
id: 0f6a1c52-7d3e-4b8a-9c41-2e5d7a9b3c10
name: omop_condition_occurrence
version: 2.1.0
status: active
domain: clinical
description:
  purpose: Standardized diagnoses for cohort building and RWE studies.
  limitations: Identified data. Research use goes through the de-identified view.
schema:
  - name: condition_occurrence
    physicalType: table
    properties:
      - name: person_id
        logicalType: integer
        required: true
        quality:
          - metric: nullValues
            mustBe: 0
      - name: condition_concept_id
        logicalType: integer
        required: true
        quality:
          - type: sql
            description: Unmapped diagnoses (concept 0) stay under 5 percent of the latest load.
            query: |
              SELECT 100.0 * SUM(CASE WHEN {property} = 0 THEN 1 ELSE 0 END) / COUNT(*)
              FROM {object}
              WHERE ingest_batch_id = (SELECT MAX(ingest_batch_id) FROM {object})
            mustBeLessThan: 5
          - type: sql
            description: Unmapped diagnoses stay under 5 percent of the whole table.
            query: |
              SELECT 100.0 * SUM(CASE WHEN {property} = 0 THEN 1 ELSE 0 END) / COUNT(*)
              FROM {object}
            mustBeLessThan: 5
      - name: condition_start_date
        logicalType: date
        required: true
        classification: restricted
      - name: ingest_batch_id
        logicalType: integer
        required: true
        description: Load identifier, higher for each later load.
team:
  name: clinical-data-engineering
  members:
    - username: omop.owner@example.org
      role: owner
slaProperties:
  - property: frequency
    value: 1
    unit: d
  - property: retention
    value: 10
    unit: y
```

The 5 percent ceiling and the ten-year retention are example values. Set yours from the baseline
you measure and from your retention policy. `ingest_batch_id` is not an OMOP column; it is the
provenance column from [Data lineage and provenance](./07-data-lineage-provenance.md), which the
ETL adds.

Run `lint` and `breaking` in the pipeline's CI, and `test` on each new load in a staging schema,
before it is promoted:

```bash
datacontract lint omop_condition_occurrence.odcs.yaml       # is the contract valid?
datacontract breaking v2.0.0.odcs.yaml v2.1.0.odcs.yaml     # does the change break consumers?
datacontract test omop_condition_occurrence.odcs.yaml       # does the data meet the contract?
```

**Failure walk-through.** A hospital's EHR upgrade starts sending a new local diagnosis code
system. Types are unchanged, so the load succeeds. Half of the new rows find no source-to-concept
mapping and land with `condition_concept_id = 0`. Without a contract, the first person to notice
is an epidemiologist whose cohort shrank. With the contract, `datacontract test` fails on the
latest-load rule on the day of the upgrade, the load is not promoted, and the pipeline's alert goes
to the owner named in the contract's `team` block. The fix is a vocabulary mapping; see
[terminologies](../02-interoperability/03-terminologies.md).

The whole-table rule alone would have passed. With illustrative figures, 10,000 new rows that are
half unmapped, added to 10 million rows at 2 percent, move the table rate only to about 2.05
percent. Keep that rule for slow drift, and test the latest load for sudden breaks.

A contract does not replace the OHDSI Data Quality Dashboard. The contract guards the interface
between producer and consumer on every run; the dashboard assesses the whole database (see
[OMOP on the cloud](./01-omop-on-cloud.md)). Event streams have the same need, met by a schema
registry: see [event streaming](../08-integration/09-event-streaming-modern-infra.md).

**Trade-offs.** A contract on every table is overhead that nobody maintains. Put contracts on the
interfaces that cross a team boundary: source feed to silver, and gold to its consumers.
Thresholds that are too tight block loads for harmless variation, and thresholds that are too loose
catch nothing, so start from a measured baseline and tighten.

## Mapping controls to requirements

| Control | Supports | Note |
| --- | --- | --- |
| Encryption at rest and in transit | HIPAA §164.312(a)(2)(iv) and (e)(2)(ii) | Addressable; no algorithm named in the rule |
| Role and attribute-based access, masking | HIPAA minimum necessary, §164.502(b); access control, §164.312(a)(1) | Minimum necessary does not apply to treatment disclosures |
| Access audit logs with scheduled review | HIPAA §164.312(b) and §164.308(a)(1)(ii)(D) | Retention period and immutability are organizational policy |
| Audit trail on regulated records | 21 CFR 11.10(e) | Retained as long as the records |
| Lineage and versioned transformations | GxP data integrity (ALCOA+); RWE provenance | See [GxP](../03-compliance/02-gxp-part11.md) |
| Region-pinned storage and processing | GDPR transfer rules; provincial rules in Canada | See [GDPR](../03-compliance/03-gdpr-residency.md) and [regional compliance](../03-compliance/05-regional-compliance.md) |

Write each control once as policy-as-code and infrastructure-as-code, and map it to every regime
it supports. An assessor samples evidence, and a control that exists as code plus logs is evidence.

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a
scaffold (build-out planned), not a working lab. Use this self-contained exercise with synthetic
data, for example [Synthea](https://github.com/synthetichealth/synthea) output loaded into a local
PostgreSQL database.

1. Create a `condition_occurrence` table with at least `person_id`, `condition_concept_id`,
   `condition_start_date` and `ingest_batch_id`, and load a few thousand synthetic rows as batch 1.
2. Install the Data Contract CLI and save the contract above. Add a `servers` block for your
   database, following the CLI documentation. Run `datacontract lint`, then `datacontract test`.
3. Break it on purpose: add 100 rows as batch 2 with `condition_concept_id` set to 0 in half of
   them, and re-run the test. Confirm that the latest-load rule fails while the whole-table rule
   passes, and record what the output tells the on-call engineer.
4. Copy the contract to a new version, remove `condition_start_date`, and run
   `datacontract breaking` on the two files.
5. Write the access matrix for your own platform, then list two bypass paths that apply to it.

## Design guidance

1. **Classify first.** Bind masks and row filters to tags, not to individual columns.
2. **Write the access matrix before the grants**, and give people no standing access to raw PHI.
3. **Close the bypasses**: storage paths, external engines, extracts and derived tables.
4. **Separate the audit log from the platform it audits**, write the retention period into policy,
   and schedule the reviews.
5. **Cite accurately.** Say "our policy, based on §164.316(b)(2)(i)" for six-year log retention.
6. **Use ODCS for contracts**, place them at team boundaries, and run them in CI and after each load.
7. **Give every contract a named owner** and a rule for versioning breaking changes.

## Check yourself

1. How do you serve one OMOP table to analysts (masked) and authorized clinicians (clear text)
   without copying it, and why is a tag-driven policy safer than a per-column mask?
2. Name three ways a reader could bypass a column mask, and the control for each.
3. What does §164.312(b) require, and what does it not say? Which citation actually contains "6 years"?
4. Which contract format should a new project use, and what happened to the Data Contract Specification?
5. In the failure walk-through, why did the load succeed, which rule caught the problem, and why
   did the whole-table rule miss it?
6. Where should contracts be placed, and what goes wrong if every table has one?

## Further reading

- [45 CFR 164.312 Technical safeguards](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.312) · [45 CFR 164.316 Documentation](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.316)
- [NIST SP 800-66 Rev. 2, Implementing the HIPAA Security Rule (February 2024)](https://csrc.nist.gov/pubs/sp/800/66/r2/final)
- [21 CFR 11.10 Controls for closed systems](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11/subpart-B/section-11.10)
- [Open Data Contract Standard](https://bitol-io.github.io/open-data-contract-standard/latest/) · [Data Contract Specification deprecation notice](https://github.com/datacontract/datacontract-specification) · [Data Contract CLI](https://github.com/datacontract/datacontract-cli)
- [Unity Catalog](https://www.databricks.com/product/unity-catalog) · [Snowflake Horizon](https://www.snowflake.com/en/product/features/horizon/) · [BigQuery column-level security](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro) · [Lake Formation data filtering](https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html)
