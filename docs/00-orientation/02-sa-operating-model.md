# The SA operating model

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Describe what a Solution Architect does day to day and what the role is accountable for.
- Distinguish the SA role from enterprise, software, and infrastructure architects and from the solution engineer.
- Apply a six-step operating loop to an engagement, with the artifact and the exit test for each step.
- Name the review gates an HLS design must pass and who owns each one.
- Recognize the common ways the loop fails.

## What an SA is on the hook for

A Solution Architect owns the **technical design of a solution to a specific business problem**, end to end, and is accountable for it being **buildable, operable, compliant, and affordable**. You are the bridge between what the business wants and what engineering builds, translating in both directions.

You are *not* the person who writes most of the code, and you are *not* the project manager. You are the person who can stand at a whiteboard and answer "why is it built this way?" for every significant decision.

```mermaid
flowchart TB
  Biz["Business problem<br/>and constraints"] --> SA["Solution Architect"]
  SA --> Design["Architecture<br/>(diagrams, ADRs, NFRs)"]
  Design --> Eng["Engineering<br/>builds it"]
  Eng --> Ops["Operations<br/>runs it"]
  Ops -.->|"feedback"| SA
  Compliance["Compliance, security,<br/>clinical safety"] -->|"constraints"| SA
  SA -->|"evidence"| Compliance
```

## How the SA differs from neighboring roles

| Role | Scope | Time horizon |
| --- | --- | --- |
| **Enterprise architect** | The whole organization's IT strategy and standards | Years |
| **Solution architect** | One solution or program | A release to a year |
| **Solution engineer** | Builds, demos, and lands the design, often customer-facing | A deal cycle to an implementation |
| **Software / application architect** | The internals of one system | A sprint to a release |
| **Infrastructure / cloud architect** | The platform it runs on | Ongoing |

In HLS the SA carries a **domain and compliance** load that generic SAs do not: HIPAA, GxP, and clinical safety are design constraints from the first day. [The SA & SE skills matrix](../01-foundations/04-sa-se-skills-matrix.md) breaks the SA and SE roles down by competency.

## The operating loop

Most engagements, large or small, move through the same loop.

```mermaid
flowchart LR
  Discover --> Frame --> Design --> Validate --> Enable --> Learn --> Discover
```

| Step | What you do | Artifact | You are done when |
| --- | --- | --- | --- |
| **1. Discover** | Understand the problem, users, data, workflow, and constraints. Do not design yet | Problem statement, stakeholder map, data inventory | A stakeholder reads your one-paragraph problem statement and says "yes, that is it" |
| **2. Frame** | Write measurable NFRs and name the forces in tension | NFR table, constraint list, open questions | Every NFR has a number and a way to test it |
| **3. Design** | Produce at least two options, pick one | C4 context and container diagrams, ADRs | Each hard-to-reverse choice has an ADR with rejected options |
| **4. Validate** | Review with security, privacy, clinical, regulatory, and AI governance owners; prototype the risky part; estimate cost | Review findings, spike result, cost model | Findings have owners; the riskiest assumption has been tested |
| **5. Enable** | Hand off to engineering and stay available | Backlog seeded from the design, walkthrough, decision log | The team can explain the design without you in the room |
| **6. Learn** | Watch it run; feed surprises back | Post-launch review, updated ADRs and NFRs | Measured values are compared with the NFR targets |

The chapters that teach each step: [discovery & requirements](../10-sa-craft/00-discovery-requirements.md), [architecture thinking](../01-foundations/00-architecture-thinking.md), [C4 & ADRs](../01-foundations/02-c4-and-adrs.md), [Well-Architected reviews](../01-foundations/01-well-architected.md), [cost](../01-foundations/03-tradeoffs-tco.md), and [security review](../10-sa-craft/02-security-review.md).

The biggest beginner mistake is skipping **Discover** and **Frame** to reach **Design**, and producing an elegant solution to the wrong problem. In HLS that is expensive, because a compliance or workflow constraint found late can invalidate the whole design.

## Review gates in HLS

Validation is not one meeting. An HLS design usually passes several gates, each owned by someone who can stop it. Find out which apply in week one and put them on the plan.

| Gate | Owner | What they need from you | Applies when |
| --- | --- | --- | --- |
| Architecture review | Enterprise architecture or a review board | Context and container diagrams, ADRs, alignment with standards | Most organizations of any size |
| Security review | CISO's team | Threat model, data-flow and PHI table, control mapping | Always when PHI is involved |
| Privacy review | Privacy officer | Purpose of use, minimum necessary, BAA list, risk-analysis input | PHI or other personal data |
| Clinical safety and workflow | CMIO, nursing informatics | Workflow impact, alert behaviour, downtime procedure | Anything a clinician touches |
| Regulatory status | Regulatory affairs or legal | Intended-use statement and a written device or non-device determination ([FDA SaMD](../06-ai-ml/05-fda-samd.md)) | Software that analyzes patient data or informs a diagnosis or treatment decision |
| AI governance | AI governance committee or equivalent | Intended use, evaluation results, monitoring and retirement plan ([model governance](../06-ai-ml/04-mlops-governance.md)) | Any AI model that informs care or operations |
| Quality / validation | QA (GxP) | Intended use, requirements traceability, validation plan | GxP-relevant systems ([GxP](../03-compliance/02-gxp-part11.md)) |
| Research oversight | IRB | Protocol, consent, data use | Research on human subjects |
| Change control | Change advisory board | Deployment plan, rollback, maintenance window | Production changes to clinical systems |
| Procurement and legal | Vendor management | BAA, security questionnaire, licence terms | Any new vendor |

