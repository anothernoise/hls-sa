# EHR migration & data conversion

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Choose between big-bang and phased EHR cutover and name the risk each one adds.
- Scope a legacy-data conversion: what is converted discretely, what is abstracted by hand, and what stays in an archive.
- Design conversion validation, dress rehearsals, cutover mechanics and downtime procedures that catch errors before clinicians meet them.
- State what the published evidence does and does not show about safety and productivity after a transition.

## Why this is its own chapter

[EHR integration](./00-ehr-integration.md) covers *ongoing* integration with a stable EHR.
**Migration** — replacing one EHR with another — is a different problem: a fixed cutover date,
a data conversion that cannot be casually re-run once clinicians are charting in the new
system, and a workforce that must be safe on day one. The architect owns less of it than the
clinical and operational leads do, but owns the parts that fail silently: conversion,
identity, interfaces, archive and downtime.

## What the evidence says

Be careful with war stories here; the published record is thinner and more mixed than vendor
decks suggest.

- A systematic review of 40 publications on EHR-to-EHR transitions (Miake-Lye et al., *J Gen
  Intern Med* 2023) found mostly single-site studies. A difference-in-differences study of 17
  hospitals in that review found no association between transition and 30-day mortality,
  readmission, or the PSI-90 adverse-event composite. Other studies showed measures that dipped
  and recovered: one health system saw diabetic blood-pressure control fall at go-live and
  return to baseline in some regions only after 7 to 16 months.
- A pediatric study in *JAMIA* (Whalen et al., 2018) saw voluntary medication-safety reports
  rise about fivefold after a move from a home-grown EHR to a commercial one. Most were near
  misses, possible-harm events did not rise, and volume was back to baseline by the third
  month. The authors' lesson was to simulate workflows in the live environment before go-live,
  not only in a test environment.
- On productivity, all four pre-post studies in the review reported an immediate drop. One
  specialty practice recovered by six months; emergency-department length of stay at one
  system recovered by one year, and some volumes had not recovered when the study ended.
- On data migration the review found no two sites using the same approach and very little
  empirical evidence at all.

The honest summary: catastrophe is not the norm, a temporary rise in reported safety events
and a productivity dip measured in months are, and nobody has published a validated recipe for
conversion. Plan for months of recovery, not weeks.

## Big-bang vs phased cutover

```mermaid
flowchart TB
  Choice{"Cutover strategy"}
  Choice --> BigBang["Big-bang<br/>all sites and modules<br/>in one cutover window"]
  Choice --> Phased["Phased<br/>by site, region or module<br/>over months"]
  BigBang --> BBrisk["One record from day one<br/>Every defect appears at once"]
  Phased --> Prisk["Lessons carry to the next wave<br/>Two records and temporary<br/>interfaces in between"]
```

- **Big-bang** moves the whole organization in one window. There is one record from day one
  and no interim interfaces, but every defect is found in production, everywhere, at once, and
  support staff are spread across all sites.
- **Phased** rolls out by site, region or module. Each wave's failures are contained and inform
  the next. The cost is the **hybrid state**: for months some sites chart in the old system and
  some in the new, so a patient who crosses sites has a split record, and the old and new
  systems need temporary interfaces (ADT, orders, results, charges) that must be built, tested
  and then thrown away. Phasing by *module* (for example ambulatory first, inpatient later)
  creates the most of these.

Neither is the safe option. Small single-site organizations usually cannot justify the interim
interfaces; large multi-hospital systems usually cannot staff at-the-elbow support for every
site in one weekend, so they phase by site or region.

## Scoping the conversion

Nobody converts everything. The usual decision is per data class, and it is a clinical
decision with an architect in the room.

