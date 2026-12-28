# Genomics pipeline

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Lay out the path from sequencer to queryable variants, with its quality gates and control points.
- Make run submission safe to retry and check capacity against service quotas before go-live.
- Separate what must be kept from what can be regenerated, and plan recovery around it.
- Estimate annual compute and storage cost and find the line that grows.

## Context and requirements

A diagnostics laboratory sequences whole genomes and must report on individual patients; its research group also wants to query variants across the cohort. Formats and tools are covered in [sequencing pipelines](../07-genomics/00-sequencing-pipelines.md), engines in [workflow orchestration](../07-genomics/05-workflow-orchestration.md) and cohort modelling in [variant stores](../07-genomics/02-variant-stores.md).

| ID | Requirement | Starting target (adjust with the customer) |
| --- | --- | --- |
| NFR-1 | Volume | 10,000 genomes a year, about 40 per working day |
| NFR-2 | Turnaround, data arrival to QC-passed calls | p90 within 24 hours |
| NFR-3 | Reproducibility | Pinned workflow, containers and references; a result can be traced to all three |
| NFR-4 | Safety gates | Sample identity and coverage checks block release |
| NFR-5 | Cohort query | Variants queryable across samples; research sees named freezes |
| NFR-6 | Privacy | Genomic data handled as identifiable PHI in every store |
| NFR-7 | Recovery | No loss of primary sequence data; analysis restarts within 48 hours |

## Architecture

```mermaid
flowchart TB
  Seq["Sequencer and LIMS"] -->|"files + checksums + manifest"| Land["Landing bucket"]
  Land --> Orch["Orchestrator<br/>[intake checks, run records]"]
  Orch --> Store["Sequence store<br/>[FASTQ or CRAM]"]
  Orch --> Run["Workflow runs<br/>[pinned version]"]
  Ref["Reference and annotation<br/>[versioned]"] --> Run
  Run --> QC["QC gate<br/>[identity, coverage]"]
  QC -->|"pass"| Out["Results<br/>[CRAM, gVCF, VCF]"]
  QC -->|"fail"| Hold["Hold and review"]
  Out --> Clin["Interpretation and report<br/>[clinical path]"]
  Out --> Var["Variant tables<br/>[Iceberg]"]
  Var --> OMOP["Join to OMOP<br/>[restricted key map]"]
```

The clinical path reads one patient's files. It does not depend on the research tables, so a variant-store outage or reload cannot delay a report.

### Critical path

```mermaid
sequenceDiagram
  participant L as LIMS
  participant O as Orchestrator
  participant W as Workflow service
  participant Q as QC gate
  participant R as Results
  L->>O: Manifest for sample with checksums
  O->>O: Verify files and consent status
  O->>W: Start run with idempotency token
  W-->>O: Run status events
  O->>Q: Metrics and fingerprint
  alt pass
    Q->>R: Publish results and provenance
    R-->>L: Ready for interpretation
  else fail
    Q-->>L: Hold with reason
  end
```

### Component choices

| Role | AWS | Also possible |
| --- | --- | --- |
| Workflow execution | [HealthOmics](../07-genomics/01-healthomics.md) | AWS Batch, Google Cloud Batch, Azure Batch or Slurm running Nextflow or WDL |
| Acceleration | Parabricks on GPU, DRAGEN | Either, on-premises; see [workflow orchestration](../07-genomics/05-workflow-orchestration.md) |
| Variant tables | S3 Tables with Athena or EMR | Delta or Iceberg on Databricks; see [variant stores](../07-genomics/02-variant-stores.md) |

HealthOmics variant and annotation stores are closed to new customers, so the variant tables are yours to build ([build on AWS](../07-genomics/03-variant-store-aws.md)). HealthOmics does not run everywhere (no Canadian Region, for example), so check residency first.

## Worked example: submission and capacity

