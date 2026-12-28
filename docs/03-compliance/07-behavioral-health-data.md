# Behavioral health data architecture

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain what 42 CFR Part 2 protects, who is bound by it, and what the 2024 final rule changed.
- List the Part 2 restrictions that **survived** the 2024 rule and still need technical support.
- Decide whether to segment behavioral-health data, and tag it so recipients can honour the rules that remain.
- Design consent, redisclosure and breach handling for substance use disorder (SUD) records.

## Why behavioral health gets its own chapter

[HIPAA](./00-hipaa.md) covers PHI broadly. **42 CFR Part 2** adds protection for records of **substance use disorder** diagnosis, treatment or referral created by a *Part 2 program*: a federally assisted program, or a unit or practitioner, that holds itself out as providing SUD care. Its purpose is to stop treatment records being used against the people who seek treatment. Historically it required patient consent for nearly every disclosure, even between treating providers.

Two scoping points:

- Part 2 follows the **record's origin**. A general hospital's emergency department is usually not a Part 2 program, but its addiction-medicine unit can be. A treating provider outside Part 2 who writes down what a patient says about their SUD has not created a Part 2 record (§2.12(d)(2)(ii)).
- Mental-health data in general is not under Part 2. HIPAA gives one category special treatment, **psychotherapy notes**, which need a specific authorisation and are excluded from the patient's right of access (45 CFR 164.524(a)(1)). State mental-health laws often go further.

## The 2024 final rule: closer to HIPAA, not merged with it

HHS published the rule on 16 February 2024 (89 FR 12472), implementing the 2020 CARES Act. It took effect on 16 April 2024, with compliance required by **16 February 2026**. So the new model is now the operating baseline.

```mermaid
flowchart TB
  P["Part 2 program<br/>creates the SUD record"] -->|"single TPO consent<br/>plus the 2.32 notice"| R["Covered entity or<br/>business associate"]
  R -->|"HIPAA rules for treatment,<br/>payment and operations"| D["Further disclosure"]
  R -.->|"never without separate consent<br/>or a court order"| L["Proceedings against<br/>the patient"]
  P -->|"separate consent only"| N["SUD counseling notes"]
```

| Topic | Before | Now | Section |
| --- | --- | --- | --- |
| Consent for treatment, payment and operations (TPO) | Named recipient, often per disclosure | One written consent can cover all future TPO uses and disclosures, until revoked in writing | §2.31(a), §2.33(a)(2) |
| Redisclosure by a covered entity or business associate that received records under that consent | Barred without new consent | Allowed as HIPAA allows, **except** in proceedings against the patient | §2.33(b)(1) |
| Breach notification | Separate regime | HIPAA's Breach Notification Rule applies to Part 2 programs | §2.16(b) |
| Patient rights | Limited | Accounting of disclosures and the right to request restrictions | §2.25, §2.26 |
| Segmentation | Expected in practice | Not required of a Part 2 program, covered entity or business associate that received records under a single TPO consent | §2.12(d)(2)(i)(C) |

### What survived

The headline "Part 2 is now HIPAA" is wrong in ways that matter to a design. Three restrictions survived:

1. **The notice still travels with the data.** Every disclosure made with the patient's consent must carry a prescribed written statement that the record is protected by Part 2, plus a copy of the consent or a clear explanation of its scope (§2.32). An interface that sends Part 2 data without that notice is non-compliant.
2. **The bar on use against the patient binds everyone.** A Part 2 record cannot be used to investigate or charge the patient, or in civil, criminal, administrative or legislative proceedings against them, without the patient's specific consent or a court order. This applies to any person who obtains the record, however they obtained it (§2.12(d)(1)). A consent for legal proceedings cannot be combined with any other consent (§2.31(d)).
3. **Recipients outside HIPAA stay fully bound.** A lawful holder that is not a covered entity or business associate may redisclose only as the consent allows, or to its contractors under a written contract that passes on the Part 2 duties and the notice (§2.33(b)(3), (c)). Health information exchanges acting as intermediaries have extra consent rules (§2.31(a)(4)(ii)).