| Data class | Typical treatment | Why |
|---|---|---|
| Demographics, identifiers, coverage | Automated load, matched through an [enterprise master patient index](../02-interoperability/13-patient-provider-identity.md) | The new system cannot register or bill without them |
| Problems, allergies, medications, immunizations | Automated load of coded entries, then clinician reconciliation at the first encounter | Safety-critical, but local codes and free text do not map cleanly |
| Lab results, vitals, documents, images | Load a defined look-back period as results or as documents; the rest stays in the archive | Volume is high and the value of old discrete data falls with age |
| Future appointments, open referrals, standing orders | Automated load or rebuilt by scheduling and clinic staff before cutover | Needed on the first morning |
| Active inpatient orders and medication administration | Re-entered by clinicians and pharmacists during the cutover window, then verified | In-flight state is too risky to convert blindly |
| Revenue cycle: open accounts receivable, claims in flight, unposted charges, authorizations | Commonly not converted: balances are worked down in legacy billing to an agreed run-out date; charges are posted before cutover or entered in the new system; authorizations for scheduled services are loaded or re-keyed | Cash flow depends on it, and legacy billing has to stay live, staffed and funded until run-out ends |
| Everything else | Read-only archive, reachable from the new chart | Retention and access duties continue |

## The migration pipeline

```mermaid
flowchart TB
  Extract["Extract from the legacy EHR"] --> Map["Map and transform<br/>codes, identifiers, structures"]
  Map --> Load["Trial load into a<br/>non-production copy"]
  Load --> Validate["Validate<br/>automated reconciliation<br/>and clinician chart review"]
  Validate -->|"defects found"| Map
  Validate -->|"exit criteria met"| Rehearse["Dress rehearsal<br/>full cutover run, timed"]
  Rehearse --> Cutover["Cutover<br/>legacy read-only, final load,<br/>manual re-entry, go-live"]
  Cutover --> Archive["Legacy archive<br/>and decommission"]
```

- **Plan the extraction routes early.** ONC-certified systems offer an electronic health
  information export (45 CFR 170.315(b)(10)); C-CDA and FHIR Bulk exports cover only part of the
  record; vendor database or reporting extracts reach more but need mapping and a contract that
  allows them. Write down what each route omits.
- **Run several trial conversions**, each against a fresh full extract, and track defects to
  closure between them. Exit criteria are agreed up front, for example the unmapped-code rate
  per domain and the number of open chart-review defects by severity.
- **Validate content, not job status.** An ETL that finishes cleanly and silently drops a
  medication list is worse than one that fails loudly.
- **Dress rehearsals** run the real cutover sequence against the clock (extract, load,
  validation, interface switch) so the downtime window is measured, not estimated.

### Why not run both systems in parallel?

"Parallel run" comes from finance systems, where two ledgers can be fed the same transactions
and compared. It does not transfer to live clinical care. Two active EHRs mean every order,
note and medication administration is entered twice, or worse, entered in one and assumed in
the other; staff attention is split exactly when it is scarcest, and the two records diverge
within hours. What replaces it is **conversion-validation reconciliation**: the legacy system
goes read-only, and the converted data is compared with the source *before* anyone charts.

### Worked example: a reconciliation check

Row counts prove little. Compare clinical facts per patient. This query lists every active
medication that exists in the legacy extract but not in the converted load, or the reverse,
after both have been keyed to the new patient identifier and to
[RxNorm](../02-interoperability/03-terminologies.md):

```sql
WITH legacy AS (
  SELECT x.target_patient_id AS patient_id, m.rxnorm_code,
         m.dose_value, m.dose_unit, m.route_code, m.frequency_code
  FROM legacy_extract.active_medication AS m
  JOIN conversion.patient_crosswalk AS x ON x.legacy_mrn = m.legacy_mrn
),
target AS (
  SELECT patient_id, rxnorm_code, dose_value, dose_unit, route_code, frequency_code
  FROM target_load.active_medication
)
SELECT COALESCE(l.patient_id, t.patient_id)   AS patient_id,
       COALESCE(l.rxnorm_code, t.rxnorm_code) AS rxnorm_code,
       CASE WHEN t.patient_id IS NULL THEN 'missing_in_target'
            WHEN l.patient_id IS NULL THEN 'unexpected_in_target'
            ELSE 'sig_differs' END            AS problem
FROM legacy AS l
FULL OUTER JOIN target AS t
  ON t.patient_id = l.patient_id AND t.rxnorm_code = l.rxnorm_code
WHERE l.patient_id IS NULL
   OR t.patient_id IS NULL
   OR l.dose_value     IS DISTINCT FROM t.dose_value
   OR l.dose_unit      IS DISTINCT FROM t.dose_unit
   OR l.route_code     IS DISTINCT FROM t.route_code
   OR l.frequency_code IS DISTINCT FROM t.frequency_code;
```

