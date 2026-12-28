# AWS HealthOmics

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Name the HealthOmics components, say which are open to new customers and which are legacy, and explain how they fit together.
- Explain what HealthOmics gives you over a genomics stack you build on AWS Batch, and what it leaves with you.
- Estimate per-sample cost from AWS's published prices and spot the operational limits that break designs.
- Decide when managed genomics is the right call and when plain cloud batch or on-premises HPC is.

## What HealthOmics is

AWS HealthOmics is a HIPAA-eligible managed service for genomics and other omics data. AWS describes it as three components that can be used separately or together: **workflows**, **storage** and **analytics**. The status of the three is not the same, and that is the first thing to get right in a design (as of December 2026):

| Component | What it is | Status |
| --- | --- | --- |
| **Workflows** | Managed runs of WDL, Nextflow and CWL pipelines. *Private* workflows are your own definitions; *Ready2Run* workflows are prebuilt pipelines sold at a fixed price per run. | Generally available |
| **Sequence store** | Storage for *read sets* (FASTQ, BAM, CRAM) with tiering, compression and metadata. Billed per gigabase, not per gigabyte. | Generally available |
| **Reference store** | Storage for reference genomes (FASTA). One per account and Region. | Generally available |
| **Variant store** and **annotation store** (the "analytics" component) | Service-hosted tables of variants and annotations, queried through Athena and governed through Lake Formation. | **Closed to new customers since 7 November 2025**; existing customers continue |

So there are four store types, in two groups: two storage stores you can adopt today, and two analytics stores that only existing customers can use. A new design must not depend on a variant or annotation store. AWS's stated replacement is Apache Iceberg tables in Amazon S3 table buckets (S3 Tables), loaded by a Glue ETL job whose source AWS has published; [Variant store on AWS](./03-variant-store-aws.md) covers that design.

HealthOmics is now the only managed genomics workflow service left among the three hyperscalers (see the [capability map](../04-cloud-platforms/00-overview-capability-map.md) and [AWS for HLS](../04-cloud-platforms/01-aws.md)).

## How the pieces fit

```mermaid
flowchart TB
  Seq["Sequencer output<br/>(FASTQ, BAM, CRAM)"] --> SS["Sequence store<br/>(read sets, active and archive)"]
  Ref["Reference genome<br/>(FASTA)"] --> RS["Reference store"]
  SS --> WF["HealthOmics workflows<br/>(WDL, Nextflow, CWL)"]
  RS --> WF
  WF -->|"run outputs: BAM, gVCF, VCF"| S3["Amazon S3 bucket<br/>(your account)"]
  S3 -->|"Glue variant ETL"| TB["S3 table bucket<br/>(Iceberg variant tables)"]
  TB --> Q["Athena, EMR, Redshift"]
  S3 -.->|"existing customers only"| Legacy["Variant and annotation stores<br/>(legacy)"]
```

### Storage: sequence and reference stores

A sequence store holds read sets. Three behaviours shape designs:

- **Tiering is automatic.** A read set that has not been accessed for 30 days moves from `ACTIVE` to `ARCHIVE`. Archived data must be activated (an API call or console action) before it can be read, and the default quota is 25 concurrent activation jobs per Region.
- **Files are not bitwise-preserved.** The store compresses data as it tiers, so an exported file is not byte-identical to the imported one. Content integrity is tracked with a *HealthOmics ETag* computed over the sequence content, which stays stable across the life of the read set. A pipeline that verifies MD5 checksums of files against the sequencer manifest will fail after a round trip; verify the HealthOmics ETag instead.
- **Read access through S3 APIs.** Active read sets are exposed through S3 access-point URIs that support `GetObject`, `HeadObject`, `ListObjects` and `CopyObject` (read and copy out, not write). Tools built on HTSlib 1.20 or later (samtools, pysam), IGV and Mountpoint for Amazon S3 can read them directly. Every object carries `omics:subjectId` and `omics:sampleId` tags, which lets you write IAM conditions per subject or sample.

### Workflows

A *workflow* is a pipeline definition; a *run* is one invocation; a *task* is one process inside a run. Things an architect should know:

