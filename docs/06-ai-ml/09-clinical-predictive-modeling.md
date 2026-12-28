# Machine learning on clinical data: predictive modeling in practice

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Frame a clinical ML problem correctly — including recognizing when the question is causal, not predictive.
- Avoid the label-leakage and validation mistakes that make clinical models look excellent in development and fail in deployment.
- Evaluate a clinical model on the axes that actually determine whether it helps: calibration, precision at the operating threshold, net benefit, and subgroup performance.
- Plan the path from a validated model to proven benefit: sample size, silent-mode evaluation, recalibration at a new site, and an impact study.

## The most common clinical ML, finally covered

Part 6 covers ML on **text** ([clinical NLP](./00-clinical-nlp.md)), on **pixels**
([medical imaging AI](./01-medical-imaging.md)), on **retrieval**
([RAG](./02-rag-clinical.md)), and the governance around all of it. What it hasn't covered is the
workhorse: **supervised prediction on structured EHR, claims, and registry data** — readmission
risk, deterioration, no-show, disease onset, cost. This is the ML most HLS organizations actually
build, and it fails in specific, well-documented ways that generic ML training does not warn you
about.

```mermaid
flowchart LR
  Frame["1. Frame<br/>prediction or causal?"] --> Label["2. Define the label<br/>(and hunt for leakage)"]
  Label --> Feat["3. Features<br/>(OMOP/FHIR, temporal windows)"]
  Feat --> Val["4. Validate<br/>(temporal + external)"]
  Val --> Eval["5. Evaluate<br/>(calibration, PPV, subgroups)"]
  Eval --> Deploy["6. Deploy<br/>(threshold + workflow)"]
```

## 1. Prediction is not causation — and the difference is clinical

The single most consequential framing error in clinical ML: a model that **predicts** an outcome
gets interpreted as telling you **what to do about it**. They are different questions and need
different methods.

- *"Which patients will be readmitted?"* — prediction. Supervised ML is the right tool.
- *"Will this intervention reduce readmission?"* — causal. Needs a
  [comparative-effectiveness design](../05-data-platforms/06-ohdsi-study-package.md) (or a trial),
  not a classifier.

The classic illustration: a model may learn that asthmatic patients presenting with pneumonia have
*lower* mortality — true in the data, because they are triaged straight to intensive care. Acting
on it as if it were causal inverts the correct clinical decision. **A predictive model reflects the
care system that generated its data, including the interventions that already worked.** If someone
asks a predictive model a causal question, the answer is a different study design, not a better
model.

## 2. The label problem, and leakage

Most clinical ML failures are label failures, not algorithm failures.

- **Define the outcome precisely** — "readmission" means which window, which admission types,
  transfers included or not? An imprecise label produces a model that predicts an artifact of your
  cohort definition. The [OHDSI cohort-definition discipline](../05-data-platforms/06-ohdsi-study-package.md)
  applies directly.
- **Label leakage** is the dominant silent killer: a feature that encodes the outcome. A discharge
  disposition code, a billing code assigned at the end of the encounter, or a medication only
  ordered after diagnosis will all yield superb development performance and useless deployment
  performance, because at prediction time they don't exist yet.
- **The fix is a prediction-time discipline**: for every feature, ask *would this value be
  available, with this value, at the moment the model actually runs?* Anything else is leakage.
- **Patient overlap is leakage too.** Repeat admissions put the same person in training and
  test, and the model can recognise the patient rather than learn the risk. Assign all of a
  patient's encounters to one side (for example with scikit-learn's `GroupKFold` or
  `GroupShuffleSplit` on patient ID), including inside cross-validation.
- **Proxy labels carry bias** — see [AI risk & mitigation](./08-ai-risk-mitigation.md) for why
  choosing cost as a stand-in for need embedded racial bias in a widely deployed algorithm.

### Censoring and competing risks

A binary label assumes you know what happened to everyone by the end of the horizon. Often you
do not. A patient who transfers, changes insurer or is readmitted elsewhere is **censored**;
counting them as "no event" understates risk, and dropping them biases the cohort if those
lost differ from those followed. Death is a **competing risk**: a patient who dies on day 10
cannot be readmitted on day 20, and labelling them "not readmitted" teaches the model that
some of the sickest patients are low-risk.

