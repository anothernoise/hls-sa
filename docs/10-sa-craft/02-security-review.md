# Security review

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain how a design's security review relates to the HIPAA risk analysis, and what each must produce.
- Threat-model the PHI flows of an architecture with STRIDE and turn the result into a risk register.
- Specify audit logging with FHIR AuditEvent and IHE ATNA, including break-glass access.
- Bring availability, contingency and downtime into the review, and assemble evidence a reviewer can check.

## The review is a gate, not a formality

Before a design that touches PHI is built, it passes a **security review**. The architect owns getting it through, by designing to known controls and threat-modeling the PHI flows before the meeting. This is the [Validate](../00-orientation/02-sa-operating-model.md) step made concrete. It builds on the [Security pillar](../01-foundations/01-well-architected.md) and on [HIPAA](../03-compliance/00-hipaa.md), which explains the rule this chapter applies.

Three activities are easy to confuse:

| Activity | Scope | Owner | Output |
|---|---|---|---|
| **HIPAA risk analysis** | All ePHI the organization holds | Security officer | Organization-wide risk register |
| **Security review** | One design or change | Security architecture, with you | Findings, conditions, sign-off |
| **Threat model** | One system's data flows | You, with security | Threats, controls, residual risks |

Your threat model feeds the review, and the review's residual risks feed the risk analysis.

## Start from the HIPAA risk analysis

The Security Rule requires a covered entity or business associate to conduct "an accurate and thorough assessment" of the risks and vulnerabilities to the confidentiality, integrity and availability of its ePHI (45 CFR 164.308(a)(1)(ii)(A)). It is a required specification. The next one, risk management (164.308(a)(1)(ii)(B)), requires security measures that reduce those risks to a reasonable and appropriate level. A separate standard (164.308(a)(8)) requires re-evaluation when the environment or operations change. A new system is such a change.

This matters to a design review for two reasons. The Rule's flexibility is tied to the analysis: when a specification is "addressable", such as encryption at rest, the decision about how to meet it must be reasoned from assessed risk and written down. And the proposed Security Rule update of January 2025, which is not final as of December 2026, would make the expectations explicit: a written technology asset inventory and a network map as the basis of the analysis.

The usual method is NIST SP 800-30: identify threat sources and events, the vulnerabilities they could exploit, the likelihood, and the impact; combine likelihood and impact into a risk level; decide a response. NIST SP 800-66 Rev. 2 maps that method onto the Security Rule. ONC and OCR publish a Security Risk Assessment Tool aimed at small and medium practices; it shows the expected shape even if your organization uses a GRC product.

Ask for the organization's current risk analysis before the review. If your system adds a new place where ePHI lives, a new vendor or a new external interface, say which entries change.

## Threat-model the PHI flows

Draw the data-flow diagram first, with trust boundaries, then walk each hop with **STRIDE** (spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege).

```mermaid
flowchart LR
  In["Ingress<br/>EHR, apps, devices"] --> Proc["Processing"]
  Proc --> Store["PHI stores"]
  Store --> Out["Egress<br/>APIs, exports, logs,<br/>backups, support access"]
  Stride["STRIDE at every hop<br/>and every trust boundary"] -.-> Proc
```

Most leaks happen at an edge someone forgot, not in the main database: an export bucket, application logs shipped to an uncovered tool, a support engineer's screen share, a backup copied to a test environment. Enumerate every egress path, including the ones operations will add later.

### Worked example: reviewing a patient-facing app

A patient app uses [SMART on FHIR](../02-interoperability/05-smart-on-fhir.md) to read from the EHR's FHIR API through an API gateway; a nightly job exports de-identified data for analytics. An extract from the threat model:

| Hop | STRIDE | Threat | Control | Evidence for the reviewer |
|---|---|---|---|---|
| App to authorization server | S | Stolen authorization code replayed | PKCE with S256, exact redirect URI match, short-lived codes | Authorization server configuration; negative test |
| App to FHIR API | E | Token for one patient used to read another | Patient-context enforcement on every request, not only at launch | Test: request another patient's ID, expect 403 |
| Gateway | D | Bulk scraping or request flood | Per-client rate limits, anomaly alerts | Gateway policy; alert rule |
| FHIR API | R | A user denies viewing a record | AuditEvent per read, stored outside the application's control | Sample audit record; write-once storage setting |
| Logs | I | PHI in URLs or error bodies reaches a logging vendor | Redaction at source; no PHI in query strings | Log sample scan; see [observability](./07-observability-for-clinical-platforms.md) |
| Export job | I | "De-identified" export can be re-identified | Expert determination or Safe Harbor checklist; see [de-identification](../03-compliance/04-deidentification-consent.md) | Determination report; export schema |
| Export job | T | Pipeline code altered to widen the export | Signed builds, reviewed infrastructure-as-code changes | Change history; pipeline policy |

