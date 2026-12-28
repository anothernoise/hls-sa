# FHIR profiles & regulation: US & Canada

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why base FHIR is not enough and what profiles and implementation guides add.
- State which standard versions are mandated in the US today, which are voluntary, and which changes are pending.
- Contrast the US and Canadian regulatory paths and profile sets.
- Validate a resource against a named profile version and read the result.

## Base FHIR is a starting point, not a contract

A bare [FHIR](./01-fhir.md) resource can hold almost anything in almost any shape, so two "FHIR-compliant" systems can still fail to interoperate. **Implementation guides (IGs)** close the gap by publishing **profiles**: constraints on a resource for a jurisdiction or use case. Three kinds of constraint matter most:

- **Cardinality**: which elements must be present.
- **Terminology bindings**: which code systems and value sets are allowed, and how strictly.
- **Must Support**: elements a server must be able to return and a client must be able to process when the data exists. It is not the same as "required".

Profiles also use **slicing** (splitting a repeating element into named parts with their own rules, such as the systolic and diastolic components of a blood pressure), **fixed or pattern values** (a code or category that must be present) and **invariants** (FHIRPath rules across elements, such as "a name needs a family or given name, or a reason it is absent"). Authors commonly write them in FHIR Shorthand (FSH), compile it with SUSHI and publish the guide with the HL7 IG Publisher.

Which IG you conform to depends on where you operate and who regulates you. The useful question is never "do you support FHIR?" but "which IG, which version, and who requires it?"

```mermaid
flowchart TB
  Base["Base FHIR R4<br/>(flexible)"] --> US["US: US Core<br/>(implements USCDI)"]
  Base --> CA["Canada: CA Baseline, CA Core+<br/>and PS-CA"]
  US --> USreg["Federal rules<br/>(ONC certification, CMS payer rules)"]
  CA --> CAreg["Pan-Canadian coordination<br/>and provincial rules"]
```

### Worked example: valid FHIR, invalid US Core

This resource passes base FHIR R4 validation:

```json
{
  "resourceType": "Patient",
  "id": "example-1",
  "birthDate": "1980-12-05"
}
```

Against the US Core 6.1.0 Patient profile it fails three times, because that profile requires at least one `identifier` (each with `system` and `value`), at least one `name` (with a family or given name, or a data-absent reason) and a `gender`. Elements such as `telecom`, `birthDate`, `address` and `communication.language` are Must Support but not mandatory. You can reproduce the result with the HL7 validator:

```bash
java -jar validator_cli.jar patient.json -version 4.0.1 \
  -ig hl7.fhir.us.core#6.1.0 \
  -profile http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient
```

Change `#6.1.0` to another release and the same file can pass or fail differently. That is why a version number belongs in every interface agreement.

## The version-and-mandate baseline (as of December 2026)

Every row here moves. Re-check the linked source before you put a version in a contract.

