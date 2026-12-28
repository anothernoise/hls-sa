# MLOps & model governance

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Design an MLOps lifecycle for clinical models with reproducibility, a gated promotion path and monitoring.
- Specify what a model registry record and a promotion gate must contain, and what to monitor after go-live.
- Explain model governance: inventory, intended use, approval, change control and retirement.
- State what US health-IT certification required for predictive decision support under HTI-1, what the HTI-5 final rule removes from 28 December 2026, and which transparency practices are still worth keeping.

## MLOps is the difference between a demo and a deployed model

A model in a notebook is a demo. A model that clinicians rely on needs the rigor of any production system, plus the traceability that health care demands: for any prediction shown to a clinician, you must be able to say which model version produced it, from which inputs, trained on which data, approved by whom. **MLOps** is the practice that gets you there: reproducible training, versioned artifacts, gated deployment and continuous monitoring.

```mermaid
flowchart TB
  Data["Versioned data and features"] --> Train["Train (tracked run)"]
  Train --> Reg["Model registry<br/>(versions, aliases, tags)"]
  Reg --> Val["Validation gate + sign-off"]
  Val --> Silent["Silent mode on live data"]
  Silent --> Deploy["Staged rollout"]
  Deploy --> Mon["Monitor inputs, outputs,<br/>outcomes, subgroups"]
  Mon -->|"drift or decay"| Train
  Audit["Lineage and audit log"] -.-> Train
  Audit -.-> Reg
  Audit -.-> Deploy
```

## The lifecycle

