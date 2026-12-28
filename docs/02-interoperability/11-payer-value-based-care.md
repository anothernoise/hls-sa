# Payer data & value-based care

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Describe the main value-based contract types (shared savings, episode payment, plan-level quality bonus) and what each needs from a data platform.
- Explain attribution, HEDIS and Star Ratings, and why each is a data-engineering problem.
- Explain risk adjustment and design it so that it survives an audit, including the CY 2027 Medicare Advantage changes.
- Place the HL7 Da Vinci FHIR implementation guides in a payer-provider data flow and say which are required, adopted or only recommended.

## The payer side has its own data problem

Providers organize around clinical data. **Payers organize around measurement and risk**: who
is accountable for which member (attribution), whether quality was delivered (HEDIS, Star
Ratings), and whether payment matches the health risk of the population (risk adjustment). All
three are moving from retrospective claims processing toward FHIR exchange at the point of care.
This chapter is the counterpart to [Document & claims standards](./09-cda-x12-claims.md), which
covers the claim formats, and the payer segment of the
[industry map](../00-orientation/01-hls-industry-map.md).

```mermaid
flowchart TB
  ATT["Attribution<br/>who is accountable for whom"] --> QM["Quality measurement<br/>HEDIS and Star Ratings"]
  ATT --> COST["Cost and utilization<br/>against a benchmark"]
  CL["Claims and encounters<br/>X12 837"] --> RA["Risk adjustment<br/>HCC risk scores"]
  CD["Clinical data<br/>FHIR and EHR"] --> QM
  CD --> RA
  RA --> COST
  QM --> PAY["Contract settlement<br/>shared savings, bonus, reconciliation"]
  COST --> PAY
```

## Value-based care: the contracts behind the data

"Value-based care" means a contract in which payment depends on cost and quality for a defined
population or episode, not on volume. Four shapes cover most of what you will meet. Commercial
and Medicaid contracts usually copy one of these Medicare designs.

| Contract shape | Medicare example (as of December 2026) | Who is measured | What the platform must do |
| --- | --- | --- | --- |
| **Shared savings** | Medicare Shared Savings Program (MSSP): 511 ACOs and 12.6 million assigned beneficiaries in performance year 2026; 24% of ACOs in one-sided tracks, 76% two-sided | An ACO, for its assigned fee-for-service population | Attribution, benchmark tracking, quality reporting |
| **Global risk** | ACO REACH (74 ACOs in 2026; CMS has announced the LEAD model to follow it in 2027) | A risk-bearing provider entity | The above plus claims-like financial reconciliation |
| **Episode payment** | TEAM: mandatory for selected hospitals from 1 Jan 2026 to 31 Dec 2030, covering five surgical episodes through 30 days after discharge. BPCI Advanced ended on 31 Dec 2025 | A hospital, per surgical episode | Episode grouping, post-acute tracking across organizations |
| **Plan-level quality bonus** | Medicare Advantage Star Ratings: 2027 ratings published 8 Oct 2026, up to 43 measures for MA-PD contracts, feeding 2028 quality bonus payments | A health plan contract | Measure computation and gap closure at member level |

### Attribution

Attribution decides which members count toward a provider's cost and quality results. It is the
first thing to model, because every downstream number depends on it.

- **Method.** MSSP assigns a beneficiary to the ACO whose clinicians supplied the plurality of
  the beneficiary's primary care services, measured by allowed charges, in a step-wise rule
  (42 CFR 425.402).
- **Timing.** An ACO chooses **prospective** assignment (the list is set before the year) or
  **preliminary prospective assignment with retrospective reconciliation** (the list is updated
  during the year and finalized afterwards). In 2026, 129 ACOs used the first and 382 the second.
- **Design consequence.** Store attribution as a history table with effective dates and a
  version (preliminary, quarterly update, final). A care manager needs today's list. Finance
  needs the final one. A report that joins on "current attribution" cannot be reproduced later.
- **Exchange.** The Da Vinci **Member Attribution List (ATR)** guide represents the list as a
  FHIR `Group` and exchanges it with bulk export. CMS-0057-F also requires impacted payers to
  maintain an attribution process for the Provider Access API by 1 January 2027.

**Failure modes.** Members churn between lists and nobody owns the reconciliation. Claims
arrive months after the service, so in-year cost is always an estimate. Episode models need data
from post-acute providers the hospital does not control.

