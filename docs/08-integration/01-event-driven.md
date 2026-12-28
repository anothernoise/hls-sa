# Event-driven patterns

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why event-driven architecture fits clinical and operational workflows, and where it does not.
- Choose between a queue, a topic, a FHIR Subscription and a stream for a given need.
- Design an event envelope that limits the PHI carried on the bus.
- Build consumers that survive duplicates, reordering, poison messages and replay.

## Why events in HLS

Healthcare is full of events: a patient is admitted, a result is final, a device reports a
reading, a referral is placed. Event-driven architecture lets systems react to them without
tight coupling. The EHR (in practice, the [interface engine](./00-ehr-integration.md) in front
of it) emits an event once, and any number of consumers act on it independently. That is what
lets you add analytics, alerting or an AI triage service around a legacy EHR without changing
it.

It is the wrong tool when the caller needs an answer now. Ordering a medication, checking an
allergy or fetching a chart is request/response. Events are for "this happened"; APIs are for
"do this and tell me the result".

```mermaid
flowchart TB
  EHR["EHR and interface engine"] -->|"event"| Bus["Queue or topic"]
  Bus --> C1["Analytics ingest"]
  Bus --> C2["Alerting and CDS"]
  Bus --> C3["FHIR converter"]
  C3 -.->|"after repeated failure"| DLQ["Dead-letter queue"]
  DLQ -.->|"fix, then redrive"| Bus
```

## The building blocks

| Primitive | Semantics | Use it for | Managed examples |
| --- | --- | --- | --- |
| **Queue** | One consumer processes each message | Work distribution, such as an HL7v2-to-FHIR converter | Amazon SQS, Azure Service Bus queues |
| **Topic (publish-subscribe)** | Every subscriber gets a copy | "Tell everyone who cares" | Amazon SNS, Google Pub/Sub, Service Bus topics |
| **Log or stream** | Ordered, retained, replayable by offset | High volume, many independent readers, reprocessing | Kafka, Kinesis, Event Hubs |
| **FHIR Subscription** | A FHIR server pushes notifications for a defined topic | Standards-based clinical events out of a FHIR server | See [event streaming](./09-event-streaming-modern-infra.md) |

Whichever you choose for PHI, confirm it is covered by the cloud provider's BAA; each provider
publishes a list of [HIPAA](../03-compliance/00-hipaa.md)-eligible services (see the
[cloud platform chapters](../04-cloud-platforms/00-overview-capability-map.md)).

## Reliability concerns that matter more in HLS

- **Duplicates are normal.** Managed queues and topics deliver at least once by default. HL7v2 adds its own:
  a sender that gets no acknowledgement resends, and interface teams replay messages after an
  outage. A consumer that creates a second encounter on the second delivery is a clinical
  defect. Make consumers **idempotent**.
- **Ordering is per patient, not global.** Admit must precede discharge for one patient;
  nobody needs a total order across the hospital. Use the bus's ordering key: a message group
  ID on an SQS FIFO queue (messages in one group are processed one at a time, in order), an
  ordering key in Pub/Sub, a session ID in Service Bus, a partition key in Kafka.
- **Ordering by arrival is still not ordering by event time.** A corrected result or a
  back-dated transfer arrives after the event it amends. Carry the event time and a version,
  and let the consumer discard anything older than what it already applied. HL7v2 ADT has no
  standard per-encounter version number, so someone has to define one. An interface engine can
  assign an increasing sequence per patient as it receives messages, which is only as good as
  the arrival order from that source. Or you can order on the time the source recorded the
  change (EVN-2), so that a back-dated correction recorded later still wins; ordering on when
  the event occurred (EVN-6) would discard it. Timestamps can tie, so test what your source
  really sends.
