# HIPAA

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Decide whether an organisation is a covered entity, a business associate, or outside HIPAA altogether.
- State what PHI is and list the 18 Safe Harbor identifiers exactly as the regulation defines them.
- Map the Privacy, Security and Breach Notification Rules to the technical controls an SA designs, and tell a *required* specification from an *addressable* one.
- Work through a breach scenario: is it reportable, who notifies whom, and by when.
- Apply the cloud shared-responsibility model to a HIPAA workload.

## What HIPAA is, and who it regulates

The Health Insurance Portability and Accountability Act (1996), as amended by the HITECH Act (2009), sets the US federal baseline for protecting individually identifiable health information. The rules live in 45 CFR Parts 160 and 164. HIPAA regulates **entities, not data**: the same blood-pressure reading is PHI in a hospital's EHR and is not PHI in a consumer fitness app. So the first question on any engagement is the entity-status test (definitions in 45 CFR 160.103).

| The organisation is… | HIPAA status | What follows |
| --- | --- | --- |
| A health plan (insurer, employer group health plan, Medicare, Medicaid) | Covered entity | All three rules apply directly |
| A health care clearinghouse | Covered entity | All three rules apply directly |
| A provider that sends any health information electronically in a HIPAA standard transaction (claims, eligibility checks) | Covered entity | All three rules apply directly |
| A vendor that creates, receives, maintains or transmits PHI *on behalf of* one of the above (cloud host, SaaS, analytics, billing) | Business associate | Security Rule and breach duties apply directly; it may use and disclose PHI only as its BAA allows |
| A subcontractor of that vendor that handles the same PHI | Business associate | Same, with a BAA to the vendor above it |
| A consumer health or wellness app the user installs themselves, with no covered entity behind it | Not regulated by HIPAA | FTC Health Breach Notification Rule and state law instead — see the [compliance decision guide](06-compliance-decision-guide.md) |

Two details catch teams out. A provider that never bills electronically (a cash-only practice) is not a covered entity. And employment records a hospital holds *as an employer* are excluded from the definition of PHI.

If you build software for US providers or payers, you are almost certainly a business associate. HIPAA is then the layer on which [HITRUST](01-hitrust.md), SOC 2 and customer security questionnaires are built.

## The three HIPAA rules

```mermaid
flowchart TB
  HIPAA["HIPAA"] --> PR["Privacy Rule<br/>Who may use and disclose PHI<br/>and for what purpose"]
  HIPAA --> SR["Security Rule<br/>Administrative, physical and<br/>technical safeguards for ePHI"]
  HIPAA --> BNR["Breach Notification Rule<br/>Who must be told when<br/>unsecured PHI is compromised"]
```

### Privacy Rule (45 CFR Part 164, Subpart E)

**Protected Health Information (PHI)** is individually identifiable health information held or transmitted by a covered entity or business associate in any form: electronic, paper or spoken. It covers a person's health condition, the care they received, and payment for that care.

The rule governs *use and disclosure*. Four parts matter most to an architect:

- **Treatment, payment and health care operations (TPO).** PHI may be used and disclosed for these without the patient's written authorisation. Most other purposes (marketing, most research, sale of data) need an authorisation or a specific exception.
- **Minimum necessary** (§164.502(b)). Limit uses, disclosures and requests to the PHI the purpose needs. The exceptions include disclosures to, and requests by, a provider for treatment, disclosures to the patient, uses under an authorisation and uses required by law. The treatment exception does not give your own workforce, clinicians included, open access: internal use still needs role-based limits (§164.514(d)(2)). This is the regulatory basis for column-level access, purpose-scoped views and field filtering in APIs.
- **Business associate agreements** (§164.502(e), §164.504(e)). A covered entity may hand PHI to a vendor only after obtaining written assurances, the BAA. A business associate must do the same with its own subcontractors.
- **Individual right of access** (§164.524). A person may inspect and get a copy of their PHI in the designated record set. Today the covered entity must act within 30 days, with one 30-day extension. A final rule published on 19 November 2026 shortens this to 15 calendar days (one 30-day extension stays) and adds definitions of "electronic health record" and "personal health application". It takes effect on 19 January 2027 and regulated entities must comply by 19 July 2027. Design the export path now: a patient-facing FHIR API ([SMART on FHIR](../02-interoperability/05-smart-on-fhir.md)) answers an access request in seconds, a manual records-office process does not.

