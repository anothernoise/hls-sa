# Trade-offs, TCO & cost

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Build a reproducible Total Cost of Ownership (TCO) model for a cloud HLS system from published prices and stated assumptions.
- Read a managed FHIR store's price list and say which meter dominates the bill at a given scale.
- Add the cost lines a cloud calculator never shows: people, EHR vendor fees, terminology licences, and validation.
- Apply a trade-off framework to common SA choices (build vs. buy, managed vs. self-hosted, multi-region vs. single).

## TCO: the three cost buckets

Total Cost of Ownership is the full cost of a system over its lifetime, not just its build cost. In HLS, teams tend to model the cloud bill carefully and forget that it is usually the *smallest* recurring line.

```mermaid
flowchart LR
  Build["Build cost<br/>Engineering, tooling,<br/>cloud (dev/staging)"] --> TCO
  Run["Run cost<br/>Cloud infra, licences,<br/>operations, support"] --> TCO
  Opportunity["Opportunity cost<br/>What you cannot build<br/>while building this"] --> TCO
  TCO["TCO"]
```

- **Build cost** is one-time or per-sprint: engineering hours, vendor interface builds, validation, cloud spend during development.
- **Run cost** recurs: cloud infrastructure, managed-service fees, licences, and the people who keep it running (on-call, patching, upgrades, cost reviews).
- **Opportunity cost** is invisible but real: while your team builds a custom HL7v2 integration engine, it is not building features.

**Rule of thumb:** managed services move cost from build and opportunity into run. Self-hosting moves it back into build and into people.

## What a managed FHIR store actually charges for

