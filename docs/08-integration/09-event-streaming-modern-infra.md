# Event-driven & real-time architecture on modern infra

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Tell R4 criteria-based, R5 topic-based and backported FHIR Subscriptions apart, and build a receiver that detects missed events.
- Know when to fall back to polling.
- Choose between a message broker and change data capture (CDC) for a given source system.
- Wire a schema registry and stream processing into an event-driven platform, and operate it with PHI on the bus.

## From "which primitive" to "how it's actually built"

[Event-driven patterns](./01-event-driven.md) gives you the decision framework — queue vs. topic
vs. FHIR Subscription vs. stream — and the reliability concerns (idempotency, ordering, DLQs) that
apply regardless of which you pick. This chapter is the concrete build-out: the specific mechanics
of FHIR's modern Subscriptions model, how to wire Kafka/Kinesis/Event Hubs for HLS event volume,
when CDC is the right (or wrong) call, and the two things that keep an event-driven platform from
degrading as it scales — a schema registry and stream processing for derived state.

```mermaid
flowchart TB
  subgraph Sources
    FHIRsrv["FHIR server<br/>(SubscriptionTopic)"]
    EHRdb["Legacy EHR database"]
    App["Application events"]
  end
  FHIRsrv -->|"rest-hook notification"| Bus["Kafka / Kinesis / Event Hubs"]
  EHRdb -->|"log-based change capture"| Bus
  App --> Bus
  Registry["Schema registry<br/>(versioned contract)"] -.-> Bus
  Bus --> StreamProc["Stream processing<br/>(windowed joins, materialized views)"]
  Bus --> Lake["Lakehouse (bronze)"]
  StreamProc --> Views["Current-state views<br/>(active problem list,<br/>critical-patient set)"]
```

## FHIR Subscriptions, in depth

Three models exist, and they are easy to confuse.

- **R4 criteria-based Subscriptions (push).** In base R4 a `Subscription` carries a search
  expression in `criteria` (for example `Observation?code=...`), and the server pushes a
  notification when a resource change matches. It is push, not polling. Its weakness is that
  every client invents its own criteria, the server must evaluate arbitrary searches on every
  write, and few servers implemented it consistently.
- **R5 topic-based Subscriptions.** The server defines a `SubscriptionTopic`, a named and
  tested category of change such as "patient admitted". A client's `Subscription` references
  the topic and may add filters the topic allows. The server owns correctness of the trigger.
  R5 is a Standard for Trial Use, and production EHRs remain on R4.
- **The Subscriptions R5 Backport IG** (version 1.1.0 as of December 2026) brings the
  topic-based model to **both R4 and R4B**. In R4B the `SubscriptionTopic` and
  `SubscriptionStatus` resources exist natively. In plain R4 they do not, so the topic is
  referenced by its canonical URL in `Subscription.criteria`, the R5 elements travel as
  extensions, and the status arrives as a `Parameters` resource. An R4 server can therefore
  offer topic-based subscriptions without changing FHIR version.

**Polling** is the fallback when a server offers none of these: search with `_lastUpdated`
on a schedule. It is simple and it works, at the cost of latency and load.

**Channels.** R5 core defines four: `rest-hook` (the server POSTs to your endpoint, which only
has to be reachable by the server, not public), `websocket` (the only channel where the client
needs no endpoint; useful for browser and mobile clients), `email`, and `message` (FHIR
messaging). Implementation guides can define more.

**Payload.** `empty` (a ping; you query for what changed), `id-only` (references to the
changed resources), or `full-resource`. The IG's own advice is that `id-only` balances
processing effort against PHI exposure. It is the same "reference, not payload" rule that
[event-driven patterns](./01-event-driven.md) gives for buses.

**Heartbeat is opt-in.** A server sends keep-alive notifications only if the subscription asks
for them (`heartbeatPeriod` in R5, the `backport-heartbeat-period` extension in R4 and R4B),
on any channel. If you do not request a heartbeat, silence is ambiguous: no events, or a dead
subscription.

