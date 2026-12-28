# De-identification & consent

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish anonymization, de-identification, and pseudonymization — and their legal consequences.
- Apply HIPAA Safe Harbor and Expert Determination correctly, and know when a limited data set is the better fit.
- Write a Safe Harbor transformation and a small-cell check, and name the ways each can fail.
- Reason about re-identification risk and when synthetic data is the right tool.

## Why this is an architecture decision, not a checkbox

Whether data is "identified" determines which regulations bind it. De-identified data under HIPAA can be used for analytics **without a BAA**; anonymized data under GDPR falls **outside GDPR entirely**. Getting this right unlocks data for research and AI; getting it wrong is a breach. The SA decides *where* in the architecture identification is removed and *how strongly* — which downstream systems then inherit a lighter compliance load.

Check your own right to do it first. A business associate may de-identify a customer's PHI, and use the result, only if its business associate agreement permits it, because HHS treats de-identification as a use of PHI. Read the BAA for de-identification and secondary-use rights before you design the pipeline.

```mermaid
flowchart TB
  Raw["Identified data<br/>(full PHI)"] -->|"de-identify"| Deid["De-identified<br/>(HIPAA: not PHI)"]
  Raw -->|"pseudonymize"| Pseudo["Pseudonymized<br/>(key held separately,<br/>personal data for the key holder)"]
  Raw -->|"anonymize"| Anon["Anonymized<br/>(not reasonably re-identifiable,<br/>outside GDPR)"]
  Pseudo -.->|"re-link with key"| Raw
```

## The three terms (and why the distinction matters)

| Term | Meaning | Reversible? | Legal effect |
| --- | --- | --- | --- |
| **De-identification** (HIPAA) | Remove/transform identifiers per HIPAA method | Depends on method | No longer PHI for HIPAA |
| **Pseudonymization** (GDPR) | Replace identifiers with a key held separately | Yes (with the key) | **Personal data** for whoever holds or can obtain the key; a safeguard, not an exemption |
| **Anonymization** (GDPR) | Make re-identification not reasonably likely by any party | No | Falls **outside** GDPR |

The trap: teams say "we anonymized it" when they actually *pseudonymized* it (kept a re-linking key). For that team the data is still fully regulated under GDPR.

The GDPR test is in Recital 26: a person is identifiable if they can be identified by **means reasonably likely to be used**, by the controller or by anyone else, taking account of cost, time and available technology. Two consequences follow. Anonymization is judged against realistic attackers and it can lapse as technology and linkable datasets improve. And identifiability can differ between parties: in *EDPS v SRB* (Case C-413/23 P, 4 September 2025) the EU Court of Justice held that pseudonymised data is not automatically personal data for a recipient who has no reasonable means to re-identify, although it remains personal data for the controller that holds the key. Do not build on that ruling casually. For rich clinical or genomic data, assume a recipient *can* re-identify unless a documented assessment says otherwise ([GDPR and data residency](./03-gdpr-residency.md)).

## HIPAA de-identification: two methods

HIPAA recognizes exactly two ways to de-identify (45 CFR 164.514(b); the full identifier list is in [HIPAA](./00-hipaa.md)):

### Safe Harbor

Remove **all 18 specified identifiers** (names, geographic subdivisions smaller than state, all date elements finer than year, contact details, SSN, MRN, device/biometric identifiers, full-face photos, etc.) and have no actual knowledge that the residual data could re-identify someone. Mechanical and auditable — the common default.

**Caveats that bite:**
- Dates must be generalized to year for everyone. Ages over 89, and any date element that reveals such an age, are aggregated into a single "90 or older" category.
- Geography below state is removed. The first three ZIP digits may stay only where the area they cover has more than 20,000 people; otherwise they become 000.
- A re-identification code may be kept, but it must not be derived from information about the person (so not a plain hash of the MRN or SSN), and the mechanism must not be disclosed (§164.514(c)).
- **Date shifting is not Safe Harbor.** A shifted date is still a date element finer than year. Shifting is an Expert Determination technique.
- **Free-text notes and DICOM pixel data** routinely hide identifiers Safe Harbor misses — names in narrative, burned-in annotations on images. De-identifying unstructured data requires NLP scrubbing and image analysis, not just dropping columns.

### Expert Determination

