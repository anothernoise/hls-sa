# The HLS industry map

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Name the major segments of health & life science and what each one buys technology for.
- Explain why "healthcare" and "life science" have different architectural centers of gravity.
- Say which regulator and which data standards apply to a given segment, including the cases where HIPAA does *not* apply.
- Trace one patient's data across segments and name the wire format at each hop.
- Identify who your stakeholders are likely to be in each segment.

## The segments

"Health & life science" is not one industry. It is a value chain with different buyers, data, and regulators at each stage.

```mermaid
flowchart LR
  subgraph LifeScience["Life science (discovery to product)"]
    Biotech["Biotech / Pharma<br/>drug discovery, trials"]
    CRO["CROs<br/>outsourced trial execution"]
    Medtech["Medtech / Devices<br/>instruments, SaMD"]
    Dx["Diagnostics / Genomics<br/>labs, sequencing"]
  end
  subgraph Healthcare["Healthcare delivery (care to payment)"]
    Providers["Providers<br/>hospitals, clinics, AMCs"]
    Payers["Payers<br/>insurers"]
    PBM["PBMs<br/>pharmacy benefits"]
    DigitalHealth["Digital health<br/>apps, telehealth"]
    PublicHealth["Public health<br/>CDC, state / provincial"]
  end
  Biotech -->|"outsources trials"| CRO
  CRO -->|"runs trials at sites"| Providers
  Dx -->|"results"| Providers
  Medtech -->|"devices"| Providers
  DigitalHealth -->|"visits, readings"| Providers
  Providers -->|"claims"| Payers
  Payers -->|"drug benefit"| PBM
  Providers -->|"mandated reports"| PublicHealth
```

### Life science