Events get redelivered. The `requestId` of [`StartRun`](https://docs.aws.amazon.com/omics/latest/api/API_StartRun.html) is an idempotency token, so derive it from what defines the run:

```python
import hashlib, json

def request_id(sample_id: str, input_sha256s: list[str], reference_sha256s: dict[str, str],
               workflow_version: str, container_digests: dict[str, str],
               parameters: dict, attempt: int = 1) -> str:
    """Everything that can change the result goes into the key."""
    key = json.dumps([sample_id, sorted(input_sha256s), reference_sha256s, workflow_version,
                      container_digests, parameters, attempt], sort_keys=True)
    return hashlib.sha256(key.encode()).hexdigest()  # 64 characters; the limit is 128
```

```bash
aws omics start-run \
  --workflow-id 1234567 --workflow-version-name v3.2.0 \
  --role-arn arn:aws:iam::111122223333:role/genomics-run \
  --parameters file://params.json \
  --output-uri s3://lab-results/S-000123/ \
  --storage-type DYNAMIC \
  --request-id "$REQUEST_ID"
```

Include the reference and annotation checksums and the fully resolved parameters: otherwise a new reference under the same workflow version looks like a retry, no run starts and NFR-3 is broken. A deliberate re-run (after a failure you fixed) needs a new token, so raise `attempt`. Keep your own run table as the record.

**Capacity check.** Assume 8 hours per genome. The [default quota](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html) is 10 concurrent runs with static run storage, which gives 10 × 24 ÷ 8 = 30 genomes a day: below NFR-1. With dynamic run storage the default is 50, or 150 a day. Also check 25 concurrent tasks per run and, for GPU pipelines, 12 active GPUs per Region. Request increases before launch and measure your real run time.

## Decision records

**ADR-1: managed workflow service.**
*Context:* small platform team, run records required. *Decision:* HealthOmics private workflows. *Alternatives:* Batch with self-run Nextflow; an existing validated Slurm cluster. *Consequences:* less to operate; you accept its quotas, instance families and Regions.

**ADR-2: clinical and research paths split at QC.**
*Context:* reports are per patient and time-bound. *Decision:* reports read files; research reads tables. *Alternatives:* report from the variant store. *Consequences:* two consumers of the same results; the store can change without re-validating the report path.

**ADR-3: append per sample, publish periodic freezes.**
*Context:* appending does not re-genotype the cohort. *Decision:* keep gVCF, append calls, joint-genotype at defined freezes. *Alternatives:* joint calling on every arrival; VCFs only. *Consequences:* stable citable cohorts; frequencies lag until the next freeze.

**ADR-4: keep primary data, regenerate the rest.**
*Context:* storage grows every year. *Decision:* retain CRAM plus its exact reference, gVCF, manifests and reports; expire work files; archive or drop FASTQ under a written policy. *Alternatives:* keep everything. *Consequences:* lower cost; recovery of dropped files means reprocessing, and laboratory retention rules limit what may be dropped.

## Security and compliance

| Concern | Control | Reference |
| --- | --- | --- |
| HIPAA | KMS keys, least-privilege run roles, audit; includes run cache and output buckets | [HIPAA](../03-compliance/00-hipaa.md) |
| Re-identification | No "de-identified" assumption; controlled access and data use terms | [De-identification and consent](../03-compliance/04-deidentification-consent.md) |
| Clinical validation | Re-validate on any change to workflow, tool or reference | [Sequencing pipelines](../07-genomics/00-sequencing-pipelines.md) |
| Electronic records | Signed reports and run records under Part 11 where it applies | [GxP and Part 11](../03-compliance/02-gxp-part11.md) |
| Residency and EU research | Region pinning; lawful basis for genetic data | [GDPR](../03-compliance/03-gdpr-residency.md) |
| Sharing | GA4GH standards for identifiers, access and federated analysis | [Genomics data standards](../07-genomics/04-genomics-data-standards.md) |

## Failure modes, recovery and operations

| Failure | Detection | Response |
| --- | --- | --- |
| Sample swap | Fingerprint or sex-check mismatch | Block release, open an incident |
| Truncated upload | Checksum or read count | Reject at intake |
| Quota or capacity exhausted | Age of oldest pending sample | Separate clinical and research run groups; request increases |
| Reference mismatch | CRAM will not decode; odd coordinates | Record reference checksums per run |
| Partial variant load | Row and sample counts against the run table | Idempotent load keyed on sample and run; never hand-edit |
| Table history expired | A freeze cannot be read | Export freezes; S3 Tables expires old snapshots by default |

**Recovery.** Replicate primary data, manifests, reference files, container images and the subject key map to a second Region or account. Variant tables and annotations can be rebuilt; time how long that takes. A second Region must be on the service's Region list, and switching may change instance availability, so rehearse with a real sample.

**Operate** on turnaround percentiles, queue age, QC failure rate by instrument, cost per genome and control-sample concordance over time.

## Cost model

Published example prices as of December 2026 ([HealthOmics](https://aws.amazon.com/healthomics/pricing/), [S3](https://aws.amazon.com/s3/pricing/)); see the [per-sample worked example](../07-genomics/01-healthomics.md). The output size of 25 GB per genome is an **assumption**. One year's cohort of 10,000 genomes:

| Line | Calculation | USD |
| --- | --- | --- |
| Secondary analysis (proxy: Ready2Run germline, US East) | 10,000 × $10.00 | 100,000 once |
| Raw reads in the sequence store (AWS Ireland example) | 10,000 × about $2.15 | about 21,500 a year |
| Outputs left in S3 Standard | 10,000 × 25 GB × $0.023 × 12 | 69,000 a year |
| Outputs in Glacier Instant Retrieval | 10,000 × 25 GB × $0.004 × 12 (plus retrieval) | 12,000 a year |
| Variant table | 4,800 GB × $0.0265 × 12 | about 1,500 a year |
| Second-Region copy for recovery: reads, plus outputs in Glacier Instant Retrieval | about 21,500 + 12,000 | about 33,500 a year |

The compute line is not the design in ADR-1. [Private workflows bill](https://aws.amazon.com/healthomics/pricing/) each task's instance time plus run storage, so run one genome, add up those charges and replace the proxy. Use a Ready2Run workflow itself only if it meets your validation needs. The replica line assumes the second Region charges the same rates and excludes inter-Region transfer.

Storage accumulates: by year five the yearly storage lines are about five times the figures above, while compute stays flat. Lifecycle rules on outputs matter more than tuning the variant table. Query cost depends on layout, and one full scan of a large cohort is billed by the terabyte; see [variant store on AWS](../07-genomics/03-variant-store-aws.md). Interpretation staff time, software licences and validation effort are not included.

## Lab

Two exercises, synthetic or public test data only.

1. Run the public [`nf-core/rnaseq`](https://github.com/nf-core/rnaseq) test profile (the steps are in [sequencing pipelines](../07-genomics/00-sequencing-pipelines.md)). It is RNA rather than germline DNA, but the run records are the same idea. Compute a `request_id` for your run and change one input to see it change.
2. Use [`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws), a starter lab with a synthetic-data generator: load samples, add one more, and compare allele frequencies before and after. Its cloud steps create billable AWS resources.

## Design guidance

- **Do the capacity arithmetic with quotas first**; it is cheaper than discovering them in production.
- **Make identity and coverage gates hard failures.**
- **Version the reference like code.**
- **Trade-off:** GPU or FPGA acceleration buys turnaround, adds a second toolchain and requires re-validation. Adopt it when NFR-2 demands it.
- **Decide retention per artifact class**, with the laboratory director and counsel, before the first batch.

## Check yourself

1. Why does the clinical report path not read from the variant store?
2. What goes into the idempotency token, and why must a deliberate re-run change it?
3. Under the stated assumption, why does the default static-storage quota fail the volume requirement?
4. Which data must be replicated, and which can be rebuilt?
5. Which storage line is largest in the cost model, and what changes it?
6. Why does appending a sample not give an up-to-date joint callset?

## Further reading

- [HealthOmics `StartRun` API](https://docs.aws.amazon.com/omics/latest/api/API_StartRun.html) and [quotas](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html)
- [HealthOmics variant store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html)
- [nf-core pipelines](https://nf-co.re/)
- [GA4GH standards](https://www.ga4gh.org/our-products/)
- [NIST Genome in a Bottle](https://www.nist.gov/programs-projects/genome-bottle)
