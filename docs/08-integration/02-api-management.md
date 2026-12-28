# API management

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain what an API gateway or management layer provides in front of health APIs.
- Identify what a generic gateway gets wrong with FHIR: authorization, paging links, caching, asynchronous export and logging.
- Split enforcement between the gateway and the FHIR server, and say which decisions only the FHIR server can make.
- Design access for internal, partner and patient consumers, including the regulatory duties that land on the API layer.

## Why a management layer

When you expose a [FHIR](../02-interoperability/01-fhir.md) API or a custom health API to
apps, partners or patients, you need consistent control over security, traffic and
observability in front of the service, so each backend does not reinvent authentication,
throttling and logging.

```mermaid
flowchart TB
  Apps["Apps, partners, patients"] --> GW["API gateway"]
  Portal["Developer portal<br/>registration, docs, keys"] -.-> GW
  GW --> Authz["Token validation<br/>coarse scope checks"]
  GW --> RL["Rate limits and quotas"]
  GW --> Log["Access and audit logs"]
  GW --> FHIR["FHIR server<br/>compartment and search enforcement"]
  IdP["Authorization server<br/>SMART on FHIR"] -.-> GW
```

## What it provides

- **Authentication and authorization.** Validate OAuth 2.0 access tokens issued under
  [SMART on FHIR](../02-interoperability/05-smart-on-fhir.md) and reject requests whose scopes
  cannot possibly cover the call.
- **Rate limiting and quotas.** Protect the store from runaway queries and enforce fair use
  per client. Some managed FHIR services bill per request, which turns an unthrottled client
  into a cost incident (see [TCO](../01-foundations/03-tradeoffs-tco.md)).
- **Traffic management.** Routing, versioning, TLS termination, request-size limits.
- **Audit and observability.** Who called what, for which patient, with what result; metrics
  and traces for service-level objectives.
- **Developer experience.** A portal for registration, credentials and documentation.

Products: AWS API Gateway, Azure API Management, Google Apigee, Kong and similar. All of them
are generic HTTP gateways. None understands FHIR out of the box, which is the rest of this
chapter.

## What a generic gateway gets wrong with FHIR

### Authorization is not path-based

A REST gateway authorizes by method and path. A SMART scope such as `patient/Observation.rs`
says something a path cannot: read and search Observations **in one patient's compartment**.
Several FHIR features let a single request reach data that its URL does not name:

- `_include` and `_revinclude` pull in other resource types; chained parameters and `_has`
  filter on them.
- `POST [base]/[type]/_search` puts the search parameters in a form body, not the URL.
- A `batch` or `transaction` Bundle POSTed to the base URL carries many requests of many types.
- `Patient/[id]/$everything` and GraphQL return whole graphs.
- SMART v2 scopes can carry search-parameter constraints
  (`patient/Observation.rs?category=...|vital-signs`).

The gateway can make coarse checks. The compartment decision belongs to the FHIR server (or
to a FHIR-aware authorization component in front of it), because only it can tell whether a
resource belongs to the patient in the token.

### Worked example: who decides?

Token: `scope = patient/Patient.r patient/Observation.rs`, `patient = 123`.

| Request | Gateway can decide? | Outcome |
| --- | --- | --- |
| `GET /Observation?patient=123&category=laboratory` | Yes: type and verb in scope, `patient` matches the token | Forward |
| `GET /Observation?patient=456` | Yes: patient mismatch | Reject, 403 |
| `GET /Observation?code=718-7` (no patient parameter) | No | Forward; the server must restrict results to patient 123 |
| `GET /Observation?subject:Patient.name=smith` | No: chained search | Server restricts, or rejects |
| `GET /Patient?_revinclude=Condition:patient` | Partly: `Patient.r` has no search, Condition not granted | Reject, 403 |
| `POST /Observation/_search` with a form body | Only if the gateway parses the body | Parse it, or let the server decide |
| `POST /` with a transaction Bundle | Only by unpacking every entry | Block for patient-facing clients |
| `GET /Patient/123/$everything` | No: returns types outside the scopes | Block unless the server filters by scope |

