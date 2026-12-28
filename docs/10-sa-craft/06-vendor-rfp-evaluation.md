# Vendor & RFP evaluation framework

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Write RFP requirements specific enough that a vendor cannot satisfy them with marketing copy.
- Separate pass-or-fail gates from scored criteria, and score vendors on weights frozen before responses arrive.
- Ask for the evidence that matters in healthcare: certification listings, assessment reports, device clearances, contract terms.
- Test how sensitive a result is to the weights, and document a decision that still makes sense a year later.

## Where this fits

[Discovery](./00-discovery-requirements.md) produces requirements. [Trade-offs and TCO](../01-foundations/03-tradeoffs-tco.md) covers build-or-buy economics. Between them sits a task architects do constantly: **choosing a vendor** for an EHR module, a FHIR platform, an imaging AI product or a managed service, by a structured evaluation and not by whoever gave the best demonstration. Procurement owns the process and legal owns the contract ([stakeholders](./01-stakeholders.md)); the architect owns the requirements, the technical scoring and the proof of concept.

```mermaid
flowchart TB
  NFRs["Requirements<br/>from discovery"] --> RFP["RFP with testable<br/>requirements"]
  RFP --> Gates["Pass or fail gates"]
  Gates --> Score["Weighted scorecard<br/>frozen before responses"]
  Score --> PoC["Proof of concept and<br/>reference calls"]
  PoC --> Decision["Decision record<br/>and contract terms"]
```

## Write requirements a vendor can fail

"Supports interoperability standards" gets a yes from everyone. Write requirements that separate vendors.

1. **Functional requirements tied to your NFRs.** Not "supports FHIR" but "serves US Core 6.1.0 profiles for these resource types, passes this test suite, and here is the capability statement". [FHIR profiles](../02-interoperability/06-fhir-profiles-us-ca.md) explains what the claim has to mean.
2. **Deployment model.** Single or multi-tenant, regions offered, where support staff sit and what they can see.
3. **Integration surface.** Which APIs, which [SMART](../02-interoperability/05-smart-on-fhir.md) scopes, Bulk Data export, HL7v2 message types, rate limits.
4. **Evidence, not claims.** See the next section.
5. **Cost at your volume.** Ask for the pricing structure and apply it to your projected volume for five years, not to list price.
6. **Roadmap and viability.** Dates for the standards versions your obligations require; ownership, funding and customer count in your segment.
7. **References you can call**, in your segment and at your scale.
8. **Exit.** Export format, time to export everything, and the price of help.

## Evidence that matters in healthcare

