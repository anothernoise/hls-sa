# Health & Life Science Solution Bootcamp

**Read the book:** https://anothernoise.github.io/hls-sa/

> A hands-on **bootcamp** for engineers and data professionals moving into a
> **Solution Architect (SA)** role in healthcare, biotech, pharma, and medtech.

This is not just a handbook to read — it is a **bootcamp** built to take you from
"can build software" to "can own a health & life science solution architecture." It
braids three strands and backs them with hands-on labs and exercises:

1. **The SA craft** — turn ambiguous business problems into defensible designs,
   communicate trade-offs, and own a solution end-to-end.
2. **The health & life science (HLS) domain** — the data standards, regulations, and
   platform building blocks that make this industry different from everything else.
3. **Hands-on delivery** — modules pair concepts with labs and in-chapter exercises, so
   you finish with a portfolio of reference architectures you built yourself.

---

## Who this is for

You can already write code or build data pipelines. By the end you will:

- design systems, not just implement tickets;
- treat compliance (HIPAA, GxP, HITRUST, PIPEDA, GDPR) as a first-class requirement;
- speak fluently about clinical data (FHIR, HL7v2, DICOM, OMOP) and genomics;
- compare platforms (AWS, GCP, Azure, Databricks, Snowflake, NVIDIA, on-prem/hybrid) on merit;
- defend an architecture to a CISO, a clinician, and a CFO in the same meeting.

## Bootcamp format

- **Modules.** Module 0 (orientation) plus ten parts, each a module. Read Module 0 and
  Part 1 first; Parts 2–3 (clinical data + compliance) are foundational; the rest build on them.
- **Pace.** Self-paced or cohort-paced. A typical cohort runs ~10–12 weeks (roughly one
  part per week); self-paced learners go faster or slower. Budget ~30 min per chapter to
  read (about 51 hours for all 102 chapters) and 1–3 hours per lab.
- **Labs.** Modules link a companion lab repo or give a self-contained exercise (see the
  status table below). Labs are where the learning sticks.
- **Assessment.** Every chapter ends with *Check yourself* questions; each part has a lab
  deliverable; the bootcamp ends with a **capstone** (Part 10) — design a
  multi-jurisdiction HLS platform from a brief.
- **Completion.** There is no exam or certificate. You have completed the bootcamp when you
  have lab work for your track and a capstone that holds up against the rubric in Part 10.

## How the labs work (public starter + private solution)

Labs follow a two-repo model, and the lab set is still being built out — the table shows
what you can run today.

- **Starter repos (public).** Most labs have an open, public repo with the architecture
  write-up and, where built, runnable code and step-by-step instructions. You fork or clone
  these and build the solution yourself. The others are in-chapter exercises.
- **Solution material (private).** Reference solutions and instructor notes are
  kept in a private repository for enrolled participants. This material is in progress;
  ask about current availability (see **Licensing & access**).

| Lab | Starter repo (public) | Status (December 2026) | Used in |
| --- | --- | --- | --- |
| FHIR interoperability | [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) | **Runnable** — SMART on FHIR app (FastAPI, tests, Dockerfile). HL7v2 conversion planned. | Parts 2, 8 |
| RAG on GCP | [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) | **Runnable** — general-purpose RAG starter (offline mode, evaluation scaffolding, Terraform); the exercise is adapting it to a clinical corpus. | Part 6 |
| Variant store on AWS | [`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws) | **Runnable** — compares S3 Tables, Iceberg, Delta and Hail designs, joined to OMOP. | Part 7 |
| Synthetic clinical data (Synthea) | [`hls-synthea-data`](https://github.com/anothernoise/hls-synthea-data) | Scaffold — build-out planned. | Data foundation |
| RWD lakehouse (OMOP) | [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) | Scaffold — build-out planned. | Part 5 |
| Medical-imaging AI (MONAI) | [`hls-imaging-ai`](https://github.com/anothernoise/hls-imaging-ai) | Scaffold — build-out planned. | Part 6 |
| PBM claims engine on AWS | [`hls-pbm-claims-aws`](https://github.com/anothernoise/hls-pbm-claims-aws) | Scaffold — build-out planned. | Parts 5, 8 |
| Genomics pipeline | upstream [`nf-core/rnaseq`](https://github.com/nf-core/rnaseq) | In-chapter exercise on the public nf-core pipeline; no bootcamp repo yet. | Part 7 |
| Agentic AI | — | In-chapter exercise; no bootcamp repo yet. | Part 6 |

Where a lab is a scaffold, the chapter gives a self-contained exercise you can do without it.

> Solution material is private. To request access (for a cohort, for teaching, or for any
> reuse of the materials), see **Licensing & access** below.

## Prerequisites

- Comfort with one cloud provider and basic IaC (Terraform or CDK).
- Git, the command line, and one scripting language (Python is used in most labs).
- No prior healthcare knowledge required — that is what Parts 2–3 are for.

## Setup

See [How to use this book](docs/00-orientation/00-how-to-use.md) for the toolkit, and
[Bootcamp format & labs](docs/00-orientation/03-bootcamp-format.md) for how the modules,
labs, and assessments fit together. Unfamiliar acronym? Every defined term is auto-linked
to the [Glossary](GLOSSARY.md).

## Licensing & access

The materials are **proprietary — all rights reserved** (see [LICENSE](LICENSE)). You may
read the published book for personal study. **To teach, train, redistribute, use
commercially, or otherwise reuse the materials — including access to the private solution
repositories — please ask first:**

- Dmitry Shirokov · dmansh@gmail.com · [github.com/anothernoise](https://github.com/anothernoise)

Code samples in companion repos may carry their own licenses; where a repo specifies one,
that license governs its code.
