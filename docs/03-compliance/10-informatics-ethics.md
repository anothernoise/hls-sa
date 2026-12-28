# Ethics in health informatics & AI

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish an ethics question from a compliance question, and recognize when a design is legal but wrong.
- Apply the principle sets you will actually be cited in a health-AI review — bioethics' four principles and the WHO's six principles for AI in health.
- Identify the organizational bodies that adjudicate these questions, and what an SA owes each of them.
- Write a short ethics review record for a design, using a published case of algorithmic bias as the model.

## Legal and right are different questions

Everything else in Part 3 answers **"what must we do?"** — [HIPAA](./00-hipaa.md),
[GDPR](./03-gdpr-residency.md), [GxP](./02-gxp-part11.md),
[consent](./09-consent-management-architecture.md). This chapter answers a question none of them
do: **"what should we do?"** Those diverge more often than they sound like they should. Selling
de-identified patient data to a data broker can be entirely HIPAA-compliant and still be the kind
of decision that ends up in a newspaper. A sepsis model that performs worse for one demographic
group may break no law where civil-rights rules do not reach it. Where they do, part of the ethics
question has already become law: for US providers and plans that receive federal funds, the ACA
Section 1557 rule (45 CFR 92.210) prohibits discrimination through patient care decision support
tools and requires reasonable efforts to identify and mitigate that risk. Compliance is the floor,
not the ceiling — and an SA who can only reason
about the floor will eventually design something defensible in an audit and indefensible in front
of the patients it affects.

```mermaid
flowchart TB
  Q1{"Is it legally permitted?"} -->|No| Stop["Don't build it"]
  Q1 -->|Yes| Q2{"Is it ethically appropriate?"}
  Q2 -->|No| Reconsider["Legal but wrong —<br/>escalate, redesign, or decline"]
  Q2 -->|Yes| Build["Proceed, with the<br/>rationale documented"]
```

The uncomfortable quadrant is **legal-but-wrong**, and it is the one an SA is most likely to walk
into unaided — because no compliance checklist will flag it for you.

## Two principle sets worth knowing by name

### Bioethics' four principles

The framework clinicians already reason in, so it is the vocabulary that lands in a hospital
setting. (IRBs work from a close relative: the Belmont Report's respect for persons, beneficence
and justice, which US human-subjects regulation at 45 CFR Part 46 puts into practice.)

| Principle | Meaning | An informatics translation |
| --- | --- | --- |
| **Autonomy** | Respect the person's right to decide about themselves | Meaningful [consent](./09-consent-management-architecture.md), not a buried checkbox |
| **Beneficence** | Act to benefit the patient | The system must actually improve care, not just ship |
| **Non-maleficence** | First, do no harm | [Alert fatigue](../08-integration/04-realtime-streaming-analytics.md) and documentation burden are harms |
| **Justice** | Distribute benefits and burdens fairly | Performance must hold across the populations you serve |

### The WHO's six principles for AI in health

WHO published *Ethics and governance of artificial intelligence for health* (June 2021) — the
first global guidance of its kind — setting out six principles: **protect autonomy**; **promote
human well-being, safety, and the public interest**; **ensure transparency, explainability, and
intelligibility**; **foster responsibility and accountability**; **ensure inclusiveness and
equity**; and **promote AI that is responsive and sustainable**. WHO followed it in January 2024
with dedicated guidance on **large multi-modal models (LMMs)**, carrying 40+ recommendations —
the recognition that generative models raise questions the 2021 framing did not fully anticipate.

For an SA, the value of these is practical, not academic: a hospital AI governance committee may
use them as review criteria. Regulators apply the law instead (in the EU, the AI Act, MDR or IVDR
and GDPR), although the [EU AI Act](../06-ai-ml/06-eu-ai-act.md)'s human-oversight and
transparency obligations are recognizably the same ideas with legal force attached.

## US health-system AI guidance

In September 2025 the Joint Commission and the Coalition for Health AI (CHAI) released *Guidance on
Responsible Use of AI in Healthcare* (RUAIH). It is voluntary guidance, not law, and covers AI
policies and governance, patient privacy and transparency, data security and use protections,
quality monitoring, voluntary reporting of AI safety events, risk and bias assessment, and
education and training. A voluntary Joint Commission certification for responsible AI use followed
in 2026. The National Academy of Medicine's *AI Code of Conduct for Health and Medicine* (May 2025)
adds principles and commitments. For a US health-system customer, ask which of these its AI
committee uses and map your review record to it: expect requests for local validation evidence,
monitoring and a route for reporting safety events.

## Ethics for health IT systems (not only AI)

