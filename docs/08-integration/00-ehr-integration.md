# EHR integration

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Map the ways to integrate with an EHR and choose the right one for reading, reacting, writing or embedding.
- Explain what an interface engine does and name the products you will meet.
- Describe the integration surfaces Epic, Oracle Health and other vendors expose, standard and proprietary.
- Read a CDS Hooks exchange and say who calls whom.

## The EHR is the centre of gravity

In provider settings the EHR (Epic, Oracle Health, MEDITECH, athenahealth and others) is the
system of record and the clinician's workspace. Almost every provider-facing solution must
integrate with it. The question is how, and the answer depends on whether you are reading
data, reacting to events, writing back, or appearing inside the clinician's workflow.

```mermaid
flowchart TB
  EHR["EHR<br/>system of record"]
  EHR -->|"HL7v2 over MLLP"| Eng["Interface engine"]
  Eng --> Down["Lab, imaging, billing,<br/>data platform"]
  EHR -->|"FHIR R4 API"| App["External app or service"]
  EHR -->|"Bulk export"| Lake["Analytics lakehouse"]
  EHR -->|"SMART launch"| Emb["Embedded app"]
  EHR -->|"CDS Hooks request"| CDS["CDS service"]
  CDS -->|"cards"| EHR
```

## The integration options

| Mechanism | Use it for | Notes |
| --- | --- | --- |
| **[HL7v2](../02-interoperability/00-hl7v2.md) over MLLP** | Real-time events: admissions (ADT), orders (ORM, OML), results (ORU), scheduling (SIU), charges (DFT) | Still the operational backbone. Always through an interface engine. |
| **[FHIR](../02-interoperability/01-fhir.md) R4 API** | App reads and limited writes, patient access | Certified EHRs must expose one (ONC § 170.315(g)(10)); see [USCDI and TEFCA](../02-interoperability/16-uscdi-tefca-labs.md) for the current baseline and the HTI-5 changes. |
| **Bulk Data `$export`** | Population extracts for analytics | Asynchronous NDJSON files, authorized with SMART Backend Services. |
| **[SMART on FHIR](../02-interoperability/05-smart-on-fhir.md) launch** | An app inside the EHR session | OAuth 2.0 plus launch context. Build guide: [Building a SMART app](./08-building-smart-app.md). |
| **CDS Hooks** | Decision support at a workflow moment | The EHR calls your service; you return cards. |
| **FHIR Subscriptions** | Event push without polling | Support is uneven; see [event streaming](./09-event-streaming-modern-infra.md). |
| **Proprietary web services** | Functions the standards do not cover (scheduling, billing, write-back) | Vendor-specific contracts and licensing. |
| **Reporting database extracts** | Deep analytics on the customer's own data | Reached through the health system's data team, not a vendor API. |

## Interface engines

Almost no hospital connects systems directly. An **interface engine** terminates MLLP
connections, queues messages durably, routes one inbound feed to many consumers, transforms
between message versions and local variants, and gives operations staff a console to monitor,
hold and replay messages. Every lab, imaging, pharmacy, billing and device feed in a hospital
runs through it, and the integration team that owns it is the team you will work with most.

- **Commercial engines:** Rhapsody, Infor Cloverleaf and InterSystems products are names you
  will meet in US hospitals.
- **Mirth Connect** was the default open-source choice for years. NextGen made it
  commercial-only from version 4.6 in March 2025; 4.5.2 was the last open-source release. The
  community fork is the **Open Integration Engine** (MPL 2.0). A design that says "Mirth,
  because it is free" is out of date. See [on-prem and hybrid](../04-cloud-platforms/06-on-prem-hybrid.md).
- **Cloud services** do not replace the engine. Google Cloud's Healthcare API has an MLLP
  adapter; AWS HealthLake has none; in every cloud you still need routing, transformation and
  replay somewhere.

What goes wrong at this layer is operational, not conceptual: a downstream system is slow and
queues back up; a replay delivers duplicates to a consumer that is not idempotent; messages
arrive out of order (a result before its order, an update before the admission); a "standard"
field carries a local code after an upgrade. Design consumers to be idempotent on the sending
system plus the message control id (MSH-3, MSH-4 and MSH-10), to tolerate reordering, and to alert on queue depth and age.