Each surviving threat becomes a row in the risk register:

| Risk | Likelihood | Impact | Level | Response | Owner |
|---|---|---|---|---|---|
| Cross-patient read through a flawed scope check | Low | High | Medium | Mitigate: automated negative tests in the build | Product owner |
| PHI in third-party logs | Medium | High | High | Mitigate: redaction, plus a BAA with the vendor | Platform lead |
| Re-identification of the analytics export | Low | High | Medium | Mitigate, then accept the residual risk | Privacy officer |

The scales are the organization's, not yours. The architect proposes; a named risk owner accepts. A review that ends with the architect accepting residual risk has no owner for it.

## PHI control checklist

- **Encryption.** At rest and in transit. Under HIPAA both are addressable, which means implement them or document an equivalent; no algorithm is named in the Rule. In practice use current NIST-approved algorithms, managed keys with rotation, and TLS for internal traffic too.
- **Identity and access.** Unique user identification is required. Add least privilege, multi-factor authentication for people, short-lived credentials for workloads, and deny by default.
- **Emergency access.** An emergency access procedure is a required specification (164.312(a)(2)(ii)). Design break-glass deliberately; see below.
- **Network.** PHI stores on private networks, private endpoints to managed services, no public buckets, controlled egress, segmentation that limits lateral movement.
- **Audit.** Record who did what to whose data. The Rule sets no retention period for audit logs; six years is a common policy borrowed from the documentation rule (164.316(b)(2)(i)). Write-once storage is an organizational choice that makes the log credible.
- **Vendors.** A business associate agreement with every party that handles PHI, including logging, support and AI services. See the [vendor evaluation](./06-vendor-rfp-evaluation.md).
- **Vulnerabilities and software supply chain.** Patch operating systems, dependencies and images within agreed deadlines, scan for vulnerabilities on a schedule, commission penetration tests, scan dependencies in the pipeline and keep a software bill of materials (SBOM). The January 2025 proposed rule would require vulnerability scans at least every six months and penetration tests at least every 12 months; it is not final as of December 2026.
- **Secrets.** A managed secret store with rotation; nothing in code or images.
- **Data lifecycle.** Retention, deletion, and de-identification before data leaves the trust boundary.
- **Incident response.** A tested runbook and a breach-assessment path with named roles.

For AI components add the checks in [AI security and threat modeling](../06-ai-ml/11-ai-security-threat-modeling.md).

## Audit: AuditEvent, ATNA and break-glass

HIPAA's audit-controls standard (164.312(b)) asks for mechanisms that record and examine activity, and 164.308(a)(1)(ii)(D) requires that someone regularly reviews those records. Healthcare has its own standards for the record itself:

- **FHIR AuditEvent** is the resource for a security-relevant event: its type, the action, when it was recorded, the outcome, the agents involved and the entities touched.
- **IHE ATNA** (Audit Trail and Node Authentication) is the long-standing profile for node authentication, event logging and a central audit record repository. It is what health information exchanges and imaging systems expect.
- **IHE BALP** (Basic Audit Log Patterns) profiles AuditEvent for common cases such as RESTful reads and token-authorized access. It is a trial-implementation guide.

**Break-glass** lets a clinician override a normal access restriction in an emergency. The design has four parts: a deliberate action with a stated reason, access that is limited in time and scope, an immediate alert to privacy staff, and review of every use. The audit record carries the purpose of use and the stated reason. This book records both in the event-level `purposeOfEvent`: the `BTG` code, with the clinician's reason in `text`. A minimal R4 example for a break-glass read:

```json
{
  "resourceType": "AuditEvent",
  "type": {
    "system": "http://terminology.hl7.org/CodeSystem/audit-event-type",
    "code": "rest"
  },
  "subtype": [
    { "system": "http://hl7.org/fhir/restful-interaction", "code": "read" }
  ],
  "action": "R",
  "recorded": "2026-12-21T03:14:07Z",
  "outcome": "0",
  "purposeOfEvent": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ActReason",
          "code": "BTG",
          "display": "break the glass"
        }
      ],
      "text": "Patient unresponsive in ED; no treatment relationship on record"
    }
  ],
  "agent": [
    {
      "who": { "reference": "Practitioner/dr-osei" },
      "requestor": true
    }
  ],
  "source": { "observer": { "display": "fhir-gateway-prod" } },
  "entity": [
    {
      "what": { "reference": "Patient/123" },
      "type": {
        "system": "http://terminology.hl7.org/CodeSystem/audit-entity-type",
        "code": "1"
      },
      "role": {
        "system": "http://terminology.hl7.org/CodeSystem/object-role",
        "code": "1"
      }
    }
  ]
}
```