## HEDIS and Star Ratings: measuring quality

**HEDIS** (Healthcare Effectiveness Data and Information Set), maintained by NCQA, has more than
90 measures across six domains: effectiveness of care, access and availability, experience of
care, utilization, health plan descriptive information, and measures reported using electronic
clinical data systems. NCQA says plans covering more than 235 million people report it.

HEDIS historically relied on **hybrid** measures: claims plus manual chart abstraction on a
sample. NCQA is replacing that with **ECDS** (Electronic Clinical Data Systems) reporting, which
accepts four source types: EHR or personal health record, HIE or clinical registry, case
management system, and administrative claims. The stated endpoint is removal of the hybrid
method from HEDIS by measurement year 2029. Breast cancer screening went ECDS-only in MY 2023,
colorectal cancer screening in MY 2024, cervical cancer screening and the childhood and
adolescent immunization measures in MY 2025. NCQA also publishes **digital quality measures**
expressed in FHIR and CQL (Clinical Quality Language). The consequence for architecture is that
a claims-only warehouse cannot report modern HEDIS. The plan needs governed clinical data,
provenance for each data source, and a measure engine that can run versioned measure logic.

**Star Ratings** turn measures into money for Medicare Advantage plans. CMS reported that for
2027 about 71% of MA-PD enrollees are in contracts rated four stars or higher. Because the
ratings published in October 2026 drive 2028 bonus payments, a gap closed today is paid for two
years later. That lag is why plans invest in in-year gap closure.

## Risk adjustment, HCC coding and the compliance side

**Risk adjustment** scales a plan's payment to the expected cost of its members. In Medicare
Advantage, diagnoses map to **HCCs (Hierarchical Condition Categories)**, and each HCC adds to a
member's risk score. Three working modes exist: **prospective** (identify likely conditions
before a visit), **concurrent** (review documentation around the encounter) and
**retrospective** (review charts after claims are processed).

Closing documentation gaps is only half the job, and the dangerous half if taken alone. A diagnosis counts only if it is supported by
the medical record of a qualifying encounter. A platform that only finds codes to add, and never
codes to remove, is an upcoding engine.

**What changed for CY 2027** (CMS Rate Announcement, April 2026):

- CMS kept the 2024 MA risk adjustment model, commonly called V28, which was fully phased in for
  CY 2026. It did not adopt the recalibrated model it had proposed.
- Diagnoses from **unlinked chart review records** (diagnoses not tied to a specific beneficiary
  encounter) and from **audio-only encounters** are excluded from risk score calculation, with
  an exception for unlinked records for beneficiaries who switch MA organizations.
- CMS estimated the "sources of diagnoses" change at −1.53% on average. For illustration only: a
  plan with $1 billion in risk-adjusted revenue and average exposure would see about $15 million
  less. Plans that leaned on retrospective chart review see more.

**Audit and enforcement.**