- **Merges and cancellations break a simple forward-only version.** A patient merge (A40)
  moves state from one identifier, and so one ordering key, to another, and the two keys are
  not ordered relative to each other. Cancel events (A11 admit, A12 transfer, A13 discharge)
  undo an earlier event, so handle each as a later version that restores the earlier state.
  Define both before a consumer builds state from ADT.
- **Dead-letter queues.** A message that fails repeatedly moves aside so it stops blocking
  others (in SQS, after the configured `maxReceiveCount`). Never drop a clinical message
  silently: alert on dead-letter depth, keep the failure reason, and redrive after the fix.
  With strict ordering, decide deliberately whether one poison message should block that
  patient's later events or be skipped.
- **Replay.** Keep events long enough to reprocess after fixing a bug. This pairs with an
  immutable bronze layer in the [lakehouse](../05-data-platforms/00-lakehouse-vs-warehouse.md).
- **Backpressure.** A burst (a lab analyzer releasing a batch, an interface catching up after
  downtime) must queue, not overwhelm a downstream model. Watch the age of the oldest message,
  not only the count.
- **Dual writes.** A service that updates its database and then publishes an event can crash
  between the two. Write the event to an outbox table in the same transaction and publish
  from there.

## Worked example: an event envelope and an idempotent consumer

