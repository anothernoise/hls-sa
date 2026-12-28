# Sequencing pipelines

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Trace the genomics data flow from raw reads to variant calls and name the file formats at each stage.
- Explain primary, secondary, and tertiary analysis and where the SA's architecture work concentrates.
- Say what changes when the instrument produces long reads instead of short reads.
- Choose an execution model (on-prem HPC, cloud batch, managed) and a workflow engine for a sequencing workload.
- Describe what "validating a clinical pipeline" requires and which parts of that are architecture.

## Why genomics is an architectural category of its own

Genomics is the most **data-intensive** and **compute-intensive** workload in HLS. At 30× coverage every position of a roughly three-billion-base genome is read about thirty times, so a single whole-genome sequence (WGS) is on the order of a hundred gigabases of raw sequence. AWS's own storage pricing example budgets 130 gigabases and 50 GB of files per individual ([HealthOmics pricing](https://aws.amazon.com/healthomics/pricing/)); a population study multiplies that by tens or hundreds of thousands. The work is embarrassingly parallel batch computing, not request/response, so the architecture looks more like HPC and data engineering than like a clinical app. This is the pharma/diagnostics side of the [HLS map](../00-orientation/01-hls-industry-map.md), where the dominant questions are *throughput, cost, and reproducibility*, and (in clinical diagnostics) **validated, GxP-grade provenance** (see [GxP & 21 CFR Part 11](../03-compliance/02-gxp-part11.md)).

## The data flow: FASTQ → BAM → VCF

Genomics analysis is conventionally split into three phases:

```mermaid
flowchart LR
  subgraph Primary["Primary analysis (on the sequencer)"]
    Signal["Raw signal"] --> FASTQ["FASTQ<br/>(raw reads + quality)"]
  end
  subgraph Secondary["Secondary analysis (the pipeline)"]
    FASTQ --> Align["Align to reference"] --> BAM["BAM/CRAM<br/>(aligned reads)"]
    BAM --> Call["Variant calling"] --> VCF["VCF<br/>(variant calls)"]
  end
  subgraph Tertiary["Tertiary analysis (interpretation)"]
    VCF --> Annotate["Annotate + filter"] --> Report["Clinical/research report"]
  end
```

- **Primary** — the sequencer converts raw signal to **FASTQ** (base calls + quality scores). On short-read instruments this is handled by the vendor's software; on nanopore instruments basecalling is a GPU workload you may have to run and version yourself (see [long reads](#long-read-sequencing) below).
- **Secondary** — align reads to a reference genome (producing **BAM**, or its compressed form **CRAM**), then call variants (producing **VCF**). This is the compute-heavy core and where most architecture work lands.
- **Tertiary** — annotate variants (functional consequence, population frequency, clinical significance), filter, and interpret into a report. This is data-engineering and knowledge-base work more than raw compute: the annotation sources (Ensembl VEP, ClinVar, gnomAD) are versioned datasets that must be pinned and refreshed deliberately. See the annotation section of [Variant stores & scale](./02-variant-stores.md).

### The file formats in depth

