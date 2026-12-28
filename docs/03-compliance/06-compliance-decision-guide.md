# Which compliance regime applies? A decision guide

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Determine which compliance regimes apply to a given HLS system in one pass.
- Apply the US entity-status test, so that a consumer health app is not mistaken for a HIPAA system (or the reverse).
- Combine entity, jurisdiction, product and AI answers into a written triage record.
- Use this guide as the entry point to the detailed chapters, not a replacement for them.

## Why this chapter exists

The other chapters in this part each cover one regime: [HIPAA](./00-hipaa.md), [HITRUST](./01-hitrust.md), [GxP](./02-gxp-part11.md), [GDPR](./03-gdpr-residency.md), [de-identification](./04-deidentification-consent.md) and [regional compliance](./05-regional-compliance.md). This chapter is the triage that comes first: given a real system, which of them apply, and in what combination? Run it once at the start of [discovery](../10-sa-craft/00-discovery-requirements.md), then go to the relevant chapters for depth.

Regimes are **additive, not exclusive**. A system can be under HIPAA, GDPR, Part 11 and a device regulation at once. So the guide is a sequence of five independent questions, not a tree with one exit.

## The five questions

```mermaid
flowchart TB
  Q1{"1. Does it hold health data<br/>about identifiable people?"}
  Q1 -->|"Yes"| J["Add the privacy law of every<br/>jurisdiction where those people are"]
  Q1 -->|"No"| Q3
  J --> QUS{"Is any of it about<br/>people in the US?"}
  QUS -->|"Yes"| Q2{"2. US data: is the organisation a<br/>covered entity or business associate?"}
  QUS -->|"No"| Q3
  Q2 -->|"Yes"| H["HIPAA, state law,<br/>42 CFR Part 2 for SUD records"]
  Q2 -->|"No"| F["FTC Health Breach Notification Rule,<br/>FTC Act, state consumer-health laws"]
  H --> Q3
  F --> Q3
  Q3{"3. Does it support regulated drug,<br/>biologic or device work?"}
  Q3 -->|"Yes"| G["GxP: 21 CFR Part 11, EU Annex 11,<br/>ICH E6 R3 for trials"]
  Q3 -->|"No"| Q4
  G --> Q4
  Q4{"4. Is the software itself<br/>a medical device?"}
  Q4 -->|"Yes"| D["Device regulation in each market:<br/>FDA, EU MDR or IVDR, others"]
  Q4 -->|"No"| Q5
  D --> Q5
  Q5{"5. Does it use AI or ML?"}
  Q5 -->|"Yes"| A["AI layer: see the table below"]
  Q5 -->|"No"| C["Then choose assurance:<br/>HITRUST, SOC 2, ISO 27001"]
  A --> C
```

### Question 1: identifiable health data, and whose

Jurisdiction follows the people the data is about, not your cloud region. If the answer is "no identifiable health data", you are not finished: general privacy law still applies to any other personal data, and questions 3 to 5 can apply with no patient data at all (a manufacturing batch-record system is a GxP system). De-identified data is a "no" only if it meets the standard of the law that applies, and those standards differ ([de-identification](./04-deidentification-consent.md)).

| Where the people are | Core privacy law | Health-specific layer | Breach clock to the regulator |
| --- | --- | --- | --- |
| United States | HIPAA if question 2 is yes; otherwise FTC rules and state law | 42 CFR Part 2; state health-privacy laws | HIPAA: 60 days at most, see [HIPAA](./00-hipaa.md). State breach laws can be 30 days or less: check each state |
| Canada | PIPEDA, or a substantially similar provincial law | Provincial health laws such as Ontario's PHIPA | PIPEDA: as soon as feasible when there is a real risk of significant harm |
| EU / EEA | GDPR, Article 9 for health data | Member-state health and research law; EHDS phasing in | 72 hours (Article 33); 24-hour early warning under NIS2 for in-scope health entities |
| United Kingdom | UK GDPR and the Data Protection Act 2018 | NHS DSPT if you touch NHS data | 72 hours |
| Japan | Act on the Protection of Personal Information (APPI) | Medical history is "special care-required" information | PPC: preliminary report generally within 3 to 5 days, final within 30 days (60 if a wrongful act may be the cause) |
| Australia | Privacy Act 1988 and the Australian Privacy Principles | My Health Records Act 2012 | Notifiable Data Breaches scheme: assess within 30 days, then notify |
| Singapore | Personal Data Protection Act (PDPA) | Health Information Act (passed January 2026, expected in force early 2027) | PDPA: 3 calendar days after assessing the breach as notifiable |

