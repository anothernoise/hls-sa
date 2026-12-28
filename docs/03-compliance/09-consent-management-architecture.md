# Consent management architecture

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Design a consent data model with the right granularity for a use case, instead of a single boolean flag.
- Write a FHIR R4 `Consent` resource and explain what changed in R5.
- Place consent enforcement at the points in an architecture where it has to run, not only where it is recorded.
- Handle revocation correctly under HIPAA, 42 CFR Part 2 and GDPR, including what it can and cannot undo.

## Consent needs an architecture, not just a policy

[De-identification and consent](./04-deidentification-consent.md) states the core rule: a consent flag that no system checks is theatre. This chapter is the technical follow-through. The [HIE](../08-integration/06-hie-architecture.md) and [TEFCA](../02-interoperability/16-uscdi-tefca-labs.md) chapters both note that consent models vary by state and by network. Here is how a system implements consent that varies and is still enforced.

```mermaid
flowchart TB
  Capture["Capture<br/>(portal, intake, paper scanned in)"] --> Model["Consent record<br/>(FHIR Consent resource)"]
  Model --> E0["At capture:<br/>tag new data with security labels"]
  Model --> E1["Enforce: HIE and TEFCA<br/>query-time filtering"]
  Model --> E2["Enforce: FHIR API<br/>with SMART scopes"]
  Model --> E3["Enforce: data platform<br/>row and column policy"]
  Revoke["Revocation"] -.->|"updates"| Model
  Model --> Audit["Audit log of every<br/>permit and deny decision"]
```

One caution before the mechanics: not every data flow runs on consent. Under HIPAA, treatment, payment and operations need no patient authorisation. Under GDPR, care delivery usually rests on Article 9(2)(h), not consent ([GDPR](./03-gdpr-residency.md)). Consent management covers the flows where the law or the organisation's policy makes the patient's choice decisive: research, Part 2 records, HIE opt-in or opt-out, marketing, and data sharing with apps.

## The FHIR `Consent` resource

FHIR models consent as a computable resource. Most production systems run **FHIR R4**, and the resource changed between versions, so be explicit about which one you mean.

| Aspect | R4 (4.0.1) | R5 (5.0.0) |
| --- | --- | --- |
| Kind of consent | `scope` (required): privacy, research, treatment, advance directive | `scope` removed; use `category` |
| Who it is about | `patient` | `subject` |
| When | `dateTime` | `date`, plus `period` |
| Base decision | `policy` or `policyRule` (for example opt-in or opt-out); the root `provision` has no `type` | top-level `decision`: permit or deny |
| Rules | One root `provision` with nested exceptions | A list of `provision` entries |
| Legal basis | `policy` or `policyRule` (one is required) | `regulatoryBasis`, `policyBasis` |

In both versions a provision can constrain the **period**, the **actor** (who receives or is excluded), the **purpose** of use, the **security label** of the data, and the data's type or codes.

## Worked example: a Part 2 consent in FHIR R4

A patient of a substance-use clinic signs a single consent for treatment, payment and operations, with one exception: nothing goes to a named occupational-health provider.

```json
{
  "resourceType": "Consent",
  "status": "active",
  "scope": {
    "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/consentscope",
                  "code": "patient-privacy" } ]
  },
  "category": [
    { "coding": [ { "system": "http://loinc.org", "code": "59284-0" } ] }
  ],
  "patient": { "reference": "Patient/123" },
  "dateTime": "2026-11-03T10:15:00Z",
  "organization": [ { "reference": "Organization/recovery-clinic" } ],
  "sourceReference": { "reference": "DocumentReference/signed-consent-form" },
  "policy": [ { "uri": "https://www.ecfr.gov/current/title-42/section-2.31" } ],
  "policyRule": {
    "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "OPTIN" } ]
  },
  "provision": {
    "period": { "start": "2026-11-03" },
    "purpose": [
      { "system": "http://terminology.hl7.org/CodeSystem/v3-ActReason", "code": "TREAT" },
      { "system": "http://terminology.hl7.org/CodeSystem/v3-ActReason", "code": "HPAYMT" },
      { "system": "http://terminology.hl7.org/CodeSystem/v3-ActReason", "code": "HOPERAT" }
    ],
    "securityLabel": [
      { "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "42CFRPart2" }
    ],
    "provision": [
      {
        "type": "deny",
        "actor": [
          { "role": { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
                                    "code": "IRCP" } ] },
            "reference": { "reference": "Organization/occupational-health-co" } }
        ]
      }
    ]
  }
}
```

