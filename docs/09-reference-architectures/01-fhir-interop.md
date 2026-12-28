# FHIR interoperability platform

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Turn an "expose our EHR data over FHIR" brief into measurable requirements and a C4 container view.
- Design an HL7v2 ingest path that survives retries, out-of-order delivery, merges and a slow FHIR store.
- Choose between managed and self-hosted FHIR with reasons you can defend.
- Estimate the monthly store bill and say which inputs dominate it.

## Context and requirements

A mid-size health system receives admission, transfer, discharge (ADT) and result events from its EHR as [HL7v2](../02-interoperability/00-hl7v2.md). It needs to expose them to apps over [FHIR R4](../02-interoperability/01-fhir.md) and feed an analytics platform. A team of three or four will run it.

The targets below are starting values to negotiate with the customer, not standards.

| ID | Requirement | Starting target |
| --- | --- | --- |
| NFR-1 | Freshness: EHR event readable over FHIR | p95 within 60 seconds |
| NFR-2 | No lost messages | Acknowledge only after a durable write |
| NFR-3 | Read latency, one-patient reads and searches | p95 under 500 ms |
| NFR-4 | Read API availability | 99.8% per month |
| NFR-5 | Every PHI access attributable to a user and an app | Audit kept 6 years by policy |
| NFR-6 | Recovery from loss of a Region | RTO 8 hours, RPO 24 hours |

NFR-4 is deliberately below 99.9%. AWS's HealthLake service level agreement threshold is 99.9% monthly uptime, and components in series multiply: a gateway at 99.95% in front of a store at 99.9% gives about 99.85% before your own faults.

## Architecture

```mermaid
flowchart TB
  EHR["Hospital EHR<br/>[External system]"] -->|"HL7v2 over MLLP, VPN"| Eng["Interface engine<br/>[MLLP listener, routing]"]
  Eng -->|"raw message"| Raw["Raw archive<br/>[immutable object store]"]
  Eng -->|"message group = patient"| Q["Ordered queue + DLQ"]
  Q --> Conv["Converter<br/>[versioned mappings]"]
  Conv -->|"transaction Bundle, HTTPS"| Store["Managed FHIR store<br/>[R4]"]
  App["SMART on FHIR apps"] -->|"REST + OAuth 2.0 token"| GW["API gateway<br/>[coarse checks, throttling]"]
  IdP["Authorization server<br/>[SMART]"] -.->|"issues tokens"| App
  GW --> Store
  Store -->|"bulk export NDJSON"| Lake["Analytics lakehouse"]
  Store -.->|"access events"| Audit["Audit store<br/>[write-once]"]
  GW -.->|"request log"| Audit
```

Publish a pointer to the archived message on the queue, not the body: [SQS caps a message at 1 MiB](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-sqs-max-payload-size-1mib/), and results with embedded documents can exceed that.

Two details matter. The **raw archive** is separate from the queue, because a queue deletes a message once it is consumed; reprocessing after a mapping fix needs the archive. And the **authorization server** is its own component: a cloud FHIR service should not be assumed to be one (see [API management](../08-integration/02-api-management.md)).

### Component choices

