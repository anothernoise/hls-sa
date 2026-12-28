# Capstone exemplar (worked example)

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Calibrate your own capstone submission against a complete worked example.
- See how the seven deliverables and the six design questions of the brief come together in one design.
- Score a submission against the capstone rubric before it is reviewed, and name its weakest point.

## What this is (and is not)

This is **one credible answer** to the [capstone brief](./03-capstone.md), not the answer. Read it after you have drafted your own, and compare structure and rigour, not technology choices. A different cloud, a different AI feature or a different dominant quality attribute can be equally good if it is defended as well. The exemplar follows the seven-section shape of the [reference architectures](../09-reference-architectures/00-overview.md).

The company, its volumes and its budget are fictional. Regulatory statements are as of December 2026.

## 1. Requirements summary

**Problem.** MedBridge Health runs a patient-facing app and a clinician portal, integrates with hospital EHRs, and wants AI features and real-world-evidence (RWE) partnerships. It serves US and Canadian patients and is opening a pilot in Germany next year.

**Scope.** In: patient app, clinician portal, EHR ingestion, one AI feature, an RWD/RWE data layer. Out: billing and revenue-cycle systems, and the EHR itself. At pilot the AI feature is switched on for US patients only; the Canadian and German stacks disable it by a per-region setting until in-region inference exists, and their portals show the chart without it.

**Stakeholders.** Clinicians (chart access, alert burden), patients (access, consent), privacy officer, CISO, CFO, RWE research partners, and the partner hospitals' integration teams.

**Functional requirements (excerpt).** FR-01: clinicians can search a patient's problems and medications in the portal. FR-02: patients can view their own record and message their care team. FR-03: the platform ingests HL7v2 ADT and results, and FHIR, from partner EHRs. FR-04: the portal shows a generated summary of the patient's chart to the clinician (US only at pilot).

**Non-functional requirements (excerpt; see the [discovery template](./00-discovery-requirements.md)):**

| ID | Requirement | Source |
| --- | --- | --- |
| NFR-01 | PHI encrypted at rest with customer-managed keys and in transit with TLS 1.2+ | HIPAA Security Rule (addressable) and security policy |
| NFR-02 | US data stays in US regions, Canadian data in Canadian regions, German pilot data in EU regions, including logs, backups and model inference | Customer contracts and privacy officer; see [regional compliance](../03-compliance/05-regional-compliance.md) |
| NFR-03 | Portal FHIR read P95 under 500 ms at peak | Clinical stakeholders |
| NFR-04 | Every PHI access is logged and reviewed (HIPAA §164.312(b), §164.308(a)(1)(ii)(D)); logs kept six years | Regulation for the logging; **company policy** for the six years |
| NFR-05 | The chart summary cites the resources it used and can be dismissed or corrected | Clinical safety; [clinical RAG](../06-ai-ml/02-rag-clinical.md) |
| NFR-06 | A new EHR message is visible in the FHIR store within 5 minutes (P99). The summary is built from the FHIR store at request time, cached for at most 15 minutes, and shows its "as of" time | CMIO |
| NFR-07 | Cloud run cost under $15,000 a month at pilot volume (one 50-bed hospital) | CFO |

NFR-06 exists because a summary that silently misses this morning's lab result is worse than no summary.

## 2. Architecture: context and containers

```mermaid
flowchart LR
  Clinician["Clinician"] -->|"portal"| Sys["MedBridge platform"]
  Patient["Patient"] -->|"app"| Sys
  EHR["Hospital EHR"] -->|"HL7v2 and FHIR"| Sys
  Sys -->|"tokenized extract"| Partner["RWE research partner"]
```

One regional stack per jurisdiction, with identical code and infrastructure; only configuration differs, such as whether the summary service is on:

```mermaid
flowchart TB
  EHR["Hospital EHR<br/>interface engine"] -->|"HL7v2 over MLLP, VPN"| Conv["MLLP adapter and<br/>HL7v2 to FHIR pipeline"]
  EHR -->|"FHIR over TLS"| Ing["FHIR ingestion API"]
  Conv --> Store["Regional FHIR store"]
  Ing --> Store
  User["Clinician or patient"] --> GW["API gateway"]
  IdP["Authorization server<br/>[SMART]"] -.->|"issues tokens"| User
  GW --> Apps["Portal and patient app<br/>backends"]
  Store -->|"SMART on FHIR"| Apps
  Store -->|"patient-scoped read<br/>at request time"| Sum["Chart-summary service<br/>self-hosted model"]
  Sum --> Apps
  Store -->|"streaming export"| Lake["Regional lakehouse<br/>OMOP"]
  Lake --> Consent["Consent filter<br/>opt-in and withdrawals"]
  Consent --> Token["Tokenization and<br/>de-identification"]
  Token --> Share["Secure data share"]
  Apps -.->|"AuditEvent: user and patient"| Audit["Audit store<br/>[write-once]"]
  Store -.->|"data access logs"| Audit
```

The summary service reads the patient's resources from the FHIR store when the chart is opened. It does not read the lakehouse, so analytics latency cannot make the summary stale.

**Who writes the audit record.** The portal and app backends know the end user, so they write one FHIR AuditEvent per access, summary requests included, naming user and patient. The FHIR store's own record is Cloud Audit Logs: [Data Access logs are off by default](https://docs.cloud.google.com/logging/docs/audit/configure-data-access) and must be enabled, and they name the calling principal, which for a backend is its service account, not the end user. Both go to the write-once store.

**Consent before export.** Where consent is the basis (Germany, and wherever a Canadian contract requires it), the consent filter passes only patients with a current consent for that purpose and drops those who have withdrawn. A negative test with a non-consented and a withdrawn patient runs in the build and before each release of data. The partner contract says what happens to data already shared.

## 3. Key ADRs

