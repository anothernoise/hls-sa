# GxP & 21 CFR Part 11

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain what GxP means, what a predicate rule is, and why they change how you build systems in pharma and biotech.
- State the core requirements of 21 CFR Part 11 by section, and design an audit-trail record that meets them.
- Apply a risk-based validation approach and list the validation deliverables a QA reviewer expects.
- Place FDA's Computer Software Assurance guidance, EU Annex 11 and ICH E6(R3) correctly: what each covers and its current status.

## What GxP is

**GxP** is shorthand for the "Good Practice" quality regulations that FDA, EMA and other agencies enforce in life sciences: GMP (manufacturing), GLP (laboratory studies), GCP (clinical trials), GDP (distribution), and others. Software that supports drug manufacturing, a regulated lab study or a clinical trial is **GxP-regulated**.

This is the dividing line from the [HLS industry map](../00-orientation/01-hls-industry-map.md). In the provider and payer world, [HIPAA](./00-hipaa.md) dominates and the question is "is PHI protected?" In pharma and biotech, GxP dominates and the question is "**is this data trustworthy and traceable?**", because the data supports a decision on whether a product reaches patients.

### Predicate rules come first

Part 11 does not say *which* records you must keep. The **predicate rules** do: the underlying regulations for each activity. Part 11 then says how those records must be controlled when they are electronic.

| Activity | US predicate rule | What it requires records of |
| --- | --- | --- |
| Drug manufacturing | 21 CFR Parts 210 and 211 | Batch production, laboratory and distribution records |
| Nonclinical lab studies | 21 CFR Part 58 | Raw data, protocols, final reports |
| Clinical trials | 21 CFR Parts 312 and 812, with ICH E6 as GCP guidance | Case histories, drug accountability, trial master file |
| Medical device quality systems | 21 CFR Part 820, the Quality Management System Regulation, effective 2 February 2026, which incorporates ISO 13485:2016 | Design, production and quality records |

Scoping a GxP system starts with one question: which records in this system does a predicate rule require? Only those, and the functions that create or change them, carry the full Part 11 burden. FDA's 2003 *Scope and Application* guidance confirms this narrow reading and recommends basing validation and audit-trail decisions on a justified, documented risk assessment.

The same guidance says FDA **does not intend to enforce** the Part 11 requirements for validation, audit trails, record retention and record copying, while it re-examines the rule. Predicate rule requirements are still enforced and Part 11 remains in effect. A quality unit may cite this. This book still recommends meeting all four: predicate rules and data-integrity expectations require much of the same evidence, EU Annex 11 and ICH E6(R3) expect it for their scopes, and enforcement discretion is a policy that FDA can change. If a team relies on it for a function, record that decision and its risk assessment.

## 21 CFR Part 11: electronic records and signatures

Part 11 sets the criteria under which FDA treats electronic records and electronic signatures as equivalent to paper records and handwritten signatures (§11.1).

```mermaid
flowchart TB
  P11["21 CFR Part 11"] --> V["Validation<br/>11.10(a)"]
  P11 --> AT["Audit trail<br/>11.10(e)"]
  P11 --> AC["Access and authority checks<br/>11.10(d) and (g)"]
  P11 --> CP["Copies and retention<br/>11.10(b) and (c)"]
  P11 --> ES["Electronic signatures<br/>11.50, 11.70, 11.100 to 11.300"]
```