The rule also brought two new things that are easy to miss:

4. **SUD counseling notes need their own consent.** The rule created this category, parallel to psychotherapy notes. A consent for them can only be combined with another consent for SUD counseling notes, and treatment cannot be made conditional on it (§2.31(b)).
5. **A right to an accounting of disclosures, not yet enforceable.** The compliance date for §2.25 is tolled until HHS revises the HIPAA accounting rule at 45 CFR 164.528. Build the disclosure log now, because the look-back is three years.

Part 2 never restricted a patient's access to their own record (§2.23), so patient-access APIs do not need to hide SUD data from the patient.

### How a vendor receives the data

A software, cloud or billing vendor can receive a Part 2 program's records without patient consent as a **qualified service organization**. It agrees in writing (a QSOA) that it is fully bound by Part 2 when it handles the records and that, if necessary, it will resist efforts in judicial proceedings to obtain them except as Part 2 permits (§2.11). The exception covers only the information the vendor needs to provide its service (§2.12(c)(4)). Where the program is also a HIPAA covered entity, its business associate counts as a qualified service organization for PHI that is also a Part 2 record. Do not assume a standard BAA carries the Part 2 duties: put them in the contract.

## Do you still segment the data?

The regulation's sentence is narrow: a Part 2 program, covered entity or business associate that receives records **under a single TPO consent** is not required to segregate or segment them. That removes the mandate for the most common flow. It does not remove the need to **know which data is Part 2-derived**, because the proceedings bar, the notice and the counseling-notes rule all depend on it. Records received under a narrower consent, or held by a recipient outside HIPAA, keep their original limits.

So the design question is no longer "separate system or not" but "how is the data labelled, and what do the labels drive?"

| Option | When it fits | Cost |
| --- | --- | --- |
| Label only: security tags on resources, no access difference for treating clinicians | Single-state provider, TPO consent is the norm | Low; you still need legal-request and release-of-information workflows that read the tags |
| Label plus policy: tags drive role and purpose-of-use rules | Multi-state operation, stricter state law, mixed consent types | Moderate; needs a policy engine and break-glass |
| Physical separation | Rarely justified now | High; duplicate integration, and clinicians who cannot see SUD history in an emergency |

Over-segmentation has a clinical cost. A prescriber who cannot see that a patient is on methadone or buprenorphine may prescribe something that interacts with it. Any design that hides SUD data from treating clinicians needs an emergency access path with audit.

## Worked example: labelling a Part 2 record in FHIR

HL7's Data Segmentation for Privacy (DS4P) guidance uses security labels in `meta.security`. A diagnosis that originates in a Part 2 program can be tagged like this (FHIR R4):

```json
{
  "resourceType": "Condition",
  "id": "sud-dx-1",
  "meta": {
    "security": [
      { "system": "http://terminology.hl7.org/CodeSystem/v3-Confidentiality",
        "code": "R", "display": "restricted" },
      { "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
        "code": "SUD", "display": "substance use disorder information sensitivity" },
      { "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
        "code": "42CFRPart2", "display": "42 CFR Part2" }
    ]
  },
  "clinicalStatus": {
    "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/condition-clinical",
                  "code": "active" } ]
  },
  "code": {
    "coding": [ { "system": "http://hl7.org/fhir/sid/icd-10-cm",
                  "code": "F11.20", "display": "Opioid dependence, uncomplicated" } ]
  },
  "subject": { "reference": "Patient/123" }
}
```

The `42CFRPart2` policy code is the important one: it records the legal origin, which a diagnosis code alone cannot. With it, three behaviours become enforceable:

