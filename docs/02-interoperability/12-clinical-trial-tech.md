# Clinical trial technology

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Place EDC, CTMS, IRT, eCOA, eConsent, eTMF and the safety database in the trial technology stack and say which system is the record for what.
- Explain the CDISC standards (CDASH, SDTM, ADaM, SEND, ODM, Define-XML) and the digital-protocol stack (ICH M11, USDM).
- State what regulators accept today for study data transport, and what is still a pilot.
- Map one EHR observation from FHIR to an SDTM record and name the ways that mapping fails.

## The trial technology stack

[The HLS industry map](../00-orientation/01-hls-industry-map.md) introduced CROs as the
organizations that run most sponsor trials. This chapter covers the systems a trial runs on.

| System | Holds | Notes for the architect |
| --- | --- | --- |
| **EDC** (electronic data capture) | Case report form (CRF) data entered by sites | System of record for clinical trial data. Products include Medidata Rave, Veeva EDC and Oracle's EDC line |
| **CTMS** (clinical trial management system) | Operations: sites, enrolment, monitoring visits, payments | Holds process, not patient data |
| **IRT / RTSM** (interactive response technology, randomization and trial supply) | Randomization, treatment assignment, drug supply | Holds the blind. Integrations must not leak treatment arm |
| **eCOA / ePRO** | Outcomes reported by patients, clinicians or observers | Often on patient devices; timestamps and compliance matter |
| **eConsent** | Informed consent and its versions | Needs proof of which version each subject signed |
| **eTMF** (trial master file) | Essential documents of the trial | Inspected by regulators |
| **Safety database** | Serious adverse event cases | Reconciled against the EDC. Sends individual case safety reports to regulators as ICH E2B(R3) messages |
| **Central labs, imaging, devices** | Third-party data | Arrive as transfers under a data-transfer specification |

```mermaid
flowchart TB
  PROT["Protocol<br/>ICH M11 and USDM"] --> EDC["EDC<br/>CDASH case report forms"]
  PROT --> CTMS["CTMS<br/>sites, monitoring, payments"]
  SITE["Site and patient"] --> EDC
  SITE --> ECOA["eCOA and eConsent"]
  IRT["IRT<br/>randomization and supply"] --> EDC
  VEND["Labs, imaging, devices"] --> SDTM
  EDC -->|"ODM export"| SDTM["SDTM<br/>tabulation"]
  ECOA --> SDTM
  SDTM --> ADAM["ADaM<br/>analysis datasets"]
  ADAM --> SUB["Submission<br/>datasets and Define-XML"]
```

A sponsor rarely owns all of this. CROs run their own EDC and CTMS instances, so a sponsor's
data platform mostly receives transfers. Multi-vendor integration is the normal case.

## The CDISC standards: one per job

**CDISC** (Clinical Data Interchange Standards Consortium) defines the standards that make
trial data exchangeable and submittable.

| Standard | Stage | Purpose |
| --- | --- | --- |
| **CDASH** | Collection | Standard CRF fields, so that collected data maps cleanly to SDTM |
| **SDTM** (and its implementation guide, SDTMIG) | Tabulation | Collected data organized into domains such as DM (demographics), AE, LB (labs), VS (vital signs) |
| **SEND** | Tabulation, nonclinical | The SDTM equivalent for animal studies |
| **ADaM** | Analysis | Analysis-ready datasets derived from SDTM, traceable back to it |
| **ODM** | Interchange | XML for exchanging study data and metadata between systems; ODM v2.0 is the current version |
| **Define-XML** | Metadata | Describes each submitted dataset, variable, codelist and derivation |
| **Controlled Terminology** | All | Code lists used across the standards |

Collection, tabulation, analysis and interchange have different consumers: site staff, the
regulator's reviewer, the statistician, and another system. That is why there are several
standards. Traceability across them (CRF field → SDTM variable → ADaM variable → table in the
report) is what a reviewer checks.

## The digital protocol stack

Until recently the protocol was a document, and every downstream system was configured by people
reading it. Three pieces are changing that.