The interface engine receives an ADT^A01 and publishes a small event. The envelope follows
[CloudEvents](https://cloudevents.io/) 1.0, whose required attributes are `id`, `source`,
`specversion` and `type`:

```json
{
  "specversion": "1.0",
  "id": "GENHOSP-ADT-MSG00001",
  "source": "urn:genhosp:interface-engine:adt",
  "type": "org.genhosp.encounter.admitted",
  "time": "2026-12-21T08:30:00-05:00",
  "subject": "Encounter/enc-88271",
  "datacontenttype": "application/json",
  "data": {
    "encounter": "Encounter/enc-88271",
    "patient": "Patient/123456",
    "sourceVersion": 3
  }
}
```

Design choices worth copying:

- **`id` comes from the source** (here the sending facility, MSH-4, the sending application,
  MSH-3, and the message control id, MSH-10), not a fresh UUID minted on each publish. A resend
  then carries the same `id`, which is what makes de-duplication possible. CloudEvents defines
  `source` plus `id` as the identity of an event. MSH-10 is at best unique per sending
  application, and some senders reset their counters. Where yours does, add something that a
  resend keeps, such as the message date or a content hash, to the `id`. Also store a content
  hash with each processed `id` (omitted below) and alert when one `id` arrives with different
  content, or the consumer silently drops a real clinical event.
- **The payload is references, which minimises PHI but does not remove it.** A patient
  identifier, an encounter identifier, the fact of an admission and its time are still PHI, so
  the bus stays in HIPAA scope. Consumers that need the encounter fetch it from the FHIR
  server under their own authorization. A misrouted or over-shared subscription then leaks
  identifiers and the fact of the event, not a chart. The price is a read per event and a dependency on the source
  being up; high-volume analytics consumers may justify a full payload on a tightly restricted
  topic.
- **The partition or group key stands for the patient**, so admit, transfer and discharge stay
  in order. Use an opaque surrogate or a keyed hash (HMAC) of the patient identifier, never the
  MRN: keys are metadata that brokers may log and expose.
- **`sourceVersion` is a sequence the interface engine assigns per patient** in this example
  (see the ordering note above).

The consumer records what it has processed in the same transaction as its effect:

```sql
BEGIN;

INSERT INTO processed_event (source, event_id, processed_at)
VALUES ('urn:genhosp:interface-engine:adt', 'GENHOSP-ADT-MSG00001', CURRENT_TIMESTAMP)
ON CONFLICT (source, event_id) DO NOTHING;

-- Run the next statement only if the insert above affected one row.
INSERT INTO encounter_state (encounter_id, status, source_version)
VALUES ('enc-88271', 'admitted', 3)
ON CONFLICT (encounter_id) DO UPDATE
SET    status = excluded.status, source_version = excluded.source_version
WHERE  encounter_state.source_version < excluded.source_version;

COMMIT;
```

The second statement is an upsert for a reason. A new admission has no `encounter_state` row
yet: a plain `UPDATE` would change nothing while the event was still recorded as processed, so
every redelivery would be discarded and the admission silently lost. A duplicate delivery
inserts nothing and is acknowledged. A stale event (version 2 arriving after version 3) updates
nothing. Do not rely on broker-side de-duplication alone: an SQS FIFO
queue, for example, suppresses repeats of a deduplication ID only inside a five-minute window,
and an interface replay the next morning is far outside it.

## PHI in events

The bus is in scope for [HIPAA](../03-compliance/00-hipaa.md) whenever a payload, a key or a
message attribute can identify a patient.

- Encrypt in transit and at rest, and restrict each queue or topic to named producers and consumers.
- Remember the copies: dead-letter queues, retained topics, replay archives and broker logs hold the same PHI and need the same controls and retention decisions.
- Keep identifiers out of metadata that the platform logs or exposes in metrics (topic names, message attributes, trace tags).
- Prefer references to payloads, as above.

## What breaks

- **A silent consumer.** The bus is healthy, the consumer has crashed, and nobody is paging.
  Monitor lag and the age of the oldest message per consumer (see
  [observability](../10-sa-craft/07-observability-for-clinical-platforms.md)).
- **Fan-out without ownership.** Ten teams subscribe to the ADT topic; the producer changes a
  field; three break. Treat the event schema as a [data contract](../05-data-platforms/03-governance-contracts.md)
  with a named owner and a registry.
- **Redrive storms.** Replaying a large dead-letter queue into a system that has since moved
  on applies old events over new state unless consumers check versions.
- **Events used as a database.** If consumers cannot rebuild their state from the source of
  truth, a lost or expired event becomes permanent data loss.

## Lab

The planned [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) converter,
which would place a queue between an interface engine and an HL7v2-to-FHIR converter, is not
built yet (the repository currently contains only the SMART app). A self-contained exercise:

1. Create the two tables implied above in SQLite or PostgreSQL and write a consumer function
   that applies an event inside one transaction.
2. Feed it the sequence: admit (version 1), admit again (duplicate), discharge (version 3),
   transfer (version 2, late). Confirm the final state is "discharged" and that each event was
   handled as the chapter predicts.
3. Add a malformed event and decide where it goes and who is told.

## Design guidance

1. **Decouple with a bus** between the interface engine and downstream consumers, so each scales and fails independently.
2. **Take event identity from the source** and make every consumer idempotent on it.
3. **Order per patient or encounter**, and still guard against late events with a version check.
4. **Make dead-letter handling and replay part of the design**, with monitoring and a named owner.
5. **Carry references, not charts**, unless a consumer's volume justifies a full payload on a restricted topic.
6. **Match the primitive to the need**: queue for work, topic for fan-out, stream for replayable volume, FHIR Subscription for standards-based clinical notifications.

## Check yourself

1. Why must clinical-event consumers be idempotent, and what HL7v2 behaviour forces this?
2. Why should an event's `id` come from the source message instead of being generated at publish time?
3. In the worked example, what happens when version 2 of an encounter event arrives after version 3?
4. Why is broker-side de-duplication, such as an SQS FIFO queue's, not sufficient on its own?
5. When would you carry a resource reference in an event instead of the full PHI payload, and what does that cost?

## Further reading

- [CloudEvents specification 1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md)
- Amazon SQS: [message deduplication ID](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagededuplicationid-property.html) · [dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Google Pub/Sub message ordering](https://cloud.google.com/pubsub/docs/ordering) · [Azure Service Bus sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions)
- [Transactional outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html)
- [Event-driven & real-time architecture on modern infra](./09-event-streaming-modern-infra.md) — FHIR Subscriptions in depth, streams, change data capture, schema registry