Three things make it useful. A legacy medication with no RxNorm mapping has a null code, never
joins, and so surfaces as `missing_in_target` instead of vanishing. An inner join to the
crosswalk would hide patients who failed identity matching, so count those separately. And an
`unexpected_in_target` row means the load holds a fact that the keyed legacy data does not: a
mapping or load defect, or a record filed under a different patient than the crosswalk says.

The query cannot see a merge made by identity matching. If the crosswalk maps two MRNs to one
target patient, both sides are keyed through that mapping, agree with each other and return no
rows. Check the crosswalk itself:

```sql
SELECT x.target_patient_id,
       COUNT(DISTINCT x.legacy_mrn) AS legacy_mrns,
       COUNT(DISTINCT p.birth_date) AS birth_dates,
       COUNT(DISTINCT p.sex)        AS sexes
FROM conversion.patient_crosswalk AS x
JOIN legacy_extract.patient AS p ON p.legacy_mrn = x.legacy_mrn
GROUP BY x.target_patient_id
HAVING COUNT(DISTINCT x.legacy_mrn) > 1;
```

Review every row, including intended merges of duplicate records. More than one birth date or
sex is a strong sign of an overlay, but agreement does not clear a pair, so compare names,
addresses and other identifiers too. Run the
same pattern for allergies, problems and immunizations, then give clinicians a sample of
charts to review side by side, weighted toward complex patients (transplant, oncology,
anticoagulation, pediatrics), as a second layer behind the
automated comparison. The query assumes dose units, routes and frequencies are already mapped
to one code set on both sides; where the conversion changes units on purpose, compare the
converted value against the mapping table. A value that is wrong in the source passes every
comparison, and only a clinician reading the chart will catch it.

## Cutover mechanics and downtime

Cutover is a planned downtime. The ONC SAFER Guides (2025 edition, eight guides) include a
Contingency Planning guide covering planned and unplanned EHR unavailability; use it as the
checklist.

1. **Freeze.** Build and configuration freeze on both systems; interface queues drained.
2. **Legacy to read-only.** Clinical areas switch to downtime procedures: paper order and
   administration forms, printed census and medication lists, a defined way to identify
   patients and label specimens.
3. **Final extract and load**, then the reconciliation checks above against the go/no-go
   thresholds.
4. **Manual re-entry.** Admitted patients' active orders are re-entered and independently
   verified; medication reconciliation is done for each inpatient.
5. **Interface switch.** Lab, pharmacy, imaging, device and HIE interfaces are re-pointed;
   each is confirmed with a test message end to end.
6. **Go/no-go**, against criteria written beforehand, with a named decision-maker.
7. **Go-live** with a staffed command centre: one intake channel, triage by patient-safety
   severity, at-the-elbow support on units, and a daily defect review.
8. **Back-entry** of what was documented on paper during the downtime.

The rollback plan has an expiry. Before clinicians chart in the new system, rollback means
re-opening the legacy system. After a shift of new charting it means a second conversion in
the opposite direction, which nobody has built. Say out loud when that point is.

## Legacy archive and decommissioning

The legacy system cannot simply be switched off. Records must stay available for care, for
patient access requests, for release of information and for litigation holds. Retention
periods come mostly from state law and vary; as a federal floor, the Medicare hospital
Conditions of Participation require records to be kept at least five years
(42 CFR 482.24(b)(1)). Keeping the old EHR licensed and patched for that long is expensive and
a security liability, so the usual end state is a vendor-neutral **archive**: data extracted
into a searchable store, launched in context from the new chart, with the same access controls
and [audit logging](../03-compliance/00-hipaa.md) as the live record. Decommission the legacy
system only after the archive has been validated against it and the contract terms for data
extraction have been exercised.