| Request | Decision | Why |
| --- | --- | --- |
| Treating clinician at a hospital that received the record under a TPO consent | Permit | §2.33(b)(1) |
| Outbound exchange to another provider for treatment | Permit, and attach the §2.32 notice | Notice accompanies each consented disclosure |
| Subpoena or law-enforcement request for the chart | Withhold the tagged resources and route to legal | §2.12(d)(1): consent or a Part 2 court order is required |
| Any request for a note tagged as an SUD counseling note | Deny unless a counseling-notes consent exists | §2.31(b) |

The failure to plan for is label loss: a transformation step (HL7 v2 conversion, a flattening ETL job, a data-warehouse load) that drops `meta.security`. Carry the label as a column in analytic tables and test for it.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise: a health system has one Part 2 clinic and an EHR shared with its general hospital. (1) Write the consent text elements you need for a single TPO consent, using §2.31(a) as a checklist. (2) List every outbound interface that could carry the clinic's data and state where the §2.32 notice is attached. (3) Describe how the release-of-information team handles a subpoena for a patient's full chart, and which labels make that possible.

## Design guidance

1. **Model consent as a first-class object**: what it covers (TPO, research, legal, counseling notes), who it names, when it expires, and whether it has been revoked. See [consent management architecture](./09-consent-management-architecture.md).
2. **Tag provenance at the source and never lose it.** Label Part 2-derived data when it is created or received, and carry the label through every copy.
3. **Use one breach process.** Part 2 programs follow the HIPAA Breach Notification Rule, so extend the existing runbook and do not build a second.
4. **Put a legal-process gate in front of release.** Requests tied to proceedings against a patient need a different path from routine TPO disclosure.
5. **Check state law.** Some states are stricter than the federal baseline for SUD and mental-health data. This is a per-state confirmation ([regional compliance](./05-regional-compliance.md)).
6. **Provide break-glass access** with audit, whatever segmentation choice you make. Where records are still under Part 2 limits, disclosure without consent in a bona fide medical emergency rests on §2.51: it goes to medical personnel only, to the extent needed. Immediately afterwards the program must record in the patient's record the recipient's name and facility affiliation, who made the disclosure, the date and time, and the nature of the emergency. Make these required fields in the break-glass workflow.
7. **Trade-off:** labels and policy add engineering and testing effort; no labels make the three surviving duties (the notice, the bar on use against the patient and the limits on recipients outside HIPAA) very hard to meet. Label-only is the minimum.

## Check yourself

1. Who creates a Part 2 record, and does a primary-care note mentioning a patient's alcohol use become one?
2. A hospital receives Part 2 records under a single TPO consent. May it redisclose them as HIPAA allows? Name the exception.
3. Which three Part 2 restrictions survived the 2024 rule?
4. What exactly does the regulation say about segmentation, and for whom?
5. Why must recipients still be able to identify Part 2-derived data if they need not segment it?
6. Why does hiding SUD data from treating clinicians create a safety risk?

## Further reading

- [42 CFR Part 2 (eCFR)](https://www.ecfr.gov/current/title-42/chapter-I/subchapter-A/part-2)
- [Federal Register: Confidentiality of SUD Patient Records final rule, 16 Feb 2024](https://www.federalregister.gov/documents/2024/02/16/2024-02544/confidentiality-of-substance-use-disorder-sud-patient-records)
- [42 CFR 2.51 — medical emergencies](https://www.ecfr.gov/current/title-42/section-2.51) · [2.11 — definitions, including qualified service organization](https://www.ecfr.gov/current/title-42/section-2.11)
- [HHS — 42 CFR Part 2 final rule fact sheet](https://www.hhs.gov/hipaa/for-professionals/regulatory-initiatives/fact-sheet-42-cfr-part-2-final-rule/index.html)
- [HL7 terminology: v3 ActCode (privacy policy and sensitivity codes)](https://terminology.hl7.org/CodeSystem-v3-ActCode.html)
- [HL7 — Data Segmentation for Privacy (DS4P)](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=354)
- [HIPAA](./00-hipaa.md) · [De-identification and consent](./04-deidentification-consent.md)
