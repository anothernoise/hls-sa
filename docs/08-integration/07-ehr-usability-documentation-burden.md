# EHR usability & clinical documentation burden

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why interoperability's demand for structured data competes directly with clinician time.
- Measure burden with the standard EHR-log measures, before and after a change, instead of relying on adoption figures.
- Evaluate the main technical interventions (ambient documentation, inbox routing, templates, CDS tuning), their evidence and their failure modes.
- Design an ambient-documentation pipeline with the controls a clinical record requires.

## The tension this book has been implying all along

Almost every earlier chapter asks for **more structured data at the point of care**: US Core
must-support elements, digital quality measures, risk-adjustment documentation, gaps-in-care
reminders. From a clinician's seat each of those is another click, dropdown or discrete field
in place of saying what happened in their own words. That is an architectural tension, not a
user-interface detail: it decides whether a feature is adopted or quietly worked around, as
the stakeholder example in [health system operations](../00-orientation/04-health-system-operations.md)
previewed.

```mermaid
flowchart TB
  Sources["Burden sources<br/>structured capture, inbox volume,<br/>alerts, billing-driven notes"] --> Metrics["Burden measures<br/>from EHR audit logs"]
  Metrics --> Interventions["Interventions<br/>ambient documentation, team inbox,<br/>templates, alert tuning"]
  Interventions -->|"measure again"| Metrics
```

## Measuring the problem before designing for it

The tension has been measured. The most-cited time-motion study (Sinsky et al., *Annals of
Internal Medicine*, 2016) found ambulatory physicians spending roughly **two hours on EHR and
desk work for every hour of direct face-to-face patient time**.

Time-motion studies are expensive. The practical instrument is the EHR's own audit log, and a
2020 *JAMIA* paper (Sinsky et al.) proposed seven core measures that vendors and researchers
now use as common vocabulary. Time measures are normalized to eight hours of scheduled patient
time so that part-time and full-time clinicians compare fairly.

| Measure | What it counts |
| --- | --- |
| **EHR-Time** | Total EHR time, in and outside clinic sessions, per 8 scheduled hours |
| **WOW8** | "Work outside of work": EHR time outside scheduled patient hours, per 8 scheduled hours ("pajama time") |
| **Note-Time** | Time on encounter notes, in the room and outside it |
| **Script-Time** | Time on prescriptions |
| **IB-Time** | Inbox time |
| **TWORD** | Teamwork for orders: the share of orders with a team member's contribution (for example pended by staff for co-signature) |
| **ATTN** | Undivided attention: the share of a session **not** spent active in the EHR |