The rule that follows: **deny at the edge what is certainly wrong, and never treat a pass at
the edge as authorization.** Managed services encode the same caution. Azure Health Data
Services, for example, documents that its SMART role allows read and search only, rejects
`_include`, `_revinclude` and chained searches that reach a resource type the token does not
cover, and requires `system/` scopes for `$export`.

### The server's URLs leak through

FHIR responses contain absolute URLs: `Bundle.link` (`self`, `next`), `Bundle.entry.fullUrl`,
`Location` and `Content-Location` headers, the CapabilityStatement, and the endpoints in
`.well-known/smart-configuration`. If the gateway exposes `https://api.example.org/fhir` and
the backend believes it is `https://fhir-internal:8080`, the first page of a search works and
the `next` link points at an address the client cannot reach. Configure the backend with its
public base URL (or forward the standard proxy headers it honours). Do not rewrite response
bodies with regular expressions, and do not construct paging URLs: the specification says
paging links are opaque to the client.

### Caching and headers

A FHIR response depends on the token, so a shared cache keyed on the URL will serve one user's
PHI to another. Cache only what is public and identical for everyone: the CapabilityStatement,
the SMART configuration document, terminology content. Pass FHIR's headers through untouched;
a gateway that strips unknown headers breaks conditional create (`If-None-Exist`), version-aware
updates (`If-Match` and `ETag`) and asynchronous requests (`Prefer: respond-async`).

### Asynchronous export does not fit request/response defaults

[Bulk Data](../02-interoperability/01-fhir.md) export starts with a kick-off request that
returns `202 Accepted` and a status URL; the client polls, then downloads large NDJSON files.
Gateway response timeouts, body-size limits and per-minute quotas tuned for interactive calls
all get in the way. Route export on its own policy: `system/` scopes only, a low concurrency
limit per client, long download timeouts, and file URLs that still require the access token.

### Throttle by cost, and say so properly

One search with `_count=1000` and three `_include`s costs more than a thousand single reads.
Cap `_count`, restrict expensive parameters per client class, and return `429 Too Many
Requests` with a `Retry-After` header so well-behaved clients back off. Return errors as a
FHIR `OperationOutcome`, not as the gateway's HTML error page; client libraries parse it.

### Logs become PHI

`GET /Patient?family=Doe&birthdate=1965-04-12` writes identifiers into every access log on the
path. Prefer `POST _search` for parameter-heavy searches, mask query strings in gateway logs,
and treat those logs as PHI with the same access control and retention as the audit trail.
For the audit record itself, FHIR `AuditEvent` and the IHE Basic Audit Log Patterns profile
give a standard shape. HIPAA's audit-controls standard sets no retention period; the widely
used six years comes from the documentation-retention rule, so set the period in policy (see
[HIPAA](../03-compliance/00-hipaa.md)).

## Managed FHIR services and SMART

Do not assume the cloud FHIR service is its own authorization server. As of December 2026:

- **Azure Health Data Services FHIR service** supports SMART v1 and v2 scopes, but with
  Microsoft Entra ID as identity provider you need an orchestration layer between the app and
  Entra ID, because Entra does not natively handle SMART scopes, launch context or the
  discovery document. Microsoft publishes an open-source sample for it. The older Azure API for
  FHIR was retired on 30 September 2026.
- **AWS HealthLake** supports SMART v1 and v2 on a data store created as SMART-enabled, using a
  third-party authorization server and a token-validation Lambda function that you supply.
