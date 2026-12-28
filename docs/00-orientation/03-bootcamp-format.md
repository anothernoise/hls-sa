# Bootcamp format & labs

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Navigate the module structure and build a realistic study plan from chapter counts and hours.
- Say which labs are runnable today, which are scaffolds, and what a chapter gives you when there is no repository.
- Define "done" for a lab or exercise so that it produces evidence you can show.
- Explain how you assess yourself, and what completing the bootcamp means.

## This is a bootcamp, not just a book

The chapters read like a handbook, but the design is a **bootcamp**: you learn by building. Reading gives you the vocabulary and the trade-offs. The labs and in-chapter exercises are where you show that you can design and defend a health & life science solution. Treat them as the main event.

## Module structure

The book is Module 0, ten parts, and an appendix: 102 chapters as of December 2026. [SUMMARY](../../SUMMARY.md) is the authoritative table of contents.

```mermaid
flowchart TB
  M0["Module 0: Orientation<br/>(start here)"] --> P1["Part 1: SA foundations"]
  P1 --> P23["Parts 2-3: Clinical data and compliance<br/>(read before the rest)"]
  P23 --> Rest["Parts 4-9: Platforms, data, AI,<br/>genomics, integration, reference architectures"]
  Rest --> P10["Part 10: SA craft and capstone"]
```

- **Module 0** sets up the industry map, the SA operating model, health-system operations, and this guide.
- **Part 1** is the SA foundation: quality attributes, Well-Architected reviews, C4 and ADRs, cost.
- **Parts 2–3** (clinical data, compliance) are foundational; most later parts assume them.
- **Parts 4–9** are largely independent. Take them in the order your goals demand.
- **Part 10** is the SA craft and the capstone.

## Choosing a pace

| Mode | Cadence | Who it is for |
| --- | --- | --- |
| **Cohort** | About 10–12 weeks, roughly one part a week | Groups with an instructor and deadlines |
| **Self-paced** | As fast or slow as you like | Individuals fitting it around work |

Budget about **30 minutes per chapter** to read and **1–3 hours per lab or exercise**. Reading all 102 chapters is therefore about 51 hours. That is not a weekend; it is several weeks of evenings before you build anything.

### Worked example: a 12-week plan

Reading hours are chapters × 0.5. The lab column is the part's main hands-on work at the 1–3 hour budget; adjust both to your own speed after week 1.

| Week | Module | Chapters | Reading | Hands-on |
| --- | --- | --- | --- | --- |
| 1 | Module 0 + Part 1 | 10 | 5 h | First C4 diagram, ADR, and cost model |
| 2–3 | Part 2 — interoperability | 19 | 9.5 h | SMART on FHIR lab |
| 4 | Part 3 — compliance | 11 | 5.5 h | HITRUST evidence exercise |
| 5 | Part 4 — cloud platforms | 9 | 4.5 h | Capability-map exercise for your cloud |
| 6 | Part 5 — data platforms | 10 | 5 h | In-chapter lakehouse and OMOP exercises |
| 7–8 | Part 6 — AI/ML | 12 | 6 h | RAG lab adapted to a clinical corpus |
| 9 | Part 7 — genomics | 6 | 3 h | Variant-store lab |
| 10 | Part 8 — integration | 10 | 5 h | In-chapter integration exercises |
| 11 | Part 9 — reference architectures | 6 | 3 h | Critique one reference design |
| 12 | Part 10 + appendix | 9 | 4.5 h | Capstone |
| | **Total** | **102** | **51 h** | |

**What completion requires** is the hands-on column: the main item in each row on your track, ending with the capstone. The **Lab** sections of the other chapters are optional practice; doing all of them at 1–3 hours each would add roughly 100–300 hours. At 51 hours of reading plus roughly 2 hours of required hands-on work in each of the 12 weeks and a multi-session capstone, plan on 7–8 hours a week. If you have less, cut parts, not the required hands-on work: an experienced cloud architect can skim Part 4, and someone not touching genomics can skip Part 7.

## How the labs work

Each lab is one of three things. The chapter's **Lab** section tells you which.

| Kind | What you get | What you do |
| --- | --- | --- |
| **Runnable lab** | A public repository with working code, tests, and instructions | Clone it, run it, then extend or adapt it as the chapter asks |
| **Scaffold** | A public repository with a README and an architecture note; build-out is planned | Use the note as the design brief and do the chapter's self-contained exercise |
| **In-chapter exercise** | Steps and expected results in the chapter itself | Work it with public data, a spreadsheet, or a public sandbox |

### The lab catalog (December 2026)

The [README](../../README.md) holds the current status table; if it disagrees with this one, the README is right.

