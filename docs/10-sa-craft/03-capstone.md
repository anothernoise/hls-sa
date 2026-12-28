# Capstone project

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Integrate the material of this bootcamp into one defensible architecture.
- Produce the full deliverable set for a realistic, multi-jurisdiction brief.
- Score a design against a rubric with stated levels, and defend it under a reviewer's questions.

## The brief

> **You are the Solution Architect** for a growing digital-health company. It runs a
> patient-facing app and a clinician portal, integrates with hospital EHRs, and wants to
> use its data for AI features and real-world-evidence partnerships. It operates in the
> **United States and Canada** and is expanding into the **EU**. Design the end-to-end
> platform.

The brief spans the whole bootcamp on purpose: clinical data and interoperability, compliance in three jurisdictions, a cloud or hybrid platform, a data and RWD layer, one AI feature, and the craft to tie them together and defend the result.

### Planning assumptions

The brief leaves numbers open, as real briefs do. State your own assumptions in the requirements summary, or use these:

| Assumption | Value |
| --- | --- |
| Launch scope | One partner hospital of about 50 beds per country; US first, then Canada, then a German pilot |
| Inbound integration | HL7v2 ADT and results over MLLP, plus FHIR R4 where the hospital offers it |
| Team | About twelve engineers, no dedicated operations team |
| Budget | A monthly cloud ceiling set by the CFO; choose a figure and defend it |
| Regulatory date | Write the design as of the date you submit, and say which rules you checked and where |

An assumption you state can be challenged and corrected. One you leave unstated becomes a defect.

## What to deliver

Seven deliverables, in the structure used by the [reference architectures](../09-reference-architectures/00-overview.md):

1. **Requirements summary**: problem, scope, stakeholders, functional requirements and measurable [NFRs](../01-foundations/00-architecture-thinking.md), on the [discovery](./00-discovery-requirements.md) template. Label each NFR's source as regulation, policy or stakeholder need.
2. **Context and container diagrams**: [C4](../01-foundations/02-c4-and-adrs.md) levels 1 and 2.
3. **Key ADRs**: at least three significant, hard-to-reverse decisions, each with the alternatives considered and what was given up.
4. **Compliance mapping**: controls mapped to **HIPAA, Canadian federal and provincial law, and GDPR** (with the European Health Data Space as a planning driver), and data residency per jurisdiction. See [regional compliance](../03-compliance/05-regional-compliance.md) and the [compliance decision guide](../03-compliance/06-compliance-decision-guide.md).
5. **Cost model**: a back-of-envelope [TCO](../01-foundations/03-tradeoffs-tco.md) for build and run, with the driver of each line and the costs outside the cloud bill.
6. **Security review pack**: a threat model, a risk register extract and the control checklist ([security review](./02-security-review.md)).
7. **Stakeholder brief**: one paragraph each for a clinician, a CISO and a CFO ([stakeholders](./01-stakeholders.md)).

Keep it to roughly ten pages plus diagrams. Length is not rewarded.

## Design questions you must answer

1. **Interoperability.** How do you ingest from EHRs (HL7v2 and FHIR), and how do patients and clinicians get access ([SMART on FHIR](../02-interoperability/05-smart-on-fhir.md))?
2. **Jurisdiction and residency.** Where does each population's data live, and how do you prevent hidden cross-border hops through logs, backups, support access and model APIs?
3. **Platform.** Which cloud or clouds, and where does on-premises or hybrid fit ([capability map](../04-cloud-platforms/00-overview-capability-map.md), [on-prem and hybrid](../04-cloud-platforms/06-on-prem-hybrid.md))? Check that every service you name exists, is generally available in the regions you need, and is covered by the provider's BAA on the day you submit.
4. **Data and RWE.** How do you model the data ([OMOP](../05-data-platforms/01-omop-on-cloud.md)), and how do you enable a partnership without handing over identified data (tokenization, clean rooms)?
5. **AI feature.** Pick one (clinical [RAG](../06-ai-ml/02-rag-clinical.md), an [agent](../06-ai-ml/03-agentic-ai.md), imaging or NLP). Keep PHI in-boundary, state how fresh its inputs must be, give the evaluation set, the acceptance threshold and the monitoring after launch, and say whether it is a medical device ([FDA SaMD](../06-ai-ml/05-fda-samd.md), [EU AI Act](../06-ai-ml/06-eu-ai-act.md)).
6. **The architect's call.** Name your dominant quality attribute and the largest trade-off you made, and defend it.

## Rubric

