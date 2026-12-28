# Oncology data

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why oncology data is multi-modal, longitudinal and reporting-mandated.
- Name the core oncology standards — ICD-O-3, AJCC TNM staging, mCODE, NAACCR — and what each is used for.
- Represent a cancer diagnosis and its stage in FHIR with the mCODE profiles, and say what makes staging and treatment data hard.
- Design a data flow that unifies pathology, genomics, staging, treatment and outcomes for care, registry reporting and research.

## Why oncology is its own data problem

One patient's cancer record spans **pathology** (histology, grade), **staging** (how advanced),
**genomics** (somatic variants that select therapy), **imaging**, **treatment** (surgery,
radiation, systemic therapy in successive lines) and **response and outcomes** over years.
Providers must report cancers to central registries. Precision oncology keeps adding biomarkers
tied to drugs. Generic [clinical data](./01-fhir.md) models capture part of this; oncology has
its own standards for the rest.

```mermaid
flowchart TB
  P["Pathology<br/>histology, grade, synoptic report"] --> M
  S["Staging<br/>AJCC TNM and others"] --> M
  G["Genomics<br/>somatic and germline variants"] --> M
  T["Treatment<br/>surgery, radiation, systemic"] --> M
  M["Unified oncology model<br/>mCODE for exchange, OMOP for analytics"] --> R["Registry reporting"]
  M --> C["Trial matching"]
  M --> B["Tumor board and decision support"]
  M --> W["Outcomes research"]
```

## The core standards

