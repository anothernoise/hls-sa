# Document & claims standards: C-CDA, X12 & prior auth

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Place C-CDA (clinical documents), X12 (administrative EDI) and NCPDP (pharmacy) alongside FHIR and HL7v2.
- Read the structure of a C-CDA section and an X12 837 claim well enough to scope an ingestion project.
- Name the HIPAA-mandated transactions and versions, and the pharmacy standard change that is already scheduled.
- Explain what CMS-0057-F requires of payers for prior authorization, whom it covers, and what is still only proposed.

## FHIR is not the only standard in the building

[FHIR](./01-fhir.md) gets the attention, but production systems still run on **document** and **EDI** standards that predate it. Know which one is the wire format for each job: C-CDA for summaries and transitions of care, X12 for medical claims and eligibility, NCPDP for pharmacy, HL7v2 for hospital events, FHIR for APIs.

```mermaid
flowchart LR
  subgraph Clinical["Clinical exchange"]
    HL7v2["HL7v2<br/>(events)"]
    CCDA["C-CDA<br/>(documents)"]
    FHIR["FHIR<br/>(APIs)"]
  end
  subgraph Admin["Administrative and financial"]
    X12["X12 EDI<br/>(medical claims, eligibility)"]
    NCPDP["NCPDP<br/>(pharmacy)"]
  end
```

## C-CDA: clinical documents

**Consolidated Clinical Document Architecture (C-CDA)** is an HL7 standard for structured clinical *documents* in XML, built on CDA Release 2. The common document type is the **Continuity of Care Document (CCD)**, a patient summary; others include the discharge summary, referral note and progress note.

A C-CDA document has a header (patient, author, custodian, encounter) and a body of **sections**. Each section carries a template identifier, a LOINC code that names it, human-readable narrative, and optionally coded **entries**:

```xml
<section>
  <templateId root="2.16.840.1.113883.10.20.22.2.5.1" extension="2015-08-01"/>
  <code code="11450-4" codeSystem="2.16.840.1.113883.6.1" displayName="Problem list"/>
  <title>Problems</title>
  <text>Type 2 diabetes mellitus, diagnosed 2019</text>
  <entry><!-- coded Problem Concern Act and Problem Observation --></entry>
</section>
```

The parser's first job is to find sections by `templateId` and LOINC `code`. The second is to decide what to do when the narrative says more than the entries do, which is common.

**Where it is used.** Transitions of care, referrals, Direct secure messaging, and query-based exchange between networks. Most cross-network exchange in the US is still document query using the IHE profiles (XCPD to find the patient, XCA to retrieve documents; XDS.b inside a community), and what comes back is usually a C-CDA. [HIE architecture](../08-integration/06-hie-architecture.md) covers those profiles; [identity matching](./13-patient-provider-identity.md) covers PIX and PDQ.

**Regulatory status, as of December 2026.** ONC certification still requires C-CDA: the transitions-of-care criterion references C-CDA R2.1 with the Companion Guide R4.1, and C-CDA 5.0.0 is available voluntarily through SVAP. The HTI-5 final rule (effective 28 December 2026) starts the wind-down. It removes the separate "C-CDA creation performance" criterion and the Direct transport criteria, and it sets the "create" and "send and receive via edge protocol" requirements of transitions of care to expire on **1 January 2030**. ONC kept the ability to receive and validate C-CDA, and said removal from certification does not stop anyone using C-CDA. Plan for a long tail: commenters on the rule stressed that post-acute, behavioral health, rural and public health settings still depend on it.

**C-CDA and FHIR.** A document is a fixed, attested snapshot; FHIR resources are granular and individually addressable. The **C-CDA on FHIR** guide represents C-CDA document types as FHIR documents (a `Bundle` of type `document` led by a `Composition`). Converting a C-CDA into discrete FHIR resources is a separate, lossy mapping.

## X12: administrative EDI

**ASC X12** defines the EDI transactions for US healthcare administration. HIPAA names the adopted standard: **X12 version 5010** for the transactions below (retail pharmacy uses NCPDP), and **version 6020** for the newer claims-attachment pair.