## Vendor surfaces

- **Epic.** Standards-based APIs are documented at [Epic on FHIR](https://fhir.epic.com/); the
  wider catalogue of interface specifications and data-sharing playbooks is at
  [open.epic](https://open.epic.com/). As of December 2026 Epic states support for USCDI v5 and
  US Core 8 in its August 2026 release, ahead of the certification baseline. Proprietary web
  services run on a platform Epic calls **Interconnect** (SOAP and REST over HTTPS). Analytics
  teams work from the reporting databases, commonly **Clarity** (relational, loaded from the
  operational database) and **Caboodle** (a dimensional warehouse); these belong to the health
  system and are reached through its analysts and governance, not through an API key. Products
  are listed for customers in Epic's Showroom.
- **Oracle Health (formerly Cerner).** FHIR R4 and SMART for Millennium are documented under
  [Millennium Platform APIs](https://docs.oracle.com/en/industries/health/millennium-platform-apis/).
  The old `fhir.cerner.com` address now lands on a generic Oracle documentation index.
- **MEDITECH** offers its [Greenfield](https://ehr.meditech.com/ehr-solutions/greenfield-workspace)
  environment to API developers; **athenahealth** runs its own developer programme. Check each
  vendor's current documentation for which FHIR resources and writes are live.
- **All of them** still emit HL7v2 for downstream feeds. You will usually use both the API and
  the messaging.

**Do not assume where the EHR runs.** KLAS's *Epic in the Public Cloud 2024* (data collected
May to August 2024) found around 30 North American organizations live with Epic workloads in a
public cloud, all on AWS or Azure; of the 18 it interviewed, 10 ran full production there. Ask
the customer; do not pick a cloud for your integration on the assumption that the EHR is next
door.

## Worked example: a CDS Hooks exchange

CDS Hooks (current version 2.0.1, a Standard for Trial Use) reverses the usual direction: the
**EHR is the client**. At a defined moment (`patient-view`, `order-select` and `order-sign` are
the mature hooks) it POSTs to your service, which it discovered earlier at
`GET {baseUrl}/cds-services`.

```json
{
  "hook": "patient-view",
  "hookInstance": "d1577c69-dfbe-44ad-ba6d-3e05e953b2ea",
  "fhirServer": "https://ehr.example.org/fhir",
  "fhirAuthorization": {
    "access_token": "eyJhbG...",
    "token_type": "Bearer",
    "expires_in": 300,
    "scope": "patient/Patient.rs patient/Observation.rs",
    "subject": "screening-service"
  },
  "context": { "userId": "Practitioner/123", "patientId": "1288992", "encounterId": "89284" },
  "prefetch": {
    "patient": { "resourceType": "Patient", "id": "1288992", "birthDate": "1951-04-12" }
  }
}
```

Your service answers with zero or more cards:

```json
{
  "cards": [{
    "uuid": "4e0a3a1e-3283-4575-ab82-028d55fe2719",
    "summary": "Due for colorectal cancer screening",
    "indicator": "info",
    "source": { "label": "Preventive care service" },
    "links": [{ "label": "Open screening planner",
                "url": "https://app.example.org/launch", "type": "smart" }]
  }]
}
```

Things the example shows that matter in design:

- **Latency is a requirement.** The specification says services should answer in about
  500 ms, because the clinician is waiting. `prefetch` exists so the EHR sends the data you
  declared you need and you avoid extra FHIR calls.
- **Trust runs both ways.** The EHR signs a JWT on each call and your service validates it
  against an allow-list of issuers; `fhirAuthorization` gives your service a short-lived token
  to read more if it must.
- **Cards are constrained.** `summary` is under 140 characters, `indicator` is `info`,
  `warning` or `critical`, and `source.label` is mandatory. A `smart` link hands off to a
  full app when a card is not enough.
- **You get feedback.** The EHR can report accepted and overridden cards to
  `{baseUrl}/cds-services/{id}/feedback`. Use it to measure and reduce
  [alert fatigue](./04-realtime-streaming-analytics.md).

## Choosing a mechanism

| You need to | Use | Not |
| --- | --- | --- |
| React to an admission within seconds | HL7v2 ADT through the engine | Polling the FHIR API |
| Load a nightly population dataset | A reporting-database extract for a large population; Bulk `$export` for a defined cohort within vendor limits | Paging through per-patient FHIR searches |
| Show a clinician something inside the chart | SMART launch | A separate web app and a second login |
| Interrupt or advise at ordering time | CDS Hooks | A dashboard nobody opens |
| Write a note or order back | The vendor's supported write API or an inbound HL7v2 interface | Direct database writes |
| Share with many unaffiliated organizations | [HIE or a national network](./06-hie-architecture.md) | Point-to-point interfaces |

## What breaks

- **Every customer is a different build.** The same vendor's FHIR endpoint returns different
  optional elements, local codes and enabled APIs at each health system. Test at each one.
- **Approval is per health system.** Vendor registration is step one; each customer's security
  review and build work is the long pole.
- **Write-back is narrow.** Read APIs are broad, write APIs are few. Confirm the specific write
  you need exists before you design around it.
- **Upgrades move things.** Vendor releases change optional behaviour. Keep contract tests
  that run against the customer's non-production environment after each upgrade.
- **Rate limits and off-hours windows.** Bulk extracts and heavy searches compete with
  clinical load; agree schedules and throttles with the customer's team.
- **Bulk export is not a warehouse feed.** Epic supports group-level export only, so the health
  system has to build and maintain each cohort. SMART Health IT's
  [field notes](https://good-neighbor.smarthealthit.org/tips/) report that Epic recommends no
  more than 1,000 patients per export and by default allows one export per group and client
  every 24 hours. Oracle Health allows groups of up to 20,000 patients and
  [recommends 10,000 or fewer](https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfbda/api-bulk-export.html).
  Check the current limits, and expect large populations to come from reporting-database
  extracts.

## Lab

[`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) contains a runnable
SMART on FHIR app (`smart-app/`), used in [Building a SMART app](./08-building-smart-app.md).
The HL7v2-to-FHIR converter and sample messages described in its README are not built yet. A
self-contained exercise for this chapter:

1. Write the discovery response (`GET /cds-services`) for the screening service above,
   declaring the `patient-view` hook and a `prefetch` template for the patient.
2. Decide what the service returns when the patient is already screened, and when your rules
   engine times out. (An empty `cards` array is a valid answer; a slow one is not.)

## Design guidance

- **Match the mechanism to the interaction**: read, react, write or embed. Do not pick the newest one by default.
- **Keep clinicians in the EHR.** Adoption falls when they must leave it. Prefer SMART and CDS Hooks for clinician-facing features.
- **Work with the interface team early.** They own the engine, the queues and the test environments.
- **Make consumers idempotent and order-tolerant.** Replays and reordering are normal operation.
- **Plan vendor and health-system approval as lead time**, and ask for least-privilege scopes with full [audit](../03-compliance/00-hipaa.md).
- **Ask where the EHR is hosted** before deciding where your integration runs.

## Check yourself

1. You must react to admissions in real time and also extract a nightly population dataset. Which two mechanisms fit, and why not one for both?
2. In CDS Hooks, which system makes the HTTP request, and what does the other return?
3. What does an interface engine do that a direct connection between two systems does not?
4. What changed in Mirth Connect licensing in 2025, and what is the open-source alternative?
5. Why should you not assume an Epic customer's EHR runs in Azure?

## Further reading

- [Epic on FHIR](https://fhir.epic.com/) · [open.epic](https://open.epic.com/) · [Oracle Health Millennium Platform APIs](https://docs.oracle.com/en/industries/health/millennium-platform-apis/)
- [CDS Hooks specification](https://cds-hooks.hl7.org/) · [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [Bulk Data Access IG](https://hl7.org/fhir/uv/bulkdata/)
- [NextGen on the Mirth Connect licence change](https://www.nextgen.com/blog/industry-news/a-new-era-for-mirth-connect-by-nextgen-healthcare) · [Open Integration Engine](https://github.com/OpenIntegrationEngine/engine)
- KLAS, [Epic in the Public Cloud 2024](https://klasresearch.com/report/epic-in-the-public-cloud-2024-are-aws-and-microsoft-azure-meeting-the-expectations-of-early-adopters/3575)
- [HIE architecture](./06-hie-architecture.md) · [API management](./02-api-management.md)