| Requirement | Section | Design consequence |
| --- | --- | --- |
| Validation | §11.10(a) | Documented evidence of accuracy, reliability and consistent intended performance, including the ability to detect invalid or altered records |
| Copies for inspection | §11.10(b) | Export complete records in human-readable and electronic form |
| Retention and retrieval | §11.10(c) | Records stay retrievable for the whole retention period, across migrations |
| Access limits and authority checks | §11.10(d), (g) | Unique accounts, role-based permission to sign, alter or operate |
| Audit trail | §11.10(e) | Secure, computer-generated, time-stamped record of every create, modify and delete. Changes must not obscure earlier values. Kept at least as long as the record |
| Sequencing checks | §11.10(f) | Workflow enforcement where step order matters |
| Device checks | §11.10(h) | Where appropriate, check that the source of an input or instruction is valid, for example that a reading comes from the expected, registered instrument |
| Training and qualification | §11.10(i) | People who develop, maintain or use the system have the education, training and experience for their tasks. Keep the records |
| Signature accountability policy | §11.10(j) | A written policy that holds individuals accountable for actions under their signatures, and evidence that it is followed |
| System documentation controls | §11.10(k) | Control who receives and uses operating and maintenance documentation, and keep a change-control audit trail of its revisions |
| Signature manifestation | §11.50 | Each signed record shows the signer's printed name, date and time, and the meaning of the signature (review, approval, responsibility, authorship) |
| Signature and record linking | §11.70 | A signature cannot be cut, copied or moved to another record |
| Signature uniqueness and identity | §11.100(a), (b) | One signature per person, identity verified before it is issued, never reassigned |
| Certification to FDA | §11.100(c) | Before or at the time of use, the organisation certifies to FDA that its electronic signatures are the legally binding equivalent of handwritten ones. A filing, not a software feature |
| Signature components | §11.200 | Non-biometric signatures use at least two components, such as user ID and password. The first signing in a session uses both; later ones in the same continuous session need at least one |
| Credential controls | §11.300 | Unique ID and password pairs, periodic revision, lockout and alerting on misuse |

Part 11 separates **closed systems**, where access is controlled by the people responsible for the records, from **open systems**, which need extra measures such as encryption and digital signatures (§11.30). A SaaS product reached over the internet is usually argued to be closed through contract and access control, but document the reasoning.

## Data integrity: ALCOA+

Regulators summarise data-integrity expectations as **ALCOA+**: data must be **A**ttributable, **L**egible, **C**ontemporaneous, **O**riginal and **A**ccurate, plus Complete, Consistent, Enduring and Available. Each is an architectural requirement. "Contemporaneous", for example, means the timestamp is generated by the server at the moment of the event, not typed in later. "Original" means you keep the first capture or a verified true copy, including its metadata.

## Worked example: one audit-trail event

A weighing step in an electronic batch record is corrected by an operator and then reviewed. The correction is stored as one event:

```json
{
  "event_id": "8f2c1e9a-41d7-4c0b-9a55-0d6f3b7e2c11",
  "record_type": "batch_record_step",
  "record_id": "BR-2026-0412/step-17",
  "record_version": 2,
  "action": "modify",
  "field": "actual_weight_kg",
  "old_value": "12.40",
  "new_value": "12.04",
  "reason": "Transcription error, corrected against balance printout",
  "user_id": "jdoe",
  "user_full_name": "Jane Doe",
  "timestamp_utc": "2026-12-21T14:03:27Z",
  "timestamp_source": "application-server",
  "content_hash": "sha256:9d31…",
  "prev_event_hash": "sha256:4be1…",
  "event_hash": "sha256:a07c…"
}
```

The review happens 17 minutes later. It is a new event, not an edit to the first one, and it names the exact version and content that were signed:

```json
{
  "event_id": "c5a07b12-9e3f-4a68-8d21-5b7e0f94a6c3",
  "record_type": "batch_record_step",
  "record_id": "BR-2026-0412/step-17",
  "record_version": 2,
  "action": "sign",
  "meaning": "review",
  "user_id": "rpatel",
  "signer_full_name": "Ravi Patel",
  "signed_at_utc": "2026-12-21T14:20:02Z",
  "components_verified": ["user_id", "password"],
  "content_hash": "sha256:9d31…",
  "prev_event_hash": "sha256:a07c…",
  "event_hash": "sha256:e58b…"
}
```

The application treats the signature as valid only while the record's current version and content hash match the signed ones. After any later change it shows the signature as superseded and asks for a new review. The old signature event stays in the trail.

| Field | What it satisfies |
| --- | --- |
| `old_value` and `new_value` | §11.10(e): the change does not obscure what was recorded before |
| `user_id`, `user_full_name` | Attributable; unique identity under §11.10(d) |
| `timestamp_utc` from the server | §11.10(e) "computer-generated, time-stamped"; Contemporaneous |
| `reason` | Not required by Part 11's text. ICH E6(R3) expects an audit trail to show who, when and, where applicable, why, and EU GMP Annex 11 (clause 9) expects the reason for a change or deletion of GMP-relevant data to be documented, so capture it everywhere |
| `meaning`, `signer_full_name`, `signed_at_utc` | §11.50 manifestation; show all three wherever the signed record is displayed or printed |
| `record_version` and `content_hash` in the signature event | §11.70 linking: the signature belongs to this content and cannot be moved to another record or a later version |
| `prev_event_hash`, `event_hash` | Tamper evidence. Not named in the rule, but it is how you show the trail was not edited |