| Claim | Ask for | Where to check |
| --- | --- | --- |
| "ONC certified" | The product name, version and certified criteria | The [Certified Health IT Product List](https://chpl.healthit.gov/). After the HTI-5 rule, which criteria still exist is itself a moving target ([freshness watchlist](../appendix/maintenance.md)) |
| "HIPAA compliant" | A signed BAA, and the vendor's own risk analysis summary | There is no HIPAA certification. The claim alone is worth nothing |
| "HITRUST certified" | The certification letter: which assessment type (e1, i1 or r2), which systems are in scope, expiry date | [HITRUST](../03-compliance/01-hitrust.md); scope is where the surprises are |
| "SOC 2" | The Type II report, its period, the exceptions noted, and the complementary user-entity controls you must run | Read the exceptions and the user-control list, not the cover page |
| "FDA cleared" (AI or device software) | The clearance number and the cleared indications for use | FDA's [510(k)](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm), [De Novo](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/denovo.cfm) and [PMA](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpma/pma.cfm) databases (De Novo and PMA devices are "authorized" or "approved", not "cleared"), and its [list of AI-enabled devices](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-enabled-medical-devices). Check that your intended use is inside the cleared one ([FDA SaMD](../06-ai-ml/05-fda-samd.md)) |
| "Validated AI" | Performance by subgroup, the validation population, the change policy, a model card | No longer supplied through ONC certification, so require it by contract ([regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md)) |
| "Secure" | Latest penetration-test summary, software bill of materials, vulnerability disclosure policy, how updates are staged | Staging of updates is the lesson of case 6 in the [failure-mode case studies](./05-failure-mode-case-studies.md) |

Evidence has a scope and a date. A HITRUST letter for the vendor's other product, or a SOC 2 report that ended fourteen months ago, does not cover what you are buying. The [HITRUST evidence lab](../03-compliance/08-hitrust-evidence-lab.md) shows how to cite inherited controls.

## Gates first, then scores

Some requirements are not trade-offs. Make them **gates**, pass or fail, checked before any scoring:

- signs your BAA (or negotiates it within your limits);
- stores and processes data in the required regions;
- supports the integration method you must use;
- holds the clearance or certification your use requires.

A vendor that fails a gate is out, whatever its score would have been. Scoring a mandatory requirement lets a strong demonstration buy back a legal problem.

## The scorecard: freeze the weights

Define criteria and weights **before** responses arrive, get the sponsor to sign them, and score each vendor from 1 to 5 against written anchors (what a 1, 3 and 5 look like). This is the same discipline as fixing a validation plan before seeing results ([regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md)): weights adjusted after reading responses justify a decision already made.

Use several scorers, score independently, then reconcile differences of two or more points by discussion with evidence. Record why each losing vendor lost. In public procurement that record may be requested, and in any organization it is what answers "why not vendor B?"

### Worked example: a managed FHIR platform

Three vendors passed the gates. The weights were frozen at kickoff.

| Criterion | Weight | Vendor A | Vendor B | Vendor C |
| --- | --- | --- | --- | --- |
| Functional fit | 30 | 4 | 5 | 3 |
| Compliance evidence | 20 | 5 | 3 | 4 |
| Integration effort | 20 | 3 | 4 | 4 |
| Five-year TCO | 20 | 2 | 3 | 4 |
| Viability and roadmap | 10 | 4 | 3 | 4 |
| **Weighted score (out of 5)** | 100 | **3.60** | **3.80** | **3.70** |

Vendor A: (4×30 + 5×20 + 3×20 + 2×20 + 4×10) ÷ 100 = 3.60. B and C are computed the same way.

B leads C by 0.10. Before calling that a result, test it. Suppose the CFO had argued for cost to weigh 30 and functional fit 20:

| | Vendor A | Vendor B | Vendor C |
| --- | --- | --- | --- |
| Original weights | 3.60 | 3.80 | 3.70 |
| TCO 30, functional fit 20 | 3.40 | 3.60 | 3.80 |

The top two swap. Two conclusions follow. First, this is why weights are frozen in advance: with a margin this small, whoever sets the weights afterwards picks the winner. Second, a gap of 0.10 is a tie. The scorecard has done its job by eliminating A; B against C is decided by the proof of concept, the reference calls and the contract terms, and the decision record should say so.

## Proof of concept and references

- **Proof of concept.** Give the finalists the same three or four scenarios taken from your hardest requirements, your own de-identified or synthetic data, a fixed time box and pass criteria written beforehand. Include one failure scenario: a malformed message, a dependency outage, an export of everything.
- **Reference calls.** Ask what went wrong, how long implementation really took, what the first-year invoice was compared with the quote, and whether they would buy again. Ask the vendor for a customer who left.
- **Independent data.** Analyst and peer-review sources such as KLAS are useful context. They describe other organizations' experience, not your requirements.

## Five-year cost, not list price

Build the same table for each finalist: subscription or licence at projected volume by year; implementation and interface fees, including the EHR vendor's charges for each interface; internal staff to build and run; training and backfill; validation and security assessment; and the cost of leaving ([portability](../04-cloud-platforms/08-portability-lock-in.md) has a worked exit estimate). The line most often missing is internal staff. The line most often underestimated is interfaces.

## Contract terms an architect should read

| Term | Why it is an architecture concern |
| --- | --- |
| Breach and incident notification time in the BAA | Your own notification clock depends on it ([HIPAA](../03-compliance/00-hipaa.md)) |
| Subcontractors and notice of change | Each one extends the PHI boundary |
| Data ownership, export format and exit assistance | Decides whether the exit plan is real |
| Service levels: how measured, what is excluded, what the credit is | Must match your SLOs ([observability](./07-observability-for-clinical-platforms.md)) |
| Update and release practice | Whether you can stage or defer changes to a clinical system |
| Use of your data, including for model training | A secondary use that needs its own agreement |
| Model or algorithm change notice | A silent model change invalidates your local validation |
| Reconnection after a security incident | What evidence the vendor must give before you reconnect (case 7) |
| Price escalation and volume tiers | The five-year cost depends on them |

## Common failure modes

- **Requirements copied from marketing copy.** Every vendor passes; nothing is learned.
- **The demonstration decides.** A scripted demo shows the best path. Your proof of concept shows yours.
- **Reweighting after the fact.** See the worked example.
- **Reference calls skipped** because the written response was strong.
- **Concentration ignored.** Choosing the vendor everyone else uses is comfortable until it fails for everyone at once. Record the dependency and the fallback.
- **No decision record.** The reasoning leaves with the person who ran the evaluation.

## Lab

A self-contained exercise:

1. Take a product category you know. Write four gates and five scored criteria with weights that sum to 100, and anchors for scores 1, 3 and 5 on one criterion.
2. Score three real or invented vendors and compute the weighted totals.
3. Move 10 points of weight between two criteria. Does the order change? Write one sentence on what that means for your decision.
4. For the winner, list the evidence you would request from the table above and where you would verify each item.
5. Write the decision as an [ADR](../01-foundations/02-c4-and-adrs.md): context, options, decision, consequences, and the reason each losing vendor lost.

## Design guidance

1. **Write requirements a vendor can fail.**
2. **Make legal and regulatory necessities gates, not scored criteria.**
3. **Ask for evidence with a scope and a date**, and verify it at the source.
4. **Freeze weights before responses arrive**, and treat small margins as ties.
5. **Run a proof of concept on your scenarios**, including a failure scenario.
6. **Price five years at your volume, including people, interfaces and exit.**
7. **Read the contract terms that shape the architecture**, and record the decision as an ADR.

## Check yourself

1. Why should "signs our BAA" be a gate and not a scored criterion?
2. In the worked example, what are the weighted scores under the original weights, and what happens when TCO and functional fit swap weights? What do you conclude?
3. A vendor says it is "HIPAA certified" and "HITRUST certified". What is wrong with the first claim, and what three facts do you need about the second?
4. Where do you verify an ONC certification and an FDA marketing authorization (510(k), De Novo or PMA)?
5. Name three contract terms that are architecture concerns, and why.

## Further reading

- ONC [Certified Health IT Product List](https://chpl.healthit.gov/)
- FDA [510(k) premarket notification database](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm) · [De Novo database](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/denovo.cfm) · [PMA database](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpma/pma.cfm) · [AI-enabled medical devices list](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-enabled-medical-devices)
- [HITRUST assessments and certifications](https://hitrustalliance.net/assessments-and-certifications)
- [KLAS Research](https://klasresearch.com/) — vendor performance data reported by customers
- [Discovery and requirements](./00-discovery-requirements.md) · [Trade-offs and TCO](../01-foundations/03-tradeoffs-tco.md) · [C4 and ADRs](../01-foundations/02-c4-and-adrs.md) · [HITRUST evidence pack lab](../03-compliance/08-hitrust-evidence-lab.md)