| Format | Stage | What it is | Architectural note |
| --- | --- | --- | --- |
| **FASTQ** | Primary out | Text (usually gzip-compressed) reads: identifier, base calls, per-base Phred quality | The rawest, largest artifact. Archive after QC rather than keeping it hot |
| **BAM** | Secondary | Binary alignments: reads mapped to reference coordinates, full sequence and quality per record | Indexable by region; the format every tool reads |
| **CRAM** | Secondary | Reference-based compression of the same alignments | GA4GH states CRAM can cut disk space and storage cost by 30 to 50 per cent ([GA4GH CRAM](https://www.ga4gh.org/product/cram/)). Decoding needs the *exact* reference used to encode it — pin and retain that reference with the data |
| **VCF** | Secondary out | Text variant calls: one row per variant site | Per-sample files; the wrong shape for cohort queries (see [Variant stores](./02-variant-stores.md)) |
| **gVCF** | Secondary out | VCF that also records reference-confidence blocks between variant sites | What makes **joint genotyping** across a growing cohort possible without re-calling from reads |

## Secondary analysis: tools and standards

- **GATK Best Practices** (Broad Institute) is the long-standing reference workflow for germline short variants: pre-process FASTQ → analysis-ready BAM → HaplotypeCaller in gVCF mode → joint genotyping → VCF.
- **DeepVariant** (Google) is a deep-learning caller with models for Illumina short reads and for PacBio HiFi and Oxford Nanopore R10.4.1 long reads ([DeepVariant](https://github.com/google/deepvariant)).
- **DRAGEN** (Illumina) and **NVIDIA Parabricks** are accelerated implementations that cut the run from many hours to minutes — see [Genomics workflow orchestration](./05-workflow-orchestration.md) for the comparison.
- **Pangenome-aware analysis** is entering production tools: DeepVariant publishes pangenome-aware case studies, Parabricks includes a GPU version of the Giraffe pangenome mapper, and DRAGEN aligns against a multi-sample pangenome reference. Check which coordinate system a pangenome-aware tool reports in before changing downstream stores.

Which caller you pick matters less to the architecture than the fact that you must be able to **name the exact version that produced a result** and prove it performs as claimed.

### Somatic calling is a different problem

Germline calling looks for variants carried in about half or all of the reads. Oncology pipelines look for **somatic** variants that may appear in only a few per cent of reads, in a sample that mixes tumour and normal cells.

| Task | Typical tools |
| --- | --- |
| Small variants, tumour-normal or tumour-only | GATK Mutect2, Strelka, DeepSomatic |
| Copy-number changes | CNVkit, ASCAT (tumour-normal) |
| Structural variants | Manta |
| Gene fusions from RNA | [`nf-core/rnafusion`](https://nf-co.re/rnafusion) |

`nf-core/sarek` wraps the DNA callers. Design and validation change in three ways:

- **Matched normal or not.** A matched normal lets the caller subtract inherited variants. Tumour-only analysis relies on a panel of normals and population databases, and some germline variants will still be reported as somatic.
- **Limit of detection.** State the lowest variant allele fraction detected reliably, per variant type, at a stated depth and tumour content. That depth is usually far above 30×.
- **Truth data.** A germline benchmark does not validate somatic calling. Use somatic reference material, such as the SEQC2 tumour-normal cell-line pair HCC1395 ([Fang et al., 2021](https://doi.org/10.1038/s41587-021-00993-6)), and follow the AMP/CAP guidance for validating oncology panels ([Jennings et al., 2017](https://doi.org/10.1016/j.jmoldx.2017.01.011)).

## Long-read sequencing

Everything above describes short-read (Illumina-style) sequencing: reads of a few hundred bases, cheap and accurate, but unable to span repeats, large structural variants, or long haplotypes. Two long-read platforms have moved from research into routine use:

| | PacBio HiFi | Oxford Nanopore (ONT) |
| --- | --- | --- |
| **Read type** | Circular-consensus reads up to 25 kb at about 99.9% accuracy, per the vendor ([PacBio HiFi](https://www.pacb.com/technology/hifi-sequencing/)) | Reads from electrical signal as DNA passes a pore; basecalled with ONT's [Dorado](https://github.com/nanoporetech/dorado) |
| **Primary analysis** | On-instrument; the instrument emits unaligned BAM | Basecalling is GPU compute, on-instrument or in your pipeline — a versioned model you must record |
| **Alignment** | `pbmm2` (minimap2 wrapper) | `minimap2` |
| **Small variants** | DeepVariant (HiFi model), [Clair3](https://github.com/HKU-BAL/Clair3) | Clair3, DeepVariant (ONT R10.4.1 model) |
| **Structural variants** | Long-read SV callers such as [Sniffles](https://github.com/fritzsedlazeck/Sniffles) | Same |
| **Extra signal** | 5mC methylation called from native DNA in the same run | Base modifications called by the basecaller |

What changes for the architect:

- **The pipeline is a different pipeline**, not a parameter change. Aligners, callers and QC metrics differ; nf-core ships separate workflows (for example [`nf-core/pacvar`](https://nf-co.re/pacvar) for PacBio).
- **Outputs widen.** Expect phased VCFs, structural-variant VCFs, repeat-expansion calls and methylation tracks per sample, not one small-variant VCF. The downstream [variant store](./02-variant-stores.md) schema must have somewhere to put them.
- **Raw-signal retention is a real decision** for nanopore data. Labs often keep the signal files so data can be re-basecalled as models improve; that is a storage line item and a retention policy, not a default.
- **GPU capacity moves into the pipeline.** Basecalling and deep-learning callers make GPU quota a planning input even without Parabricks.
- **Validation is separate.** A pipeline validated on short reads says nothing about long-read performance; each platform and chemistry is its own validation.

Long reads are also what made the telomere-to-telomere and pangenome references possible — see [Reference genomes](./04-genomics-data-standards.md#reference-genomes-get-this-right-first).

## Workflow engines and reproducibility

Genomics pipelines are multi-step graphs that must be **reproducible**: the same inputs and pipeline version must give the same outputs. Do not hand-roll this. Use a workflow engine: **Nextflow** with the curated **nf-core** pipelines (`nf-core/rnaseq`, `nf-core/sarek` for germline and somatic variant calling, `nf-core/raredisease`), **WDL** or **CWL** with one of their engines, or **Snakemake** in research settings. [Genomics workflow orchestration](./05-workflow-orchestration.md) compares them and maps them onto Slurm, cloud batch services and managed platforms.

## Execution models

```mermaid
flowchart TB
  Choice["Where to run secondary analysis?"] --> OnPrem
  Choice --> Batch
  Choice --> Managed
  OnPrem["On-prem HPC<br/>(Slurm)<br/>sunk cost, data-local, validated"]
  Batch["Cloud batch<br/>(AWS Batch, Google Cloud Batch, Azure Batch)<br/>elastic, pay-per-run"]
  Managed["Managed genomics<br/>(AWS HealthOmics, DNAnexus, Illumina cloud)<br/>provenance built in"]
```

- **On-prem HPC** — Slurm clusters with shared parallel storage. Fits where data is large and local, the cluster is a sunk cost, or a validated environment already exists (see [On-premises & hybrid](../04-cloud-platforms/06-on-prem-hybrid.md)).
- **Cloud batch** — AWS Batch, Google Cloud Batch or Azure Batch with spot or preemptible capacity: thousands of cores for a run, released afterwards. Fits bursty load.
- **Managed genomics** — the provider runs the engine and records each run. [AWS HealthOmics](./01-healthomics.md) is the only such service left among the hyperscalers (Microsoft Genomics and Google Cloud Life Sciences are retired). DNAnexus, which runs on AWS, Azure and Oracle Cloud Infrastructure, and Illumina's cloud platform are the independent and vendor-integrated equivalents.

**Cost levers** (see [Trade-offs, TCO & cost](../01-foundations/03-tradeoffs-tco.md)): spot/preemptible capacity for retry-safe steps; CRAM rather than BAM; archive FASTQ after QC; keep compute and storage in one region so terabyte-scale files never cross an egress boundary.

**Failure modes worth designing for** (infrastructure failures such as Spot reclaims and floating container tags are in [Genomics workflow orchestration](./05-workflow-orchestration.md)):

| Failure | Symptom | Mitigation |
| --- | --- | --- |
| Reference mismatch | CRAM will not decode, or variants land at wrong coordinates | One reference store; record the reference checksum per run ([refget](./04-genomics-data-standards.md)) |
| Sample swap | Correct pipeline, wrong patient | Fingerprint/sex-check QC step; fail the run, don't warn |
| Silent truncation | Small FASTQ passes, coverage is low | Hard QC gates on read count and mean coverage before variant calling |

## Clinical validation of a pipeline

A research pipeline has to be reproducible. A clinical one has to be **validated**: shown, with evidence, to perform to stated specifications before any patient result is reported, and re-shown whenever it changes.

- **The regulatory hook (US).** Under CLIA, a laboratory introducing a test it developed or modified must *establish* performance specifications — accuracy, precision, analytical sensitivity, analytical specificity, reportable range and reference intervals — and document them ([42 CFR 493.1253](https://www.law.cornell.edu/cfr/text/42/493.1253)). FDA's 2024 rule that would have regulated laboratory-developed tests as devices was vacated by a federal court on 31 March 2025, and FDA restored the earlier regulatory text on 19 September 2025 ([FDA](https://www.fda.gov/medical-devices/in-vitro-diagnostics/laboratory-developed-tests)), so as of December 2026 CLIA and accreditation (for example CAP) remain the operative framework for most sequencing LDTs.
- **The professional standard.** The Association for Molecular Pathology and the College of American Pathologists published 17 consensus recommendations for validating clinical NGS bioinformatics pipelines, covering design, development and operation, and the role of a qualified molecular professional ([Roy et al., 2018](https://doi.org/10.1016/j.jmoldx.2017.11.003)).
- **The truth sets.** [Genome in a Bottle](https://www.nist.gov/programs-projects/genome-bottle) (NIST) publishes benchmark calls for seven reference samples: the pilot genome HG001 (NA12878) and two parent–child trios. The v4.2.1 small-variant benchmark covers all seven on GRCh37 and GRCh38; for HG002 it has been superseded by v5.0q, built on the T2T-HG002 assembly and covering structural variants too.
- **The method.** GA4GH's benchmarking best practices define how to match differently-represented variants, which metrics to report, and why to **stratify** by variant type and genome context: SNV concordance between two methods was 99.7% inside high-confidence regions and 76.5% outside ([Krusche et al., 2019](https://doi.org/10.1038/s41587-019-0054-x)). The reference implementation is [hap.py](https://github.com/Illumina/hap.py). A single genome-wide F1 score hides exactly the regions where a clinical test fails.

What that means for the platform — each row is something you build, not something the lab director writes:

| Validation need | Architectural control |
| --- | --- |
| The validated pipeline is the one that runs | Immutable workflow version + container digests; production cannot run an unreleased version |
| Evidence per release | A CI job that runs the GIAB samples through each candidate release and stores stratified hap.py output as a release artifact |
| Every component is named | Run manifest records pipeline, tool, reference, annotation-database and (for long reads) basecaller model versions |
| Change control | Any change to the above opens a re-validation record; scope depends on what changed |
| Ongoing monitoring | Per-run QC metrics trended over time; control samples re-run on a schedule |
| Auditability | Run records and manifests retained with the result, under [Part 11](../03-compliance/02-gxp-part11.md) controls where GxP applies |

## Lab

Run a public pipeline and write its run manifest. The bootcamp does not ship its own pipeline repository; use the public upstream [`nf-core/rnaseq`](https://github.com/nf-core/rnaseq) (release 3.28.0, published in November 2026, which requires Nextflow 25.10.4 or later). You need Docker and Nextflow on a laptop.

1. Run the bundled test profile, pinning the release:

   ```bash
   nextflow run nf-core/rnaseq -r 3.28.0 -profile test,docker --outdir results
   ```

2. Open the MultiQC report under `results/` and find where the pipeline version is recorded.
3. Re-run with `-resume` and confirm completed tasks are served from cache.
4. For real data the input is a samplesheet whose core columns are `sample,fastq_1,fastq_2,strandedness` (use `auto` to infer strandedness; the README example for this release adds a `seq_platform` column) plus `--fasta` and `--gtf`. Put parameters in a file and pass `-params-file params.yaml` rather than typing them.
5. Write the run manifest you would need to regenerate this result in three years:

   ```yaml
   run_id: rnaseq-2026-11-30-001
   pipeline: nf-core/rnaseq
   pipeline_version: 3.28.0          # the -r value, never "latest"
   nextflow_version: "25.10.4"
   profile: [test, docker]
   params_file_sha256: "<hash of params.yaml>"
   samplesheet_sha256: "<hash of samplesheet.csv>"
   reference:
     fasta_sha256: "<hash>"
     gtf_sha256: "<hash>"
   containers: "<digests from the pipeline's software-versions output>"
   executor: local
   operator: "<who>"
   ```

6. Decide which of those fields your execution platform records for you (compare [HealthOmics](./01-healthomics.md)) and which you must capture yourself.
7. Exercise variant calling, which RNA expression analysis does not. Run the [`nf-core/sarek`](https://github.com/nf-core/sarek) test profile, which aligns a tiny paired-end human data set and calls variants with Strelka:

   ```bash
   nextflow run nf-core/sarek -r 3.12.0 -profile test,docker --outdir results_sarek
   ```

   Find the aligned reads (CRAM) under `results_sarek/preprocessing/` and the VCF under `results_sarek/variant_calling/strelka/`. On real data, name the callers with `--tools` (for example `--tools haplotypecaller`); it has no default, and without it the pipeline calls no variants. Then name the Genome in a Bottle sample and benchmark version you would add to CI, and the hap.py strata you would gate on, before this pipeline saw a patient.

## Design guidance

1. **Pin everything that can change a result** — pipeline release, container digests, reference, annotation databases, basecaller model — and store the manifest with the output.
2. **Gate on QC before calling variants.** A failed run is cheap; a confident wrong call is not.
3. **Treat short-read and long-read as two pipelines** with separate validation, storage classes and output schemas.
4. **Pick the execution model from the load shape and the validation estate**, not from the tool: steady validated load favours what you already run; bursty or new load favours cloud batch or managed.
5. **Build re-validation into CI.** If benchmarking a release against GIAB is a manual project, releases will stop.
6. **Keep compute beside the data** and decide retention per artifact class: raw signal, FASTQ, CRAM, VCF.

## Check yourself

1. Name the three analysis phases and the primary file format produced at the end of each.
2. CRAM saves storage relative to BAM. What must you retain for a CRAM file to stay readable, and why?
3. Give three ways a long-read pipeline differs architecturally from a short-read one.
4. Under CLIA, which performance specifications must a lab establish for a test it developed, and which platform controls make that evidence reproducible per release?
5. Why does GA4GH's benchmarking guidance insist on stratifying accuracy by genome context instead of reporting one genome-wide figure?
6. A diagnostics lab has a validated on-prem HPC cluster and occasional 10× spikes in sequencing volume. What execution model fits, and what must be true of the burst environment before clinical samples run there?

## Further reading

- [nf-core pipelines](https://nf-co.re/) · [nf-core/rnaseq](https://nf-co.re/rnaseq) · [nf-core/sarek](https://nf-co.re/sarek) · [Nextflow](https://www.nextflow.io/)
- [GATK](https://github.com/broadinstitute/gatk) · [DeepVariant](https://github.com/google/deepvariant) · [Clair3](https://github.com/HKU-BAL/Clair3)
- [Genome in a Bottle (NIST)](https://www.nist.gov/programs-projects/genome-bottle) · [precisionFDA challenges](https://precision.fda.gov/challenges)
- Roy et al., [AMP/CAP standards and guidelines for validating NGS bioinformatics pipelines](https://doi.org/10.1016/j.jmoldx.2017.11.003), J Mol Diagn 2018
- Krusche et al., [Best practices for benchmarking germline small-variant calls](https://doi.org/10.1038/s41587-019-0054-x), Nat Biotechnol 2019
- [42 CFR 493.1253 — establishment and verification of performance specifications](https://www.law.cornell.edu/cfr/text/42/493.1253)
- [GA4GH CRAM](https://www.ga4gh.org/product/cram/) · [PacBio HiFi sequencing](https://www.pacb.com/technology/hifi-sequencing/) · [ONT Dorado](https://github.com/nanoporetech/dorado)