### Security Rule (45 CFR Part 164, Subpart C)

The Security Rule requires administrative, physical and technical safeguards for **electronic PHI (ePHI)**. Each standard has implementation specifications marked **Required** or **Addressable** (§164.306(d)). Addressable does not mean optional. You must assess whether the specification is reasonable and appropriate; if it is, implement it; if it is not, document why and implement an equivalent alternative where one is reasonable.

The technical safeguards (§164.312):

| Standard | Implementation specification | Status | In practice |
| --- | --- | --- | --- |
| Access control | Unique user identification | Required | One identity per person, no shared accounts |
| Access control | Emergency access procedure | Required | Documented break-glass path with alerting |
| Access control | Automatic logoff | Addressable | Session and idle timeouts |
| Access control | Encryption and decryption (at rest) | Addressable | KMS-managed keys on every store |
| Audit controls | (standard only) | Required | Record and examine activity in systems holding ePHI |
| Integrity | Mechanism to authenticate ePHI | Addressable | Checksums, object versioning, signed records |
| Person or entity authentication | (standard only) | Required | Verify identity; MFA for anything remote or privileged |
| Transmission security | Integrity controls | Addressable | TLS record integrity, message signing |
| Transmission security | Encryption (in transit) | Addressable | TLS 1.2 or later on every hop |

Treat every addressable row as mandatory in a cloud design. A reviewer is unlikely to accept a documented argument that encrypting a managed database was "not reasonable", and encryption decides whether an incident is a reportable breach (next section). The administrative requirement the rest depends on is the **risk analysis** (§164.308(a)(1)(ii)(A), Required): an accurate, documented assessment of risks to all ePHI you hold. Your architecture decision records and threat model are inputs to it.

### Breach Notification Rule (45 CFR Part 164, Subpart D)

A **breach** is an acquisition, access, use or disclosure of PHI that the Privacy Rule does not permit and that compromises its security or privacy. An impermissible use or disclosure is *presumed* to be a breach unless a documented risk assessment shows a low probability of compromise, weighing at least four factors (§164.402): the nature and extent of the PHI, who received it, whether it was actually acquired or viewed, and how far the risk was mitigated.

The notification duties apply only to **unsecured PHI**. PHI is secured when it has been encrypted or destroyed in line with HHS guidance, and the decryption key was not also compromised. The guidance points to NIST SP 800-111 for data at rest, NIST SP 800-52, 800-77 or 800-113 (or other FIPS 140-2 validated processes) for data in motion, and says keys should be kept apart from the data they protect.

| Who notifies | Whom | Deadline | Source |
| --- | --- | --- | --- |
| Business associate | The covered entity, identifying each affected individual | Without unreasonable delay, at most 60 calendar days after discovery | §164.410 |
| Covered entity | Each affected individual, in plain language | Without unreasonable delay, at most 60 calendar days after discovery | §164.404 |
| Covered entity | HHS, when the breach involves 500 or more individuals | At the same time as the individual notices | §164.408(b) |
| Covered entity | HHS, when fewer than 500 individuals | Logged, then reported within 60 days after the end of the calendar year | §164.408(c) |
| Covered entity | Prominent media outlets, when more than 500 residents of one state or jurisdiction are affected | Without unreasonable delay, at most 60 calendar days after discovery | §164.406 |

"Discovery" is the first day the breach is known, or would have been known with reasonable diligence, to anyone in the workforce or to an agent. Sixty days is an outer limit, not a target, and most BAAs set a much shorter contractual deadline for the business associate.

### Enforcement and penalties

