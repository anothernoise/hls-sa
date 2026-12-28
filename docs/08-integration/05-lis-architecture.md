# Laboratory Information System (LIS) architecture

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish a clinical LIS from a research LIMS and pick the right regulatory lens for each.
- Design the order-to-result lifecycle across the EHR, LIS, middleware and instruments, and read a result message.
- Explain what LOINC, UCUM and SNOMED CT each code in a laboratory result.
- Treat CLIA report, retention and critical-value requirements as architecture requirements.

## Why labs need their own architecture chapter

The other integration chapters treat the EHR as the hub. A large share of clinical data
(chemistry, haematology, microbiology, pathology) is produced and first validated in a
**laboratory information system**, a separate system with its own workflow, its own wire
protocols and its own regulator. Lab results are also the data most often reused downstream:
in analytics, in [OMOP](../02-interoperability/04-omop-cdm.md) research datasets, in quality
measures and in public-health reporting. Errors introduced at the lab boundary travel far.

## LIS vs LIMS: same acronym family, different regulatory world

- **LIS (Laboratory Information System)** runs a **clinical diagnostic lab** that tests patient
  specimens for care decisions. In the US it operates under **CLIA** (42 CFR Part 493), and the
  lab is usually accredited by **CAP** or another approved body. Results return to the EHR and
  affect treatment.
- **LIMS (Laboratory Information Management System)** runs a **research or manufacturing** lab
  (pharma R&D, quality control). It falls under [GxP and 21 CFR Part 11](../03-compliance/02-gxp-part11.md)
  data-integrity rules, and its outputs feed a study or a batch record, not a chart.

The shape of the problem is the same: order, track a specimen, run an instrument, capture a
result. The regulator, the consumer of the result and the consequence of an error differ.
Confirm which world you are in before applying either compliance chapter. A single
organization can be in both: a hospital lab that also runs research assays, or a
clinical-trial central lab.

## The order-to-result lifecycle

```mermaid
flowchart TB
  EHR["EHR"] -->|"HL7v2 order<br/>ORM or OML"| LIS["LIS"]
  LIS --> Acc["Accessioning<br/>specimen ID, barcode label"]
  Acc --> Mid["Middleware<br/>QC rules, autoverification"]
  Mid <-->|"CLSI LIS02, IHE LAW<br/>or vendor protocol"| Instr["Analyzers"]
  Mid --> Verify["Result verification<br/>automatic or manual release"]
  Verify -->|"HL7v2 ORU, or FHIR<br/>DiagnosticReport and Observation"| EHR
  Verify -.->|"critical value"| Alert["Critical-value call<br/>with acknowledgement"]
  Verify -.->|"reportable result"| PH["Public health<br/>electronic lab reporting"]
```

1. **Order.** The EHR sends an [HL7v2](../02-interoperability/00-hl7v2.md) order: `ORM^O01` in
   older interfaces, `OML^O21` in newer ones. A FHIR `ServiceRequest` is possible but still
   uncommon for hospital lab ordering.
2. **Accessioning.** The LIS assigns an accession (specimen) identifier and prints a barcode
   label. Every instrument and result downstream refers to that identifier. The EHR's order
   number is the *placer* number; the LIS's is the *filler* number. Keep both.
3. **Analysis.** The specimen runs on one or more analyzers. A lab runs many analyzer models,
   and each needs a bidirectional interface: the instrument asks what to run for this barcode
   and returns results.
4. **Middleware.** Many labs put a dedicated layer between instruments and the LIS. It applies
   quality-control rules to control samples (Westgard rules are the common family) and
   **autoverification** rules to patient results: range checks, instrument flags, and delta
   checks against the patient's previous result. Results that pass release without a
   technologist; the rest queue for review. CLSI's AUTO10 guideline covers how to design and
   validate these rules. Most day-to-day result-quality logic lives here, not in the LIS core.
5. **Result.** Released to the EHR as `ORU^R01` or as a FHIR `DiagnosticReport` with
   `Observation` resources.

## Coding a result: three terminologies, three jobs

A result is only reusable if each part is coded with the right system (see
[terminologies](../02-interoperability/03-terminologies.md)):

- **[LOINC](../02-interoperability/03-terminologies.md) identifies the test**: what was
  measured, in what specimen, on what scale. It does not code units.
- **UCUM codes the unit of measure** for quantitative results (`mmol/L`, `mg/dL`, `10*3/uL`).
  FHIR's `Quantity` and US Core's laboratory profile expect it.
- **SNOMED CT codes coded answers**: organisms, "detected" or "not detected", specimen types.

### Worked example: a critical potassium result