AI attracts the ethics conversation, but ordinary health IT raises most of the same questions:

- **Secondary use of clinical data.** Data collected for care and reused for research, product
  development, or commercial partnership is the most common legal-but-contested decision in HLS.
  De-identification may make it lawful; it does not settle whether patients would consider it
  legitimate. **Ask whether a reasonable patient would be surprised** — surprise is the practical
  early-warning signal for an ethics problem.
- **Equity of access.** A patient portal that assumes reliable broadband, a smartphone, and English
  fluency systematically excludes some of the population it was built for — connecting directly to
  [SDOH & health equity](../02-interoperability/18-sdoh-health-equity.md). Access design is an
  ethics decision wearing a UX costume.
- **Transparency to patients.** Patients are often unaware their data flows through an
  [HIE](../08-integration/06-hie-architecture.md), a vendor's cloud, or a model's training set.
  Legal notice and genuine understanding are not the same thing.
- **Burden as harm.** A system that measurably worsens clinician burnout has caused harm, even
  though no regulation names it — see
  [EHR usability & documentation burden](../08-integration/07-ehr-usability-documentation-burden.md).
- **Dual use.** Data and models built for care can be repurposed for denial of coverage,
  employment screening, or law enforcement. Design the constraint in; don't rely on the current
  owner's good intentions persisting.

## What AI specifically adds

- **The accountability gap.** When a model contributes to a bad outcome, responsibility is
  genuinely unclear — developer, deploying institution, or clinician who accepted the
  recommendation? WHO's "responsibility and accountability" principle exists precisely because the
  answer defaults to *nobody* unless it is assigned deliberately. **Name the accountable party
  during design**, and write it into the [intended use statement](../06-ai-ml/07-regulated-ai-artifacts.md).
- **Explainability versus performance.** A more accurate model a clinician cannot interrogate may
  be ethically worse than a slightly less accurate one they can — because informed professional
  judgment, and the patient's ability to contest a decision, both depend on being able to ask
  "why?"
- **Consent for AI involvement.** Whether patients should be told a model participated in their
  care is unsettled and moving; it is a live design question, not a solved one.
- **Equity as a first-class metric.** A model trained on a population unlike the deployed one
  fails the justice principle regardless of aggregate accuracy. This is why subgroup performance
  belongs in the [validation plan](../06-ai-ml/07-regulated-ai-artifacts.md), not in a follow-up
  study — and why proxy-variable bias gets its own treatment in
  [AI risk & mitigation](../06-ai-ml/08-ai-risk-mitigation.md).

## Worked example: the cost-as-proxy algorithm

A published case shows how a design can pass every compliance check and still fail the justice
principle. Obermeyer and colleagues (*Science*, 2019) studied a widely used commercial algorithm
that selected patients for extra care-management help. It predicted future **health care cost**
as a stand-in for health need. Because unequal access to care means less money is spent on Black
patients than on White patients with the same level of need, Black patients at a given risk score
were considerably sicker. The authors estimated that removing the disparity would raise the
share of Black patients receiving additional help from 17.7% to 46.5%.

Nothing in that design was a privacy violation. The data use was ordinary health care operations.
The error was a modelling choice: a convenient label that encoded unequal access to care. An
ethics review record for the same proposal, written before build, could look like this:

| Question | Finding | Design change |
| --- | --- | --- |
| What is the model for, and what does it actually predict? | Purpose: find patients with high health need. Label: next-year cost | Change the label to a measure of illness (for example active chronic conditions), or combine the two |
| Justice: does performance hold across groups? | At equal scores, one group is sicker | Add a release gate: compare measured illness by group at each score decile |
| Beneficence: who benefits from being selected? | Selection brings extra nursing support | Under-selection withholds a benefit, so false negatives matter more than false positives |
| Accountability: who owns the outcome? | Vendor built it; health system deploys it | Name an accountable clinical owner; require subgroup evidence from the vendor |
| Would a patient be surprised? | Yes: "my care depends on how much was spent on me" | Document the label choice and its rationale in the model record |
| Does law now reach it? | For a Section 1557 covered entity, yes (45 CFR 92.210) | Record the identification and mitigation effort as compliance evidence |

The record is one page. Its value is that the label question gets asked at design time, when
changing it is cheap. See [clinical predictive modeling](../06-ai-ml/09-clinical-predictive-modeling.md)
for the validation methods behind the release gate.

## Where ethics review goes wrong

- **Ethics as a late sign-off.** A committee that sees the design after build can only approve or
  block. Bring the review record to the first architecture review.