| Lab | Repository | Status | Used in |
| --- | --- | --- | --- |
| FHIR interoperability | [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) | **Runnable**: a SMART on FHIR app (FastAPI, tests, Dockerfile). HL7v2 conversion is planned, not present | Parts 2, 8 |
| RAG on GCP | [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) | **Runnable**: a general-purpose RAG starter with offline mode, evaluation scaffolding, and Terraform. Its sample data is not clinical; the exercise is adapting it to a clinical corpus | Part 6 |
| Variant store on AWS | [`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws) | **Runnable**: compares S3 Tables, Iceberg, Delta, and Hail designs joined to OMOP. The S3 Tables loader stops short of the Iceberg commit, which is left as a stub for you | Part 7 |
| Synthetic clinical data | [`hls-synthea-data`](https://github.com/anothernoise/hls-synthea-data) | Scaffold — build-out planned | Data foundation |
| RWD lakehouse (OMOP) | [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) | Scaffold — build-out planned | Part 5 |
| Medical-imaging AI | [`hls-imaging-ai`](https://github.com/anothernoise/hls-imaging-ai) | Scaffold — build-out planned | Part 6 |
| PBM claims engine on AWS | [`hls-pbm-claims-aws`](https://github.com/anothernoise/hls-pbm-claims-aws) | Scaffold — build-out planned | Parts 5, 8 |
| Genomics pipeline | upstream [`nf-core/rnaseq`](https://github.com/nf-core/rnaseq) | In-chapter exercise on the public pipeline; no bootcamp repository | Part 7 |
| Agentic AI | none | In-chapter exercise; no bootcamp repository | Part 6 |

**Solution material.** Reference solutions and instructor notes are kept private and are still in progress. Nothing in this book depends on them. To ask about availability for a cohort or for teaching, see the licensing note in the README.

**Synthetic data only.** Use synthetic data such as Synthea output or a public sandbox. Never put real PHI in a lab repository or a public test server; that is the first rule of [Part 3](../03-compliance/00-hipaa.md).

### Definition of done for a lab or exercise

A lab is finished when you can hand someone the following, not when the code runs once.

| Evidence | Why |
| --- | --- |
| The artifact: running code, a query with its result, a diagram, or a completed table | Proof that you built it |
| One paragraph: what you changed from the starting point and why | Shows judgment, not copying |
| One ADR for the most consequential choice ([C4 & ADRs](../01-foundations/02-c4-and-adrs.md)) | Practices the capstone format |
| Cost and teardown note: what was running, what it cost, proof it is gone | See the cost guardrail in [How to use this book](./00-how-to-use.md) |
| A list of what you could not verify | Honest gaps beat confident guesses in a design review |

Keep these in one repository of your own. By the end it is a portfolio.

## Assessment

There is no exam and no automatic grading. You assess yourself three ways, in increasing weight:

1. **Check yourself.** Every chapter ends with questions answerable from its text. If you cannot answer one, re-read that section before moving on.
2. **Lab evidence.** The definition of done above, per lab or exercise.
3. **Capstone.** [Part 10](../10-sa-craft/03-capstone.md) sets a brief: a digital-health platform across the US, Canada, and the EU. You deliver requirements, C4 diagrams, at least three ADRs, a compliance mapping, a cost model, a security review pack, and stakeholder briefs. The rubric has five dimensions: correctness, compliance, trade-offs, cost, and communication.

Score your capstone against the rubric first, then compare it with the [capstone exemplar](../10-sa-craft/04-capstone-exemplar.md). Read the exemplar only after you have drafted your own. In a cohort, the instructor or a peer does the review. Working alone, ask a colleague to play the CISO or CFO and challenge it.

## Completing the bootcamp

You have completed the bootcamp when you have evidence for the required hands-on items on your track and a capstone that holds up against the Part 10 rubric under someone else's questions. The book issues no certificate. What you leave with is the portfolio and the ability to defend it, which is what an SA interview or design review tests.

## Failure modes

- **Reading without building.** The most common one. Fifty hours of reading produces vocabulary, not skill.
- **Waiting for a scaffold to become a lab.** The in-chapter exercise is the lab; do it now.
- **Mistaking a starter for a domain solution.** `RAGonGCP` running with its sample profile is not a clinical RAG system until you have changed the corpus, the evaluation set, and the safety checks.
- **Leaving cloud resources running.** Managed FHIR stores bill by the hour whether or not you use them (see the [cost chapter](../01-foundations/03-tradeoffs-tco.md)).
- **Reading the exemplar first.** It anchors your design and removes the practice of deciding.

## Lab

Build your own plan. It takes about 30 minutes.

1. Copy the 12-week table. Delete the parts outside your track and recompute the reading hours (chapters × 0.5).
2. For each remaining part, write which kind of lab it has (runnable, scaffold, in-chapter) from the catalog.
3. Divide total hours by the hours you can give each week. If the answer is more than 16 weeks, cut scope again.
4. Create the portfolio repository and add an empty definition-of-done checklist for the first lab.

## Design guidance

1. **Plan from hours, not enthusiasm.** Count chapters, multiply, and compare with your calendar.
2. **Read Module 0 and Parts 1–3 in order**, then branch.
3. **Produce evidence every week**, however small. A weekly artifact keeps reading honest.
4. **Check lab status in the README before you start a part**, so a scaffold does not surprise you.
5. **Write the ADR and the teardown note while the lab is fresh.**
6. **Get the capstone challenged by another person.** Self-review finds errors; it does not find blind spots.

## Check yourself

1. Which modules should you read before branching into the platform, AI, and genomics parts, and why?
2. How many chapters does the book have, and what reading time does that imply at 30 minutes each?
3. Name the three runnable labs and say what each one does *not* yet include.
4. A chapter's lab repository is a scaffold. What do you do?
5. List the five pieces of evidence in the definition of done.
6. What are the five rubric dimensions of the capstone, and when should you read the exemplar?

## Further reading

- [How to use this book](./00-how-to-use.md) — reading paths and toolkit
- [The SA operating model](./02-sa-operating-model.md) — the loop the labs exercise
- [Capstone](../10-sa-craft/03-capstone.md) and [capstone exemplar](../10-sa-craft/04-capstone-exemplar.md)
- [Synthea](https://github.com/synthetichealth/synthea) — the open-source synthetic patient generator
- [nf-core/rnaseq](https://github.com/nf-core/rnaseq) — the public pipeline used in the Part 7 exercise