Store these events append-only (no update or delete permission for any application role), on storage with write-once retention such as object lock, and include the audit trail in every record export.

## Computer system validation, risk-based

Validating every function with the same scripted rigour is slow and does not reduce risk. Current practice scales effort to risk.

- **GAMP 5, Second Edition (ISPE, 2022)** is the working standard for pharma. It scales effort by software category (infrastructure, non-configured product, configured product, custom application) and by the risk a function poses to patient safety, product quality and data integrity. It explicitly supports agile delivery, cloud services and automated testing.
- **FDA Computer Software Assurance (CSA).** The final guidance *Computer Software Assurance for Production and Quality Management System Software* was reissued on 3 February 2026 and supersedes the 24 September 2025 version. It comes from FDA's device and biologics centres (CDRH and CBER) and covers software used in **medical device production and the quality management system**. It is not, formally, the validation guidance for drug manufacturing or clinical systems. Its ideas (critical thinking, effort proportional to risk, unscripted testing for low-risk functions, taking credit for supplier testing) match GAMP 5, so they carry over in practice. In a drug GxP validation plan, cite GAMP 5 and your own documented risk assessment as the basis.

```mermaid
flowchart TB
  Risk["Assess each function:<br/>can failure affect patient safety,<br/>product quality or record integrity?"]
  Risk -->|"High"| Scripted["Scripted, documented testing<br/>with pre-approved acceptance criteria"]
  Risk -->|"Low"| Light["Unscripted or exploratory testing,<br/>supplier evidence, automated regression"]
```

### What a QA reviewer expects to see

| Deliverable | Purpose |
| --- | --- |
| Validation plan | Scope, approach, roles, acceptance criteria |
| User requirements specification (URS) | What the business and the regulations need, each requirement uniquely numbered |
| Risk assessment | Which requirements are GxP-critical and how failure is controlled |
| Functional and configuration specifications | How the system meets the URS |
| Supplier assessment | Evidence that the vendor or cloud provider has a quality system you can rely on |
| Test evidence (often labelled IQ, OQ, PQ) | Installation, function and fitness for the intended process |
| Traceability matrix | Every requirement linked to its risk rating, design element and test result |
| Validation summary report | Results, deviations and the release decision, signed by quality |
| Operating procedures | Change control, access management, backup and restore, incident handling, periodic review |

In a cloud delivery model, most of this can be generated: infrastructure as code is the installation record, pipeline runs are test evidence, and pull-request approvals are change control, provided the pipeline itself is under control and quality has approved the approach in advance.

## Europe and clinical trials

- **EU GMP Annex 11** is the EU counterpart for computerised systems in manufacturing. The version in force is the 2011 revision. A substantially longer draft revision, together with a revised Chapter 4 on documentation and a new Annex 22 on artificial intelligence, went to consultation in July 2025. As of December 2026 the EudraLex page still lists the 2011 text, so design to the 2011 version and track the draft.
- **ICH E6(R3)** is the current Good Clinical Practice guideline. Its principles and Annex 1 took effect in the EU on 23 July 2025, and FDA published it as final guidance in September 2025. Annex 2, with additional considerations for non-traditional interventional trials (decentralised, pragmatic, or using real-world data), was adopted by ICH in June 2026 and takes legal effect in the EU on 15 January 2027. R3 adds a data governance section covering the data life cycle, computerised systems, and audit trails and other metadata, and it promotes quality by design and risk-based oversight. A trial system (EDC, eCOA, eTMF, IRT) is therefore designed against Part 11 *and* E6(R3). See [clinical trial technology](../02-interoperability/12-clinical-trial-tech.md).
- **FDA's Part 11 questions and answers for clinical investigations** (*Electronic Systems, Electronic Records, and Electronic Signatures in Clinical Investigations*, final, October 2024) give FDA's current reading for trials. They cover audit trails and record protection, risk-based validation, IT service providers, digital health technologies and electronic signatures, and supersede the 2007 guidance on computerised systems in clinical investigations. Use them alongside the 2003 guidance when you design an EDC, eCOA or cloud-hosted trial system.