```
MSH|^~\&|LIS|GENLAB|EHR|GENHOSP|20261221091500||ORU^R01^ORU_R01|LAB000123|P|2.5.1
PID|1||123456^^^GENHOSP^MR||DOE^JANE^Q||19650412|F
ORC|RE|ORD7788^EHR|ACC2026-004512^LIS
OBR|1|ORD7788^EHR|ACC2026-004512^LIS|2823-3^Potassium [Moles/volume] in Serum or Plasma^LN|||20261221084000|||||||||||||||20261221091500|||F
OBX|1|NM|2823-3^Potassium [Moles/volume] in Serum or Plasma^LN||2.4|mmol/L^mmol/L^UCUM|3.5-5.1|LL|||F|||20261221084000|||||||||GENLAB Clinical Laboratory^^^^^CLIA&2.16.840.1.113883.4.7&ISO^XX^^^00D0000000|100 Main Street^^Springfield^NY^12345|1112223333^LEE^ALEX^^^^^^NPI
SPM|1|^ACC2026-004512&LIS||119364003^Serum specimen^SCT|||||||||||||20261221084000
```

Reading the OBX segment: OBX-2 `NM` says the value is numeric; OBX-3 carries the LOINC code;
OBX-5 the value; OBX-6 the unit, with UCUM named as the coding system; OBX-7 the reference
range (set by the performing lab, illustrative here); OBX-8 the abnormal flag, where `LL`
means below the lower panic limit; OBX-11 `F` means final; OBX-14 is when the observation was
made, which for a lab test is the specimen collection time, not the time the message was sent
(MSH-7). OBX-23 to OBX-25 give the performing laboratory's name, address and medical director
(the values here are invented). `SPM` describes the specimen: its type in SPM-4 and collection
time in SPM-17. OBR-2 and OBR-3 carry the placer and filler order numbers, OBR-22 the report
time and OBR-25 the status of the report as a whole (`F`, final).

The same result in FHIR:

```json
{
  "resourceType": "Observation",
  "status": "final",
  "category": [{ "coding": [{
    "system": "http://terminology.hl7.org/CodeSystem/observation-category",
    "code": "laboratory" }] }],
  "code": { "coding": [{ "system": "http://loinc.org", "code": "2823-3",
    "display": "Potassium [Moles/volume] in Serum or Plasma" }] },
  "subject": { "reference": "Patient/123456" },
  "effectiveDateTime": "2026-12-21T08:40:00-05:00",
  "issued": "2026-12-21T09:15:00-05:00",
  "performer": [{ "reference": "Organization/genlab",
    "display": "GENLAB Clinical Laboratory" }],
  "specimen": { "reference": "Specimen/ACC2026-004512" },
  "valueQuantity": { "value": 2.4, "unit": "mmol/L",
    "system": "http://unitsofmeasure.org", "code": "mmol/L" },
  "interpretation": [{ "coding": [{
    "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
    "code": "LL" }] }],
  "referenceRange": [{
    "low":  { "value": 3.5, "unit": "mmol/L", "system": "http://unitsofmeasure.org", "code": "mmol/L" },
    "high": { "value": 5.1, "unit": "mmol/L", "system": "http://unitsofmeasure.org", "code": "mmol/L" } }]
}
```

The referenced `Organization` must carry the laboratory's address and the `Specimen` its type.

Two mapping traps sit in this example. Many LIS installations still send a local test code and
a free-text unit; the mapping to LOINC and UCUM has to be built and maintained per lab, and
the choice of LOINC code depends on specimen and unit (potassium in serum is not potassium in
urine). And a corrected result arrives as a new message with OBX-11 `C`; a consumer that
appends instead of replacing shows two potassium values for one specimen.

## Instrument interfacing: more than one protocol world

- **HL7v2** is the standard at the LIS-to-EHR boundary.
- **CLSI LIS02** (the record format that began as an ASTM standard; older documents call it
  "ASTM") and vendor-specific serial or TCP protocols remain common between instruments and
  the LIS or middleware.
- **IHE Laboratory Analytical Workflow (LAW)** is the newer profile for that boundary, based
  on HL7 v2.5.1 messages between an analyzer and an analyzer manager, intended to make
  instrument connections closer to plug-and-play.

Budget interface work **per instrument family**. Replacing an analyzer is a new integration,
with validation, unless the middleware already has a driver for that model.

## Reference-lab send-outs

