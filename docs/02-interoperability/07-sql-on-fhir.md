# SQL-on-FHIR

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why FHIR's nested JSON is hard to analyze and what SQL-on-FHIR solves.
- Read and write a ViewDefinition: columns, filters, constants, join keys and unnesting.
- State the specification's status accurately (published v2.0.0 versus the HL7 ballot) and what that means for the operations an engine exposes.
- Choose an engine and place SQL-on-FHIR in a lakehouse architecture, knowing where views fail.

## The problem: FHIR is built for exchange, not analytics

[FHIR](./01-fhir.md) resources are deeply nested JSON optimized for *exchange*. Asking "what is the mean HbA1c by clinic this quarter?" means traversing nested `Observation` structures, repeating elements, choice types and references. Without a standard, every analyst rewrites the same brittle flattening logic, and every team's `observation` table has slightly different columns. **SQL-on-FHIR** standardizes the flattening so FHIR data becomes ordinary tables that are defined once and shared.

## ViewDefinition: a portable, tabular view of one resource type

The specification's core artifact is the **ViewDefinition**: a declarative definition of a flat table over a *single* FHIR resource type. Columns, filters and unnesting are written in **FHIRPath**, so the same definition can run on any conformant engine (a "view runner") and yield the same table. Joining tables is left to SQL.

```mermaid
flowchart LR
  FHIR["FHIR resources<br/>(nested JSON)"] --> VD["ViewDefinition<br/>(FHIRPath columns and filters)"]
  VD --> Run["View runner<br/>(engine library or server operation)"]
  Run --> Tab["Flat tables<br/>(CSV, NDJSON, Parquet)"]
  Tab --> SQL["SQL, BI and ML tools"]
```

### Status of the specification (as of December 2026)

Check this before you promise a customer "standard operations":

| Version | Publisher | What it defines |
| --- | --- | --- |
| **v2.0.0** (9 October 2024) | SQL on FHIR Working Group, at sql-on-fhir.org | The ViewDefinition model, the required helper functions and a conformance test suite. **No operations.** This is the only published release. |
| **3.0.0-ballot** (STU 3 Ballot 1, package dated 14 August 2026) | HL7 International, FHIR Infrastructure | ViewDefinition plus `SQLQuery` and `SQLView` Library profiles for shareable SQL, and two operations: `$sql-run` (synchronous) and `$sql-export` (asynchronous). HL7 states that no official version has been published yet. |

HL7 adopted the community specification through balloting, moving the canonical URL to `http://hl7.org/fhir/uv/sql-on-fhir`. Earlier pre-release builds used other operation names (`$viewdefinition-run`, `$viewdefinition-export`, `$sqlquery-run`), and engines built against those drafts may still expose them. The ViewDefinition itself is the stable part; treat operation names as engine-specific until HL7 publishes, and read the engine's CapabilityStatement.

## Worked example: HbA1c results as a table

A ViewDefinition is itself a FHIR resource. This one flattens HbA1c results:

```json
{
  "resourceType": "ViewDefinition",
  "name": "hba1c_observation",
  "resource": "Observation",
  "status": "active",
  "constant": [
    { "name": "hba1c", "valueString": "4548-4" }
  ],
  "where": [
    { "path": "code.coding.exists(system = 'http://loinc.org' and code = %hba1c)" },
    { "path": "status = 'final' or status = 'amended' or status = 'corrected'" }
  ],
  "select": [
    {
      "column": [
        { "path": "getResourceKey()", "name": "id" },
        { "path": "subject.getReferenceKey(Patient)", "name": "patient_id" },
        { "path": "effective.ofType(dateTime)", "name": "effective", "type": "dateTime" },
        { "path": "value.ofType(Quantity).value", "name": "value", "type": "decimal" },
        { "path": "value.ofType(Quantity).unit", "name": "unit", "type": "string" }
      ]
    }
  ]
}
```

Given this input resource (trimmed):

```json
{
  "resourceType": "Observation", "id": "obs-17", "status": "final",
  "code": { "coding": [{ "system": "http://loinc.org", "code": "4548-4" }] },
  "subject": { "reference": "Patient/p-42" },
  "effectiveDateTime": "2026-03-04T09:15:00Z",
  "valueQuantity": { "value": 7.2, "unit": "%" }
}
```

a conformant runner returns one row:

| id | patient_id | effective | value | unit |
| --- | --- | --- | --- | --- |
| obs-17 | p-42 | 2026-03-04T09:15:00Z | 7.2 | % |

The key values are opaque: the specification lets a runner return any primitive that joins efficiently, so compare keys only with keys from the same runner.

The building blocks:

