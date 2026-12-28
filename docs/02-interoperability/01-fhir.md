# FHIR R4

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Describe the FHIR resource model and use the FHIR REST API to read, search and write clinical data.
- Run a Bulk Data export correctly and say when to use it instead of the REST API.
- Explain which FHIR standards US rules require of certified EHRs and payers, and which implementation guides are only recommended.
- Choose between FHIR and HL7v2 for an integration, and name the event-driven options FHIR adds (Subscriptions, CDS Hooks).

## What FHIR is

**Fast Healthcare Interoperability Resources (FHIR)** is an HL7 standard for representing and exchanging health information as **resources** over a RESTful HTTP API. The first trial-use release appeared in 2014; **R4 (4.0.1, October 2019)** was the first release with normative content and is the one in production almost everywhere.

FHIR is approachable for anyone with REST experience:

- Resources are JSON (or XML) objects with a predictable structure.
- The API is standard REST: GET, POST, PUT, PATCH, DELETE.
- Resources link to each other by reference.
- Search uses URL query parameters: `GET /Observation?patient=123&code=http://loinc.org|8302-2`.

> **Which version?** Build on **R4**. It is the version US rules name (FHIR 4.0.1) and every published US Core release is built on it. **R4B** (2022) and **R5** (2023) are trial-use releases with limited production adoption. **R6**, which HL7 intends to be the first fully normative release, is in its second full ballot; HL7 expects at least one more ballot and has committed to no release date. Default to R4 and treat later versions as a planned migration. [FHIR version migration & compatibility](./15-fhir-version-migration.md) covers what changes and how to run versions side by side.

## The FHIR resource model

Everything is a **resource**: a unit of clinical or administrative information with a `resourceType`, an `id` and typed elements. Resources reference each other instead of embedding:

```mermaid
flowchart LR
  Pat["Patient<br/>id 123<br/>name, birth date, identifiers"] --> Enc
  Enc["Encounter<br/>subject Patient/123<br/>status, class, period"] --> Obs
  Enc --> Cond
  Enc --> Med
  Obs["Observation<br/>subject Patient/123<br/>encounter Encounter/456<br/>code (LOINC), value, unit"]
  Cond["Condition<br/>subject Patient/123<br/>code (SNOMED CT), onset"]
  Med["MedicationRequest<br/>subject Patient/123<br/>medication (RxNorm), dosage"]
```

The resources an HLS architect meets first:

| Resource | What it represents |
| --- | --- |
| **Patient** | Demographics, identifiers, contact details |
| **Encounter** | A visit, admission or telehealth session |
| **Observation** | Lab results, vital signs, survey answers (usually LOINC) |
| **Condition** | Diagnoses and problems (SNOMED CT or ICD-10-CM) |
| **MedicationRequest** | A prescription or medication order (RxNorm) |
| **DiagnosticReport** | A report (lab panel, radiology read) grouping Observations |
| **DocumentReference** | A pointer to a document (clinical note, PDF, C-CDA) |
| **ExplanationOfBenefit** | An adjudicated claim, the core of payer data |
| **Bundle** | A container: search results, transactions, documents, messages |

