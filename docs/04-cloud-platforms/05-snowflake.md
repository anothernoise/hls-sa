# Snowflake for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain Snowflake's HLS value proposition: governed SQL analytics, data sharing and in-platform AI.
- Configure the controls that actually protect PHI in Snowflake: masking policies, aggregation policies, the cross-region inference setting and redaction.
- Say what Cortex Guard is and is not, and why it is not a PHI control.
- Decide when Snowflake is the right platform, and where Databricks or a hyperscaler service offers the same capability.

## Snowflake's HLS positioning

Like Databricks, Snowflake runs on AWS, Azure and Google Cloud and is chosen for the data layer, not for managed clinical endpoints: it has no FHIR server, no DICOM store and no HL7v2 interface. Its case in HLS rests on three things: governance controls that are part of the SQL engine, sharing data with another organisation without copying it, and AI functions (Cortex) that are called from SQL next to the data. It fits teams that are SQL-first and want a warehouse with little to operate.

One claim needs precision from the start. "The data never leaves Snowflake" is true of **storage**: with Cortex, your tables stay in your account's region. It is not automatically true of **processing**. Cortex cross-region inference can send prompts and responses to another region, and for accounts in organisations created after 9 March 2026 the default setting is any region (older commercial accounts inherit a same-cloud geography value such as `AWS_US`, which still allows processing in another region of that geography). The claim holds for inference only when you set the account parameter that restricts it (shown below).

> Snowflake requires a signed BAA before any PHI is stored, and positions Business Critical edition (or higher) for PHI workloads. See [HIPAA](../03-compliance/00-hipaa.md).

## The key capabilities

| Capability | Role | Status and conditions (as of December 2026) |
| --- | --- | --- |
| **Snowflake core** | Cloud data platform with separate storage and compute and auto-suspending warehouses. The engine for OMOP, claims and RWD analytics. | Generally available. Business Critical edition for PHI. |
| **Horizon Catalog** | Governance: role-based access, masking policies (including tag-based), row access and aggregation policies, sensitive data classification, lineage. | Generally available. Tag-based masking, classification, lineage and aggregation policies need Enterprise edition or higher. |
| **Secure Data Sharing** | A consumer account queries the provider's tables in place; no data is copied. | Generally available. A direct share works only within one region; other regions and clouds need a listing or replication, which does copy data. |
| **Data Clean Rooms** | Multi-party analysis through approved query templates, with policies that prevent row-level exposure. | Generally available in listed regions. Not available in government and Virtual Private Snowflake deployments. Data providers need Enterprise edition. |
| **Cortex AI functions** | LLM functions called from SQL: `AI_COMPLETE`, `AI_CLASSIFY`, `AI_REDACT` and others. | Generally available; model and function availability varies by region, which is what cross-region inference exists to work around. |
| **Cortex Guard** | A safety filter on `AI_COMPLETE` responses for harmful content (violence, hate, sexual content, self-harm). | Generally available since July 2024. **Not a PII or PHI filter.** |
| **Snowpark and Snowflake ML** | Python, Java and Scala code and ML workflows running inside Snowflake against governed data. | Generally available. |
| **Apache Iceberg tables** | Snowflake-queried tables in open Iceberg format on storage you manage. | Generally available; the main portability lever. |

## Cortex Guard is not a PHI control

Earlier editions of this chapter said Cortex Guard filters PII and PHI from model output. It does not. Snowflake's documentation describes Cortex Guard as a filter for potentially unsafe and harmful responses, enabled with the `guardrails` option:

```sql
SELECT AI_COMPLETE(
  model            => 'mistral-large3',
  prompt           => 'Summarise this visit note: ...',
  model_parameters => {'guardrails': TRUE}
);
```

It classifies responses for harmful-content categories. A response that contains a patient's name, date of birth and diagnosis is not "harmful" in that sense and passes straight through. Use Cortex Guard for what it is (a content-safety filter, billed on the tokens it processes) and build PHI protection from the following controls:

1. **Access control and masking on the inputs.** A model can only leak what the calling role can read. Masking policies apply to the query that feeds the prompt.
2. **Redaction where free text must be shared.** `AI_REDACT` replaces detected PII with placeholders such as `[NAME]`; a `detect` mode returns the spans instead.
3. **Region control on inference.** Set cross-region inference deliberately.
4. **Review of outputs.** No automated filter removes the need to evaluate generated text before it reaches a clinician or leaves the organisation. See [AI risk and mitigation](../06-ai-ml/08-ai-risk-mitigation.md).

