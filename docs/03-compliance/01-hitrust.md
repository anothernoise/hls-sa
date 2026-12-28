# HITRUST

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain what HITRUST is and how it relates to HIPAA, SOC 2, and ISO 27001.
- Distinguish the three HITRUST assessment types (e1, i1, r2) and when each fits.
- Explain how an r2 assessment is scored across five maturity levels, and compute a requirement score.
- Describe what an SA does to prepare a system for HITRUST certification, and what certification costs to keep.

## What HITRUST is

HITRUST is a private organization that maintains the **HITRUST CSF (Common Security Framework)** — a certifiable, prescriptive control framework that harmonizes more than 60 other standards and regulations (HIPAA, NIST SP 800-53, ISO/IEC 27001, PCI DSS, GDPR and others) into a single, auditable set of requirements. As of December 2026 the published version is **CSF v11.9**. Check the framework page when you scope, and confirm with your assessor which CSF version the assessment will use.

Four terms recur. A **requirement statement** is the unit you are assessed on. **MyCSF** is HITRUST's SaaS platform where the assessment object lives, evidence is linked and scores are entered. An **Authorized External Assessor** firm tests your controls and submits a *validated assessment*. HITRUST then performs its own quality review and issues the certification, which is why the result is described as centrally assured.

The key distinction from [HIPAA](./00-hipaa.md): HIPAA is a law that tells you *what* outcomes to achieve but is deliberately vague about *how*. HITRUST is a **prescriptive framework with a third-party certification** that tells you exactly which controls to implement and proves to customers that you did. For a B2B HLS vendor, "we are HITRUST certified" is often a precondition for selling to a health system — it short-circuits the customer's own lengthy security review.

