# Real-world data & evidence

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish RWD from RWE and name the main real-world data sources and their blind spots.
- Explain patient tokenization, measure linkage quality, and say why tokenized data is not automatically de-identified.
- Name the FDA, ICH and EMA documents that govern regulatory use of RWE, with their status as of December 2026.
- Specify a study as a target-trial emulation and list the platform features that make it defensible.

## RWD vs RWE

- **Real-world data (RWD)** is health data collected outside controlled trials: EHRs, claims,
  pharmacy dispensing, labs, registries, devices and patient-reported data.
- **Real-world evidence (RWE)** is clinical evidence about a product's use, benefits or risks,
  derived from analysing RWD.

RWD is the raw material; RWE is the conclusion. In the United States the 21st Century Cures Act
added section 505F to the Federal Food, Drug, and Cosmetic Act, which led to the FDA's 2018
framework for using RWE to support new indications for approved drugs and post-approval study
requirements. The usual analytic model for RWD is [OMOP](./01-omop-on-cloud.md).

```mermaid
flowchart LR
  EHR["EHR"] --> RWD["RWD<br/>(linked, OMOP-modeled)"]
  Claims["Claims"] --> RWD
  Pharm["Pharmacy"] --> RWD
  Reg["Registries"] --> RWD
  RWD --> Analysis["Pre-specified study<br/>(cohort, comparative)"]
  Analysis --> RWE["RWE<br/>(regulatory, payer, safety)"]
```

Each source sees part of the patient. The FDA's guidance on EHR and claims data spells out the
gaps an architect must plan for:

| Source | Sees well | Misses |
| --- | --- | --- |
| EHR | Clinical detail, labs, vitals, notes | Care given outside that health system (continuity of care) |
| Claims | All billed care while a person is enrolled | Clinical detail; periods after disenrollment (continuity of coverage); self-paid care |
| Registry | Curated disease-specific variables | Patients and events outside the registry's scope |

## The hard problem: linkage across fragmented sources

The value of RWD comes from linking these partial views into one longitudinal record. Names and
record numbers cannot be passed between organizations freely under
[HIPAA](../03-compliance/00-hipaa.md) or [GDPR](../03-compliance/03-gdpr-residency.md).
**Tokenization**, one form of privacy-preserving record linkage, is the common answer.

## Patient tokenization

Tokenization replaces direct identifiers (name, date of birth, sex, address elements) with a
consistent, irreversible **token**. The same person yields the same token at every source, so
records can be joined on the token and no party has to hand over identifiers.

```mermaid
flowchart LR
  subgraph SiteA["Trial site (holds PII)"]
    A["Name, DOB, sex"] -->|"tokenize"| TA["Token X"]
  end
  subgraph SiteB["Claims holder (holds PII)"]
    B["Name, DOB, sex"] -->|"tokenize"| TB["Token X"]
  end
  TA --> Link["Match on token"]
  TB --> Link
  Link --> Journey["Linked patient journey<br/>(no direct identifiers)"]
```

- Token software from vendors such as Datavant or HealthVerity runs **inside each data holder's
  environment**. Tokens and a de-identified payload leave; identifiers do not.
- Several **token types**, each built from a different combination of identifiers, give a fallback
  when one identifier is missing or mistyped.
- Vendors differ in the cryptography. Ask which identifiers feed each token, how keys are managed,
  whether tokens are specific to each data holder, and who can convert between them.

**Tokenized does not mean de-identified.** HIPAA Safe Harbor allows a re-identification code only
if it is not derived from information about the individual (45 CFR 164.514(c)). A token is derived
from identifiers, so tokenized datasets normally rely on **Expert Determination**, and linking raises
re-identification risk because the joined record is richer than either part. See
[De-identification and consent](../03-compliance/04-deidentification-consent.md). Consent or
another legal basis must also cover the linkage.

**Under GDPR, tokenization is pseudonymisation, not anonymisation.** The records generally remain
personal data for whoever can re-attribute them, and for another recipient it depends on the means
that recipient has to re-identify (see [GDPR](../03-compliance/03-gdpr-residency.md)). Plan an
Article 6 lawful basis and an Article 9(2) condition for both the linkage and the research use.

### Linkage quality is a study variable

Deterministic linkage requires an exact match on the chosen identifiers; probabilistic linkage
accepts partial agreement. The FDA guidance asks the protocol to describe the linkage method and
the accuracy and completeness of linkage over time, and to test how sensitive findings are to the
degree of match when a probabilistic method is used.

**Worked example (illustrative numbers).** A sponsor tokenizes 10,000 trial participants and finds
8,200 of them in a claims dataset. A validation sample with known truth gives precision of 98
percent and recall of 85 percent.

- False links: 8,200 × 0.02 = 164 participants are joined to another person's claims.
- True links: 8,200 × 0.98 = 8,036.
- Participants truly present in the claims data: 8,036 ÷ 0.85 ≈ 9,454, so about 1,418 were missed.

The 164 false links add other people's outcomes to trial participants. The 1,418 misses matter if
they differ from those found, for example if people who changed insurer are also sicker. Report
both numbers, and repeat the analysis on high-confidence links only.