Before modelling anything, read the price list and identify the *meters*. The table shows the published AWS HealthLake prices as of December 2026 ([AWS HealthLake pricing](https://aws.amazon.com/healthlake/pricing/); the examples on that page use US East, N. Virginia). HealthLake has two tiers: **Advanced**, the default since September 2023, which adds SMART on FHIR and Bulk export v2, and the older **Standard**.

| Meter | Advanced | Standard | Notes |
| --- | --- | --- | --- |
| Data store | \$0.27 per hour | \$0.27 per hour | Billed from creation to deletion, whether or not anyone queries it |
| Included with the hourly fee | 10 GB storage and 3,500 queries per hour | same | Pooled **across all your data stores**, not per store |
| Extra storage | \$0.37 per GB-month | \$0.25 per GB-month | Rounded up to the next GB |
| Extra queries | \$0.048 per 10,000 | \$0.015 per 10,000 | Rounded up to the next 10,000 |
| Bulk data import | Free for the first two months, then billed per API call at the query rate | Free | Matters for a large backfill |
| Export / transformation for analytics | \$0.19 per GB | \$0.19 per GB | |
| Integrated medical NLP | \$0.0010 per 100 characters | same | Optional |
| FHIR Subscriptions | \$2.00 per million events to EventBridge, \$0.90 per million REST-hook | not offered | 100,000 free events per channel each month |

Three things follow from that table, and they are the opposite of what most people assume:

1. **The floor is the hourly fee.** 720 hours × \$0.27 = **\$194.40 per month per data store**, even an empty one. Every dev and test store costs the same floor.
2. **Requests are cheap.** One million extra queries cost 100 × \$0.048 = **\$4.80**. A request-heavy workload does not make a managed FHIR store expensive.
3. **Storage is what scales.** \$0.37 per GB-month is about 16 times the S3 Standard price of \$0.023 per GB-month (first 50 TB, US East, [S3 pricing](https://aws.amazon.com/s3/pricing/)). What you keep *inside* the FHIR store is the main cost decision.

Google Cloud Healthcare API and Azure Health Data Services use different meters. Do not carry HealthLake numbers across: read [Cloud Healthcare API pricing](https://cloud.google.com/healthcare-api/pricing) and [Azure Health Data Services pricing](https://azure.microsoft.com/en-us/pricing/details/health-data-services/) and rebuild the table.

## Worked example: pricing a FHIR interoperability platform

**System.** The [FHIR interoperability platform](../09-reference-architectures/01-fhir-interop.md) for a mid-size health system: an interface engine receives HL7v2 over MLLP, a converter function turns messages into FHIR writes, HealthLake stores them, apps read through an API gateway, and a monthly incremental export feeds the lakehouse.

**Step 1 — write the assumptions down.** These are inputs you replace with your own measurements (interface-engine message counts, current database size). They are illustrative, not benchmarks.

| # | Assumption | Value |
| --- | --- | --- |
| A1 | Production FHIR data stored | 1 TB (1,024 GB) |
| A2 | App reads and searches | 50,000 per day |
| A3 | HL7v2 messages converted, one FHIR write each, each write metered as one query | 100,000 per day |
| A4 | Data exported to the lakehouse (incremental) | 100 GB per month |
| A5 | Converter function size and duration | 512 MB, 200 ms average |
| A6 | Application and access logs ingested | 50 GB per month |
| A7 | Non-production data stores (dev, test), synthetic data, negligible traffic | 2 stores, 5 GB each |
| A8 | Month length (as in AWS's examples) | 30 days = 720 hours |

**Step 2 — collect unit prices** (US East, N. Virginia, list price, December 2026; free tiers ignored to stay conservative): HealthLake Advanced as above; [API Gateway](https://aws.amazon.com/api-gateway/pricing/) HTTP API \$1.00 per million requests (REST API \$3.50 per million); [Lambda](https://aws.amazon.com/lambda/pricing/) \$0.20 per million requests plus \$0.0000166667 per GB-second (x86); [CloudWatch Logs](https://aws.amazon.com/cloudwatch/pricing/) \$0.50 per GB ingested (Standard log class) and \$0.03 per GB-month stored.

**Step 3 — do the arithmetic, one line per meter.**

| Line | Arithmetic | Monthly |
| --- | --- | --- |
| HealthLake data store (prod) | 720 h × \$0.27 | \$194.40 |
| HealthLake extra storage | (1,024 − 10) GB × \$0.37 | \$375.18 |
| HealthLake extra queries | (50,000 + 100,000) × 30 = 4,500,000; included 3,500 × 720 = 2,520,000; extra 1,980,000 = 198 × \$0.048 | \$9.50 |
| HealthLake export | 100 GB × \$0.19 | \$19.00 |
| API Gateway (HTTP API) | 50,000 × 30 = 1.5 M × \$1.00 | \$1.50 |
| Lambda converter | 3 M × \$0.20 = \$0.60; 3,000,000 × 0.2 s × 0.5 GB = 300,000 GB-s × \$0.0000166667 = \$5.00 | \$5.60 |
| Log ingestion | 50 GB × \$0.50 | \$25.00 |
| Log storage (month 1) | 50 GB × \$0.03 | \$1.50 |
| **Production subtotal** | | **\$631.68** |
| Non-prod data stores | 2 × \$194.40 = \$388.80; 10 GB × \$0.37 = \$3.70 (prod already used the pooled 10 GB) | \$392.50 |
| **Cloud total** | | **\$1,024.18 per month ≈ \$12,290 per year** |

The first two lines reproduce AWS's own 1 TB example on the pricing page (\$194.40 + \$375.18), a useful check that you are reading the meters correctly.

**Step 4 — run the sensitivity.** Vary one input at a time and see which one moves the bill.

| Change | Arithmetic | That line becomes |
| --- | --- | --- |
| Operations rise to 1 M per day | 30,000,000 − 2,520,000 = 27,480,000 = 2,748 × \$0.048 | \$131.90 |
| Operations rise to 10 M per day | 300,000,000 − 2,520,000 = 297,480,000 = 29,748 × \$0.048 | \$1,427.90 |
| 10 M per day, every traffic-driven line scaled (about 67 ×) | Queries \$1,427.90 + API Gateway 100 M × \$1.00 per million = \$100 + Lambda \$373.33 + log ingestion 3,333 GB × \$0.50 = \$1,666.67 + log storage \$100 | \$3,667.90 for these lines, up from \$43.10 |
| Storage grows to 5 TB | (5,120 − 10) × \$0.37 | \$1,890.70 |
| Storage grows to 10 TB | (10,240 − 10) × \$0.37 | \$3,785.10 |
| Full 1 TB re-export every month | 1,024 × \$0.19 | \$194.56 |
| Logs kept six years in CloudWatch | 72 months × 50 GB = 3,600 GB × \$0.03 | \$108.00 per month by year six |

Reading: a sixty-seven-fold increase in traffic (150,000 to 10 M operations a day) adds about \$1,400 a month on HealthLake's query meter, but about \$3,600 once API Gateway, Lambda and above all log ingestion scale with it. A ten-fold increase in stored data adds about \$3,400. **At this example's traffic, storage and the number of environments drive the bill; at much higher traffic, log volume becomes a driver too,** so decide what you log. At very high request rates, also check the service quotas and throttling. Check the quotas before you promise a throughput NFR ([AWS chapter](../04-cloud-platforms/01-aws.md) sizes a load against them).

**Caveats to state in the estimate.**

- The pricing page calls the allowance "per hour" but says included queries are calculated monthly, and its example bills the average hourly excess. The model above uses the monthly reading.
- The page lists create, read, update, delete and search as ways to query; it does not say how a transaction Bundle with many entries is metered. A3 is therefore an assumption. Confirm it with a small load test and the [AWS Pricing Calculator](https://calculator.aws).
- An initial backfill through bulk import is free only for a new Advanced store's first two months.
- HealthLake has no MLLP listener, so the interface engine that terminates MLLP is a separate cost line (below).

## The costs the cloud calculator leaves out

The \$12,290 a year above is the part a calculator can see. A defensible TCO adds at least these lines. Where no public price exists, the honest entry is "quote required" with the unit driver, not a guess.

| Line | Unit driver | Where the number comes from |
| --- | --- | --- |
| **People — build** | Engineer-months to deliver | Your plan × your loaded rate |
| **People — run** | Fraction of an engineer for on-call, patching, upgrades, access reviews, cost reviews | Your rota × your loaded rate |
| **EHR vendor fees** | Per interface, per app listing, per connection, or annual programme fee | Vendor quote; no public price list. For certified API technology, [45 CFR 170.404(a)(3)](https://www.ecfr.gov/current/title-45/section-170.404) prohibits any fee it does not expressly permit. Development, deployment, upgrade, and hosted-usage fees may be charged to the provider organisation (the "API Information Source"); an app developer (an "API User") may be charged only for value-added services that are not needed to build and deploy a production app. Re-check the text: ONC's HTI-5 rule takes effect 28 December 2026. |
| **Interface engine** | Licence or subscription, plus the hosts that terminate MLLP | Vendor quote or your hosting cost |
| **Terminology licences** | Per product, per user, or per country | SNOMED CT carries no charge in the US and other member territories through the UMLS licence; fees may apply elsewhere ([NLM](https://www.nlm.nih.gov/healthit/snomedct/snomed_licensing.html)). Any product that uses or displays CPT needs an AMA licence, with royalties that depend on product type and user type ([AMA](https://www.ama-assn.org/practice-management/cpt/ama-cpt-licensing-overview)). LOINC is available at no cost under Regenstrief's terms ([LOINC licence](https://loinc.org/license/)). |
| **Validation and assurance** | Interfaces × test scripts × hours; assessments per year | Interface and clinical-safety testing for each feed; the HIPAA risk analysis; penetration testing; a [HITRUST](../03-compliance/01-hitrust.md) assessment if customers demand it; computer system validation if the system is [GxP](../03-compliance/02-gxp-part11.md)-relevant |
| **Exit cost** | GB exported, re-validation effort | A full export of 1 TB is 1,024 × \$0.19 = \$194.56; re-testing every interface is the real cost |

### Putting a number on people

You can bound the people line from public data. The US Bureau of Labor Statistics reports a median annual wage for software developers of \$135,980 (May 2025, [BLS](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm)), and that wages and salaries are 70.0% of private-industry employer compensation cost (September 2026, [BLS ECEC](https://www.bls.gov/news.release/ecec.nr0.htm)). Compensation alone for one median developer is therefore about \$135,980 ÷ 0.70 = **\$194,257 per year**, before equipment, management, and office overhead. Use your organisation's real loaded rate; this is a floor for illustration.

If operating the managed platform takes a quarter of one engineer (an assumption — measure yours), the run-people line is 0.25 × \$194,257 = **\$48,564 per year: about four times the entire cloud bill.** That ratio, not the HealthLake price, is what should shape the design.

## HLS-specific cost drivers

For the managed FHIR store the levers follow from the example: minimise always-on stores, keep bulky documents and images in object storage and point to them (`DocumentReference.content.attachment.url`), and export incrementally. Other lines that surprise HLS teams:

| Service / resource | The surprise | Mitigation |
| --- | --- | --- |
| DICOM / imaging storage | Volume grows without bound, retention is long, egress is charged | Keep images in the same region as compute; tier by access pattern (see [DICOM & imaging](../02-interoperability/02-dicom-imaging.md)) |
| Snowflake compute | Warehouses that never suspend. Billing is per second with a one-minute minimum each time a warehouse starts or resumes ([Snowflake](https://docs.snowflake.com/en/user-guide/cost-understanding-compute)) | Set `AUTO_SUSPEND`; separate dev and prod warehouses |
| Steady-state compute | Paying on-demand rates for always-on services | Commit where load is predictable: AWS quotes savings of up to 66% for Compute Savings Plans and up to 72% for EC2 Instance Savings Plans on one- or three-year terms ([AWS](https://aws.amazon.com/savingsplans/compute-pricing/)) |
| Audit-log retention | The archive grows every month for years | Decide the retention period explicitly (see [HIPAA](../03-compliance/00-hipaa.md)), then tier old logs to cheaper storage |

## The trade-off axes every SA navigates

Architectural trade-offs are not "good vs. bad". They are "which cost are you willing to pay?"

### Build vs. buy

| | Build | Buy / managed |
| --- | --- | --- |
| **When to choose** | No vendor solves it; it is core differentiation | Commodity capability; vendor signs a BAA and holds the certifications your customers ask for |
| **Pay with** | Engineering time, opportunity cost, operational burden | Run cost; vendor lock-in; less control over roadmap and quotas |
| **HLS example** | Custom OMOP ETL for a proprietary source schema | Managed FHIR store for standard interoperability |

### Managed vs. self-hosted: compute the break-even

Take the HealthLake-specific lines from the example: three data-store floors (\$583.20), storage (\$375.18 + \$3.70), queries (\$9.50), and export (\$19.00) = \$990.58 per month, or **\$11,887 per year**. Against the \$194,257 engineer-year, that is 6.1%, roughly **three weeks of one engineer**. Self-hosting a FHIR server (for example HAPI FHIR on Kubernetes with a managed PostgreSQL) wins on cost only if servers, database, upgrades, patching, backups and added on-call *together* cost less than about three engineer-weeks a year. At this scale they will not.

Now rerun at 10 TB: \$583.20 + \$3,785.10 + \$3.70 + \$9.50 + \$19.00 = \$4,400.50 per month, about **\$52,806 per year**, or 27% of an engineer-year. The answer is no longer obvious, and it is worth pricing the self-hosted infrastructure properly. The break-even moves mainly with **stored volume**; request volume matters only far above this example's traffic. Cost is also not the only axis: a compliance constraint, a required FHIR feature, or a data-residency rule can decide the question before the arithmetic does (see [portability & lock-in](../04-cloud-platforms/08-portability-lock-in.md)).

### Multi-region vs. single-region

Multi-region active-active buys availability by paying for a second copy of most of the stack, a harder operational model (replication, failover testing, split-brain handling), and a data-residency question. For most provider systems, **single-region multi-AZ with a tested restore and a tested downtime procedure** is the right balance; reserve multi-region for systems whose outage stops care or payment at national scale.

### Latency vs. cost

Caching FHIR reads reduces latency but introduces staleness, which is unacceptable for data that must reflect the latest order, such as an active medication list. At \$4.80 per extra million queries, caching a managed FHIR store is a *latency* decision; it rarely pays for itself as a cost measure.

## Failure modes in cost models

- **Unit slips.** "Per read" versus "per 10,000 reads" is a 10,000-fold error. Write the unit next to every price and show the arithmetic.
- **Modelling one environment.** Non-production stores were 38% of the cloud total above, and pooled allowances mean a new store adds no free storage or queries.
- **Pricing only the cloud.** The people line was four times the cloud bill.
- **Treating list price as final.** Negotiated discounts, commitments, and support plans change the total; say whether your figure is list price.
- **No date on the estimate.** Prices change. Put "as of" and the region on every table.

## Lab

There is no lab repository for this chapter; the exercise needs a spreadsheet and the public pricing pages.

1. Copy the assumptions table (A1–A8) and change A1 to 3 TB and A7 to four non-production stores.
2. Recompute every line of Step 3 from the price table. Expected HealthLake storage line: (3,072 − 10) × \$0.37 = \$1,132.94.
3. Rebuild the same model for one other platform from its pricing page ([Cloud Healthcare API](https://cloud.google.com/healthcare-api/pricing) or [Azure Health Data Services](https://azure.microsoft.com/en-us/pricing/details/health-data-services/)). List its meters first; they will not match HealthLake's one for one.
4. Add the non-cloud lines. Mark each as a figure with a source, or "quote required" with a named owner.
5. Write one sentence naming the input that dominates each model, and the break-even in engineer-weeks.

## Design guidance

1. **Start from the meters, not the service name.** Copy the price table, with units, into the estimate before calculating anything.
2. **Separate assumptions from prices.** Assumptions are yours to defend; prices are the vendor's and carry a date and a link.
3. **Show one line of arithmetic per meter** so a reviewer can reproduce the total with a calculator.
4. **Run a sensitivity table** and say in one sentence which input dominates. Design around that input.
5. **Add the non-cloud lines** even when the entry is "quote required". An empty line with a named owner is better than a missing one.
6. **State the break-even in engineer-weeks.** It is the unit decision-makers already reason in.
7. **Record the choice in an ADR** ([C4 diagrams & ADRs](./02-c4-and-adrs.md)) with the date of the prices, and re-run the model when volume or prices change.

## Check yourself

1. In the worked example, which single assumption would you change to double the HealthLake bill, and which could increase ten-fold with little effect? Show the arithmetic.
2. A team wants to self-host HAPI FHIR "to avoid per-request charges." Using the price table, what does a million extra queries cost, and what is the stronger argument for or against self-hosting?
3. Why do two non-production data stores holding almost no data still cost \$392.50 a month in the example?
4. Name four cost lines that never appear in a cloud pricing calculator, and the unit driver for each.
5. A clinical app shows the active medication list. Is caching FHIR reads an appropriate cost measure here? Why or why not?

## Further reading

- [AWS HealthLake pricing](https://aws.amazon.com/healthlake/pricing/) — the meters and two worked examples
- [AWS Pricing Calculator](https://calculator.aws), [Google Cloud pricing calculator](https://cloud.google.com/products/calculator), [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [FinOps Framework](https://www.finops.org/framework/) — operating model for cloud cost management
- [45 CFR 170.404 — API conditions of certification, including fees](https://www.ecfr.gov/current/title-45/section-170.404)
- [NLM — SNOMED CT licensing in the US](https://www.nlm.nih.gov/healthit/snomedct/snomed_licensing.html) and [AMA — CPT licensing overview](https://www.ama-assn.org/practice-management/cpt/ama-cpt-licensing-overview)
- [Snowflake — understanding compute cost](https://docs.snowflake.com/en/user-guide/cost-understanding-compute)
- [BLS — Employer Costs for Employee Compensation](https://www.bls.gov/news.release/ecec.nr0.htm)