The HHS Office for Civil Rights (OCR) enforces the three rules, starting from complaints, breach reports and compliance reviews. Outcomes range from corrective action to a settlement or a civil money penalty. Penalties are tiered by culpability (45 CFR 160.404): the organisation did not know; reasonable cause; willful neglect corrected within 30 days; willful neglect not corrected. The amounts are per violation, capped per calendar year for identical violations and adjusted for inflation, so look up the current figures. State attorneys general can also bring civil actions under HIPAA. Business associates are directly liable for their Security Rule and breach duties.

Some violations are crimes, prosecuted by the Department of Justice. Knowingly obtaining or disclosing individually identifiable health information in violation of the law carries up to $50,000 and one year in prison, up to $100,000 and five years under false pretenses, and up to $250,000 and ten years with intent to sell or use it for commercial advantage, personal gain or malicious harm (42 U.S.C. 1320d-6).

## Worked example: an exposed export bucket

A care-management SaaS vendor (a business associate) finds on 3 March that a storage bucket holding nightly exports was readable from the internet for 11 days. The exports cover 12,400 patients of one hospital customer, 9,800 of them living in one state.

| Question | Case A | Case B |
| --- | --- | --- |
| How was the export protected? | Each file encrypted by the application before upload; the key sits in a separate KMS account that was not exposed | Plaintext CSV; the bucket has provider-managed encryption at rest |
| What could an outsider read? | Ciphertext only | Plaintext, because the storage service decrypts transparently for any request it allows |
| Is it unsecured PHI? | No | Yes |
| Notification duty | None under Subpart D. Still a security incident: document it and the risk assessment | Full chain below |

Case B timeline: the vendor must notify the hospital by 2 May at the latest (60 calendar days from 3 March); a typical BAA would require it within days. The hospital must notify all 12,400 individuals within 60 days of its own discovery, notify HHS at the same time (500 or more individuals), and notify media in the state where 9,800 residents were affected (more than 500).

The lesson for design: encryption at rest that the service applies and removes transparently protects against a stolen disk, not against a request the access policy allows. What changes the breach outcome is either blocking the access (bucket policy, private networking) or encrypting with a key the exposed path cannot use.

## What is PHI: the 18 Safe Harbor identifiers

Under the **Safe Harbor** method (§164.514(b)(2)), data stops being PHI when all 18 identifiers of the individual, and of their relatives, employers and household members, are removed:

1. Names
2. All geographic subdivisions smaller than a state (street address, city, county, precinct, ZIP code). The first three ZIP digits may stay if the area formed by all ZIP codes sharing them has more than 20,000 people; otherwise they become 000
3. All elements of dates (except year) directly related to an individual: birth, admission, discharge and death dates. This applies to everyone, whatever their age
4. Telephone numbers
5. Fax numbers
6. Email addresses
7. Social Security numbers
8. Medical record numbers
9. Health plan beneficiary numbers
10. Account numbers
11. Certificate and licence numbers
12. Vehicle identifiers and serial numbers, including licence plates
13. Device identifiers and serial numbers
14. Web URLs
15. IP addresses
16. Biometric identifiers, including finger and voice prints
17. Full-face photographs and comparable images
18. Any other unique identifying number, characteristic or code, except a re-identification code permitted by §164.514(c) (not derived from information about the person, and with the mechanism kept secret)

Two further conditions. Under identifier 3, all ages over 89, and any date element (including year) that reveals such an age, must be removed or grouped into a single "90 or older" category. And the covered entity must have **no actual knowledge** that the remaining information could identify a person.

**Expert Determination** (§164.514(b)(1)) is the alternative: a qualified statistician documents that the re-identification risk is very small. A **limited data set** is a third, intermediate option that keeps dates and some geography under a data use agreement. Both are covered in [De-identification and consent](04-deidentification-consent.md).

## The cloud shared-responsibility model in HIPAA context

AWS, Google Cloud and Azure will each sign a BAA, which makes them your business associate for the services on their HIPAA-eligible lists. The BAA does not cover your configuration.

