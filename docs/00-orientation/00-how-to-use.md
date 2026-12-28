# How to use this book

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain what this book does and does not try to teach.
- Choose a reading path that fits your background and budget the time honestly.
- Set up the tooling for the runnable labs and confirm it works with one command.
- Read a chapter the way it is built: dated facts, an exercise, and questions you can answer from the text.
- Turn a real project question into a short list of chapters and a decision record.

## What this book is

A **course** for becoming a Solution Architect (SA) in health & life science (HLS). It is opinionated and practical: every concept is there to help you make a design decision on a real project. It is *not* an exam cram for a cloud certification, legal advice, or a substitute for your organization's compliance and clinical-safety functions.

The book braids three strands:

```mermaid
flowchart LR
  Craft["SA craft<br/>(design, trade-offs, comms)"] --> Solution
  Domain["HLS domain<br/>(FHIR, HIPAA, genomics)"] --> Solution
  Platforms["Cloud platforms<br/>(AWS, GCP, Azure, Databricks, Snowflake)"] --> Solution
  Solution["A defensible solution architecture"]
```

You need all three. An architect who knows AWS cold but cannot read an HL7 message will design the wrong thing confidently. One who knows clinical workflows but cannot reason about cost or security will design something that never ships.

## Reading paths

The book is Module 0, ten parts, and an appendix: 102 chapters as of December 2026. [SUMMARY](../../SUMMARY.md) is the authoritative table of contents.

| If you are… | Start at | Then |
| --- | --- | --- |
| An engineer new to architecture **and** healthcare | Module 0, then Part 1 | Go in order |
| An experienced architect new to healthcare | Module 0 | Parts 2 and 3, then the part that matches your project |
| A healthcare data person new to cloud and the SA role | Module 0, then Part 1 | Part 4, then [data strategy](../05-data-platforms/04-data-strategy.md) in Part 5 |
| Working across the US, Canada, or the EU | Module 0, then Part 1 | [Regional compliance](../03-compliance/05-regional-compliance.md) before anything region-specific |
| Working in precision medicine | Module 0, Parts 2–3 | [Oncology data](../02-interoperability/10-oncology-data.md), [genomics data standards](../07-genomics/04-genomics-data-standards.md), then Part 7 |
| Deciding SA vs SE, or leveling yourself | [The SA & SE skills matrix](../01-foundations/04-sa-se-skills-matrix.md) | Follow the gaps it surfaces |
| Here for a specific problem | The relevant part | Use the worked example below |

**Time budget.** At about 30 minutes a chapter, reading all 102 chapters is about 51 hours. Almost every chapter also has a **Lab** section; doing every one at 1–3 hours each would add roughly 100–300 hours. The 10–12 week course at 7–8 hours a week assumes much less: about one main hands-on item per part or week, plus a multi-session capstone. It is not a weekend, and most readers do not read everything. [Bootcamp format & labs](./03-bootcamp-format.md) has a week-by-week plan you can cut down.

## How chapters are structured

Every chapter follows the same order:

| Section | What it is for | How to use it |
| --- | --- | --- |
| **Last reviewed** line | The date the chapter's facts were last checked against their sources | Treat anything dated, versioned, or priced as "true on that date" |
| **Learning objectives** | What "done" looks like | Skim first; come back at the end and test yourself |
| Content, diagrams, worked example | The concepts, with at least one concrete artifact | Reproduce the artifact: run the query, redo the arithmetic |
| **Lab** | A runnable lab where one exists, otherwise a self-contained exercise | Do it; reading the steps is not the same |
| **Design guidance** | The chapter compressed into rules you can apply | Copy the relevant ones into your design notes |
| **Check yourself** | Questions answerable from the chapter text | If you cannot answer one, re-read that section |
| **Further reading** | Primary sources | Open them when a decision depends on the detail |

Acronyms and terms of art (HIPAA, FHIR, GxP, OMOP, HITRUST) are auto-linked to the [Glossary](../../GLOSSARY.md), each with a definition, most with a primary-source reference.

### Reading dated facts

HLS architecture rests on facts that expire: rules phase in or are withdrawn, standards publish new versions, cloud services are renamed, retired, or repriced. The book writes these as "as of" statements with a link. Before a dated fact goes into a design, a contract, or a compliance position, open the linked source and confirm it. The [freshness policy](../appendix/maintenance.md) describes the review routine; you can run the same routine on your own documents.

## Labs: what exists today

Not every chapter has a companion repository. Three labs are runnable, four repositories are scaffolds with build-out planned, and the remaining chapters give a self-contained exercise. The catalog and its status are in [Bootcamp format & labs](./03-bootcamp-format.md). Where a chapter has no runnable lab, its **Lab** section is the exercise.

## Set up your toolkit

Install only what your path needs.