Drug and device regulators (FDA, Japan's PMDA, Australia's TGA) are not privacy regulators. They belong to questions 3 and 4.

### Question 2: the US entity-status test

HIPAA applies to an organisation only if it is a **covered entity** (a health plan, a clearinghouse, or a provider that conducts standard electronic transactions) or a **business associate** handling PHI on a covered entity's behalf (45 CFR 160.103). The same data outside that relationship is not PHI.

A health app that consumers install directly, with no covered entity behind it, therefore falls outside HIPAA. It is not unregulated:

- **FTC Health Breach Notification Rule** (16 CFR Part 318). It covers vendors of personal health records and related entities that are not HIPAA-covered. The amended rule's definitions reach health apps and connected devices. A breach, which includes an unauthorised disclosure, must be notified to individuals within 60 calendar days, to the FTC at the same time when 500 or more people are affected, and to media when 500 or more residents of a state are affected.
- **FTC Act section 5** applies to deceptive or unfair data practices generally.
- **State consumer-health laws.** Washington's My Health My Data Act (RCW 19.373) requires consent to collect consumer health data, separate consent to share it and a separate valid authorisation to sell it, and restricts geofencing around facilities that provide in-person health care. It exempts HIPAA PHI, so it bites exactly where HIPAA does not.

One product can sit on both sides: a hospital-branded patient portal is HIPAA; the same vendor's direct-to-consumer wellness tier is not.

### Questions 3 and 4: regulated product work and device software

Question 3 is about what the system *supports*: clinical trials, laboratory studies, manufacturing or pharmacovigilance for a regulated product. See [GxP and 21 CFR Part 11](./02-gxp-part11.md). Question 4 is about what the software *is*: if its intended use is to diagnose, treat or drive clinical management, it may itself be a medical device. See [FDA SaMD](../06-ai-ml/05-fda-samd.md). Both questions have a jurisdiction dimension, because each market where the product is sold or the trial runs applies its own regulator's rules.

### Question 5: the AI layer

| Situation | What it adds (as of December 2026) |
| --- | --- |
| AI placed on the market or used in the EU | EU AI Act. High-risk obligations apply from 2 December 2027 for Annex III systems and from 2 August 2028 for AI in Annex I products such as medical devices. See [EU AI Act](../06-ai-ml/06-eu-ai-act.md) |
| AI that is, or is part of, a medical device | The device regulator's AI expectations, for example FDA's predetermined change control plans |
| A US provider or plan receiving federal funds uses a tool to support clinical decisions | ACA Section 1557 rule, 45 CFR 92.210: no discrimination through patient care decision support tools, with a duty to identify and mitigate the risk |
| Predictive decision support inside ONC-certified health IT | The decision support intervention criterion. The HTI-5 final rule, effective 28 December 2026, removed its "source attribute" (model-card style) and risk-management requirements, so do not plan on certification to deliver model transparency. |

## Worked example: a triage record

A telehealth company offers insurer-billed video visits in the US, a free symptom-tracking app in the US and UK, and an ML model that ranks patients for nurse follow-up. Write the result down and keep it with the architecture decision records:

```yaml
system: telehealth-platform
reviewed: 2026-12-21
q1_identifiable_health_data:
  answer: yes
  jurisdictions: [US, UK]
q2_us_entity_status:
  video_visits: covered entity (provider billing electronically)   # HIPAA
  symptom_app: not HIPAA (direct to consumer)                      # FTC HBNR, WA MHMDA
q3_regulated_product_work: no
q4_software_is_device: review needed (symptom app intended use)
q5_ai:
  nurse_followup_ranking: Section 1557 patient care decision support tool (video-visit patients)
regimes:
  - HIPAA (video visits) and state law
  - FTC Health Breach Notification Rule and Washington MHMDA (symptom app, US)
  - ACA Section 1557, 45 CFR 92.210 (nurse follow-up ranking, video-visit patients)
  - UK GDPR and DPA 2018 (symptom app, UK)
assurance: HITRUST or SOC 2, driven by customer contracts
open_questions:
  - question: Does the symptom app's intended use make it a device?
    owner: regulatory affairs
```

The record makes two things visible that a single line reading "HIPAA compliant" hides: the consumer app needs its own breach process and consent flows, and one question is still open with a named owner.