| Area | State | Source |
| --- | --- | --- |
| **Mandated for certified health IT (ONC)** | FHIR 4.0.1; USCDI v3; US Core 6.1.0; SMART App Launch 2.0.0; Bulk Data Access 1.0.0 with group export; OpenID Connect Core 1.0. USCDI v1, US Core 3.1.1 and SMART 1.0.0 expired on 1 January 2026. | [45 CFR 170.213](https://www.ecfr.gov/current/title-45/section-170.213), [170.215](https://www.ecfr.gov/current/title-45/section-170.215) |
| **Voluntary through SVAP** | USCDI v6, US Core 9.0.0 and C-CDA 5.0.0, approved 30 June 2026 and usable from 29 August 2026. Earlier cycles approved SMART App Launch 2.2.0 and Bulk Data 2.0.0. | [ONC SVAP page](https://healthit.gov/certification-health-it/certification-criteria/standards-version-advancement-process-svap/) |
| **Published, not required** | USCDI v7 (23 July 2026); US Core 10.0.0 ballot, which enables v7 (27 November 2026). | [ONC Standards Bulletin 2026-2](https://healthit.gov/standards-and-technology/onc-standards-bulletin/onc-standards-bulletin-2026-2/), [US Core history](https://hl7.org/fhir/us/core/history.html) |
| **HTI-5 final rule** | Published 28 October 2026, effective 28 December 2026. Removes 14 certification criteria and revises 7. The standardized FHIR API criterion, 170.315(g)(10), stays. The C-CDA creation-performance and Direct transport criteria go, and the "create" and "send and receive via edge protocol" parts of transitions of care expire on 1 January 2030. | [91 FR 67916](https://www.govinfo.gov/content/pkg/FR-2026-10-28/html/2026-21943.htm) |
| **Payer APIs (CMS-0057-F)** | Patient Access, Provider Access, Payer-to-Payer and Prior Authorization APIs, generally due 1 January 2027. The rule requires base standards (FHIR 4.0.1, US Core, SMART); the IGs are **recommended**, not required. | [CMS API standards and IGs](https://www.cms.gov/priorities/burden-reduction/overview/interoperability/implementation-guides-standards/application-programming-interfaces-apis-relevant-standards-implementation-guides-igs) |
| **Pending: CMS-0062-P** | Proposed April 2026, not final. Would make the recommended IGs mandatory and extend prior-authorization rules to drugs, both from 1 October 2027. | [CMS fact sheet](https://www.cms.gov/newsroom/fact-sheets/2026-cms-interoperability-standards-prior-authorization-drugs-proposed-rule) |
| **Pending: FHIR R6** | In its second full ballot. HL7 expects at least one more ballot and has committed to no release date. US rules still target R4. | [R6 ballot introduction](https://hl7.org/fhir/6.0.0-ballot5/ballot-intro.html) |
| **Canada** | No federal mandate. Bill S-5 passed the Senate on 26 May 2026 and was in House of Commons committee as of 9 December 2026; it is not law. | [LEGISinfo: Bill S-5](https://www.parl.ca/LegisInfo/en/bill/45-1/s-5) |

The recommended IG stack for the CMS payer APIs:

| API | IGs CMS recommends |
| --- | --- |
| Patient Access | CARIN Blue Button (claims and encounters), Da Vinci PDex (clinical data), PDex US Drug Formulary |
| Provider Access, Payer-to-Payer | CARIN Blue Button, PDex, Bulk Data, SMART Backend Services |
| Provider Directory | PDex Plan Net |
| Prior Authorization | Da Vinci CRD, DTR and PAS |

The detail lives elsewhere: [FHIR version migration](./15-fhir-version-migration.md) for R4, R4B, R5 and the US Core release table; [USCDI, information blocking and TEFCA](./16-uscdi-tefca-labs.md) for the USCDI gap analysis; [payer data](./11-payer-value-based-care.md) for the Da Vinci guides; [document and claims standards](./09-cda-x12-claims.md) for X12 and NCPDP, including the move to NCPDP F6.

## United States: mandate-driven

The US pushed FHIR through federal regulation, which makes conformance largely non-optional for the regulated parties.

- **ONC certification.** The criterion at 45 CFR 170.315(g)(10), "standardized API for patient and population services", requires certified EHR technology to expose a FHIR R4 API conforming to US Core, with SMART App Launch for authorization and Bulk Data for population export. It is why the major EHRs all have FHIR endpoints, and HTI-5 kept it.
- **USCDI and US Core.** USCDI is the data-content standard (classes and elements); US Core is the FHIR IG that implements it. A new USCDI version appears each year; regulation adopts one only occasionally, so the *published* and *required* versions drift apart. Today that gap is four versions (v3 required, v7 published).
- **SVAP.** The Standards Version Advancement Process lets developers certify voluntarily to newer approved versions without waiting for rulemaking. A partner may therefore run US Core 6.1.0 or 9.0.0 and both be compliant.
- **CMS payer rules.** CMS-0057-F applies to Medicare Advantage organizations, Medicaid and CHIP programs and managed care plans, and qualified health plan issuers on the federally facilitated exchanges.
- **Information blocking.** The 21st Century Cures Act prohibits practices that interfere with access, exchange or use of electronic health information. HTI-5 did not finalize the information-blocking changes it had proposed.
- **TEFCA.** Nationwide exchange runs through designated Qualified Health Information Networks; chapter 16 traces a request through it.

The result is strong forcing functions and clear targets, with one trap: "certified" tells you the floor, not the version a given site actually runs.

## Canada: coordination-driven, provincially delivered

Canada has **no federal mandate** equivalent to ONC certification or the CMS rules. Health care is delivered by provinces and territories, and interoperability advances through pan-Canadian coordination and provincial procurement.

- **CA Baseline**: published by HL7 Canada's FHIR Implementation Work Group as the output of a national baseline initiative. Its authors describe it as a starting point for more specific derived profiles and not something to implement "out of the box", so it is looser than US Core. The CI build link that older documents cite no longer resolves; use the [HL7 Canada repository](https://github.com/HL7-Canada/ca-baseline).
- **CA Core+**: Canada Health Infoway's national core FHIR R4 profile set (version 1.2.0-DFT on Infoway's publishing site as of December 2026), published with a mapping to CIHI's CACDI data content standard. Current pan-Canadian profiling work centres on it.
- **PS-CA (pan-Canadian Patient Summary)**: an IG based on the International Patient Summary, for transitions and unplanned care.
- **Provincial variation**: each province runs its own systems and privacy law ([PHIPA and others](../03-compliance/05-regional-compliance.md)), so a national rollout is a set of provincial ones.
- **Pending legislation**: Bill S-5, the Connected Care for Canadians Act, would require interoperability of health IT and prohibit data blocking by vendors. Until it passes, adoption stays voluntary.

See [Canadian HLS architecture](./17-canadian-hls-architecture.md) for the provincial detail and the standards bodies.

## US and Canada at a glance

| | United States | Canada |
| --- | --- | --- |
| Core profiles | US Core (implements USCDI) | CA Baseline, CA Core+; PS-CA |
| Data content standard | USCDI (ONC) | CACDI (CIHI) |
| Driver | Federal rules (ONC, CMS, Cures Act) | Pan-Canadian coordination (Infoway, CIHI) and provinces |
| Enforcement | Certification, payer compliance dates, information-blocking penalties | Voluntary; provincial procurement; Bill S-5 pending |
| Nationwide exchange | TEFCA | Provincial networks and pan-Canadian initiatives |
| Privacy backdrop | HIPAA and state laws | PIPEDA and provincial health privacy laws |

For a cross-border product, conform to US Core in the US and to CA Core+ or the provincial guide in Canada. They share base FHIR R4 but differ in profiles, terminology bindings and identifiers (a provincial health number is not an MRN).

## Failure modes in the field

- **Data outside the mandate.** Rules cover a defined data set. Elements outside USCDI v3 may be unavailable over FHIR even when the EHR holds them.
- **Endpoint quality varies.** "Has a FHIR API" does not mean "implements the IG well". Expect missing Must Support elements, local codes and per-site quirks.
- **Version drift.** Profile canonical URLs and structures change between US Core releases. A client that hard-codes one release breaks against a site on another, even though both report FHIR 4.0.1.
- **Recommended is not required.** A payer can meet CMS-0057-F without the Da Vinci or CARIN guides. Ask which IG and version each payer implemented.
- **Must Support misread.** Teams treat Must Support as "always present" and crash on absent elements, or treat it as optional and drop data they were obliged to handle.
- **Identifiers and matching.** Neither country has a national patient identifier; see [identity matching](./13-patient-provider-identity.md).
- **Onboarding lead time.** Each EHR vendor and health system has its own app registration and security review; it is often the longest item on the plan.

## Lab

The [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) repository holds a SMART on FHIR app; it does not yet include a conformance suite, so this exercise is self-contained.

1. Download the HL7 validator (`validator_cli.jar`) and run the command above on the three-line Patient. Record the errors.
2. Add the minimum elements to pass US Core 6.1.0. Then validate the same file against `hl7.fhir.us.core#9.0.0` and note any new warnings.
3. Fill in a one-page conformance statement for an imaginary partner: FHIR version, IG and version, authorization profile, bulk export support, and the rule (if any) that requires each.
4. Point the [Inferno](https://inferno.healthit.gov/) US Core test kit at a public sandbox and compare its findings with your manual check.

## Design guidance

1. **Name the IG and version in every interface agreement**, and store it with the data you ingest.
2. **Validate against the profile, not base FHIR**, in CI and at ingestion; quarantine failures and report them to the source.
3. **Design for the floor, test for the ceiling.** Build to the mandated version, then run your client against a site on the newest SVAP version.
4. **Separate "required by rule" from "recommended"** in the architecture decision record, with the date you checked.
5. **Use Bulk Data for analytics and the REST API for real-time access** (see [FHIR](./01-fhir.md)).
6. **Make jurisdiction a first-class parameter**: profile set, terminology, identifiers and data residency all switch on it ([regional compliance](../03-compliance/05-regional-compliance.md)).
7. **Put a review date on the baseline table** in your own design documents; the one above will be stale within a year.

## Check yourself

1. Why does base FHIR conformance not guarantee interoperability, and what three things does a profile constrain?
2. Which USCDI, US Core and SMART App Launch versions are mandated for certified health IT as of December 2026, and which are available only through SVAP?
3. A payer says it complies with CMS-0057-F. Does that prove it implements the Da Vinci PAS guide? What would change that?
4. What did HTI-5 keep, and what did it set to expire in 2030?
5. Name two structural differences between how the US and Canada drive FHIR adoption, and the Canadian bill that could narrow them.
6. The sample Patient has only a birth date. Which US Core 6.1.0 requirements does it fail?

## Further reading

- [US Core IG](https://www.hl7.org/fhir/us/core/) · [US Core 6.1.0 Patient profile](https://hl7.org/fhir/us/core/STU6.1/StructureDefinition-us-core-patient.html) · [USCDI](https://isp.healthit.gov/united-states-core-data-interoperability-uscdi)
- [45 CFR 170.215: API standards](https://www.ecfr.gov/current/title-45/section-170.215) · [ONC SVAP](https://healthit.gov/certification-health-it/certification-criteria/standards-version-advancement-process-svap/)
- [HTI-5 final rule (91 FR 67916)](https://www.govinfo.gov/content/pkg/FR-2026-10-28/html/2026-21943.htm)
- [CMS-0057-F fact sheet](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-prior-authorization-final-rule-cms-0057-f) · [CMS: API standards and recommended IGs](https://www.cms.gov/priorities/burden-reduction/overview/interoperability/implementation-guides-standards/application-programming-interfaces-apis-relevant-standards-implementation-guides-igs)
- [CA Baseline (HL7 Canada repository)](https://github.com/HL7-Canada/ca-baseline) · [CA Core+](https://simplifier.net/guide/ca-core?version=current) · [PS-CA](https://simplifier.net/guide/ps-ca?version=current)
- [Using the FHIR Validator](https://confluence.hl7.org/display/FHIR/Using+the+FHIR+Validator) · [Inferno](https://inferno.healthit.gov/) · [ONC: information blocking](https://healthit.gov/information-blocking/)
