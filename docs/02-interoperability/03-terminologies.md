# Clinical terminologies

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Name the major clinical and billing code systems, what each one codes and who licenses it.
- Read a FHIR `CodeableConcept` and explain binding strength.
- Use terminology-server operations to validate, look up, expand and translate codes.
- Design a value-set and code-mapping strategy for a FHIR or OMOP platform, including what to do with codes that do not map.

## Why terminologies matter more than you expect

A FHIR `Condition` that says the patient has "diabetes" in free text is nearly useless for analytics. A `Condition` coded as SNOMED CT `44054006` (type 2 diabetes mellitus) is queryable, mappable and comparable across institutions. **The code is the data**; the text is a label.

Interoperability, analytics, quality measures and AI all depend on data carrying the right standard code. Terminology binding is the most common reason an integration works in a demo and fails in production: the structure validates, and the codes are local, outdated or from the wrong system.

## The major code systems

```mermaid
flowchart TB
  subgraph Clinical["What is coded"]
    Dx["Diagnoses and problems"]
    Labs["Lab tests and observations"]
    Meds["Medications and vaccines"]
    Proc["Procedures"]
    Units["Units of measure"]
  end
  Dx --> SNOMED["SNOMED CT<br/>(clinical)"]
  Dx --> ICD["ICD-10-CM<br/>(classification, billing)"]
  Labs --> LOINC["LOINC"]
  Meds --> RxNorm["RxNorm, NDC, CVX"]
  Proc --> CPT["CPT, HCPCS, ICD-10-PCS<br/>(billing)"]
  Proc --> SNOMED
  Units --> UCUM["UCUM"]
```

| System | What it codes | Steward | FHIR system URI | Licensing |
| --- | --- | --- | --- | --- |
| **SNOMED CT** | Findings, disorders, procedures, body structures, organisms | SNOMED International | `http://snomed.info/sct` | Licensed by member country. The NLM is the US member and distributes it at no cost under the UMLS licence |
| **ICD-10-CM** | Diagnoses (US clinical modification) | CDC (NCHS) | `http://hl7.org/fhir/sid/icd-10-cm` | Free |
| **ICD-10-PCS** | Inpatient hospital procedures | CMS | `http://www.cms.gov/Medicare/Coding/ICD10` | Free |
| **CPT** | Professional services and procedures | American Medical Association | `http://www.ama-assn.org/go/cpt` | **Copyright AMA; any use, reference or display of CPT content needs an AMA licence, with royalties and separate terms for AI use** |
| **HCPCS Level II** | Supplies, drugs, services not in CPT | CMS | `https://www.cms.gov/Medicare/Coding/HCPCSReleaseCodeSets` | Free |
| **CDT** | Dental procedures | American Dental Association | `http://www.ada.org/cdt` | **Copyright ADA; needs a licence** |
| **LOINC** | Lab tests, vital signs, documents, survey items | Regenstrief Institute | `http://loinc.org` | Free under the LOINC licence |
| **RxNorm** | Clinical drugs, normalized by ingredient, strength and form | NLM | `http://www.nlm.nih.gov/research/umls/rxnorm` | Free; some source vocabularies inside it need a UMLS licence |
| **NDC** | Drug *packages* as marketed (labeler, product, package) | FDA | `http://hl7.org/fhir/sid/ndc` | Free |
| **CVX** | Vaccines administered | CDC | `http://hl7.org/fhir/sid/cvx` | Free |
| **UCUM** | Units of measure | Regenstrief Institute | `http://unitsofmeasure.org` | Free |

Four things to carry into a design:

- **Clinical and billing vocabularies differ on purpose.** SNOMED CT, LOINC and RxNorm describe what happened; ICD-10-CM, ICD-10-PCS, CPT and HCPCS classify it for payment and statistics. One diabetes diagnosis is often coded twice, in SNOMED CT for the chart and ICD-10-CM for the claim, and a platform usually needs both.
- **RxNorm and NDC are different levels.** RxNorm names the clinical drug; an NDC names one manufacturer's package of it. Claims and dispensing carry NDC, prescribing carries RxNorm, and many NDCs map to one RxNorm concept. NDCs are retired and have historically been reused, so keep the date with the code. FDA has finalized a move to a uniform 12-digit NDC that takes effect on 7 March 2033; plan field widths now.
- **Licensing is an architecture constraint.** CPT content cannot be shipped in a product, a public data set or a model's training data without the right AMA licence. SNOMED CT use outside a member country needs a separate licence. Record the licence basis per code system before you build a shared terminology service.
- **ICD-11 is not in use in the US.** WHO's ICD-11 is in effect internationally for mortality and morbidity reporting, but HHS has not adopted it or set a date; the advisory committee NCVHS has issued recommendations on evaluating the transition. Do not put an ICD-11 date on a US roadmap.

The NLM's **UMLS Metathesaurus** integrates these vocabularies and links equivalent concepts, which makes it the starting point for cross-walks.

## How a code travels in FHIR