- **RADV** (Risk Adjustment Data Validation) audits test whether submitted diagnoses are
  supported by medical records. CMS's 2023 rule allowing extrapolation of audit findings was
  vacated by a federal court on 25 September 2025 on procedural grounds. The government appealed
  to the Fifth Circuit (No. 25-11293), which heard argument in October 2026; I found no decision,
  so extrapolation risk is not settled. The audits themselves continue; check [CMS's RADV page](https://www.cms.gov/data-research/monitoring-programs/medicare-risk-adjustment-data-validation-program)
  for the current method.
- **False Claims Act.** In January 2026 Kaiser Permanente affiliates agreed to pay $556 million
  to resolve allegations of submitting invalid diagnosis codes for Medicare Advantage enrollees.
  The claims were allegations, with no determination of liability. The government alleged
  that past history was mined for unsubmitted diagnoses, that clinicians were sent queries to
  add them by addendum well after the visit, and that bonuses were tied to diagnosis targets.
  A retrospective "query the physician to add a code" workflow is the pattern under scrutiny.

**Design rules that follow.**

1. Every submitted diagnosis links to an encounter, a clinician and the supporting note.
2. Chart review runs **two ways**: it adds supported codes and deletes unsupported ones, and
   deletions are submitted.
3. A suggested code shows its evidence, and the clinician can reject it. Record the rejection.
4. Keep the model version, the suggestion, the evidence and the decision for each member-year.
5. If a model proposes diagnoses, treat it as decision support with human review, and measure
   its false-positive rate (see [AI risk](../06-ai-ml/08-ai-risk-mitigation.md)).

Suggestions belong in the workflow, typically through [CDS Hooks](https://cds-hooks.hl7.org/)
(see [EHR integration](../08-integration/00-ehr-integration.md)), and the same rules apply to
Z-code capture discussed in [SDOH & health equity data](./18-sdoh-health-equity.md).

**Worked example: an integrity check.** Find diagnoses in a payment-year submission whose only
support is a source CMS no longer counts (table and column names are illustrative):

```sql
SELECT s.member_id, s.hcc, s.icd10_code
FROM ra_submission s
WHERE s.payment_year = 2027
  AND NOT EXISTS (
    SELECT 1
    FROM ra_submission e
    WHERE e.member_id = s.member_id
      AND e.hcc = s.hcc
      AND e.payment_year = s.payment_year
      AND e.audio_only IS NOT TRUE
      AND (e.source_type IN ('ENCOUNTER', 'LINKED_CHART_REVIEW')
           OR (e.source_type = 'UNLINKED_CHART_REVIEW' AND e.ma_switcher IS TRUE))
  );
```

`ma_switcher` marks members who changed MA organizations, whose unlinked records still count.
A missing `audio_only` value is treated as not audio-only; report those rows separately if
your feeds cannot populate it. Every row returned is revenue at risk and a record to review
before submission.

## Da Vinci: FHIR for payer-provider exchange

The HL7 **Da Vinci Project** produces the FHIR implementation guides for payer-provider exchange.
Know their regulatory standing. CMS-0057-F **requires** impacted payers (Medicare Advantage
organizations, Medicaid and CHIP programs and managed care plans, and qualified health plan
issuers on the federal exchanges) to offer Patient Access, Provider Access, Payer-to-Payer and
Prior Authorization APIs, with API compliance dates generally from 1 January 2027. It requires
base standards (FHIR 4.0.1, US Core, SMART, Bulk Data) and only **recommends** the Da Vinci
guides. Separately, ONC has **adopted** several of them as certification standards in
45 CFR 170.215.

| IG | Purpose | Standing as of December 2026 |
| --- | --- | --- |
| **CRD** (Coverage Requirements Discovery) | Tells the provider at order time what the payer requires | Adopted at 170.215(j), version 2.2.1 |
| **DTR** (Documentation Templates and Rules) | Delivers the computable questionnaire for that requirement | Adopted, version 2.2.0 |
| **PAS** (Prior Authorization Support) | Submits the prior-authorization request and response in FHIR | Adopted, version 2.2.1 |
| **PDex** (Payer Data Exchange) | Payer data to patients, providers and other payers | Adopted at 170.215(k), version 2.1.0 |
| **CDex** (Clinical Data Exchange) | Provider-to-payer clinical data for a claim, audit or measure | Adopted, version 2.1.0 |
| **HRex** (Health Record Exchange) | Shared profiles and operations for the other guides | Published, 1.2.0 |
| **ATR** (Member Attribution List) | Attribution lists as FHIR `Group` | Published, 2.1.0 |
| **DEQM** (Data Exchange for Quality Measures) | Measure reports and **Gaps in Care** | Published, 5.0.0 |
| **Risk Adjustment** | Exchange of suspected and confirmed condition-category gaps | Published, 2.1.0 |

A Gaps in Care request, as defined by DEQM:

```http
GET [base]/Measure/$care-gaps?periodStart=2026-01-01&periodEnd=2026-12-31
    &subject=Patient/123&status=open-gap
```

The response is a `Parameters` resource containing document Bundles. Each holds a `Composition`
that references one `MeasureReport` per measure, with `DetectedIssue` resources describing the
gaps. The operation is trial use; confirm payer support before designing around it.

Since 2026 the same rule also sets process deadlines: prior-authorization decisions within 72
hours for expedited requests and seven calendar days for standard ones (except for qualified
health plan issuers on the federally facilitated exchanges), and a specific reason for every
denial.

## Architecture implications

- **Claims and clinical data together.** Use a
  [lakehouse](../05-data-platforms/00-lakehouse-vs-warehouse.md) that ingests both, with the
  clinical side commonly modelled to [OMOP](./04-omop-cdm.md).
- **Version everything that feeds money.** Attribution lists, measure specifications, HCC model
  versions and value sets all change yearly. Results must be reproducible for the year they
  were computed.
- **Put the logic at the point of care, with evidence.** CRD, DTR and Gaps in Care exist so
  the provider sees the requirement during the encounter.
- **Trade-off: speed against completeness.** Clinical feeds are fast and incomplete. Claims are
  complete and late. Show both, labelled, instead of blending them into one number.
- **PHI rules are unchanged.** Every [HIPAA](../03-compliance/00-hipaa.md) control applies.

## Lab

The companion repositories [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd)
and [`hls-pbm-claims-aws`](https://github.com/anothernoise/hls-pbm-claims-aws) are scaffolds
(build-out planned), so this exercise is self-contained. Use any SQL engine and synthetic
patients from [Synthea](https://github.com/synthetichealth/synthea).

1. Build `attribution(member_id, provider_id, valid_from, valid_to, version)` and load two
   versions: a prospective list and a year-end final list in which 10% of members differ.
2. Compute a screening measure (members aged 50 to 75 with a colonoscopy in the last ten years)
   under each attribution version. Explain the difference in rate.
3. Create `ra_submission` with a `source_type` column, mark a fifth of rows as unlinked chart
   review, and run the integrity query above.
4. Write the `$care-gaps` request for one member and list the resources you expect back.

## Design guidance

1. **Model attribution first**, as dated, versioned history.
2. **Plan for ECDS-only HEDIS by MY 2029**: governed clinical sources with provenance.
3. **Build risk adjustment as a two-way, evidence-linked process.** No encounter, no code.
4. **Treat the Da Vinci guides by their standing**: adopted versions for certified products,
   recommended for CMS-0057-F, and trial use for the rest.
5. **Keep in-year estimates separate from settled results.**
6. **Re-read the CMS Rate Announcement every April**; it changes what data counts.

## Check yourself

1. What is the difference between prospective assignment and preliminary prospective assignment
   with retrospective reconciliation, and how should attribution be stored to support both?
2. Why can a claims-only platform not report modern HEDIS, and what is NCQA's target year for
   removing the hybrid method?
3. Which two sources of diagnoses did CMS exclude from MA risk scores for CY 2027?
4. Why must a risk-adjustment review process delete codes as well as add them?
5. Which Da Vinci guide tells a provider what a payer requires at order time, which delivers the
   form, and are payers required by CMS-0057-F to use them?
6. Star Ratings published in October 2026 affect bonus payments in which year?

## Further reading

- [CMS — CY 2027 Medicare Advantage and Part D Rate Announcement](https://www.cms.gov/newsroom/fact-sheets/2027-medicare-advantage-part-d-rate-announcement) · [2027 Star Ratings fact sheet](https://www.cms.gov/newsroom/fact-sheets/2027-medicare-advantage-part-d-star-ratings)
- [CMS — Shared Savings Program fast facts, January 2026](https://cms.gov/files/document/2026-shared-savings-program-fast-facts.pdf) · [2026 ACO participation highlights](https://www.cms.gov/newsroom/fact-sheets/2026-medicare-accountable-care-organization-initiatives-participation-highlights) · [TEAM model](https://www.cms.gov/priorities/innovation/innovation-models/team-model)
- [CMS — Interoperability and Prior Authorization final rule (CMS-0057-F)](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f) · [45 CFR 170.215](https://www.ecfr.gov/current/title-45/section-170.215)
- [NCQA — HEDIS](https://www.ncqa.org/hedis/) · [NCQA — ECDS reporting](https://www.ncqa.org/hedis/the-future-of-hedis/hedis-electronic-clinical-data-system-ecds-reporting/)
- [US Department of Justice — Kaiser Permanente affiliates settlement, January 2026](https://www.justice.gov/opa/pr/kaiser-permanente-affiliates-pay-556m-resolve-false-claims-act-allegations)
- [HL7 Da Vinci Project](https://www.hl7.org/about/davinci/) · [DEQM Gaps in Care](https://hl7.org/fhir/us/davinci-deqm/gaps-in-care-reporting.html) · [Member Attribution List](https://hl7.org/fhir/us/davinci-atr/) · [Risk Adjustment IG](https://hl7.org/fhir/us/davinci-ra/)
- [Document & claims standards: C-CDA, X12 & prior auth](./09-cda-x12-claims.md)