| Standard | What it codes | Notes as of December 2026 |
| --- | --- | --- |
| **ICD-O-3** | Tumour **topography** (site) and **morphology** (histology plus a behaviour digit) | WHO classification used by registries and pathology. Current update is ICD-O-3.2 (2019). [ICD-O-4](https://www.iarc.who.int/news-events/an-overview-of-the-new-international-classification-of-diseases-for-oncology-4th-edition-icd-o-4/) was announced in January 2026, harmonised with ICD-11 (tables online, book in preparation); I found no registry adoption date, so store the edition with every code. Different from ICD-10 |
| **AJCC TNM staging** | Tumour (T), Nodes (N), Metastasis (M) and the stage group | Site-specific rules. The 8th edition is being replaced site by site with "Version 9" protocols. **Not part of any published USCDI version** |
| **mCODE** | A minimal common FHIR data set for oncology | HL7 FHIR IG on R4; STU 4 (4.0.0) published February 2025; driven by the CodeX accelerator |
| **NAACCR** | Central cancer registry data dictionary and transmission formats | Updated annually. Version 26 took effect on 1 January 2026 |
| **CAP Cancer Protocols** | Synoptic pathology reporting, with electronic versions | Structured pathology at the source |
| **OncoKB, ClinVar, COSMIC** | Variant interpretation knowledge bases | Map variants to clinical and therapeutic significance |

On USCDI: AJCC stage group and T, N and M categories are listed in ONC's Cancer Care data class
only at the proposal levels (Level 0 and Level 1). Cancer-specific needs are handled in
**USCDI+ Cancer**, a separate data element list managed by NCI and ONC for use cases such as
trial matching, registry data collection and the Enhancing Oncology Model. A certified EHR is therefore **not** required to expose staging
through its US Core API. Plan for a dedicated oncology interface.

**mCODE** is the anchor for exchange. Its profiles cover the cancer patient, primary and
secondary cancer conditions, stage (TNM and non-TNM systems such as FIGO, Rai, Binet and ISS),
tumour markers, genomics reports and variants, cancer-related medications, surgery and
radiotherapy course summaries, performance status (ECOG, Karnofsky) and disease status.

Images and radiotherapy detail have their own standard, **DICOM**. Its radiotherapy objects
(DICOM-RT: structure set, plan, dose and treatment records) hold what a course summary only
summarizes, and pathology slides can be stored as DICOM whole-slide images. Keep them in an
imaging archive and link them to the cancer record by patient and study identifiers; see
[DICOM & medical imaging](./02-dicom-imaging.md).

### Worked example: diagnosis and stage in mCODE

A left-breast invasive ductal carcinoma, clinical stage IIB, staged under the AJCC 8th edition.
Abbreviated, adapted from the IG's examples.

```json
{
  "resourceType": "Condition",
  "id": "primary-breast",
  "meta": { "profile": [ "http://hl7.org/fhir/us/mcode/StructureDefinition/mcode-primary-cancer-condition" ] },
  "extension": [ {
    "url": "http://hl7.org/fhir/us/mcode/StructureDefinition/mcode-histology-morphology-behavior",
    "valueCodeableConcept": { "coding": [ { "system": "http://snomed.info/sct", "code": "82711006",
      "display": "Infiltrating duct carcinoma (morphologic abnormality)" } ] } } ],
  "clinicalStatus": { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" } ] },
  "verificationStatus": { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status", "code": "confirmed" } ] },
  "category": [ { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/condition-category", "code": "problem-list-item" } ] } ],
  "code": { "coding": [ { "system": "http://snomed.info/sct", "code": "353431000119107",
    "display": "Primary malignant neoplasm of female left breast (disorder)" } ] },
  "subject": { "reference": "Patient/p1" },
  "onsetDateTime": "2026-03-16",
  "stage": [ { "assessment": [ { "reference": "Observation/stage-clinical" } ] } ]
}
```

```json
{
  "resourceType": "Observation",
  "id": "stage-clinical",
  "meta": { "profile": [ "http://hl7.org/fhir/us/mcode/StructureDefinition/mcode-tnm-stage-group" ] },
  "status": "final",
  "category": [ { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "imaging" } ] } ],
  "code": { "coding": [ { "system": "http://snomed.info/sct", "code": "399537006", "display": "Clinical TNM stage grouping" } ] },
  "subject": { "reference": "Patient/p1" },
  "focus": [ { "reference": "Condition/primary-breast" } ],
  "effectiveDateTime": "2026-03-16",
  "valueCodeableConcept": { "coding": [ { "system": "http://snomed.info/sct", "code": "1222769001",
    "display": "American Joint Committee on Cancer stage IIB (qualifier value)" } ] },
  "method": { "coding": [ { "system": "http://snomed.info/sct", "code": "897275008",
    "display": "American Joint Commission on Cancer, Cancer Staging Manual, 8th edition neoplasm staging system (tumor staging)" } ] },
  "hasMember": [
    { "reference": "Observation/t-category" },
    { "reference": "Observation/n-category" },
    { "reference": "Observation/m-category" } ]
}
```

Three elements carry the meaning. `code` says what kind of stage this is (clinical here;
pathologic is a different code). `method` names the staging system and edition. `value` is the
stage. Drop any one and the stage cannot be interpreted.

## Staging is harder than one field

- **Several stages per cancer.** Clinical (c), pathologic (p), post-neoadjuvant therapy (yp)
  and retreatment (r) stages are different facts with different dates. mCODE recommends keeping
  the prefix on T, N and M values (cT3, ypT3), which is how AJCC's own digital content
  represents them. Store them all; do not overwrite.
- **Edition dependence.** A stage II under one edition is not a stage II under another. With
  Version 9 arriving site by site, one registry year can contain both. Always store the system.
- **Not everything is TNM.** Lymphoma, leukaemia, myeloma, gynaecological and paediatric
  tumours use other systems. mCODE has a general `CancerStage` profile for them.
- **Licensing.** AJCC staging content is copyrighted. Check what your licence allows before
  embedding staging tables or rules in a product.
- **Where it lives.** Stage is often in a note, a tumour-board summary or the registry
  abstract, not in a discrete EHR field. Budget for abstraction or validated NLP.

## Treatment and outcomes: the weakest data

- **Systemic therapy** is ordered as individual drugs. The **regimen** and the **line of
  therapy** are almost never recorded; they are derived. A typical derivation rule: a line
  starts at the first cancer drug administration, includes drugs started within a set window,
  and ends when a new drug outside the regimen starts or after a long gap. The rule is a
  modelling choice. Version it and report it with results.
- **Radiotherapy** lives in the radiation oncology system. mCODE's radiotherapy course summary
  profile carries modality, technique, dose and number of sessions.
- **Oral cancer drugs** dispensed by specialty pharmacies may never appear as administrations.
  You need dispense or claims data.
- **Response and progression** are rarely coded. mCODE's disease status profile gives them a
  home, but someone or something has to populate it from imaging reports and notes.
- **Death and long-term follow-up** arrive late, through registry linkage.

For analytics, [OMOP](./04-omop-cdm.md) v5.4 added the `EPISODE` and `EPISODE_EVENT` tables,
which group drug, procedure and visit records into disease phases and treatment regimens. That
is the place to materialize derived lines of therapy.

## Precision oncology: genomics drives therapy

A tumour sequencing panel (or [exome or genome sequencing](../07-genomics/00-sequencing-pipelines.md))
yields **somatic** variants, which are interpreted against knowledge bases and classified in
the AMP/ASCO/CAP tiers of clinical significance to select targeted therapy. The architecture
has to link the [variant store](../07-genomics/02-variant-stores.md) to the clinical record:

- Separate **somatic** (acquired by the tumour) from **germline** (inherited) variants. They
  differ in consent, interpretation and reporting, and a germline finding concerns relatives.
- Keep the chain variant → interpretation → therapy, with the knowledge-base version and date,
  so that a tumour board or an audit can see why a therapy was chosen.
- mCODE's genomics profiles build on the HL7 Genomics Reporting guide.

## Registry reporting and value-based oncology

**Registry reporting is mandated** by state law and feeds central registries and national
programmes. The data dictionary is NAACCR's. Three interface generations coexist:

- CDA-based reporting from EHRs. ONC proposed removing the certification criterion for
  transmission to cancer registries (45 CFR 170.315(f)(4)) in the HTI-5 rulemaking and, after
  objections that FHIR replacements were not ready, **kept it** in the October 2026 final rule.
- Electronic pathology reporting from laboratories using HL7v2 messages.
- FHIR: the Central Cancer Registry Reporting Content IG (STU 1, 2024) reuses mCODE to report
  from ambulatory EHRs.

Design the registry extract early. Hospital registrars also abstract cases by hand, so the
registry database is itself a high-quality source for stage and first course of treatment, with
a lag of months.

On the payment side, CMS's **Enhancing Oncology Model** (running to 30 June 2030) holds
practices accountable for six-month episodes of systemic therapy in seven cancer types and
requires activities such as electronic patient-reported outcomes. It is one reason oncology
practices need structured stage and biomarker data outside research. See
[payer data & value-based care](./11-payer-value-based-care.md).

## Architecture implications

- **Two models, two jobs.** mCODE is the exchange and conformance target. OMOP, or a similar
  research model, is the analytics target. Map source codes deliberately: histology in ICD-O-3,
  diagnoses in ICD-10-CM and SNOMED CT ([terminologies](./03-terminologies.md)).
- **Keep provenance on every derived fact**: stage abstracted by a registrar, extracted by NLP,
  or entered by an oncologist are not equally reliable.
- **Trial matching** needs stage, biomarkers, prior lines and performance status. It is a strong
  [agent](../06-ai-ml/03-agentic-ai.md) use case and fails quietly when those fields are stale.
- **Multiple primaries.** One patient can have several cancers. Key everything to the cancer
  condition, not only to the patient.
- **Trade-off.** Waiting for curated registry data gives accuracy and a delay of months.
  Using EHR data gives speed and gaps. Most platforms need both, labelled.

## Lab

The companion repositories differ in maturity: [`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws)
has working code for variant stores joined to OMOP; [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop)
contains a SMART on FHIR app and no mCODE content; [`hls-synthea-data`](https://github.com/anothernoise/hls-synthea-data)
is a scaffold (build-out planned). The exercise below is self-contained.

1. Complete the two resources above with a patient and T, N and M category observations, and
   validate the Bundle against the `hl7.fhir.us.mcode` 4.0.0 package with the HL7 validator.
2. Add a pathologic stage after surgery as a second stage Observation. Write the query that
   returns "stage at diagnosis" and explain which Observation it must pick.
3. Generate synthetic patients with [Synthea](https://github.com/synthetichealth/synthea),
   which includes cancer modules, and write a line-of-therapy rule over their medication
   administrations. State your window and gap parameters.
4. Join one somatic variant (from any public VCF, or from the variant-store repository if you
   have deployed it) to the cancer condition, and record the knowledge-base version used for
   interpretation.

## Design guidance

1. **Anchor exchange on mCODE**; do not invent a local oncology model.
2. **Store stage as type, system and value, with dates**, and keep every stage, not the latest.
3. **Treat regimens and lines of therapy as derived, versioned data.**
4. **Separate somatic and germline** in storage, consent and return of results (see
   [de-identification & consent](../03-compliance/04-deidentification-consent.md)).
5. **Build the registry pipeline early**, and use the registry as a data source too.
6. **Version the variant knowledge base** and date every interpretation.

## Check yourself

1. Why is ICD-O-3 needed alongside ICD-10 and SNOMED CT for cancer data?
2. Is TNM staging part of USCDI? What follows for an integration that relies on a certified
   EHR's standard API?
3. Which three elements of an mCODE stage Observation are needed to interpret it?
4. Why are lines of therapy "derived" data, and where can they be stored in OMOP v5.4?
5. Why must somatic and germline variants be governed differently?
6. What did the HTI-5 final rule decide about the cancer-registry certification criterion?

## Further reading

- [mCODE implementation guide (STU 4)](https://hl7.org/fhir/us/mcode/) · [HL7 Genomics Reporting guide](https://hl7.org/fhir/uv/genomics-reporting/) · [Central Cancer Registry Reporting Content IG](https://hl7.org/fhir/us/central-cancer-registry-reporting/)
- [AJCC — cancer staging systems and Version 9](https://www.facs.org/quality-programs/cancer-programs/american-joint-committee-on-cancer/) · [NAACCR](https://www.naaccr.org/) · [CAP — cancer protocols](https://www.cap.org/protocols-and-guidelines/cancer-protocols/current-cancer-protocols/)
- [WHO — ICD-O-3](https://www.who.int/standards/classifications/other-classifications/international-classification-of-diseases-for-oncology) · [SEER](https://seer.cancer.gov/) · [OncoKB](https://www.oncokb.org/)
- [ONC — USCDI Cancer Care data class](https://isp.healthit.gov/uscdi-data-class/cancer-care) · [USCDI+](https://healthit.gov/standards-and-technology/uscdi-plus/) · [HTI-5 final rule, 91 FR 67916](https://www.govinfo.gov/content/pkg/FR-2026-10-28/html/2026-21943.htm)
- [OMOP CDM v5.4 — EPISODE tables](https://ohdsi.github.io/CommonDataModel/cdm54.html) · [CMS — Enhancing Oncology Model](https://www.cms.gov/priorities/innovation/innovation-models/enhancing-oncology-model)
