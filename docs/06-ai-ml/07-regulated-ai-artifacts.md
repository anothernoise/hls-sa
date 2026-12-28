# Regulated AI artifacts: the concrete evidence package

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Name and draft the AI-specific artifacts a regulated clinical AI system needs, and place them on top of the ordinary medical-device file.
- Distinguish the three IMDRF clinical-evaluation pillars — valid clinical association, analytical validation, clinical validation — from evidence of clinical benefit, and know what belongs in each.
- Trace a specific architecture decision to the risk control it satisfies and the evidence artifact that proves it — so governance isn't paperwork bolted on after the design is done.

## From concept to artifact

[FDA SaMD & GMLP](./05-fda-samd.md) and [MLOps & model governance](./04-mlops-governance.md)
establish *what the regulatory concepts are* — intended use, GMLP, PCCP, subgroup evaluation.
This chapter is the concrete follow-through: **the AI-specific documents an auditor, a regulator, or
a hospital's AI governance committee will ask to see**, and — the part most architecture chapters
skip — a direct map from *the design decisions you make* to *the risk they control* to *the
artifact that proves it*.

```mermaid
flowchart LR
  IU["Intended Use<br/>Statement"] --> RF["Risk File"]
  RF --> VP["Validation Plan"]
  VP --> PCCP["PCCP<br/>(if adaptive)"]
  PCCP --> PMM["Post-market<br/>Monitoring Plan"]
  PMM --> CC["Change-Control<br/>Package"]
  CC -.->|"triggers on drift or complaint"| RF
```

## The six artifacts