- **`resource`**: the single resource type the view projects.
- **`select` / `column`**: each column has a `path` (FHIRPath) and a `name`. Set `type` explicitly on shared views, because type inference is optional for runners.
- **`where`**: FHIRPath filters returning a boolean; a resource is included only if all pass.
- **`constant`**: reusable values referenced as `%name`.
- **`getResourceKey()`** and **`getReferenceKey(Type)`**: the two functions every runner must add to FHIRPath. The first returns the row's primary key; the second, called on a Reference, returns a value equal to the target's resource key. The argument is a *type specifier*, not a string: write `getReferenceKey(Patient)`, never `getReferenceKey('Patient')`. If the reference points at another type, the result is empty (null).
- **Choice types**: FHIRPath names a choice element without its type suffix. The JSON property is `effectiveDateTime`, but the path is `effective.ofType(dateTime)`; likewise `value.ofType(Quantity)`. A path of `effectiveDateTime` fails on a conformant runner.

With a second view, `patient_demographics` (`getResourceKey()` as `id`, plus `gender` and `birthDate`), the analysis is plain SQL:

```sql
SELECT p.gender,
       COUNT(*)     AS results,
       AVG(o.value) AS mean_hba1c
FROM hba1c_observation o
JOIN patient_demographics p ON p.id = o.patient_id
WHERE o.unit = '%'
  AND o.effective >= '2026-01-01'
GROUP BY p.gender;
```

### Unnesting: `forEach`, `forEachOrNull`, `unionAll`

FHIR elements are often collections. You control how they become rows:

- **`forEach`**: one row per element (inner-join semantics; no row when the collection is empty).
- **`forEachOrNull`**: the same, but one row of nulls when the collection is empty (left-join semantics), so the parent is never silently dropped.
- **`unionAll`**: concatenates the rows of several nested selects, which must produce the same column names and types.

```json
"select": [
  { "column": [{ "path": "getResourceKey()", "name": "obs_id" }] },
  { "forEach": "code.coding",
    "column": [
      { "path": "system", "name": "code_system", "type": "uri" },
      { "path": "code",   "name": "code", "type": "code" }
    ] }
]
```

A column must resolve to a single value unless it sets `"collection": true`; the specification requires runners to raise an error when a scalar column yields several values. That rule is why `code.coding.code` cannot be a plain column and needs `forEach`.

> **FHIRPath subset.** A view meant to be shared should stay inside the small subset every shareable-view runner must support: `where`, `exists`, `empty`, `extension`, `ofType`, `first`, the boolean operators `and` / `or` / `not`, basic arithmetic and comparison operators, indexers and literals. Anything beyond that (for example `join` or `lowBoundary`) is still marked experimental and may not run elsewhere.

## Engines

A ViewDefinition is only a definition; a view runner executes it.