- **ICH M11 (CeSHarP)** — the Clinical electronic Structured Harmonised Protocol: a guideline,
  a protocol template and a technical specification. ICH lists it as harmonised (Step 4, adopted
  November 2025), so regulators are now implementing it.
- **CDISC USDM** (Unified Study Definitions Model), developed with TransCelerate's Digital Data
  Flow initiative. It is a data model, controlled terminology and API for a study definition:
  arms, epochs, visits, the schedule of activities, eligibility criteria. Version 4.0 aimed at
  maximum alignment with ICH M11, but [CDISC notes](https://www.cdisc.org/ddf) that the current
  USDM rules are not fully conformant with the M11 technical specification, so check M11 output
  for gaps.
- **HL7 Vulcan's Clinical Trial Protocol guide** represents the protocol in FHIR. As of December
  2026 it is a ballot-stage continuous build, not a published standard.

What this allows: generate the EDC build, the SDTM trial-design domains and the registry entry
from one structured study definition. **CDISC 360i** is CDISC's programme to make that
end-to-end chain work in practice. Treat M11 and USDM as real and adoptable; treat full
automation from protocol to analysis as work in progress.

## What regulators accept for transport today

FDA requires study data in the formats listed in its
[Data Standards Catalog](https://www.fda.gov/industry/fda-data-standards-advisory-board/study-data-standards-resources),
with details in the Study Data Technical Conformance Guide. The transport file is **SAS XPORT
version 5 (XPT)**, a legacy format that FDA itself has been assessing for replacement since 2022.

**Dataset-JSON** is a **CDISC** standard (v1.1 published 5 December 2024), not an FDA format.
FDA ran a pilot with CDISC and PHUSE from September 2023 to April 2024 and, in April 2025,
published a request for comments on Dataset-JSON v1.1 as a possible long-term replacement for
XPT. As of December 2026 FDA's study data page still describes further testing. **XPT remains
required.** Build pipelines that can emit both, and do not submit Dataset-JSON in place of XPT
until the Catalog says you may.

A Dataset-JSON v1.1 file is one dataset: a header, column metadata and rows as arrays.

```json
{
  "datasetJSONCreationDateTime": "2026-12-03T10:15:00",
  "datasetJSONVersion": "1.1.0",
  "studyOID": "ABC-123",
  "metaDataVersionOID": "MDV.ABC-123.1",
  "itemGroupOID": "IG.LB",
  "records": 1,
  "name": "LB",
  "label": "Laboratory Test Results",
  "columns": [
    { "itemOID": "IT.LB.STUDYID",  "name": "STUDYID",  "label": "Study Identifier", "dataType": "string" },
    { "itemOID": "IT.LB.DOMAIN",   "name": "DOMAIN",   "label": "Domain Abbreviation", "dataType": "string" },
    { "itemOID": "IT.LB.USUBJID",  "name": "USUBJID",  "label": "Unique Subject Identifier", "dataType": "string" },
    { "itemOID": "IT.LB.LBSEQ",    "name": "LBSEQ",    "label": "Sequence Number", "dataType": "integer" },
    { "itemOID": "IT.LB.LBTESTCD", "name": "LBTESTCD", "label": "Lab Test Short Name", "dataType": "string" },
    { "itemOID": "IT.LB.LBTEST",   "name": "LBTEST",   "label": "Lab Test or Examination Name", "dataType": "string" },
    { "itemOID": "IT.LB.LBORRES",  "name": "LBORRES",  "label": "Result in Original Units", "dataType": "string" },
    { "itemOID": "IT.LB.LBORRESU", "name": "LBORRESU", "label": "Original Units", "dataType": "string" },
    { "itemOID": "IT.LB.LBDTC",    "name": "LBDTC",    "label": "Date/Time of Specimen Collection", "dataType": "string" }
  ],
  "rows": [ [ "ABC-123", "LB", "ABC-123-0042", 1, "GLUC", "Glucose", "5.4", "mmol/L", "2026-11-18T08:30" ] ]
}
```

**Safety reports travel separately, in a different standard.** Individual case safety reports
(ICSRs) go to FDA's Adverse Event Monitoring System as **ICH E2B(R3)** XML. FDA
[requires it](https://www.fda.gov/drugs/fda-adverse-event-monitoring-system-aems/fda-adverse-event-monitoring-system-aems-electronic-submissions)
from **1 April 2026** for IND safety reports that commercial sponsors send database-to-database
through the Electronic Submissions Gateway (ESG NextGen), and from **1 October 2026** for
postmarketing ICSRs sent through that gateway. A safety integration designed around E2B(R2)
or study datasets does not meet this.

## The FHIR bridge: what exists and what you still build

Using EHR data in a trial (eSource, EHR-to-EDC, real-world-data arms) needs a bridge from
[FHIR](./01-fhir.md) to CDISC. The **FHIR to CDISC Joint Mapping Implementation Guide** is the
shared starting point, and it is modest. Version 1.0.0 is a trial-use release from August 2021.
It covers seven domains (adverse events, concomitant medications, demographics, laboratory,
medical history, procedures, vital signs). It is descriptive: mapping tables from FHIR R4
elements to CDASH and SDTM variables, with no profiles and no executable transforms. You still
write, validate and maintain the pipeline.

**Worked example.** An EHR glucose result:

```json
{ "resourceType": "Observation", "status": "final",
  "code": { "coding": [ { "system": "http://loinc.org", "code": "14749-6" } ] },
  "subject": { "reference": "Patient/8842" },
  "effectiveDateTime": "2026-11-18T08:30:00-05:00",
  "valueQuantity": { "value": 5.4, "unit": "mmol/L", "system": "http://unitsofmeasure.org", "code": "mmol/L" } }
```

| SDTM LB variable | Value | Source and rule |
| --- | --- | --- |
| `STUDYID` | ABC-123 | Constant for the study |
| `DOMAIN` | LB | Constant for the domain |
| `USUBJID` | ABC-123-0042 | From the enrolment log, never the EHR patient id |
| `LBSEQ` | 1 | Assigned by the pipeline, unique within the subject in this domain |
| `LBTESTCD` / `LBTEST` | GLUC / Glucose | LOINC code translated to CDISC controlled terminology |
| `LBLOINC` | 14749-6 | `Observation.code`: serum or plasma glucose in moles per volume. A mg/dL result carries a different code, 2345-7 |
| `LBORRES` / `LBORRESU` | 5.4 / mmol/L | `valueQuantity`, as collected |
| `LBDTC` | 2026-11-18T08:30 | `effectiveDateTime` in ISO 8601, as local time at the collection site. The `-05:00` offset is dropped here; SDTM permits it, so set one rule for all sites, record it, and convert first if an EHR sends another time zone |

These are the values in the Dataset-JSON example above (which leaves out `LBLOINC`). The record is
abbreviated: expected variables such as `VISITNUM` and the standardized results (`LBSTRESC`,
`LBSTRESN`, `LBSTRESU`) are not shown. Treat this mapping as illustrative and check the IG's
laboratory table and the current SDTMIG for the full rules.

**Where it fails.**

- **Subject identity.** The EHR knows a patient; the trial knows a subject. The link lives in
  the site's enrolment log, and it must not flow back into the sponsor's systems as PHI.
- **Units and terminology.** One site reports mg/dL, another mmol/L. Standardized results need a
  conversion table per test, and local codes need a LOINC map first (see
  [terminologies](./03-terminologies.md)).
- **Visits.** SDTM expects planned visits. Routine care produces results at arbitrary times, so
  you need windowing rules agreed with the statistician before unblinding.
- **Status and corrections.** An EHR result can be amended after transfer. Decide whether the
  trial takes a snapshot or follows changes, and keep the audit trail either way.
- **Blinding.** A lab or drug-level result can reveal the treatment arm. Route such data so
  blinded roles never see it.
- **Completeness.** Absence of an adverse event in the EHR is not evidence that none occurred.

## Architecture implications

- **Decide the system of record per data type** and reconcile the rest: serious adverse events
  between EDC and the safety database, randomization between IRT and EDC.
- **Mid-study change is normal.** Protocol amendments change forms. Version the study build and
  keep data collected under each version interpretable.
- **GxP applies throughout.** Audit trails, validation and access control under
  [GxP & 21 CFR Part 11](../03-compliance/02-gxp-part11.md), and good clinical practice under
  ICH E6(R3). A cloud data platform that touches submission data is in scope.
- **Trade-off: standardize early or late.** Collecting in CDASH makes SDTM cheap and constrains
  form design. Mapping at the end keeps sites flexible and makes the mapping expensive and late.
- **Real-world data** has its own pattern; see [RWD/RWE](../05-data-platforms/02-rwd-rwe.md).

## Lab

Self-contained; no trial data needed.

1. Download the SDTM examples from the
   [CDISC Dataset-JSON repository](https://github.com/cdisc-org/DataExchange-DatasetJson) and
   open the LB dataset in JSON and XPT form. List three things the JSON carries that XPT cannot.
2. Take five laboratory `Observation` resources from any FHIR sandbox or
   [Synthea](https://github.com/synthetichealth/synthea) output and map them to LB rows using
   the table above. Record every decision you had to make that the mapping IG does not settle.
3. Add one result in different units and write the conversion rule for `LBSTRESN`.
4. State which of your steps would need a validated, audited implementation under Part 11.

## Design guidance

1. **Name the system of record for each data type**, and design reconciliations for the rest.
2. **Submit XPT; be ready for Dataset-JSON.** Watch the FDA Data Standards Catalog.
3. **Adopt M11 and USDM for new study definitions** where your tools support them.
4. **Use the FHIR-to-CDISC guide as a reference, not as a product.** Budget for the pipeline.
5. **Keep subject identity and blinding out of integration shortcuts.**
6. **Assume a CRO boundary** and write the data-transfer specification early.

## Check yourself

1. What does an EDC hold that a CTMS does not, and which system holds the blind?
2. Why are there separate standards for collection, tabulation and analysis?
3. Is Dataset-JSON an FDA format? What must a sponsor submit today?
4. How many domains does the FHIR to CDISC Joint Mapping IG cover, and what does it not provide?
5. In the worked example, where does `USUBJID` come from, and why not from `Observation.subject`?
6. What do ICH M11 and USDM make possible that a PDF protocol does not?

## Further reading

- [CDISC — standards overview](https://www.cdisc.org/standards) · [SDTMIG](https://www.cdisc.org/standards/foundational/sdtmig) · [Define-XML](https://www.cdisc.org/standards/data-exchange/define-xml) · [ODM](https://www.cdisc.org/standards/data-exchange/odm)
- [CDISC — Dataset-JSON](https://www.cdisc.org/standards/data-exchange/dataset-json) · [FDA request for comments on Dataset-JSON, 90 FR, 9 April 2025](https://www.govinfo.gov/content/pkg/FR-2025-04-09/html/2025-06051.htm)
- [FDA — study data standards resources (Catalog and Technical Conformance Guide)](https://www.fda.gov/industry/fda-data-standards-advisory-board/study-data-standards-resources)
- [ICH — M11 Clinical electronic Structured Harmonised Protocol](https://www.ich.org/page/multidisciplinary-guidelines) · [CDISC — USDM and Digital Data Flow](https://www.cdisc.org/ddf) · [CDISC 360i](https://www.cdisc.org/360i)
- [HL7 — FHIR to CDISC Joint Mapping IG](https://hl7.org/fhir/uv/cdisc-mapping/) · [HL7 Vulcan — Clinical Trial Protocol IG (continuous build)](https://build.fhir.org/ig/HL7/vulcan-udp-ig/)
- [FDA — E6(R3) Good Clinical Practice](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/e6r3-good-clinical-practice-gcp) · [FDA — electronic systems, records and signatures in clinical investigations](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/electronic-systems-electronic-records-and-electronic-signatures-clinical-investigations-questions) · [FDA — trials with decentralized elements](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/conducting-clinical-trials-decentralized-elements)
