# SDOH & health equity data

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why social determinants of health (SDOH) data is architecturally different from clinical data.
- Model a social need from screening to closed referral with the Gravity Project profiles, including the `Task` that closes the loop.
- Describe the data needed for health-equity analysis beyond SDOH screening: demographics, stratification and area-level indices.
- State how US federal policy on SDOH and equity data changed in 2025–26 and design so that the platform does not depend on any one incentive.

## Why SDOH doesn't fit the patterns built so far

Earlier chapters assume the source of truth is a clinical system. **Social determinants of
health** (housing instability, food insecurity, transportation barriers, interpersonal safety,
financial strain) are captured largely outside the EHR, by community health workers, social
workers and community-based organizations (CBOs) with their own systems and vocabularies. The
service that resolves the need is delivered by an organization that is usually not a health
care provider and often not covered by HIPAA. Federal documents since 2025 often use
"health-related social needs" or "upstream drivers of health" for the same thing.

```mermaid
flowchart TB
  SCR["Screening<br/>QuestionnaireResponse"] --> OBS["Observation<br/>coded answers and risk"]
  OBS --> CON["Condition<br/>health concern with Z-code"]
  CON --> GOAL["Goal"]
  CON --> SR["ServiceRequest<br/>the referral"]
  SR --> TASK["Task<br/>tracks fulfilment"]
  TASK --> CBO["Community organization<br/>or coordination platform"]
  CBO -->|"status updates"| TASK
  TASK -->|"output"| PROC["Procedure<br/>service delivered"]
  PROC -.-> GOAL
```

## The policy baseline, as of December 2026

The federal direction reversed in 2025. Standards kept advancing; federal payment and reporting
incentives were withdrawn.