### Tools, best practices & scaling

- Token generation is a per-record transformation and parallelizes well as a batch job on the
  [lakehouse](./00-lakehouse-vs-warehouse.md).
- Matching is a token-keyed join. Run it in the warehouse or lakehouse engine or in the vendor's
  linkage service, not in bespoke code.
- Make linkage **incremental**. When a new source arrives, join it to the existing token index
  and do not re-tokenize the cohort.
- Keep the token-to-person crosswalk in a restricted zone under the
  [governance controls](./03-governance-contracts.md) that apply to identified data.

## How regulators judge RWE

"More data" is not the test. The FDA's EHR and claims guidance defines two properties:
**reliability** (accuracy, completeness and traceability) and **relevance** (the key exposures,
outcomes and covariates are available, for enough representative patients).

### The documents to know (status as of December 2026)

| Document | Status | What it covers |
| --- | --- | --- |
| FDA, *Real-World Data: Assessing Electronic Health Records and Medical Claims Data* | Final, July 2024 | Source selection, linkage, validation of study variables, missing data |
| FDA, *Real-World Data: Assessing Registries* | Final, December 2023 | Using or building a registry for regulatory decisions |
| FDA, *Data Standards for Drug and Biological Product Submissions Containing Real-World Data* | Final, December 2023 | Conforming RWD to supported study data standards such as CDISC SDTM, and documenting how |
| FDA, *Considerations for the Use of Real-World Data and Real-World Evidence* | Final, August 2023 | Regulatory considerations for non-interventional studies |
| FDA, *Real-World Evidence: Considerations Regarding Non-Interventional Studies* | Draft, March 2024 | Non-interventional studies offered as evidence of effectiveness or safety |
| FDA, *Considerations for the Design and Conduct of Externally Controlled Trials* | Draft, February 2023 | External control arms |
| ICH M14, non-interventional studies using RWD for safety assessment | ICH adopted September 2025; FDA final guidance announced 4 March 2026 | Planning, design, analysis and reporting; the FDA notice withdrew its 2013 pharmacoepidemiology guidance |
| FDA, *Use of Real-World Evidence to Support Regulatory Decision-Making for Medical Devices* | Final, December 2025 | Replaces the 2017 device guidance |
| EMA, reflection paper on RWD in non-interventional studies (EMA/99865/2025) | Published April 2025 | Recommends the target-trial emulation framework for causal questions |
| HMA-EMA data quality framework | Published 2023 | Reliability and relevance, judged case by case with no fixed thresholds |
| EMA, [*Data Quality Framework for EU medicines regulation: application to Real-World Data*](https://www.ema.europa.eu/en/about-us/how-we-work/data-regulation-big-data-other-sources/data-quality-framework-medicines-regulation) (EMA/503781/2024) | Final, published 27 March 2026 | How to assess the quality of real-world data used in medicines regulation; read this one first for RWD |

Guidance is revised often. Re-check the
[FDA RWE page](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence)
and the [EMA RWE page](https://www.ema.europa.eu/en/about-us/how-we-work/data-regulation-big-data-other-sources/real-world-evidence)
before quoting a status.

### Regulator-run networks

- **FDA Sentinel.** The Sentinel Initiative began in 2008 and was integrated into FDA's regulatory
  programs in 2016. Data partners keep their data, standardized to the Sentinel Common Data Model,
  and run distributed queries.
- **DARWIN EU.** Established in 2022 by the EMA and the European medicines regulatory network, with
  a coordination centre at Erasmus University Medical Center. Data partners convert to the OMOP
  CDM and analyses run in a distributed way. The EMA reports 40 data partners in 18 countries,
  about 250 million patients and about 110 studies as of 2026. It also connects regulators to the
  European Health Data Space (see [regional compliance](../03-compliance/05-regional-compliance.md)).
- In the EU, imposed post-authorisation safety studies must be registered in the **HMA-EMA
  Catalogues** of real-world data sources and studies, which replaced the ENCePP catalogue and the
  EU PAS Register.

Both networks use the pattern in [OHDSI end-to-end](./06-ohdsi-study-package.md): a common data
model, analysis code sent to the data, and aggregate results returned.

### Target-trial emulation

The method regulators increasingly expect for causal questions is **target-trial emulation**
(Hernán and Robins, 2016). First write the protocol of the randomized trial you would run if you
could. Then state how each element is emulated with the data. Design flaws become visible before
any estimate exists. The 2025 TARGET statement is a 21-item checklist for reporting such studies.

**Worked example.** Question: in adults with type 2 diabetes, does starting drug class A instead
of class B reduce hospitalization for heart failure?

| Protocol element | Target trial | Emulation in claims data | Failure if done badly |
| --- | --- | --- | --- |
| Eligibility | Adults with type 2 diabetes, no prior use of A or B | 365 days of continuous enrollment before index; no dispensing of A or B in that window | Prevalent users included, which hides early harms |
| Treatment strategies | Start A, or start B | First dispensing of A or of B (new-user, active-comparator design) | Comparing with non-users confounds by indication |
| Assignment | Randomized | Assumed random within levels of measured baseline covariates; propensity-score adjustment | Unmeasured confounding |
| Time zero | Randomization | Date of first dispensing; eligibility assessed and follow-up started on that date | Immortal-time bias when follow-up starts before treatment is defined |
| Outcome | Adjudicated heart-failure hospitalization | Inpatient claim with a validated code algorithm; report its positive predictive value | Outcome misclassification |
| Follow-up | Until outcome, death or 2 years | Same, plus censoring at disenrollment | Informative censoring |
| Analysis | Intention-to-treat and per-protocol | Observational analogues of both | Mixing the two estimands |

The RCT-DUPLICATE initiative shows what careful emulation can achieve. Across 32 trials emulated in
US claims data, the correlation between trial and database results was 0.82. It was 0.93 in the 16
trials whose design could be emulated closely and 0.53 in the 16 where it could not. Agreement was
higher where the design could be emulated closely, so check emulability before you commit to a
study.

Residual bias still has to be measured. Use negative controls and empirical calibration (the OHDSI
chapter) and the quantitative bias analysis that the FDA guidance recommends for misclassification.

### What the platform must provide

| Regulatory property | Platform feature |
| --- | --- |
| Accuracy | Validation of outcome and exposure algorithms against a reference; data-quality checks at each layer |
| Completeness | Enrollment or observation periods modeled explicitly (`observation_period` in OMOP); linkage recall reported |
| Traceability | Immutable raw layer, versioned transformations and vocabularies, lineage from result to source ([lineage](./07-data-lineage-provenance.md)) |
| Relevance | Feasibility counts before the protocol is final: are the variables present, and for how many patients? |
| Pre-specification | Protocol and analysis code registered and version-pinned before outcomes are examined |
| Submission standards | A documented mapping from the analytic model to the study data standards the regulator accepts |

## Lab

The [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) repository is a
scaffold (build-out planned), not a working lab. Use this self-contained exercise.

1. Pick a comparative question you know. Fill in the seven-row target-trial table, and for each row
   name the table and column of your data model that supplies it.
2. Generate two synthetic patient files with [Synthea](https://github.com/synthetichealth/synthea),
   or split one file in two. Corrupt 5 percent of birth dates and 5 percent of surnames in one copy.
3. Build two tokens per person with a keyed hash (HMAC-SHA-256) of normalized fields, one from
   surname, first initial, sex and date of birth, and one from full name and date of birth. Link
   on either token.
4. Because you know the truth, compute precision and recall. Then repeat the arithmetic of the
   worked example with your numbers.
5. Write three sentences for a privacy officer on why this linked file still needs an Expert
   Determination.

## Design guidance

1. **Tokenize at the source** and never centralize identifiers.
2. **Treat linkage quality as a reported study variable**: precision, recall, and a sensitivity analysis.
3. **Govern the linked result as higher-risk data** and obtain an Expert Determination for it.
4. **Write the target-trial protocol before touching outcomes**, and pin data, vocabulary and code versions.
5. **Model observation time explicitly** so that absence of a record is never read as absence of an event.
6. **Build traceability in**: immutable raw data, versioned transformations, lineage.
7. **Track guidance status.** Several documents above are drafts; cite each with its date.

## Check yourself

1. A sponsor wants to follow trial participants in claims data after the trial ends without
   exposing identities. What technique enables this, and where are tokens generated?
2. Why is a tokenized dataset not automatically de-identified under Safe Harbor?
3. In the worked linkage example, how many false links and how many missed participants are there,
   and why does each matter?
4. How does the FDA guidance define reliability and relevance?
5. Which row of the target-trial table prevents immortal-time bias, and how?
6. Which of the listed FDA documents were still drafts in December 2026?
7. What did RCT-DUPLICATE find about when database studies agree with randomized trials?

## Further reading

- [FDA real-world evidence program and guidance list](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence)
- [FDA, RWD: Assessing EHR and Medical Claims Data (July 2024)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/real-world-data-assessing-electronic-health-records-and-medical-claims-data-support-regulatory)
- [Federal Register notice, ICH M14 final guidance (4 March 2026)](https://www.govinfo.gov/content/pkg/FR-2026-03-04/html/2026-04253.htm)
- [EMA real-world evidence](https://www.ema.europa.eu/en/about-us/how-we-work/data-regulation-big-data-other-sources/real-world-evidence) · [DARWIN EU](https://www.ema.europa.eu/en/about-us/how-we-work/data-regulation-big-data-other-sources/real-world-evidence/data-analysis-real-world-interrogation-network-darwin-eu)
- [FDA Sentinel Initiative](https://www.sentinelinitiative.org/about)
- Hernán and Robins, [Using Big Data to Emulate a Target Trial](https://doi.org/10.1093/aje/kwv254), Am J Epidemiol 2016
- Cashin et al., [The TARGET Statement](https://doi.org/10.1001/jama.2025.13350), JAMA 2025
- Wang et al., [Emulation of Randomized Clinical Trials With Nonrandomized Database Analyses](https://doi.org/10.1001/jama.2023.4221), JAMA 2023
- [The Book of OHDSI](https://ohdsi.github.io/TheBookOfOhdsi/)