```mermaid
flowchart TB
  subgraph Cloud["Cloud provider (covered by BAA)"]
    Infra["Physical data centres<br/>Hypervisor and host OS<br/>Network fabric<br/>Managed service runtime"]
  end
  subgraph You["Your team (YOUR HIPAA obligation)"]
    IaC["IaC configuration<br/>(bucket policies, VPC rules, encryption flags)"]
    App["Application logic<br/>(access control, session management)"]
    Users["Your users and admin accounts<br/>(IAM, MFA, privilege review)"]
  end
  Cloud --> You
```

A publicly readable bucket of ePHI is **your** breach. Every IaC module should enforce the baseline rather than leave it to each team. For an S3 bucket in Terraform:

```hcl
resource "aws_s3_bucket_public_access_block" "phi" {
  bucket                  = aws_s3_bucket.phi.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "phi" {
  bucket = aws_s3_bucket.phi.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.phi.arn
    }
    bucket_key_enabled = true
  }
}
```

The same pattern applies elsewhere: databases encrypted with no public endpoint, Kubernetes API servers with RBAC and no anonymous access, and audit logging (CloudTrail, Cloud Audit Logs, Azure Monitor) enabled in every region.

**Default logging does not record who read PHI.** Turn on data-access logging for every PHI store and test that a read appears. In AWS, CloudTrail skips S3 object reads until you add data events. In Google Cloud, Data Access audit logs are off by default except for BigQuery. In Azure, resource logs are collected only after you add a diagnostic setting. Without these you cannot say who opened an exposed bucket.

**How long to keep audit logs.** The audit-controls standard (§164.312(b)) sets no retention period. The six-year rule (§164.316(b)(2)(i)) covers policies, procedures and the documentation the Security Rule requires. Keeping access logs for six years is a widely used convention, not a regulatory number. It is a defensible one, because breach investigations reach back years and state law or a customer contract may demand it. Decide it in the risk analysis and write it down.

## The BAA surface

Every vendor that creates, receives, maintains or transmits ePHI for you is a business associate and needs a BAA first. Each third-party service you add to the architecture can widen that surface, so design to keep raw ePHI in as few services as possible:

- **Logging and observability.** Keep PHI out of application logs. Send scrubbed telemetry to the SIEM or APM vendor, and keep PHI-bearing audit logs in cloud-native services already under your cloud BAA.
- **AI and ML.** Do not send PHI to a model API whose provider has not signed a BAA covering that specific service. Otherwise use de-identified or synthetic data.
- **Eligible services.** Not every service from a BAA-signing cloud is in scope. Check the provider's current HIPAA-eligible list before choosing a managed service, and re-check when a service is new or in preview.

## Rulemaking status (as of December 2026)

| Rule | Status | Where to re-check |
| --- | --- | --- |
| Privacy Rule: coordinated care and individual engagement | Final rule published 19 Nov 2026 (91 FR 74848). Effective 19 Jan 2027, compliance by 19 July 2027. Besides the 15-day access deadline it changes access fees, clarifies disclosures for care coordination and case management, and drops the signed acknowledgment of the privacy notice | Federal Register document 2026-23429 |
| Security Rule: cybersecurity proposal | Proposed 6 Jan 2025 (90 FR 898); not final. It would remove the required/addressable distinction and make controls such as encryption and multi-factor authentication explicit requirements. HHS's regulatory agenda lists final action for July 2027 as a long-term action | Unified Agenda, RIN 0945-AA22 |
| 2024 Privacy Rule on reproductive health care | Mostly vacated by a federal district court on 18 June 2025; the Part 2-related notice provisions survived | Preamble of the Nov 2026 final rule |

Design to the proposed Security Rule controls anyway. They match what HITRUST, cyber insurers and enterprise customers already ask for.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise.

**Exercise: classify and respond.** A telehealth startup offers video visits billed to insurers, a symptom-checker app with no login, and a de-identified analytics feed sold to a research partner.

