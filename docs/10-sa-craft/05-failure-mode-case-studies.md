# Failure-mode case studies

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Trace seven documented health-IT and life-science failures to a designable cause, not to "human error".
- Name the control from earlier in this book that would have prevented or contained each one, and say what it would not have done.
- Run the same three-part analysis on an incident or near miss from your own project.

## Why real failures, not hypotheticals

Every pattern in this book exists because something broke without it. This chapter takes seven incidents with a public record and maps each to a root cause and a control. Each case has the same three parts: **what happened** (only what the cited source says), **root cause** (the condition a design could have changed) and **what would have contained it**.

Two cautions before you start. First, a published account is not a full investigation; where the source is silent, the case says so. Second, hindsight makes every control look obvious. The useful question is which control you would have funded *before* the incident, when it was competing with ten others.

```mermaid
flowchart LR
  C1["1. Irreproducible<br/>genomic predictor"] --> P1["Lineage and a<br/>locked analysis"]
  C2["2. Alarm fatigue"] --> P2["Alert volume as<br/>a design metric"]
  C3["3. Look-alike vials"] --> P3["Machine check at<br/>stocking and bedside"]
  C4["4. EHR go-live"] --> P4["Population-specific<br/>build validation"]
  C5["5. Wrong patient"] --> P5["Identity checks<br/>before the action"]
  C6["6. Faulty agent update"] --> P6["Staged updates and<br/>rehearsed downtime"]
  C7["7. Clearinghouse<br/>ransomware"] --> P7["Third-party map and<br/>a second route"]
```

## 1. The Duke genomic predictors: results nobody could reproduce (2006–2015)

**What happened.** A Duke University group published microarray-based signatures said to predict which chemotherapy a patient would respond to, and patients were being assigned to trial arms on the strength of them. Two biostatisticians, Keith Baggerly and Kevin Coombes, tried to reproduce the work from the public data. Their 2009 paper showed, across five case studies, that the results contained simple errors such as row and column offsets, and that the methods were too poorly documented to reproduce directly. The US Office of Research Integrity later found that the lead researcher had included false data in published papers and a grant application; the papers were retracted. The National Cancer Institute asked the Institute of Medicine to recommend how such tests should be developed and evaluated, which produced a 2012 report.

**Root cause.** Nobody outside the team could trace a published number back to the sample that produced it. With no enforced chain from raw data to result, honest errors and deliberate alteration were equally invisible.

**What would have contained it.** An immutable raw layer and recorded transformations ([data lineage and provenance](../05-data-platforms/07-data-lineage-provenance.md)), and an analysis plan fixed before results are seen ([regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md), [OHDSI study packages](../05-data-platforms/06-ohdsi-study-package.md)). Lineage does not stop someone falsifying an input, but it makes the change discoverable by the first reviewer who reruns the pipeline.

## 2. Alarm fatigue: the Joint Commission alert (2013)

**What happened.** The Joint Commission's Sentinel Event Alert 50 reported 98 alarm-related events in its voluntary database between 2009 and June 2012, 80 of which ended in death. It attributed them largely to staff becoming desensitized by the volume of alarms. A later review of the field puts the share of non-actionable alarms in intensive care at 85% to 99%. The Joint Commission followed the alert with a National Patient Safety Goal on alarm management (NPSG.06.01.01), which first required hospitals to make alarm safety an organizational priority and then to set policies and train staff.

**Root cause.** Alarm volume and specificity were never design metrics. Each device was tuned to miss nothing, and nobody owned the total.

**What would have contained it.** Treat the false-alarm ratio and alerts per patient-day as primary requirements, as [real-time streaming analytics](../08-integration/04-realtime-streaming-analytics.md) does for sepsis alerts; tier severity and suppress what nobody acts on ([EHR usability](../08-integration/07-ehr-usability-documentation-burden.md)); require acknowledgement on the few alerts that remain ([LIS critical values](../08-integration/05-lis-architecture.md)). The same rule applies to your own on-call alerts: see [observability](./07-observability-for-clinical-platforms.md). None of this removes the trade-off: every threshold or suppression rule can also hide a true event, so measure missed events as well as false alarms.