## What breaks

- **Missing or altered clinical data.** A clinician cannot see what is not there. Mitigate
  with per-fact reconciliation plus clinician review on every trial conversion.
- **Code-mapping loss.** Local codes that do not map to a standard
  [terminology](../02-interoperability/03-terminologies.md) are kept as text with the original
  code, and the unmapped rate is reported. Nothing is dropped silently.
- **Duplicate or overlaid patients.** A migration is a large identity-resolution event. An
  overlay (two people in one chart) is the more dangerous error; tune matching to avoid it and
  staff a manual review queue.
- **Interfaces and decision support.** Order sets, alerts and interface mappings are rebuilt,
  not converted. One study in the review saw drug-interaction alert volume rise sixfold after
  transition until the alerts were tailored.
- **Revenue disruption.** Unposted charges, missing authorizations and rejected claims delay
  cash. Reconcile charges daily after go-live, and compare claim rejections and days in
  receivables with the pre-cutover baseline.
- **Reporting continuity.** Quality measures and registries that span the cutover need a
  [data platform](../05-data-platforms/00-lakehouse-vs-warehouse.md) that joins old and new
  data, or trend lines break at go-live.

## Lab

No lab repository covers migration. A self-contained exercise:

1. Take any two CSV extracts of a medication list keyed by patient (for example two exports of
   [Synthea](https://github.com/synthetichealth/synthea) data), delete some rows from one, null
   some codes, and build a crosswalk that maps two different patients to one target
   identifier.
2. Load them into DuckDB or SQLite and adapt both queries above.
3. Confirm that each deleted or unmapped row appears under the expected `problem` value and
   that the merge is caught only by the crosswalk check, then write the go/no-go threshold you
   would defend for each.

## Design guidance

1. **Treat conversion as a versioned, re-runnable pipeline** with data-quality gates, not as a
   one-off script.
2. **Resolve identity first and explicitly**; every later check depends on the crosswalk.
3. **Reconcile clinical facts, not row counts**, and automate it so it runs in minutes during
   the cutover window.
4. **Write go/no-go and rollback criteria before the rehearsal**, with the point of no return
   named.
5. **Budget the archive and the interim interfaces** in the business case; both are routinely
   forgotten.
6. **Plan for months of reduced throughput**, with reduced schedules and extra support, and
   measure recovery instead of assuming it.
7. **Make readiness an exit criterion.** Train by role on your own build close to go-live, and
   confirm before the first shift that users can log in and find their order sets, templates
   and patient lists.

## Check yourself

1. What does a phased cutover cost that a big-bang cutover does not?
2. Why is running two live EHRs in parallel unsafe, and what replaces it?
3. In the reconciliation query, why does an unmapped legacy medication appear as `missing_in_target`?
4. What did the 2018 pediatric *JAMIA* study actually observe after go-live, and for how long?
5. Why can the legacy system not be switched off at go-live, and what is the usual end state?

## Further reading

- Miake-Lye et al., [Transitioning from One Electronic Health Record to Another: A Systematic Review](https://pmc.ncbi.nlm.nih.gov/articles/PMC10593710/), *J Gen Intern Med* 2023
- Whalen et al., [Transition to a new electronic health record and pediatric medication safety](https://pmc.ncbi.nlm.nih.gov/articles/PMC7647031/), *JAMIA* 2018
- ONC [SAFER Guides](https://healthit.gov/clinical-quality-and-safety/safer-guides) (2025 edition), including Contingency Planning
- [42 CFR 482.24](https://www.ecfr.gov/current/title-42/section-482.24) — hospital medical-record retention
- [Patient & provider identity matching](../02-interoperability/13-patient-provider-identity.md) · [Clinical terminologies](../02-interoperability/03-terminologies.md) · [Failure-mode case studies](../10-sa-craft/05-failure-mode-case-studies.md)