A qualified expert, meaning a person with appropriate knowledge of and experience with accepted statistical and scientific methods (no particular degree is required), applies and documents methods showing the **re-identification risk is very small**. More flexible (you can retain useful detail like full dates) but requires expertise and documentation. Use it when Safe Harbor strips data you genuinely need for the analysis.

### Limited data set: the third option

When the analysis needs exact dates or five-digit ZIP codes and the recipient can sign a contract, HIPAA offers a **limited data set** (§164.514(e)). It removes 16 direct identifiers (names, street address, contact details, SSN, record and account numbers, device and vehicle identifiers, URLs, IP addresses, biometrics, full-face photos) but may keep **dates, city, state and ZIP code**. The conditions:

- It may be used or disclosed only for **research, public health or health care operations**.
- The recipient signs a **data use agreement** that limits use, requires safeguards, requires reporting of misuse, binds the recipient's agents, and forbids re-identifying or contacting individuals.
- It is **still PHI**. Security Rule safeguards and breach notification continue to apply, which is the price of keeping the dates.

### Choosing a method

| You need | Use | Legal status of the output |
| --- | --- | --- |
| Broad sharing, simple audit, year-level dates are enough | Safe Harbor | Not PHI |
| Exact dates, fine geography or rare-disease detail, shared beyond a contract | Expert Determination | Not PHI, within the conditions the expert sets |
| Exact dates for research or operations, with a recipient under contract | Limited data set with a data use agreement | PHI |
| Longitudinal linkage inside one organisation | Pseudonymization | PHI and personal data |
| Release in the EU outside GDPR | Anonymization tested against Recital 26 | Outside GDPR if the test is met |
| Development, test, demos | Synthetic data | No real individuals, if the generator does not leak |

## Worked example: a Safe Harbor view and a small-cell check

A team publishes encounter data to an analytics workspace that has no BAA. The transformation, in standard SQL:

```sql
CREATE VIEW encounters_safe_harbor AS
SELECT
  m.surrogate_id                                  AS person_id,     -- random, from a protected mapping table
  EXTRACT(YEAR FROM e.admit_date)                 AS admit_year,    -- year only
  CASE WHEN e.age_years > 89 THEN 90
       ELSE e.age_years END                       AS age_capped,    -- 90 means "90 or older"
  CASE WHEN z.population > 20000
       THEN z.zip3 ELSE '000' END                 AS zip3,          -- census population test
  e.sex,
  e.primary_dx_code
FROM encounters e
JOIN person_surrogate m ON m.mrn = e.mrn
LEFT JOIN zip3_population z ON z.zip3 = SUBSTRING(e.zip_code FROM 1 FOR 3);
```

The `LEFT JOIN` matters: an unknown or missing ZIP prefix yields a null population, the `CASE` falls through to `'000'`, and the row is kept.

What is deliberately absent: names, MRN, full dates, discharge date, five-digit ZIP, free-text notes, device identifiers. The mapping table `person_surrogate` stays in the identified zone and is never exposed to the workspace.

Removing the 18 identifiers does not end the job, because the rule also requires no actual knowledge that the remainder could identify someone. A small-cell check gives evidence for that, and it is the first thing an expert will run under Expert Determination:

```sql
SELECT admit_year, age_capped, zip3, sex,
       COUNT(DISTINCT person_id) AS people
FROM encounters_safe_harbor
GROUP BY admit_year, age_capped, zip3, sex
HAVING COUNT(DISTINCT person_id) < 5;   -- threshold is a policy choice; document it
```

Rows returned are combinations shared by very few people. Generalize further (age bands, wider geography) or suppress those rows before release. Adding the diagnosis code to the grouping will surface far more small cells, which is the point: a rare diagnosis is itself a quasi-identifier.

**Where this fails in practice:**