Decide before modelling. For a fixed horizon with little, roughly random loss, a binary
outcome is workable if you report how many were censored. When follow-up varies or time
matters, use a time-to-event model (Cox regression, discrete-time or survival forests), or
weight complete cases by the inverse probability of censoring. For competing events, model
cumulative incidence (a cause-specific or Fine-Gray approach) or predict a composite such as
death or readmission if that is the decision being supported. A Kaplan-Meier estimate that
treats death as censoring overstates the incidence of the other event.

## 3. Features from clinical data

- **Source from a standard model where possible.** Building features off [OMOP](../02-interoperability/04-omop-cdm.md)
  rather than raw source schemas means the feature definitions port across sites — the same
  property that makes OMOP valuable for research makes models reproducible.
- **Everything is temporal.** Define an explicit observation window (lookback) and prediction
  horizon, and enforce that no feature crosses the index date.
- **Missingness is informative — and that is a trade-off, not a free feature.** A lab that was
  never ordered tells you the clinician didn't suspect the condition; this is *informative
  presence*. Two honest options:
  - **Model the measurement process** (missing-value indicators, counts or recency of tests). This
    is the most common approach in the literature and usually improves internal performance —
    but it is exactly what **ties the model to local ordering practice**. The indicator encodes
    who orders which test and when, which differs between sites and changes over time, including
    in response to the model itself once clinicians see its output (Groenwold calls this "the
    curse of knowing").
  - **Impute without indicators** (mean, median or multiple imputation). This discards the
    signal in the ordering pattern and usually costs some internal performance, but the model
    leans on physiology rather than workflow and tends to transport better.

  Decide with evidence: fit both, and compare them on **temporal and external** validation, not
  on the internal split. Whatever you choose, the imputation at inference must be identical to
  training — a value that is "missing" at 03:00 because the result has not posted yet is not
  the same event as a test that was never ordered.
- **Beware site-specific artifacts.** Local coding habits, EHR configuration, and even scanner or
  analyzer models become features the model happily learns and that don't generalize.

## 4. Validation that survives deployment

A random train/test split is the wrong default for clinical data, because deployment is always
**forward in time and often at another site**:

| Strategy | What it tests | When required |
| --- | --- | --- |
| **Random split** | Almost nothing about deployment | Early iteration only |
| **Temporal validation** | Train on earlier period, test on later — does it survive practice change? | Always |
| **External / multi-site** | Does it survive a different population and coding practice? | Before any deployment beyond the development site |

A temporal split does not by itself separate patients: someone admitted in both periods is in
both sets. Exclude returning patients from the test set, or report new and returning patients
separately. In external validation, check for patients shared between sites.

The [Wong et al. sepsis validation](./08-ai-risk-mitigation.md) is the cautionary case: internally
reported AUC in the 0.76–0.83 range, externally measured at **0.63** with **33% sensitivity**.
Vendor-reported performance is a hypothesis about your site, never a result.

## 5. Evaluation: the metrics that decide whether it helps

**Discrimination is not enough.** AUROC answers "can it rank patients?" — necessary, and routinely
over-reported at the expense of everything that determines clinical usefulness:

- **Calibration** — do predicted probabilities match observed frequencies? A model saying "20%
  risk" for a group where 60% have the event is dangerously miscalibrated even at excellent AUROC.
  Clinicians act on the number, so calibration is what makes a risk score safe to use. Check the
  calibration curve, and re-check it after any population shift.
- **Precision (PPV) at the actual operating threshold.** Lead with this. It is what clinicians
  experience — how many alerts they chase per true case — and the direct link to
  [alert fatigue](../08-integration/04-realtime-streaming-analytics.md). It is the number to
  put in front of a clinical stakeholder rather than any area-under-a-curve.
- **Net benefit / decision curve analysis** — evaluates whether acting on the model beats
  treat-all or treat-none across the range of thresholds clinicians would plausibly use. The
  closest single answer to "is this clinically worth deploying?"
- **AUROC and AUPRC, with their limits.** AUROC does not depend on prevalence, so the same AUROC
  can sit on top of a very different PPV when the outcome is rare — it cannot tell you the alert
  burden. AUPRC does depend on prevalence, which makes it more informative about that burden but
  not comparable across populations with different event rates (always report it next to the
  prevalence, its no-skill baseline). Do not treat AUPRC as simply "the right metric for
  imbalanced data": McDermott and colleagues (2024) show it is not generally superior under
  class imbalance and can favour improvements in subgroups where the outcome is more frequent,
  which can widen disparities. Both are summaries over thresholds you will never use; the
  decision is made at one.
- **Subgroup performance** — stratified by age, sex, race/ethnicity, and site. A release gate, per
  [AI risk & mitigation](./08-ai-risk-mitigation.md), not a follow-up study.

### Worked example: what a 2% outcome does to an alert

A deterioration model runs on 1,000 patients with a 2% event rate. At the chosen threshold it
has 80% sensitivity and 90% specificity — numbers that look strong.

| Quantity | Calculation | Result |
| --- | --- | --- |
| Events | 1,000 × 0.02 | 20 |
| True positives | 20 × 0.80 | 16 |
| False positives | 980 × 0.10 | 98 |
| Alerts | 16 + 98 | 114 |
| **PPV** | 16 / 114 | **14%** |
| Alerts per true case | 114 / 16 | about 7 |
| Missed events | 20 − 16 | 4 |

Net benefit weighs false alarms by the odds of the threshold probability `p_t` — the
risk at which a clinician would just be willing to act:
`net benefit = TP/N − FP/N × p_t / (1 − p_t)`.

| Threshold `p_t` | Model | Act on everyone | Act on no one |
| --- | --- | --- | --- |
| 10% (one true case is worth 9 false alarms) | 0.016 − 0.098 × 0.111 = **+0.005** | 0.02 − 0.98 × 0.111 = −0.089 | 0 |
| 20% (worth 4 false alarms) | 0.016 − 0.098 × 0.25 = **−0.009** | 0.02 − 0.98 × 0.25 = −0.225 | 0 |

The same model at the same operating point is worth using if the response is cheap (a nurse
re-check: about 5 net true positives per 1,000 patients) and worse than doing nothing if the
response is costly enough that clinicians would only act at 20% risk. That is a conversation
about the intervention, not about the model — and no AUROC will surface it.

**On class imbalance:** resist aggressive resampling as a reflex. Oversampling and class weighting
distort predicted probabilities and therefore **break calibration** — often trading the metric that
matters for one that doesn't. Prefer keeping the natural prevalence and choosing the threshold
deliberately.

## 6. Deployment and reporting

- **The threshold is a clinical decision, not a default.** 0.5 is arbitrary. Choose it from the
  cost asymmetry between a missed case and a false alarm, with clinical stakeholders, and revisit
  it after observing real alert volume.
- **Workflow integration decides adoption**, exactly as with [imaging AI](./01-medical-imaging.md)
  and the [documentation-burden](../08-integration/07-ehr-usability-documentation-burden.md)
  constraint: a score that requires leaving the EHR will not be used.
- **Report to a standard.** **TRIPOD+AI** (BMJ, April 2024) is the current reporting guideline for
  clinical prediction models using regression *or* machine learning, superseding TRIPOD 2015. Even
  for an internal model that will never be published, its checklist is an excellent completeness
  test — and it aligns closely with the evidence a [regulated AI artifact](./07-regulated-ai-artifacts.md)
  package needs.
- **Reuse the OHDSI stack when you're already on OMOP.** The **PatientLevelPrediction** package
  ([OHDSI end-to-end](../05-data-platforms/06-ohdsi-study-package.md)) implements this whole
  pipeline against the CDM with the validation discipline built in — and produces a study package
  that runs unchanged at other sites, which is external validation nearly for free.

## 7. From validated model to proven benefit

A model that passes external validation has shown it can *predict*. Whether deploying it
*helps* is a separate, causal question, answered in stages.

```mermaid
flowchart LR
  Val["Retrospective<br/>validation"] --> Silent["Silent mode<br/>live data, hidden output"]
  Silent --> Pilot["Supervised pilot<br/>one unit, human factors"]
  Pilot --> Impact["Impact study<br/>outcomes versus control"]
  Impact --> Mon["Monitored<br/>routine use"]
  Mon -.->|"drift or new site"| Silent
```

**How much data is enough?** A rule of thumb such as "10 events per variable" ignores the
outcome prevalence and how well the model is expected to fit. Use the published criteria
instead:

- *Development*: Riley and colleagues (BMJ 2020) set out how to calculate the minimum sample
  size from the outcome prevalence, the number of candidate predictor parameters and the
  anticipated model fit, so as to minimise overfitting and estimate key parameters precisely;
  the `pmsampsize` package implements the criteria.
- *External validation*: Riley and colleagues (Statistics in Medicine 2021) size the study to
  estimate the observed/expected ratio, calibration slope, C-statistic and net benefit
  precisely. In their worked example with an expected event proportion of 1.8%, at least
  **9,835 participants (177 events)** were needed, driven by the calibration-slope criterion —
  which they expect will often be the binding one — and 6,443 participants (116 events) for net
  benefit at an 8% threshold. `pmvalsampsize` implements it.

The practical reading: for a rare outcome, plan validation and silent-mode periods by **number
of events**, not calendar time. A ward with two events a month cannot validate a model in a
quarter, whatever the dashboard shows.

**Silent (shadow) mode.** The model runs on live, prospective data in the production pipeline,
but clinicians do not see its output, so it cannot influence care. This is the cheapest place
to find what retrospective data hid: features that arrive late or not at all at prediction
time, a shifted case mix, a changed data format. Kwong and colleagues describe a model whose
AUC fell from 0.90 to 0.50 on silent-trial data until shifts in age distribution and imaging
format were corrected. Record, at minimum: feature availability and latency at the moment of
scoring, the score distribution, calibration, alert volume at the candidate threshold, and
subgroup performance. Decide in advance, with ethics input, what happens if the silent model
flags a patient at very high risk.

**Recalibration at a new site.** Discrimination usually travels better than calibration: a
new site has a different baseline risk and case mix. Check calibration first, then update in
order of increasing data need:

1. **Recalibration-in-the-large** — adjust only the intercept so that mean predicted risk
   matches the observed event rate.
2. **Logistic recalibration** — re-estimate intercept and slope on the logit of the original
   prediction. A slope below 1 means the original predictions were too extreme.
3. **Refit or extend** — only when there are enough local events to support it; otherwise you
   trade a calibration problem for an overfitting problem.

```python
import numpy as np
from sklearn.linear_model import LogisticRegression

# p: original model's predicted risks at the new site; y: observed outcomes (0/1)
lp = np.log(p / (1 - p)).reshape(-1, 1)           # logit of the original prediction
recal = LogisticRegression(alpha=0).fit(lp, y)    # no penalty; scikit-learn 1.10 or later
                                                  # (1.8-1.9: C=np.inf)
slope, intercept = recal.coef_[0, 0], recal.intercept_[0]
p_site = recal.predict_proba(lp)[:, 1]            # recalibrated risk for this site
```

A recalibrated model is a **new model version**: it goes through
[change control](./07-regulated-ai-artifacts.md), and the threshold must be re-derived because
the same number now means a different risk.

**Impact study.** After go-live the question is whether outcomes improve. Options, in
descending strength: randomising patients or clinicians; cluster or stepped-wedge rollout
across units (often the most practical, because units go live in sequence anyway); and
before-after comparison, which is the weakest because practice and case mix change over the
same period. Evidence so far is thinner than the number of deployed models suggests. One of
the better-known studies, the prospective multi-site evaluation of the TREWS sepsis system,
found that patients whose alert was confirmed by a provider within three hours had lower
adjusted in-hospital mortality (3.3 percentage points absolute) than those whose alert was not
— an association from a cohort design, not a randomised effect. Report early live evaluation
to **DECIDE-AI** and trials to **CONSORT-AI**.

**The failure mode unique to this stage** is the feedback loop: once clinicians act on alerts,
treated patients stop having the outcome, so the deployed model appears to lose accuracy and
any retraining on post-deployment data learns from labels the model itself changed (see
[AI risk & mitigation](./08-ai-risk-mitigation.md)). Keep a record of which predictions were
shown and acted on, so later evaluation can account for it.

## Lab

No hosted lab — a self-contained exercise (about an hour) with a calculator or notebook. If
you already run OMOP, repeat steps 1-3 on your own cohort with
[PatientLevelPrediction](https://ohdsi.github.io/PatientLevelPrediction/).

1. A 30-day readmission model is applied to 5,000 discharges with a 12% event rate. At the
   proposed threshold it has 60% sensitivity and 85% specificity. Build the table from the
   worked example: true and false positives, PPV, alerts per true case, missed events.
2. Compute net benefit for the model, "act on everyone" and "act on no one" at thresholds of
   10%, 20% and 30%. At which thresholds is the model worth using?
3. The care-transitions team can handle 400 follow-up calls per 5,000 discharges. Does the
   alert volume fit? If not, what happens to sensitivity when you raise the threshold to fit it?
4. A second hospital has an 8% readmission rate. Which recalibration step would you try first,
   and what would you need to see before refitting?
5. That hospital has 90 discharges a week. Using the events-based reasoning above, estimate how
   long a silent-mode period must run to see roughly 200 events.

You are finished when you can state, in one sentence a nurse manager would accept, how many
calls the team makes for each patient who would truly have been readmitted.

## Design guidance

1. **Ask whether the question is predictive or causal** before choosing any method.
2. **Audit every feature for prediction-time availability** — leakage is the default failure, not
   the exotic one.
3. **Never ship on a random split.** Temporal validation always; external validation before
   deployment beyond the development site.
4. **Report calibration, PPV-at-threshold and net benefit alongside AUROC** — and lead with them
   when talking to clinicians.
5. **Treat missingness handling as a transportability decision.** Indicators buy internal
   performance by encoding local ordering practice; test that choice on external data.
6. **Size validation by events, not by months**, using published sample-size criteria.
7. **Run silent mode before any clinician sees a score**, and recalibrate — as a controlled new
   version — before go-live at each new site.
8. **Plan the impact study before go-live.** A stepped rollout designed in advance is evidence;
   the same rollout analysed afterwards is an anecdote.

## Check yourself

1. A model finds that asthmatic pneumonia patients have lower mortality. Why is acting on this
   clinically dangerous, and what does it reveal about predictive models generally?
2. Your model has AUROC 0.88 on a random split. Name two validation steps still required before
   deployment, and the two quantities you would report at the operating threshold for a
   2%-prevalence outcome.
3. Why can aggressive oversampling to fix class imbalance make a clinical model *less* useful even
   when it improves a headline metric?
4. Why is AUPRC not automatically the better metric for a rare outcome, and what must be reported
   with it?
5. What does adding missing-value indicators gain and what does it cost? Which validation tells
   you whether the trade was worth it?
6. In the worked example, why is the same model beneficial at a 10% threshold and harmful at 20%?
7. What is silent mode, what does it catch that retrospective validation cannot, and why should
   its length be planned in events?
8. What are the three recalibration steps at a new site, and why must the threshold be re-derived
   afterwards?

## Further reading

- [TRIPOD+AI statement (BMJ, 2024)](https://www.bmj.com/content/385/bmj-2023-078378)
- [Van Calster et al., Calibration: the Achilles heel of predictive analytics (BMC Medicine, 2019)](https://doi.org/10.1186/s12916-019-1466-7)
- [Vickers, Van Calster & Steyerberg, A simple, step-by-step guide to interpreting decision curve analysis (2019)](https://doi.org/10.1186/s41512-019-0064-7)
- [McDermott et al., A Closer Look at AUROC and AUPRC under Class Imbalance (2024)](https://arxiv.org/abs/2401.06091)
- [Groenwold, Informative missingness in electronic health record systems: the curse of knowing (2020)](https://doi.org/10.1186/s41512-020-00077-0) · [Sisk et al., Informative presence and observation in routine health data (JAMIA, 2021)](https://doi.org/10.1093/jamia/ocaa242)
- [Riley et al., Calculating the sample size required for developing a clinical prediction model (BMJ, 2020)](https://doi.org/10.1136/bmj.m441) · [Riley et al., Minimum sample size for external validation (Statistics in Medicine, 2021)](https://doi.org/10.1002/sim.9025) · [pmsampsize](https://cran.r-project.org/package=pmsampsize) · [pmvalsampsize](https://cran.r-project.org/package=pmvalsampsize)
- [Kwong et al., The silent trial — the bridge between bench-to-bedside clinical AI applications (2022)](https://doi.org/10.3389/fdgth.2022.929508)
- [Vasey et al., DECIDE-AI reporting guideline (Nature Medicine, 2022)](https://doi.org/10.1038/s41591-022-01772-9) · [CONSORT-AI extension (BMJ, 2020)](https://doi.org/10.1136/bmj.m3164)
- [Adams et al., Prospective, multi-site study of patient outcomes after implementation of the TREWS early warning system for sepsis (Nature Medicine, 2022)](https://doi.org/10.1038/s41591-022-01894-0)
- [OHDSI PatientLevelPrediction](https://ohdsi.github.io/PatientLevelPrediction/)
- [AI risk & mitigation](./08-ai-risk-mitigation.md) · [MLOps & model governance](./04-mlops-governance.md) · [OHDSI end-to-end](../05-data-platforms/06-ohdsi-study-package.md)