### Worked example: an R4 backport subscription and its notification

The client creates this on an R4 server (adapted from the IG's admission example):

```json
{
  "resourceType": "Subscription",
  "meta": { "profile": [
    "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-subscription" ] },
  "status": "requested",
  "reason": "Notify care management of admissions",
  "criteria": "http://hl7.org/SubscriptionTopic/admission",
  "_criteria": { "extension": [ {
    "url": "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-filter-criteria",
    "valueString": "Encounter?patient=Patient/123" } ] },
  "channel": {
    "extension": [
      { "url": "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-heartbeat-period",
        "valueUnsignedInt": 300 },
      { "url": "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-timeout",
        "valueUnsignedInt": 60 } ],
    "type": "rest-hook",
    "endpoint": "https://events.example.org/fhir-hooks/7d1c",
    "header": [ "Authorization: Bearer {secret}" ],
    "payload": "application/fhir+json",
    "_payload": { "extension": [ {
      "url": "http://hl7.org/fhir/uv/subscriptions-backport/StructureDefinition/backport-payload-content",
      "valueCode": "id-only" } ] }
  }
}
```

The heartbeat period is how long a dead feed can go unnoticed. The example asks for 300
seconds; choose minutes, not a day, for an operational feed such as admissions, and alert after
two missed heartbeats.

The server first sends a **handshake** notification to prove the endpoint works, then moves the
subscription to `active`. Every notification is a Bundle of type `history` (in R5 itself the
type is `subscription-notification`) whose first entry is the status. In R4 that entry is a
`Parameters` resource; the parameters that matter are:

```json
[
  { "name": "type",   "valueCode": "event-notification" },
  { "name": "status", "valueCode": "active" },
  { "name": "events-since-subscription-start", "valueString": "2" },
  { "name": "notification-event", "part": [
      { "name": "event-number", "valueString": "2" },
      { "name": "focus", "valueReference": {
          "reference": "https://ehr.example.org/fhir/Encounter/86009987" } } ] }
]
```

**Missed-event walk-through.** Your receiver stores the last event number it processed, say 2.
The next notification carries event number 5. Events 3 and 4 were lost (your endpoint was
down, or the server gave up after its timeout). The server will not resend on its own; the IG
makes detection and recovery the subscriber's job. Recover by calling the optional `$events`
operation if the server supports it, otherwise by querying the resource type with
`_lastUpdated` since the last good timestamp. If the heartbeat stops as well, call `$status`:
a subscription in `error` stays there until the client sets it back to `requested`. Build
these three paths (gap, silence, error) before go-live; they are the difference between a
subscription that works in a demo and one that works for a year.

**Design implication:** prefer topic-based subscriptions wherever the server offers them,
including R4 servers that implement the backport. Check the CapabilityStatement and the
vendor's documentation for supported topics; support in production EHRs is still narrow, so
keep [HL7v2](../02-interoperability/00-hl7v2.md) feeds or polling as the planned fallback.

**Native change events.** Managed FHIR services often publish their own change events, which on
those stores may be the practical source. Azure Health Data Services can send
[FHIR created, updated and deleted events](https://learn.microsoft.com/en-us/azure/healthcare-apis/events/events-overview)
to Azure Event Grid once events are turned on. A Google Cloud Healthcare API FHIR store can
[publish changes to Pub/Sub](https://docs.cloud.google.com/healthcare-api/docs/fhir-pubsub),
as a resource name or the full resource (imports from Cloud Storage do not notify). These are
vendor interfaces, not FHIR Subscriptions, so plan the same gap detection and recovery and keep
the mapping behind your own event envelope.

## Kafka, Kinesis, and Event Hubs: wiring for HLS volume

The three managed-stream services converge on the same design once you're past "which vendor":

- **Partition/topic key on patient or encounter ID** — the same ordering requirement
  [event-driven patterns](./01-event-driven.md) already establishes (admit before discharge),
  implemented concretely as a partition key so all of one patient's events land in order on one
  partition.
- **Consumer groups scale independently.** The analytics consumer, the alerting consumer, and the
  FHIR converter each run their own consumer group against the same topic — one slow consumer
  never blocks another, and each scales its own instance count to its own load.
- **At-least-once + idempotent consumers, not exactly-once, as the default.** Exactly-once
  semantics (Kafka transactions) exist but add real complexity; an idempotent consumer (dedupe on
  the source's identity for the event: for HL7v2, sending application and facility plus the
  message control id in MSH-10, which is unique only within a sender) is usually simpler and
  suffices, consistent with the idempotency guidance already established.
- **Cross-cloud equivalents** — Kafka (self-managed, MSK, or Confluent Cloud), Kinesis (AWS-native),
  Event Hubs (Azure-native, Kafka-protocol-compatible). Pick one, but keep the event *schema* and
  consumer logic portable — the same [cloud portability](../04-cloud-platforms/08-portability-lock-in.md)
  principle applied to streaming infrastructure specifically.

## When change data capture is the right (or wrong) call

**CDC** is a fundamentally different integration pattern from HL7v2/FHIR messaging: instead of
waiting for the source system to *emit* an event, a CDC tool (the Debezium pattern is the common
open-source reference) tails the source database's transaction log directly and turns every row
change into an event.

**When it's the right call:**

- The legacy system has no message or event interface at all — no HL7v2 feed, no FHIR API.
- HL7v2 feeds are well known to be **incomplete** — a source system only messages what it was
  configured to message, while CDC captures every row change regardless of whether anyone thought
  to wire up an interface for it.

**Why it's still a last resort, not a default:**

- CDC exposes the **source system's raw internal schema** — table and column names never designed
  for external consumption. This is a direct data-model leak, and it requires a transformation/
  anti-corruption layer between CDC output and any consumer, without exception.
- It requires **database-level access** (a replication slot, binlog access) — a materially
  different, more invasive risk and privilege footprint than a sanctioned interface-engine feed,
  and one an EHR vendor may not permit at all.
- Schema changes on the source database (a column rename during a vendor upgrade) break CDC
  consumers silently, in a way an HL7v2 interface's versioned message spec does not.

**Design implication:** reach for CDC only when no event/message interface exists, and always
insert a transformation layer immediately downstream so nothing consumes the raw source schema
directly.

## Schema registry: the event-stream data contract

As topic count and consumer count grow, an unmanaged payload schema is where things quietly break:
a producer adds a field, renames one, or changes a type, and every consumer parsing that shape
breaks independently, discovered only when each one fails. A **schema registry** (Confluent Schema
Registry, AWS Glue Schema Registry) holds versioned schemas (Avro, Protobuf, or JSON Schema) and
rejects an incompatible new version when it is registered. That alone does not stop bad data: a
client that bypasses the registry can still write anything to the broker. Enforcement needs a
compatibility mode set on each schema, producers that use registry-aware serializers (with
automatic schema registration off in production), write access limited to those producers and,
optionally, broker-side validation. Confluent's
[Schema ID Validation](https://docs.confluent.io/platform/current/schema-registry/schema-validation.html)
is off by default and checks only that a message carries a registered schema ID, not that the
payload conforms. This is the event-stream analogue of the
[data contract](../05-data-platforms/03-governance-contracts.md) discipline already established
for pipelines.

## Stream processing for derived, current-state views

Beyond moving events, a mature platform often needs a continuously-updated **view** of current
state — "this patient's active problem list right now," "the set of currently critical patients" —
computed by a stream-processing framework (Kafka Streams, Flink, Spark Structured Streaming)
maintaining windowed aggregates and joins across topics, rather than a consumer re-querying the
source on every request. This is the general-purpose infrastructure underneath the specific
clinical use case [real-time streaming clinical analytics](./04-realtime-streaming-analytics.md)
already covers (continuous deterioration scoring) — that chapter is one application of this
pattern, not the whole of it.

## Operating it with PHI on the bus

- **The bus is a PHI store.** Encrypt in transit and at rest, restrict each topic to named
  producers and consumers, and set retention deliberately. A topic kept "forever for replay"
  is an unmanaged copy of the record, and a compacted or long-retention topic complicates
  deletion and amendment requests.
- **Watch consumer lag, not just broker health.** A healthy cluster with an alerting consumer
  four hours behind is a clinical incident. Alert on lag measured in time, per consumer group
  (see [observability for clinical platforms](../10-sa-craft/07-observability-for-clinical-platforms.md)).
- **Secure the webhook.** A `rest-hook` endpoint accepts POSTs from outside your trust
  boundary. Require the header secret or mutual TLS, accept only the registered server's
  subscriptions, and put the notification on the bus before doing any work so a slow
  downstream never causes the FHIR server to time out and mark the subscription in error.
- **Plan for poison messages and replays.** Park what cannot be processed in a dead-letter
  topic with the reason attached, and make every consumer safe to re-run from an earlier
  offset.
- **Rebuilds need a source of truth.** Derived views will be rebuilt after a bug. Decide
  whether the rebuild source is the retained topic, the lakehouse bronze layer or the source
  system, and test it.

## Lab

No lab repository covers this chapter. A self-contained exercise:

1. Write a small webhook receiver that accepts the notification Bundle above, stores the last
   event number per subscription, and publishes one message per `focus` reference to a local
   Kafka-compatible broker, keyed by patient.
2. Replay three notifications with event numbers 1, 2 and 5. Confirm the receiver flags the
   gap, and write down which recovery call you would make against a server that does not
   support `$events`.
3. Stop the consumer, send ten more, and measure lag in seconds, not messages.

## Design guidance

1. **Prefer topic-based FHIR Subscriptions** where the server offers them (R5, R4B, or R4 through
   the backport); request a heartbeat, track event numbers, and keep polling or HL7v2 as the
   planned fallback.
2. **Key streams by patient/encounter ID** for ordering, and let consumer groups scale
   independently rather than sharing one consumer across concerns.
3. **Reach for CDC only when no event interface exists**, and never let a consumer see the raw
   source schema — insert a transformation layer unconditionally.
4. **Enforce a schema registry once you have more than a couple of consumers** — the cost of
   adopting one late is a production incident, not a migration.
5. **Distinguish moving events from maintaining current-state views** — the latter needs stream
   processing (windowed joins/aggregates), not just a bus.

## Check yourself

1. Why is the topic-based Subscriptions model more reliable than R4's criteria-based model, and
   how can a server that is still on plain R4 offer it?
2. A notification arrives with event number 5 and your receiver last processed 2. What happened,
   and what are your recovery options?
3. A legacy lab system has no HL7v2 or FHIR interface at all. What integration pattern applies, and
   what must sit immediately downstream of it before any consumer sees the data?
4. Why does adding a schema registry become necessary as consumer count grows, even if no schema
   change has broken anything yet?

## Further reading

- [Subscriptions R5 Backport IG](https://hl7.org/fhir/uv/subscriptions-backport/) · [FHIR R5 Subscriptions framework](https://hl7.org/fhir/R5/subscriptions.html) · [FHIR version migration & compatibility](../02-interoperability/15-fhir-version-migration.md)
- [Debezium](https://debezium.io/) · [Confluent Schema Registry](https://docs.confluent.io/platform/current/schema-registry/index.html) · [AWS Glue Schema Registry](https://docs.aws.amazon.com/glue/latest/dg/schema-registry.html) · [Event Hubs for Apache Kafka](https://learn.microsoft.com/en-us/azure/event-hubs/azure-event-hubs-apache-kafka-overview)
- [Event-driven patterns](./01-event-driven.md) · [Real-time streaming clinical analytics](./04-realtime-streaming-analytics.md)