1. For each of the three products, state the HIPAA status of the startup and name the definition you relied on.
2. The analytics feed contains 5-digit ZIP, visit date, age in years and diagnosis code. List every Safe Harbor identifier still present and the smallest change that fixes each.
3. An engineer's laptop with a local copy of 700 visit records is stolen. The disk was encrypted and the laptop was powered off. Write the two-sentence risk-assessment conclusion. Then repeat it for a laptop that was unlocked and unencrypted, and list who must be notified and by when.

Expected result for step 2: ZIP (keep three digits only where the population test passes), visit date (keep the year only), and ages over 89 (group as 90 or older).

## Design guidance

- **Run the entity-status test first.** It decides whether HIPAA, the FTC rule, or only state law applies, and therefore what a breach costs.
- **Encrypt so that it changes the breach outcome.** Use customer-managed keys held apart from the data, and add application-level encryption for exports and backups that leave the primary store.
- **Treat addressable as required**, and record the decision in the risk analysis.
- **Build the access-request path as a product feature.** A 15-day deadline from July 2027 leaves little room for manual retrieval across systems.
- **Negotiate breach-notice timing in the BAA.** The regulation allows a business associate up to 60 days; your covered-entity customers will not.
- **Keep the BAA surface small and listed.** Maintain an inventory of every service that touches ePHI and the agreement that covers it.
- **Trade-off:** application-level encryption and tight minimum-necessary views add key-management work and slow down analytics teams. The return is a smaller reportable blast radius. Decide per data store, not globally.

## Check yourself

1. A cash-only clinic that never bills an insurer electronically asks whether it is a covered entity. What is the test?
2. Your application logs include a patient's name and visit date. Is this ePHI, and which Safe Harbor identifiers are present?
3. Automatic logoff is "addressable". What three things must you do before deciding not to implement it?
4. A breach of unsecured PHI affects 480 people in one state. Who must be notified, and when is HHS told?
5. Why can a publicly readable bucket with encryption at rest still be a reportable breach?
6. Which citation supports six-year retention, and what does it actually cover?
7. From what date must a covered entity answer an access request within 15 calendar days?

## Further reading

- [45 CFR Part 164 (eCFR) — Security, Privacy and Breach Notification Rules](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164)
- [45 CFR 164.514 — de-identification, minimum necessary, limited data set](https://www.ecfr.gov/current/title-45/section-164.514)
- [45 CFR 164.312 — technical safeguards](https://www.ecfr.gov/current/title-45/section-164.312)
- [45 CFR 160.404 — civil money penalty tiers](https://www.ecfr.gov/current/title-45/section-160.404) · [42 U.S.C. 1320d-6 — criminal penalties](https://www.law.cornell.edu/uscode/text/42/1320d-6)
- [AWS CloudTrail: logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [HHS: guidance to render unsecured PHI unusable, unreadable or indecipherable](https://www.hhs.gov/hipaa/for-professionals/breach-notification/guidance/index.html)
- [Federal Register: HIPAA Privacy Rule final rule, 19 Nov 2026](https://www.federalregister.gov/documents/2026/11/19/2026-23429/hipaa-privacy-rule-changes-to-support-coordinated-care-and-individual-engagement-and-reduce)
- [Federal Register: HIPAA Security Rule proposed rule, 6 Jan 2025](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information)
- [NIST SP 800-66 Rev. 2: Implementing the HIPAA Security Rule](https://csrc.nist.gov/pubs/sp/800/66/r2/final)
- [AWS: Architecting for HIPAA Security and Compliance](https://docs.aws.amazon.com/whitepapers/latest/architecting-hipaa-security-and-compliance-on-aws/architecting-hipaa-security-and-compliance-on-aws.html) and [HIPAA-eligible services](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)
- [Google Cloud: HIPAA compliance](https://cloud.google.com/security/compliance/hipaa) and [Azure: HIPAA offering](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-hipaa-us)
