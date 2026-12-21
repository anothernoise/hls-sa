# HITRUST evidence pack lab

> _Last reviewed: 2026-12-21 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Build a control-mapping worksheet from a HITRUST requirement statement to your implementation and evidence, per maturity level.
- Classify a requirement as inherited, shared or your own under the cloud shared-responsibility model, using the provider's Shared Responsibility Matrix.
- Automate operating-evidence collection so the evidence exists for the whole assessment period, including the r2 interim assessment.
- Assemble an evidence pack an assessor can review without a round of follow-up questions.

## From "what HITRUST is" to "what you hand the assessor"

[HITRUST](./01-hitrust.md) explains the CSF, the three assessments, maturity scoring and inheritance. This chapter is the mechanics: the worksheet and evidence pack an SA builds so the team is not scrambling in the final weeks. It is a paper-and-CLI lab. You do not need MyCSF access to do it, but the artefacts are shaped to load into MyCSF, the HITRUST platform where requirement statements are scored and evidence is linked.

```mermaid
flowchart TB
  Req["Requirement statements<br/>(generated in MyCSF for your scope)"] --> Map["Control-mapping worksheet"]
  Map --> Classify["Classify each one:<br/>inherited, shared or own"]
  Classify --> Collect["Collect evidence continuously,<br/>per maturity level"]
  Collect --> Pack["Evidence pack with index"]
  Pack --> Gap["Gap list with owners and dates"]
```

## Step 1 — the control-mapping worksheet

