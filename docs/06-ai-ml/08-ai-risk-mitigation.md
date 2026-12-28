# AI risk & mitigation in healthcare

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Use the NIST AI Risk Management Framework's four functions to structure health-AI risk work.
- Name the specific ways clinical AI fails, and the concrete architectural mitigation for each.
- Recognize proxy-variable bias and distribution shift in a real system before they cause harm.
- Run an AI incident from detection through containment, patient lookback and reporting.

## The substance behind the risk file

[Regulated AI artifacts](./07-regulated-ai-artifacts.md) tells you a **risk file** is a required
deliverable and shows its shape. This chapter is what goes *in* it: the actual taxonomy of how
clinical AI fails, and what you build to prevent each failure. [Ethics in health informatics &
AI](../03-compliance/10-informatics-ethics.md) covers whether you *should* build something; this
covers what breaks once you have.

## NIST AI RMF: the organizing frame

The **NIST AI Risk Management Framework (AI 100-1)** is the de-facto vocabulary for AI risk work,
including in health, and it organizes everything into four functions:

```mermaid
flowchart LR
  Govern["GOVERN<br/>accountability, policy,<br/>culture — cuts across all"] --> Map
  Map["MAP<br/>context: intended use,<br/>population, what could go wrong"] --> Measure
  Measure["MEASURE<br/>quantify: performance,<br/>subgroups, drift"] --> Manage
  Manage["MANAGE<br/>act: mitigate, monitor,<br/>respond, retire"] --> Govern
```

NIST added a **Generative AI Profile (AI 600-1, July 2024)** layering GenAI-specific risks —
including *confabulation*, data privacy, information integrity, information security, and harmful
bias — on top of the base framework. It supplements AI 100-1 rather than replacing it: the base
gives you the governance process, the profile gives you the GenAI risk taxonomy.