Two details matter when you use them. WOW8 is measured against the clinician's actual
schedule, not a fixed evening window, so you need schedule data joined to the log. And these
measures count activity, not value: a drop in Note-Time with a rise in errors is not an
improvement. Vendors surface comparable figures natively (Epic's Signal is one example), so a
burden-reduction project usually has an instrument on day one.

### Worked example: an evaluation plan for an ambient-documentation pilot

| Question | Measure | Source | Guardrail |
| --- | --- | --- | --- |
| Did documentation time fall? | Note-Time, WOW8 | EHR audit log joined to schedules, eight weeks before and after | Compare with a concurrent control group, not only with baseline |
| Did attention shift to the patient? | ATTN; patient-experience item on listening | Audit log; survey | Same clinics, same season |
| Did quality hold? | Sampled note review for omissions and errors; edit distance between draft and signed note | Clinician reviewers; draft and final stored | Stop rule on any serious safety event |
| Did well-being change? | A validated burnout instrument | Survey before and after | Report response rates |
| Was the gain consumed? | Visits per session, panel size | Scheduling data | Agree beforehand whether time saved becomes more visits |

The control group is not optional. In the randomized trial described below, per-note
documentation time in the **usual-care** arm also fell by 18 seconds over the study period.
A before-and-after comparison alone would have credited that drift to the tool.

## Why notes got long

"Note bloat" was largely an incentive problem before it was a software problem. For years the
billing level of a visit depended on counting documented history and examination elements, and
EHR templates made those elements cheap to produce. The CPT office-visit rules changed in 2021,
and the rest of the evaluation-and-management code family in 2023: the level is now selected
on medical decision making or total time, and history and examination are no longer scoring
elements. The AMA describes the aim as removing documentation that is not needed for patient
care. For an architect the lesson is that templates and copy-forward respond to rules;
check which rule a documentation requirement serves before building a field for it.

## Technical interventions

### 1. Ambient clinical documentation (AI scribes)

Audio of the visit is captured with the patient's consent, transcribed, and summarized by an
LLM into a draft note that the clinician edits and signs.

```mermaid
flowchart TB
  Consent["Patient consent recorded"] --> Audio["Audio capture"]
  Audio --> ASR["Transcription<br/>speaker separation"]
  ASR --> Draft["LLM draft note<br/>grounded in the transcript"]
  Draft --> Review["Clinician review, edit, sign"]
  Review --> EHR["Signed note in the EHR"]
  Draft -.-> Store["Draft, transcript and edits<br/>retained per policy for audit"]
```

**What the evidence shows (as of December 2026).** A three-arm pragmatic randomized trial at
one academic health system (Lukac et al., *NEJM AI*, 2025; 238 physicians, 14 specialties,
about 72,000 encounters) compared two commercial scribes with usual care. One product reduced
time per note from 4 min 30 s to 3 min 49 s, a significantly larger fall than in the control
arm; the other product's reduction was not statistically significant. Both showed modest
improvements in burnout measures. Physicians reported occasional clinically significant
inaccuracies, most often omissions and pronoun errors, and one mild patient-safety event. A
pre-post survey study across six health systems (Olson et al., *JAMA Network Open*, 2025; 263
clinicians) found burnout falling from 51.9% to 38.8% after 30 days of use, without a control
group. A difference-in-differences cohort study at five academic health systems (Rotenstein et
al., *JAMA*, 2026; 8,581 ambulatory clinicians, 1,809 of them adopters; not randomized) found,
per 8 scheduled patient hours, 13.4 fewer minutes of total EHR time and 16.0 fewer minutes of
documentation time, plus 0.49 more visits a week and no significant change in work outside
scheduled hours. The honest summary: a real but modest time saving that varies by product and
by how much it is used, no assurance that after-hours work falls, a larger effect on how the
work feels, and a non-zero error rate.

**Design controls that follow.**

- **Review is the control, so protect it.** Nothing enters the legal record unsigned. Make the
  draft visibly a draft, keep the transcript one click away, and watch for sign-without-edit
  rates that suggest review has become a formality.
- **Ground and constrain the draft.** Summarize from the transcript only; do not let the model
  pull in chart history without marking it; require each assessment and plan item to be
  traceable to something said (see [clinical RAG](../06-ai-ml/02-rag-clinical.md) and
  [AI risk mitigation](../06-ai-ml/08-ai-risk-mitigation.md)).
- **Decide retention deliberately.** Audio and transcripts are PHI under a BAA. Keeping them
  helps audit and dispute resolution and enlarges the breach surface. Recording-consent law
  varies by state; record the consent in the chart.
- **Evaluate per specialty and per language.** Accuracy on a primary-care visit says little
  about a psychiatric intake or an interpreted visit.
- **Integrate, do not paste.** Write back through the EHR's supported documentation API so the
  note carries authorship and provenance (see [EHR integration](./00-ehr-integration.md)).

Regulatory classification of ambient scribes is still settling as products add coding
suggestions, orders and decision support. Whether a product is a medical device depends on
what it does beyond drafting a note for review; one that proposes diagnoses or orders is
closer to [device territory](../06-ai-ml/05-fda-samd.md). Check current FDA guidance, and apply the
[regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md) discipline (intended use,
validation, monitoring) either way.

### 2. Inbox routing and pooling

Moving from a physician-owned queue to a **team inbox** (nurses, medical assistants and
pharmacists resolve what they are licensed to, by message type) reduces physician burden
without dropping information. It is an architecture decision as well as a workflow one: the
system needs configurable routing rules, coverage rules for absence, and an audit of who
handled what. Measure it with IB-Time and TWORD, and watch turnaround time so that pooling does
not become delay.

### 3. Templates and the read side

Macros and templates capture structured data in one action and also produce long, repetitive
notes when overused. Design for the reader: a note optimized only for fast capture moves the
burden to the next clinician. Useful controls are marking copied-forward text, limiting
auto-imported data to what changed, and reviewing template sprawl as part of governance.

### 4. CDS alert tuning

The [alert-fatigue](./04-realtime-streaming-analytics.md) discipline applies to
documentation-adjacent decision support too. In one EHR transition study, drug-interaction
alert volume rose sixfold at go-live and fell by half once alerts were tailored. Across two
studies in the same review, alert acceptance after go-live was only 7.5 to 13% (see
[EHR migration](./03-ehr-migration.md) for the review). Tier alerts by severity, remove those that are never acted on, and treat override
rate as a design measure. CDS Hooks has a feedback endpoint that reports accepted and
overridden cards, which gives you the data without a custom build.

## What breaks

- **The saving is absorbed.** Time freed by a scribe is filled with more visits, and burnout
  returns. Decide this with clinical leadership before the pilot.
- **Automation bias.** Fluent drafts are signed unread. Monitor edit rates and sample notes.
- **Structured data still has to come from somewhere.** A narrative note does not populate
  the problem list or a quality measure. Extraction back into discrete fields needs its own
  validation, or the burden simply moves to coders and abstractors.
- **Longer notes.** Generated notes can be longer than typed ones. Constrain length and format
  per note type.
- **Measure gaming.** Activity measures improve when work is shifted to unlogged channels.
  Pair log measures with surveys and quality review.

## Lab

No lab repository covers this chapter. A self-contained exercise:

1. Take one clinician-facing feature from an earlier chapter (for example a gaps-in-care
   reminder) and fill in the evaluation-plan table for it: which of the seven measures should
   move, in which direction, and what the control group is.
2. For an ambient-documentation pilot, write the stop rule and the sampling plan for note
   review: how many notes, who reviews, and what counts as a serious error.

## Design guidance

1. **Price every new structured-data requirement**: who captures it, how long it takes, and which rule or measure it serves.
2. **Measure with the standard log measures and a control group**, before and after.
3. **Govern ambient documentation as clinical AI**: mandatory review and signature, grounding, retention policy, per-specialty evaluation.
4. **Design the inbox as team work** with configurable routing.
5. **Apply alert-fatigue discipline to every reminder**, and use override feedback.
6. **Agree in advance what happens to time saved.**

## Check yourself

1. Why is higher structured-data completeness not automatically a win for the architect who proposed the feature?
2. What does WOW8 measure, and why must it be calculated against the clinician's schedule?
3. In the randomized trial of ambient scribes, what happened to documentation time in the usual-care arm, and what does that imply for pilot design?
4. Why does an ambient scribe need clinician review before its output enters the record, and what signal suggests the review has become a formality?
5. What changed in the CPT evaluation-and-management rules in 2021 and 2023, and why does it matter for note length?

## Further reading

- Sinsky et al., [Allocation of physician time in ambulatory practice](https://www.acpjournals.org/doi/10.7326/M16-0961), *Ann Intern Med* 2016
- Sinsky et al., [Metrics for assessing physician activity using EHR log data](https://pmc.ncbi.nlm.nih.gov/articles/PMC7075531/), *JAMIA* 2020
- Lukac et al., *NEJM AI* 2025, summarized by [UCLA Health](https://www.uclahealth.org/news/release/ucla-study-finds-ai-scribes-may-reduce-documentation-time) · Olson et al., [Use of ambient AI scribes to reduce administrative burden and professional burnout](https://pubmed.ncbi.nlm.nih.gov/41037268/), *JAMA Netw Open* 2025
- Rotenstein et al., [Changes in clinician time expenditure and visit quantity with adoption of AI-powered scribes](https://doi.org/10.1001/jama.2026.2253), *JAMA* 2026
- AMA, [CPT evaluation and management revisions](https://www.ama-assn.org/practice-management/cpt/cpt-evaluation-and-management)
- [Real-time streaming clinical analytics](./04-realtime-streaming-analytics.md) · [Regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md)