| Area | What happened | Source |
| --- | --- | --- |
| USCDI | Four SDOH data elements (Assessment, Goals, Problems/Health Concerns, Interventions) have been in USCDI since v2 (2021) and are part of the v3 certification baseline | [USCDI](https://isp.healthit.gov/united-states-core-data-interoperability-uscdi) |
| Hospital quality reporting | The FY 2026 inpatient payment rule removed the *Screening for Social Drivers of Health*, *Screen Positive Rate* and *Hospital Commitment to Health Equity* measures, and the health equity adjustment in hospital value-based purchasing | [CMS FY 2026 IPPS fact sheet](https://www.cms.gov/newsroom/fact-sheets/fy-2026-hospital-inpatient-prospective-payment-system-ipps-long-term-care-hospital-prospective-0) |
| Physician payment | The CY 2026 fee schedule kept HCPCS G0136 but rewrote it from an SDOH risk assessment to an assessment of physical activity and nutrition, and replaced "social determinants of health" with "upstream drivers" in related code descriptors | [CY 2026 PFS final rule](https://www.govinfo.gov/content/pkg/FR-2025-11-05/html/2025-19787.htm) |
| Medicaid | On 4 March 2025 CMS rescinded its 2023 and 2024 bulletins on covering health-related social needs. New state requests are reviewed case by case | [CMCS bulletin](https://www.medicaid.gov/federal-policy-guidance/downloads/cib03042025.pdf) |
| Medicare Advantage | For 2027 Star Ratings CMS did not implement the Excellent Health Outcomes for All reward (formerly the Health Equity Index) and removed several plan health-equity requirements | [CY 2027 MA final rule fact sheet](https://www.cms.gov/newsroom/fact-sheets/contract-year-2027-Medicare-advantage-part-d-final-rule) |
| HEDIS | NCQA's Social Need Screening and Intervention measure (SNS-E) continues: six rates covering screening and intervention for food, housing and transportation. NCQA removed G0136 from it after the fee schedule change | [NCQA](https://www.ncqa.org/blog/social-need-screening-and-intervention-whats-changing/) |
| Demographic data in certified health IT | ONC is not enforcing the USCDI v3 sexual orientation and gender identity elements, and accepts male/female only for sex (enforcement discretion notice, March 2025) | [ONC notices](https://healthit.gov/certification-health-it/enforcement-discretion-notices/) |
| Privacy | The HIPAA Privacy Rule final rule of 19 Nov 2026 clarifies that covered entities may disclose PHI to social services agencies and CBOs for an individual's care coordination and case management (effective 19 Jan 2027, compliance 19 Jul 2027) | [91 FR 74848](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23429.htm) |

**What this means for design.** The business case now comes from state Medicaid programs, health
plans, NCQA measures, accreditation and an organization's own population-health goals, and
these differ by state and contract. Build to the standards, which are stable, and keep the
reporting layer configurable. Do not hard-wire a workflow to a billing code.

## The Gravity Project and its implementation guide

The **Gravity Project** is the HL7 FHIR accelerator for social-needs data. It curates value sets
by domain (food insecurity, housing instability, homelessness, transportation insecurity,
financial insecurity and others) and publishes the **SDOH Clinical Care** implementation guide.
Version 3.0.0 was published in September 2026 and is built on FHIR R4 and US Core.

Use a recognized screening instrument so that questions and answers already have LOINC codes:

| Instrument | LOINC panel | Notes |
| --- | --- | --- |
| **PRAPARE** (Protocol for Responding to and Assessing Patients' Assets, Risks, and Experiences) | 93025-5 | Designed for community health centres |
| **AHC HRSN** (Accountable Health Communities Health-Related Social Needs screening tool) | 96777-8 | Developed by CMS for the AHC model |
| **Hunger Vital Sign** | 88121-9 | Two questions for food insecurity; often embedded in longer screens |

## FHIR resources for a social need

The IG profiles existing resources.

| Resource (Gravity profile) | Role |
| --- | --- |
| `QuestionnaireResponse` | The completed screening instrument |
| `Observation` (Screening Response) | Each coded answer and the derived risk |
| `Condition` (SDOHCC Condition) | The identified need as a health concern, coded with SNOMED CT and an ICD-10-CM Z-code (Z55–Z65) |
| `Goal` | What the patient and care team agree to aim for |
| `ServiceRequest` | The referral |
| **`Task` (Task for Referral Management)** | The request to fulfil the referral, and the record of its status. **This is what closes the loop** |
| `Procedure` | The service actually delivered, returned as the Task's output |
| `Consent` | The patient's agreement to share information with the receiving organization |

`Goal` records the intended outcome. It does not tell you whether the food pantry ever saw the
patient. `Task` does: it has the `ServiceRequest` as its `focus`, moves through statuses such as
requested, accepted, completed or rejected, and carries the result in `output`.

### Worked example: food insecurity, screen to closed loop

Abbreviated instances, adapted from the IG's examples.

```json
{ "resourceType": "Observation", "id": "hvs-risk", "status": "final",
  "category": [
    { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "survey" } ] },
    { "coding": [ { "system": "http://hl7.org/fhir/us/core/CodeSystem/us-core-category", "code": "sdoh" } ] } ],
  "effectiveDateTime": "2026-11-18",
  "code": { "coding": [ { "system": "http://loinc.org", "code": "88124-3", "display": "Food insecurity risk [HVS]" } ] },
  "subject": { "reference": "Patient/p1" },
  "valueCodeableConcept": { "coding": [ { "system": "http://loinc.org", "code": "LA19952-3", "display": "At risk" } ] } }
```

```json
{ "resourceType": "Condition", "id": "food-insecurity",
  "category": [ { "coding": [ { "system": "http://hl7.org/fhir/us/core/CodeSystem/condition-category", "code": "health-concern" } ] } ],
  "code": { "coding": [
    { "system": "http://snomed.info/sct", "code": "733423003", "display": "Food insecurity" },
    { "system": "http://hl7.org/fhir/sid/icd-10-cm", "code": "Z59.41", "display": "Food insecurity" } ] },
  "subject": { "reference": "Patient/p1" },
  "evidence": [ { "detail": [ { "reference": "Observation/hvs-risk" } ] } ] }
```

```json
{ "resourceType": "ServiceRequest", "id": "food-pantry-referral", "status": "active", "intent": "order",
  "code": { "coding": [ { "system": "http://snomed.info/sct", "code": "467771000124109",
            "display": "Assistance with application for food pantry program" } ] },
  "subject": { "reference": "Patient/p1" },
  "reasonReference": [ { "reference": "Condition/food-insecurity" } ] }
```

```json
{ "resourceType": "Task", "id": "referral-task",
  "meta": { "profile": [ "http://hl7.org/fhir/us/sdoh-clinicalcare/StructureDefinition/SDOHCC-TaskForReferralManagement" ] },
  "status": "completed", "intent": "order",
  "code": { "coding": [ { "system": "http://hl7.org/fhir/CodeSystem/task-code", "code": "fulfill" } ] },
  "focus": { "reference": "ServiceRequest/food-pantry-referral" },
  "for": { "reference": "Patient/p1" },
  "owner": { "reference": "Organization/coordination-platform" },
  "output": [ { "type": { "coding": [ {
      "system": "http://hl7.org/fhir/us/sdoh-clinicalcare/CodeSystem/SDOHCC-CodeSystemTemporaryCodes",
      "code": "resulting-activity" } ] },
    "valueReference": { "reference": "Procedure/food-pantry-assistance" } } ] }
```

```json
{ "resourceType": "Procedure", "id": "food-pantry-assistance", "status": "completed",
  "basedOn": [ { "reference": "ServiceRequest/food-pantry-referral" } ],
  "code": { "coding": [ { "system": "http://snomed.info/sct", "code": "467771000124109",
            "display": "Assistance with application for food pantry program" } ] },
  "subject": { "reference": "Patient/p1" } }
```

Other Z-codes you will see: Z59.00–Z59.02 (homelessness, unspecified, sheltered, unsheltered),
Z59.82 (transportation insecurity), Z59.86x (financial insecurity). Z-codes are under-used on
claims because they rarely affect payment, so absence of a Z-code is not evidence of absence of
need. Do not use claims Z-codes as your prevalence estimate.

## Closed-loop referral architecture

The IG defines four referral patterns:

| Pattern | Who has a FHIR server | When it fits |
| --- | --- | --- |
| **Direct** | Provider and CBO | Rare: few CBOs run FHIR servers |
| **Direct light** | Provider only; the CBO uses an app against the provider's API | Small CBO with a web or mobile tool |
| **Indirect** | Provider, coordination platform and CBO | A regional referral network |
| **Indirect light** | Provider and coordination platform; the CBO uses the platform's app | The most common real-world shape |

A **coordination platform** is the intermediary that maintains the resource directory, routes
referrals and reports status. Commercial examples include Unite Us and findhelp; some states and
HIEs run their own. In each pattern the source posts a `Task`, the receiver updates its status,
and the source learns of changes by subscription notification or by polling.

**Failure modes and trade-offs.**

- **The loop does not close.** The CBO has no capacity or no staff time to update status. Design
  for "no response after N days" as a normal state with an owner, not an error.
- **The directory rots.** Programme eligibility, hours and capacity change weekly. A referral to
  a closed programme is worse than none. Ask coordination platforms to exchange directory data
  in Open Referral's [Human Services Data Specification (HSDS)](https://github.com/openreferral/specification),
  so it is not locked into one platform.
- **Screening without capacity to respond.** Asking about needs that nobody can address harms
  trust. Decide what you can act on before you screen at scale.
- **Vendor lock-in.** If referrals live only in a platform's proprietary model, you cannot
  change platforms or measure outcomes. Require the Gravity profiles in the contract.
- **Duplicate screening.** A patient is asked the same questions by the clinic, the plan and
  the hospital. Share results, with consent, instead of re-asking.

## Privacy: sharing with organizations outside HIPAA

Housing, income and safety information is sensitive, and the recipient may not be a covered
entity. The 2026 HIPAA final rule makes the permission to disclose for an individual's care
coordination and case management explicit. That settles whether a covered entity *may* share.
It does not make the CBO subject to HIPAA once it holds the data, and it does not displace
stricter rules such as 42 CFR Part 2 or state law. So:

- record a `Consent` naming the receiving organization, as the IG's referral flow does, and
  model it as described in [consent management architecture](../03-compliance/09-consent-management-architecture.md);
- send the minimum the service needs, which is rarely the chart;
- put data-use terms in the agreement with the platform and CBOs;
- treat interpersonal-safety answers as a separate, more restricted class.

## Health-equity data beyond screening

Screening tells you about needs. Equity analysis asks whether care and outcomes differ between
groups, and needs different data.

- **Demographics.** Race, ethnicity, preferred language, disability status, sex, and in many
  systems sexual orientation and gender identity. Capture them by self-report, store the source
  and date, and keep "declined" distinct from "unknown". OMB's March 2024 revision of its race
  and ethnicity standard moved to one combined question with a Middle Eastern or North African
  category, with a federal agency deadline in March 2029, so expect two category schemes in the
  same dataset for years. Map explicitly and keep the original response.
- **Stratification.** Report quality measures by group, not only overall. Small groups produce
  unstable rates and re-identification risk: set a minimum cell size and suppress below it.
- **Area-level indices.** The Area Deprivation Index and the CDC/ATSDR Social Vulnerability
  Index attach neighbourhood context by geocoding an address to a census unit. They are cheap
  and complete, and they describe places, not people. Do not use them to decide an individual's
  eligibility.
- **Missing data is not random.** People with unstable housing or less contact with care have
  less complete records and poorer [identity matching](./13-patient-provider-identity.md). An
  analysis that drops incomplete records drops the people it was meant to study.
- **Models.** Any predictive model trained on utilization inherits access gaps. See
  [informatics ethics](../03-compliance/10-informatics-ethics.md).

## Lab

Self-contained, with synthetic data.

1. Using the JSON instances above, add a `Patient` (`p1`) and an `Organization`
   (`coordination-platform`), build a FHIR transaction Bundle and validate it against the SDOH
   Clinical Care package with the HL7 validator. The instances are abbreviated, so expect
   errors for further required elements; add them and note what each profile demands.
2. Write the search a referring system would poll to find its open referral tasks:
   `GET [base]/Task?status=requested,accepted,in-progress&code=fulfill`. Decide the polling
   interval and what happens after 14 days without change.
3. From [Synthea](https://github.com/synthetichealth/synthea) patients, compute one quality
   measure stratified by a demographic field. Apply a minimum cell size (for example 11) and note
   which strata disappear.
4. List which fields of the chart you would send to a food pantry and which you would not.

## Design guidance

1. **Build to the Gravity profiles and LOINC-coded instruments**, not to a billing code or one
   programme's report.
2. **Model the referral as `ServiceRequest` plus `Task`**, and treat "no response" as a state.
3. **Record consent per receiving organization** and send the minimum.
4. **Treat the CBO integration as its own project**, and the resource directory as a product
   that needs an owner.
5. **Keep Z-codes, but do not use them alone to measure need.**
6. **Capture demographics by self-report with source and date**, and plan for changing category
   schemes.
7. **Stratify with cell-size rules**, and use area indices for context only.

## Check yourself

1. Which resource closes the referral loop in the Gravity IG, and what do its `focus` and
   `output` hold?
2. Why is `Goal` not enough to know whether a referral was fulfilled?
3. Name two federal SDOH incentives that were removed or rewritten in 2025–26, and one measure
   or standard that continued.
4. What is the difference between the direct-light and indirect-light referral patterns?
5. What did the 2026 HIPAA final rule clarify about disclosures to CBOs, and what does it not
   change?
6. Why should an area-level index not be used to decide an individual's eligibility?

## Further reading

- [HL7 — SDOH Clinical Care implementation guide](https://hl7.org/fhir/us/sdoh-clinicalcare/) · [Task for Referral Management profile](https://hl7.org/fhir/us/sdoh-clinicalcare/en/StructureDefinition-SDOHCC-TaskForReferralManagement.html) · [Referral workflow](https://hl7.org/fhir/us/sdoh-clinicalcare/en/referral_workflow.html)
- [The Gravity Project](https://thegravityproject.net/) · [PRAPARE](https://prapare.org/) · [CMS — Accountable Health Communities model and screening tool](https://www.cms.gov/priorities/innovation/innovation-models/ahcm)
- [CMS — FY 2026 IPPS final rule fact sheet](https://www.cms.gov/newsroom/fact-sheets/fy-2026-hospital-inpatient-prospective-payment-system-ipps-long-term-care-hospital-prospective-0) · [CY 2026 physician fee schedule final rule](https://www.govinfo.gov/content/pkg/FR-2025-11-05/html/2025-19787.htm)
- [HIPAA Privacy Rule final rule, 91 FR 74848](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23429.htm) · [OMB — 2024 revision of Statistical Policy Directive 15](https://www.govinfo.gov/content/pkg/FR-2024-03-29/html/2024-06469.htm)
- [Neighborhood Atlas — Area Deprivation Index](https://www.neighborhoodatlas.medicine.wisc.edu/) · [CDC/ATSDR — Social Vulnerability Index](https://www.atsdr.cdc.gov/place-health/php/svi/index.html)
- [USCDI, information blocking & TEFCA](./16-uscdi-tefca-labs.md) · [Payer data & value-based care](./11-payer-value-based-care.md)
