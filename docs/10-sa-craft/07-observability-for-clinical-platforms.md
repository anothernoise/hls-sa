# Observability for clinical platforms

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Design a PHI-safe telemetry pipeline for traces, metrics and logs, and a separate path for the audit trail.
- Set service level objectives (SLOs) by clinical stakes, compute an error budget and choose a burn-rate alert.
- Monitor HL7v2 interfaces and data freshness, which generic web monitoring misses.
- Use FHIR AuditEvent records as a live signal for inappropriate access, including break-glass.

## From a logging line to an operable platform

The [security review](./02-security-review.md) asks for logging hygiene, audit and incident response. The [GenAI app stack](../06-ai-ml/10-genai-app-stack.md) covers tracing for one kind of system. This chapter is the general design underneath both: how a platform that carries PHI is instrumented so that it can be debugged, alerted on and audited.

```mermaid
flowchart TB
  Svc["Services and<br/>interface engine"] -->|"traces, metrics, logs"| Col["Collector<br/>allow-list and redaction"]
  Col --> Obs["Observability backend<br/>sampled, short retention"]
  Obs --> SLO["SLOs and paging"]
  Svc -->|"audit events<br/>never sampled"| Aud["Audit repository<br/>write-once, long retention"]
  Aud --> Rev["Access review and<br/>anomaly alerts"]
```

## Four signals, two pipelines

Standard practice names three signals. A clinical platform has a fourth, and it travels separately.

- **Traces** show the path of one request across services, so a slow FHIR read can be followed end to end.
- **Metrics** are aggregates: rate, errors, latency percentiles, queue depth. You alert on these.
- **Logs** are structured events carrying the detail the other two cannot.
- **The audit trail** records who did what to whose data and why. HIPAA requires mechanisms to record and examine activity (45 CFR 164.312(b)) and regular review of those records (164.308(a)(1)(ii)(D)); [GxP](../03-compliance/02-gxp-part11.md) systems need audit trails under 21 CFR 11.10(e).

Sampling a trace is a reasonable cost decision. Sampling the audit trail is a gap. So the audit path gets its own delivery guarantee, its own store, its own retention (set by policy; HIPAA names no period for logs) and its own, much smaller, set of readers. The format is covered in the security review chapter: **FHIR AuditEvent**, with **IHE ATNA** and the **Basic Audit Log Patterns** guide as the profiles to follow.

## OpenTelemetry as the instrumentation standard

**OpenTelemetry** is the vendor-neutral API, SDK and collector for traces, metrics and logs. Instrument once and export to any backend, which is the telemetry form of the [portability](../04-cloud-platforms/08-portability-lock-in.md) argument. **W3C Trace Context** carries a trace identifier across service boundaries in the `traceparent` header, so a request that touches four services appears as one trace.

One healthcare-specific gap: an HL7v2 message over MLLP has no header to carry trace context. Bridge it by recording the message control ID (MSH-10) as a span attribute where the message enters, and by logging the same ID in the interface engine. The control ID lets you join the engine's log to the trace. It is usually safe, but the sender defines its content and can embed identifiers or timestamps, so check each sender's format. It also links a trace to a patient's message, so treat it as sensitive.

## PHI-safe telemetry

Telemetry leaks PHI by accident: a URL with a name in the query string, a debug line that dumps a resource body, a patient identifier used as a metric label.

- **Log references, not payloads.** Record the resource type and interaction, not the body.
- **Never use a patient or user identifier as a metric label.** It leaks, and it creates one time series per patient, which makes the metrics backend slow and expensive.
- **Allow-list, do not deny-list.** An allow-list drops an unknown field. A deny-list ships it until someone notices.
- **Redact again at the collector.** Application discipline will miss a case.
- **Treat the backend as holding PHI anyway.** Sign a BAA with the vendor, keep it in the right region, and restrict who can query it ([HIPAA](../03-compliance/00-hipaa.md)).

### Worked example: a fail-closed collector