More triage results:

| System | Regimes that apply |
| --- | --- |
| Hospital FHIR gateway built by a US vendor | HIPAA as a business associate; HITRUST if customers ask |
| Genomics variant store for an Ontario diagnostics lab | Ontario's PHIPA, with PIPEDA for commercial activity beyond the province; treat genomic data as hard to de-identify |
| Trial data-capture system, US sponsor, German sites | Part 11 and ICH E6(R3), plus GDPR for site data. Both, not whichever is stricter |
| AI imaging software sold in the EU | EU MDR, the AI Act as a high-risk Annex I product, and GDPR |
| Patient app with US, UK and Singapore users | Entity-status test for the US; UK GDPR; Singapore PDPA, plus the Health Information Act once in force if a licensed provider is involved |

## Common triage errors

- **"It is health data, so it is HIPAA."** Entity status decides, not the data.
- **"We are under HIPAA, so state law is covered."** State laws that are stricter still apply.
- **"Design to the strictest regime."** That works for security controls. It fails for obligations that conflict or differ in kind, such as consent, residency and breach clocks. Map each one.
- **Treating a certification as a regime.** HITRUST and SOC 2 are evidence for customers. They do not replace a legal obligation.
- **Triage once per company.** Run it per system, and again when you add a country, a data type or an AI feature.
- **Forgetting the side paths.** Support tooling, logs and analytics exports can create a new jurisdiction or a new business associate.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise: copy the YAML record above and fill it in for (a) a pharmacy-benefit claims platform serving US health plans, and (b) a fertility-tracking app sold in the US, Japan and Australia with no clinician involvement. For (b), name the law that governs a data breach in each of the three countries and the regulator you would notify.

## Design guidance

- Record the triage as an artifact with a date, an owner and open questions, and list each regime as its own non-functional requirement in the [requirements summary](../10-sa-craft/00-discovery-requirements.md).
- Build the incident-response runbook around the shortest breach clock you are subject to, and keep a per-jurisdiction notification table beside it.
- Separate HIPAA and non-HIPAA product lines in data stores and identity, so a consumer feature does not silently inherit or lose obligations.
- Escalate ambiguous cases (entity status of a hybrid product, device intended use) to counsel and regulatory affairs. The triage tells you which question to ask them.
- For the questions no regulation answers, where a design is permitted but still wrong, see [Ethics in health informatics and AI](./10-informatics-ethics.md). The [capstone](../10-sa-craft/03-capstone.md) grades this triage on its compliance dimension.

## Check yourself

1. A US pharma company runs a trial with sites in Germany. Which regimes apply, and why is it "both" and not "whichever is stricter"?
2. A direct-to-consumer sleep-tracking app has a data breach affecting 2,000 US users. Why is HIPAA not the answer, and which federal rule sets the notification duties?
3. What is the deadline to notify Singapore's PDPC of a notifiable breach, and from what moment does it run?
4. What did HTI-5 change for predictive decision support in certified health IT?
5. Why can a system with no patient data still be in scope of this guide?
6. Why should you re-run the triage when a product adds an AI feature, even if the data has not changed?

## Further reading

- [45 CFR 160.103 — covered entity and business associate definitions](https://www.ecfr.gov/current/title-45/section-160.103)
- [16 CFR Part 318 — FTC Health Breach Notification Rule](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-318)
- [Washington My Health My Data Act, RCW 19.373](https://app.leg.wa.gov/RCW/default.aspx?cite=19.373)
- [45 CFR 92.210 — nondiscrimination in patient care decision support tools](https://www.ecfr.gov/current/title-45/section-92.210)
- [HTI-5 final rule, Federal Register, 28 Oct 2026](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity)
- [Singapore PDPC — when you are required to notify](https://www.pdpc.gov.sg/Report-Data-Breach/Before-You-Report-A-Data-Breach-3/Info)
- [Japan Personal Information Protection Commission — APPI and related rules](https://www.ppc.go.jp/en/legal/)
- [OAIC — Notifiable Data Breaches scheme](https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/preventing-preparing-for-and-responding-to-data-breaches/data-breach-preparation-and-response/part-4-notifiable-data-breach-ndb-scheme)
- Related chapters: [Regional compliance](./05-regional-compliance.md) · [EU AI Act](../06-ai-ml/06-eu-ai-act.md) · [FDA SaMD](../06-ai-ml/05-fda-samd.md)