- **Versioned data and features.** Pin the training snapshot (a table version or snapshot ID in Delta or Iceberg, plus the cohort query's commit hash) and the feature definitions. Compute features with the same code for training and serving, or you will ship *training-serving skew*: a model that was validated on one definition of "last creatinine" and runs on another.
- **Experiment tracking.** Record parameters, metrics, code version and artifacts for every run. The common tools are MLflow (open source), the managed equivalents in Databricks, Amazon SageMaker and Azure Machine Learning, and Google's platform, which was renamed from Vertex AI to **Gemini Enterprise Agent Platform** in April 2026 (some component names, such as Vertex AI Experiments, still carry the old name in the documentation as of December 2026).
- **Model registry.** Each registered version carries its lineage and governance metadata. In MLflow, the old fixed *stages* (Staging, Production) have been deprecated since version 2.9.0; use **aliases** (for example `champion`, `challenger`) and **tags** (for example `validation_status`) instead.
- **Validation and approval.** Evaluate on a held-out set that is later in time than the training data, and ideally on another site's data. Check discrimination, calibration and performance at the operating threshold, overall and by subgroup. [Machine learning on clinical data](./09-clinical-predictive-modeling.md) covers what "validate" means in detail (temporal and external validation, sample size, net benefit). A named clinical owner signs off.
- **Silent mode, then staged rollout.** Run the model on live data with its output hidden from clinicians before anyone acts on it; this is where you learn the real alert volume and catch integration defects. Then roll out by unit or site. A random traffic split, the usual web canary, would give two patients on the same ward different care logic and makes clinical review of incidents hard.
- **Monitoring.** Track inputs, outputs and outcomes continuously, as specified below.
- **Retirement.** A model that is no longer monitored or owned is switched off, and the registry records when and why.

## Worked example: a registry record and promotion gate

A 30-day readmission model is about to replace the current version. The registry entry is the single source of truth that every later audit, incident review and vendor questionnaire draws on:

```yaml
model: readmit-30d
version: 7
intended_use: >
  Flag adult medical inpatients at high risk of unplanned 30-day readmission
  at discharge planning. Advisory only; a case manager decides on follow-up.
out_of_scope: [paediatrics, obstetrics, psychiatry, planned readmissions]
training_data:
  snapshot: lakehouse.gold.readmit_cohort@v412
  period: 2022-01-01..2024-12-31
  cohort_query_commit: 9f3c2e1
code_commit: 41ab7d0
developer: "In-house clinical data science team; funded from the operating budget"
operating_point: {threshold: 0.22, validated_alert_rate: 0.14}   # illustrative values
validation:
  temporal_holdout: 2025-01-01..2025-12-31
  external: none            # one health system only; say so rather than omit it
  metrics: {auroc: 0.74, calibration_slope: 0.97, ppv_at_threshold: 0.31}
  tolerances: {subgroup_calibration_slope: [0.85, 1.15], alert_rate_margin: 0.03}
  report: s3://ml-evidence/readmit-30d/v7/validation.html
  subgroups_reviewed: [age_band, sex, race_ethnicity, payer, language]
approvals:
  clinical_owner: "Chief of Hospital Medicine, 2026-11-18"
  ai_governance_committee: "minute 2026-11-25/4"
fairness_process: "Race and ethnicity excluded as inputs; subgroup results reviewed at each release"
update_schedule: "Recalibration reviewed quarterly; full re-validation yearly"
monitoring_plan: monitoring/readmit-30d.yaml
rollback_to: 6
```

The promotion gate is a script in the deployment pipeline, not a meeting. It fails closed if any field above is empty, if a subgroup's calibration is outside `tolerances`, or if the silent-mode alert rate differs from `validated_alert_rate` by more than `alert_rate_margin`. Only then does it move the alias:

```python
from mlflow import MlflowClient
import mlflow

client = MlflowClient()
client.set_model_version_tag("readmit-30d", "7", "validation_status", "approved")
client.set_registered_model_alias("readmit-30d", "champion", 7)

# Serving code never names a version number:
model = mlflow.pyfunc.load_model("models:/readmit-30d@champion")
```

Rollback is the same call with version 6. It only works if version 6's feature pipeline still runs, so keep the previous feature definitions deployable for as long as the previous model is the rollback target.

## What to monitor after go-live

| Signal | What it catches | Notes |
| --- | --- | --- |
| **Input drift** (distribution of each feature, missingness rate) | New lab analyzer, unit change, code-set update, a feed that stopped | Available immediately; no labels needed |
| **Output drift** (score distribution, alert rate) | The combined effect of input changes | Alert-rate jumps are what clinicians notice first |
| **Outcome performance** (discrimination, calibration, PPV at threshold) | Concept drift: the relationship between inputs and outcome changed | Delayed by the outcome window (30 days here) plus coding lag |
| **Subgroup performance** | Decay concentrated in one population | Needs enough events per subgroup to be meaningful |
| **Use** (acknowledge, override and dismissal rates) | Alert fatigue, workflow mismatch | Often the earliest sign a model has stopped being useful |

A simple, widely used input-drift statistic is the **population stability index**: bin a feature, then sum `(current − baseline) × ln(current / baseline)` over the bins. Suppose serum creatinine falls into four bins with baseline proportions 0.40, 0.30, 0.20, 0.10 and, this month, 0.30, 0.30, 0.22, 0.18:

- bin 1: (0.30 − 0.40) × ln(0.75) = 0.029
- bin 2: 0
- bin 3: (0.22 − 0.20) × ln(1.10) = 0.002
- bin 4: (0.18 − 0.10) × ln(1.80) = 0.047

PSI ≈ 0.078. Whether that deserves a page is a local decision: published cut-offs are rules of thumb, so set alert levels from the month-to-month variation you measured during silent mode, and investigate the *cause* (here, a growing renal population or a changed assay) before touching the model.

### Failure modes worth designing for

- **The model changes its own labels.** If a sepsis alert triggers early treatment, treated patients no longer develop the outcome, and naive monitoring shows the model "getting worse". See the feedback-loop discussion in [Machine learning on clinical data](./09-clinical-predictive-modeling.md).
- **Silent upstream change.** An EHR upgrade renames a flowsheet row; the feature becomes null; the model keeps scoring. Missingness monitoring and a schema contract on the feature pipeline catch this; accuracy monitoring catches it a month late.
- **Vendor and hosted-model updates.** A hosted LLM or a vendor's embedded model can change under you. Pin versions, subscribe to deprecation notices, and re-run your evaluation set on every version change (the harness is specified in [the GenAI app stack](./10-genai-app-stack.md)).
- **Retraining as a reflex.** Retraining on drifted data without re-validation moves the problem. For a regulated device, an unplanned retrain may itself need a new submission unless it falls under a [PCCP](./05-fda-samd.md).

**The trade-off:** frequent retraining tracks a changing population but multiplies validation and change-control work; a locked model is cheap to govern but decays. Most health systems settle on a locked model with scheduled recalibration and a defined trigger for full retraining.

## Model governance

Governance is the control layer over the lifecycle: who approved what, on what evidence, and whether it is still valid.

- **Inventory.** One list of every model in clinical or operational use, including those embedded in vendor products, each with an accountable owner. You cannot monitor what you have not listed.
- **Intended-use statement.** What the model is for, its population and its limits. Regulators and clinicians both judge the model against this boundary.
- **Subgroup and bias evaluation.** Documented performance across populations, repeated on local data.
- **Change control.** Model, threshold and feature changes go through the same approval path as the original release.
- **Versioning and lineage.** Every production model traces to its data, code and approver (see [Data lineage & provenance](../05-data-platforms/07-data-lineage-provenance.md)).
- **Audit and explanation.** Log the model version with each prediction, and give clinicians enough explanation to contest a result.

For a system-wide risk framing (NIST AI RMF and incident response) see [AI risk & mitigation](./08-ai-risk-mitigation.md).

## Connecting to regulation

For clinical AI that is a [medical device](./05-fda-samd.md), MLOps is part of the regulatory story. The ten **Good Machine Learning Practice** guiding principles, published by FDA, Health Canada and the UK MHRA in October 2021 and taken up in a final IMDRF document in January 2025, read like an MLOps checklist: representative data, training sets independent of test sets, good software engineering and security practice, testing under clinically relevant conditions, clear information for users, and monitoring of deployed models with managed retraining risk. FDA's draft guidance on lifecycle management of AI-enabled device software functions (January 2025) was still a draft on FDA's site in December 2026; check its status before citing it. [Regulated AI artifacts](./07-regulated-ai-artifacts.md) maps each artifact to the regime that asks for it, and [GxP & validation](../03-compliance/02-gxp-part11.md) covers the analogous discipline for regulated software.

## ONC certification: from HTI-1 to HTI-5

Most clinical models are not FDA devices, but many ship inside certified health IT such as an EHR. For two years that brought a federal transparency duty; from late December 2026 it no longer does.

**What applied (HTI-1).** ONC's HTI-1 final rule (published 9 January 2024) replaced the clinical decision support certification criterion with **Decision Support Interventions**, 45 CFR 170.315(b)(11), from 1 January 2025. It distinguished evidence-based interventions (rules and alerts) from **Predictive DSI**: technology that supports decision-making using models that derive relationships from training data. For predictive interventions the criterion required:

- **Source attributes**, often called a model card or nutrition label: 31 items in nine groups covering developer and output, intended use and users, out-of-scope use, training data and input features, fairness process, external validation, quantitative performance, ongoing monitoring, and update schedule. Evidence-based interventions had 13.
- **Intervention risk management** for predictive interventions the developer supplied: risk analysis, risk mitigation and governance.
- An ongoing duty to review and update both, as a maintenance-of-certification requirement (45 CFR 170.402(b)(4)).

**What HTI-5 removes.** The HTI-5 final rule (published 28 October 2026, effective 28 December 2026) deletes the source-attribute paragraphs, the access-and-modify requirements, the intervention-risk-management paragraph and the matching review-and-update requirement. ONC's stated reasons were that it found no evidence the disclosures were used at the point of care or improved care, and that developers reported the requirements as burdensome. (The rule's text writes "SI" where earlier federal documents wrote "AI"; search for both terms.)