- **Biotech & pharma.** R&D and clinical trials. Data is experimental, longitudinal, and *regulated for integrity* ([GxP and 21 CFR Part 11](../03-compliance/02-gxp-part11.md)). Architectures center on data platforms, HPC and genomics, and trial systems. The cost of a wrong answer is a failed trial or a rejected submission.
- **CROs (Contract Research Organizations).** Sponsors outsource much of trial execution to CROs such as IQVIA, ICON, Parexel, and Fortrea (spun off from Labcorp in July 2023): recruitment, site monitoring, data management, submissions. FDA rules let a sponsor transfer any or all of its obligations to a CRO in writing, and the CRO is then subject to the same regulatory action as the sponsor for those obligations ([21 CFR 312.52](https://www.ecfr.gov/current/title-21/section-312.52)). Architecturally, your trial-data platform must integrate with an external party's EDC and data standards, and the contract decides who owns which system of record. See [clinical trial technology](../02-interoperability/12-clinical-trial-tech.md).
- **Medtech & devices.** Physical instruments and **Software as a Medical Device (SaMD)**. Architectures center on edge and IoT, telemetry, and FDA-regulated software lifecycles ([FDA & SaMD](../06-ai-ml/05-fda-samd.md)).
- **Diagnostics & genomics.** High-throughput labs. Architectures center on [sequencing pipelines](../07-genomics/00-sequencing-pipelines.md), the [LIS/LIMS](../08-integration/05-lis-architecture.md), and turning terabytes of reads into a clinical report.

### Healthcare delivery

- **Providers** (hospitals, health systems, clinics) run on **EHRs**. Architectures center on **interoperability** (HL7v2, FHIR), integration engines, and analytics on clinical data. HIPAA is the dominant regulation. **Academic Medical Centers (AMCs)** are providers *and* research institutions, so HIPAA and research rules (IRB oversight, GxP for regulated studies) apply inside one organization. [Health system operations](./04-health-system-operations.md) goes a level deeper.
- **Payers** (insurers): claims, eligibility, actuarial models. Architectures center on large-scale data warehousing and, increasingly, FHIR APIs. The CMS interoperability and prior-authorization rule (CMS-0057-F) has an API compliance date of 1 January 2027; see [payer & value-based care](../02-interoperability/11-payer-value-based-care.md).
- **PBMs (Pharmacy Benefit Managers)** administer the *drug* benefit: real-time claim adjudication, formulary management, rebate negotiation. The wire standard is NCPDP, not X12 ([document & claims standards](../02-interoperability/09-cda-x12-claims.md)). The [`hls-pbm-claims-aws`](https://github.com/anothernoise/hls-pbm-claims-aws) repository is a scaffold with build-out planned, not yet a runnable lab.
- **Digital health**: apps, telehealth, remote monitoring. Cloud-native and fast-moving. Whether HIPAA applies depends on *who the app works for*, as the next section explains.
- **Public health agencies** (CDC, state and provincial health departments): surveillance and mandated reporting, for example cancer registries ([oncology data](../02-interoperability/10-oncology-data.md)), and now also a participant in network exchange such as TEFCA ([USCDI, information blocking & TEFCA](../02-interoperability/16-uscdi-tefca-labs.md)).

Providers, payers, and public health agencies also connect through **Health Information Exchanges (HIEs)**, regional or national networks that move data between organizations that do not share a vendor. See [EHR integration](../08-integration/00-ehr-integration.md) for point-to-point patterns and [HIE architecture](../08-integration/06-hie-architecture.md) for the hub design.

## Why the center of gravity differs

| Segment | Dominant data | Dominant US regulator | Standards on the wire | Architect's first question |
| --- | --- | --- | --- | --- |
| Pharma R&D, CROs | Experimental, trial, genomic | FDA (GxP, Part 11) | CDISC (CDASH, SDTM, ADaM) | Is the data *trustworthy and traceable*? |
| Medtech | Telemetry, device software | FDA (510(k), De Novo, PMA) | DICOM, IEEE 11073, vendor protocols | Is the software *safe and validated*? |
| Diagnostics | Orders, results, reads, variants | CLIA for the lab; FDA for test kits | HL7v2 ORM/ORU, LOINC, FASTQ/BAM/VCF | Is every result tied to the right specimen? |
| Providers | Clinical (EHR) | HHS OCR (HIPAA); ONC (certification) | HL7v2, FHIR US Core, C-CDA, DICOM | Can systems *interoperate* safely? |
| Payers, PBMs | Claims, financial | CMS and state regulators | X12 837/835/278, NCPDP, FHIR | Can we *scale*, adjudicate, and *report*? |
| Digital health | Consumer-generated, app | HHS OCR or the FTC, depending on role | FHIR, SMART on FHIR | Whose agent am I, legally? |
| Public health | Case and registry reports | Federal and state law | HL7v2, CDA, FHIR | Is reporting complete and timely? |

A pattern that is excellent for a provider (a FHIR interoperability gateway) is irrelevant to a pharma HPC pipeline. **Know which segment you are in before you reach for a pattern.** Canadian organization and regulators differ; see [Canadian HLS architecture](../02-interoperability/17-canadian-hls-architecture.md).

## HIPAA does not follow the data

The most common segment error is assuming that "health data" means "HIPAA". HIPAA applies to *covered entities* (health plans, clearinghouses, and providers that conduct HIPAA standard transactions electronically, which covers most that bill) and to *business associates* working for them ([HIPAA](../03-compliance/00-hipaa.md)). The same blood-pressure reading is regulated differently depending on who holds it:

| Holder | Regime | Why |
| --- | --- | --- |
| Hospital EHR | HIPAA | Covered entity |
| Remote-monitoring vendor contracted by the hospital | HIPAA, through a BAA | Business associate |
| Consumer app the patient installed on their own | FTC Health Breach Notification Rule, plus state law | Not a covered entity or business associate. The rule covers vendors of personal health records and related entities, expressly including apps and connected devices that track health conditions, and it excludes HIPAA-covered entities and their business associates ([16 CFR Part 318](https://www.ecfr.gov/current/title-16/part-318)) |
| Trial sponsor receiving the reading as study data | FDA good clinical practice rules, the consent form, and the site's HIPAA authorization | A sponsor is usually not a covered entity |

A digital-health company can sit in two rows at once: a business associate for its hospital contracts and an FTC-regulated vendor for its direct-to-consumer product. The architecture then needs two data boundaries, not one.

## Worked example: one patient, seven footprints

A 61-year-old is diagnosed with lung cancer, treated at a health system, and enrolled in a trial. The table follows the data. Each row is a different organization, system of record, and wire format.

| Step | Segment | System of record | Wire format | Book chapter |
| --- | --- | --- | --- | --- |
| Admission and orders | Provider | EHR | HL7v2 ADT and ORM | [HL7v2](../02-interoperability/00-hl7v2.md) |
| CT scan | Provider, medtech | PACS / VNA | DICOM | [DICOM & imaging](../02-interoperability/02-dicom-imaging.md) |
| Tumor sequencing | Diagnostics | LIS, variant store | HL7v2 ORU, VCF, FHIR Genomics | [Variant stores](../07-genomics/02-variant-stores.md) |
| Prior authorization and claim | Payer | Claims platform | X12 278, 837, 835 | [Claims standards](../02-interoperability/09-cda-x12-claims.md) |
| Oral oncology drug | PBM | Adjudication engine | NCPDP | same |
| Trial enrollment | Pharma, CRO | EDC | CDASH forms to SDTM | [Clinical trial technology](../02-interoperability/12-clinical-trial-tech.md) |
| Cancer registry report | Public health | State registry | NAACCR XML (plus HL7v2 and CDA feeds into the registry) | [Oncology data](../02-interoperability/10-oncology-data.md) |

Three things to notice:

1. **No single identifier spans the rows.** Medical record number, member ID, specimen accession, and trial subject ID are all different; joining them is an [identity](../02-interoperability/13-patient-provider-identity.md) problem.
2. **The same fact is coded several times.** The diagnosis is ICD-10-CM on the claim, SNOMED CT in the problem list, and ICD-O-3 in the registry. See [terminologies](../02-interoperability/03-terminologies.md).
3. **Each hop changes the legal basis.** Treatment, payment, research consent, and mandated reporting are different permissions. A "360-degree patient view" project crosses all of them.

## Stakeholders you will meet

- **Clinical and scientific**: physicians, nurses, bench scientists, bioinformaticians. They own "is this correct and useful?"
- **Compliance, regulatory, privacy**: HIPAA privacy and security officers, GxP quality assurance, the IRB. They can stop a project; engage them on day one.
- **IT and security**: the CISO and the platform teams who will operate what you design.
- **Business**: the CFO who pays and the product owner who scoped it.

## Failure modes

- **Pattern transplant.** Proposing a provider pattern (FHIR facade, HL7v2 engine) to a pharma R&D team whose problem is traceable, validated data pipelines.
- **Assuming HIPAA.** Designing a consumer app as if a BAA covered it, or designing a business-associate service without one.
- **Ignoring the outsourced party.** Drawing the trial platform without the CRO, or the pharmacy flow without the PBM. The integration you did not draw is the one that slips.
- **One-regulator thinking.** An AMC, or a diagnostics company selling to hospitals, answers to several regimes at once (in the US: CLIA, FDA, HIPAA, state law).
- **Treating a name as stable.** Companies and agencies are renamed and restructured. The US health IT office is **ONC**; documents from mid-2024 to early 2026 call it "ASTP/ONC". Check names when you cite.

## Lab

A self-contained exercise; no repository is needed.

1. Pick three organizations you know (or use: a telehealth startup with employer contracts and a consumer app; a regional lab offering sequencing; a mid-size biotech running its first Phase II trial through a CRO).
2. For each, fill in one row of the "center of gravity" table: dominant data, regulators, wire standards, first question.
3. For each, list which rows of the "HIPAA does not follow the data" table it occupies, and why.
4. Redraw the worked-example table for a different event (a diabetes patient with a connected glucose monitor). Which rows disappear, and which new holder appears?

## Design guidance

1. **Name the segment and the regulator in the first paragraph of any design.** It filters the pattern catalogue before you open it.
2. **Draw the external parties** (CRO, PBM, clearinghouse, HIE, registry) as first-class boxes with their own wire formats.
3. **Decide the legal role per product line**, covered entity, business associate, or neither, and draw a data boundary for each.
4. **Expect several identifiers and several code systems for the same patient and fact.** Budget for identity and terminology mapping.
5. **Engage whoever can stop the project** (privacy, quality, IRB) before the design is fixed.

## Check yourself

1. A startup builds a sequencing-based cancer test sold to hospitals. Which segments does it touch, and which regulators apply?
2. Why is interoperability the provider architect's first concern but rarely the pharma R&D architect's?
3. A patient installs a symptom-tracking app on their own, with no provider involved. Which breach-notification regime applies, and why not HIPAA?
4. A sponsor hands data management to a CRO. Under 21 CFR 312.52, what must exist in writing, and who is accountable for an obligation that the document does not mention?
5. In the worked example, name three identifiers for the same patient and three code systems for the same diagnosis.
6. Who can unilaterally stop your project, and when should you involve them?

## Further reading

- [ONC: interoperability](https://www.healthit.gov/topic/interoperability)
- [FDA: Digital Health Center of Excellence](https://www.fda.gov/medical-devices/digital-health-center-excellence) and [how to classify a medical device](https://www.fda.gov/medical-devices/overview-device-regulation/classify-your-medical-device)
- [21 CFR 312.52 — transfer of obligations to a contract research organization](https://www.ecfr.gov/current/title-21/section-312.52)
- [16 CFR Part 318 — FTC Health Breach Notification Rule](https://www.ecfr.gov/current/title-16/part-318)
- [45 CFR 160.103 — definitions of covered entity and business associate](https://www.ecfr.gov/current/title-45/section-160.103)
- [CDISC standards](https://www.cdisc.org/standards)
- [Labcorp: spin-off of Fortrea completed, July 2023](https://www.labcorp.com/education-events/press-releases/labcorp-completes-spin-fortrea)