- **Pathling** (CSIRO, open source): compiles a ViewDefinition to Apache Spark SQL and runs it over NDJSON, Bundles or streaming sources. Pathling Server also exposes SQL on FHIR and bulk export over a FHIR API. The natural fit for a [lakehouse](../05-data-platforms/00-lakehouse-vs-warehouse.md).
- **Aidbox** (Health Samurai, commercial): runs views over FHIR stored in PostgreSQL and can materialize them in the database.
- **FHIR Data Pipes** (Open Health Stack) and the JavaScript **reference implementation** shipped with the specification are further options; the community keeps an [implementation list with test results](https://sql-on-fhir.org/extra/impls.html).

**Portability has been tested, not just asserted.** The specification's authors replicated a published MIMIC-IV study (differences in supplemental oxygen administration by race and ethnicity) with the same views and SQL on two stacks, Pathling with Spark SQL and Aidbox with PostgreSQL, over a FHIR R4 rendition of the dataset holding 299,712 patients, 929,499 encounters and about 461 million observations. Both produced the same results.

### Materialize or run on read

| | Materialized (export to Parquet or Delta) | On read (run against the live store) |
| --- | --- | --- |
| Freshness | As of the last refresh | Current |
| Cost profile | Batch compute plus storage; cheap repeated queries | Every query pays the flattening cost |
| Best for | BI, cohort building, ML features | Ad hoc checks, small extracts, operational screens |
| Main risk | Stale or half-refreshed tables | Analytic load on a transactional FHIR server |

Lakehouse pipelines almost always materialize into the silver layer.

## Where it fits in the architecture

```mermaid
flowchart LR
  Store["FHIR store"] -->|"Bulk export"| Bronze["Bronze<br/>(raw FHIR NDJSON)"]
  Bronze -->|"ViewDefinitions"| Silver["Silver<br/>(flat tables, Parquet)"]
  Silver --> Gold["Gold<br/>(OMOP, marts)"]
  Silver --> BI["BI and SQL"]
```

- It complements [Bulk Data](./01-fhir.md): export raw FHIR, then flatten in the silver layer.
- ViewDefinitions are shareable and versionable, which makes them a natural [data contract](../05-data-platforms/03-governance-contracts.md) between the platform team and analysts.
- It is complementary to [OMOP](./04-omop-cdm.md). ViewDefinitions flatten FHIR without changing its meaning; OMOP is a separate analytic model with its own vocabulary mapping. Many platforms flatten with views and then map to OMOP in gold.

| Option | Choose it when | Cost |
| --- | --- | --- |
| ViewDefinitions | Several engines or teams must agree on the same tables; you want tested, portable flattening | One resource type per view; no terminology expansion; younger tooling |
| Hand-written SQL over JSON | One engine, one team, a handful of tables | Logic is unportable and re-invented per project |
| Vendor-native schema (for example the tables AWS HealthLake exposes to Athena) | You are committed to that platform | Lock-in; schema differs per vendor |
| Straight to OMOP | The consumers are OHDSI tools and studies | Vocabulary mapping effort; loses FHIR-specific detail |

## Failure modes

- **Silent nulls from choice types.** `value.ofType(Quantity)` is empty when a lab sends `valueString` ("7.2 %") or `valueCodeableConcept`. Profile the source and count nulls per column after every load.
- **Mixed units and codes.** A LOINC filter does not normalize units, and the same test may arrive under several codes. A view cannot expand a value set; resolve terminology upstream or join to a concept table in SQL.
- **Unresolvable references.** Runners must resolve relative literal references such as `Patient/p-42`; other forms (absolute URLs, identifier-only references) are optional, and anything a runner cannot resolve comes back empty. Contained resources must be extracted into independent resources before views run. Orphan rate per foreign key is a metric worth tracking.
- **Partial dates.** FHIR `dateTime` allows `2026` or `2026-03`. Decide how to cast them before the first `WHERE effective >= ...`.
- **Status.** Without a `status` filter, `entered-in-error` and `cancelled` rows inflate counts. A filter that is too narrow loses results: in R4 `corrected` is its own code (grouped under `amended` in the code system), and FHIRPath `status = 'amended'` does not match it.
- **Profile drift.** A view assumes a shape. Pin the profile and FHIR version it targets ([US Core / CA Baseline](./06-fhir-profiles-us-ca.md)); the model has a `fhirVersion` element for that.

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a scaffold (build-out planned), so this exercise is self-contained and needs only a browser.

1. Open the community [SQL on FHIR playground](https://sql-on-fhir.org/extra/playground.html) and paste the HbA1c ViewDefinition and the sample Observation above. Confirm you get the one-row result.
2. Change `subject.getReferenceKey(Patient)` to `subject.getReferenceKey('Patient')` and then `effective.ofType(dateTime)` to `effectiveDateTime`. Record what the runner does with each.
3. Add a second Observation whose result is `valueString`. Which column is null? Add a `value_text` column that captures it.
4. Write a `patient_addresses` view over Patient using `forEachOrNull` on `address`, then explain what changes if you use `forEach`.

## Design guidance

1. Keep ViewDefinitions in version control, name them (`name` must be a database-friendly identifier) and review changes like schema migrations.
2. Set `type` on every column and add a `status` filter to every clinical view.
3. Layer the work: thin resource-level views in silver, business logic in SQL above them.
4. Materialize to Parquet or Delta for repeated analytics; keep on-read execution away from the transactional FHIR server.
5. Add data-quality checks per view: row counts against the source, null rates, orphan foreign keys.
6. Depend on the published ViewDefinition model; isolate any use of `$sql-run`, `$sql-export` or engine-specific operations behind your own interface until HL7 publishes a final version.

## Check yourself

1. Why is raw FHIR awkward for analytics, and what does a ViewDefinition produce instead?
2. What is wrong with the paths `subject.getReferenceKey('Patient')` and `effectiveDateTime`?
3. A `code` element has several `coding` entries. Which construct turns them into one row each, and how does `forEach` differ from `forEachOrNull`?
4. Which release of the specification defines operations, what are they called, and is that release final?
5. What evidence shows that a ViewDefinition is portable across engines?
6. A lab sends HbA1c as `valueString`. What does the sample view return for `value`, and how would you detect it?

## Further reading

- [SQL on FHIR v2.0.0: ViewDefinition](https://sql-on-fhir.org/ig/2.0.0/StructureDefinition-ViewDefinition.html) (published release)
- [HL7 SQL on FHIR 3.0.0 ballot: operations](https://hl7.org/fhir/uv/sql-on-fhir/3.0.0-202609-ballot/en/operations.html) and the [HL7 IG home](https://hl7.org/fhir/uv/sql-on-fhir/)
- [SQL on FHIR: tabular views of FHIR data using FHIRPath (npj Digital Medicine, June 2025)](https://doi.org/10.1038/s41746-025-01708-w)
- [Pathling (CSIRO)](https://pathling.csiro.au/) · [Aidbox SQL on FHIR](https://www.health-samurai.io/docs/aidbox/modules/sql-on-fhir/reference)
- [FHIRPath](https://hl7.org/fhirpath/)
