# FHIR version migration & compatibility: R4, R4B & R5

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- State what R4, R4B and R5 each are (version number, HL7 status) and what changed between them.
- Explain why, in the US, the migration you actually face is a **US Core** version change on R4 rather than a FHIR core change.
- Use topic-based Subscriptions on an R4 server through the Backport IG.
- Design a coexistence architecture that keeps version handling at the boundary, and name the ways it fails.

## Why this is a design problem, not a trivia question

[FHIR](./01-fhir.md) is a sequence of releases, and every mandate targets a specific one. A team
that treats "FHIR" as version-less eventually ships an integration that "supports FHIR" and still
fails a partner's conformance test because the shapes don't match. The practical question is
"which version, which implementation guide version, and how do we keep the old one working
while the ecosystem moves."

```mermaid
flowchart TB
  R4["R4 — 4.0.1<br/>mixed normative and trial use<br/>target of US, Canadian and CMS mandates"]
  R4B["R4B — 4.3.0<br/>trial-use changes only<br/>medication definition, evidence, subscription topics"]
  R5["R5 — 5.0.0<br/>trial use<br/>breaking changes to Encounter, MedicationRequest and others"]
  R6["R6 — in normative ballot<br/>no release date committed"]
  R4 -->|"compatible outside the changed modules"| R4B
  R4B -->|"breaking changes"| R5
  R5 -.->|"breaking changes allowed again"| R6
```

## What each release actually is

| Release | Version | HL7 label | What that means for you |
| --- | --- | --- | --- |
| **R4** | 4.0.0 (Dec 2018), 4.0.1 (Oct 2019) | Mixed normative and trial use | The version regulation names. Only part of it is normative. |
| **R4B** | 4.3.0 (May 2022) | Trial-use changes only | R4 with three modules reworked. Not a safe drop-in for those modules. |
| **R5** | 5.0.0 (Mar 2023) | Trial use (STU) | Breaking changes to resources you use daily. Thin production adoption. |
| **R6** | 6.0.0-ballot5 (Jul 2026) | Second full normative ballot | Not a build target. Watch it. |

**R4 is not "all normative".** HL7 publishes it as *mixed normative and STU*. `Patient`,
`Observation` and core infrastructure resources (for example `Bundle`, `CapabilityStatement`,
`StructureDefinition`, `CodeSystem` and `ValueSet`) are normative, so HL7's inter-version rules protect them. `Encounter`
(maturity level 2), `Condition` and `MedicationRequest` (level 3) are trial use in R4. That is
exactly why R5 was allowed to reshape them. The stability you rely on in practice comes less from
the core spec than from regulation pinning R4: 45 CFR 170.215 adopts FHIR 4.0.1, US Core 6.1.0
and SMART App Launch 2.0.0 for ONC certification (see
[FHIR profiles & regulation](./06-fhir-profiles-us-ca.md)).

**R4B is not strictly additive.** HL7 describes it as changes to a few selected modules with
compatibility preserved everywhere else, and says most implementers see no functional difference.
Inside those modules it breaks:

- **Medication definition** — three resources reworked and renamed (`MedicinalProduct` became
  `MedicinalProductDefinition`, `MedicinalProductIngredient` became `Ingredient`,
  `SubstanceSpecification` became `SubstanceDefinition`), five added, and fourteen removed (the
  rest of the `MedicinalProduct*` family and six `Substance*` resources).
- **Evidence** — `Evidence` and `EvidenceVariable` reworked, `Citation` and `EvidenceReport` added,
  `EffectEvidenceSynthesis` and `RiskEvidenceSynthesis` removed.
- **Exchange** — `SubscriptionTopic` and `SubscriptionStatus` added.
- **General** — the `CodeableReference` and `RatioRange` data types and the `NutritionProduct`
  resource added.

So a clinical data platform can treat R4B as "R4 plus subscription topics". A regulatory or
drug-information platform using the IDMP-style medication resources cannot: for it R4 to R4B is a
real migration with sixteen resource types gone.

**R5 is a trial-use release**, not a normative one. `SubscriptionTopic` is maturity level 2 and
`EncounterHistory` level 0 in R5. Mandates in the US and Canada stay on R4, so R5 matters when a
specific vendor, research platform or implementation guide has adopted it early.

**R6** is being balloted with the whole implementable specification marked normative. The July 2026
ballot notes say another ballot is certain to follow, and give no publication date. Two details
matter to anyone who jumped to R5: because R5 was not normative, R6 may break R5 content, and
immature resources (including `EncounterHistory`) have been moved out of the core specification
into incubator guides. Skipping R5 and going from R4 to R6 later is a defensible plan.