- **ADR-01: one region-pinned FHIR store per population**, not one global store. *Why:* NFR-02. *Trade-off:* three stacks to operate; in return, residency is enforced by structure, not by policy.
- **ADR-02: Google Cloud as the single cloud, no on-premises footprint.** *Why:* the Cloud Healthcare API offers managed FHIR and HL7v2 stores in Iowa, Montréal, Toronto and Frankfurt (checked on Google's regions page, December 2026), so one API and one set of infrastructure code serve all three jurisdictions ([Google Cloud](../04-cloud-platforms/02-gcp.md)). Hospitals keep their own interface engines and connect over VPN, so [hybrid](../04-cloud-platforms/06-on-prem-hybrid.md) stops at their edge. *Alternatives:* Azure Health Data Services and AWS HealthLake were assessed the same way (is the managed FHIR service offered in a region of each jurisdiction, and is it on the BAA list?); either can be the right answer if that check passes on the day you run it. A multi-cloud design was rejected because a twelve-person engineering team cannot run two. *Trade-off:* Google has retired several healthcare-branded services, so the design uses only the core stores and keeps HL7v2 mapping and AI in code the team owns ([portability](../04-cloud-platforms/08-portability-lock-in.md)). *Open item:* confirm GPU capacity in each region before the Canadian and German launches.
- **ADR-03: a self-hosted model for the summary**, not an external model API. *Why:* NFR-02 covers inference, and it avoids adding a business associate and processor. *Trade-off:* the team owns GPU capacity, patching and evaluation ([NVIDIA](../04-cloud-platforms/07-nvidia.md)).
- **ADR-04: build the summary from a live, patient-scoped FHIR read**, not from a nightly bulk export. *Why:* NFR-06. *Trade-off:* each summary costs a FHIR query and a generation, bounded by the 15-minute cache.
- **ADR-05: tokenized linkage for the RWE partnership**, not raw data transfer ([RWD and RWE](../05-data-platforms/02-rwd-rwe.md)). *Trade-off:* match-rate tuning, against a much smaller contractual and breach surface.
- **ADR-06: the summary's intended use is to restate the record, not to recommend.** See section 4.

**Evaluating the summary** (design question 5; the thresholds are this example's):

- **Evaluation set.** About 200 de-identified charts from the pilot hospital, weighted toward long and complex ones, with the problems, medications and allergies that must appear marked by clinicians.
- **Acceptance threshold.** Every statement cites a resource; at least 98% of sampled statements are supported by the cited resource; no active allergy or medication is missing. The set is rerun before any model, prompt or retrieval change ships.
- **Monitoring after launch.** A weekly clinician review of a sample, the rate of dismissals and corrections (NFR-05), and a named owner who can switch the summary off.

## 4. Compliance mapping

| Control | Regime | How |
| --- | --- | --- |
| Region-pinned storage, logs, backups and inference | Contracts; GDPR transfer rules; Canadian provincial expectations | ADR-01, ADR-03; organization policy blocks resource creation outside the allowed regions |
| Lawful basis in Germany | GDPR Articles 6 and 9 | Each purpose needs an Article 6 lawful basis **and** an Article 9(2) condition. Care: 6(1)(b) or (f) with 9(2)(h). RWE secondary use: consent under 6(1)(a) and explicit consent under 9(2)(a), recorded per patient and enforced before export ([consent architecture](../03-compliance/09-consent-management-architecture.md)). Counsel confirms who is controller for each. The European Health Data Space is a planning driver: its secondary-use rules start for most data categories in March 2029 |
| Cloud processing of German health data | § 393 SGB V (providers, statutory health and care insurers, and their processors) | Processing in an allowed location (Germany, the EU, or an equivalent or adequate country) by a body with a German establishment; a current C5 Type 2 attestation or accepted equivalent; the customer-side criteria in the report implemented. Before the pilot, check that Google's report covers the services used, and settle with counsel whether MedBridge needs its own attestation |
| Canadian privacy and health privacy | PIPEDA or provincial law; provincial health-privacy laws such as Ontario's PHIPA | Roles (custodian or its agent) and consent terms set in hospital contracts; breach reporting procedure; residency by ADR-01 |
| Impact assessments | GDPR Article 35; Quebec's private-sector privacy act, sections 3.3 and 17; hospital contracts | A data protection impact assessment for the German pilot (large-scale health data and, later, an AI feature). A Canadian privacy impact assessment: Quebec requires one for a project to build a system that handles personal information, and before that information leaves the province, which matters if Toronto rather than Montréal hosts or backs up Quebec residents' data. Owner: privacy officer; signed off before each launch and revisited when the summary is switched on |
| Business associate agreements | HIPAA | Cloud provider only; no model vendor (ADR-03) |
| De-identified, tokenized sharing | HIPAA de-identification; GDPR | ADR-05; expert determination before the first US release ([de-identification](../03-compliance/04-deidentification-consent.md)). Under GDPR, tokenized data is pseudonymised and still personal data, so the Article 6 and 9 basis still applies |
| Audit logging and review | HIPAA §164.312(b), §164.308(a)(1)(ii)(D) | FHIR AuditEvent per access, write-once regional storage, weekly review ([security review](./02-security-review.md)) |
| AI transparency | No ONC duty; hospital contracts; EU AI Act | See below |

**Is the chart summary a medical device?** The brief requires an answer. In the US, decision support for clinicians is outside the device definition only if it meets all four clinical decision support criteria ([FDA SaMD](../06-ai-ml/05-fda-samd.md)):

| Criterion | Chart summary as scoped in FR-04 |
| --- | --- |
| 1. No analysis of images or signals | Met: text, reports and discrete results; no images, waveforms or continuous-monitor streams |
| 2. Displays or analyses medical information | Met |
| 3. Supports or recommends to a clinician | Met: FDA lists patient data reports and summaries here, and the summary gives no specific diagnostic or treatment output or directive (ADR-06) |
| 4. Clinician can independently review the basis | Designed for: every statement links to its source resource (NFR-05), the labelling describes the inputs, method and validation, and the use is not time-critical |

The position MedBridge takes is that a cited summary of the record, with no specific diagnostic or treatment output or directive, is not a device function. A later "suggested next steps" feature would not by itself break it: FDA's January 2026 guidance lists follow-up or next-step options for the clinician to consider under criterion 3. A directive, an alert or other time-critical output, or output whose basis the clinician cannot check would break it. The last is the weak point, because a generative model's reasoning cannot be inspected, so criterion 4 rests on every statement being checkable against its source. The intended-use statement is therefore written down, product changes are checked against it, and regulatory counsel signs the determination. Before the summary is switched on elsewhere, counsel asks the same question for Canada under Health Canada's rules for software as a medical device, and for Germany under the EU Medical Device Regulation. If the EU answer is a device that needs a notified body (class IIa or higher under Rule 11), the EU AI Act treats the feature as high-risk under Article 6(1), with obligations from 2 August 2028; a self-declared class I device is not high-risk by that route ([EU AI Act](../06-ai-ml/06-eu-ai-act.md)). Outside the high-risk tier, the Act's transparency and AI-literacy duties may still apply.

**AI transparency after HTI-5.** An earlier version of this exemplar planned to emit the "source attributes" that ONC's HTI-1 rule required of certified health IT. The HTI-5 final rule (effective 28 December 2026) removed those requirements, and MedBridge is not a certified EHR developer in any case. The model card stays, because partner hospitals' AI governance committees ask for one by contract ([MLOps governance](../06-ai-ml/04-mlops-governance.md), [regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md)).

Run the brief through the [compliance decision guide](../03-compliance/06-compliance-decision-guide.md) yourself (segment: digital health; jurisdictions: US, Canada, EU; AI: yes) and compare your regime list with this table.

## 5. Cost model

The figures are **planning assumptions for a fictional pilot, not vendor prices**. Each line names its driver so you can reprice it with the provider's calculator.

| Component | Driver | Assumption (USD a month) |
| --- | --- | --- |
| FHIR and HL7v2 stores, three regions | Stored volume and request count | 300 |
| MLLP adapter and conversion pipeline | Always-on small cluster per region, messages per day | 600 |
| Portal and app backends, API gateway, web firewall | Request volume; three regional deployments | 900 |
| Identity and authorization server | Monthly active users | 200 |
| Lakehouse storage and compute | Data volume, query hours, auto-suspend | 600 |
| Summary inference (one GPU node, US only at pilot) | GPU node-hours | 2,000 |
| Audit logs, monitoring, backups | Log volume and retention | 400 |
| VPN and data transfer | Hospital connections | 200 |
| **Cloud total** | | **about 5,200** |

That is under the NFR-07 ceiling. Two warnings belong in the brief to the CFO. First, the GPU line triples when Canada and Germany need in-region inference, because NFR-02 forbids sharing the US node. Second, the cloud bill is the smaller part of the cost. Not in the table: about 1.5 engineers to run three stacks and an on-call rota, each hospital's EHR interface fees, terminology licences, the de-identification expert determination, penetration testing, any C5 audit the German pilot requires, and the clinical evaluation of the summary. See [trade-offs and TCO](../01-foundations/03-tradeoffs-tco.md).

## 6. Security review pack (excerpt)

Following the [security review](./02-security-review.md) method:

| Hop | Threat | Control |
| --- | --- | --- |
| Hospital to MLLP adapter | Spoofed sender | Per-hospital VPN and mutual TLS; sending facility checked against the tunnel |
| Portal to FHIR store | Token for one patient reads another | Patient context enforced per request; negative tests in the build |
| Summary service | Prompt injection through text in the record | Retrieved text treated as data; no tools; output limited to cited statements ([AI security](../06-ai-ml/11-ai-security-threat-modeling.md)) |
| Summary service | PHI leaves the region | No outbound network route from the inference nodes |
| Logs | PHI reaches a tool in another region | Regional log sinks; redaction at source ([observability](./07-observability-for-clinical-platforms.md)) |
| RWE share | Re-identification | Tokenization, expert determination, contractual ban on linkage |
| RWE share | Export without consent | Consent filter before the share; negative tests for non-consented and withdrawn patients |

Downtime: if the summary service fails, the portal shows the chart without it. If a regional FHIR store is unavailable, clinicians fall back to the hospital EHR, which remains the system of record.

## 7. Stakeholder brief

- **Clinician:** "The summary appears when you open the chart, shows when it was built, and links every line to the record. It does not tell you what to do."
- **CISO:** "Each country's data, logs and AI processing stay in that country's region. The model runs inside our network with no outbound route. Every access is logged and reviewed."
- **CFO:** "About $5,000 a month in cloud cost at pilot scale, against a $15,000 ceiling. AI compute roughly triples when the summary is switched on in Canada and Germany, and people cost more than cloud."

## Self-scoring against the rubric

| Dimension | Self-assessment |
| --- | --- |
| Correctness | Data flows end to end; the summary's freshness is a stated requirement with a design behind it |
| Compliance | Three jurisdictions mapped; residency covers logs and inference; device question answered with its weak point named |
| Trade-offs | Six ADRs, each stating what was given up; cloud choice has alternatives |
| Cost | Every line has a driver; the growth risk and the non-cloud costs are named. Weakness: assumptions, not quotes |
| Communication | Three framings, each answering that stakeholder's own question |

**The dominant quality attribute is compliance (residency), traded against operational simplicity**: three regional stacks and a self-hosted model instead of one store and a managed API. Name yours as plainly.

## Lab

Use this exemplar as review practice:

1. Score your own draft with the rubric table, one sentence of evidence per row.
2. Find the weakest decision in this exemplar and write the reviewer's question you would ask. (Candidates: GPU capacity per region, a twelve-person team running three stacks, the device position.)
3. Change one requirement, for example "the summary may suggest next steps" or "run cost under $4,000", and list which ADRs and table rows must change.

## Design guidance

1. **Answer every question in the brief**, including the uncomfortable ones: which cloud, and is it a device.
2. **Give each AI feature a freshness requirement** and design the data path to meet it.
3. **Extend residency to logs, backups and inference**, not only the primary store.
4. **Cite regulation only for what it says**; label the rest as policy.
5. **Price drivers, not line items**, and state what the cloud bill leaves out.
6. **Name your weakest point before the reviewer does.**

## Check yourself

1. Why does the summary service read the FHIR store instead of the lakehouse, and which NFR forces that?
2. Which of the four CDS criteria is hardest to hold for a generated summary, and which would break the position: a list of next-step options to consider, or an urgent deterioration alert?
3. Why did the exemplar drop the HTI-1 "source attributes" control, and why does it keep a model card?
4. Which cost line grows fastest when the Canadian and German populations go live, and why?
5. Where does the six-year log retention in NFR-04 come from?

## Further reading

- [Capstone project](./03-capstone.md) — the brief and rubric this exemplar answers
- [Reference architectures overview](../09-reference-architectures/00-overview.md) — the same seven-section shape
- [Cloud Healthcare API regions](https://docs.cloud.google.com/healthcare-api/docs/regions) — re-check before copying ADR-02
- [HTI-5 final rule](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity) · 45 CFR [164.312](https://www.ecfr.gov/current/title-45/section-164.312) and [164.316](https://www.ecfr.gov/current/title-45/section-164.316)
- FDA, [Clinical Decision Support Software guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software) (January 2026)
- [§ 393 SGB V, cloud processing in the German health system](https://www.gesetze-im-internet.de/sgb_5/__393.html) (in German)