The unit of assessment is the **requirement statement**. Your set depends on the assessment: fixed for e1 and i1, generated from your risk factors and scope for r2. Export the list from MyCSF (or from your assessor's readiness workbook) and use HITRUST's own identifiers. Do not invent a numbering scheme, because the assessor will have to translate it back.

Map every statement to one row before you think about evidence:

| Requirement statement | Assessment domain | Systems in scope | Implementation | Classification | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| ID and text as shown in MyCSF (paraphrased here: unique IDs and role-based access for systems holding covered information) | Access Control | FHIR data store, analytics warehouse | SSO through the identity provider; role-based IAM policies in Terraform | Own | Platform team | Implemented |
| Paraphrased: audit logs record access to covered information and are retained per policy | Audit Logging & Monitoring | All PHI-touching services | Cloud audit trail to a central, write-once log archive | Shared | Security team | Implemented |
| Paraphrased: configuration changes are reviewed and tracked | Configuration Management | Cloud infrastructure | IaC with pull-request review and pipeline deploys only | Own | Platform team | Implemented |
| Paraphrased: physical access to facilities is controlled | Physical & Environmental Security | Cloud data centres | Provider control | Inherited | Compliance lead | Inheritance requested |

The worksheet turns "we think we are compliant" into "this is what satisfies each requirement and who owns it". It surfaces gaps while there is still time to fix them.

## Step 2 — evidence per maturity level

For e1 and i1, assessors score **implementation** only. For r2, each requirement statement is scored on up to five levels, and each level needs its own kind of evidence. Add these columns to the worksheet for r2:

| Level | What the assessor wants | Example for quarterly access reviews |
| --- | --- | --- |
| Policy | An approved, dated document that states the rule and covers every element of the requirement | Access-control policy, section on periodic review, with approval record |
| Procedure | A documented how-to that someone could follow | Runbook: who runs the review, from which report, how removals are ticketed |
| Implemented | Proof the control operated across the scope and the period, tested on a sample | Four quarterly review exports with sign-off; sampled removals traced to tickets |
| Measured | A metric or independent check that tells you whether it keeps operating | Dashboard of review completion per system, reviewed monthly by a named role |
| Managed | Proof that you act when the measure shows a problem | Ticket and outcome from the quarter when one system's review was late |

Two distinctions prevent most rework:

- **Design evidence versus operating evidence.** A policy shows the control was designed. A year of review exports shows it operated. Assessors sample across the period, so operating evidence must exist continuously. It cannot be generated the week before fieldwork.
- **Scope coverage.** A control that operates on three of four in-scope systems is not fully implemented. The worksheet's "systems in scope" column is what the sample is drawn from, so keep it accurate against your [C4 diagrams](../01-foundations/02-c4-and-adrs.md).

## Step 3 — automate operating evidence

The fix for missing history is automation. A scheduled job that exports configuration and review state into a write-once evidence store means nobody reconstructs a year from memory. A minimal AWS collector:

```bash
#!/usr/bin/env bash
# Monthly evidence snapshot. Run from CI with a read-only role.
set -euo pipefail
STAMP=$(date -u +%Y-%m-%d)
OUT="evidence/${STAMP}"
mkdir -p "${OUT}"

# Access control: every IAM user, MFA status, key age
aws iam generate-credential-report >/dev/null
sleep 10
aws iam get-credential-report --query Content --output text | base64 -d > "${OUT}/iam-credential-report.csv"

# Encryption and public access, per PHI bucket
for B in $(cat phi-buckets.txt); do
  aws s3api get-bucket-encryption   --bucket "${B}" > "${OUT}/s3-${B}-encryption.json"
  aws s3api get-public-access-block --bucket "${B}" > "${OUT}/s3-${B}-public-access.json"
done

# Audit logging: trail configuration (multi-region, log validation, destination)
aws cloudtrail describe-trails > "${OUT}/cloudtrail-trails.json"

# Make the snapshot tamper-evident, then store it under object lock
( cd "${OUT}" && sha256sum * > SHA256SUMS )
aws s3 cp "${OUT}" "s3://org-evidence-locked/${STAMP}/" --recursive
```

Each file name maps to a worksheet row. The same idea applies on any platform: export the state, timestamp it, hash it, store it where it cannot be altered. Access-review sign-offs, vulnerability-scan summaries and restore-test results follow the same pattern from their own tools.

Plan the calendar as well as the tooling. An r2 certification has an **interim assessment** after one year, so evidence collection never stops after the first certificate. Ask your assessor early which lead times HITRUST's Assessment Handbook currently requires for new policies and newly implemented controls before they can be tested. A control switched on the week before fieldwork may not count.

## Step 4 — inheritance and the shared-responsibility cut line

HITRUST lets an assessment **inherit** results from a cloud provider's own HITRUST certification, so you do not re-test the provider's data centres. The mechanics are specific:

1. Download the provider's **Shared Responsibility Matrix (SRM)** from HITRUST. It marks each requirement statement as inheritable in full, in part, or not at all for that provider.
2. Confirm that every service you use for in-scope data is inside the provider's certified scope. AWS, for example, states that customers can inherit only when they use HITRUST-certified services.
3. Submit the **inheritance request through MyCSF**, following HITRUST's inheritance guidance. A citation to the provider's SOC 2 report in your own spreadsheet is not inheritance.
4. For partly inheritable requirements, evidence your side.

| Control area | Typical classification | Why |
| --- | --- | --- |
| Physical data-centre security | Inherited | You have no access to the facility |
| Hypervisor and host patching for managed services | Inherited | Below your responsibility boundary |
| Network configuration (VPC rules, security groups) | Own | The provider supplies the tool; you configure it |
| IAM policy design and least privilege | Own | Entirely your configuration |
| Encryption at rest | Shared | The provider runs the key-management service; you must enable encryption on every resource and control key access |
| Application-layer access control | Own | Nothing here belongs to the provider |

**The trap** is treating a provider *capability* as a *control you have satisfied*. "Encryption at rest is available" is not evidence. "Encryption is enabled on every in-scope store, shown by this month's export" is. HITRUST says organisations can inherit as much as 70% to 85% of requirements from participating providers, which is achievable only when the architecture leans on in-scope managed services.

## Step 5 — assembling the pack

The deliverable is one index covering every applicable requirement statement, each in exactly one state:

1. **Inherited**: the MyCSF inheritance request and the SRM row relied on.
2. **Self-evidenced**: links to design and operating evidence, per maturity level for r2.
3. **Gap**: not yet satisfied, with an owner and a remediation date.

An index entry, kept in the repository next to the collector:

```yaml
- requirement: "<ID as shown in MyCSF>"
  domain: Access Control
  classification: own
  evidence:
    policy: policies/access-control-v4.pdf#section-6
    procedure: runbooks/quarterly-access-review.md
    implemented:
      - evidence/2026-03-31/access-review-signoff.pdf
      - evidence/2026-06-30/access-review-signoff.pdf
      - evidence/2026-09-30/access-review-signoff.pdf
      - evidence/2026-12-21/iam-credential-report.csv
    measured: dashboards/access-review-completion.md
    managed: tickets/SEC-412-late-review-followup.md
  self_score: {policy: 100, procedure: 75, implemented: 75, measured: 50, managed: 50}
  owner: platform-team
```

With HITRUST's r2 weights (15, 20, 40, 10, 15 per cent) this entry self-scores `15 + 15 + 30 + 5 + 7.5 = 72.5`. Self-scoring every row before the assessor does is the fastest way to see which domains are at risk, since certification depends on each domain's average.

Surface gaps honestly. Requirements that score low need a corrective action plan with an owner and a date. A pack that shows three known gaps with dated plans is more credible than one that claims none and falls apart under sampling.

## Common failure modes

- **Evidence that cannot be dated.** Screenshots without timestamps or system names get rejected. Prefer exports with metadata.
- **Population not provable.** The assessor samples from "all in-scope systems" or "all new hires". If you cannot produce the full list, the sample cannot be drawn.
- **Scope creep in mid-assessment.** A new PHI data store added after scoping is either out of scope (and must not hold PHI) or untested.
- **Inheritance assumed, never requested.** Found late, it turns dozens of rows into gaps.
- **Policy and reality diverge.** The policy says 90-day reviews, the evidence shows quarterly-ish. Fix the policy or the practice before fieldwork.

## Lab

Complete the exercise for a system you know, or for the SMART on FHIR sample app in [anothernoise/hls-fhir-interop](https://github.com/anothernoise/hls-fhir-interop) (`smart-app/`) imagined as deployed on one cloud:

1. Write ten worksheet rows across at least four assessment domains, with a classification for each.
2. For three "own" rows, list the evidence you would collect at each of the five maturity levels and self-score them with the r2 weights.
3. Adapt the collector script to your platform (or dry-run it against a sandbox account) and name the worksheet row each output file supports.
4. Produce the gap list: every row scoring below your target, with an owner and a date.

Success criterion: a reviewer who has never seen the system can open the index, pick any row, and reach dated evidence in two clicks.

## Design guidance

1. **Build the worksheet first**, using HITRUST's identifiers. It tells you what to collect and who owns it.
2. **Automate operating evidence on a schedule** and store it immutably.
3. **Evidence each maturity level separately** for r2. Policy and procedure are 35% of the score.
4. **Request inheritance in MyCSF early**, and only for services in the provider's certified scope.
5. **Never claim a control you have not configured.** A provider capability is not your evidence.
6. **Keep a dated gap list** with corrective action plans.
7. **Trade-off:** full automation of evidence takes engineering time up front and pays back at every interim and recertification. Manual collection is cheaper once and more expensive every year after.

## Check yourself

1. Your platform relies on the provider's default encryption at rest. Is that requirement inherited, shared or your own, and what evidence is yours to produce?
2. What is the difference between design evidence and operating evidence, and why does an access-control policy alone not satisfy an assessor?
3. Where is a HITRUST inheritance request made, and what document tells you which requirements are inheritable?
4. Which maturity levels are scored for i1, and which for r2?
5. Using the r2 weights, what does a requirement score with policy 100, procedure 100, implemented 50, measured 0, managed 0?
6. Why might a pack listing three gaps with remediation dates do better than one claiming zero gaps?

## Further reading

- [HITRUST](./01-hitrust.md)
- [HITRUST r2 assessment](https://hitrustalliance.net/assessments-and-certifications/r2) · [HITRUST Shared Responsibility and Inheritance Program](https://hitrustalliance.net/shared-responsibility-and-inheritance-program)
- [HITRUST Assessment Handbook (PDF)](https://hitrustalliance.net/hubfs/HITRUST-Assessment-Handbook.pdf) · [Control Maturity Scoring Rubrics (PDF)](https://hitrustalliance.net/hubfs/HITRUST-CSF-Control-Maturity-Scoring-Rubrics.pdf)
- [AWS and HITRUST (services in scope, inheritance)](https://aws.amazon.com/compliance/hitrust/) · [AWS Artifact](https://aws.amazon.com/artifact/)
- [Observability for clinical platforms](../10-sa-craft/07-observability-for-clinical-platforms.md) — treating the audit trail as a live signal, not only filed evidence