`AI_REDACT` has limits that matter for clinical text. Snowflake states that it may not find all PII and that output should always be reviewed; it works best on well-formed English; it supports US PII and some UK and Canadian categories; and input plus output is capped at 4,096 tokens with output limited to 1,024 tokens, so anything longer than a short note must be split into chunks and redacted piece by piece. Its documented categories are general PII (name, email, phone number, date of birth, age, address, national ID, passport, tax identifier, payment card data, driver's licence, IP address). That list does not cover all eighteen HIPAA Safe Harbor identifier types (medical record numbers and health-plan numbers are not listed), so `AI_REDACT` output is not, by itself, de-identified data under HIPAA. See [De-identification and consent](../03-compliance/04-deidentification-consent.md).

## Worked example: a PHI-safe configuration

**1. Keep inference in region.** Check the current value, then restrict it:

```sql
SHOW PARAMETERS LIKE 'CORTEX_ENABLED_CROSS_REGION' IN ACCOUNT;

-- Process Cortex requests only in the account's home region
ALTER ACCOUNT SET CORTEX_ENABLED_CROSS_REGION = 'DISABLED';
```

The options run from `ANY_REGION` (broadest model choice) through cloud- and geography-scoped values such as `AWS_US` or `AZURE_EU`, to `DISABLED`. The trade-off is direct: `DISABLED` gives the strictest residency posture and limits you to the models deployed in your region. Snowflake states that during cross-region inference no customer data is stored in the processing region and that traffic between different cloud providers crosses the public internet under mutual TLS. Whether that is acceptable is a decision for your privacy officer and your residency rules (see [GDPR and data residency](../03-compliance/03-gdpr-residency.md)), not a default to inherit.

Before you set `DISABLED`, check that the functions you need run natively in the home region. As of December 2026 `AI_REDACT` is [listed as native](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql-regional-availability) only in a few US and European regions on AWS and Azure, and in no Asia-Pacific region. Elsewhere, step 3 fails with cross-region inference disabled.

**2. Mask identifiers by role.**

```sql
CREATE OR REPLACE MASKING POLICY phi_string_mask AS (val STRING) RETURNS STRING ->
  CASE
    WHEN CURRENT_ROLE() IN ('PHI_READER') THEN val
    ELSE '***MASKED***'
  END;

ALTER TABLE clinical.patient_identity
  MODIFY COLUMN mrn SET MASKING POLICY phi_string_mask;
```

With tag-based masking you attach the policy to a tag once (`ALTER TAG phi SET MASKING POLICY phi_string_mask;`) and every column carrying the tag is masked, which scales better than column-by-column assignment across an OMOP schema.

**3. Redact free text before it is used downstream.**

```sql
-- Still PHI: keep the output in the PHI schema until de-identification is validated
CREATE OR REPLACE TABLE clinical.note_redacted AS
SELECT note_id, AI_REDACT(note_text) AS note_text_redacted
FROM clinical.note
WHERE LENGTH(note_text) < 3000;   -- rough guard for the 1,024-token output cap

-- Notes not redacted are listed, never silently dropped
CREATE OR REPLACE TABLE clinical.note_redaction_exceptions AS
SELECT note_id, LENGTH(note_text) AS characters
FROM clinical.note
WHERE note_text IS NULL OR LENGTH(note_text) >= 3000;

-- Reconcile: redacted + exceptions must equal source_notes
SELECT (SELECT COUNT(*) FROM clinical.note)                      AS source_notes,
       (SELECT COUNT(*) FROM clinical.note_redacted)             AS redacted,
       (SELECT COUNT(*) FROM clinical.note_redaction_exceptions) AS exceptions;
```

Deal with the exceptions before a study uses the redacted table: silently dropping long notes biases the sample towards patients with short ones. Split long notes with [`SPLIT_TEXT_RECURSIVE_CHARACTER`](https://docs.snowflake.com/en/sql-reference/functions/split_text_recursive_character-snowflake-cortex), redact each chunk and reassemble them in order, or record the exclusion in the study protocol.

**4. Share aggregates, not rows.** For a partner share, put an aggregation policy on the shared table so every query must aggregate at least a minimum number of rows per group; Snowflake combines groups that fall below the minimum. This is the same idea as small-cell suppression in public health reporting.

What this configuration does not give you: proof that the data is de-identified, protection against a role that legitimately holds `PHI_READER` pasting results elsewhere, or control over what a model does with unmasked text it is given. Those need process controls and audit.

## Reference architecture: governed RWD and collaboration on Snowflake

```mermaid
flowchart TB
  EHR["FHIR bulk export (NDJSON)"] --> Stage["Staging tables (VARIANT)"]
  Claims["Claims files"] --> Stage
  Stage --> OMOP["OMOP CDM tables"]
  OMOP --> BI["BI and SQL analytics"]
  OMOP --> Cortex["Cortex AI functions<br/>(cross-region setting restricted)"]
  OMOP -->|"share, same region"| Partner["Partner account"]
  OMOP --> CleanRoom["Data Clean Room<br/>(template queries only)"]
  Horizon["Horizon: masking, aggregation policies, lineage"] -.-> OMOP
```

The pattern: land FHIR NDJSON and claims in staging, transform to OMOP (see [OMOP on cloud](../05-data-platforms/01-omop-on-cloud.md)), attach masking and aggregation policies, run Cortex functions with the region setting decided, and collaborate through shares and clean rooms. Snowflake does not ingest HL7v2 or expose FHIR APIs; a managed FHIR service or an interface engine sits upstream (see [EHR integration](../08-integration/00-ehr-integration.md)).

## Sharing and clean rooms: what "zero-copy" covers

- **Same region.** A direct share gives the consumer live, read-only access with no copy. Revoking the share ends access.
- **Other regions or clouds.** Sharing uses listings with auto-fulfilment or account replication. Data is replicated to the consumer's region. That is a copy, with residency and cost consequences, and it should appear on your data-flow diagram.
- **Consumers without Snowflake.** The provider creates a reader account for them; it belongs to the provider's account and can consume data only from that provider.
- **Clean rooms.** Collaborators run only approved templates over each other's data, with policies on the results. They suit overlap analysis and joint cohort counts. They do not turn identifiable data into de-identified data, and the legal basis for the collaboration (BAA, data use agreement, consent) is still required. See [Real-world data and evidence](../05-data-platforms/02-rwd-rwe.md).

Clean rooms are not unique to Snowflake. Databricks Clean Rooms and AWS Clean Rooms address the same need; pick the one where the collaborating parties' data already lives.

## Governance, privacy and compliance

- **Masking and row access policies** serve one table to several trust levels.
- **Differential privacy and synthetic data.** Snowflake documents both; synthetic data generation (Enterprise edition or higher) produces a statistically similar table. Neither is a regulatory determination on its own.
- **HITRUST.** Snowflake participates in the HITRUST Shared Responsibility and Inheritance Program; you inherit controls only where you apply the customer-side controls in its shared responsibility matrix. See [HITRUST](../03-compliance/01-hitrust.md).
- **GxP.** As with every cloud platform, validation of a GxP system is the regulated company's responsibility. See [GxP and 21 CFR Part 11](../03-compliance/02-gxp-part11.md).

## Snowflake and Databricks for HLS

Both run on all three clouds and both handle OMOP and RWD. A rough guide (see also the [capability map](./00-overview-capability-map.md)):

| Lean Snowflake when… | Lean Databricks when… |
| --- | --- |
| The team is SQL-first and wants little to operate | The work is heavy data engineering, Spark and notebooks |
| Governance should be SQL policies on tables | You want an open lakehouse with Unity Catalog |
| Partners you share with are already on Snowflake | Partners are on Databricks, or large-scale ML and genomics are central |

Sharing and clean rooms exist on both and should not decide the choice by themselves. Many enterprises run both; if you do, agree on one open table format (Iceberg or Delta) as the interchange so the same data is not maintained twice.

## Failure modes and trade-offs

- **Treating a content-safety filter as a privacy control.** The Cortex Guard error above is the common one. Read what a guardrail classifies before you rely on it.
- **Inheriting the inference default.** New organisations default to any-region inference. Set the parameter explicitly and record the decision.
- **Edition surprises.** Several governance features need Enterprise edition and PHI needs Business Critical. Price the edition you need, not the entry edition.
- **Warehouse sprawl.** Auto-suspend controls idle cost, but per-team warehouses with long auto-suspend times and unbounded Cortex function calls on large tables are the usual sources of bill shock. Put resource monitors on warehouses and estimate token usage before running an AI function over a full notes table.
- **Cross-region sharing presented as zero-copy.** It is replication.
- **Proprietary storage by default.** Standard Snowflake tables are readable only through Snowflake. Use Iceberg tables for data that must stay portable. See [Portability and lock-in](./08-portability-lock-in.md).

## When Snowflake is the right call

- Multi-party collaboration where the parties are already on Snowflake.
- SQL-first analytics teams who want minimal operational overhead.
- A multi-cloud data strategy.
- Governance requirements that map well to policy objects on tables (masking, row access, aggregation).

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a scaffold (README and architecture note); its build-out is planned, so it is not a working lab yet. Use this self-contained exercise, which runs in a Snowflake trial account with synthetic data only.

1. Create a table `patient_identity(person_id, mrn, family_name, birth_date)` and insert ten made-up rows.
2. Create the masking policy from the worked example, apply it to `mrn` and `family_name`, and query the table as two roles. Confirm one sees clear text and the other does not.
3. Run `SHOW PARAMETERS LIKE 'CORTEX_ENABLED_CROSS_REGION' IN ACCOUNT;` and record the value in effect. State what you would set it to for a PHI workload and what you would lose.
4. Write three synthetic clinical sentences containing a name, a date of birth and a medical record number. Run `AI_REDACT` on them and record which of the three identifiers was replaced.
5. Write two sentences explaining to a compliance officer why Cortex Guard would not have helped in step 4.

Success criterion: you have observed the masking behaviour for both roles and can state, from your own test, which identifier types `AI_REDACT` did and did not catch.

## Design guidance

- Decide and set `CORTEX_ENABLED_CROSS_REGION` before any PHI reaches a Cortex function; document the value in the design.
- Protect PHI with access control and masking on inputs first; add redaction for free text; treat Cortex Guard as content safety only.
- Use tag-based masking and classification so that new PHI columns are covered by default.
- Draw cross-region and cross-cloud shares as data copies on the architecture diagram.
- Keep data that must outlive the platform choice in Iceberg tables.

## Check yourself

1. What kinds of content does Cortex Guard filter, and why does that make it unsuitable as a PHI control?
2. Which account parameter controls where Cortex inference is processed, what is the default for organisations created after 9 March 2026, and which value keeps processing in the home region?
3. Name two documented limitations of `AI_REDACT` that matter for clinical notes.
4. Two organisations in different cloud regions want to "zero-copy share" a claims table. What actually happens to the data?
5. You must serve one table to analysts (masked) and authorised clinicians (clear text). Which feature does this, and how does tag-based masking make it scale?
6. Clean rooms are offered by which other two platforms mentioned in this chapter?

## Further reading

- [Cortex cross-region inference](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cross-region-inference)
- [Cortex Guard general availability note (July 2024)](https://docs.snowflake.com/en/release-notes/2024/other/2024-07-24-cortex-llm-updates) and [AI_COMPLETE](https://docs.snowflake.com/en/sql-reference/functions/ai_complete-single-string)
- [AI_REDACT](https://docs.snowflake.com/en/sql-reference/functions/ai_redact)
- [Using dynamic data masking](https://docs.snowflake.com/en/user-guide/security-column-ddm-use) and [tag-based masking policies](https://docs.snowflake.com/en/user-guide/tag-based-masking-policies)
- [Aggregation policies](https://docs.snowflake.com/en/user-guide/aggregation-policies)
- [Introduction to Secure Data Sharing](https://docs.snowflake.com/en/user-guide/data-sharing-intro)
- [Overview of Snowflake Data Clean Rooms](https://docs.snowflake.com/en/user-guide/cleanrooms/overview)
- [Snowflake editions](https://docs.snowflake.com/en/user-guide/intro-editions) and [HITRUST CSF](https://docs.snowflake.com/en/user-guide/cert-hitrust)
- [Apache Iceberg tables](https://docs.snowflake.com/en/user-guide/tables-iceberg)
- [Databricks Clean Rooms](https://docs.databricks.com/aws/en/clean-rooms/) and [AWS Clean Rooms](https://docs.aws.amazon.com/clean-rooms/latest/userguide/what-is.html)