### The older versions have not gone away

DSTU2 (1.0.2) and STU3 (3.0.x) still exist in production. Epic's public endpoint page lists
sandbox base URLs for R4, STU3 and DSTU2 and still offers a deprecated DSTU2-only endpoint list
for older apps. Oracle Health ended support for its DSTU 2 Millennium APIs in December 2025 and
told developers to move their applications to R4.
A DSTU2 integration differs in resource names as well as elements: DSTU2 `MedicationOrder`
became `MedicationRequest` in STU3. Inventory which of your interfaces are on these versions
before a vendor's retirement notice does it for you.

## What breaks between R4 and R5

All rows below come from the "R4 differences" section on each R5 resource page.

| Area | R4 | R5 | Consequence |
| --- | --- | --- | --- |
| `Encounter.status` | `planned`, `arrived`, `triaged`, `in-progress`, `onleave`, `finished`, `cancelled` … | `arrived`, `triaged`, `onleave`, `finished` removed; `on-hold`, `discharged`, `completed`, `discontinued` added | A status filter for `finished` matches nothing on R5 |
| `Encounter.class` | `Coding`, 1..1 | `CodeableConcept`, 0..* | Code reading `class.code` breaks; class may be absent |
| Encounter timing and stay | `period`, `hospitalization` | `actualPeriod`, `admission` | Length-of-stay logic silently returns nulls |
| Encounter history | `statusHistory`, `classHistory` on the resource | deleted; moved to the separate `EncounterHistory` resource | A second query is needed, and the resource is level 0 |
| `MedicationRequest` medication | `medicationCodeableConcept` or `medicationReference` | one `medication` element of type `CodeableReference` | Different JSON key and nesting |
| Reasons (several resources) | `reasonCode` + `reasonReference` | one `reason` element of type `CodeableReference` | Two-field code never populates the merged field |
| Subscriptions | Query-defined `Subscription` | Topic-based `SubscriptionTopic` + reshaped `Subscription` | See below |

The same order for the same drug, in each version:

```json
{ "resourceType": "MedicationRequest",
  "medicationCodeableConcept": { "coding": [ { "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "860975" } ] },
  "reasonReference": [ { "reference": "Condition/dm2" } ] }
```

```json
{ "resourceType": "MedicationRequest",
  "medication": { "concept": { "coding": [ { "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "860975" } ] } },
  "reason": [ { "reference": { "reference": "Condition/dm2" } } ] }
```

A parser written for the first shape does not fail on the second. It returns an order with no
drug and no indication, which is worse than failing. "R5-ready" code cannot be produced by
changing a version string.

## Subscriptions: three generations, not two

R4 already has push. The R4 `Subscription` resource is a push-based mechanism: the client posts a
search-criteria string, and the server sends a notification over a channel (`rest-hook`,
`websocket`, `email`, `sms` or `message`) when a matching resource is created or updated. The
Backport IG lists why that design was replaced: it is hard to run at scale because the server
re-evaluates a query per subscription, servers cannot advertise what they support, events carry
little detail, notifications cannot be batched, and clients usually have to re-query.