**Version status (December 2026).** AI RMF 1.0, published in January 2023, is still the final
version. NIST released a draft 2.0 for public comment on 9 December 2026 (comments due 8 February
2027) and describes it as an update for readability and usability that keeps the overall
structure; NIST's own pages now title the framework the "SI Risk Management Framework" (SI for
"super intelligence"). It is the successor to the AI RMF rather than a second framework, and
that is the name to search for. Build on the four functions, and re-check the
[NIST framework page](https://www.nist.gov/itl/ai-risk-management-framework) before citing a
version in a contract or policy.

For an SA, the practical value is that **Govern/Map/Measure/Manage maps cleanly onto artifacts you
already owe** — Map produces the intended use statement and risk file, Measure produces the
validation plan and subgroup results, Manage produces the post-market monitoring plan and
change-control package.

### What a governance committee will ask about besides NIST

| Framework | What it is | How it fits |
| --- | --- | --- |
| [**ISO/IEC 42001:2023**](https://www.iso.org/standard/81230.html) | Certifiable management-system standard for AI | The organisational wrapper around Govern: policy, roles, internal audit, continual improvement |
| [**ISO/IEC 23894:2023**](https://www.iso.org/standard/77304.html) | Guidance on AI risk management, building on ISO 31000; not a certification standard | An alternative or companion vocabulary to Map, Measure and Manage. It does not replace ISO 14971 for a medical device |
| [**Joint Commission and CHAI guidance**](https://digitalassets.jointcommission.org/api/public/content/dcfcf4f1a0cc45cdb526b3cb034c68c2) on the Responsible Use of AI in Healthcare (September 2025) | Voluntary guidance for healthcare organisations in seven elements: governance; patient privacy and transparency; data security and use; ongoing quality monitoring; voluntary, blinded safety-event reporting; risk and bias assessment; education and training | The closest thing to a hospital-facing checklist. The Joint Commission has since launched a voluntary certification |

Map one set of controls to all of them rather than running a programme per framework.

## The health-AI risk taxonomy

| Risk | How it shows up in health | Architectural mitigation |
| --- | --- | --- |
| **Proxy / label bias** | The label you can measure isn't the thing you care about | Interrogate the label before the model; test the proxy against the true target across subgroups |
| **Distribution shift / drift** | Population, coding practice, instruments, or care patterns change post-deployment | Drift monitoring with a numeric trigger; scheduled re-validation independent of drift alarms |
| **Subgroup underperformance** | Aggregate accuracy hides worse performance for an under-represented group | Subgroup evaluation as a release gate; stratified monitoring in production |
| **Automation bias** | Clinicians defer to the model even when it is wrong | Human-factors testing with deliberately wrong outputs; independent assessment before the output is shown, where the workflow allows; monitor override and acceptance rates; avoid single-number outputs presented as verdicts |
| **Silent failure** | Model returns a plausible, wrong output with no error signal | Input range/sanity checks; confidence thresholds that emit an explicit "low confidence" state |
| **Alert fatigue from low precision** | A technically "good" model at population scale still floods clinicians | Choose the operating threshold to maximize positive predictive value or net benefit while keeping a clinically agreed minimum sensitivity; report both, since AUROC shows neither — see [streaming analytics](../08-integration/04-realtime-streaming-analytics.md) |
| **Privacy leakage / memorization** | A model reproduces training data, including PHI, in its output | Train in-boundary; de-identify training data; test for memorization; output filtering |
| **Adversarial input / prompt injection** | Malicious content in a note or document steers an LLM-based system | Treat retrieved content as untrusted data, never instructions; constrain tool permissions, require approval for actions and limit egress |
| **Feedback loops** | Model changes clinician behavior, which changes the data it is retrained on | Track the intervention's effect on the label; never retrain naively on post-deployment data |
| **Confabulation (GenAI)** | Fluent, confident, fabricated clinical content | Ground in retrieved sources ([RAG](./02-rag-clinical.md)); cite provenance; require human sign-off |

Showing the model's confidence or rationale may help usability, but it is not a proven control
for automation bias. In a randomized vignette study
([Jabbour et al., JAMA 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10731487)), image-based
explanations did not significantly offset the harm from systematically biased predictions.

## Worked example 1: proxy bias, and why it is the hardest to see

The landmark case is **Obermeyer et al. (Science, 2019)**, which dissected a commercial algorithm
used across US health systems to identify patients for extra care management. The algorithm
predicted **health care costs** as a stand-in for **health needs** — a reasonable-seeming proxy,
since sicker patients generally cost more. But less money is spent on Black patients at the same
level of illness, so the model inferred they were healthier. At a given risk score, Black patients
were substantially sicker than White patients; correcting the disparity would have raised the share
of Black patients flagged for additional help from **17.7% to 46.5%**. Reformulating the target to
combine cost with active chronic conditions **reduced the bias by around 84%**.

Nothing about the modeling was technically wrong. **The bias entered through the label**, before a
single line of training code — which is why proxy bias survives model-level fairness audits and why
the mitigation is to interrogate the target variable itself:

- Ask explicitly: *what do we actually care about, and what are we measuring instead?*
- Test whether the gap between proxy and true target differs by subgroup — that gap **is** the bias.
- Prefer a composite or more direct label even at some cost to measured accuracy.

## Worked example 2: performance that didn't survive contact with another hospital

**Wong et al. (JAMA Internal Medicine, 2021)** externally validated a widely deployed proprietary
sepsis prediction model across 38,455 hospitalizations. Against vendor-cited internal performance
in the 0.76–0.83 AUC range, the external result was **AUC 0.63**, with **sensitivity of 33%** — it
missed roughly two-thirds of sepsis cases — while still generating enough alerts that clinicians
would work through a large number of false positives per true case.

Two lessons an SA should carry: **internal validation does not transfer**, and a model can fail on
*both* axes at once — missing real cases while flooding clinicians — which is the combination that
destroys trust in every subsequent model the team deploys. External, site-specific validation
before go-live is the mitigation, and it is not optional. (See
[failure-mode case studies](../10-sa-craft/05-failure-mode-case-studies.md) for the same
analysis applied across other HLS domains.)

## GenAI- and agent-specific risks

Beyond the table above, LLM-based clinical systems add failure modes with no classical-ML analogue:

- **Confabulation with fluency.** A fabricated drug interaction stated in confident clinical prose
  is more dangerous than an obviously broken output, because it passes casual review. Grounding
  and provenance citation are the structural mitigation, not prompt instructions.
- **Prompt injection through clinical content.** A note, PDF, or retrieved document can carry text
  that an agent interprets as instructions. **Content retrieved from any source is data, never
  commands** — but the model cannot guarantee that separation, so the system must contain the
  effect of a successful injection with least-privilege tools, human approval for actions and
  egress limits. This matters most for
  [agentic systems](./03-agentic-ai.md) and [AI agents on FHIR](../02-interoperability/14-ai-agents-on-fhir.md)
  that hold real tool permissions.
- **Over-broad tool permissions.** An agent that can write to the chart is a different risk class
  than one that can only read. Scope tool access to the minimum the intended use requires.
- **Non-determinism complicates validation.** The same input can yield different outputs, so
  single-run validation proves less than it does for a deterministic model; evaluate distributions
  of behavior, and pin versions.

## AI incident response

Monitoring only helps if someone can act on it. An AI incident is any event where a model or
LLM system contributed, or nearly contributed, to harm: an unsafe recommendation, a sharp
performance drop after an update, biased output, another patient's data in an answer, or a
successful injection. The Joint Commission and CHAI guidance advises treating these like
patient-safety events and capturing them in the incident system the organisation already has.
In NIST terms this is part of Manage (subcategory 4.3).

```mermaid
flowchart LR
  Detect["Detect:<br/>monitor, clinician report,<br/>vendor notice"] --> Triage["Triage:<br/>assign severity and owner"]
  Triage --> Contain["Contain:<br/>disable, roll back<br/>or restrict"]
  Contain --> Lookback["Look back:<br/>find and review<br/>affected patients"]
  Lookback --> Report["Report and<br/>communicate"]
  Report --> Restore["Fix, re-validate,<br/>re-enable"]
  Restore --> Learn["Add to regression set<br/>and risk file"]
```

Agree severity levels before the first incident. The timings below are a starting point for a
governance committee, not a standard:

| Severity | Example | Containment |
| --- | --- | --- |
| **1** | Patient harmed or at immediate risk; PHI shown to the wrong person | Switch off at once; safety officer and privacy officer paged |
| **2** | Wrong output that could cause harm, not yet acted on; large calibration or alert-volume shift | Same day: roll back, or restrict to silent mode or the unaffected sites |
| **3** | Defect with no plausible patient effect | Fix through normal change control; record it |

**Containment is a design feature.** Provide a switch that the on-call clinical safety owner
can use without a deployment, a previous model version that still runs, and a written manual
workflow for when the tool is off. Show in the interface that it is off, so that silence is
not read as "low risk". Test all of this in a drill.

**Preserve, then look back.** Freeze the model, prompt, configuration and corpus versions, and
stop log rotation from deleting the affected period. Then query the audit log for every
prediction or answer produced by the faulty version in the exposure window, narrow to those the
fault could have changed, and have clinicians review them, starting with the highest risk. For a
model that *misses* cases, include the patients it did not flag: the harm is in the alerts that
never fired. A lookback is only possible if inputs, outputs, versions and patient identifiers
were logged from the start.

**Reporting duties** run in parallel with the fix and depend on the product and jurisdiction.
Regulatory and privacy staff make the call; the clock starts at awareness.

| Who and when it applies | Duty |
| --- | --- |
| US manufacturer of a marketed device ([21 CFR 803](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-803)) | 30 calendar days; 5 work days when remedial action is needed to prevent an unreasonable risk of substantial harm |
| US hospital or other device user facility (21 CFR 803.30) | Within 10 work days: a death to FDA and the manufacturer, a serious injury to the manufacturer (to FDA if the manufacturer is unknown) |
| EU MDR manufacturer (Article 87) | 15 days; 10 days for death or unanticipated serious deterioration; 2 days for a serious public health threat |
| EU AI Act high-risk system, once the obligations apply | The deployer informs the provider immediately, then others (Article 26(5)); the provider reports under Article 73 (see [EU AI Act](./06-eu-ai-act.md) for the device-AI split) |
| PHI disclosed improperly (US) | HIPAA breach assessment; if notifiable, without unreasonable delay and within 60 days of discovery (see [HIPAA](../03-compliance/00-hipaa.md)) |
| Not a regulated device and no PHI involved | Internal incident system; consider a de-identified report through a Patient Safety Organization |

Tell clinicians what happened, what not to rely on and what to do instead; tell affected
patients under the organisation's disclosure policy. Close the incident only when the case that
caused it is in the [regression set](./10-genai-app-stack.md), the risk file is updated, and
the version going back into service has passed validation again.

## Lab

No hosted lab — a self-contained exercise (about an hour) on a model you operate or are evaluating.

1. **Map.** Write one sentence for the intended use and one for the label. Is the label the thing
   you care about, or a proxy for it? Name the proxy gap.
2. **Measure.** Pick three rows from the risk taxonomy that apply. For each, write the metric, the
   subgroups you would stratify by, and the numeric trigger.
3. **Manage.** For each trigger, name the owner and the action (investigate, roll back, retire).
4. **Stress the vendor claim.** Take the headline performance number you were given and list what
   you would need to reproduce it locally: cohort definition, time period, prevalence, threshold.
5. **Govern.** Who can switch the model off at 02:00, and how would they know they should?

6. **Respond.** Tabletop this: a laboratory changes the units of one input and the model has
   under-scored patients for nine days. Write the severity, the containment step, the lookback
   query in words, and which reporting duties you would check.

Compare your answers with the Obermeyer and Wong cases above: would your plan have caught either?

## Design guidance

Mitigation practices that generalize:

1. **Interrogate the label before the model.** Most consequential bias enters through the target
   variable, not the algorithm.
2. **Validate externally, on your own population**, before deployment — vendor-reported performance
   is a hypothesis about your site, not a result. Silent-mode runs and site recalibration are
   covered in [clinical predictive modeling](./09-clinical-predictive-modeling.md).
3. **Make subgroup performance a release gate**, and monitor it stratified in production, not just
   in aggregate.
4. **Give every monitored risk a numeric trigger and a named owner** — an unowned dashboard is not
   a control (the same rule as [regulated AI artifacts](./07-regulated-ai-artifacts.md)).
5. **Optimize the operating threshold for clinical utility**, not for a headline discrimination
   metric: agree a minimum sensitivity with clinicians, maximize precision or net benefit within
   it, and report both.
6. **Design the human-oversight path as a real intervention point**, not an acknowledgment click —
   an EU AI Act requirement as well as a safety one (see [EU AI Act](./06-eu-ai-act.md)).
7. **Retire models deliberately.** "Manage" includes decommissioning; a model nobody owns anymore
   but that still runs is an unmonitored clinical intervention.
8. **Build the off switch and the lookback before go-live.** Neither can be improvised during an
   incident.

## Check yourself

1. Why did the Obermeyer algorithm's bias survive despite no technical flaw in the model, and what
   is the general lesson about where bias enters?
2. A vendor reports AUC 0.80 for a sepsis model. What does the Wong et al. external validation
   suggest you require before deploying it, and why?
3. Why is retrieved clinical content treated as data rather than instructions in an agentic system,
   and what breaks if you don't?
4. Which artifacts does each of Map, Measure and Manage produce, and what is the version status of
   the NIST AI RMF as of December 2026?
5. A model has been under-scoring patients for a week. What do you do to contain it, whom must
   your lookback include, and why does the reporting duty depend on whether you are the
   manufacturer or the hospital?

## Further reading

- [NIST AI Risk Management Framework (AI 100-1)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10) · [Generative AI Profile (AI 600-1)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) · [NIST framework page, including the draft 2.0](https://www.nist.gov/itl/ai-risk-management-framework)
- [Obermeyer et al. — Dissecting racial bias in an algorithm used to manage the health of populations (Science, 2019)](https://www.science.org/doi/10.1126/science.aax2342)
- [Wong et al. — External validation of a widely implemented proprietary sepsis prediction model (JAMA Intern Med, 2021)](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307)
- [Joint Commission and CHAI — Responsible Use of AI in Healthcare](https://digitalassets.jointcommission.org/api/public/content/dcfcf4f1a0cc45cdb526b3cb034c68c2) · [ISO/IEC 42001](https://www.iso.org/standard/81230.html) · [ISO/IEC 23894](https://www.iso.org/standard/77304.html)
- [Regulated AI artifacts](./07-regulated-ai-artifacts.md) · [Ethics in health informatics & AI](../03-compliance/10-informatics-ethics.md)
- [AI security foundations: threat-modeling clinical AI](./11-ai-security-threat-modeling.md) — the adversarial counterpart to this chapter: what a deliberate attacker can make these systems do