A coded element is a `CodeableConcept`: optional free text plus any number of `coding` entries, each a system and a code. Several codings mean "the same concept in different systems":

```json
{
  "resourceType": "Condition",
  "code": {
    "coding": [
      { "system": "http://snomed.info/sct", "code": "44054006", "display": "Type 2 diabetes mellitus" },
      { "system": "http://hl7.org/fhir/sid/icd-10-cm", "code": "E11.9", "display": "Type 2 diabetes mellitus without complications" }
    ],
    "text": "T2DM, diet controlled"
  }
}
```

A lab value needs two systems: LOINC for what was measured and UCUM for the unit.

```json
{
  "resourceType": "Observation",
  "status": "final",
  "code": { "coding": [{ "system": "http://loinc.org", "code": "2345-7", "display": "Glucose [Mass/volume] in Serum or Plasma" }] },
  "valueQuantity": { "value": 95, "unit": "mg/dL", "system": "http://unitsofmeasure.org", "code": "mg/dL" }
}
```

Match on `system` plus `code`, never on `display`: display strings vary by release and language.

## Value sets and bindings

A **value set** is a curated selection of codes from one or more code systems for a purpose ("LOINC codes that count as an HbA1c result"). It can list its codes one by one, or define them by a rule that a terminology server expands. Cohorts are usually built by rule. "Any diabetes" in SNOMED CT is concept `73211009` and all its descendants, written `<< 73211009` in SNOMED's Expression Constraint Language (ECL), or as an `is-a` filter in a FHIR `ValueSet`:

```json
{ "compose": { "include": [ { "system": "http://snomed.info/sct",
  "filter": [ { "property": "concept", "op": "is-a", "value": "73211009" } ] } ] } }
```

This picks up type 2 diabetes (`44054006`) without naming it, and its membership changes with each SNOMED CT release.

A **binding** ties an element to a value set with a strength:

| Strength | Meaning |
| --- | --- |
| **required** | The code must come from the value set |
| **extensible** | Use a code from the value set if one fits the concept; otherwise another code, or text, is allowed |
| **preferred**, **example** | Guidance only |

The US **Value Set Authority Center (VSAC)** at the NLM publishes the value sets used by quality measures and US Core.

### What US Core binds

In [US Core](./06-fhir-profiles-us-ca.md) 6.1.0 the main clinical code elements are bound at **extensible** strength:

| Element | Value set draws on |
| --- | --- |
| `Condition.code` | SNOMED CT, ICD-10-CM (and ICD-9-CM for older data) |
| `Observation.code` for laboratory results | LOINC; values with units use UCUM |
| `MedicationRequest.medication[x]` | RxNorm |
| `Procedure.code` | SNOMED CT, CPT, HCPCS Level II, ICD-10-PCS, CDT (dental) and LOINC |
| `Immunization.vaccineCode` | CVX |

Because the binding is extensible, a local code is not automatically a conformance failure: it is allowed only where no code in the value set fits. A feed that sends local lab codes for tests that plainly have LOINC codes does not conform, and it breaks every downstream consumer either way. Status elements such as `Condition.clinicalStatus` are **required** bindings and fail validation outright.

## Terminology services

Do not hard-code terminology logic. A **terminology server** exposes standard FHIR operations:

| Operation | Question it answers |
| --- | --- |
| `CodeSystem/$lookup` | What is this code? Is it active? |
| `CodeSystem/$validate-code`, `ValueSet/$validate-code` | Does this code exist, with this display, in this system or value set? |
| `ValueSet/$expand` | Which codes are in this value set right now? |
| `ConceptMap/$translate` | What is the equivalent code in another system? |
| `CodeSystem/$subsumes` | Is concept A a kind of concept B? |

A lookup against HL7's public test server:

```bash
curl -s -H 'Accept: application/fhir+json' \
  'https://tx.fhir.org/r4/CodeSystem/$lookup?system=http://loinc.org&code=2345-7'
```

returns a `Parameters` resource whose `display` is "Glucose [Mass/volume] in Serum or Plasma". Asking it to validate SNOMED CT `44054006` with a wrong display returns the list of valid ones, which is how you catch a model or a mapping table that paired the right code with the wrong meaning.