| Tool | Needed for | Notes |
| --- | --- | --- |
| Git and a terminal | Everything | |
| **Python 3.11+** and [**uv**](https://docs.astral.sh/uv/) (or `pip`) | The SMART on FHIR lab, the RAG lab, the variant-store lab | The repositories' READMEs give the exact commands |
| **Docker** | Running the SMART app container; running a local FHIR server | |
| [**Terraform**](https://developer.hashicorp.com/terraform/install) 1.5 or later | Cloud mode of the RAG lab; the variant-store infrastructure | Not needed for offline modes |
| A cloud account with a small budget | Only the cloud modes: Google Cloud for the RAG lab, AWS for the variant store | The RAG lab has an offline mode that needs no account |
| A **FHIR sandbox** | Part 2 and Part 8 exercises | The public [HAPI FHIR test server](https://hapi.fhir.org/) for plain REST; the [SMART launcher](https://launch.smarthealthit.org/) for app-launch flows |
| A spreadsheet | Cost and sizing exercises | |

### Smoke test: one request, one Bundle

Confirm your terminal can reach a FHIR server and that you can read the answer. The public HAPI server needs no account.

```bash
curl -s -H 'Accept: application/fhir+json' \
  'https://hapi.fhir.org/baseR4/Patient?_count=1'
```

Expected: a JSON document whose `resourceType` is `Bundle`, whose `type` is `searchset`, and whose `entry` array holds one `Patient` resource. Then ask the server what it is:

```bash
curl -s -H 'Accept: application/fhir+json' \
  'https://hapi.fhir.org/baseR4/metadata?_elements=fhirVersion'
```

Expected: a `CapabilityStatement` with `fhirVersion` `4.0.1`, which is FHIR R4. If you can explain those two responses after [FHIR fundamentals](../02-interoperability/01-fhir.md), the setup is done.

> **Two guardrails.**
>
> **No real data.** The public test server holds synthetic and user-submitted test data that anyone can read. Never send PHI to it or put PHI in a lab repository.
>
> **Tear down what you start.** Managed healthcare services can bill by the hour whether or not you use them: an empty AWS HealthLake data store is about \$194 a month (see [Trade-offs, TCO & cost](../01-foundations/03-tradeoffs-tco.md)). Treat `terraform destroy` and a check of the billing console as part of finishing a lab.

## Worked example: from a project question to a reading list

You rarely read a reference book front to back at work. The pattern below turns a question into a bounded piece of reading and a recorded decision.

**Question from a project:** "A hospital customer wants our app to read lab results from their EHR. What do we need?"

| Step | What you do | Where |
| --- | --- | --- |
| 1. Name the segment and the regulator | Provider; HIPAA; the app vendor is a business associate | [Industry map](./01-hls-industry-map.md) |
| 2. Find the standard | FHIR R4 `Observation` with US Core profiles; authorization through SMART on FHIR | [FHIR](../02-interoperability/01-fhir.md), [SMART on FHIR](../02-interoperability/05-smart-on-fhir.md) |
| 3. Check the constraint | A BAA, minimum-necessary scopes, an audit trail | [HIPAA](../03-compliance/00-hipaa.md) |
| 4. See it working | Run the SMART on FHIR lab against a sandbox | [Building a SMART app](../08-integration/08-building-smart-app.md) |
| 5. Confirm the dated facts | Which US Core and SMART versions the customer's EHR is certified to | The chapter's linked sources |
| 6. Record the decision | One ADR: options, choice, consequences, date | [C4 diagrams & ADRs](../01-foundations/02-c4-and-adrs.md) |

Six chapters, not 102, and the output is an ADR someone else can review. Step 5 is the one people skip, and it is the one that causes rework.

## Failure modes

- **Reading without building.** Vocabulary without practice does not survive a design review.
- **Quoting a dated fact without re-checking it.** The book was correct on its review date; your project is on a later one.
- **Treating the book as legal or clinical advice.** It tells you which questions to bring to counsel, privacy, quality, and clinicians. It does not answer for them.
- **Carrying a pattern across segments.** Check the [industry map](./01-hls-industry-map.md) before reusing a provider pattern in pharma, or the reverse.
- **Assuming every chapter has a runnable repository.** Check the lab status before you plan your week.

## Lab

A 45-minute setup exercise.

1. Run both smoke-test commands and save the output.
2. In the first response, find the patient's `id` and fetch that one resource directly (`.../baseR4/Patient/<id>`). Note how the response differs from a Bundle.
3. Pick your row in the reading-path table and list the parts you will read. Compute your reading hours (chapters × 0.5) from [SUMMARY](../../SUMMARY.md).
4. Write your own project question and fill in the six-step table for it. Leave step 4 blank if no lab fits; that is an honest answer.

## Design guidance

1. **Read for a decision.** Start from a question, pick the chapters, end with an ADR.
2. **Do Module 0 and Parts 1–3 before specializing.** Later parts assume their vocabulary.
3. **Reproduce at least one artifact per chapter**: run the query, redo the sum, redraw the diagram.
4. **Re-verify anything dated, versioned, or priced** at its linked source before you rely on it.
5. **Use synthetic data and tear down cloud resources**, every time.
6. **Bring legal, privacy, and clinical-safety questions to the people accountable for them**, with the chapter as your briefing.

## Check yourself

1. Which of the three strands (craft, domain, platforms) is your weakest, and which part addresses it?
2. How long does reading the whole book take at the stated pace, and what does that imply for planning?
3. What does the "Last reviewed" line tell you, and what should you do before relying on a dated fact?
4. In the smoke test, what `resourceType` and `type` should the first response have, and what does `fhirVersion` 4.0.1 mean?
5. Name the two guardrails for labs and the reason for each.
6. In the worked example, which step is most often skipped, and what does skipping it cause?

## Further reading

- [Bootcamp format & labs](./03-bootcamp-format.md) — lab catalog, study plan, assessment
- [Freshness policy](../appendix/maintenance.md) — how and when chapters are re-verified
- [HAPI FHIR public test server](https://hapi.fhir.org/) and the [SMART App Launcher](https://launch.smarthealthit.org/)
- [uv documentation](https://docs.astral.sh/uv/) and [Terraform installation](https://developer.hashicorp.com/terraform/install)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) — the review method used in Part 1
