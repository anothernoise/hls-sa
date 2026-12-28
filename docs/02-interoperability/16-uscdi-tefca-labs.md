# USCDI, information blocking & TEFCA: operational labs

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- State the USCDI and US Core versions that are required, optional and upcoming as of December 2026, and run a repeatable gap analysis against your own FHIR API.
- Name the ten information-blocking exceptions in 45 CFR Part 171 and test a concrete practice against the conditions of the right one.
- Trace a treatment query through TEFCA, name the standards on the wire, and turn it into a QHIN selection decision.

## Why labs, not just concepts

[FHIR profiles & regulation: US & Canada](./06-fhir-profiles-us-ca.md) introduces USCDI,
information blocking and TEFCA. This chapter is the practice: three exercises you can run against
your own systems, each with the current rule text behind it. The rules move, so every dated
statement below is "as of December 2026" and has a link to re-check.

## The dated baseline

| Item | State as of December 2026 | Source to re-check |
| --- | --- | --- |
| Required USCDI version for certified health IT | **USCDI v3**. USCDI v1 expired on 1 Jan 2026. | [45 CFR 170.213](https://www.ecfr.gov/current/title-45/section-170.213) |
| Required API standards | FHIR 4.0.1, **US Core 6.1.0**, SMART App Launch 2.0.0, Bulk Data 1.0.0 | [45 CFR 170.215](https://www.ecfr.gov/current/title-45/section-170.215) |
| Optional newer versions (SVAP) | **USCDI v6** and **US Core 9.0.0**, approved June 2026, usable for voluntary certification from 29 Aug 2026 | [ONC SVAP page](https://healthit.gov/certification-health-it/certification-criteria/standards-version-advancement-process-svap/) |
| Latest published USCDI | **USCDI v7**, released 23 Jul 2026: 30 new data elements and one revised, two new data classes. Draft v8 is targeted for January 2027. | [ONC Standards Bulletin 2026-2](https://healthit.gov/standards-and-technology/onc-standards-bulletin/onc-standards-bulletin-2026-2/) |
| HTI-5 final rule | Published 28 Oct 2026, effective 28 Dec 2026. It amends Parts 170 and 172 only. The information-blocking changes in the proposed rule were not finalized and remain under ONC review. | [91 FR 67916](https://www.govinfo.gov/content/pkg/FR-2026-10-28/html/2026-21943.htm) |
| HIPAA right of access | A Privacy Rule final rule (19 Nov 2026) cuts the response time for access requests from 30 to 15 calendar days; compliance date 19 Jul 2027. | [91 FR 74848](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23429.htm) |

The agency is "ONC" again; "ASTP/ONC" was its name only between July 2024 and March 2026, so
you will see both in documents from that period.

## Lab 1 — USCDI version-gap analysis

ONC publishes a draft USCDI each January and a final version each July. US Core follows with a
release that "enables" it, and regulation adopts a version years later. So three different
versions matter at once: the one you are **required** to support (v3), the one you **may**
certify to (v6), and the one your partners will start asking about (v7).

**Step 1 — find what you actually implement.** Read it from the server, not from a slide:

```bash
curl -s -H 'Accept: application/fhir+json' "$BASE/metadata" |
  jq -r '.fhirVersion,
         (.rest[].resource[] | select(.supportedProfile)
          | "\(.type)\t\(.supportedProfile | join(" "))")'
```

`supportedProfile` entries are canonical URLs, often with a version suffix such as
`http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient|6.1.0`. That suffix is your
implemented US Core version. The suffix is optional and many servers omit it. In that case check
which guides and published capability statements the server declares:

```bash
curl -s -H 'Accept: application/fhir+json' "$BASE/metadata" |
  jq -r '(.implementationGuide[]?), (.instantiates[]?)'
```

Both are optional too. Either way, confirm with [Inferno](https://inferno.healthit.gov/), ONC's
test tool for the standardized API criterion.

**Step 2 — pull the target version's element list** from the
[USCDI page](https://isp.healthit.gov/united-states-core-data-interoperability-uscdi) and the
matching US Core release (the mapping is in
[FHIR version migration](./15-fhir-version-migration.md)).

**Step 3 — classify every element that is new to you.** Four categories, in rising cost:

| Gap type | What it means | Typical fix |
| --- | --- | --- |
| **A. Coded, not exposed** | Discrete, coded data exists in the source system but no profile serves it | API and profile work |
| **B. Structured, locally coded** | Discrete field with local codes | [Terminology mapping](./03-terminologies.md) |
| **C. Unstructured** | Free text in a note, or a scanned PDF or image | New discrete capture, or NLP with clinical review |
| **D. No source data** | Nobody records it today | Workflow change before any mapping |

**Step 4 — produce a gap table** and rank by effort against deadline.

**Worked example.** A fictional hospital, certified on US Core 6.1.0 (USCDI v3), planning for
USCDI v7. The v7 elements are real; the "source reality" column is illustrative.

| Element | In USCDI since | Source system reality | Gap | Remediation |
| --- | --- | --- | --- | --- |
| SDOH Assessment | v2 (2021) | Screening tool result stored as a scanned PDF | C — and already overdue, because v3 is the baseline | Capture the screening instrument as discrete LOINC-coded answers; see [SDOH data](./18-sdoh-health-equity.md) |
| Specimen Collection Date and Time | v7 | Held in the LIS as a discrete timestamp | A | Expose on the `Specimen` resource |
| Tobacco and Nicotine Product Use (revises Smoking Status) | v7 | Smoking status is coded; vaping is a free-text comment | B for the coded part, C for the rest | Extend the social-history capture and value set |
| Accommodation | v7 | Interpreter and mobility needs sit in nursing notes | C | New discrete field at registration |
| Adverse Event Outcome (new Adverse Events class) | v7 | Recorded in the incident-reporting system, not the EHR | D for the EHR | Decide the system of record first |

USCDI v2 added four SDOH **data elements** (SDOH Assessment, Goals, Problems/Health Concerns and
Interventions) inside existing classes; they are not new classes and, five years on, not new.
A gap on them is a baseline failure, not a roadmap item.

**Failure modes.** Teams diff the USCDI document and forget that US Core renames and splits
profiles between releases. They mark an element "supported" because one happy-path record
validates, while most production records lack the data. And they schedule category D work as
if it were category A. ONC has also posted enforcement-discretion guidance touching conformance to
USCDI v3; read the notices on the SVAP page before scoping.

## Lab 2 — Information-blocking exception scenarios

Information blocking is a practice likely to interfere with access, exchange or use of
electronic health information (EHI), unless it is required by law or covered by an exception.
EHI is electronic PHI that would be in a designated record set, excluding psychotherapy notes
and information compiled for legal proceedings. Three kinds of actor are covered, with different
knowledge standards: developers of certified health IT and HIEs/HINs (know or *should* know), and
health care providers (know the practice is unreasonable).

**The ten exceptions** (45 CFR Part 171, as of December 2026):

| Group | Exception | Section |
| --- | --- | --- |
| Not fulfilling a request (Subpart B) | Preventing Harm | 171.201 |
| | Privacy | 171.202 |
| | Security | 171.203 |
| | Infeasibility | 171.204 |
| | Health IT Performance | 171.205 |
| | Protecting Care Access | 171.206 |
| Procedures for fulfilling a request (Subpart C) | Manner | 171.301 |
| | Fees | 171.302 |
| | Licensing | 171.303 |
| TEFCA participation (Subpart D) | TEFCA Manner | 171.403 |

"Content and Manner" is the old name of the Manner exception. TEFCA Manner is a separate
exception with its own conditions, not a way of satisfying Manner. An exception protects a
practice only if the actor meets **all** its applicable conditions at all relevant times.

**Scenarios.** Work each one before you need it in production.

| Scenario | Exception to test | Does it hold? |
| --- | --- | --- |
| A Part 2 substance-use-disorder program declines to send treatment records to a third-party HIE because no patient consent is on file | **Privacy**, "precondition not satisfied" sub-exception | Likely yes. Part 2 requires written consent for this disclosure. The practice must be tailored to that precondition, applied consistently, and follow a written policy or a case-by-case record. If the patient sent a defective consent, the program must make reasonable efforts to supply a valid form and must not discourage consent. |
| The same program hides SUD notes from **the patient's own portal** "because Part 2 requires consent" | Privacy | **No.** 42 CFR 2.23 says Part 2 does not prohibit patient access to their own records and needs no consent for it. There is no unmet precondition, so this practice is itself an information-blocking risk. |
| A hospital holds every pathology report for 48 hours so that a clinician can speak to the patient first | **Preventing Harm** | No, as a blanket rule. The risk must be determined individually by a licensed professional who has a clinician-patient relationship with that patient (or arise from corrupt or mismatched data). For a patient's own access the harm must be a danger to life or physical safety, the same ground HIPAA allows for denying access. Distress is not enough. A hold the *patient* asked for and the hospital documented is different: that is the Privacy sub-exception for an individual's request not to share. |
| An EHR vendor quotes a large flat fee for a custom export | **Fees** | Only if the fee rests on objective, uniformly applied criteria and is reasonably related to the vendor's costs. It may include a reasonable profit. It may not depend on whether the requestor is a competitor or on the value the requestor will derive. Fees for an individual's electronic access, and for the certified EHI export used to switch systems, are never protected. |
| The FHIR API is down for two hours of planned maintenance | **Health IT Performance** | Yes, if the downtime is no longer than necessary and applied without discrimination and, when a developer or HIE/HIN starts it, consistent with the service level agreement. The exception has no advance-notice condition. Infeasibility is a different exception for disasters and similar events. |
| A requestor demands a proprietary interface; the actor offers its certified FHIR API instead | **Manner** | Yes, if the actor is technically unable or cannot reach terms on the requested manner and then offers alternatives in the rule's order: certified technology, then published standards, then an agreed machine-readable format. Fees and licences for the alternative must meet those exceptions. |
| Both parties are in TEFCA; the actor answers only through TEFCA | **TEFCA Manner** | Yes, if the requestor can get the data that way. Not if the request came through the certified FHIR API standards in 170.215: that carve-out keeps TEFCA from becoming a reason to refuse API access. |
| An actor cannot separate records it may not release from those it must | **Infeasibility** (segmentation) | Yes, but the actor must tell the requestor why, in writing, within ten business days. |
| A clinic limits sharing of reproductive health records it believes could expose a patient to legal action | **Protecting Care Access** | Yes, if based on a good-faith belief, no broader than necessary, and under a written policy or documented case-by-case decision. Where the aim is to protect the patient, the patient can override it by asking for the data to be shared. |

**Standing policy or individual decision?** It depends on the exception. Preventing Harm, Privacy
and Protecting Care Access each allow a **written organizational policy** *or* a case-by-case
determination as the basis, provided the policy itself conforms to the exception's conditions.
Health IT Performance, Fees and Licensing turn on consistent, non-discriminatory practice. What
never works is a policy broader than the condition it relies on.

**The artifact to keep.** Write the record when you decide, not when you are investigated:

```yaml
decision_id: IB-2026-0412
date: 2026-12-03
actor_type: health care provider
request: "Third-party app requests full chart for patient 88213 via FHIR API"
practice: "Withheld Part 2 program notes; released everything else"
exception: "Privacy 171.202(b) — precondition not satisfied"
precondition: "42 CFR Part 2 written consent for disclosure to this recipient"
conditions_checked:
  tailored_to_precondition: true
  consistent_nondiscriminatory: true
  written_policy: "POL-PRIV-07 v3"
  assistance_offered: "Compliant consent form sent to patient 2026-12-03"
segmentation: "Part 2 notes carried a security label; no other data withheld"
reviewer: "Privacy officer"
```

**Why it matters.** OIG can impose civil money penalties of up to $1 million per violation on
developers of certified health IT and HIEs/HINs. Providers face disincentives applied by CMS:
losing "meaningful EHR user" status for hospitals and MIPS clinicians, and removal from the
Medicare Shared Savings Program for at least a year.

## Lab 3 — Tracing a request through TEFCA

TEFCA (Trusted Exchange Framework and Common Agreement) is a network of networks. A provider
does not connect to "TEFCA"; it connects, as a Participant or Subparticipant, to a **QHIN
(Qualified Health Information Network)**. QHINs are **designated** by the Recognized
Coordinating Entity (RCE), The Sequoia Project, under its contract with ONC, after an application,
testing and onboarding process. As of December 2026 the RCE lists eleven designated QHINs,
among them CommonWell, eHealth Exchange, Epic Nexus, Health Gorilla, Kno2, KONZA, MedAllies,
eClinicalWorks, Netsmart, Oracle Health and Surescripts. Carequality is a separate
interoperability framework, not a QHIN. In August 2026 the RCE reported 1.5 billion documents
shared since exchange began in December 2023. Check the
[RCE's list](https://rce.sequoiaproject.org/designated-qhins/) before relying on any of this.

Every transaction carries an **Exchange Purpose** code. The six initial purposes are Treatment,
Payment, Health Care Operations, Public Health, Government Benefits Determination and Individual
Access Services. The Exchange Purposes SOP defines which codes oblige a response; in the versions
published to date those are TEFCA Required Treatment and Individual Access Services. For other
codes, organizations exchange with partners they choose.

```mermaid
sequenceDiagram
  participant A as Hospital A EHR
  participant Q1 as QHIN 1
  participant Q2 as QHIN 2
  participant B as Hospital B EHR
  A->>Q1: Query with patient demographics and purpose code
  Q1->>Q2: IHE XCPD patient discovery
  Q2->>B: Match against local patient index
  B-->>Q2: Local patient identifier
  Q2-->>Q1: XCPD response with resolved identity
  Q1->>Q2: IHE XCA document query and retrieve
  Q2-->>Q1: Document list then documents
  Q1-->>A: C-CDA documents
```

1. A clinician at Hospital A needs records from Hospital B, which is on a different QHIN.
2. Hospital A's system sends a query to its own QHIN. It never calls Hospital B directly.
3. QHIN 1 looks up responders in the RCE Directory and sends an **IHE XCPD** patient-discovery
   request to QHIN 2, with a SAML assertion (IHE XUA) carrying the user and the purpose.
4. QHIN 2 resolves the patient (the QHIN Technical Framework expects each QHIN to run a record
   locator service or enterprise master patient index; see
   [identity matching](./13-patient-provider-identity.md)) and returns matches.
5. QHIN 1 sends an **IHE XCA** query for the document list, then retrieves the chosen documents,
   today mostly **C-CDA**. Each QHIN logs the transaction to the IHE ATNA audit profile.

FHIR in TEFCA currently means **Facilitated FHIR**: QHINs provide directory and trust services
so that Participants can call each other's FHIR APIs directly. A separate SOP sets its roadmap.

**The actual decision** is "which QHIN does our EHR vendor or [HIE](../08-integration/06-hie-architecture.md)
already use, and does it reach the partners we need for the purposes we need?" Ask four things:
which exchange purposes the QHIN and your vendor have switched on; whether your responses go out
automatically and with what data; how Part 2 and other restricted data are filtered before a
response; and where the audit trail lives. **Failure modes:** a low match rate because your
demographics are poor, so partners get "no patient found"; duplicate documents arriving through
several networks at once; and assuming a non-treatment query will be answered when no response
is required.

## Lab

Run the three labs above against your own environment and keep the outputs as working documents:

1. **Lab 1 deliverable** — the `supportedProfile` listing from your server, and a gap table
   for USCDI v6 and v7 with a category (A to D) and an owner on every row.
2. **Lab 2 deliverable** — a completed decision record, in the YAML shape shown, for two real
   practices in your organization: one that holds under an exception and one that does not.
3. **Lab 3 deliverable** — a one-page answer to "which QHIN, which exchange purposes, what do
   we send in response, and where is the audit trail", confirmed with your vendor or HIE.

No PHI is needed for any of them. If you have no production system, use ONC's public Inferno
reference server (`https://inferno.healthit.gov/reference-server/r4`, synthetic data) for Lab 1
and a fictional hospital for Labs 2 and 3.

## Design guidance

1. **Track three USCDI versions**: required, SVAP-optional and latest. Re-run the gap analysis
   each July when ONC publishes, not when a partner complains.
2. **Read your implemented version from `CapabilityStatement`** and test with Inferno.
3. **Pick the exception first, then check every condition in its section.** Keep the record at
   decision time.
4. **Use written policies where the rule allows them**, and make sure each policy is no broader
   than the exception's conditions.
5. **Never use Part 2, HIPAA or "privacy" as a reason to withhold a patient's own record**
   without a specific legal ground.
6. **Treat TEFCA as a QHIN and vendor selection question**, then verify purposes, response
   content and filtering.
7. **Log every inter-organizational exchange with its purpose of use.**

## Check yourself

1. Which USCDI version is required for certified health IT as of December 2026, which is
   available voluntarily through SVAP, and which is the latest published?
2. Your API implements US Core 6.1.0. Into which four gap categories do you sort each new USCDI
   v7 element, and which is cheapest to close?
3. A hospital wants to delay all imaging results for three business days as standing policy.
   Why does Preventing Harm not cover it, and what narrower practice could be lawful?
4. A Part 2 program blocks SUD notes from its patient portal, citing lack of consent. What does
   42 CFR 2.23 say, and what follows for information blocking?
5. Name the exception a developer should test for planned API downtime, and one condition that
   exception does **not** contain.
6. Which IHE profiles carry patient discovery and document retrieval between QHINs, and why does
   a hospital's TEFCA decision usually reduce to "which QHIN does our vendor use"?

## Further reading

- [45 CFR Part 171 — information blocking](https://www.ecfr.gov/current/title-45/part-171) · [ONC — information blocking](https://healthit.gov/information-blocking/) · [HHS OIG — information blocking enforcement](https://oig.hhs.gov/reports/featured/information-blocking/)
- [42 CFR 2.23 — patient access under Part 2](https://www.ecfr.gov/current/title-42/section-2.23) · [Behavioral health data](../03-compliance/07-behavioral-health-data.md)
- [USCDI — versions and data elements](https://isp.healthit.gov/united-states-core-data-interoperability-uscdi) · [ONC Standards Bulletin 2026-2 (USCDI v7)](https://healthit.gov/standards-and-technology/onc-standards-bulletin/onc-standards-bulletin-2026-2/) · [SVAP approved versions](https://healthit.gov/certification-health-it/certification-criteria/standards-version-advancement-process-svap/)
- [HTI-5 final rule, 91 FR 67916](https://www.govinfo.gov/content/pkg/FR-2026-10-28/html/2026-21943.htm) · [HIPAA Privacy Rule final rule, 91 FR 74848](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23429.htm)
- [ONC — TEFCA](https://healthit.gov/policy/tefca) · [RCE — designated QHINs](https://rce.sequoiaproject.org/designated-qhins/) · [RCE — Common Agreement, QTF and SOPs](https://rce.sequoiaproject.org/tefca-and-rce-resources/)
- [FHIR profiles & regulation: US & Canada](./06-fhir-profiles-us-ca.md) · [Patient & provider identity matching](./13-patient-provider-identity.md)
