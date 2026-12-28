# Genomics workflow orchestration: engines, execution & acceleration

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Compare CWL, WDL and Nextflow and choose one for a given team and portability need.
- Map a workflow onto Slurm, cloud batch services, managed platforms and containers, and write the configuration that switches between them.
- Compare Illumina DRAGEN and NVIDIA Parabricks for accelerated secondary analysis, using sourced figures, and say what each choice costs.
- Name the operational failures of genomics pipelines and the controls for each.

## From "which store" to "how does the pipeline actually run"

[Sequencing pipelines](./00-sequencing-pipelines.md) introduced the flow from FASTQ to BAM to VCF. This chapter is the layer underneath: which **workflow language**, on which **execution substrate**, on which **cloud or platform**, with how much **acceleration**. Those four choices decide whether a genomics platform is portable, fast and affordable, and you rarely get all three.

A note on an overloaded abbreviation: in genomics "WES" usually means whole-exome sequencing, and in GA4GH it means the Workflow Execution Service. This chapter spells out both.

## The three workflow languages

```mermaid
flowchart TB
  Choice{"Workflow language"} --> NF["Nextflow<br/>language and engine in one"]
  Choice --> WDL["WDL<br/>language only, needs an engine"]
  Choice --> CWL["CWL<br/>vendor-neutral standard"]
  NF --> NFnote["Largest curated pipeline<br/>library: nf-core"]
  WDL --> WDLnote["Engines: Cromwell, miniwdl,<br/>platform compilers"]
  CWL --> CWLnote["Engines: cwltool, Toil,<br/>Arvados, commercial platforms"]
```

| Language | Nature | Strength | Where it dominates |
| --- | --- | --- | --- |
| **Nextflow** (with nf-core) | A language and its execution engine together | One definition runs on a laptop, an HPC scheduler or a cloud batch service by changing configuration; nf-core listed 168 curated pipelines in December 2026 | Production research pipelines, increasingly clinical ones |
| **WDL** | A language specification (maintained by OpenWDL) that needs a separate engine | Readable, versioned specification; the GATK workflows are published in it | Groups built around the Broad Institute's tooling and Terra |
| **CWL** | A vendor-neutral standard with several independent implementations | The same document runs on engines from different suppliers | Multi-institution or regulated settings where no single vendor may own the pipeline definition |

On DNAnexus, WDL and CWL are compiled to native workflows with **dxCompiler**, which replaced the older dxWDL (now archived).

**Rule of thumb:** default to Nextflow for delivery speed, use WDL if you live in the GATK and Terra ecosystem, and choose CWL when multi-vendor portability outranks convenience.

## Execution substrates

The same workflow definition can run on very different compute:

- **Slurm or another on-premises scheduler.** Predictable cost once built, but capacity-bound: a burst means a queue. See [on-premises & hybrid](../04-cloud-platforms/06-on-prem-hybrid.md).
- **Cloud batch services.** Elastic compute scheduled by AWS Batch, Google Cloud Batch or Azure Batch. The work directory moves from a shared file system to object storage.
- **Managed workflow services and platforms.** [AWS HealthOmics](./01-healthomics.md) runs the engine for you; DNAnexus and similar platforms add data management and collaboration.
- **Containers** (Docker, Singularity or Apptainer on HPC). Each step ships with its tools. Containers, more than the language, are what make "runs anywhere" true.

### Worked example: one pipeline, two substrates

A Nextflow configuration with two profiles. The pipeline code does not change; `-profile` selects where it runs.

```groovy
// nextflow.config
process {
    errorStrategy = { task.exitStatus in 137..140 ? 'retry' : 'terminate' }
    maxRetries    = 3
    memory        = { 8.GB * task.attempt }
}

profiles {
    slurm {
        process.executor    = 'slurm'
        process.queue       = 'genomics'
        singularity.enabled = true
        workDir             = '/scratch/nf-work'
    }
    awsbatch {
        process.executor          = 'awsbatch'
        process.queue             = 'genomics-spot'
        aws.region                = 'us-east-1'
        aws.batch.maxSpotAttempts = 3
        aws.batch.cliPath         = '/home/ec2-user/miniconda/bin/aws'   // AWS CLI in a custom AMI
        workDir                   = 's3://amzn-s3-demo-bucket/nf-work'
    }
}
```

```bash
nextflow run main.nf -profile slurm
nextflow run main.nf -profile awsbatch -resume
```

What each line is doing for you:

- **`errorStrategy` and `maxRetries`.** Exit statuses 137 to 140 usually mean the task was killed for memory or time. The task is retried, and `memory` grows with `task.attempt`. Any other failure stops the run instead of burning compute on a real bug.
- **`aws.batch.maxSpotAttempts`.** Lets AWS Batch retry a task whose Spot instance was reclaimed. Its default is 0, so without this line a Spot reclaim is a task failure.
- **`aws.batch.cliPath`.** Tasks move inputs and outputs to and from S3 with the AWS CLI, which the default AMI and most tool images do not provide. Install it in a custom AMI and point to it here, or put it in every container image. The [alternative](https://docs.seqera.io/nextflow/reference/executor/aws-batch) is Wave with the Fusion file system, which needs neither.
- **`workDir`.** A shared file system on Slurm, an S3 prefix on AWS Batch. The AWS Batch executor requires every process to declare a container image.
- **`-resume`.** Reuses cached task results from the work directory, so a failure at hour nine does not repeat hours one to eight.

The other cloud executors are named `google-batch` and `azurebatch`.

## Cloud and platform mapping

```mermaid
flowchart TB
  Engines["Nextflow, WDL or CWL<br/>(containerised steps)"] --> AWS_["AWS: Batch or<br/>HealthOmics workflows"]
  Engines --> GCP_["Google Cloud: Batch"]
  Engines --> Azure_["Azure: Batch<br/>or CycleCloud"]
  Engines --> DNAnexus_["DNAnexus<br/>(on AWS, Azure and OCI)"]
  Engines --> HPC["On-premises Slurm"]
```

| Cloud or platform | Execution service | Notes (December 2026) |
| --- | --- | --- |
| **AWS** | **AWS Batch**, or **[HealthOmics](./01-healthomics.md)** workflows (managed WDL, Nextflow and CWL runs) | The only hyperscaler with a managed genomics workflow service. HealthOmics can also run Illumina DRAGEN in software mode as a task: you bring the Illumina licence, and because each task [validates it over the internet](https://docs.aws.amazon.com/omics/latest/dev/workflows-illumina-dragen.html), the run needs VPC networking with a NAT gateway instead of the default restricted mode. It sells prebuilt pipelines from NVIDIA, Sentieon and others as fixed-price Ready2Run workflows |
| **Google Cloud** | **Batch** | Cloud Life Sciences was shut down in July 2025; pipelines or tutorials that call it must move to Batch. See [Google Cloud for HLS](../04-cloud-platforms/02-gcp.md) |
| **Azure** | **Azure Batch**, or **Azure CycleCloud** for Slurm-style clusters | Microsoft Genomics was retired in January 2025 and the Cromwell on Azure project is archived, so there is no managed genomics service. See [Azure for HLS](../04-cloud-platforms/03-azure.md) |
| **DNAnexus** | A managed genomics platform with its own workflow runtime; WDL and CWL through dxCompiler, plus Nextflow pipelines | Its regions run on **AWS, Azure and Oracle Cloud Infrastructure**; Google Cloud is not among them. It hosts the UK Biobank Research Analysis Platform in a dedicated AWS London region. Check DNAnexus's own documentation for current compliance attestations |

**Design implication.** If portability matters more than one vendor's convenience, standardise on containerised workflows and treat these services as interchangeable back ends: push the vendor-specific part to the edge and keep the workflow definition portable (see [Portability & lock-in](../04-cloud-platforms/08-portability-lock-in.md)). When you must submit work to infrastructure you do not own, the GA4GH Workflow Execution Service, Task Execution Service and Tool Registry Service add a common API layer above the engines (see [Genomics data standards](./04-genomics-data-standards.md)).

## Acceleration: DRAGEN and Parabricks

Both cut secondary-analysis time from many hours to minutes. All figures below are vendor figures for the stated configuration, read in December 2026; measure on your own data before promising a turnaround time.

| | Illumina DRAGEN | NVIDIA Parabricks (4.8) |
| --- | --- | --- |
| **Hardware** | FPGA, or software mode on standard CPUs; on the sequencing instrument or in the cloud, among other deployment models | NVIDIA GPUs, on-premises or cloud |
| **Published speed** | 34 minutes from FASTQ to VCF for a 35× whole genome (Illumina product page; hardware not stated there) | Germline analysis reduced from about 16 hours on CPU to under 10 minutes on four RTX PRO 6000 Server Edition GPUs; NVIDIA summarises this as over 100× faster than CPU-only |
| **Licensing** | Commercial licence: pay-as-you-go or 1-, 3- or 5-year plans. The software fee is separate from compute | Freely available public container on NGC; paid enterprise support through NVIDIA AI Enterprise |
| **Breadth** | Germline, somatic, RNA, methylation, single-cell and spatial pipelines; star-allele typing for 21 Tier-1 CPIC pharmacogenes; pangenome-anchored alignment; population genotyping | GPU versions of open-source tools: BWA-MEM, Giraffe (pangenome mapping), DeepVariant and DeepSomatic, minimap2 for long reads, STAR for RNA |
| **Model** | A proprietary pipeline with its own algorithms | Reimplementations intended to reproduce the results of the open-source tools |

How to choose:

- **Choose DRAGEN** when you need functions only it provides (for example the pharmacogenomic star-allele caller) or the laboratory is already validated on it, and budget the licence as its own line. Do not assume a ratio between licence and compute; get a quote for your volume.
- **Choose Parabricks** when standard germline or somatic calling at low software cost matters most and you can obtain GPU capacity. The cost question shifts from licence to GPU availability and utilisation (see [NVIDIA for HLS](../04-cloud-platforms/07-nvidia.md)).
- **Either way, a clinical laboratory re-validates** when it changes the secondary-analysis software or its version; vendor equivalence statements are evidence for that validation, not a replacement (see [Sequencing pipelines](./00-sequencing-pipelines.md)).

## Failure modes and operations

- **Floating container tags.** `latest` changes under you. Pin images by digest and record the digest with each result.
- **Spot reclaims without retries.** Long alignment tasks are the most exposed. Set retries, checkpoint where the tool allows, or keep the longest step on on-demand capacity.
- **Reference data fetched at run time.** A public bucket that changes or disappears breaks reproducibility, and some managed services block internet access by default. Stage references in your own storage and version them.
- **Work-directory growth.** Intermediate BAM files are larger than the inputs. Put a lifecycle rule on the work bucket or scratch area.
- **Quota and capacity.** GPU quota, FPGA instance availability and batch-service vCPU limits decide the real turnaround time more often than the benchmark does.
- **Resume as a hidden dependency.** Cached results from an older container can be silently reused. For clinical runs, define when caching is allowed.
- **One engine version across sites.** A consortium pipeline that passes at one site and fails at another usually differs in engine or container runtime version, not in the workflow.

## Lab

There is no bootcamp repository for this chapter; this exercise uses public upstream material.

1. **Run on the local substrate.** `nextflow run nf-core/rnaseq -r 3.28.0 -profile test,docker --outdir results` runs the public [`nf-core/rnaseq`](https://github.com/nf-core/rnaseq) pipeline on its bundled test data. Open the execution report and find the three most expensive tasks.
2. **Break it and resume.** Interrupt the run halfway, start it again with `-resume`, and count how many tasks were served from cache.
3. **Write a second profile.** Add a `slurm` or `awsbatch` profile following the worked example. List what changes besides the executor: container runtime, work directory, where reference data lives, credentials.
4. **Acceleration decision.** For a laboratory running 5,000 whole genomes a year that needs pharmacogenomic star alleles, write a half-page recommendation between DRAGEN and Parabricks, naming the two numbers you would need from each vendor before deciding.

## Design guidance

1. **Containerise every step and pin by digest.** This delivers portability; the language choice alone does not.
2. **Decide the portability requirement before the engine.** Multi-vendor consortium work pulls toward CWL, GATK and Terra work toward WDL, general delivery speed toward Nextflow.
3. **Keep environment differences in configuration profiles,** not in the pipeline code.
4. **Design for failure:** retries only for resource-type failures, resumable runs, and a lifecycle rule on intermediates.
5. **Model licence and compute as separate lines** in a TCO comparison (see [Trade-offs, TCO & cost](../01-foundations/03-tradeoffs-tco.md)), with a vendor quote for the licence.
6. **Check retirement notices before you draw a managed service.** Cloud Life Sciences, Microsoft Genomics and the HealthOmics variant store all left the menu between 2025 and 2026.

## Check yourself

1. You need the same pipeline to run unmodified on three independent institutions' infrastructure. Which workflow language fits best, and why?
2. Why does containerising steps matter more for portability than the choice of workflow language?
3. In the worked configuration, what happens to a task that exits with status 137, and what happens to one that exits with status 1?
4. What is the default value of `aws.batch.maxSpotAttempts`, and what does that mean for a pipeline on Spot capacity?
5. On which cloud providers do DNAnexus regions run, and which hyperscaler is absent?
6. A clinical laboratory licensed for DRAGEN needs pharmacogenomic star-allele calls. Why is Parabricks not a drop-in replacement even if it is cheaper?
7. Which three managed services named in this chapter were retired or closed in 2025 and 2026?

## Further reading

- [Nextflow executors](https://docs.seqera.io/nextflow/executor), [AWS Batch executor](https://docs.seqera.io/nextflow/reference/executor/aws-batch) and [caching and resuming](https://docs.seqera.io/nextflow/cache-and-resume); [nf-core pipelines](https://nf-co.re/pipelines)
- [OpenWDL specification](https://github.com/openwdl/wdl), [Cromwell](https://cromwell.readthedocs.io/), [miniwdl](https://github.com/chanzuckerberg/miniwdl); [Common Workflow Language](https://www.commonwl.org/)
- [DNAnexus regions](https://documentation.dnanexus.com/developer/api/regions), [dxCompiler](https://github.com/dnanexus/dxCompiler) and [Nextflow on DNAnexus](https://documentation.dnanexus.com/user/running-apps-and-workflows/running-nextflow-pipelines)
- [AWS HealthOmics](https://aws.amazon.com/healthomics/) and [DRAGEN on HealthOmics private workflows](https://docs.aws.amazon.com/omics/latest/dev/workflows-illumina-dragen.html); [Google Cloud Batch](https://cloud.google.com/batch); [Microsoft Genomics lifecycle page](https://learn.microsoft.com/en-us/lifecycle/products/microsoft-genomics)
- [NVIDIA Parabricks documentation](https://docs.nvidia.com/clara/parabricks/about-parabricks)
- [Illumina DRAGEN secondary analysis](https://www.illumina.com/products/by-type/informatics-products/dragen-secondary-analysis.html)