**Where the default comes from.** An R4 consent states a base policy (`policy` or `policyRule`), and `provision` sets out how the patient's choice applies to it. Following HL7's examples, `OPTIN` here means the root provision describes what the patient has authorised, and anything it does not cover is denied. Under `OPTOUT` the root provision describes what the patient withholds. The R4 root provision has no `type`; each nested provision has one and is an exception to the level above. Two things are outside the resource, so your decision service must define them: what happens when there is **no** Consent at all (an opt-out HIE typically permits, a Part 2 disclosure needs consent or a regulatory exception), and which rule wins when several match.

How an enforcement point evaluates a request against it:

| Request | Matching rule | Decision |
| --- | --- | --- |
| Hospital clinician, purpose `TREAT`, data labelled `42CFRPart2` | Root provision | Permit |
| Health plan, purpose `HPAYMT` | Root provision | Permit |
| Research team, purpose `HRESCH` | No provision covers the purpose, so the opt-in default applies | Deny; needs a separate research consent or a Part 2 research exception (§2.52) |
| Occupational-health provider, any purpose | Nested deny by actor | Deny |
| Any request after `status` becomes `inactive` | Consent no longer active | Deny |

Two things make this work. The data must carry the matching security label ([behavioral health data](./07-behavioral-health-data.md) shows the tagging). And the requester's purpose of use must be asserted and trustworthy; in TEFCA and HIE exchange it travels with the query, and inside an organisation it comes from the application context.

## Four granularity models

Pick the granularity the use case needs. Each level adds engineering and user-experience cost.

| Model | What it controls | Where it shows up |
| --- | --- | --- |
| **All-or-nothing** | Organisation-level opt-in or opt-out | Common for [HIE](../08-integration/06-hie-architecture.md) participation. Simplest, least patient control |
| **Category-based** | Sensitivity category (SUD, reproductive health, genetic data) | [42 CFR Part 2](./07-behavioral-health-data.md) records; GA4GH [DUO](../07-genomics/04-genomics-data-standards.md) data-use categories |
| **Purpose-based** | Why the data is accessed (treatment, payment, operations, research, public health) | HIPAA TPO; DUO's permitted-use codes |
| **Recipient-based** | Who is allowed access | Named-provider sharing; Part 2 consents that name recipients |

Real systems usually combine two, for example purpose plus category as in the example above.

## Enforcement points: where consent has to run

1. **At capture.** Tag the record with its consent context and security labels when it is created, so downstream systems inherit them. This step labels rather than filters, and the other three depend on it.
2. **At HIE or TEFCA query time.** The [record locator](../08-integration/06-hie-architecture.md) or responding gateway checks consent **before** returning results. Logging the access afterwards is not enforcement.
3. **At the FHIR API.** [SMART on FHIR](../02-interoperability/05-smart-on-fhir.md) scopes limit which *kinds* of data an app may request. A consent-aware server also filters *whose* resources and *which labelled* resources are returned for this requester and purpose. These are two separate checks.
4. **In the data platform.** [Governance](../05-data-platforms/03-governance-contracts.md) row and column policies take consent status as an input alongside role. Consent has to be joined in as data, typically a table of patient, purpose, status and effective dates that policies reference.

Keep one decision service (a policy decision point) and call it from all four places. Four separate implementations of the same rules will drift.

## Standard interfaces for the decision service

Do not invent the protocol between enforcement points and the decision service without checking what exists:

- **IHE Privacy Consent on FHIR (PCF)** (version 1.1.0, trial implementation, FHIR R4). It defines a Consent Recorder, a Consent Registry, a Consent Authorization Server and a Consent Enforcement Point, a transaction for managing Consent resources (ITI-108), and enforcement built on IHE's OAuth profile (IUA). Its policy options step up from basic permit or deny by actor and purpose to data scoping and sensitivity labels.
- **The `patient-consent-consult` CDS Hooks service**, from the LEAP consent decision service project. An application asks whether an exchange is allowed and gets permit, deny or no applicable consent. It is not one of the hooks in the core CDS Hooks specification, so confirm that your partners support it.

## Revocation: what it does and does not undo

Revocation stops future use and disclosure. What it does to the past depends on the regime.

| Regime | Rule | Design consequence |
| --- | --- | --- |
| HIPAA authorisation | Revocable in writing at any time, except where the covered entity has already acted in reliance on it (45 CFR 164.508(b)(5)) | Stop new disclosures; past ones stand |
| 42 CFR Part 2 | Revocable in writing, except where the holder has already acted in reliance (§2.31(a)(6)); a single TPO consent lasts until revoked (§2.33(a)(2)) | Same, and recipients keep what they lawfully received |
| GDPR consent | Withdrawal at any time, as easy as giving it; earlier processing stays lawful (Article 7(3)). The person can then require erasure if no other legal ground applies (Article 17(1)(b)) | Stop processing **and** be able to delete, unless another basis such as a legal retention duty applies |