**HITRUST certification is not HIPAA compliance.** HHS [does not endorse or recognise private certifications](https://www.hhs.gov/hipaa/for-professionals/faq/are-we-required-to-certify-our-organizations-compliance-with-the-standards/index.html) for the Security Rule, and a certificate does not remove any legal obligation. Never tell a customer that it settles HIPAA.

```mermaid
flowchart TB
  HIPAA["HIPAA (law)<br/>'protect PHI'"] --> HITRUST
  NIST["NIST 800-53"] --> HITRUST
  ISO["ISO 27001"] --> HITRUST
  GDPR["GDPR"] --> HITRUST
  HITRUST["HITRUST CSF<br/>(harmonized, prescriptive,<br/>certifiable control set)"] --> Cert["Third-party certification<br/>(trust signal to customers)"]
```

## The three assessment types

HITRUST v11 offers a tiered ("threat-adaptive") portfolio so you can match assessment rigor to risk. The same CSF controls underlie all three; the depth and number of requirements differ.

| Assessment | Rigor | Requirements | Validity | Typical use |
| --- | --- | --- | --- | --- |
| **e1** | Foundational cyber hygiene | 44 requirement statements (CSF v11.9; 43 in v11.8) | 1 year | Low-risk systems; entry point; startups proving baseline hygiene |
| **i1** | Leading security practices | 182 requirement statements, a fixed set | 1 year, with a lighter "rapid recertification" in year two covering about 60 core controls | Moderate-risk systems; a solid mid-tier certification |
| **r2** | Risk-based, tailored | No fixed count: the set is generated from your risk factors (data sensitivity, regulatory obligations, system complexity) and scope | 2 years, with an **interim assessment** after one year and a full reassessment at the end | High-risk systems handling large PHI volumes; the highest assurance level |

A common path: start with **e1** to establish baseline hygiene, graduate to **i1**, then pursue **r2** as the business and risk profile grow. Many health-system customers will accept i1 for moderate-risk vendors and require r2 for those handling large PHI volumes.

The r2 interim assessment is easy to forget in a plan. It is a real checkpoint at the one-year mark: if the controls have slipped, the certification is at risk. Budget assessor time and evidence collection for it in year one, not only for the initial assessment.

### The AI security add-on

HITRUST also offers an **AI Security Assessment and Certification**. It is not a fourth tier: it adds up to 44 AI-specific requirements, tailored to the system, to an e1, i1 or r2 assessment (the certification is labelled ai1 with e1 or i1, and ai2 with r2), and its validity follows the underlying assessment. It is aimed at providers of AI applications and AI platforms, not at organisations that only use AI. Expect customers to ask about it when your product puts a model or an LLM in front of PHI. It covers the security of the AI system, not clinical performance or fairness.

## How r2 is scored: control maturity

e1 and i1 score one thing per requirement: is the control **implemented**? r2 scores each requirement statement on up to five maturity levels, which changes how you prepare.

| Maturity level | Question it answers | Weight in an r2 score |
| --- | --- | --- |
| Policy | Is there a written, approved rule that covers the requirement? | 15% |
| Procedure | Is there a documented way to carry it out? | 20% |
| Implemented | Is it actually operating across the scope? | 40% |
| Measured | Do you monitor whether it keeps operating? | 10% |
| Managed | Do you act on what the measurements show? | 15% |

Each level is rated on a five-step scale (non-compliant 0%, somewhat 25%, partially 50%, mostly 75%, fully 100%), judged on how completely the requirement's elements are covered and how much of the scope is covered. The requirement's score is the weighted sum.

**Worked example.** A requirement on quarterly access reviews: the policy is complete (100%); the procedure exists but omits service accounts (75%); reviews ran in three of the four in-scope systems (75%); a dashboard tracks completion but nobody is assigned to check it (25%); no follow-up process exists (0%).

`0.15 × 100 + 0.20 × 75 + 0.40 × 75 + 0.10 × 25 + 0.15 × 0 = 62.5`

Two lessons. Implementation carries the most weight, so an undocumented but well-run control scores better than a documented one that is not operating. And policy plus procedure are 35% of the score, so a team with strong engineering and thin documentation loses a third of the points before testing starts.

Certification depends on the **average score in each of the 19 assessment domains**, not on single requirements. Assessor guidance summarising HITRUST's rubric gives the pass mark as 62 per domain for r2 and 83 for e1 and i1, with corrective action plans required for low-scoring requirements. Weights, scale and thresholds are set in HITRUST's *Control Maturity Scoring Rubric* and *Assessment Handbook* (see further reading); confirm them there for the CSF version you are assessed under, because HITRUST revises them.

## How HITRUST relates to SOC 2 and ISO 27001

- **SOC 2** is an attestation (a CPA firm's opinion) against flexible Trust Services Criteria — you largely define your own controls. **HITRUST** is a certification against a *fixed, prescriptive* control set. HITRUST is generally considered more rigorous and more healthcare-specific; SOC 2 is more general-purpose.
- **ISO 27001** certifies an information security *management system* (the process). HITRUST certifies the *controls themselves* against a healthcare-tuned baseline.
- HITRUST CSF maps to all of these, so a HITRUST assessment can be leveraged to support SOC 2 and ISO efforts ("assess once, report many").

## What an SA does to prepare for HITRUST

HITRUST certification is mostly an organizational and operational effort, but the architecture must *enable* the controls. As the SA, design the system so the controls are achievable and evidenceable:

- **Inventory and data flow** — maintain an accurate inventory of where PHI lives and how it flows. HITRUST assessors will ask; an out-of-date architecture diagram fails the assessment. (This is where your [C4 diagrams](../01-foundations/02-c4-and-adrs.md) earn their keep.)
- **Access control** — role-based access, MFA, least privilege, automatic session timeout — designed in, not bolted on.
- **Encryption** — at rest and in transit, with documented key management.
- **Audit logging** — comprehensive, immutable, retained per policy; assessors sample access logs.
- **Configuration management** — IaC so that the security configuration of every resource is declared, reviewed, and reproducible. Manual console changes are an audit liability.
- **Vulnerability management** — scanning, patching cadence, and documented remediation.
- **Incident response** — a tested runbook, not a document nobody has read.

The architectural pattern that makes HITRUST tractable: **policy-as-code + IaC + centralized logging**. If your controls are codified (e.g., a Terraform module that always enforces encryption and blocks public access), you can *prove* they are applied uniformly — which is exactly what an assessor wants to see.

### Inheritance

You do not test what your cloud provider already had certified. Through HITRUST's Shared Responsibility and Inheritance Program, an assessment can **inherit** controls from a provider's HITRUST-certified services, or from another of your own validated assessments. Each participating provider publishes a **Shared Responsibility Matrix (SRM)** that marks, requirement by requirement, what is inheritable. HITRUST says organisations can inherit as much as 70% to 85% of requirements from participating cloud providers; the real figure depends on how much of your stack is managed services that are in the provider's certified scope. Inheritance covers the provider's side only. Your configuration of those services is still tested.

## Timeline and cost

Plan backwards from the date a customer needs the certificate. The Assessment Handbook (v1.2) sets hard floors:

| Rule | Effect on the plan |
| --- | --- |
| Policies and procedures must be in place for at least 60 days before the assessor considers them (criterion 11.2.10) | Write and approve them first |
| A control, new or remediated, must operate for at least 90 days before it is tested (11.2.8). A service provider's control already running that long does not restart the clock (11.2.9) | A gap fixed today cannot be tested for three months |
| Validated-assessment fieldwork lasts at most 90 days | Book the assessor early and have evidence ready |
| HITRUST reviews the submission before it issues the certification | Do not promise the certificate for the day fieldwork ends |
| For r2, the interim assessment is submitted in the 90 days before the one-year anniversary | Budget it in year one |
| If the renewal will be late, a [bridge assessment](https://hitrustalliance.net/advisories/haa-2020-004-hitrust-csf-bridge-assessments) can give a 90-day bridge certificate | A fallback with eligibility conditions and a submission window. The 90 days come out of the next certification's validity |

**Cost** has four lines: HITRUST's own fees (MyCSF and report fees), the external assessor, your team's time, and remediation. The last is the hardest to predict. As a rough guide only, one audit vendor's published estimates ([Thoropass, June 2025](https://www.thoropass.com/blog/hitrust-audit-cost-a-guide)) are:

| Assessment | Estimated cost (US$) | Estimated duration |
| --- | --- | --- |
| e1 | 20,000 to 70,000 | 1 to 3 months |
| i1 | 60,000 to 200,000 | 4 to 9 months |
| r2 | 150,000 to over 1,000,000 | 6 to 18 months or more |

Get written quotes for your scope. Then budget for keeping it: e1 and i1 are reassessed every year (i1 can use rapid recertification in year two), r2 has an interim in year one and a full reassessment after two years, and evidence collection never stops.

## Lab

The lab for this chapter is the [HITRUST evidence pack lab](./08-hitrust-evidence-lab.md): a control-mapping worksheet, how to classify inherited and self-evidenced controls under the cloud shared-responsibility model, and how to assemble an assessor-ready evidence pack. It is a paper exercise you can complete without a cloud account.

## Design guidance

- **Scope narrowly and explicitly.** The assessment covers the systems you declare. A small, well-bounded PHI environment is cheaper to certify and to keep certified than "the whole company".
- **Pick the assessment your customers will accept**, then confirm it in writing with the two or three largest. Do not assume r2.
- **Choose certified, in-scope cloud services** for anything touching PHI, so the SRM works in your favour.
- **Keep the HIPAA risk analysis as a separate deliverable.** HITRUST evidence can feed it but does not replace it ([HIPAA](./00-hipaa.md)).
- **Write policy and procedure as you build.** For r2 they are 35% of every score.
- **Automate evidence from day one** ([evidence pack lab](./08-hitrust-evidence-lab.md)). Operating evidence cannot be created retroactively.
- **Trade-off:** r2 gives the strongest signal but costs the most to obtain and to maintain (interim assessment, two-year cycle, measured and managed levels). i1 is fixed-scope and faster, but some customers will not accept it for high-volume PHI.

## Check yourself

1. A health system asks your startup for proof of security before buying. Why might HITRUST certification be more useful here than simply asserting HIPAA compliance?
2. Your company handles a small volume of PHI and needs a certification quickly to close a deal. Which HITRUST assessment type is the right starting point?
3. How does designing your infrastructure as code (IaC) make a HITRUST r2 assessment easier to pass?
4. An r2 requirement is rated policy 100%, procedure 50%, implemented 75%, measured 0%, managed 0%. What is its score?
5. What happens one year into an r2 certification, and why does it belong in the project plan?
6. What is a Shared Responsibility Matrix used for, and what does inheritance not cover?

## Further reading

- [HITRUST framework (current CSF version and downloads)](https://hitrustalliance.net/hitrust-framework)
- HITRUST assessments: [e1](https://hitrustalliance.net/assessments-and-certifications/e1) · [i1](https://hitrustalliance.net/assessments-and-certifications/i1) · [r2](https://hitrustalliance.net/assessments-and-certifications/r2)
- [HITRUST Control Maturity Scoring Rubrics (PDF)](https://hitrustalliance.net/hubfs/HITRUST-CSF-Control-Maturity-Scoring-Rubrics.pdf) · [HITRUST Assessment Handbook v1.2 (PDF)](https://hitrustalliance.net/hubfs/Website/PDF%20Downloads/Final%20-%20HITRUST%20Assessment%20Handbook%20v1.2.pdf)
- [HITRUST AI Security Assessment](https://hitrustalliance.net/help/ai-sec-assessment) · [CSF v11.9 advisory (HAA 2026-005)](https://hitrustalliance.net/advisories/haa-2026-005-csf-version-11.9.0-release)
- [HITRUST Shared Responsibility and Inheritance Program](https://hitrustalliance.net/shared-responsibility-and-inheritance-program)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