| Generation | Where | How a subscription names what it wants |
| --- | --- | --- |
| Query-defined | DSTU2 to R4 core | Search string in `Subscription.criteria` |
| Topic-based, backported | R4 and R4B with the [Subscriptions R5 Backport IG](https://hl7.org/fhir/uv/subscriptions-backport/) | Canonical URL of a topic in `Subscription.criteria`, plus extensions |
| Topic-based, native | R5 | `Subscription.topic`, with `SubscriptionTopic` resources |

Version 1.1.0 of the Backport IG (January 2023) added explicit support for R4 alongside R4B, and
ONC has adopted that version at 45 CFR 170.215(h) as the standard for API-based event
notifications. So an R4 server can offer topic-based subscriptions. What an R4 server cannot do
is accept client-defined topics, because `SubscriptionTopic` does not exist in R4. Topics are
pre-defined by the server, referenced by URL, and advertised through an extension on the
`CapabilityStatement`. Notifications are `history` Bundles whose first entry is a `Parameters`
resource in R4 and a `SubscriptionStatus` resource in R4B.

A topic-based subscription on an R4 server (adapted from the IG's example):

```json
{
  "resourceType": "Subscription",
  "meta": { "profile": [ "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-subscription" ] },
  "status": "requested",
  "reason": "Notify care management of admissions for one patient",
  "criteria": "http://hl7.org/SubscriptionTopic/admission",
  "_criteria": { "extension": [ {
    "url": "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-filter-criteria",
    "valueString": "Encounter?patient=Patient/123" } ] },
  "channel": {
    "type": "rest-hook",
    "endpoint": "https://example.org/fhir-notify/7f3a",
    "payload": "application/fhir+json",
    "_payload": { "extension": [ {
      "url": "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-payload-content",
      "valueCode": "id-only" } ] },
    "extension": [ {
      "url": "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-heartbeat-period",
      "valueUnsignedInt": 86400 } ]
  }
}
```

`id-only` keeps PHI out of the notification body: the receiver gets resource ids and fetches the
content under its own authorization. The build-out is in
[Event-driven & real-time architecture on modern infra](../08-integration/09-event-streaming-modern-infra.md).

## In the US, the migration is US Core, not FHIR core

Every published US Core release, including the 10.0.0 ballot, is built on FHIR 4.0.1. What moves
each year is the profile set.

| US Core | Published | USCDI it enables | Status as of December 2026 |
| --- | --- | --- | --- |
| 3.1.1 | Jun 2020 | v1 | Adoption expired 1 Jan 2026 |
| 6.1.0 | Jun 2023 | v3 | **Certification baseline** (45 CFR 170.215(b)(1)(ii)) |
| 7.0.0 | May 2024 | v4 | Not required |
| 8.0.1 | Dec 2025 | v5 | Not required |
| 9.0.0 | May 2026 | v6 | Voluntary: approved with USCDI v6 in the 2026 SVAP cycle, usable from 29 Aug 2026 |
| 10.0.0-ballot | Nov 2026 | v7 | In ballot |

These are not cosmetic updates. US Core 5.0.0 split the single Condition profile into *Condition
Encounter Diagnosis* and *Condition Problems and Health Concerns*. US Core 6.0.0 replaced the
Observation Survey and SDOH Assessment profiles with *Observation Screening Assessment*, and the
Social History profile with *Simple Observation*. Profile canonical URLs changed, so a client that
searches by `_profile`, or a validator pinned to the old package, breaks without any change to
the FHIR version. A server that moved from 3.1.1 to 6.1.0 for the January 2026 deadline went
through a real migration while its `fhirVersion` stayed `4.0.1`. Check
[the US Core version history](https://hl7.org/fhir/us/core/history.html) and
[ONC's SVAP page](https://healthit.gov/certification-health-it/certification-criteria/standards-version-advancement-process-svap/)
for the current list.

## Coexistence: the pattern that works

Isolate version handling at the boundary and keep the internal model on one version.

```mermaid
flowchart TB
  PA["Partner A<br/>R4 and US Core 6.1.0"] --> AD
  PB["Partner B<br/>DSTU2 legacy endpoint"] --> AD
  PC["Partner C<br/>R5 early adopter"] --> AD
  AD["Version adapters at the boundary<br/>one per source version"] --> CAN["Canonical store pinned to R4<br/>source version kept with each record"]
  CAN --> APPS["Apps, analytics, AI"]
```

1. **Pin one internal version: R4.** It is what the guides you must conform to target.
2. **Negotiate the version, don't assume it.** HL7 defines three ways to identify a version:
   `CapabilityStatement.fhirVersion`, the `fhirVersion` MIME-type parameter, and a
   version-specific profile in `meta.profile`. Most servers use a separate base URL per version;
   some serve several on one endpoint and expose a `$versions` operation.

   ```bash
   curl -s -H 'Accept: application/fhir+json; fhirVersion=4.0' \
     'https://fhir.example.org/metadata?_elements=fhirVersion,implementationGuide'
   ```

   If the returned `fhirVersion` is not the one you asked for, the server ignored the parameter.
3. **Translate at the edge.** One thin adapter per source version maps onto the canonical R4
   shape — the same discipline as [HL7v2 to FHIR](./00-hl7v2.md) conversion.
4. **Store the source version with every record**, as HL7's own guidance on managing multiple
   versions recommends, so a reader knows which parser to use.
5. **Validate against the exact core version and IG package you claim**, in CI, with the official
   validator.
6. **Use HL7's cross-version assets as a bridge.** HL7 publishes R4-to-R5 maps, and every element
   of every release has a derivable extension URL
   (`http://hl7.org/fhir/5.0/StructureDefinition/extension-Encounter.subjectStatus` carries an R5
   element inside an R4 resource). HAPI FHIR ships a version-converter module
   (`hapi-fhir-converter`), which its own documentation labels experimental.

### How this fails in production

- **Silent loss on down-conversion.** An R5 element with no R4 home is dropped unless the adapter
  writes a cross-version extension. Round-trip a sample through R5 → R4 → R5 and diff it.
- **Lossy up-conversion.** R4 `finished` no longer exists in R5, which has two candidate codes
  (`completed`, `discharged`). Pick a rule, write it down, and apply it everywhere.
- **Identity drift.** HL7 notes that separate endpoints per version give the same record a
  different identity on each. Key on business identifiers, not on server URLs.
- **Search drift.** Renamed elements change search parameters and FHIRPath in
  [SQL-on-FHIR views](./07-sql-on-fhir.md). Queries return empty sets, not errors.
- **Profile drift without version drift.** A US Core upgrade changes `meta.profile` values while
  `fhirVersion` stays the same. Alert on IG package version, not only FHIR version.

## Lab

Self-contained, against the public HAPI FHIR test server (synthetic data only, never PHI):

1. Fetch `https://hapi.fhir.org/baseR4/metadata?_elements=fhirVersion` and the same path under
   `baseR4B`, `baseR5` and `baseDstu3`. Record the four `fhirVersion` values.
2. Read one `MedicationRequest` and one `Encounter` from `baseR4` and from `baseR5`. List every
   element whose name or type differs, and check your list against the R5 difference tables.
3. Write the mapping rule for `Encounter.status` from R5 back to R4, and note which R5 values
   have no clean R4 equivalent.
4. Take the Subscription above and list what you must confirm in the target server's
   `CapabilityStatement` before posting it (FHIR version, whether the topic URL is advertised,
   and whether the backport Subscription profile and the `rest-hook` channel are supported).

## Design guidance

1. **Default to R4 and the regulated US Core version** for anything a regulator will ask about.
2. **Treat R4B as safe only outside medication definition and evidence**; inside them, plan a migration.
3. **Use the Backport IG for event notification on R4** before considering an R4B or R5 server.
4. **Never let one partner's version dictate the canonical model.** Put it in an adapter.
5. **Budget dual-version support as a standing cost.** Version skew among partners is permanent.
6. **Track IG package versions as closely as FHIR versions**, and keep an inventory of DSTU2 and
   STU3 interfaces with their vendors' retirement dates.
7. **Do not plan an R5 platform migration to prepare for R6.** R6 may break R5 content.

## Check yourself

1. A colleague says "R4B only adds things, so upgrading is free." Give two resource families for
   which that is false.
2. Which R4 resources named in this chapter are normative, and which are trial use? Why does that
   explain the R5 breaking changes?
3. A partner's `CapabilityStatement` reports `fhirVersion: 5.0.0`. Name two element-level changes
   to handle before mapping their `MedicationRequest` and `Encounter` data into an R4 store.
4. Your server is R4. Can it offer topic-based subscriptions, and what can it not do that an R4B
   server can?
5. A server's `fhirVersion` did not change, but a client's `_profile` search started returning
   nothing after a vendor upgrade. What most likely changed?

## Further reading

- [HL7 — R4B explanation: changes between R4 and R4B](https://hl7.org/fhir/R4B/r4b-explanation.html)
- [HL7 — R5 version management policy and maturity levels](https://hl7.org/fhir/R5/versions.html) · [Managing multiple FHIR versions](https://hl7.org/fhir/R5/versioning.html)
- [HL7 — R5 Encounter (see "R4 differences")](https://hl7.org/fhir/R5/encounter.html) · [R5 MedicationRequest](https://hl7.org/fhir/R5/medicationrequest.html) · [R4 to R5 maps](https://hl7.org/fhir/R5/r4maps.html)
- [HL7 — R6 ballot introduction (July 2026)](https://hl7.org/fhir/6.0.0-ballot5/ballot-intro.html) · [Directory of published FHIR versions](https://hl7.org/fhir/directory.html)
- [HL7 — Subscriptions R5 Backport IG](https://hl7.org/fhir/uv/subscriptions-backport/) · [R4 Subscription](https://hl7.org/fhir/R4/subscription.html)
- [HL7 — US Core version history](https://hl7.org/fhir/us/core/history.html) · [US Core 6.1.0 change log](https://hl7.org/fhir/us/core/STU6.1/changes.html)
- [45 CFR 170.215 — API standards adopted for certification](https://www.ecfr.gov/current/title-45/section-170.215) · [HAPI FHIR — version converters](https://hapifhir.io/hapi-fhir/docs/model/converter.html)
- [Oracle Health — DSTU 2 end-of-support notice](https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfdap/dstu2_overview.html) · [Epic — endpoint list by version](https://open.epic.com/MyApps/Endpoints)
- [FHIR profiles & regulation: US & Canada](./06-fhir-profiles-us-ca.md)