So "revocation cannot reach back" is a US rule of thumb, not a universal one. Under GDPR, a withdrawal can start a deletion workflow across your own stores, backups included within their retention cycle.

Operational points that apply everywhere:

- **Propagation time is a design parameter.** If the API caches consent decisions for an hour, a revocation takes up to an hour to bite. Decide the acceptable lag and write it down.
- **Keep the audit trail.** Records of what was disclosed under the old consent are the evidence that it was lawful.
- **Derived data.** Decide what happens to models trained and aggregates computed before revocation. A common position is that they are not unwound but every later training run and refresh excludes the patient. Whatever you decide, state it in the consent text.

## Case study: Part 2 and segmentation

Before 2024, Part 2's recipient-specific consent pushed organisations toward segmenting SUD records: a separate access boundary, separate integrations, separate emergency access. That is the most granular and most expensive end of the spectrum. The 2024 final rule added one sentence: a Part 2 program, covered entity or business associate that receives records **under a single consent for all TPO** is not required to segregate or segment them (42 CFR 2.12(d)(2)(i)(C)). It did not lift the other limits, and recipients must still be able to identify Part 2 data. Details are in [Behavioral health data architecture](./07-behavioral-health-data.md).

The general lesson: the most granular consent model is not automatically the safest. Hiding data from treating clinicians trades a privacy risk for a clinical-safety risk, and the right level depends on the data category.

## Data Segmentation for Privacy (DS4P)

Where labelling or segmentation is needed, HL7's **Data Segmentation for Privacy** guides give the standard mechanism: security labels on a C-CDA section or a FHIR resource (confidentiality, sensitivity, policy, obligation and refrain codes) that downstream systems read and enforce. Use it in preference to a home-grown tagging scheme, because exchange partners are more likely to understand it.

## Failure modes

- **Consent recorded, never evaluated.** The most common one. Test with a denied case in every enforcement point.
- **Labels lost in transformation.** An ETL job or format conversion drops security labels, so the policy has nothing to match.
- **Purpose of use not trustworthy.** Every request claims "treatment". Constrain purposes per client and audit them.
- **Stale consent copies.** Each system keeps its own copy and they diverge. Keep one source of truth and distribute decisions, not copies.
- **Scanned PDFs only.** A signed form with no computable record cannot drive enforcement. Keep the document as `source` and encode the rules.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise: rewrite the JSON example as a research consent that permits purpose `HRESCH` for one named study organisation, for data from 2020 onward only (`dataPeriod`), expiring on a fixed date. Then write five test requests with expected permit or deny results, including one after expiry and one from a different research organisation.

## Design guidance

1. **Model consent as data.** Use the FHIR `Consent` shape even without a FHIR server, and state the FHIR version.
2. **Centralise the decision, distribute the enforcement.** One policy decision service, called at capture, exchange, API and data platform.
3. **Design revocation on day one**, per regime, including propagation lag, deletion duties and derived data.
4. **Do not default to maximum granularity.** Each added dimension multiplies test cases and patient-facing choices.
5. **Log every decision** with the consent version that produced it.
6. **Trade-off:** query-time evaluation is always current but adds latency to every request; cached or precomputed decisions are fast but lag behind revocation. Choose per enforcement point.

## Check yourself

1. Which element says what kind of consent a FHIR R4 `Consent` is, and what happened to it in R5?
2. In the worked example, why is a research request denied even though no rule mentions research?
3. Name the four enforcement points and say why SMART scopes alone are not consent enforcement.
4. A patient revokes consent. What changes under HIPAA and Part 2, and what extra duty can arise under GDPR?
5. What exactly did the 2024 Part 2 rule say about segmentation, and for which recipients?
6. Why should consent decisions come from one service and not four implementations?

## Further reading

- [HL7 FHIR R4 — Consent resource](https://hl7.org/fhir/R4/consent.html) and the [R5 version](https://hl7.org/fhir/R5/consent.html)
- [IHE Privacy Consent on FHIR (PCF)](https://profiles.ihe.net/ITI/PCF/)
- [HL7 FHIR Data Segmentation for Privacy implementation guide](https://hl7.org/fhir/uv/security-label-ds4p/) · [DS4P product brief](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=354)
- [42 CFR 2.31 — consent requirements](https://www.ecfr.gov/current/title-42/section-2.31)
- [GDPR Article 7 — conditions for consent](https://gdpr-info.eu/art-7-gdpr/)
- [De-identification and consent](./04-deidentification-consent.md) · [Behavioral health data architecture](./07-behavioral-health-data.md)
- [HIE architecture](../08-integration/06-hie-architecture.md) · [USCDI, information blocking and TEFCA](../02-interoperability/16-uscdi-tefca-labs.md)