**What remains.** Certified health IT must still let authorised users configure and select both evidence-based and predictive interventions, and must still capture and export user feedback on evidence-based interventions. The data a predictive intervention must be selectable on was narrowed.

**What else changed around it.** The separate HTI-2 proposal was only partly finalised; ONC withdrew the remaining proposals on 29 December 2025. HTI-5 did not finalise its proposed information-blocking changes. A further rule, HTI-6, is reported to be in preparation; track it on ONC's rules page.

**What this means for an architect.**

1. **Transparency moved from certification to contract.** Nothing in certification now obliges an EHR vendor to hand over intended use, training-data description or subgroup performance. ONC's own response to comments encourages customers to ask developers for it, and says risk management of supplied models may still be considered best practice. Put the request in procurement.
2. **Other duties did not go away.** Under 45 CFR 92.210 (the Section 1557 nondiscrimination rule), covered entities must make reasonable efforts to identify patient-care decision support tools that use race, sex, age and similar variables, and to mitigate discrimination risk. FDA device rules, the [EU AI Act](./06-eu-ai-act.md) and US state laws are unaffected.
3. **Keep the model card anyway.** The registry record above covers the core of what the 31 attributes asked for (intended and out-of-scope use, data, fairness process, validation, performance, monitoring, updates) but not every item. The removed regulatory text remains a reasonable field list to complete it from, and the Coalition for Health AI's Applied Model Card (a draft template and JSON schema, built to align with HTI-1) is a voluntary format you can ask vendors to fill in. Your governance committee, not the bedside clinician, is its reader.