Each dimension is scored from 1 to 4. A pass is at least 3 on every dimension; a single 1 fails the review whatever the total.

| Dimension | 1: not yet | 2: partial | 3: sound | 4: strong |
| --- | --- | --- | --- | --- |
| **Correctness** | Data cannot flow as drawn | Main path works; gaps at the edges | Every flow traceable end to end; named services exist and fit | Failure and downtime paths designed too |
| **Compliance** | Regimes listed, not applied | One jurisdiction handled well | Three jurisdictions mapped to controls; residency covers logs, backups and inference | Citations are exact; policy is distinguished from regulation; the device question is answered |
| **Trade-offs** | Choices without alternatives | Alternatives named, not weighed | Three or more ADRs, each stating what was given up | The weakest decision is identified by the author |
| **Cost** | No figure | A total with no basis | Each line has a driver and an assumption | Growth scenario and non-cloud costs included |
| **Communication** | One explanation for all audiences | Framings differ in vocabulary only | Each audience gets an answer to its own question | A reviewer can find any decision in under a minute |

There is no single right answer. There is a defensible one, and the defence is the point.

## How the review runs

Plan for a 45-minute session: ten minutes of presentation, the rest questions. In a cohort the reviewer is an instructor or a peer; working alone, ask a colleague to play the role ([bootcamp format](../00-orientation/03-bootcamp-format.md)). Expect questions like these, and prepare one honest sentence for each:

- "A lab result arrives at 09:00. When can the clinician see it, and when does your AI feature know about it?"
- "Show me a path by which German patient data could reach a US system."
- "Which sentence in your compliance table would a lawyer change?"
- "Your largest vendor is unavailable for four days. What still works?"
- "What happens to your cost when the second and third countries go live?"
- "Which decision would you revisit first if the team were half the size?"

"I do not know; here is how I would find out" is an acceptable answer. A confident guess is not.

## Common ways submissions fail

- **A diagram without requirements.** The reviewer cannot tell what the design is for.
- **Residency stops at the database.** Logs, backups, monitoring and model calls cross the border unnoticed.
- **Regulation quoted from memory.** A wrong citation costs more credibility than a missing one. Check each at its source and date it ([freshness policy](../appendix/maintenance.md)).
- **A retired or unavailable service in the design.** Cloud healthcare services change status often; check the vendor chapters in [Part 4](../04-cloud-platforms/00-overview-capability-map.md) and then the vendor's own page.
- **An AI feature with no evaluation, no freshness requirement and no device analysis.**
- **A cost total with no drivers**, or one that omits people.
- **ADRs that record a choice but no alternative.**
- **One stakeholder paragraph written three times.**

> **Draft your own submission before reading the [capstone exemplar](./04-capstone-exemplar.md).** It is a complete worked answer to this brief and rubric, useful for calibration, not for copying.

## Lab

The capstone is the lab. A workable sequence over four sessions:

1. **Session 1, frame.** Write the requirements summary and assumptions. Run the brief through the [compliance decision guide](../03-compliance/06-compliance-decision-guide.md). No diagrams yet.
2. **Session 2, design.** Draw the context and container diagrams and write the ADRs. Verify the status and regional availability of every named service.
3. **Session 3, prove.** Build the compliance mapping, the threat model and the cost model. Trace one message from the EHR to every place its data ends up.
4. **Session 4, defend.** Write the stakeholder brief, score yourself with the rubric, list what you could not verify, and hold the review.

## Design guidance

1. **Start from requirements and assumptions, not from a favourite platform.**
2. **Trace one patient's data through every store, log and model call** before claiming residency.
3. **Choose one dominant quality attribute** and let it settle the hard decisions.
4. **Verify every regulatory and product fact at its source, and date it.**
5. **Design the degraded mode**: what works when a dependency does not.
6. **Name your weakest point yourself.**

## Check yourself

1. What are the seven deliverables and the six design questions?
2. What score passes the rubric, and what single result fails it?
3. For the US, Canada and the EU, where does each population's data reside in your design, including logs and model inference?
4. Which AI feature did you choose, how fresh must its inputs be, and is it a medical device?
5. Which of the common failure patterns is your current draft closest to?

## Further reading

- [Capstone exemplar](./04-capstone-exemplar.md) — read after drafting your own
- [Reference architectures](../09-reference-architectures/00-overview.md) — the deliverable structure
- [Discovery and requirements](./00-discovery-requirements.md) · [Security review](./02-security-review.md) · [Failure-mode case studies](./05-failure-mode-case-studies.md)