Names vary by organization; the functions rarely do. Each gate has a lead time. A design that is finished in week four and reviewed in week ten is a ten-week design.

## Worked example: one engagement through the loop

**Request, as received:** "We need an AI tool that summarizes the chart before each clinic visit."

**Discover.** Two days of conversations change the request. The sponsoring service line is primary care under a shared-savings contract ([health system operations](./04-health-system-operations.md)). Physicians spend the first minutes of each visit hunting for what changed since the last one. The real problem is "show what is new since the last visit", which is narrower than "summarize the chart".

**Frame.**

| NFR | Target | Test |
| --- | --- | --- |
| Latency | Summary ready before the chart opens; p95 under 5 seconds on demand | Load test |
| Grounding | Every statement links to a source note or result | Sampled clinician review each week |
| Privacy | PHI stays inside the existing BAA boundary; no vendor retains prompts | Contract and configuration review |
| Workflow | No new screen and no interruptive alert | Usability walkthrough with three physicians |
| Availability | If the service is down, the chart opens normally | Failure test in staging |
| Cost | A stated monthly ceiling per physician, agreed with the sponsor | Cost model reviewed monthly |

The targets are this example's; yours come from your stakeholders.

**Design.** Two options: a vendor product embedded in the EHR, or a retrieval-based service on the organization's cloud reading through FHIR. One ADR records the choice, the rejected option, and the bad consequences ([clinical RAG](../06-ai-ml/02-rag-clinical.md) covers the pattern).

**Validate.** Security reviews the PHI flow. The privacy officer confirms the BAA covers the model service. The CMIO's question, "what happens when it is wrong?", produces a requirement for source links and a feedback button. Regulatory affairs records in writing whether the summary, as scoped, is a medical device. The AI governance committee sets the evaluation and monitoring the service must pass. A two-week spike tests the riskiest assumption: that "new since last visit" can be computed reliably from the data. It cannot for scanned outside records, and that limit goes into the design as a stated exclusion.

**Enable.** The backlog is seeded from the container diagram. The SA walks the team through the ADRs and attends the first two sprint reviews.

**Learn.** After a month, the measured latency meets the target and usage is lower than expected in one clinic. The cause is workflow: that clinic's medical assistants prepare charts the day before, so the summary is stale by the visit. The NFR "ready before the chart opens" was right; the assumption about *when* the chart opens was not. The finding goes back into Discover.

What the example shows: the request changed in Discover, the hardest requirement came from a reviewer, the spike removed a feature, and the surprise after launch was about people, not technology.

## Artifacts you produce

- **Problem statement and stakeholder map**, one page.
- **Context and container diagrams** (C4).
- **Architecture Decision Records (ADRs)**, one per significant, hard-to-reverse choice.
- **Non-functional requirements**, each measurable.
- **A cost model**, with assumptions separated from prices.
- **A security and compliance mapping**: which controls satisfy which requirement.
- **A downtime and degraded-mode description** for anything clinical.

## Failure modes

- **Solution-first.** Arriving with the architecture and using discovery to confirm it.
- **Ivory tower.** Handing over diagrams and disappearing. If the team cannot explain the design, the handoff failed.
- **Review at the end.** Meeting security, privacy, or clinical owners after the design is fixed.
- **The SA as bottleneck.** Deciding everything, including what the team could decide and reverse.
- **Unowned NFRs.** Targets nobody tests after launch, so Learn never happens.
- **Proxy stakeholders.** Designing a clinical workflow from a manager's description without watching the work.
- **Scope drift through the loop.** Each step quietly adds features; nothing records why.

## Lab

A self-contained exercise; no repository is needed.

1. Take a request you have received, or use: "connect our remote blood-pressure cuffs to the hospital's EHR".
2. Write the one-paragraph problem statement and list five discovery questions you would ask, and of whom.
3. Fill in the loop table for it: the artifact you would produce at each step and the exit test.
4. Mark which review gates apply, who owns each, and what you would bring.
5. Name the riskiest assumption and describe a spike of two weeks or less that would test it.

## Design guidance

1. **Do not draw before you can state the problem in one paragraph** that a stakeholder agrees with.
2. **Make every NFR measurable and give it a test and an owner.**
3. **Always carry two options into Design.** One option is a guess.
4. **Book the review gates in week one.** Their lead times set your schedule.
5. **Spike the riskiest assumption** before committing the team.
6. **Stay through the first sprints**, then come back for the post-launch review.
7. **Decide only what is hard to reverse.** Leave the rest to the team.

## Check yourself

1. Where does the SA role end and the software architect's begin?
2. Which steps of the loop do beginners most often skip, and what does that cost in HLS?
3. What is the exit test for the Frame step? For the Enable step?
4. Name four review gates, their owners, and what each needs from you.
5. In the worked example, what did the spike change, and what did the post-launch review find?
6. Name five artifacts an SA produces on a typical engagement.

## Further reading

- [Michael Nygard — Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [C4 model](https://c4model.com/)
- [Discovery & requirements](../10-sa-craft/00-discovery-requirements.md) and [stakeholder communication](../10-sa-craft/01-stakeholders.md) — the craft chapters behind Discover and Enable
- [The SA & SE skills matrix](../01-foundations/04-sa-se-skills-matrix.md)
