# Real-time streaming clinical analytics

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish EHR-polled scoring from device-streamed scoring, and say which deployed sepsis systems actually use.
- Describe the medical-device integration layer a waveform-level design depends on.
- Treat alert burden as a primary requirement and calculate it from sensitivity, specificity and prevalence.
- Read the published evidence for deterioration alerts without over-claiming, and place the regulatory question correctly.

## Two designs that get confused

[Event-driven patterns](./01-event-driven.md) covers discrete events. Continuous clinical
scoring looks similar on a slide but comes in two different shapes.

**EHR-polled scoring.** The model reads what is already charted in the EHR (vital signs,
laboratory results, orders, history) and recomputes on a schedule. This is how the widely
deployed sepsis tools work. The Epic Sepsis Model evaluated by Wong and colleagues was
calculated every 15 minutes from routinely recorded EHR data. Duke's Sepsis Watch, as
described at its 2018 launch, pulled from the record every 5 minutes and sent alerts to
rapid-response nurses. No bedside-monitor stream is involved, and the latency that matters is
how late data is charted, not how fast the pipeline runs.

**Device-streamed scoring.** The model consumes monitor output directly: numeric vitals every
few seconds, or waveforms (ECG, arterial pressure, plethysmography) at high sample rates. This
is the design for arrhythmia detection, haemodynamic instability and similar problems where
the signal lives between chart entries. It needs a streaming platform and a device
integration layer.

```mermaid
flowchart TB
  subgraph Polled["EHR-polled design"]
    EHR["EHR<br/>charted vitals, labs, orders"] -->|"scheduled read"| Score1["Scoring job<br/>every few minutes"]
  end
  subgraph Streamed["Device-streamed design"]
    Mon["Bedside monitors"] --> DI["Device integration layer<br/>patient association, time sync"]
    DI --> Bus["Streaming platform"]
    Bus --> Score2["Stream scoring<br/>windowed features"]
  end
  Score1 --> Logic["Alert logic<br/>persistence, suppression"]
  Score2 --> Logic
  Logic --> Deliver["Delivery<br/>EHR alert, CDS Hooks, response team"]
  Logic --> Lake["Lakehouse<br/>audit and retraining"]
```

Choose the polled design unless the clinical question truly needs sub-minute data. It is
cheaper, it uses data clinicians have validated, and it is what the evidence base describes.

## The device integration layer

Monitors do not publish to Kafka. Between the bedside and your stream sits a layer that
hospitals usually already own (device-integration middleware feeding the EHR flowsheet) and
that an architect must understand before promising real-time anything:

- **Protocol normalization.** Each manufacturer speaks its own protocol. IHE's Devices domain
  defines the common form: the **Device Enterprise Communication (DEC)** profile, in which a
  Device Observation Reporter maps proprietary device data to consistent
  [HL7v2](../02-interoperability/00-hl7v2.md) observation messages for consumers such as the
  EHR, with ISO/IEEE 11073 nomenclature for the parameters and UCUM for units. Waveform
  Communication Management extends DEC for near-real-time waveforms, and Alert Communication
  Management carries device alarms to people.
- **Patient-device association.** A monitor knows its bed, not its patient. Binding the
  stream to the right patient identity (and unbinding it at transfer) is the step that fails
  most dangerously: a correct score attached to the wrong patient.
- **Time.** Device clocks drift. DEC stamps data with enterprise time; your features must use
  event time, not arrival time.
- **Validation.** Typically a nurse validates device values before they become
  part of the chart. A stream taken before validation contains artifacts (a dislodged probe,
  a patient being moved) that the charted record does not.

## Alert burden is the primary requirement

A deterioration alert competes for attention with every other alarm on the unit. If most
alerts are false, clinicians learn to dismiss them, and the true ones are dismissed with them.
The published record is sobering:

- **External validation of the Epic Sepsis Model, version 1** (Wong et al., *JAMA Internal
  Medicine* 2021; 38,455 hospitalizations at one academic system, sepsis in 7%): area under the curve
  0.63, sensitivity 33%, specificity 83%, positive predictive value 12% at the threshold
  studied.