- **Google Cloud Healthcare API** enforces SMART scopes but does not issue tokens. You run an
  external authorization server, and a proxy (Google publishes one, SMARTProxy) passes the
  granted scopes and patient context to the API in `X-Authorization-*` headers. Its
  [documentation](https://docs.cloud.google.com/healthcare-api/docs/smart-on-fhir) describes
  SMART App Launch 1.1.0 and support for the standalone launch sequence.

In each case the pieces in the diagram exist; the question is only which of them you run.

## Designing for three audiences

| Consumer | Authorization | Concerns |
| --- | --- | --- |
| **Internal services** | Client credentials, `system/` scopes, private network | Least privilege per service, no shared super-token |
| **Partners** | SMART Backend Services (signed JWT, `system/` scopes); UDAP-based registration in trust communities | Contracts and BAAs, quotas, versioning, key rotation |
| **Patients** | SMART standalone launch, `patient/` scopes | Identity proofing, consent, access to their own record only |

Regulation puts specific duties on this layer:

- **Payers.** Under CMS-0057-F, impacted payers must offer Patient Access, Provider Access,
  Payer-to-Payer and Prior Authorization APIs by 1 January 2027, and report annual Patient
  Access API usage metrics to CMS, a duty that began on 1 January 2026. The gateway is where
  those metrics are collected. See [payer and value-based care](../02-interoperability/11-payer-value-based-care.md).
- **Certified EHR developers.** ONC's API conditions of certification (45 CFR 170.404) require
  public documentation, published service base URLs, limits on fees, authenticity verification
  of an app developer within ten business days and production registration within five more.
  The developer portal is a compliance artifact. HTI-5 amends Part 170 from 28 December 2026,
  so re-read the current text.

## What breaks

- **The gateway is a single point of failure** for every integration. Run it across zones and
  include it in clinical downtime planning.
- **Token validation adds latency and a dependency.** Validate signed tokens locally against a
  cached key set; if you use token introspection, cache results briefly and decide what
  happens when the authorization server is down (fail closed).
- **Revocation lag.** A cached validation outlives a revoked token; keep access tokens short.
- **Large payloads.** Document attachments and big Bundles exceed default body limits and
  fail in ways that look like application bugs.
- **Version drift.** A partner pinned to one FHIR profile version breaks when the backend
  upgrades; publish the CapabilityStatement per version and announce changes (see
  [data contracts](../05-data-platforms/03-governance-contracts.md)).

## Lab

A self-contained exercise (no lab repository covers this chapter):

1. Run a local FHIR server (for example the `hapiproject/hapi` container) and put any reverse
   proxy in front of it on a different host name and path.
2. Search with `_count=2` and follow the `next` link in the Bundle. Note where it points, then
   fix it through server or proxy configuration, without rewriting response bodies.
3. Extend the worked-example table with three more requests and decide who enforces each.

## Design guidance

- **Put PHI APIs behind the gateway and a private network path**; the gateway is the only front door.
- **Enforce twice.** Coarse scope and patient checks at the edge, compartment and search enforcement at the FHIR server.
- **Give Bulk export its own route and limits.**
- **Rate-limit by cost**, answer with `429` and `Retry-After`, and return `OperationOutcome` errors.
- **Keep PHI out of URLs and logs**, and write an audit record that answers who accessed which patient's data.
- **Version explicitly** and publish what each version supports.
- **Decide early who runs the authorization server**; with managed FHIR services it is usually you.

## Check yourself

1. Why can a path-based gateway rule not enforce `patient/Observation.rs`? Name two FHIR features that defeat it.
2. A client's first search page works but the `next` link fails. What is the likely cause and the right fix?
3. Which responses are safe to cache at the gateway, and why not search results?
4. Why does Bulk export need its own gateway policy?
5. Which reporting duty does CMS-0057-F place on payers that the API layer is best placed to meet?

## Further reading

- [SMART App Launch: scopes and launch context](https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html) · [token introspection](https://hl7.org/fhir/smart-app-launch/token-introspection.html)
- [FHIR R4 RESTful API](https://hl7.org/fhir/R4/http.html) · [Bulk Data Access IG](https://hl7.org/fhir/uv/bulkdata/) · [IHE Basic Audit Log Patterns](https://profiles.ihe.net/ITI/BALP/) · [HL7 UDAP Security IG](https://hl7.org/fhir/us/udap-security/)
- [RFC 6585](https://datatracker.ietf.org/doc/html/rfc6585) (status 429) · [RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662) (token introspection)
- [SMART on FHIR in Azure Health Data Services](https://learn.microsoft.com/en-us/azure/healthcare-apis/fhir/smart-on-fhir) · [SMART on FHIR support for AWS HealthLake](https://docs.aws.amazon.com/healthlake/latest/devguide/reference-smart-on-fhir.html)
- [CMS-0057-F fact sheet](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-prior-authorization-final-rule-cms-0057-f) · [45 CFR 170.404](https://www.ecfr.gov/current/title-45/section-170.404)
- [Building a production GenAI application for HLS](../06-ai-ml/10-genai-app-stack.md) — the LLM gateway applies the same concerns to model traffic