| Role | AWS | Azure | Google Cloud |
| --- | --- | --- | --- |
| MLLP termination | Engine you run; HealthLake has no MLLP or HL7v2 input | Engine you run | [MLLP adapter](https://docs.cloud.google.com/healthcare-api/docs/how-tos/mllp-adapter) you run, or an engine |
| Ordered queue | SQS FIFO | Service Bus sessions | Pub/Sub ordering keys |
| Conversion | Engine or your own code | `$convert-data` with your own templates | Your pipeline, for example Dataflow with Whistle mappings |
| FHIR store | HealthLake | Azure Health Data Services FHIR service | Cloud Healthcare API FHIR store |
| SMART authorization | Your authorization server plus a token-validation Lambda | Entra ID plus an orchestration layer, or a SMART-aware identity provider | Your authorization server in front |
| Analytics feed | `$export` to S3 | `$export` to Data Lake Storage | Export or streaming to BigQuery |

See [AWS](../04-cloud-platforms/01-aws.md), [Azure](../04-cloud-platforms/03-azure.md) and [Google Cloud](../04-cloud-platforms/02-gcp.md) for status and Region limits. Engine licensing (Mirth Connect is commercial since 4.6) is covered in [HL7v2](../02-interoperability/00-hl7v2.md). The rest of this chapter uses the AWS column.

### Critical path: ingest

```mermaid
sequenceDiagram
  participant E as EHR
  participant I as Interface engine
  participant A as Raw archive
  participant Q as Queue
  participant C as Converter
  participant F as FHIR store
  E->>I: ADT A01 over MLLP
  I->>A: Write raw bytes
  I->>Q: Publish pointer with group and dedup ID
  Q-->>I: Stored
  I-->>E: ACK AA
  Q->>C: Next message for this patient
  C->>F: Read current resources
  C->>F: Transaction Bundle of merged resources
  alt success
    F-->>C: 200 OK
    C->>Q: Delete message
  else throttled or server error
    C->>Q: Release and retry with backoff
  else unmappable message
    C->>Q: Move to dead-letter queue
    C->>C: Alert with message control ID
  end
```

## Worked example: replay-safe writes on HealthLake

Redelivery must update the same resources, not create new ones. The usual recipe is a conditional update on a business identifier (`PUT Patient?identifier=...`). On HealthLake that fails inside an atomic write: [conditional PUTs work only in `batch` Bundles](https://docs.aws.amazon.com/healthlake/latest/devguide/managing-fhir-resources-bundle.html), and on a short list of parameters (`_id`, alone or with `_tag`, `createdAt` or `_lastUpdated`), not `identifier`.

The portable answer is to derive the logical id from the source identifier and write by id:

```python
import uuid
NS = uuid.uuid5(uuid.NAMESPACE_URL, "https://example.org/fhir-ids")  # one per program

def fhir_id(resource_type: str, assigner: str, value: str) -> str:
    return str(uuid.uuid5(NS, f"{resource_type}|{assigner}|{value}"))

fhir_id("Patient", "GENHOSP", "MRN12345")  # c288e672-a029-5a7c-aa05-523766ba1323
```

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    { "fullUrl": "https://fhir.example.org/Patient/c288e672-a029-5a7c-aa05-523766ba1323",
      "resource": { "resourceType": "Patient", "id": "c288e672-a029-5a7c-aa05-523766ba1323",
        "identifier": [{ "system": "urn:example:genhosp:mrn", "value": "MRN12345" }] },
      "request": { "method": "PUT", "url": "Patient/c288e672-a029-5a7c-aa05-523766ba1323" } },
    { "fullUrl": "https://fhir.example.org/Encounter/88d32b8f-8e4c-5d8b-8dd7-4e16390647a1",
      "resource": { "resourceType": "Encounter", "id": "88d32b8f-8e4c-5d8b-8dd7-4e16390647a1",
        "status": "in-progress",
        "class": { "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "IMP" },
        "subject": { "reference": "Patient/c288e672-a029-5a7c-aa05-523766ba1323" } },
      "request": { "method": "PUT", "url": "Encounter/88d32b8f-8e4c-5d8b-8dd7-4e16390647a1" } }
  ]
}
```

The Bundle above is safe only the first time. A [FHIR `PUT` replaces the whole resource](https://hl7.org/fhir/R4/http.html#update), and an HL7v2 message carries only part of it, so a result message that writes its sparse `Patient` erases what ADT recorded. Make the converter follow four rules:

1. **Resolve merged ids first.** Keep a map from each losing MRN to the surviving one and apply it before deriving ids, so that a late or replayed message cannot rewrite a replaced record.
2. **Read, merge, write.** Fetch the current resource and change only the elements this message type owns. In HL7v2 an empty field means no change, while `""` means delete the stored value ([IHE message conventions](https://profiles.ihe.net/ITI/TF/Volume2/ch-C.html)); the converter must keep the two apart, or it retains values the source deleted or erases ones it merely omitted. Where another writer can touch the same resource, write it with [`If-Match`](https://docs.aws.amazon.com/healthlake/latest/devguide/managing-fhir-resources-idempotency.html) on the version you read, directly by `PUT` or [`PATCH`](https://docs.aws.amazon.com/healthlake/latest/devguide/managing-fhir-resources-patch.html), and on a version conflict read again. HealthLake documents `If-Match` for those calls, not for Bundle entries, so test before relying on it there.
3. **Declare ownership**, and agree it with the EHR team:

| Message | Elements it may write |
| --- | --- |
| ADT (A01, A04, A08) | `Patient` demographics; `Encounter` class, status and location |
| ADT^A02 (transfer) | `Encounter.location`: close the previous entry and add the new one |
| ADT^A03 (discharge) | `Encounter.status` to `finished`, `period.end` and `hospitalization.dischargeDisposition` |
| ADT^A11, A12, A13 (cancel admit, transfer, discharge) | Undo the matching event: A11 sets `status` to `entered-in-error` or `cancelled`; A12 restores the previous location; A13 returns `status` to `in-progress` and removes `period.end` and the disposition |
| ORU^R01 | `Observation` and `DiagnosticReport`; creates a `Patient` only if none exists |
| ADT^A40 | Losing `Patient.active` to `false` and a `Patient.link` of type `replaced-by`; repoints its encounters and results |

4. **Drop stale events.** Record the last applied time per resource and message family, and skip older ones. All ADT events share one clock, so a late A01 cannot reopen a discharged encounter; order them on the recorded time (EVN-2), so that a later cancel still applies (see [event-driven architecture](../08-integration/01-event-driven.md)).

**Size limit.** A synchronous HealthLake `transaction` Bundle holds [at most 100 resources](https://docs.aws.amazon.com/healthlake/latest/devguide/managing-fhir-resources-bundle.html); a larger one gets HTTP 422, which a long result message can reach. Split it by order (`OBR`) group, each Bundle holding its `DiagnosticReport` and `Observation` resources (if one group alone is too large, write its observations before the report that lists them); deterministic ids make a partial failure safe to retry. The alternative is an asynchronous transaction (up to 500), but those are not processed in submission order, so hold that patient's queue until the poll reports completion.

A hash of a medical record number is **not** de-identification: anyone who knows the recipe can test candidate numbers. Treat these ids as PHI.

## Decision records

**ADR-1: managed FHIR store, not self-hosted HAPI.**
*Context:* small team, audit and patching obligations. *Decision:* managed R4 store. *Alternatives:* HAPI FHIR on containers with PostgreSQL. *Consequences:* less operational work; you accept the vendor's quotas, search gaps and Region list. Keep the durable copy in raw HL7v2 and NDJSON so you can leave. *Revisit* if you need a custom operation or profile behaviour the service will not run.

**ADR-2: acknowledge after a durable write.**
*Context:* MLLP senders block until acknowledged. *Decision:* archive and enqueue, then `AA`. *Alternatives:* acknowledge after the FHIR write. *Consequences:* a slow store no longer stalls the EHR; the EHR no longer learns of conversion errors, so dead-letter alerting is your job.

**ADR-3: deterministic resource ids.**
*Context:* replay must be safe inside transaction Bundles. *Decision:* UUIDv5 from assigner plus identifier. *Alternatives:* server-assigned ids with a lookup table; `batch` Bundles with conditional updates. *Consequences:* no id lookup table (only the merge map and last-applied times); changing the recipe re-keys the whole store.

**ADR-4: convert on ingest and keep the raw message.**
*Context:* apps need FHIR now; mappings will be wrong sometimes. *Decision:* convert immediately, archive raw, version the mappings and record the version in `Provenance`. *Alternatives:* convert on read. *Consequences:* a mapping fix means a controlled replay.

## Security and compliance

| Concern | Control | Reference |
| --- | --- | --- |
| Unencrypted MLLP | VPN or private circuit, or TLS with client certificates | [HL7v2](../02-interoperability/00-hl7v2.md) |
| HIPAA technical safeguards | KMS keys, TLS, private endpoints, unique identities, audit | [HIPAA](../03-compliance/00-hipaa.md) |
| App authorization | SMART App Launch v2 with PKCE; `system/` scopes only for backend jobs | [SMART](../02-interoperability/05-smart-on-fhir.md) |
| Minimum necessary | Narrow scopes; compartment checks in the FHIR server, not only the gateway | [API management](../08-integration/02-api-management.md) |
| Audit retention | §164.312(b) sets no period; six years is a convention, set it in policy | [HIPAA](../03-compliance/00-hipaa.md) |
| Substance-use records under 42 CFR Part 2 | Tag and filter before exposure | [Behavioral health data](../03-compliance/07-behavioral-health-data.md) |
| Analytics copy | De-identify or restrict; it is PHI until shown otherwise | [De-identification](../03-compliance/04-deidentification-consent.md) |

Every service in the path must be covered by the cloud BAA and on the provider's HIPAA-eligible list.

## Failure modes and operations

| Failure | What you see | Design response |
| --- | --- | --- |
| Engine or VPN down | EHR outbound queue grows | Alert on silence per feed; agree the sender's retention with the EHR team |
| Store throttles during a backfill | Retries, freshness target missed | Bulk import for history; keep API quota for live traffic |
| One bad message | Later events for that patient wait or overtake | Decide per message type: block the patient's group or skip and alert |
| Mapping defect found late | Wrong data already read by apps | Fix, replay from archive, tell consumers which period was affected |
| Authorization server down | New logins and tokens fail | Fail closed; clinicians fall back to the EHR |
| Silent drop | No error anywhere | Daily reconciliation by sending application and message control ID: every archived message must end as applied, skipped as stale or dead-lettered |

**Disaster recovery.** HealthLake is a Regional service. For Region loss, replicate the raw archive and exports to a second Region, keep the infrastructure as code, and rebuild a data store by bulk import plus replay of later messages. Rehearse it: the import duration, not the plan, decides whether RTO 8 hours is true. If it is not, run a second store fed from the replicated queue and pay for it.

**Run it** with dashboards for oldest-message age, dead-letter depth, conversion errors by message type, store throttling and p95 read latency.

## Cost model

List prices from the [HealthLake pricing page](https://aws.amazon.com/healthlake/pricing/), Advanced tier, as of December 2026; check your Region. Volumes are **assumptions**: 200 GB stored, 30 million resource writes and 5 million app requests a month (730 hours), 60 GB exported.

| Line | Calculation | USD per month |
| --- | --- | --- |
| Data store | $0.27 × 730 hours | 197.10 |
| Storage above 10 GB | 190 GB × $0.37 | 70.30 |
| Queries above the included 3,500 per hour | (35,000,000 − 2,555,000), rounded up to 3,245 units of 10,000 × $0.048 | 155.76 |
| Export | 60 GB × $0.19 | 11.40 |
| **HealthLake subtotal** | | **about 435** |

The page does not say how Bundle entries are counted; this assumes one query per resource written. Under that assumption writes, not apps, drive the query line. The reads that precede merged writes add queries too and are not included.

A Standard tier is also listed, much cheaper for storage ($0.25 per GB) and queries ($0.015 per 10,000), but AWS calls it the older data store version and names SMART on FHIR as an Advanced feature, so this design uses Advanced. Advanced bulk import is free only for the first two months and is then billed like queries, which puts a price on a late backfill or a disaster-recovery rebuild.

One switch changes the picture. Integrated NLP is [off by default](https://docs.aws.amazon.com/healthlake/latest/devguide/integrating-nlp.html); at $0.0010 per 100 characters, 20,000 documents a day of 3,000 characters would cost about $18,000 a month.

The subtotal excludes engine licences, compute, queue, VPN, logging, the authorization server and people, which in a design this size will usually be the larger part. Price them with the [TCO method](../01-foundations/03-tradeoffs-tco.md). For the Google Cloud equivalent, see the worked estimate in [Google Cloud](../04-cloud-platforms/02-gcp.md).

## Lab

[`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) currently gives you a runnable SMART on FHIR app (`smart-app/`) against a public sandbox. The converter, the cloud deployment code and the sample messages are not built yet, so do the ingest half as this self-contained exercise:

1. Run the `fhir_id` function above for two patients and one repeat; confirm the repeat returns the same id.
2. Post the Bundle twice to the public HAPI R4 server (synthetic values only, with your own namespace URL so ids do not collide with other users). Read `Patient/{id}/_history` and explain what the second post did.
3. Write the three alerts you would configure first, each with a threshold tied to an NFR.

## Design guidance

- **Start from the failure table**, not the happy path; the sender, the mapping and the replay are where projects slip.
- **Test your store's conditional and transaction behaviour before choosing an id strategy.** "Supports FHIR R4" does not say which interactions work together.
- **Keep the raw message.** It is the replay source and your exit route.
- **Trade-off:** convert-on-ingest gives fast reads and makes mapping errors visible to consumers. Convert-on-read hides them and makes every query slower.
- **Keep this platform out of the care-critical path** unless you are prepared to run it as a clinical system with downtime procedures.

## Check yourself

1. Why is a raw archive needed when there is already a queue?
2. Why does a conditional update on `identifier` not work inside a HealthLake transaction Bundle, and what replaces it?
3. Why are deterministic ids derived from medical record numbers still PHI?
4. Two components in series have availability 99.95% and 99.9%. Why does that rule out a 99.9% target?
5. Which assumption dominates the query line of the cost estimate, and which optional feature could dwarf the whole subtotal?
6. What must you rehearse before claiming the recovery time objective?

## Further reading

- [HL7 Version 2 to FHIR implementation guide](https://hl7.org/fhir/uv/v2mappings/)
- [FHIR R4 RESTful API: conditional update and transactions](https://hl7.org/fhir/R4/http.html)
- [HealthLake Bundles](https://docs.aws.amazon.com/healthlake/latest/devguide/managing-fhir-resources-bundle.html) and [endpoints and quotas](https://docs.aws.amazon.com/healthlake/latest/devguide/quotas.html)
- [HealthLake service level agreement](https://aws.amazon.com/healthlake/sla/)
- [Azure `$convert-data`](https://learn.microsoft.com/en-us/azure/healthcare-apis/fhir/convert-data-overview)
- [Cloud Healthcare API introduction](https://docs.cloud.google.com/healthcare-api/docs/introduction)
- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