## 3. Look-alike heparin vials (Indianapolis 2006, Cedars-Sinai 2007)

**What happened.** At Methodist Hospital in Indianapolis in 2006, vials of heparin at 10,000 units/mL were loaded into the automated dispensing cabinet drawer that normally held 10 units/mL flush vials. Several nurses used them to flush infants' catheters. Three infants died and three were injured. A year later at Cedars-Sinai, newborn twins received high-concentration heparin in place of the flush in the same way. AHRQ's case commentary lists the system errors found in both: pharmacy storage, a skipped second check or barcode scan before dispensing, confirmation bias when nurses picked up a familiar-looking vial, and a thousand-fold concentration difference between similar vials.

**Root cause.** Two independent human checks (stocking and administration) were the only barrier, and both fail in the same direction when packaging looks alike. The second event followed a publicized first one, so a warning was not a control.

**What would have contained it.** A machine check at each hand-off: barcode verification when the cabinet is stocked, and barcode medication administration at the bedside that compares the scanned product with the order. Removing concentrated heparin from unit stock removes the hazard altogether. A scan does not help when it is skipped or overridden, or when the barcode or its product mapping is wrong, so monitor scan compliance and overrides. For an architect the lesson is in [health system operations](../00-orientation/04-health-system-operations.md): design for the workflow as it runs at 3 a.m., and make the unsafe path impossible instead of labelled.

## 4. EHR go-live and pediatric medication safety (2016)

**What happened.** Whalen and colleagues studied medication-safety reports at Massachusetts General Hospital's pediatric units when the hospital moved from an internally developed EHR to a commercial one. Voluntary reports had averaged 22 a month. After go-live they rose about fivefold, mostly near misses, and returned to baseline by the third month. Events with possible harm, about two a month, did not increase. The causes were specific: an enterprise dose-rounding rule too coarse for small pediatric doses, confusion between dosing weight and actual weight, drug concentrations that differed between sites so that orders, pump libraries and cabinet stock did not match, and barcode-scanning problems that appeared only in production. This was after three years of preparation, a two-site build validation and at-the-elbow support.

**Root cause.** The build was designed around the enterprise (mostly adult) default, and testing in a test environment could not exercise real devices, stock and workflows.