- **Definition and containers.** A private workflow is a zipped WDL, Nextflow or CWL definition (or one pulled from a Git repository) plus a JSON parameter template. Task containers are pulled through Amazon ECR; besides your private repositories, the service supports images from public registries such as Docker Hub, Quay and NVIDIA NGC when you configure ECR for them.
- **Networking is restricted by default.** A run's networking mode is `RESTRICTED` unless you set `VPC`, so a task that downloads a reference from the internet at run time fails. Stage references and databases in S3 or the reference store. Licensed tools can be an exception: each DRAGEN task validates its Illumina licence over the internet, so those runs need `VPC` mode with a NAT gateway ([DRAGEN on HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/workflows-illumina-dragen.html)).
- **Versions are immutable.** Workflow versions cannot be edited after creation, which is what lets a run record point at exactly one definition.
- **Engine versions constrain porting.** For Nextflow, HealthOmics offers 22.04.0, 23.10.0 (the default), 24.10.8, 25.10.0, 26.04.0 and 26.10.0, and 26.04 and later use the strict syntax parser by default ([version support](https://docs.aws.amazon.com/omics/latest/dev/workflows-lang-versions.html#workflows-lang-versions-nextflow)). Pin it with `manifest.nextflowVersion`. A pipeline that needs 25.10.4 or later, such as `nf-core/rnaseq` 3.28.0, has to run on 26.04.0 or later.
- **Run groups** cap vCPUs, run duration and concurrent runs, and give you a priority queue.
- **Call caching** stores completed task outputs in an S3 location you own and reuses them when the engine's hash of the task (extended with S3 ETags and ECR image digests) matches. The service does not expire cache data; you manage it with S3 lifecycle rules. AWS itself warns that non-deterministic tasks make caching unreliable and that its limits need careful review for clinical use.
- **Default quotas** (adjustable): 25 concurrent tasks per run, a maximum run duration of 604,800 seconds (seven days), 12 active GPUs per Region, and 10 concurrent runs with static run storage or 50 with dynamic. A 1,000-sample cohort will queue behind these unless you raise them first. Check the [quota table](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html).

Starting a run from the CLI:

```bash
aws omics start-run \
  --workflow-id 1234567 \
  --workflow-version-name v2-1-0 \
  --role-arn arn:aws:iam::123456789012:role/omics-run-role \
  --name 'wgs-NA12878' \
  --output-uri s3://amzn-s3-demo-bucket/runs/ \
  --storage-type DYNAMIC \
  --run-group-id 7654321 \
  --cache-id 2468024 --cache-behavior CACHE_ON_FAILURE \
  --parameters file://inputs.json
```

The run record keeps the workflow ID and version name, the parameters, the role, the output location and the task list, and logs go to CloudWatch. `inputs.json` may reference read sets and references by `omics://` URI or by S3 URI. Note `--retention-mode`: the default `RETAIN` stops new runs once the account reaches the maximum number of stored runs (100,000 by default) until you delete old ones.

## Worked example: per-sample cost

Use AWS's own published examples as inputs (prices from the [pricing page](https://aws.amazon.com/healthomics/pricing/), December 2026; re-check before quoting them to a customer).

| Item | Published figure | Source example |
| --- | --- | --- |
| Ready2Run "GATK-BP Germline fq2vcf for 30x genome" | $10.00 per successful run, flat | US East (N. Virginia) |
| Private workflow, three tasks (3 h on `omics.c.4xlarge`, 2 h on `omics.r.8xlarge`, 10 min on `omics.m.xlarge`) plus 1,200 GB static run storage | $9.43 per run | US East (N. Virginia) |
| Sequence store, one 30x genome (130 gigabases, about 50 GB), five years, mostly archived, activated twice | $10.78 total, about $2.15 a year | Europe (Ireland) |

For a 10,000-genome programme this gives about $100,000 for secondary analysis with the Ready2Run pipeline and about $107,800 for five years of raw-data storage. Three things move the answer:

1. **Access pattern.** In the Ireland example the active class costs $0.005769 per gigabase-month and the archive class $0.001154, a factor of five. A design that touches every read set monthly (for example a nightly integrity scan) keeps everything active: 130 gigabases × $0.005769 is about $0.75 per genome per month instead of $0.15.
2. **Flat price versus metered.** Ready2Run charges the full price for any run longer than one hour, including one that fails later. A private workflow is billed per second of each task plus run storage, so a tuned pipeline can undercut the flat price and an untuned one can exceed it.
3. **What is not in the table.** Variant storage and query cost, tertiary analysis, egress and people. Sizing the variant layer is in [Variant store on AWS](./03-variant-store-aws.md).

## What it gives you over Batch, and what it does not

You can build the same pipeline from S3, AWS Batch and your own Nextflow or Cromwell (see [Sequencing pipelines](./00-sequencing-pipelines.md) and [Workflow orchestration](./05-workflow-orchestration.md)). HealthOmics earns its place with:

- **Run provenance without building it.** Immutable workflow versions, recorded parameters and stable content ETags give you the raw material for the evidence a regulated laboratory needs (see [GxP & 21 CFR Part 11](../03-compliance/02-gxp-part11.md) and [Data lineage & provenance](../05-data-platforms/07-data-lineage-provenance.md)).
- **No scheduler to operate.** No compute environments, queues, AMIs or engine upgrades.
- **Storage priced for sequence data.** Per-gigabase pricing with automatic archive.

What it does not give you:

- **Validation.** Provenance records what ran; it does not show the pipeline is analytically correct. A clinical laboratory still validates the pipeline against reference samples, and AWS's own notice says the service is infrastructure, not a diagnostic, and that you are responsible for human review.
- **A variant store** (for new customers).
- **Full control.** Compute comes from the service's own `omics.*` instance families, runs are bounded by the run-duration quota, and the engine versions are the ones the service supports.
- **Every Region.** Workflows run in ten commercial Regions; storage endpoints exist in seven of them (not in Ohio, Tokyo or Seoul), and there is no Canadian Region in the list. Check residency requirements against the [endpoint table](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html) before proposing it (see [GDPR & data residency](../03-compliance/03-gdpr-residency.md)).

## HIPAA and governance

HealthOmics is HIPAA-eligible and uses the controls you design elsewhere on AWS (see [AWS for HLS](../04-cloud-platforms/01-aws.md) and [HIPAA](../03-compliance/00-hipaa.md)): KMS keys on sequence stores, IAM least privilege (including tag-based conditions on read sets), a narrowly scoped run role, and CloudTrail. Genomic data identifies a person and their relatives and cannot be made anonymous by removing fields (see [De-identification & consent](../03-compliance/04-deidentification-consent.md)), so treat read sets, run outputs, the run cache and variant tables as high-sensitivity PHI. The run cache and output buckets are ordinary S3 buckets in your account: they need the same encryption, access policy and retention rules as the sequence store, and they are easy to forget.

## When to choose it

| Choose HealthOmics when | Choose Batch, a cluster or on-premises HPC when |
| --- | --- |
| You want managed runs and storage with recorded provenance and a small platform team | You need full control of instances, Spot strategy, file systems or engine versions |
| A clinical or regulated workload needs immutable workflow versions and audit trails | A validated on-premises HPC investment already exists |
| Load is bursty and you do not want an idle cluster | Very high steady volume makes self-managed Spot fleets cheaper |
| A Ready2Run pipeline matches your assay and a fixed price per sample is valuable | Data must stay in a Region or facility the service does not cover |

## Lab

There is no bootcamp repository for this chapter; use this self-contained exercise. Steps 1 and 2 need no AWS account.

1. **Run a pipeline locally.** Install Nextflow and Docker, then run the public upstream [`nf-core/rnaseq`](https://github.com/nf-core/rnaseq) with its bundled test data: `nextflow run nf-core/rnaseq -r 3.28.0 -profile test,docker --outdir results`. Keep the execution report.
2. **Write the port plan.** List what must change to run it as a HealthOmics private workflow: where each container image will be pulled from, which inputs the test profile downloads at run time (they must be staged in S3 because networking is restricted by default), what goes into the parameter template, and which run group limits you would set.
3. **Cost it.** Using the table above, estimate five-year cost for 2,000 genomes if 10% of read sets are reactivated once a year, and say which input you are least sure of.
4. **Optional, with an AWS account.** Create a sequence store, import one small public FASTQ pair, read it back through its S3 URI with samtools, and compare the HealthOmics ETag before and after an export.

## Design guidance

- Draw the variant layer as Iceberg tables you own, never as a HealthOmics variant store, unless the customer already has one. For an existing store, plan the migration: AWS will copy the data to a table bucket on a support request.
- Decide the integrity check early. If downstream systems compare file checksums, either keep raw files in S3 or switch the check to the HealthOmics ETag.
- Request quota increases (concurrent tasks, GPUs, concurrent runs) before the first production batch, and use run groups to protect clinical runs from research backfills.
- Treat call caching as a development and recovery tool. For clinical runs, either disable it or validate that cached and uncached runs give identical results.
- Stage references and annotation databases inside the account and assume no internet in the default networking mode. Where a licence check forces `VPC` mode, as with DRAGEN, limit outbound traffic to the licence endpoints.
- Put lifecycle rules on run-output and run-cache buckets on day one.

## Check yourself

1. Which four store types does HealthOmics have, and which two can a new customer not create?
2. What happens to a read set that has not been accessed for 30 days, and what must happen before a tool can read it again?
3. Why can an MD5 comparison between an imported and an exported file fail even though no data was lost, and what should you compare instead?
4. A task downloads a reference genome from a public URL and fails on HealthOmics. Why, and what is the fix?
5. Using the published example prices, what is the approximate monthly sequence-store cost of one 130-gigabase genome in the active class and in the archive class?
6. What does HealthOmics run provenance prove, and what does it not prove, for a clinical laboratory?

## Further reading

- [What is AWS HealthOmics?](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html)
- [HealthOmics variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)
- [HealthOmics storage](https://docs.aws.amazon.com/omics/latest/dev/sequence-stores.html) and [accessing read sets with Amazon S3 URIs](https://docs.aws.amazon.com/omics/latest/dev/s3-access.html)
- [Illumina DRAGEN on HealthOmics private workflows](https://docs.aws.amazon.com/omics/latest/dev/workflows-illumina-dragen.html)
- [Private workflows in HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/private-workflows.html) and [how call caching works](https://docs.aws.amazon.com/omics/latest/dev/how-run-cache.html)
- [`aws omics start-run` CLI reference](https://docs.aws.amazon.com/cli/latest/reference/omics/start-run.html)
- [HealthOmics endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html)
- [AWS HealthOmics pricing](https://aws.amazon.com/healthomics/pricing/)