## Lab

No hosted lab exists for this chapter; do this exercise on paper or in a notebook.

1. Write the registry record (as in the worked example) for a model you know, or for a hypothetical inpatient falls-risk model. Mark every field you could not fill in today; that list is your governance gap.
2. A feature's baseline bin proportions are 0.25, 0.25, 0.25, 0.25 and this month's are 0.10, 0.20, 0.30, 0.40. Compute the population stability index. (Answer: about 0.23.) List three upstream causes you would rule out before retraining.
3. Write five yes/no checks for a promotion gate and say which one would have caught a renamed flowsheet row.

## Design guidance

1. **Reproducibility first.** If you cannot rebuild a model from pinned data and code, you cannot defend it or roll it back.
2. **Make the gate executable.** Approval evidence lives in the registry and the pipeline checks it; a sign-off that exists only in meeting minutes will be skipped under pressure.
3. **Silent mode before any clinician sees an output**, and rollout by unit or site, not by random patient.
4. **Monitor inputs and use from day one, outcomes when labels arrive.** Budget for the label delay; do not pretend to have real-time accuracy.
5. **Ask vendors for the model card in the contract.** After HTI-5 it is not a certification deliverable.
6. **Keep PHI in-boundary** across training, serving, monitoring stores and experiment logs (see [HIPAA](../03-compliance/00-hipaa.md)).

## Check yourself

1. Why is exact reproducibility of a trained model both an engineering and a regulatory requirement?
2. Which monitoring signals are available immediately after go-live, and which are delayed, and by what?
3. Why is a random traffic split a poor rollout strategy for a clinical model, and what replaces it?
4. What did HTI-1 require for a Predictive DSI, what does HTI-5 remove, and from what date?
5. After HTI-5, name two obligations or practices that still give a health system a reason to keep model documentation.

## Further reading

- [Good Machine Learning Practice for Medical Device Development: Guiding Principles (FDA)](https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles)
- [FDA draft guidance: AI-Enabled Device Software Functions — Lifecycle Management and Marketing Submission Recommendations](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/artificial-intelligence-enabled-device-software-functions-lifecycle-management-and-marketing)
- [HTI-5 final rule (Federal Register, 28 October 2026)](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity) · [HTI-1 final rule (Federal Register, 9 January 2024)](https://www.federalregister.gov/documents/2024/01/09/2023-28857/health-data-technology-and-interoperability-certification-program-updates-algorithm-transparency-and) · [HTI-2 withdrawal notice (29 December 2025)](https://www.federalregister.gov/documents/2025/12/29/2025-23890/health-data-technology-and-interoperability-patient-engagement-information-sharing-and-public-health)
- [45 CFR 92.210 — Nondiscrimination in the use of patient care decision support tools](https://www.ecfr.gov/current/title-45/section-92.210)
- [CHAI Applied Model Card template and schema](https://github.com/coalition-for-health-ai/mc-schema)
- [MLflow Model Registry workflow (aliases and tags)](https://mlflow.org/docs/latest/ml/model-registry/workflow/) · [MLOps on Google's Gemini Enterprise Agent Platform (formerly Vertex AI)](https://cloud.google.com/vertex-ai/docs/start/introduction-mlops)