**What would have contained it.** Validation per population (the paper tested orders in four age contexts and still found gaps), workflow simulation in the live environment before go-live (the authors' own recommendation), and a command centre that triages by patient-safety severity. The paper says nothing about running two EHRs in parallel, and [EHR migration](../08-integration/03-ehr-migration.md) explains why that is not a clinical control. A fivefold rise in *reports* is partly a sign of vigilance; plan staffing for it instead of reading it as failure.

## 5. Wrong-patient orders and wrong-patient records

**What happened.** Adelman and colleagues measured wrong-patient orders at four hospitals with a "retract-and-reorder" marker: an order placed, quickly cancelled, then re-entered by the same clinician for a different patient. They estimated 5,246 orders placed on the wrong patient in one year. In a randomized trial covering more than 900,000 ordering sessions, an alert asking the clinician to verify identity lowered the odds of such an event (odds ratio 0.84, or 16% lower odds), and making the clinician re-enter the patient's identifiers lowered them further (odds ratio 0.60, or 40% lower). Between organizations the problem is matching, not selection: a 2019 US Government Accountability Office report found that records are matched on demographics such as name and birth date, that inaccurate, incomplete or inconsistently formatted data makes matches fail or go wrong, and that a clinician can end up treating a patient from another person's record. GAO gave no national error rate, because none exists.

**Root cause.** Identity is assumed at the moment of action. Inside one system the wrong chart is open; across systems, two people's demographics look alike and no one reviews the match before it is used.

**What would have contained it.** Identity confirmation designed into the ordering step, standardized demographic capture at registration, and a match policy that prefers a missed link to an overlay, with a human review queue for the uncertain band ([patient and provider identity](../02-interoperability/13-patient-provider-identity.md), [HIE architecture](../08-integration/06-hie-architecture.md)). The trial also shows the trade-off: the stronger control cost clinicians more time on every order.

## 6. The CrowdStrike content update (19 July 2024)

**What happened.** A faulty content update to CrowdStrike's Falcon endpoint-security sensor crashed the Windows computers that installed it. CrowdStrike's root-cause analysis names a logic error in its content validator and a missing runtime bounds check in the sensor, and lists staged deployment of this content type among the fixes. A study that scanned the internet-facing services of 2,232 US hospitals found that 759 (34%) lost responsiveness immediately after the update. Of 1,098 services with outages, 239 were directly patient-facing.

**Root cause.** A privileged agent on nearly every endpoint took updates from its vendor everywhere at once, with no customer-side staging. Hospitals that share nothing else shared that dependency.

**What would have contained it.** Not cloud portability: the workloads did not need to move, the endpoints needed to boot. The controls are **staged vendor updates** (a pilot ring of non-clinical devices first, a contractual right to delay content updates, and a question about release practice in the [vendor evaluation](./06-vendor-rfp-evaluation.md)), an inventory of every agent that runs with kernel privileges, and **rehearsed clinical downtime procedures** so that units keep working on paper while machines are rebuilt ([health system operations](../00-orientation/04-health-system-operations.md), and the Contingency Planning guide in ONC's SAFER Guides).

## 7. Change Healthcare ransomware (February 2024)

**What happened.** Change Healthcare, a UnitedHealth Group subsidiary, is a clearinghouse that the American Hospital Association says processes about 15 billion transactions a year. UnitedHealth's chief executive told Congress that on 12 February 2024 attackers used compromised credentials on a Citrix remote-access portal that had no multi-factor authentication, moved laterally and took data, and deployed ransomware nine days later. The company cut connectivity to Change's data centres, rebuilt the environment from the ground up and paid a ransom. Eligibility checks, pharmacy claims and payments stopped for much of the US health system. In an AHA survey of nearly 1,000 hospitals, 94% reported a financial impact, 74% an impact on patient care, and 60% needed between two weeks and three months to return to normal once service was restored.

**Root cause.** Two separate ones. At the vendor: a remote-access path without a second factor, and enough internal reach for one credential to become a full compromise. At every customer: a single route for claims and eligibility, with no tested alternative.

**What would have contained it.** For the vendor, multi-factor authentication on every remote path and network segmentation, both of which the proposed HIPAA Security Rule update would make explicit ([HIPAA](../03-compliance/00-hipaa.md)). For the customer, the walk-through below. Neither is complete: the vendor's controls would not have removed the customer's dependence on one route, since an outage can have other causes, and a second route helps only if it is tested and can carry the volume.

### Worked example: a dependency failure walk-through

The same table works for any external dependency. This one is filled in for a hospital's clearinghouse connection.

| Step | Question | Answer before the incident | Control to add |
|---|---|---|---|
| 1 | What stops if this service is down? | Eligibility, claim submission, remittance, pharmacy claims | List it in the dependency register with a business owner |
| 2 | For how long can we absorb it? | Days of cash on hand set the limit | Agree a maximum tolerable outage with finance |
| 3 | Is there a second route? | No | Contract a second clearinghouse and send test claims through it every quarter |
| 4 | What do we do meanwhile? | Improvise | Hold claims in a queue; written manual eligibility procedure |
| 5 | What do we owe if their data is taken? | Unclear | The business associate agreement sets how fast they notify us; see [HIPAA](../03-compliance/00-hipaa.md) |
| 6 | How do we reconnect safely? | Not considered | Require evidence of remediation before re-enabling the connection |

Step 6 is the one teams forget: after a compromise, reconnecting is a security decision, not a network change.

## Lab

There is no lab repository for this chapter. A self-contained exercise:

1. Pick one external dependency of a system you know (identity provider, e-prescribing network, cloud region, endpoint agent, interface engine).
2. Fill in the six-step table above for an outage of four hours, four days and four weeks.
3. For the weakest row, write the control, its owner, and how you would prove once a year that it still works.
4. Then pick one incident or near miss from your own experience and write it up in the three-part form, citing what is documented and marking what you are inferring.

## Design guidance

1. **Read failures as design problems.** Each case has a person at the centre and a condition behind them that a design could have changed. Fix the condition.
2. **Prefer a machine check to a second human check** where both humans fail the same way (case 3), and accept its cost in clicks openly (case 5).
3. **Treat reported near misses after a change as signal.** Staff a go-live to catch them (case 4) and measure when they return to baseline.
4. **Map external dependencies, including the ones security installed.** Ask which single vendor would stop unrelated units, or unrelated hospitals, on the same day (cases 6 and 7).
5. **Match the control to the failure.** Portability does not fix an endpoint outage; a downtime procedure does not fix an unsegmented network.
6. **A warning is not a control.** Case 3 repeated a publicized event a year later.

## Check yourself

1. In case 1, what could outsiders not do, and which two practices would have exposed the errors sooner?
2. How many alarm-related events and deaths did Sentinel Event Alert 50 report, and what did the later safety goal require first?
3. What happened to voluntary medication-safety reports after the go-live in case 4, did harm events rise, and what did the authors recommend?
4. In the wrong-patient order trial, which intervention worked better, and what did it cost?
5. Why would cloud portability not have helped in case 6, and which two controls would have?
6. Name the two root causes in case 7 and the step of the walk-through that teams most often forget.

## Further reading

- Baggerly and Coombes, [Deriving chemosensitivity from cell lines: forensic bioinformatics and reproducible research](https://arxiv.org/abs/1010.1092), *Annals of Applied Statistics* 2009 · ORI [findings of research misconduct](https://www.federalregister.gov/documents/2015/11/09/2015-28437/findings-of-research-misconduct), 2015 · Institute of Medicine, [Evolution of Translational Omics](https://pubmed.ncbi.nlm.nih.gov/24872966/), 2012
- AHRQ PSNet summary of [Sentinel Event Alert 50: medical device alarm safety in hospitals](https://psnet.ahrq.gov/issue/medical-device-alarm-safety-hospitals) · [State of science in alarm system safety](https://pmc.ncbi.nlm.nih.gov/articles/PMC8979078/), 2022
- AHRQ PSNet, [Vial mistakes involving heparin](https://psnet.ahrq.gov/web-mm/vial-mistakes-involving-heparin)
- Whalen et al., [Transition to a new electronic health record and pediatric medication safety](https://pmc.ncbi.nlm.nih.gov/articles/PMC7647031/), *JAMIA* 2018
- Adelman et al., [Understanding and preventing wrong-patient electronic orders](https://pubmed.ncbi.nlm.nih.gov/22753810/), *JAMIA* 2013 · GAO, [Approaches and challenges to electronically matching patients' records across providers (GAO-19-197)](https://www.gao.gov/products/gao-19-197)
- CrowdStrike, [Channel File 291 root cause analysis](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf) · Tully et al., [Patient care technology disruptions associated with the CrowdStrike outage](https://pmc.ncbi.nlm.nih.gov/articles/PMC12276631/), *JAMA Network Open* 2025
- UnitedHealth Group, [testimony to the House Energy and Commerce Committee](https://d1dth6e84htgma.cloudfront.net/Witty_Testimony_OI_Hearing_05_01_24_5ff52a2d11.pdf), May 2024 · AHA, [Change Healthcare cyberattack](https://www.aha.org/change-healthcare-cyberattack-underscores-urgent-need-strengthen-cyber-preparedness-individual-health-care-organizations-and)
- ONC [SAFER Guides](https://healthit.gov/clinical-quality-and-safety/safer-guides), including Contingency Planning
- [AI risk and mitigation](../06-ai-ml/08-ai-risk-mitigation.md) — two further worked cases (proxy-label bias, and a sepsis model that failed external validation)