- **EMA's *Guideline on computerised systems and electronic data in clinical trials*** (2023) is the main EU expectation document for trial systems such as EDC, eCOA and hosted services. Design EU trial systems against it together with E6(R3).

## Designing GxP systems on the cloud

- **Tamper-evident audit trail**: append-only logs, immutable storage, server-side timestamps, as in the worked example.
- **Reproducible infrastructure**: IaC gives a documented, repeatable environment, which is validation evidence.
- **Supplier qualification**: AWS, Google Cloud and Azure publish GxP guidance and shared-responsibility material. Use it for the supplier assessment and to draw the line between what the provider qualifies and what you validate.
- **Change control in the pipeline**: approvals, traceability to requirements, and automated tests on every change.
- **Design once for both regions**: Part 11 and Annex 11 overlap heavily. Build to the stricter expectation on each point.

Failure modes to design out: shared or generic accounts; audit trails that exist but are never reviewed (Annex 11 expects regular review); administrators who can change data and also switch off logging; clocks that users can alter; a SaaS vendor pushing unannounced updates into a validated state; and records that cannot be read after a system is retired.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise: for a laboratory information system that stores test results used for batch release, (1) name the predicate rule and list which records it requires; (2) write five user requirements, rate each high or low risk, and state the testing approach for each; (3) extend the audit-event JSON above for a *deletion*, and say what the user interface must show an inspector.

## Design guidance

- Start from the predicate rule and the records it requires; scope Part 11 controls to those.
- Make the audit trail a platform service that every GxP application writes to, not a feature each team builds.
- Agree the validation approach with the customer's quality unit before the first sprint. Their procedures, not yours, decide what evidence is acceptable.
- Keep the validated state: no change reaches production outside change control, including vendor-initiated changes.
- **Trade-off:** risk-based assurance cuts documentation and speeds releases, but it moves the burden to the quality of the risk assessment. A weak assessment is harder to defend than excess testing.

## Check yourself

1. What is a predicate rule, and why does it come before Part 11 when you scope a system?
2. Which Part 11 section requires the audit trail, and what must happen to the old value when a record changes?
3. What three things must a signed electronic record display?
4. Who issued the Computer Software Assurance guidance, what software does it cover, and when was the current version issued?
5. What does the "C" (Contemporaneous) in ALCOA+ imply about timestamps?
6. Would you apply the same testing rigour to a report layout and to a dose calculation? State the principle.
7. Which version of EU Annex 11 is in force as of December 2026?

## Further reading

- [21 CFR Part 11 (eCFR)](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11) · [21 CFR Part 211 (eCFR)](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-C/part-211)
- [FDA: Part 11, Electronic Records; Electronic Signatures — Scope and Application (2003)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/part-11-electronic-records-electronic-signatures-scope-and-application)
- [FDA: Electronic Systems, Electronic Records, and Electronic Signatures in Clinical Investigations — Q&A (October 2024)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/electronic-systems-electronic-records-and-electronic-signatures-clinical-investigations-questions)
- [FDA: Computer Software Assurance for Production and Quality Management System Software (February 2026)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/computer-software-assurance-production-and-quality-management-system-software)
- [FDA: Data Integrity and Compliance With Drug CGMP — Questions and Answers](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/data-integrity-and-compliance-drug-cgmp-questions-and-answers)
- [FDA: Quality Management System Regulation](https://www.fda.gov/medical-devices/postmarket-requirements-devices/quality-management-system-regulation-qmsr)
- [FDA: E6(R3) Good Clinical Practice](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/e6r3-good-clinical-practice-gcp) · [EMA: ICH E6 Good clinical practice](https://www.ema.europa.eu/en/ich-e6-good-clinical-practice-scientific-guideline)
- [EMA: Guideline on computerised systems and electronic data in clinical trials (PDF)](https://www.ema.europa.eu/en/documents/regulatory-procedural-guideline/guideline-computerised-systems-and-electronic-data-clinical-trials_en.pdf)
- [EudraLex Volume 4 — EU GMP guidelines, including Annex 11](https://health.ec.europa.eu/medicinal-products/eudralex/eudralex-volume-4_en)
- [ISPE GAMP 5 Guide, Second Edition](https://ispe.org/publications/guidance-documents/gamp-5-guide-2nd-edition)
