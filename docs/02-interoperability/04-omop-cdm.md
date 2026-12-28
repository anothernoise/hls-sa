# OMOP Common Data Model

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Describe the OMOP CDM schema, its core tables and its vocabulary tables.
- Explain why standardizing to OMOP enables cross-institution analytics and real-world evidence.
- Explain how a concept's **domain**, not the source table or resource type, decides where a record lands.
- Outline an ETL from source data (EHR extracts, claims or FHIR) to the CDM and the checks that make it trustworthy.

## What OMOP is and why it exists

The **OMOP (Observational Medical Outcomes Partnership) Common Data Model** is an open community standard for representing observational health data (EHR records, claims, registries) in one schema with standardized vocabularies. The **OHDSI** (Observational Health Data Sciences and Informatics) community maintains it.

**Version, as of December 2026.** OHDSI names **CDM v5.5** as the current version; it was released on 25 August 2026. It is additive over v5.4: seven optional fields on existing tables, three new tables that hold vocabulary metadata, and nothing removed or renamed, so a v5.4 ETL still produces a valid CDM. OHDSI tracks tool support in two levels: the main tools (Data Quality Dashboard, Achilles, ATLAS and others) work with v5.5 tables that existed in v5.4, while support for the new fields was still being tested when this was written. Check the [support table](https://ohdsi.github.io/CommonDataModel/) before you depend on a v5.5 field.

The problem OMOP solves: every health system stores data differently, so a study written for one institution's data cannot run on another's without rewriting the queries. OMOP defines one schema and one set of standard concepts, so an analysis written once runs unchanged on any conformant dataset, in one hospital or across a federated network.

```mermaid
flowchart LR
  S1["Hospital A<br/>(EHR extract)"] -->|"ETL"| OMOP1["OMOP CDM"]
  S2["Hospital B<br/>(another EHR)"] -->|"ETL"| OMOP2["OMOP CDM"]
  S3["Claims data"] -->|"ETL"| OMOP3["OMOP CDM"]
  OMOP1 --> Study["One analysis package<br/>(runs unchanged on all three)"]
  OMOP2 --> Study
  OMOP3 --> Study
```

In a federated study the data never leaves each institution; only aggregate results are shared. That is the property that makes OMOP the usual foundation for multi-site **real-world evidence (RWE)**. It is a model for observational data: interventional trial data submitted to regulators follows the CDISC standards instead (see [clinical trial technology](./12-clinical-trial-tech.md)).

## The schema: core tables

OMOP is **person-centric**. Every clinical event row carries a `person_id`, a date and a standard concept.

| Table | Holds | Notes |
| --- | --- | --- |
| `person` | One row per patient | Demographics as concepts; a person with no birth year is dropped by convention |
| `observation_period` | Spans during which a person's events are reliably captured | Analyses are only valid inside these windows |
| `visit_occurrence`, `visit_detail` | Encounters and their parts | Inpatient, outpatient, emergency; an ICU stay within an admission |
| `condition_occurrence` | Diagnoses, signs and symptoms | Standard concepts mostly from SNOMED CT |
| `drug_exposure` | Medications and vaccines | Standard concepts from RxNorm and its extension |
| `procedure_occurrence` | Procedures | SNOMED CT, CPT4, HCPCS and others |
| `measurement` | Labs, vitals, quantitative results | LOINC, with value and unit concepts |
| `observation` | Clinical facts that fit no other domain | Social history, family history, some survey answers |
| `device_exposure`, `specimen`, `note`, `death` | Devices, specimens, free text, death | |
| `drug_era`, `condition_era` | Derived continuous spans | Built from the event tables |
| `payer_plan_period`, `cost` | Coverage spans; charges and payments tied to events | Filled mainly from claims |
| `episode`, `episode_event` | Higher-level episodes, such as a disease phase or treatment regimen, linked to their events | Added in v5.4; used heavily in [oncology](./10-oncology-data.md) |

### The vocabulary tables (the core of OMOP)

OMOP's value comes from its **standardized vocabularies**, downloaded from [Athena](https://athena.ohdsi.org/) and loaded into `concept`, `concept_relationship`, `concept_ancestor`, `vocabulary` and `domain`.

- Every code in every supported vocabulary is a **concept** with its own integer `concept_id`. The `concept_id` is an OMOP key, not the source code; the source code is in `concept_code`.
- For each clinical meaning one concept is designated **Standard**. Atrial fibrillation exists as ICD-9-CM `427.31`, Read `G573000`, a MeSH code and SNOMED `49436004`; only the SNOMED concept is Standard. The others are source concepts linked to it by a **"Maps to"** relationship.
- Where no equivalent exists, the mapping goes "up-hill" to a broader concept and detail is lost: ICD-10-CM `W61.51` (bitten by goose) maps to SNOMED "Peck by bird".
- `concept_ancestor` stores the full hierarchy, including each concept as its own descendant, so "any kind of atrial arrhythmia" is one join.

```mermaid
flowchart LR
  Source["Source concept<br/>ICD-9-CM 427.31"] -->|"Maps to"| Standard["Standard concept<br/>SNOMED 49436004<br/>(atrial fibrillation)"]
  Standard -->|"concept_ancestor"| Roll["Roll-up queries<br/>(all atrial arrhythmias)"]
```

Event rows keep both sides: the standard concept in `*_concept_id`, the mapped-from concept in `*_source_concept_id` and the verbatim code in `*_source_value`. See [clinical terminologies](./03-terminologies.md) for the underlying code systems.

### Domain routing: the rule that surprises people

Each standard concept has exactly one **domain** (Condition, Drug, Procedure, Measurement, Observation, Device and so on), and the domain decides the target table. The source table does not.

| Source record | Mapped standard concept's domain | Lands in |
| --- | --- | --- |
| Diagnosis code for a disease | Condition | `condition_occurrence` |
| A drug billed with a procedure code (a "procedure drug") | Drug | `drug_exposure` |
| An ICD code that describes a procedure or a history-of fact | Procedure or Observation | `procedure_occurrence` or `observation` |
| A CPT4 or HCPCS line that is really a device or a lab test | Device or Measurement | `device_exposure` or `measurement` |

An ETL that copies "all rows of the diagnosis table" into `condition_occurrence` is wrong by design. Join to `concept`, read `domain_id`, and route each row.

### Worked example: a cohort query

Everyone with atrial fibrillation or any more specific form of it, first diagnosed while under observation:

```sql
WITH af AS (
  SELECT ca.descendant_concept_id AS concept_id
  FROM concept c
  JOIN concept_ancestor ca ON ca.ancestor_concept_id = c.concept_id
  WHERE c.vocabulary_id   = 'SNOMED'
    AND c.concept_code    = '49436004'   -- atrial fibrillation
    AND c.standard_concept = 'S'
)
SELECT co.person_id,
       MIN(co.condition_start_date) AS index_date
FROM condition_occurrence co
JOIN af ON af.concept_id = co.condition_concept_id
JOIN observation_period op
  ON op.person_id = co.person_id
 AND co.condition_start_date BETWEEN op.observation_period_start_date
                                 AND op.observation_period_end_date
GROUP BY co.person_id;
```

The same SQL runs on any OMOP instance because table names, column names and concept identifiers are the same everywhere. A real study would add a minimum prior-observation requirement before the index date; ATLAS generates that logic for you.

## ETL: converting source data to OMOP

The ETL is the central engineering effort, and most of the effort is mapping, not code.

```mermaid
flowchart LR
  Raw["Source data<br/>(EHR, claims, FHIR)"] --> Stage["Staging<br/>(cleaned, conformed)"]
  Stage --> Map["Code mapping<br/>(source to standard concepts)"]
  Map --> Route["Domain routing"]
  Route --> CDM["OMOP CDM tables"]
  CDM --> QA["Data quality<br/>(Achilles, DQD)"]
```

1. **Profile and design.** White Rabbit scans the source and reports tables, fields and value frequencies; Rabbit-in-a-Hat turns that into a documented source-to-CDM design.
2. **Map the codes.** Standard codes map through `concept_relationship`. Local codes (in-house lab codes, free-text units) need a curated mapping; Usagi suggests candidates by text similarity for a human to confirm. Records with no mapping get `concept_id` 0 and keep their source value.
3. **Follow the conventions.** [THEMIS](https://ohdsi.github.io/Themis/) and the per-table conventions settle recurring questions so that sites make the same choices.
4. **Build observation periods.** In claims, use enrolment spans. In EHR data the concept rarely exists, and the convention is to infer it from the earliest and latest events.
5. **Check quality.** [Achilles](https://github.com/OHDSI/Achilles) characterizes the database. The [Data Quality Dashboard](https://github.com/OHDSI/DataQualityDashboard) runs more than 3,500 checks and is required before a database joins an OHDSI network study.
6. **Record versions.** `cdm_source` holds the CDM version and the vocabulary version the instance was built with.

### FHIR as a source

OMOP ETLs have traditionally read EHR relational extracts and claims files. [FHIR](./01-fhir.md) is a growing source because [Bulk Data](./01-fhir.md) export is a regulated, vendor-neutral way out of an EHR. The two models do different jobs. FHIR is for exchange (a resource per record, most elements optional); OMOP is for analysis (person-centric, standard concepts). The mapping is a transformation, not a rename.

The usual starting points by resource type are below, but the final table is still decided by the domain of the mapped concept:

| FHIR resource | Usual OMOP target | Watch for |
| --- | --- | --- |
| `Patient` | `person` | Race and ethnicity live in extensions |
| `Encounter` | `visit_occurrence`, `visit_detail` | Nested encounters via `partOf` |
| `Condition` | `condition_occurrence` | Some codes route to `observation` or `procedure_occurrence` |
| `MedicationRequest`, `MedicationAdministration`, `Immunization` | `drug_exposure` | An order is not an administration; record the type concept |
| `Observation` | `measurement` or `observation` | Decided by the LOINC concept's domain, not by `category` |
| `Procedure` | `procedure_occurrence` | Drug and device concepts route elsewhere |

HL7's Vulcan accelerator publishes a **FHIR to OMOP implementation guide** (version 2.0.0, STU 1, December 2026) with mapping guidance, sample StructureMaps and a FHIR representation of the OMOP tables. Start there for the mapping decisions, but note that the guide is built on FHIR **R5**, while a Bulk Data export from a certified US EHR is R4: do not expect its StructureMaps and models to run on R4 data unchanged, and check and adapt each source element. A practical pipeline flattens FHIR first with [SQL-on-FHIR](./07-sql-on-fhir.md) ViewDefinitions and then maps tidy tables into the CDM.

## Trade-offs

| Choose | When | Cost |
| --- | --- | --- |
| OMOP | Multi-site observational research, reuse of OHDSI tools, federated studies | Mapping effort; lossy for detail that has no standard concept; not designed for operational reporting |
| Query FHIR directly (flattened) | Operational analytics close to the source, one organization | No shared vocabulary layer; every query handles code variation itself |
| A custom warehouse model | Finance, operations, enterprise reporting | Nothing is portable to other institutions |

Many platforms keep all three: FHIR-shaped silver tables, an OMOP gold layer for research and marts for operations. See [OMOP on the cloud](../05-data-platforms/01-omop-on-cloud.md) for the platform build.

## Failure modes

- **Unmapped codes hidden by a healthy code count.** A handful of unmapped local lab codes can account for a large share of the rows. Report mapping coverage by record count, per domain.
- **Wrong observation periods.** Too wide, and people look event-free when they were simply elsewhere; too narrow, and outcomes vanish. Document the rule you used.
- **Vocabulary drift.** A new vocabulary release can deprecate concepts and change mappings. Pin the release, re-run the mapping on upgrade, and compare counts before and after.
- **Source-table routing.** Described above; it silently misplaces procedure drugs and history-of codes.
- **Duplicate people.** Merging sources without identity resolution duplicates persons and distorts every count and rate; see [identity matching](./13-patient-provider-identity.md).
- **De-identification side effects.** Date shifting applied per table instead of per person breaks temporal logic.

## The OHDSI analytics ecosystem

- **ATLAS**: web application for concept sets, cohort definitions and characterization.
- **HADES**: R packages for population-level estimation and patient-level prediction.
- **Achilles, Data Quality Dashboard, ARES**: characterization, quality checks and their display.

These tools work on any OMOP CDM, which is the point: build the ETL once and inherit the toolset. [OHDSI end-to-end](../05-data-platforms/06-ohdsi-study-package.md) shows how they chain into a defensible study.

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a scaffold (build-out planned). For a larger worked system, [`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws) joins genomic variants to OMOP tables. The exercise below needs neither.

1. Install OHDSI's [Eunomia](https://github.com/OHDSI/Eunomia) R package, which provides small sample OMOP datasets, or load any OMOP sample into a local database.
2. Run the cohort query above, substituting a condition that exists in the sample. Count persons with and without the `observation_period` join and explain the difference.
3. Pick three rows from `procedure_occurrence` and three from `drug_exposure`. For each, look up the standard concept's `domain_id` and the source vocabulary. Did any arrive from a "wrong" source table?
4. Compute mapping coverage: the share of `condition_occurrence` rows with `condition_concept_id = 0`.

## Design guidance

- Treat OMOP as the research gold layer, not as the operational store or the system of record.
- Route by concept domain; never by source table or FHIR resource type alone.
- Keep `*_source_value` and `*_source_concept_id` populated so a mapping can be audited and redone.
- Publish mapping coverage and Data Quality Dashboard results with every release of the CDM.
- Pin the CDM and vocabulary versions; record both in `cdm_source`. Target v5.4-compatible fields until the tools you rely on support v5.5 features.
- Budget for vocabulary and mapping maintenance as an ongoing cost, not a one-time project.

## Check yourself

1. Why can an analysis written for one OMOP dataset run unchanged on another institution's data?
2. What is the difference between a `concept_id` and a `concept_code`, and between a source concept and a standard concept?
3. A chemotherapy drug is billed with a HCPCS procedure code. Which CDM table does the record belong in, and what decides that?
4. What does `concept_ancestor` make easy that a list of ICD-10 codes does not?
5. Why must events fall inside an `observation_period` before you make an epidemiological claim?
6. What changed between CDM v5.4 and v5.5, and does a v5.4 ETL need rewriting?

## Further reading

- [OMOP CDM documentation](https://ohdsi.github.io/CommonDataModel/) · [CDM v5.5 specification](https://ohdsi.github.io/CommonDataModel/cdm55.html) · [changes from v5.4](https://ohdsi.github.io/CommonDataModel/cdm55Changes.html)
- [The Book of OHDSI](https://ohdsi.github.io/TheBookOfOhdsi/) (chapters 4 to 6: CDM, vocabularies, ETL)
- [Athena: OMOP vocabularies](https://athena.ohdsi.org/) · [THEMIS conventions](https://ohdsi.github.io/Themis/)
- [HL7 Vulcan FHIR to OMOP implementation guide](https://hl7.org/fhir/uv/omop/)
- [HADES](https://ohdsi.github.io/Hades/) · [ATLAS](https://github.com/OHDSI/Atlas) · [White Rabbit and Rabbit-in-a-Hat](https://github.com/OHDSI/WhiteRabbit) · [Usagi](https://github.com/OHDSI/Usagi)
- [Building knowledge graphs & ontologies for HLS](../05-data-platforms/09-knowledge-graphs-ontologies.md): when `concept_ancestor` is enough and when a graph is warranted
