# Patient & provider identity matching

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why the US has no national patient identifier and what that forces architecturally.
- Compare deterministic, probabilistic and referential matching, and compute a Fellegi-Sunter match score by hand.
- Name the standards that carry identity between systems: IHE PIX/PDQ and PIXm/PDQm, FHIR `Patient/$match`, `Patient.link` and HL7v2 merge messages.
- Design a Master Patient Index (MPI) with reversible merges, and use the NPI without over-trusting it.

## The problem base FHIR doesn't solve

Every [FHIR](./01-fhir.md) `Patient` has an `identifier`, but nothing makes two organizations
assign the same person the same one. The US has no national patient identifier. That is a policy
choice: a rider in the annual Labor-HHS appropriations bill (Section 510) has, for more than 25
years, barred HHS from spending money to adopt a national unique patient identifier standard, and
provider groups asked Congress again in 2025 to drop it from the fiscal year 2026 bill, but the
enacted act ([P.L. 119-75](https://www.govinfo.gov/content/pkg/PLAW-119publ75/html/PLAW-119publ75.htm),
3 February 2026) kept it. Canada's provinces
issue health card numbers, which changes the problem but does not remove it (see
[Canadian HLS architecture](./17-canadian-hls-architecture.md)).

So every multi-source platform decides for itself whether "John A Smith, born 1980-05-12" in
system A is "J. Smith, 05/12/1980" in system B. There are two ways to be wrong, and they are
not equally bad:

- **False positive (overlay, wrong merge)**: two people share one record. A clinician sees
  another patient's allergies or results. This is a patient-safety and privacy incident.
- **False negative (duplicate)**: one person has two records. History is fragmented, tests are
  repeated, a cross-organization query returns "not found".

Data quality at registration drives both. ONC's 2014 patient-matching report cites a study that
traced the majority of emergency-department patient-identification errors to registration, and a
Johns Hopkins improvement project that cut inpatient registration errors by more than 80% by
changing the registration process, not the algorithm.

## The Master Patient Index (MPI)

An **MPI**, or enterprise MPI (EMPI) across facilities, reconciles identity across every source.

```mermaid
flowchart TB
  A["Source A<br/>John A Smith, MRN 1001"] --> ME
  B["Source B<br/>J. Smith, MRN 88213"] --> ME
  C["Source C<br/>John Smith Jr, MRN A7"] --> ME
  ME["Match engine<br/>standardize, block, compare, score"] --> GR["Enterprise identifier<br/>with links to every source record"]
  ME --> RQ["Review queue<br/>for uncertain pairs"]
  RQ --> GR
```

The important design decision is what the "golden record" is. Make it a **derived view over
linked source records**, not a physical merge that overwrites them. Links can be undone. A
destructive merge cannot.

### Matching approaches

| Approach | How it decides | Trade-off |
| --- | --- | --- |
| **Deterministic** | Exact agreement on a fixed rule, such as last name + date of birth + last four of SSN | Simple and auditable. Any typo or format difference is a miss |
| **Probabilistic** | Field-by-field agreement weights summed to a score (the Fellegi-Sunter model, on which most commercial engines are based) | Tolerates messy data. Needs tuning and a review queue |
| **Referential** | Compare each record to a third-party reference database of identities and address histories | Finds matches across name and address changes. Adds a vendor, a cost and a data-sharing decision |
| **ML-assisted** | A model trained on reviewed pairs scores candidates | Can learn nicknames and transpositions. Needs labelled data, monitoring and explainable decisions |

### Worked example: a Fellegi-Sunter score

For each field you estimate **m**, the probability that the field agrees when two records are
the same person, and **u**, the probability that it agrees by chance when they are not. The
agreement weight is log2(m/u); the disagreement weight is log2((1−m)/(1−u)). The m and u values
below are illustrative; real ones are estimated from your own data.

| Field | m | u | Weight if agree | Weight if disagree |
| --- | --- | --- | --- | --- |
| Last name | 0.95 | 0.005 | +7.57 | −4.31 |
| First name | 0.90 | 0.01 | +6.49 | −3.31 |
| Date of birth | 0.97 | 0.0003 | +11.66 | −5.06 |
| ZIP code | 0.85 | 0.01 | +6.41 | −2.72 |
| Phone | 0.70 | 0.0001 | +12.77 | −1.74 |

Compare "John A Smith, 1980-05-12, 21201, phone ending 0142" with "J. Smith, 1980-05-12, 21201,
phone ending 7788". Last name, date of birth and ZIP agree. First name (exact comparison) and
phone disagree.

Score = 7.57 − 3.31 + 11.66 + 6.41 − 1.74 = **20.59**

With illustrative thresholds of 22 or more to link automatically and below 12 to reject, this
pair goes to **manual review**. If a comparator that treats an initial as a partial match is
added, first name stops counting against the pair and the score rises. That is how tuning works:
better comparators and better thresholds, both tested on reviewed pairs.

**A threshold alone is not enough.** Take twins, "Anna Smith" and "Ella Smith", who share
last name, birth date, ZIP and phone. The score is 7.57 − 3.31 + 11.66 + 6.41 + 12.77 =
**35.10**, far above the automatic-link threshold, because the model adds field weights as if
the fields were independent. Add a rule that overrides the score: when first names clearly
disagree (not an initial, nickname or typo) while the other fields agree strongly, send the
pair to manual review.

Three things make this workable at scale:

- **Standardize first.** Parse names, normalize dates and phone numbers, and format addresses to
  one convention. ONC's Project US@ produced a unified specification for patient addresses.
- **Block.** One million records produce about 500 billion possible pairs. Compare only records
  that share a blocking key (for example date of birth, or a phonetic code of the last name plus
  birth year), and use several keys so that one bad field does not hide a true match.
- **Measure.** Track precision (how many links are right) and recall (how many true matches you
  found) on a reviewed sample, plus duplicate rate and review-queue size over time. The Sequoia
  Project's patient-identity framework describes one organization moving its cross-organization
  match rate from 10% to over 95% mainly by fixing data and rules.

### Failure modes to design for

- **Twins and multiple births**: same surname, date of birth, address and phone.
- **Newborns** registered as "Baby Girl Smith", then renamed.
- **Placeholder values**: 1900-01-01, 000-00-0000, the clinic's own phone number. Treat known
  defaults as missing, not as agreement.
- **Household sharing**: family members share address and phone; parents and children share names.
- **Name changes and naming conventions** that do not fit first/middle/last fields.
- **Uneven error rates.** People who move often, lack stable phone numbers or have names
  that systems mangle are matched less well. Measure match quality by population group, as
  discussed in [SDOH & health equity data](./18-sdoh-health-equity.md).

## The standards that carry identity

| Standard | What it does | Notes |
| --- | --- | --- |
| **IHE PIX** | Sources send a Patient Identity Feed [ITI-8] to a cross-reference manager; consumers ask "what are this patient's other identifiers?" with PIX Query [ITI-9] | HL7v2. The classic hospital and HIE pattern |
| **IHE PDQ** | Query by demographics [ITI-21], get candidate patients | HL7v2 |
| **IHE PIXm** | FHIR version of PIX: the `$ihe-pix` operation [ITI-83] and a FHIR identity feed [ITI-104] | v3.1.0, trial implementation, on FHIR R4 |
| **IHE PDQm** | FHIR version of PDQ: Patient search [ITI-78] and Patient Demographics Match [ITI-119], which invokes `$match` | v3.2.0, trial implementation, on FHIR R4 |
| **IHE XCPD** | Patient discovery across communities | Used between QHINs in [TEFCA](./16-uscdi-tefca-labs.md) |
| **FHIR `Patient/$match`** | Post partial demographics, get scored candidates | Core FHIR operation |
| **HL7 Interoperable Digital Identity and Patient Matching IG** | US guidance on identity assurance and `$match` inputs | STU 2 (2.0.0), December 2025 |
| **HL7v2 ADT A40** | Tells downstream systems two identifiers were merged, with the retired identifier in the MRG segment | See [HL7v2](./00-hl7v2.md) |

A `$match` request is a `Parameters` resource with the candidate demographics:

```http
POST [base]/Patient/$match
Content-Type: application/fhir+json

{ "resourceType": "Parameters",
  "parameter": [
    { "name": "resource",
      "resource": { "resourceType": "Patient",
        "name": [ { "family": "Smith", "given": [ "John" ] } ],
        "birthDate": "1980-05-12",
        "address": [ { "postalCode": "21201" } ] } },
    { "name": "onlyCertainMatches", "valueBoolean": false },
    { "name": "count", "valueInteger": 5 } ] }
```

The response is a `searchset` Bundle ordered from most to least likely. Every entry carries
`search.score` between 0 and 1 and a `match-grade` extension (`certain`, `probable`, `possible`
or `certainly-not`). The operation does not specify an algorithm or minimum inputs, so two
servers can answer the same request differently. Read each partner's documentation, and never
treat a score from another organization's MPI as comparable to your own.

## Merge, link and unmerge

- **Link, do not destroy.** In FHIR, mark the losing record `active: false` and add
  `Patient.link` with type `replaced-by` pointing at the survivor (the survivor may carry
  `replaces`). Use `seealso` when two records are the same person but both stay in use.
- **Survivorship rules** decide which source wins per field (most recent address, most trusted
  source for date of birth). Record them as configuration.
- **Unmerge is the hard case.** After a wrong merge, new data has been written against the
  survivor. To split it you need provenance: which source and which encounter each item came
  from. Keep that lineage from day one.
- **Propagate.** Downstream systems learn about a merge from an HL7v2 A40 or, in FHIR R5, from
  a `$merge` operation that is still trial use at maturity level 0. R4 has no merge operation.
  Many consumers ignore merge messages, so reconcile periodically.
- **Audit and review.** Every automatic link, manual decision and unmerge is logged with who
  and why. Sample automatic links for review, not only the queue.

## Where matching happens

Resolve identity once, at ingest, and publish the enterprise identifier to every consumer
(see [governance & data contracts](../05-data-platforms/03-governance-contracts.md)). An MPI
matches identity inside one trust boundary using identifiable data.
[Tokenization](../05-data-platforms/02-rwd-rwe.md) links records across organizations without
exchanging the identifiers themselves. They solve related problems under different rules.

## Provider identity: the NPI is necessary, not sufficient

Every US provider, individual or organization, has a ten-digit **NPI (National Provider
Identifier)** issued through **NPPES**. Use it as the provider key. In FHIR it goes in
`Practitioner.identifier` or `Organization.identifier` with system
`http://hl7.org/fhir/sid/us-npi`.

But the identifier being unique does not make the data around it reliable:

- **NPPES is largely self-reported.** An HHS OIG review found provider data inaccurate in 48% of
  NPPES records, mostly addresses, and found that CMS did not verify most of it. That report is
  from 2013; the structural cause has not changed.
- **An NPI says who, not where or in what role.** Which locations a clinician practises at,
  which networks they are in and whether they accept new patients live in payer and health
  system directories. Model these with `PractitionerRole`, `Location`, `Organization` and
  `HealthcareService`, not as columns on the practitioner.
- **Directories are being rebuilt.** ONC has adopted the Da Vinci PDex Plan Net guide for payer
  directories (45 CFR 170.215), and CMS is building a
  [National Provider Directory](https://directory.cms.gov/). Treat provider directory data as
  something you verify and refresh, with a source and a date on every attribute.

## Lab

Self-contained, with synthetic data only.

1. Generate about 1,000 patients with [Synthea](https://github.com/synthetichealth/synthea).
   Make a second copy and corrupt it: swap day and month in 5% of birth dates, shorten 10% of
   first names to an initial, change 10% of phone numbers, and add twenty pairs of twins.
2. Link the two files with an open-source probabilistic linker such as
   [Splink](https://github.com/moj-analytical-services/splink). Record precision and recall
   at three thresholds.
3. Compute the score for three pairs by hand using the weight formulas above and compare with
   the tool's output.
4. Decide thresholds for automatic link, review and reject, and justify them in terms of the
   two error types.
5. Post one `$match` request to a FHIR server that supports it (HAPI FHIR documents an MDM
   module) and read the `match-grade` values.

## Design guidance

1. **Fix capture first.** Standardized entry and identity checks at registration beat a cleverer
   algorithm downstream.
2. **Weight the two errors differently.** Set thresholds so that wrong merges are rare, and
   accept a larger review queue as the price.
3. **Link, keep sources immutable, and make every merge reversible and logged.**
4. **Match once at ingest**; do not let each consumer match for itself.
5. **Use the standard interfaces** (PIX/PDQ, PIXm/PDQm, `$match`) at the edge, so the engine can
   be replaced.
6. **Use the NPI as the key and distrust the attributes**; keep role, location and network in a
   sourced, dated directory model.

## Check yourself

1. Which is the more dangerous matching error, and how should that shape your thresholds?
2. Using the weight table, what is the score if first name also agrees, and what happens to the
   pair under the illustrative thresholds?
3. Why is blocking necessary, and what is its risk?
4. What does `Patient/$match` return for each candidate, and why are scores from two servers
   not comparable?
5. Which `Patient.link` type marks a record as superseded, and what do you need in order to
   undo a wrong merge?
6. Give two reasons the NPI alone does not solve provider identity.

## Further reading

- [ONC — patient identity and patient record matching](https://healthit.gov/standards-and-technology/patient-identity-and-patient-record-matching/) · [ONC — Patient Identification and Matching Final Report (2014)](https://healthit.gov/wp-content/uploads/2017/09/patient_identification_matching_final_report.pdf)
- [HL7 FHIR R4 — `Patient/$match`](https://hl7.org/fhir/R4/patient-operation-match.html) · [Patient resource, links and merging](https://hl7.org/fhir/R4/patient.html) · [R5 `$merge` (trial use)](https://hl7.org/fhir/R5/patient-operation-merge.html)
- [IHE — PIX](https://profiles.ihe.net/ITI/TF/Volume1/ch-5.html) · [PDQ](https://profiles.ihe.net/ITI/TF/Volume1/ch-8.html) · [PIXm](https://profiles.ihe.net/ITI/PIXm/) · [PDQm](https://profiles.ihe.net/ITI/PDQm/)
- [HL7 — Interoperable Digital Identity and Patient Matching IG](https://hl7.org/fhir/us/identity-matching/) · [The Sequoia Project — framework for cross-organizational patient identity management](https://sequoiaproject.org/patient-matching/)
- [NPPES — NPI registry](https://nppes.cms.hhs.gov/) · [HHS OIG — accuracy of NPPES and PECOS provider data](https://oig.hhs.gov/reports/all/2013/improvements-are-needed-to-ensure-provider-enumeration-and-medicare-enrollment-data-are-accurate-complete-and-consistent/) · [CMS — National Provider Directory](https://directory.cms.gov/)
- [MGMA and others — letter on the Section 510 patient identifier rider (May 2025)](https://www.mgma.com/advocacy-letters/may-2-2025-mgma-urges-congress-to-repeal-section-510-in-the-labor-hhs-appropriations-bill-regarding-patient-id)
- [RWD/RWE tokenization](../05-data-platforms/02-rwd-rwe.md) · [Failure-mode case studies](../10-sa-craft/05-failure-mode-case-studies.md) — case 5 covers measured wrong-patient orders and the limits of matching