- **Principles without tests.** "We value equity" changes nothing. Each principle needs a check
  with a threshold and an owner, as in the table above.
- **Fairness metrics that conflict.** Different statistical definitions of fairness generally
  cannot all be met at once. Choose one that fits the clinical use, and write down why.
- **The committee as bottleneck.** If every change needs full review, teams route around it.
  Agree tiers: what needs full review, what needs a notification, what needs nothing.
- **Compliance standing in for ethics.** A privacy sign-off answers a different question.

## Where these decisions actually get made

Ethics questions are adjudicated by real bodies with real authority, and an SA should know which
one applies before escalating:

| Body | Scope | What it needs from you |
| --- | --- | --- |
| **IRB** | Research involving human subjects | Protocol, data flows, consent model — engage early, per [discovery](../10-sa-craft/00-discovery-requirements.md) |
| **AI governance committee** | Clinical AI deployment (increasingly standard at health systems) | Intended use, validation and subgroup evidence, monitoring plan; in the US, often mapped to the Joint Commission and CHAI guidance |
| **Data governance / stewardship board** | Secondary use and data-sharing requests | Purpose, recipients, [consent](./09-consent-management-architecture.md) basis, [lineage](../05-data-platforms/07-data-lineage-provenance.md) |
| **Privacy office / DPO** | Regulatory privacy compliance | The compliance floor — necessary, not sufficient |

**AMIA** publishes a code of professional and ethical conduct for informatics professionals — the
field's own statement that these obligations attach to the practitioner, not only to the
institution.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise: a health system
proposes to license de-identified encounter data to a pharmaceutical company for market research,
and separately to use the same data to train a no-show prediction model that will decide which
patients get double-booked appointment slots. For each proposal, fill in the six-row review record
from the worked example. State which body should review it, which of the four bioethics principles
is under most strain, and one design change that would reduce the concern.

## Design guidance

1. **Run the "would a patient be surprised?" test** on every secondary-use and data-sharing design
   — it catches legal-but-wrong faster than any checklist.
2. **Assign accountability explicitly for any deployed model** — the gap defaults to nobody
   otherwise.
3. **Treat subgroup performance as a release gate**, not a post-launch study; justice is not a
   metric you retrofit.
4. **Escalate to the right body, early.** IRB, AI governance committee, and data-stewardship board
   are different doors; using the wrong one wastes a cycle you rarely have.
5. **Document the ethical rationale alongside the [ADR](../01-foundations/02-c4-and-adrs.md)** —
   "we considered X and chose Y because" is what makes a contested decision defensible a year
   later.

## Check yourself

1. Give an example of a health-data design that is fully HIPAA-compliant and still ethically
   questionable. Which principle does it strain?
2. What is the "accountability gap" in clinical AI, and why does it resolve to nobody by default?
3. A model is 3% more accurate overall but performs measurably worse for one demographic group.
   Which principle does this violate, and why isn't aggregate accuracy a sufficient answer?
4. In the cost-as-proxy case, where did the bias come from, and what design change addresses it?
5. For which organisations has discrimination through clinical decision support tools moved from
   an ethics question to a legal one, and under which rule?
6. Name two ways an ethics review process fails even when a committee exists.

## Further reading

- [WHO — Ethics and governance of artificial intelligence for health (2021)](https://www.who.int/publications/i/item/9789240029200) · [WHO — guidance on large multi-modal models (2024)](https://www.who.int/news/item/18-01-2024-who-releases-ai-ethics-and-governance-guidance-for-large-multi-modal-models)
- [Joint Commission and CHAI — Responsible Use of AI in Healthcare (2025)](https://www.chai.org/news/joint-commission-and-coalition-for-health-ai-chai-release-initial-guidance) · [NAM — AI Code of Conduct for Health and Medicine (2025)](https://www.nationalacademies.org/publications/29087)
- [Obermeyer et al., "Dissecting racial bias in an algorithm used to manage the health of populations", Science 2019](https://pubmed.ncbi.nlm.nih.gov/31649194/)
- [45 CFR 92.210 — nondiscrimination in the use of patient care decision support tools](https://www.ecfr.gov/current/title-45/section-92.210)
- [The Belmont Report (HHS OHRP)](https://www.hhs.gov/ohrp/regulations-and-policy/belmont-report/index.html) · [45 CFR Part 46 — protection of human subjects](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-A/part-46)
- [AMIA — code of professional and ethical conduct](https://amia.org/about-amia/code-professional-and-ethical-conduct)
- [AI risk & mitigation](../06-ai-ml/08-ai-risk-mitigation.md) · [Regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md) · [Consent management architecture](./09-consent-management-architecture.md)