Options: `tx.fhir.org` for testing only (never production traffic or PHI); open-source servers such as HAPI FHIR and [Snowstorm](https://github.com/IHTSDO/snowstorm) (SNOMED International's server); [Ontoserver](https://ontoserver.csiro.au/) from CSIRO; and the NLM's VSAC and UMLS APIs for content. Whichever you choose, the server needs the code system *content* loaded, and that brings back the licensing question.

## Mapping strategy for a data platform

Source codes rarely match the target standard.

1. **Fix the targets per domain.** For [OMOP](./04-omop-cdm.md): SNOMED CT for conditions, RxNorm for drugs, LOINC for measurements.
2. **Use published maps first**: the OMOP vocabulary, UMLS, and NLM maps such as SNOMED CT to ICD-10-CM. Maps have a direction and a purpose; a map built for billing is not a clinical equivalence.
3. **Curate local codes** (in-house lab codes, free-text units) in a reviewed mapping table with an owner, a date and a version. Store it as a FHIR `ConceptMap` so a terminology server can serve it.
4. **Never drop the source.** Keep the original code, system and text beside the mapped concept.
5. **Report coverage by record volume**, per domain and per source, on every load. Unmapped codes are evidence silently lost.
6. **Pin versions.** Code systems release on different schedules, and codes are added, retired and occasionally change meaning. Record the release used for every mapping run and every reproducible analysis.

### Worked example: is 82% good?

An ETL maps 82% of distinct source diagnosis codes. That number alone says little. Suppose the source has 5,000 distinct codes across 2,000,000 diagnosis rows, and the 900 unmapped codes cover 60,000 rows: row coverage is 97%. If instead the unmapped codes include the site's ten most-used local codes and cover 500,000 rows, row coverage is 75% and any prevalence estimate is wrong. Report both figures, list the top unmapped codes by volume, and map those first.

## Failure modes

- **Right code, wrong system URI** (`ICD10` instead of the canonical URI): nothing matches downstream.
- **Display-string matching**, which breaks on the next release.
- **Stale value sets.** A quality measure computed with last year's expansion misses new codes.
- **Unit chaos.** `mg/dl`, `MG/DL` and `mg%` in `unit` with no UCUM `code`; numeric comparison across sources is then unsafe.
- **One-to-many maps flattened to one.** An ICD-10-CM code that maps to several SNOMED CT concepts loses meaning if you keep the first.
- **Retired and reused codes**, especially NDC and local lab codes; a code without a date is ambiguous.
- **Licence breach by export**: a data product that ships CPT descriptions to a party with no licence.

## Lab

No repository is needed; the exercise uses the public test terminology server.

1. Run the `$lookup` above for LOINC `2345-7` and for `4548-4`. What does each measure?
2. Validate a code with a deliberately wrong display:
   `curl -s -H 'Accept: application/fhir+json' 'https://tx.fhir.org/r4/CodeSystem/$validate-code?url=http://snomed.info/sct&code=44054006&display=Wrong'` and read the message.
3. Take ten local lab test names from any sample data set, find LOINC candidates, and record them as a small `ConceptMap`. Note the ones where you were unsure and why.
4. For the worked example, write the SQL that reports mapping coverage by distinct code and by row.

## Design guidance

- Treat terminology as a platform service with an owner, not as lookup tables scattered through pipelines.
- Decide target vocabularies per domain and write them into the data contract.
- Validate codes at ingestion against the bound value set; quarantine and report failures to the source.
- Keep source code, mapped code, map version and code-system release together on every row.
- Clear licences (CPT above all) before any code content leaves your boundary.
- Re-expand value sets and re-run mappings on a schedule, and diff the results.

## Check yourself

1. A lab result arrives as "glucose, 95 mg/dL". Which two code systems represent it fully in FHIR, and which part does each cover?
2. Why might one diabetes diagnosis carry both a SNOMED CT and an ICD-10-CM coding?
3. What is the difference between RxNorm and NDC, and which one appears on a pharmacy claim?
4. US Core binds `Procedure.code` at extensible strength. Which code systems does its value set include, and when is a local code acceptable?
5. Your ETL maps 82% of distinct source diagnosis codes. What else must you measure before judging that, and why?
6. Name two procedure code sets whose owners require a licence before their descriptions can be redistributed.

## Further reading

- [SNOMED International](https://www.snomed.org/) · [NLM: licensing SNOMED CT in the US](https://www.nlm.nih.gov/healthit/snomedct/snomed_licensing.html)
- [LOINC](https://loinc.org/) · [UCUM](https://ucum.org/) · [RxNorm (NLM)](https://www.nlm.nih.gov/research/umls/rxnorm/)
- [UMLS Metathesaurus](https://www.nlm.nih.gov/research/umls/index.html) · [Value Set Authority Center](https://vsac.nlm.nih.gov/)
- [AMA: CPT licensing FAQ](https://www.ama-assn.org/practice-management/cpt/cpt-licensing-frequently-asked-questions-faqs) · [CMS: ICD-10 code sets](https://www.cms.gov/medicare/coding-billing/icd-10-codes)
- [FDA: National Drug Code Directory](https://www.fda.gov/drugs/drug-approvals-and-databases/national-drug-code-directory) · [CDC: CVX codes](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx)
- [FHIR terminology service](https://hl7.org/fhir/R4/terminology-service.html) · [US Core procedure codes value set](https://hl7.org/fhir/us/core/STU6.1/ValueSet-us-core-procedure-code.html)
- [NCVHS (ICD-11 recommendations)](https://ncvhs.hhs.gov/) · [WHO: ICD](https://www.who.int/standards/classifications/classification-of-diseases)
- [Building knowledge graphs & ontologies for HLS](../05-data-platforms/09-knowledge-graphs-ontologies.md): when terminologies need to become ontologies with inference