A rule that finds every event with purpose `BTG` and opens a review task is the control; the record alone is not. Some gateways and products record the purpose on `agent.purposeOfUse` instead, so if records come from more than one producer, the rule checks both elements. R4 defines no search parameter for either, so run the rule on the audit store or a custom `SearchParameter`. Audit records are themselves PHI, because they link a person to a patient, so protect and retain them like PHI.

## Availability is part of the review

Security reviews tend to stop at confidentiality. The Security Rule does not: the contingency plan standard (164.308(a)(7)) requires a data backup plan, a disaster recovery plan and an emergency mode operation plan, with testing and a criticality analysis as addressable specifications. Bring to the review:

- recovery time and recovery point objectives agreed with the clinical owner, and the date of the last restore test;
- what users do while the system is down, for four hours and for four days ([health system operations](../00-orientation/04-health-system-operations.md) describes clinical downtime procedures);
- which external services the design depends on, and what happens if one is compromised and must be disconnected. Cases 6 and 7 in the [failure-mode case studies](./05-failure-mode-case-studies.md) show both failure types.

A ransomware scenario belongs in every threat model for a clinical system: assume one credential is stolen, and ask how far it reaches and whether backups are out of its reach.

## Make it evidence, not opinion

Controls expressed as code can be proved. Infrastructure-as-code modules that enforce encryption, private networking and logging, plus policy checks in the pipeline, let you show that a control applies everywhere, and the same evidence serves [HITRUST](../03-compliance/01-hitrust.md) and, for regulated software, [GxP validation](../03-compliance/02-gxp-part11.md). The review packet:

1. Context and container diagrams and the data-flow diagram with trust boundaries ([C4 and ADRs](../01-foundations/02-c4-and-adrs.md)).
2. Data classification: which stores hold PHI, and which hold de-identified or limited data.
3. The threat model and the proposed risk-register rows.
4. A control-to-requirement mapping, with a link to the code or configuration behind each control.
5. The vendor list with BAA status.
6. The latest vulnerability scan and penetration-test results, with open findings and their due dates.
7. Contingency and downtime answers.
8. Open questions and the decisions you want from the reviewers.

## Lab

The public repository [`anothernoise/hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) contains a runnable SMART on FHIR app in `smart-app/`. Use it as the system under review:

1. Draw its data-flow diagram and mark the trust boundaries.
2. Write a STRIDE table of at least eight rows in the format above, with evidence you could collect from the code or its tests.
3. Turn the three most serious threats into risk-register rows with a proposed owner.
4. Write the AuditEvent the app's backend should emit for one read, and say where it would be stored.

## Design guidance

1. **Tie the design to the risk analysis.** Name the entries your system adds or changes.
2. **Threat-model the edges first**: exports, logs, backups, support access, vendors.
3. **Give every threat a control and every control a piece of evidence.**
4. **Treat addressable as "decide and document", never as optional.**
5. **Design audit and break-glass together**, with a review process, not only a log.
6. **Put availability and downtime in scope**, including loss of an external dependency.
7. **Leave risk acceptance to a named owner.**

## Check yourself

1. Which Security Rule provision requires a risk analysis, and what must it assess?
2. How do a risk analysis, a security review and a threat model differ in scope and owner?
3. In the worked example, what evidence shows that a token for one patient cannot read another patient's data?
4. Does HIPAA set a retention period for audit logs? Where does the six-year figure come from?
5. What are the four parts of a break-glass design, and which element of the AuditEvent carries the reason?
6. Which three plans does the contingency plan standard require?

## Further reading

- 45 CFR [164.308](https://www.ecfr.gov/current/title-45/section-164.308) (administrative safeguards), [164.312](https://www.ecfr.gov/current/title-45/section-164.312) (technical safeguards), [164.316](https://www.ecfr.gov/current/title-45/section-164.316) (documentation)
- [NIST SP 800-30 Rev. 1: Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) · [NIST SP 800-66 Rev. 2: Implementing the HIPAA Security Rule](https://csrc.nist.gov/pubs/sp/800/66/r2/final)
- [Security Risk Assessment Tool](https://www.healthit.gov/topic/privacy-security-and-hipaa/security-risk-assessment-tool) (ONC and OCR)
- [HIPAA Security Rule proposed rule, January 2025](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information)
- [FHIR R4 AuditEvent](https://hl7.org/fhir/R4/auditevent.html) · [IHE ATNA profile](https://profiles.ihe.net/ITI/TF/Volume1/ch-9.html) · [IHE Basic Audit Log Patterns](https://profiles.ihe.net/ITI/BALP/)
- [STRIDE threat categories (Microsoft)](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) · [OWASP threat modeling process](https://owasp.org/www-community/Threat_Modeling_Process)
- [Architecting for HIPAA security and compliance on AWS](https://docs.aws.amazon.com/whitepapers/latest/architecting-hipaa-security-and-compliance-on-aws/architecting-hipaa-security-and-compliance-on-aws.html)