An HL7v2 `ADT^A01` admission maps at minimum to a **Patient** and an **Encounter** (plus Provenance if you keep the event's origin); [HL7v2 messaging](./00-hl7v2.md) has the segment-level mapping.

## Key API patterns

```http
# Read one resource by id
GET /Patient/123

# Search by business identifier (system|value)
GET /Patient?identifier=http://hospital.example.org/mrn|MRN12345

# Observations for a patient on or after a date, 100 per page
GET /Observation?patient=123&date=ge2026-01-01&_count=100

# Bring referenced resources back in the same Bundle
GET /MedicationRequest?patient=123&_include=MedicationRequest:medication

# Create
POST /Observation
Content-Type: application/fhir+json

# Conditional update: create or update by business identifier (idempotent)
PUT /Patient?identifier=http://hospital.example.org/mrn|MRN12345

# Atomic multi-resource write: POST a Bundle of type "transaction" to the base
POST /

# Everything in one patient's compartment
GET /Patient/123/$everything
```

Three behaviours catch new teams:

- **Search results are paged.** A search returns a `Bundle` with at most one page of entries and a `link` with relation `next`. A client that reads only the first page silently loses data.
- **Search parameters are not element names.** `patient`, `date` and `category` are defined per resource type; a server lists the ones it supports in its CapabilityStatement (`GET /metadata`).
- **Writes are versioned.** Each update creates a new `meta.versionId`. Use `If-Match` with the version ETag for updates that must not overwrite someone else's change.

### Worked example: Bulk Data export

The REST API is for one patient at a time. For populations, the **Bulk Data Access** guide defines an asynchronous export to NDJSON files. Three endpoints exist: `[base]/$export` (everything), `[base]/Patient/$export` (data for **all patients**, across many resource types, not just Patient resources) and `[base]/Group/[id]/$export` (data for the members of a Group).

**1. Kick off**, with a backend-services token ([SMART](./05-smart-on-fhir.md)):

```http
GET /Group/diabetes-registry/$export?_type=Patient,Observation,Condition&_since=2026-12-01T00:00:00Z
Accept: application/fhir+json
Prefer: respond-async
Authorization: Bearer eyJ...
```

The server answers `202 Accepted` with a `Content-Location` header: the status URL.

This `GET` form is the 1.0.0 style that certification requires. Bulk Data **4.0.0 removes it**: a 4.0.0 server takes only `POST` to the same path, with `Content-Type: application/fhir+json` and the parameters in a body:

```json
{ "resourceType": "Parameters", "parameter": [
  { "name": "_type", "valueUri": "Patient" },
  { "name": "_type", "valueUri": "Observation" },
  { "name": "_type", "valueUri": "Condition" },
  { "name": "_since", "valueInstant": "2026-12-01T00:00:00Z" } ] }
```

**2. Poll** the status URL. While the job runs it returns `202`, often with `X-Progress` and `Retry-After`. Honour `Retry-After`; servers answer `429` to impatient clients.

**3. Download.** When complete, the status URL returns `200` with a manifest:

```json
{
  "transactionTime": "2026-12-21T02:00:07Z",
  "request": "https://ehr.example.org/fhir/Group/diabetes-registry/$export?_type=Patient,Observation,Condition",
  "requiresAccessToken": true,
  "output": [
    { "type": "Patient", "url": "https://ehr.example.org/bulk/job-81/patient_1.ndjson" },
    { "type": "Observation", "url": "https://ehr.example.org/bulk/job-81/observation_1.ndjson" }
  ],
  "error": []
}
```

Fetch each file (with the token when `requiresAccessToken` is true), then use `transactionTime` as the `_since` of the next run. US certification requires Bulk Data 1.0.0 with **group export**; newer releases of the guide exist (4.0.0 was published in December 2026), so check which one a server implements. A [4.0.0](https://build.fhir.org/ig/HL7/bulk-data/en/changes.html) manifest has no `request` element and calls the `error` array `outcome`. In practice exports of large groups can take hours, and some servers allow only one job at a time, so schedule them and design for retry.

## Events: Subscriptions and CDS Hooks

REST and bulk export are pull. FHIR has two push mechanisms worth knowing:

- **Subscriptions.** A server notifies a client when data matching a topic changes. The mechanism differs between R4 and R5, and the *Subscriptions R5 Backport* guide brings topic-based subscriptions to R4 servers; see [version migration](./15-fhir-version-migration.md).
- **CDS Hooks** (current release 2.0.1). The EHR calls an external decision-support service at defined points in the workflow, such as `patient-view`, `order-select` and `order-sign`, sending context and prefetched FHIR data; the service returns **cards** with information, suggestions or a link to launch a SMART app. It is how the Da Vinci prior-authorization guides surface payer requirements at order time.

Both are named in ONC's API standards (45 CFR 170.215), although support still varies by EHR and site. Inside hospitals, HL7v2 remains the dominant event feed.

## FHIR and HL7v2

| Dimension | HL7v2 | FHIR R4 |
| --- | --- | --- |
| **Transport** | MLLP over TCP | HTTPS REST |
| **Format** | Pipe-delimited segments | JSON or XML |
| **First released** | 1988 (version 2.0) | 2014 (trial use); R4 in 2019 |
| **Deployment** | Ubiquitous inside hospitals | Required for certified EHR and payer APIs; the default for apps |
| **Tooling** | Integration engine | Any HTTP client |
| **Semantics** | Loose (local variation, Z-segments) | Resource model constrained by implementation guides |
| **Use for** | Real-time event feeds (ADT, orders, results) | Apps, patient and payer access, analytics, AI |

**Practical rule:** you will consume HL7v2 *from* hospital systems and produce FHIR *for* downstream consumers. Converting one to the other is among the most common provider-side integration tasks.

## Implementation guides, profiles and extensions

Base FHIR's weakness for interoperability is that almost every element is optional and repeatable. Two systems can both be valid FHIR and still not exchange usefully. An **implementation guide (IG)** turns flexible FHIR into a contract.

- **Profile**: a `StructureDefinition` that constrains a resource: makes elements required, binds a coded element to a value set, or marks elements **Must Support**. Profiles can only narrow base FHIR.
- **Extension**: the standard way to add data FHIR does not model, identified by a canonical URL (US Core race and ethnicity are extensions). Reuse published extensions before inventing your own.
- **Pitfalls**: over-constraining (real data fails validation), under-constraining (consumers can rely on nothing) and private extensions nobody else understands.

```mermaid
flowchart LR
  Base["Base FHIR<br/>(mostly optional)"] -->|"profile constrains"| Prof["Profiled resource<br/>(required, bound, must support)"]
  Base -->|"extension adds"| Ext["Extension<br/>(canonical URL)"]
  Prof --> Val["Validate against the IG"]
  Ext --> Val
```

Key guides for the US market:

| IG | What it covers | Standing |
| --- | --- | --- |
| **US Core** | Profiles implementing USCDI | Required for ONC certification (version 6.1.0 as of December 2026) |
| **SMART App Launch** | OAuth 2.0 authorization and launch context | Required for ONC certification (2.0.0) |
| **Bulk Data Access** | Asynchronous population export | Required for ONC certification (1.0.0, group export) |
| **CARIN Blue Button** | Claims and encounter data as `ExplanationOfBenefit` for the payer Patient Access API | Recommended by CMS, not required |
| **Da Vinci PDex** | Payer-held clinical data and payer-to-payer exchange | Recommended by CMS, not required |
| **Da Vinci CRD, DTR, PAS** | Electronic prior authorization | Recommended by CMS, not required |
| **mCODE** | Oncology data elements | Voluntary; see [oncology data](./10-oncology-data.md) |

"Supports FHIR" means nothing without the IG and its version. [FHIR profiles & regulation](./06-fhir-profiles-us-ca.md) has the dated mandate table.

## Regulatory mandate

- **ONC certification, 45 CFR 170.315(g)(10).** Certified EHR technology must offer a standardized FHIR R4 API with US Core, SMART App Launch and Bulk Data. The HTI-5 final rule (effective 28 December 2026) removed many certification criteria and kept this one.
- **CMS payer rules.** The 2020 Interoperability and Patient Access rule required Medicare Advantage, Medicaid, CHIP and federal-exchange plans to offer a FHIR Patient Access API covering claims, encounters and clinical data they hold. CMS-0057-F adds Provider Access, Payer-to-Payer and Prior Authorization APIs, generally from 1 January 2027. The rules mandate FHIR 4.0.1, US Core and SMART; the IGs above are recommended. A 2026 proposal (CMS-0062-P) would make them mandatory and is not final.
- **Information blocking.** The 21st Century Cures Act prohibits practices that interfere with access, exchange or use of electronic health information.

These rules are why nearly every US health system and payer has a FHIR endpoint. The open questions are which IG, which version, and how well.

## Failure modes

- **First-page-only clients** that ignore `next` links.
- **Assuming a search parameter exists.** Unsupported parameters may be ignored, returning far more than intended. Check the CapabilityStatement and the `self` link the server echoes.
- **Using REST loops for population pulls.** Thousands of per-patient searches hit rate limits and miss deletions; use Bulk Data.
- **Dangling references** after partial loads: an Observation whose Patient was never ingested.
- **Local codes in standard elements.** A `code` with only a site-specific system validates as FHIR and is useless downstream; see [terminologies](./03-terminologies.md).
- **Version assumptions.** R4 resources sent to an R5 parser, or the reverse, fail on renamed elements.

## Lab

The public HAPI FHIR R4 test server needs no account. It holds synthetic and user-submitted test data: never send PHI to it.

```bash
curl -s 'https://hapi.fhir.org/baseR4/Patient?_count=2' | jq '{total: .total, links: [.link[].relation], names: [.entry[].resource.name]}'
curl -s 'https://hapi.fhir.org/baseR4/metadata' | jq '.rest[0].resource[] | select(.type=="Observation") | [.searchParam[].name]'
```

1. Follow the `next` link from the first command until it disappears; count the pages you would have lost.
2. From the second command, pick two Observation search parameters and build a query with them.
3. POST a transaction Bundle containing a Patient and an Observation that references it by `urn:uuid`, then read both back.
4. Run the SMART app in [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) (`smart-app/`) to see the same reads made with a scoped token.

## Design guidance

- Default to R4, name the IG and version in every interface agreement, and validate against the profile, not base FHIR.
- Use REST for single-patient, real-time access and Bulk Data for populations; never loop REST for analytics.
- Make writes idempotent with conditional create or update on a business identifier.
- Read the CapabilityStatement at connection time and fail loudly when a needed interaction or search parameter is missing.
- Page fully, honour `Retry-After`, and treat `429` and `5xx` as normal events with backoff.
- Keep the source `meta.versionId` and `lastUpdated` with ingested data so changes can be traced.

## Check yourself

1. A payer must give members access to their claims. Which FHIR resource carries an adjudicated claim, which IG does CMS recommend for it, and is that IG mandatory?
2. Your analytics platform needs a nightly snapshot of Observations for 500,000 patients. REST loop or Bulk Data? Which headers does the kick-off request need, and what do you get back?
3. What does `GET /Patient/$export` return: Patient resources only, or more?
4. A hospital sends an ADT^A01. Which FHIR resources does it map to at minimum?
5. What is the difference between a profile and an extension?
6. Name the two FHIR push mechanisms in this chapter and one use for each.

## Further reading

- [HL7 FHIR R4 specification](https://hl7.org/fhir/R4/) · [RESTful API](https://hl7.org/fhir/R4/http.html) · [Search](https://hl7.org/fhir/R4/search.html)
- [Bulk Data Access](https://hl7.org/fhir/uv/bulkdata/) · [export operation (STU 2 text)](https://hl7.org/fhir/uv/bulkdata/STU2/export.html)
- [US Core](https://www.hl7.org/fhir/us/core/) · [CARIN Blue Button](https://hl7.org/fhir/us/carin-bb/) · [Da Vinci PDex](https://hl7.org/fhir/us/davinci-pdex/)
- [CDS Hooks](https://cds-hooks.hl7.org/) · [Subscriptions R5 Backport](https://hl7.org/fhir/uv/subscriptions-backport/)
- [CMS: API standards and recommended IGs](https://www.cms.gov/priorities/burden-reduction/overview/interoperability/implementation-guides-standards/application-programming-interfaces-apis-relevant-standards-implementation-guides-igs)
- [45 CFR 170.215: API standards adopted by ONC](https://www.ecfr.gov/current/title-45/section-170.215)