The OpenTelemetry Collector's redaction processor (in the contrib distribution) removes every attribute that is not on an allowed list and masks values that match blocked patterns:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317     # in a container; publish the port to localhost only
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
  redaction:
    allow_all_keys: false          # fail closed
    allowed_keys:
      - service.name
      - http.request.method
      - http.route                 # the template "/Patient/{id}", not the path
      - http.response.status_code
      - fhir.resource_type         # custom attribute
      - fhir.interaction           # custom attribute
      - hl7.message_type           # custom, for example "ADT^A01"
      - hl7.control_id             # MSH-10
    blocked_values:
      - "[0-9]{3}-[0-9]{2}-[0-9]{4}"   # US social security number shape
    summary: info                  # count redactions, do not list the keys

exporters:
  debug:                           # prints to the collector's log, for testing only
    verbosity: detailed            # in production, use your backend's exporter

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [redaction, batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [redaction, batch]
      exporters: [debug]
    logs:
      receivers: [otlp]
      processors: [redaction, batch]
      exporters: [debug]
```

Three cautions. As of December 2026 the processor is beta for traces and alpha for logs and metrics, so pin a version and test each upgrade. It covers attributes by default; log bodies and span names are processed only where you enable that, and free-text bodies are best not exported at all. And `http.route` is safe only if your framework reports the route template; the raw path contains the patient's ID. Before production, send representative telemetry through the pipeline with `summary: debug` and the debug exporter, using synthetic data, and read the output.

## SLOs calibrated to clinical stakes

Use the SLI, SLO and error-budget vocabulary of site reliability engineering, but set a different bar per path.

| Path | Example | SLO style |
| --- | --- | --- |
| Clinical, real time | FHIR read behind a deterioration alert ([streaming analytics](../08-integration/04-realtime-streaming-analytics.md)) | Tight availability and latency; page on fast burn |
| Clinical, interactive | Portal chart load | Latency percentile; page in working hours, ticket otherwise |
| Data movement | HL7v2 feed, FHIR ingestion | Freshness: age of the newest processed event |
| Administrative | Nightly bulk export, reports | Completion by a deadline; ticket, never page |

**Error budget arithmetic.** An availability SLO of 99.9% over 30 days allows 0.1% failure. For a time-based SLO that is 43.2 minutes (43,200 minutes × 0.001). For a request-based SLO on 2 million reads a month it is 2,000 failed reads.

**Burn rate** is how fast the budget is being spent relative to plan; a burn rate of 1 uses exactly the budget over the window. Spending 2% of a 30-day budget in one hour is a burn rate of 14.4 (0.02 × 720 hours), which Google's SRE workbook uses as a page-now threshold when paired with a short confirmation window. Slow burns become tickets. Paging on every blip of a nightly export trains the on-call engineer to ignore pages, which is the operations version of the alarm fatigue in case 2 of the [failure-mode case studies](./05-failure-mode-case-studies.md).

**Freshness is the SLI most clinical platforms lack.** A service can answer every request in 50 ms and still show yesterday's medication list because a feed stopped. Measure the gap between the event time in the source message and the time the data became readable, and alert on it.

## Monitoring the interfaces

The [HL7v2](../02-interoperability/00-hl7v2.md) feeds and the interface engine fail in ways an HTTP dashboard does not show. Watch, per channel:

| Signal | Why | Alert when |
| --- | --- | --- |
| Queue depth and age of the oldest message | A stuck message blocks everything behind it on an ordered channel | Oldest message older than the freshness SLO |
| Acknowledgement codes (MSA-1: AA, AE, AR) | Errors and rejects mean the receiver is not accepting messages | AE or AR rate above baseline |
| Message rate against the expected pattern | A silent feed raises no errors | No ADT messages for N minutes during hours when admissions always occur |
| Connection state and reconnects | VPN or certificate problems | Repeated reconnects; certificate close to expiry |
| Dead-letter or error-queue count | Each entry is a clinical fact not delivered | Any growth; someone must own the queue |

Silence detection is the one to build first. When an upstream system is cut off or crashes, as in cases 6 and 7 of the failure-mode case studies, what a downstream system sees is a feed that stops.

Add a **synthetic transaction**: a scheduled request against a designated test patient that exercises sign-in, a FHIR read and, where possible, a message through the interface. It tells you the path is broken before a clinician does. Decide who tells clinical units when it fails; that is part of the downtime procedure in [health system operations](../00-orientation/04-health-system-operations.md).

## The audit trail as a live signal

An audit trail that is only read after an incident is a missed control. The same events support detection:

| Rule | What it catches |
| --- | --- |
| Every break-glass event (purpose of use `BTG`) opens a review task | Emergency access used as a shortcut |
| A user reads many more patients than their peers in the same role | Snooping or a compromised account |
| Access to records flagged as staff, relatives or public figures | The classic privacy complaint |
| A service account's pattern changes after a deployment | A new code path reading more than intended |
| Bulk export outside the scheduled window | Data exfiltration |

Send these to the privacy and security teams, not to the engineering on-call rota, and record the outcome of each review: the review record is itself evidence for [HITRUST](../03-compliance/01-hitrust.md) and for the HIPAA activity-review requirement. Audit records link a person to a patient, so they are PHI. Limit who can query them, and audit that access too.

## What goes wrong

- **The telemetry pipeline is the outage.** If collectors or the backend are down, you are blind. Monitor the monitor from outside it.
- **Cardinality explosion.** One unbounded label multiplies cost and slows every query.
- **Residency broken by logs.** A US-hosted backend receiving EU telemetry is a cross-border transfer ([GDPR and residency](../03-compliance/03-gdpr-residency.md)).
- **Audit events lost under load.** Buffer and retry; if the audit write fails, decide deliberately whether the clinical request should fail too. Most clinical systems let care proceed and raise an alarm.
- **Clock skew.** Audit and trace timelines are useless if hosts disagree about time. Synchronize clocks and record in UTC.
- **Dashboards without owners.** Every alert needs a named responder and a runbook.

## Lab

A self-contained exercise; a laptop is enough.

1. Run the OpenTelemetry Collector contrib image with the configuration above, publishing its ports to `127.0.0.1` only.
2. Send it a span carrying one allowed attribute, one unknown attribute (`patient.name`) and one allowed attribute whose value looks like a social security number. Confirm the unknown key is dropped and the value is masked.
3. For a service with 5 million requests a month and a 99.95% SLO, compute the error budget in requests and the number of failures in one hour that equals a burn rate of 14.4.
4. Write three interface alerts and two audit rules for a system you know, each with an owner.

## Design guidance

1. **Instrument with OpenTelemetry from the start**, and carry the HL7v2 control ID across the MLLP gap.
2. **Allow-list telemetry fields and redact again at the collector.**
3. **Give the audit trail its own pipeline**: never sampled, write-once, separately retained, narrowly readable.
4. **Set SLOs per path and add a freshness SLI** for every feed.
5. **Alert on silence**, not only on errors.
6. **Route audit alerts to privacy and security**, and keep the review records.
7. **Keep telemetry in the same region and under the same BAA as the data.**

## Check yourself

1. Why does the audit trail travel in a separate pipeline from traces, metrics and logs?
2. Why does an allow-list fail more safely than a deny-list, and which setting in the example makes the collector fail closed?
3. How many minutes of downtime does a 99.9% SLO allow in 30 days, and what does a burn rate of 14.4 mean?
4. Which interface signal detects a feed that has stopped without errors?
5. Give two audit rules and say who should receive the alerts.
6. Why should a patient identifier never be a metric label?

## Further reading

- [OpenTelemetry](https://opentelemetry.io/) · [handling sensitive data](https://opentelemetry.io/docs/security/handling-sensitive-data/) · [redaction processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/redactionprocessor)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- Google SRE: [Service level objectives](https://sre.google/sre-book/service-level-objectives/) · [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [FHIR R4 AuditEvent](https://hl7.org/fhir/R4/auditevent.html) · [IHE ATNA](https://profiles.ihe.net/ITI/TF/Volume1/ch-9.html) · [IHE Basic Audit Log Patterns](https://profiles.ihe.net/ITI/BALP/)
- 45 CFR [164.308](https://www.ecfr.gov/current/title-45/section-164.308) and [164.312](https://www.ecfr.gov/current/title-45/section-164.312) · 21 CFR [11.10](https://www.ecfr.gov/current/title-21/section-11.10)
- [Security review](./02-security-review.md) · [HITRUST evidence pack lab](../03-compliance/08-hitrust-evidence-lab.md)