These six are the AI-specific layer. For a regulated device they do not replace the ordinary
device records, which are listed [after them](#what-they-sit-on-the-ordinary-device-file).

### 1. Intended Use Statement

The single document everything else derives from — get it wrong and every downstream artifact is
scoped wrong too. It states: the clinical question the model answers, the target population
(explicitly, including who it was *not* validated on), the intended user (a radiologist reviewing
a flagged image, not a patient reading a score unsupervised), the output and its form (a binary
flag, a risk score, a differential ranking), and — just as important — an **explicit
out-of-scope** section naming uses the model was not validated for. This is what [FDA SaMD](./05-fda-samd.md)
calls the "intended use claim," and what IMDRF calls the SaMD *definition statement*.

A statement tight enough to scope everything downstream looks like this:

```text
Intended use: Estimate the risk of sepsis onset within the next 6 hours for adult
  inpatients (18+) on general medical and surgical wards, to prompt a nurse-led
  sepsis screen.
Intended user: Ward registered nurses and the rapid-response team. Not patient-facing.
Inputs: Vital signs, laboratory results and nursing assessments already charted in the EHR.
Output: Risk score 0-1, shown as a flag when the score is at or above the validated
  threshold, with the three inputs that contributed most.
Role in care: Informs a screening decision. Does not diagnose sepsis and does not order
  treatment.
Out of scope: Emergency department, ICU, paediatric, obstetric and hospice patients,
  and any site that has not completed local validation.
```

**The certification hook is gone.** ONC's HTI-1 rule made "intended use" one of the *source
attributes* that certified health IT had to expose for predictive decision support. The
**HTI-5** final rule (published 28 October 2026, effective 28 December 2026) removes those
source-attribute "model card" requirements and the intervention-risk-management requirements
from the decision-support criterion. Nothing in certification now forces an EHR vendor to
show a health system this statement — so the buyer's AI governance committee has to ask for
it, and for the rest of this package, in procurement (see
[the global comparison](./06-eu-ai-act.md)).

### 2. Risk File

An ISO 14971-style hazard log, adapted for AI-specific failure modes beyond classic software
hazards:

| Hazard | Example | Typical control |
| --- | --- | --- |
| Distribution shift | Model trained pre-pandemic underperforms on a changed patient mix | Ongoing drift monitoring (below) |
| Subgroup underperformance | Model performs worse on a demographic underrepresented in training data | Mandatory subgroup validation before release |
| Automation bias / over-reliance | Clinician defers to the model even when it's wrong | Human-factors testing with deliberately wrong outputs; independent assessment before the output is shown, where the workflow allows |
| Silent failure | Model returns a plausible-looking but wrong output with no error signal | Output range/sanity checks; confidence thresholds that trigger a "low confidence" flag |

Each row needs a severity/probability estimate, the control measure, and a documented residual-risk
acceptability judgment — the same discipline as a medical-device risk file, just with AI-specific
rows added. See [AI risk & mitigation](./08-ai-risk-mitigation.md) for the full taxonomy that
populates this file, including proxy-label bias, feedback loops, and GenAI-specific failure modes.

Do not count a displayed confidence score or explanation as a control until summative
human-factors testing shows that users catch wrong outputs with it. In a randomized vignette
study ([Jabbour et al., JAMA 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10731487)),
image-based explanations did not significantly offset the harm from systematically biased
predictions.

### 3. Validation Plan

Pre-specify this **before you unblind any result** — a plan written after you've seen the numbers
is not a validation plan, it's a post-hoc rationalization. Use the regulators' shared vocabulary. The
IMDRF clinical-evaluation framework (N41, 2017) has **three pillars**, and
teams routinely put evidence under the wrong one:

| Pillar (IMDRF N41) | Question it answers | Evidence that belongs here |
| --- | --- | --- |
| **Valid clinical association** (scientific validity) | Is the link between the model's output and the targeted clinical condition well-founded? | Clinical guidelines, peer-reviewed studies, professional consensus — or new analysis if the association is novel |
| **Analytical validation** (technical) | Does the software correctly, reliably and precisely turn input data into the intended output? | Software verification and validation under the quality system: pipeline correctness, reproducibility, handling of missing or out-of-range inputs, repeatability across versions |
| **Clinical validation** | Does the output achieve its intended purpose in the target population and care setting? | Sensitivity, specificity and predictive values with confidence intervals on a held-out set that is disjoint from training by patient — and ideally by site and time period — plus the pre-specified subgroup analysis |

Note where the familiar "test-set performance" lands: it is **clinical validation**, not
analytical validation. Analytical validation is about the software being technically right.

**N41 is no longer FDA guidance.** FDA adopted it as guidance in December 2017 and
[withdrew that guidance](https://www.fda.gov/medical-devices/guidance-documents-medical-devices-and-radiation-emitting-products/withdrawn-or-expired-guidance)
on 6 January 2026. N41 remains an IMDRF document and its pillars are still a sound way to
sort evidence, but do not cite it as FDA's expectation. For a US submission, work from the
evidence expected for your device type and predicate, FDA's final guidance on
[software documentation in premarket submissions](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/content-premarket-submissions-device-software-functions)
and, for AI, the January 2025
[draft guidance on AI-enabled device software functions](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/artificial-intelligence-enabled-device-software-functions-lifecycle-management-and-marketing)
(a draft, not for implementation), and confirm the validation design with FDA in a
Pre-Submission (see [FDA SaMD](./05-fda-samd.md)).

A fourth question sits *outside* N41 and is the one health systems care about most:
**clinical benefit (utility)** — does *using* the model improve decisions or outcomes? A
model can pass all three pillars and still make care worse through automation bias or
alert fatigue. That evidence comes from silent-mode runs and impact studies, covered in
[clinical predictive modeling](./09-clinical-predictive-modeling.md); the Validation Plan
should say which of the four questions each study answers.

Two failure modes to design against: **test-set decay** — every time a held-out set is used
to pick between model versions it becomes a little less held-out, so keep a locked set that
only the release gate touches — and **threshold drift between plan and product**, where the
operating threshold shipped is not the one the acceptance criteria were written for.

**The data management record.** Keep it as an annex to the Validation Plan. For the training,
tuning and test datasets it records source and collection method; sample sizes with and without
the condition; demographics and prevalence compared with the intended population;
inclusion, exclusion and removed data; how the three sets are kept separate; and how bias and
class imbalance were handled.
[Health Canada's pre-market guidance for machine-learning devices](https://www.canada.ca/en/health-canada/services/drugs-health-products/medical-devices/application-information/guidance-documents/pre-market-guidance-machine-learning-enabled-medical-devices.html)
asks applicants to consider providing these, and FDA's draft AI guidance has a data management
section.

### 4. PCCP (when the model is adaptive)

[FDA SaMD](./05-fda-samd.md) already covers what a **Predetermined Change Control Plan** is; here
is what it looks like concretely for a model that retrains periodically:

- **Description of Modifications** — e.g. "quarterly retraining on new data from the same source
  population, same feature set, same architecture."
- **Modification Protocol** — the exact validation each retrained version must pass before
  deployment (same held-out test set methodology as the original submission), and who signs off.
- **Impact Assessment** — the bounded risk of the *change itself*, not the model in general — e.g.
  "retraining cannot alter the intended use, target population, or output type without triggering a
  new submission."

A well-scoped PCCP is what lets routine retraining ship without a new submission every quarter —
but only changes that stay inside its pre-specified envelope qualify; anything else is a new
submission, not a PCCP-covered change.

### 5. Post-Market Monitoring Plan

What you commit to watching *after* deployment, with pre-defined trigger actions, not just
dashboards nobody acts on:

- **Real-world performance monitoring** against the same metrics validated pre-deployment, on a
  cadence stated up front (not "whenever someone looks").
- **Drift detection thresholds** — a specific numeric trigger (not "if it looks off") that
  initiates an investigation or a rollback.
- **Complaint handling / adverse event pathway** — for a legally marketed device in the US this
  connects to FDA's Medical Device Reporting rule (21 CFR Part 803): a manufacturer reports
  within **30 calendar days** of becoming aware of information reasonably suggesting the device
  may have caused or contributed to a death or serious injury, or malfunctioned in a way likely
  to do so if it recurred, and within **5 work days** when remedial action is needed to prevent
  an unreasonable risk of substantial harm to public health. (This "MDR" is not the EU Medical
  Device Regulation; the EU clocks are in [the EU AI Act chapter](./06-eu-ai-act.md).) Decide
  now who judges "reasonably suggests" for a model output.
- **Periodic re-validation cadence** — a scheduled re-run of the validation plan against recent
  data, independent of whether drift monitoring has fired.

A monitoring plan is only a control if its triggers are executable. Written as configuration,
the commitments above look like this (the numbers are illustrative — yours come from the
Validation Plan's acceptance criteria):

```yaml
model: sepsis-risk
version: 3.2.0
monitors:
  - name: calibration_slope
    window: 30d
    alert_if: "value < 0.80 or value > 1.20"
    action: open_investigation
    owner: clinical-ai-governance
  - name: ppv_at_threshold
    window: 30d
    by: [site, sex, age_band, race_ethnicity]
    alert_if: "value < 0.8 * validated_value"
    action: open_investigation
    owner: clinical-ai-governance
  - name: sensitivity_adjudicated      # missed cases, including never-flagged patients
    window: 90d
    by: [site, sex, age_band, race_ethnicity]
    alert_if: "value < validated_value - 0.05"
    action: open_investigation
    owner: clinical-ai-governance
  - name: input_missing_rate
    feature: lactate
    window: 7d
    alert_if: "value > baseline + 0.15"
    action: page_data_engineering
    owner: data-platform-oncall
  - name: alerts_per_100_patient_days
    window: 7d
    alert_if: "value > 1.5 * baseline"
    action: review_with_nursing_lead
    owner: nursing-informatics
rollback:
  requires: [open_investigation, safety_officer_signoff]
  target_version: 3.1.4
revalidation_cadence: quarterly
```

PPV looks only at flagged patients, so it cannot show sepsis the model missed, in one group
or overall. The sensitivity monitor needs cases found independently of the score: adjudicate
patients who meet the sepsis definition in use, flagged or not. Its window is longer because
each subgroup has few cases.

The operational catch is **label delay**: outcome-based monitors (PPV, sensitivity, calibration) only
update once the outcome is known and adjudicated, which can be days or weeks. Input monitors
(missingness, feature distributions, alert volume) are the early warning; do not rely on
outcome metrics alone.

### 6. Change-Control Package

The record generated **every time anything changes**, whether or not it falls inside a PCCP: what
changed, why, the evidence it was validated against the Modification Protocol (or, if outside the
PCCP's scope, that a new submission was filed), who approved it, and the effective date. This is
where your [MLOps model registry](./04-mlops-governance.md) metadata — version, training data
lineage, approval sign-off — *is* the compliance evidence, if you design the registry to emit it
in this shape from day one rather than reconstructing it under audit pressure.

## What they sit on: the ordinary device file

A submission made of the six artifacts alone is incomplete. An AI device is still a medical
device with software in it, and a reviewer expects these records as well:

| Baseline record | What it holds | Where the expectation comes from |
| --- | --- | --- |
| **Software lifecycle records** | Requirements, architecture and design, verification and validation, configuration management, open defects | IEC 62304; FDA's software-documentation guidance (June 2023), at Basic or Enhanced Documentation Level |
| **Cybersecurity package and SBOM** | Threat model, security risk management, software bill of materials, plan for handling vulnerabilities | FD&C Act section 524B for "cyber devices"; [FDA premarket cybersecurity guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/cybersecurity-medical-devices-quality-management-system-considerations-and-content-premarket) (see [threat modeling](./11-ai-security-threat-modeling.md)) |
| **Usability engineering file** | Intended users and use environment, use-related risks, formative and summative evaluation | IEC 62366-1 |
| **Labelling and instructions for use** | Intended use, users, warnings, limitations, performance | 21 CFR Part 801; MDR Annex I, Chapter III |
| **Clinical evaluation report** (EU) | The clinical evidence for the device as a whole, kept current after market entry | MDR Article 61 and Annex XIV; for IVDR, the performance evaluation report |

The AI artifacts should point into these, not copy them: the Validation Plan's analytical
pillar draws on the software verification records, and the automation-bias row of the risk
file is tested in the usability evaluation.

## Who asks for which artifact

The same six artifacts answer several audiences; only the packaging differs (positions as of
December 2026).

| Audience | What it asks for | Artifacts it draws on |
| --- | --- | --- |
| **FDA** (device pathway) | Marketing submission, optional PCCP, a quality system — since 2 February 2026 the Quality Management System Regulation, which incorporates ISO 13485:2016 — and Part 803 reporting | All six, plus the ordinary device file |
| **EU notified body** (MDR/IVDR plus AI Act) | Technical documentation, risk management, data governance, logging, human oversight, post-market monitoring | All six (3 carries the data management record), plus the ordinary device file with the clinical evaluation report; pre-determined changes documented at assessment play the PCCP role |
| **Health Canada** | Licence application for Class II-IV machine-learning devices; accepts a PCCP and recommends a model-card-style labelling summary | 1, 2, 3 (with the data management record), 4, 5 |
| **Health-system AI governance committee** | No longer supplied through ONC certification after HTI-5; requested by contract | 1, 3 (subgroup results), 5, plus a plain-language summary |

The trade-off to make explicit: a **broad PCCP** buys shipping speed but demands a heavier
modification protocol and monitoring commitment; a **narrow PCCP** is cheaper to get
authorised and sends more changes back through a new submission. Size it to the retraining
you will really do in the next two years, not to every change you can imagine.

## From architecture decision to evidence artifact

The mapping most teams miss: **specific design choices are risk controls, and the artifact that
documents them is not extra work — it's the natural output of building the system correctly.**

| Architecture decision | AI risk control | Evidence artifact it produces |
| --- | --- | --- |
| Held-out test set, disjoint by patient/site/time | Mitigates overfitting and undetected distribution shift | Validation Plan + test-results appendix |
| Immutable, versioned model registry with data lineage | Mitigates untracked/unauthorized model change | Change-Control Package entries |
| Subgroup performance dashboards in production | Mitigates undetected bias or fairness degradation over time | Post-Market Monitoring Plan + periodic fairness report |
| Canary / shadow deployment before full rollout | Mitigates unsafe rollout of a regressed model | Deployment validation evidence inside the Change-Control Package |
| Clinician UI tested with deliberately wrong outputs, with any confidence score or explanation shown as in the product | Mitigates automation bias and over-reliance | Summative results in the usability engineering file, referenced from the Validation Plan |
| Pre-specified retraining protocol (a scoped PCCP) | Mitigates the need for a new submission per retrain, without ceding control | PCCP + Modification Protocol evidence log |
| Immutable audit log of every model input/output | Mitigates inability to investigate an adverse event after the fact | Supports Post-Market Monitoring and any Medical Device Reporting investigation |
| Automated drift-detection job with a numeric trigger | Mitigates silent performance decay going unnoticed | Post-Market Monitoring Plan trigger log |

Read this table in either direction: if you're designing, start from the left column and ask what
evidence it will generate; if you're assembling a submission or an audit response, start from the
right column and work backward to the decision that produced it.

## Lab

No hosted lab — a self-contained exercise (about 90 minutes). Take a model you know, or use
the 30-day readmission model from [clinical predictive modeling](./09-clinical-predictive-modeling.md).

1. Write its Intended Use Statement in the six-field format above, including the
   out-of-scope line.
2. Add four rows to a risk file: one each for distribution shift, subgroup
   underperformance, automation bias and silent failure, each with a control and an owner.
3. Sort your existing evidence into the three IMDRF pillars and the clinical-benefit
   question. Mark any study you had filed under the wrong heading.
4. Write three monitors in the YAML shape above, with numeric triggers taken from your
   acceptance criteria, and name which one would fire first if a lab analyser changed its
   reporting units.
5. Draft the PCCP's Description of Modifications in two sentences, and list one change that
   deliberately falls outside it.

You are finished when every monitor has an owner and an action, and every claim in the
Intended Use Statement is covered by a row in the validation table.

## Design guidance

1. **Write the Intended Use Statement first** — every other artifact inherits its scope from it.
2. **Freeze the Validation Plan before unblinding results** — a plan written after the fact proves
   nothing.
3. **Design the model registry to emit Change-Control evidence automatically** — don't plan to
   reconstruct history from Slack messages under audit pressure.
4. **Give every monitoring metric a numeric trigger and an owner** — a dashboard nobody is
   accountable for acting on is not a control.
5. **Treat the architecture-decision-to-artifact map as a design checklist**, not a compliance
   afterthought — run it during design review, not before a submission deadline.
6. **File evidence under the regulator's headings.** Test-set performance is clinical
   validation; software correctness is analytical validation; outcome improvement is a
   separate benefit claim.
7. **Ask for the package when you buy.** After HTI-5, transparency about a vendor's
   predictive model is a contract term, not a certification feature.

## Check yourself

1. Why must a Validation Plan be written and frozen before you unblind results, rather than
   afterward?
2. Name two AI-specific hazards a classic (non-AI) software risk file would likely miss.
3. Pick one architecture decision from the mapping table and explain, in your own words, which
   specific failure it prevents and which artifact proves it was controlled.
4. Under IMDRF N41, which pillar does held-out test-set sensitivity and specificity belong to,
   and what does analytical validation cover instead?
5. What did HTI-5 change about who supplies a model's intended use and performance
   information to a health system?
6. What are the two FDA Medical Device Reporting deadlines for a manufacturer, and why are
   input monitors needed alongside outcome monitors?

## Further reading

- [IMDRF N41 — Software as a Medical Device: Clinical Evaluation](https://www.imdrf.org/docs/imdrf/final/technical/imdrf-tech-170921-samd-n41-clinical-evaluation_1.pdf) · [FDA withdrawn guidance list](https://www.fda.gov/medical-devices/guidance-documents-medical-devices-and-radiation-emitting-products/withdrawn-or-expired-guidance)
- [FDA — Content of Premarket Submissions for Device Software Functions](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/content-premarket-submissions-device-software-functions)
- [IMDRF — SaMD risk categorization framework](https://www.imdrf.org/documents/software-medical-device-samd-possible-framework-risk-categorization-and-corresponding)
- [FDA — Predetermined Change Control Plan guidance for AI-enabled device software functions](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence)
- [21 CFR Part 803 — Medical Device Reporting](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-803) · [FDA Quality Management System Regulation](https://www.fda.gov/medical-devices/postmarket-requirements-devices/quality-system-qs-regulationmedical-device-good-manufacturing-practices)
- [HTI-5 final rule (Federal Register, 28 October 2026)](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity)
- [ISO 14971 — risk management for medical devices](https://www.iso.org/standard/72704.html) · [ISO/IEC 42001 — AI management systems](https://www.iso.org/standard/81230.html)
- [FDA SaMD & GMLP](./05-fda-samd.md) · [MLOps & model governance](./04-mlops-governance.md) · [EU AI Act & global AI regulation](./06-eu-ai-act.md)