Tests the lab does not run go to a reference laboratory, often over a separate order and result
interface between the two systems. CLIA has specific duties for this (42 CFR 493.1291(i)): the
referring lab must not revise results or information directly related to their interpretation,
must retain or be able to produce an exact duplicate of each testing lab's report, and must tell
the ordering person the name and address of each laboratory location that performed a test. So
the inbound mapping has to keep interpretive text intact and carry the reference lab as
performer through to the EHR. For the structure of result messages, start from the HL7 v2.5.1
[Laboratory Results Interface (LRI)](https://lhncbc.nlm.nih.gov/LHC-publications/pubs/HL7Version251ImplementationGuideLabResultsInterfaceLRIRelease1STURelease4.html)
implementation guide.

## Compliance: CLIA, CAP and what they demand of the system

- **CLIA** is the federal floor for any US laboratory testing human specimens, administered by
  CMS. Several of its rules are system requirements:
  - The lab must have a system that sends results accurately and reliably from the point of
    entry to the final report destination (42 CFR 493.1291(a)). That makes the LIS-to-EHR
    interface part of the regulated process: labs verify that results display correctly in
    the receiving system, and an interface change needs re-validation.
  - The report must identify the patient, the performing laboratory's name and address, the
    report date, the test, the specimen source where appropriate, and the result with units
    or interpretation (493.1291(c)). A FHIR or HL7v2 mapping that drops the performing lab
    breaks this.
  - Corrected reports must be issued promptly, and the lab must keep both the original and the
    corrected report (493.1291(k)).
  - Test reports must be retrievable for at least 2 years, pathology reports for at least 10
    (493.1105). State law and accreditation standards can be longer.
- **CAP accreditation** is voluntary in law but widely held, and its checklists go beyond the
  CLIA minimum. Ask the lab which accreditation requirements apply to the LIS and its
  interfaces before changing either.
- **Laboratory-developed tests.** The FDA's May 2024 rule that would have regulated them as
  devices was vacated by a federal court on 31 March 2025, and the FDA restored the earlier
  regulation text in September 2025. As of December 2026 such tests remain under CLIA
  oversight; check the FDA page before relying on this.
- **The audit trail** (who ordered, resulted, verified, corrected and released, and when) is
  the common evidence for CLIA, CAP and [HIPAA](../03-compliance/00-hipaa.md).

## Critical values: an acknowledged alerting path

CLIA requires the laboratory to **immediately alert** the requester, and where applicable the
person responsible for using the result, when a result indicates an imminently
life-threatening condition or a panic or alert value (42 CFR 493.1291(g)). Architecturally
this is a workflow with a recorded acknowledgement (who was told, by whom, when, and that they
confirmed the value), not a message delivered to an inbox. It has the same tension as
[alert fatigue](./04-realtime-streaming-analytics.md): each added "critical" threshold
dilutes the rest, so the list of critical values is a governed clinical policy, not an
integration setting. Design the escalation path for the case where the ordering clinician
cannot be reached.

## What breaks

- **Unit and code drift.** An analyzer or reagent change alters units or reference ranges; an
  unchanged mapping then silently mislabels results. Version mappings and re-validate on every
  instrument change.
- **Orphan results.** A result whose order or patient cannot be matched (relabelled specimen,
  merged patient) must go to a work queue, never be dropped.
- **Corrections and add-ons** handled as new results, as described above.
- **LIS or interface downtime.** Labs keep running on instruments; results are phoned or
  printed and back-entered. Plan the reconciliation.
- **Microbiology and pathology** do not fit the single-number model: cultures report
  organisms and susceptibilities in nested results, and pathology is narrative. Test these
  explicitly; chemistry-only testing hides the hard cases.

## Lab

No lab repository covers this chapter. A self-contained exercise:

1. Take the ORU message above and change it to a corrected result of 3.9 mmol/L. Which fields
   change, and what must the receiving system do with the earlier value?
2. Write the mapping-table row (local test code, LOINC, local unit, UCUM, effective dates) that
   would produce the OBX-3 and OBX-6 values, and say who approves a change to it.

## Design guidance

1. **Decide LIS vs LIMS first.** It selects the compliance regime and the consumer of the output.
2. **Treat middleware as first-class.** Autoverification rules determine result quality and turnaround time, and they need validation and change control.
3. **Budget integration per instrument family**, and re-validate on every instrument or interface change.
4. **Code at the source:** LOINC for the test, UCUM for the unit, SNOMED CT for coded answers, so that downstream consumers do not maintain per-lab mapping tables.
5. **Carry the performing lab, collection time and result status end to end.**
6. **Make critical-value notification an acknowledged, auditable workflow.**

## Check yourself

1. A hospital lab and a pharma quality-control lab both ask for "a LIMS". What question decides which regulatory regime applies?
2. In a quantitative lab result, what does LOINC code and what does UCUM code?
3. In the worked ORU message, which field tells you the result is below the panic limit, and which tells you when the specimen was collected?
4. Which CLIA provision makes the LIS-to-EHR interface part of the regulated process, and what does it require for corrected reports?
5. Why must a critical-value alert be acknowledged and not merely delivered?

## Further reading

- [42 CFR Part 493](https://www.ecfr.gov/current/title-42/part-493) (CLIA regulations) · [CLIA at CMS](https://www.cms.gov/medicare/quality/clinical-laboratory-improvement-amendments) · [CAP accreditation](https://www.cap.org/laboratory-quality-solutions/accreditation/)
- [US Core Laboratory Result Observation profile](https://hl7.org/fhir/us/core/StructureDefinition-us-core-observation-lab.html) · [UCUM](https://ucum.org/) · [FHIR common UCUM units](https://hl7.org/fhir/R4/valueset-ucum-common.html)
- [CLSI LIS02](https://clsi.org/shop/standards/lis02/) · [CLSI AUTO10 (autoverification)](https://clsi.org/shop/standards/auto10/) · [IHE Laboratory Analytical Workflow](https://wiki.ihe.net/index.php/Laboratory_Analytical_Workflow)
- [FDA: laboratory developed tests](https://www.fda.gov/medical-devices/in-vitro-diagnostics/laboratory-developed-tests)
- [HL7v2 messaging](../02-interoperability/00-hl7v2.md) · [Clinical terminologies](../02-interoperability/03-terminologies.md) · [GxP & 21 CFR Part 11](../03-compliance/02-gxp-part11.md)