- **Version 2 is a different model.** In 2022 Epic revised it: it now
  [recommends training on local data](https://www.statnews.com/2022/10/03/epic-sepsis-algorithm-revamp-training/),
  changed its sepsis-onset definition and relies less on antibiotic orders. A prospective
  validation at four health systems (Wong et al., *JAMA Network Open*, 2026; 227,091 inpatient
  encounters) found encounter-level AUROC of 0.82 to 0.92, against 0.65 to 0.84 for version 1,
  but positive predictive value of only 0.13 to 0.26 at a threshold giving 60% sensitivity,
  with wide variation between sites. Ask which version a hospital runs.
- **Earlier home-grown systems** did no better. Duke's first system sometimes alarmed up to
  100 times a day for one patient; a system at the Hospital of the University of Pennsylvania
  was switched off in 2017 after it failed to improve outcomes, partly because it flagged
  patients staff were already watching.
- **TREWS** (Adams et al., *Nature Medicine* 2022) is the strongest positive result: a
  prospective cohort across five hospitals with 590,736 patients monitored. Among 6,877
  sepsis patients flagged before antibiotics, those whose alert was confirmed by a clinician
  within three hours had lower adjusted in-hospital mortality (relative reduction 18.7%). It
  is observational, not randomized, and several authors hold interests in the vendor. That
  company, Bayesian Health, received an FDA clearance for a sepsis flagging device in 2026
  (see the regulatory note).
- **Retrospective studies report much better numbers.** SepsisAI (Gupta et al., *PLOS Digital
  Health* 2024) headlines a 3.18% false-alarm ratio and a median four-hour lead time. That ratio
  comes from a test set that is half sepsis cases, drawn from the PhysioNet 2019 challenge data.
  On the authors' second test set, built at the dataset's 7.2% sepsis prevalence, the positive
  predictive value was 70.21%: about 30% of alerts were false, roughly ten times the headline.
  Neither is a deployed system. Treat such figures as an upper bound until a prospective
  evaluation exists.

### Worked example: what the Wong numbers mean on a ward

These are the 2021 results for version 1 of the Epic model; the arithmetic is the point.

| Quantity | Value | Source or arithmetic |
| --- | --- | --- |
| Hospitalizations | 38,455 | reported |
| With sepsis | 2,552 (7%) | reported |
| Hospitalizations that alerted | 6,971 (18%) | reported |
| Alerted and had sepsis | about 843 | 33% of 2,552 |
| Alerted without sepsis | about 6,128 | 6,971 − 843 |
| Sepsis never alerted | 1,709 (67%) | reported |
| Evaluations per true case | about 8 | 6,971 ÷ 843; reported as 8 |

Nearly one hospitalization in five generated an alert, seven of every eight alerts were false,
and two thirds of sepsis cases produced none. Do this arithmetic with the customer's own
prevalence and the model's operating point **before** building anything; it decides whether
the project is worth doing.

For a model you have not deployed, work forward from its sensitivity and specificity. With `N`
patients, true alerts are `sensitivity x prevalence x N` and false alerts are
`(1 - specificity) x (1 - prevalence) x N`. At 97.05% sensitivity and 96.75% specificity, per
1,000 patients at 7% prevalence that is about 68 true and 30 false alerts (31% false). At 2%
prevalence the same model gives about 19 true and 32 false (62% false).

### Reducing alerts by requiring persistence

A common way to reduce false alarms is to alert on a sustained pattern instead of a
single crossing. SepsisAI's rule is a concrete example: a *warning* whenever the hourly score
crosses 0.5, an *alert* only after three warnings inside a five-hour window. On its test data
single warnings had a 21.39% false-alarm ratio and the persistence rule 3.18% (both on the
balanced set, so the ward figures would be far higher). Per patient:

```python
from collections import deque

WINDOW_HOURS, WARNINGS_NEEDED, THRESHOLD = 5, 3, 0.5

def make_alerter():
    recent = deque()                     # (event_time, is_warning) for one patient
    def on_score(event_time, score):
        if recent and event_time <= recent[-1][0]:
            raise ValueError("late or duplicate score: handle it explicitly")
        recent.append((event_time, score >= THRESHOLD))
        while (event_time - recent[0][0]).total_seconds() >= WINDOW_HOURS * 3600:
            recent.popleft()
        return sum(flag for _, flag in recent) >= WARNINGS_NEEDED
    return on_score
```

With hourly scores the window holds five of them. The code requires scores in event-time
order; late or corrected charting is normal, so decide whether to re-run the window from the
stored scores instead of rejecting them.

The trade-off is explicit: persistence buys specificity with lead time and sensitivity, because
a short or sparsely charted deterioration never collects three warnings. Measure both losses. Add a lock-out after
an alert fires (so one episode produces one alert), suppression for patients already on a
sepsis pathway, and an explicit state for "no recent data", which is different from "normal".

## Architecture components

- **Ingestion.** A scheduled FHIR or database read for the polled design; a device feed into
  Kafka, Kinesis or Event Hubs for the streamed one (see
  [event streaming](./09-event-streaming-modern-infra.md)), keyed by patient.
- **Feature timing.** Use the time a specimen was collected or a vital was taken, and make
  only data that had actually arrived available to the model. Training on result times that
  the live system will not have is the classic leakage error (see
  [clinical predictive modeling](../06-ai-ml/09-clinical-predictive-modeling.md)).
- **Scoring and alert logic** as separate, versioned components. The threshold and persistence
  rule change more often than the model.
- **Delivery into the workflow.** An EHR-native alert, a [CDS Hooks](./00-ehr-integration.md)
  card, or a work-list for a response team. Sepsis Watch routed alerts to rapid-response
  nurses who triage before a physician is interrupted, and TREWS reports that most alerts
  were evaluated by a clinician. Who receives the alert is a design decision as important as
  the model.
- **Explanation.** Show which inputs drove the score so the clinician can judge it quickly.
- **Feedback and audit.** Store every score, alert, acknowledgement and outcome in the
  lakehouse. It is the evidence for monitoring, retraining and regulators.

## What breaks

- **Late charting.** A model scored on data entered an hour after the fact alerts an hour late,
  whatever the pipeline latency.
- **Wrong-patient streams** from a missed device re-association at transfer.
- **Alerts for patients already being treated**, which add burden and no value.
- **Silent failure.** If scoring stops, the absence of alerts looks like a quiet shift. Monitor
  score freshness per unit and tell clinicians when the system is down.
- **Drift.** Case mix, lab methods and charting practice change; the Wong study is what an
  unmonitored gap between vendor claims and local performance looked like. See
  [MLOps and model governance](../06-ai-ml/04-mlops-governance.md).

## Regulatory note

Software that predicts sepsis or deterioration for an individual patient and drives a clinical
action is likely a medical device. In April 2024 the FDA granted De Novo classification
(DEN230036, Class II) to Prenosis's Sepsis ImmunoScore, widely reported as the first
authorization of an AI-based sepsis tool, which creates a predicate for later products. On
30 April 2026 the FDA cleared Bayesian Health's Sepsis Flagging Device under 510(k)
[K250680](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPMN/pmn.cfm?ID=K250680)
(product code SAK), with ImmunoScore as the predicate. Its summary describes continuously
monitoring software that analyzes EHR data to aid early detection or risk prediction of sepsis
within 24 hours, whether or not sepsis is already suspected. Continuous EHR-based scoring is
therefore now a cleared device category in practice, not only a research design. Whether a hospital's own
model or an EHR vendor's embedded score falls under device regulation depends on the FDA's
clinical-decision-support guidance; work through [FDA SaMD](../06-ai-ml/05-fda-samd.md) before
assuming either answer, and build versioned data, reproducible training and monitored
performance from the start.

## Lab

No lab repository covers this chapter. A self-contained exercise with public data:

1. Download the [PhysioNet 2019 challenge data](https://physionet.org/content/challenge-2019/)
   (hourly ICU records with a sepsis label).
2. Score each hour with any simple rule or model, then apply the persistence alerter above.
3. Report alerts per 100 patient-days, the false-alarm ratio and median lead time for a single
   threshold and for the 3-in-5 rule. Explain the trade you observe.

## Design guidance

1. **Start with the alert-burden arithmetic**, using local prevalence and the model's real operating point.
2. **Prefer EHR-polled scoring**; move to device streams only when the clinical question needs them, and then design the device integration layer first.
3. **Separate the model from the alert policy**, and require persistence, lock-out and suppression.
4. **Decide who receives the alert and what they do next** before choosing technology.
5. **Monitor freshness, alert volume and local performance continuously**, and fail visibly.
6. **Assume device regulation applies** until the SaMD analysis says otherwise.
7. **Demand prospective evidence.** Retrospective challenge-data results are not deployment results.

## Check yourself

1. How do widely deployed sepsis models obtain their inputs, and how often are they recalculated in the two examples given?
2. What does the device integration layer do that a streaming platform does not?
3. Using the Wong figures, roughly how many alerted hospitalizations were there per true sepsis case, and what share of sepsis cases never alerted?
4. What does a persistence rule trade away to reduce false alarms?
5. Why is the SepsisAI false-alarm figure not evidence about a deployed system?

## Further reading

- Wong et al., [External validation of a widely implemented proprietary sepsis prediction model](https://pmc.ncbi.nlm.nih.gov/articles/PMC8218233/), *JAMA Intern Med* 2021
- Wong et al., [Multicenter prospective validation of an updated proprietary sepsis prediction model](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2845595), *JAMA Netw Open* 2026
- Adams et al., [Prospective, multi-site study of patient outcomes after implementation of the TREWS early warning system](https://doi.org/10.1038/s41591-022-01894-0), *Nat Med* 2022
- Gupta et al., [SepsisAI](https://journals.plos.org/digitalhealth/article?id=10.1371%2Fjournal.pdig.0000569), *PLOS Digit Health* 2024 (retrospective)
- IEEE Spectrum, [Hospitals roll out AI systems to keep patients from dying of sepsis](https://spectrum.ieee.org/hospitals-roll-out-ai-systems-to-keep-patients-from-dying-of-sepsis) (2018)
- IHE [Devices domain](https://www.ihe.net/ihe_domains/devices/) · [Device Enterprise Communication](https://wiki.ihe.net/index.php/Device_Enterprise_Communication)
- FDA [De Novo decision summary DEN230036](https://www.accessdata.fda.gov/cdrh_docs/pdf23/DEN230036.pdf) · [510(k) K250680 summary](https://www.accessdata.fda.gov/cdrh_docs/pdf25/K250680.pdf)
- [Failure-mode case studies](../10-sa-craft/05-failure-mode-case-studies.md) · [EHR usability & documentation burden](./07-ehr-usability-documentation-burden.md)