- **Free text and images.** The view drops notes. If notes are needed, they require NLP scrubbing with measured recall, and DICOM needs header de-identification (the standard's confidentiality profiles in PS3.15 Annex E) plus detection of burned-in pixel text.
- **New columns.** Someone adds `discharge_date` to the source and a `SELECT *` downstream exposes it. Use explicit column lists and a schema test.
- **Linkage across releases.** Stable surrogate IDs across many releases let an attacker accumulate attributes. Rotate surrogates per release unless longitudinal analysis is the purpose.
- **Outside knowledge.** A news story about a rare event in a small town re-identifies a "de-identified" record. This is why the actual-knowledge condition exists.

## Tokenization (privacy-preserving linkage)

A distinct technique with a distinct purpose: **tokenization** replaces a patient's direct identifiers with an irreversible, *consistent* **token** so that records about the same person can be **linked across organisations without anyone exposing PII**. The same patient yields the same token at every source, so datasets join on the token rather than on names or MRNs.

- Tokens are generated by privacy-preserving software (e.g. Datavant, HealthVerity) running **inside each data holder's environment** — raw identifiers never leave.
- It is the engine behind [RWD/RWE linkage](../05-data-platforms/02-rwd-rwe.md#patient-tokenization): connecting a clinical trial to downstream EHR, claims, and pharmacy data to follow the patient journey — see that chapter's [tools, best practices & scaling](../05-data-platforms/02-rwd-rwe.md#tools-best-practices--scaling) section for the operational side.
- **Tokenization is not a free pass, and tokenized data is not Safe Harbor data.** A linkage token is derived from patient identifiers, so it is a unique identifying code that the re-identification-code exception does not cover (§164.514(c)(1); identifier 18). To release tokenized data as de-identified you need an Expert Determination that covers the token and the linked result. Otherwise treat it as PHI, for example as a limited data set under a data use agreement. Never label it Safe Harbor. Consent or authorisation terms must also permit the linkage.

Contrast it with pseudonymization: tokenization is purpose-built for *cross-party linkage by design*, whereas pseudonymization is internal key-based reversibility. Neither removes legal obligations by itself: under GDPR tokenized data is pseudonymised personal data, and under HIPAA it stays PHI unless an expert determines otherwise.

## Re-identification risk: it's about combinations

The danger is rarely a single field — it's **quasi-identifiers in combination**. The classic result is Latanya Sweeney's finding that most of the US population is likely to be uniquely identifiable from **five-digit ZIP, birth date and sex** alone ([Sweeney, 2000](https://dataprivacylab.org/projects/identifiability/paper1.pdf)). Safe Harbor's date and ZIP rules exist to break exactly that combination. De-identification must consider linkage attacks, not just obvious identifiers.

Techniques that manage residual risk (the Expert Determination toolkit):

- **k-anonymity** — ensure every record is indistinguishable from at least *k–1* others on quasi-identifiers (generalize/suppress until true).
- **Generalization & suppression** — coarsen values (exact age → age band) or drop rare outliers.
- **l-diversity / t-closeness** — extensions that also protect sensitive attributes from inference.
- **Differential privacy** — add calibrated noise to *query results* so no individual's presence changes the output much; increasingly used for releasing aggregate statistics.

## Synthetic data

Synthetic data — artificially generated records that preserve the statistical shape of real data without corresponding to real people — is increasingly the right tool for development, testing, demos, and some ML. It sidesteps de-identification risk entirely when no real record maps to an output.

- **[Synthea](https://synthetichealth.github.io/synthea/)** generates realistic synthetic patient populations as FHIR/CSV — ideal for labs and load testing. Its patients are simulated from disease models, not derived from real records.
- Caveat: synthetic data can leak if the generator overfits real records, and may not preserve the rare edge cases that matter clinically. Validate utility and privacy before trusting it for analysis.

## Consent

Consent is a distinct axis from de-identification — and often a better-engineered one.

- **Broad vs. study-specific consent** — research consent may be broad (future unspecified research) or narrow (one study). The consent model constrains what the data platform may do.
- **Consent must be enforceable in the architecture.** A consent flag that no system checks is theater. Model consent as data (e.g., FHIR `Consent` resource) and *enforce it at query time* — filter or deny access to records whose consent does not cover the purpose. See [Consent management architecture](./09-consent-management-architecture.md) for the full technical treatment — granularity models, the four enforcement points, and revocation design.
- **Withdrawal** — under GDPR, consent can be withdrawn; the system must be able to stop processing and, where required, delete. Design for this before you smear data across immutable backups and an OMOP warehouse (see [GDPR & data residency](./03-gdpr-residency.md)).
- **IRB oversight** — research use of patient data typically requires Institutional Review Board approval; the IRB protocol defines allowed use, which your access controls should mirror.

**HIPAA authorisation is not informed consent.** Informed consent is agreement to take part in a study: 45 CFR 46.116 for federally regulated human-subjects research, and 21 CFR Part 50, with IRB review under Part 56, for FDA-regulated clinical investigations. A HIPAA **authorisation** (§164.508) is permission to use or disclose PHI. One form often carries both, but your system should record them as two permissions. Without an authorisation, the main HIPAA routes for research are:

| Route | What it allows |
| --- | --- |
| **Waiver or alteration of authorisation** by an IRB or Privacy Board (§164.512(i)(1)(i)) | Identified data for the approved study, limited to the minimum necessary. Keep the approval documentation |
| **Reviews preparatory to research** (§164.512(i)(1)(ii)) | Looking at PHI to write a protocol or check feasibility. The researcher may not remove PHI from the covered entity |
| **Research on decedents' information** (§164.512(i)(1)(iii)) | Use of PHI of people who have died, on the researcher's representations |
| **Limited data set** or **de-identified data** (§164.514) | Covered above |

Store which route applies with each research dataset, so access can be checked against it and withdrawn when an approval ends.

## Lab

The companion repository [anothernoise/hls-synthea-data](https://github.com/anothernoise/hls-synthea-data) is a scaffold with build-out planned, so use this self-contained exercise. Generate a small Synthea population (or take any table with birth date, ZIP code, sex and a diagnosis). (1) Write the Safe Harbor view for it, following the worked example. (2) Run the small-cell check with and without the diagnosis code in the grouping and compare the counts. (3) Decide whether you would release the result under Safe Harbor, ask for an Expert Determination, or offer a limited data set, and write the two-sentence justification.

## Design guidance

- **Decide the zone boundary first.** De-identify once, at a controlled boundary between an identified zone and an analytics zone, and make everything downstream read only the de-identified side.
- **Treat de-identification as a pipeline with tests**, not a one-off script: explicit column lists, schema-change alerts, small-cell checks, and sampled review of free text.
- **Keep the mapping table and the method description** in the identified zone under separate access control.
- **Match the method to the recipient.** A contract (data use agreement) lets you keep more detail than an open release.
- **Re-assess on a schedule.** New linkable data and new techniques change re-identification risk, under both HIPAA's expert method and GDPR's Recital 26 test.
- **Trade-off:** every generalization that lowers risk also lowers analytic value. Record what was coarsened and why, so analysts know the limits of the data.

## Check yourself

1. A team says their dataset is "anonymized" but admits they keep a mapping table to re-link records if needed. Under GDPR, is this data still regulated? What is the correct term?
2. Why can Safe Harbor de-identification fail on a dataset of free-text clinical notes even after all structured identifier columns are removed?
3. You need development data that carries no re-identification risk at all. What approach avoids the de-identification problem entirely, and what is its main caveat?
4. A research partner needs exact admission dates. Which HIPAA option allows that, what must the partner sign, and is the data still PHI?
5. Why is date shifting not a Safe Harbor technique?
6. After *EDPS v SRB*, for whom is pseudonymised data always personal data, and for whom might it not be?
7. In the worked example, why does adding the diagnosis code to the small-cell check return more rows?

## Further reading

- [45 CFR 164.514 — de-identification, re-identification codes and the limited data set](https://www.ecfr.gov/current/title-45/section-164.514)
- [HHS guidance on de-identification (Safe Harbor & Expert Determination)](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html)
- [HHS: sample business associate agreement provisions](https://www.hhs.gov/hipaa/for-professionals/covered-entities/sample-business-associate-agreement-provisions/index.html) · [45 CFR 164.512(i) — research without authorisation](https://www.ecfr.gov/current/title-45/section-164.512)
- [GDPR Recital 26 — when data is no longer personal](https://gdpr-info.eu/recitals/no-26/) · [CJEU, Case C-413/23 P, EDPS v SRB](https://eur-lex.europa.eu/eli/C/2025/5551/oj/eng)
- [NIST SP 800-188: De-Identifying Government Datasets — Techniques and Governance (2023)](https://csrc.nist.gov/pubs/sp/800/188/final)
- [DICOM PS3.15 Annex E — attribute confidentiality profiles](https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html)
- [Synthea synthetic patient generator](https://synthetichealth.github.io/synthea/)
- [The Book of OHDSI — data privacy](https://ohdsi.github.io/TheBookOfOhdsi/)