| Transaction | Purpose |
| --- | --- |
| **837** | Health care claim (professional, institutional, dental) and coordination of benefits |
| **835** | Claim payment and remittance advice |
| **270 / 271** | Eligibility inquiry and response |
| **276 / 277** | Claim status request and response |
| **278** | Prior authorization and referral request and response |
| **834** | Benefit enrollment and maintenance |
| **820** | Premium payment |
| **277** (6020) | Request for additional information to support a claim |
| **275** (6020) | The additional information sent back to support a claim or encounter |

**Claims attachments are now a HIPAA standard.** The final rule [CMS-0053-F](https://www.govinfo.gov/content/pkg/FR-2026-03-24/html/2026-05676.htm), published 24 March 2026, adopts X12N 277 (006020X313) to ask for documentation and X12N 275 (006020X314) to send it, with the clinical content as HL7 C-CDA (R2.1 templates and the CDA R2 Attachments guide), plus an HL7 standard for electronic signatures. Compliance is required by **26 May 2028**. It covers claims and encounters, not prior-authorization attachments.

### Worked example: reading an 837 professional claim

An X12 file is a stream of **segments** ending in `~`, with elements separated by `*` and sub-elements by `:`. This fragment is synthetic, modelled on X12's public example for the 837 professional claim:

```
ST*837*0021*005010X222A1~
BHT*0019*00*244579*20261115*1023*CH~
NM1*85*2*EXAMPLE CLINIC*****XX*9876543210~
NM1*IL*1*SMITH*JANE****MI*JS00111223333~
NM1*PR*2*KEY INSURANCE COMPANY*****PI*999996666~
CLM*26463774*55***11:B:1*Y*A*Y*I~
HI*ABK:J029~
LX*1~
SV1*HC:99213*40*UN*1***1~
DTP*472*D8*20261103~
LX*2~
SV1*HC:87070*15*UN*1***1~
DTP*472*D8*20261103~
```

| Segment | Reads as |
| --- | --- |
| `ST*837*...*005010X222A1` | Start of an 837 transaction; the last element names the implementation guide |
| `NM1*85` | Billing provider, identified by NPI (`XX`) |
| `NM1*IL` | The insured (subscriber) and member ID (`MI`) |
| `NM1*PR` | The payer |
| `CLM*26463774*55***11:B:1` | Claim: the provider's claim number, total charge 55, place of service 11 (office) |
| `HI*ABK:J029` | Principal diagnosis, ICD-10-CM `J02.9` (the decimal point is not sent) |
| `LX*1`, `LX*2` | Numbers and opens each service line (Loop 2400). The `SV1` and `DTP` that follow belong to that line |
| `SV1*HC:99213*40*UN*1***1` | Service line: CPT `99213`, charge 40, one unit, pointing at diagnosis 1 |
| `DTP*472*D8*20261103` | Date of service |

The line charges (40 + 15) must equal the claim total, one of many balancing rules a clearinghouse enforces. Meaning also depends on position in a loop: `NM1` appears for the submitter, billing provider, subscriber, payer and patient, and only the entity code and the enclosing `HL` level tell them apart. Use a real X12 parser, not regular expressions.

In FHIR terms a claim becomes a `Claim`, and the adjudicated result of an 837 plus its 835 becomes an `ExplanationOfBenefit`, which is the resource the CARIN Blue Button guide profiles for payer [Patient Access APIs](./11-payer-value-based-care.md).

### Pharmacy is different: NCPDP

Retail pharmacy claims do not use X12. The HIPAA standard is the **NCPDP Telecommunication Standard, version D.0**, a real-time claim adjudicated while the patient waits; e-prescribing uses NCPDP SCRIPT, and for Medicare Part D [version 2023011 is required exclusively from **1 January 2028**](https://www.cms.gov/medicare/e-health/eprescribing/eprescribing-standards-and-requirements). The replacement for Telecommunication D.0 is also final: under the December 2024 HIPAA rule, covered entities may use **Telecommunication version F6** (with Batch Standard version 15) from **14 August 2027** by trading-partner agreement and must use it from **14 April 2028** (these are the dates after a [2025 rule](https://www.govinfo.gov/content/pkg/FR-2025-08-21/html/2025-15958.htm), 90 FR 40746, moved the original ones). A payer or PBM platform designed now should carry both versions through that window. The [`hls-pbm-claims-aws`](https://github.com/anothernoise/hls-pbm-claims-aws) repository for this domain is a scaffold (build-out planned).

## CMS-0057-F: interoperability and prior authorization

The **CMS Interoperability and Prior Authorization final rule (CMS-0057-F, 2024)** moves payers toward FHIR for the work X12 has owned.

**Who is covered.** Medicare Advantage organizations, state Medicaid and CHIP fee-for-service programs, Medicaid managed care plans, CHIP managed care entities, and qualified health plan issuers on the **federally facilitated exchanges**. It does not cover state-based exchange plans or commercial and employer plans.

**What it requires.**

| Requirement | Date |
| --- | --- |
| Decisions within **72 hours** (expedited) and **7 calendar days** (standard); not applicable to exchange issuers | From 1 January 2026 |
| A specific reason for every denial, however the request was sent | From 2026 |
| Public reporting of prior-authorization metrics | First report by 31 March 2026 |
| Patient Access API extended with prior-authorization data; new Provider Access, Payer-to-Payer and **Prior Authorization** APIs | Generally 1 January 2027 |
| Electronic Prior Authorization measure for clinicians and hospitals in the Promoting Interoperability programs | Optional, with bonus points, for 2027; required from 2028 (as amended by the 2026 payment rules) |

All four APIs use FHIR 4.0.1. The rule requires base standards and only **recommends** the implementation guides (CARIN Blue Button, Da Vinci PDex, and CRD, DTR and PAS for prior authorization). It does **not** cover prior authorization for drugs.

**What about X12 278?** It remains the HIPAA standard for prior authorization. Alongside the rule, HHS announced enforcement discretion: a covered entity that implements an all-FHIR Prior Authorization API without X12 278 will not face HIPAA Administrative Simplification enforcement for it. A payer may therefore run FHIR only, FHIR translated to 278 behind the API, or still offer 278 directly.

```mermaid
sequenceDiagram
  participant EHR as Provider EHR
  participant API as Payer Prior Authorization API
  participant UM as Payer utilization management

  EHR->>API: CRD asks whether authorization is needed
  API-->>EHR: Yes, with documentation requirements
  EHR->>API: DTR retrieves the questionnaire and fills it from the chart
  EHR->>API: PAS submits the request as a FHIR Bundle
  API->>UM: Internal request, FHIR or X12 278
  UM-->>API: Approved, denied with reason, or pended
  API-->>EHR: Response within the regulatory timeframe
```

**Pending: CMS-0062-P.** Proposed in April 2026 and not final as of December 2026, it would make the recommended guides mandatory for the payer APIs from 1 October 2027, extend prior-authorization requirements to drugs (with NCPDP standards for pharmacy-benefit drugs), and adopt FHIR as a HIPAA standard for prior-authorization transactions. Design so that each of these can be switched on, and do not present them to a customer as current law.

## Failure modes

- **Narrative-only C-CDA.** Sections arrive with text and no coded entries, or with entries that contradict the text. Keep the original document, extract what is coded, and flag the rest for NLP or review.
- **Duplicate facts across documents.** Every CCD repeats the whole problem and medication list. Ingesting ten documents without reconciliation yields ten copies of each problem.
- **Companion guides.** Each payer publishes its own constraints on top of the X12 implementation guide. A claim that is valid X12 can still be rejected by a specific payer.
- **Acknowledgement blindness.** A submitted batch is not an accepted claim. Track the interchange acknowledgement (TA1), the implementation acknowledgement (999) and the payer's claim acknowledgement (277CA) before treating a claim as received.
- **Claims lag and adjustment.** Claims are reversed, corrected and re-adjudicated for months. An analytic model that treats the first version as final overstates or understates cost.
- **Translating prior authorization in the middle.** A FHIR-to-278 bridge loses the richer documentation FHIR carried, and status updates for pended requests are where implementations most often break.

## Lab

Self-contained, standard library only. Save the 837 fragment above as `claim.x12`:

```python
segments = [s.strip() for s in open("claim.x12").read().split("~") if s.strip()]
rows = [s.split("*") for s in segments]

claim = next(r for r in rows if r[0] == "CLM")
lines = [r for r in rows if r[0] == "SV1"]
dx = [c.split(":")[1] for r in rows if r[0] == "HI" for c in r[1:]]

print("claim", claim[1], "total", float(claim[2]))
print("lines", sum(float(r[2]) for r in lines))
print("diagnoses", dx)
```

1. Confirm the line charges balance to the claim total, then change one charge and write the check that catches it.
2. Sketch the FHIR `Claim` this fragment would become: which elements hold the provider, the insured, the diagnosis and each service line?
3. Take any sample CCD and list its sections by LOINC code. Which sections have coded entries and which have narrative only?
4. For a Medicare Advantage plan, write the list of CMS-0057-F obligations with dates, and mark which ones change if CMS-0062-P is finalized as proposed.

## Design guidance

1. **Plan to consume legacy formats** even in a FHIR-first design. Partners send what they send, and C-CDA will be in circulation well past 2030.
2. **Keep the original** document or transaction immutably, and normalize into one internal model ([FHIR](./01-fhir.md), [OMOP](./04-omop-cdm.md) or both).
3. **Pick the wire format per domain**: X12 837 for medical claims, NCPDP for pharmacy, C-CDA for documents, FHIR for APIs.
4. **Reconcile, do not append**, when ingesting repeated summaries.
5. **For payers, separate three lists** in the plan: required now, required from 1 January 2027, and proposed. Re-check them each quarter.
6. **Build prior authorization FHIR-first** and treat 278 as an adapter, since enforcement discretion allows it and the proposed rule points the same way.
7. **Version every trading-partner configuration**, including the NCPDP D.0 to F6 switch.

## Check yourself

1. A partner sends patient summaries as C-CDA while you run a FHIR-first platform. What do you do with them, and what goes wrong if you ingest every document as new facts?
2. What does HTI-5 change for C-CDA, and on what date do the "create" requirements expire?
3. Which X12 transaction carries a medical claim, and which standard carries a retail pharmacy claim? What changes for pharmacy in 2027 and 2028?
4. In the sample claim, where are the diagnosis, the place of service and the date of service?
5. Which payers does CMS-0057-F cover, and which exchange plans does it leave out?
6. A payer wants a FHIR-only Prior Authorization API. Is that permitted while X12 278 is the HIPAA standard? Why?

## Further reading

- [HL7 C-CDA (online edition)](https://hl7.org/cda/us/ccda/) · [C-CDA on FHIR](https://hl7.org/fhir/us/ccda/)
- [HTI-5 final rule (91 FR 67916)](https://www.govinfo.gov/content/pkg/FR-2026-10-28/html/2026-21943.htm)
- [CMS: HIPAA adopted standards and operating rules](https://www.cms.gov/priorities/key-initiatives/burden-reduction/administrative-simplification/hipaa/adopted-standards-operating-rules) · [X12 837 professional example](https://x12.org/examples/005010x222/example-01-commercial-health-insurance)
- [HIPAA retail pharmacy standards final rule (NCPDP F6)](https://www.govinfo.gov/content/pkg/FR-2024-12-13/html/2024-29138.htm)
- [CMS-0057-F fact sheet](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-prior-authorization-final-rule-cms-0057-f) · [CMS-0062-P fact sheet](https://www.cms.gov/newsroom/fact-sheets/2026-cms-interoperability-standards-prior-authorization-drugs-proposed-rule)
- [Da Vinci Prior Authorization Support](https://hl7.org/fhir/us/davinci-pas/) · [IHE XDS.b](https://profiles.ihe.net/ITI/TF/Volume1/ch-10.html)
