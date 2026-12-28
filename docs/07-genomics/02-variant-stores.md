# Variant stores & scale

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why per-sample VCF files do not scale to population-level analysis.
- Separate three problems that are often lumped together as "N+1": incremental storage, re-genotyping the cohort, and re-releasing the callset.
- Compare the main ways of storing and querying variants at scale, on and beyond AWS.
- Design how annotation sources (VEP, ClinVar, gnomAD) are versioned and joined to variants.

## The problem: VCF does not scale across samples

A **VCF** file is a good container for one sample's variants. Research and clinical-grade genomics also ask **cross-sample** questions ("how many people in this cohort carry this variant?", "what is its allele frequency?"), and per-sample files are the wrong shape for them:

- A cohort is thousands of files; one cohort question means opening all of them.
- VCF is row-oriented text, indexed by position within one file, not across files.
- Merging everything into one multi-sample "project VCF" gives a matrix of sites by samples that is almost entirely reference calls.

The sparsity is the whole design problem. A typical genome differs from the reference at 4.1 to 5.0 million sites, yet the 2,504 genomes of the 1000 Genomes Project together contain over 88 million variant sites ([1000 Genomes Project, 2015](https://doi.org/10.1038/nature15393)). The union of sites keeps growing as samples are added, because most variants are rare, so a dense matrix grows in both directions while each new sample fills only a small fraction of its row.

```mermaid
flowchart TB
  subgraph PerSample["Per-sample files"]
    V1["sample1.g.vcf"]
    V2["sample2.g.vcf"]
    Vn["sampleN.g.vcf"]
  end
  V1 -->|"ingest"| Store["Variant store<br/>(columnar or sparse, sample-aware)"]
  V2 -->|"ingest"| Store
  Vn -->|"ingest"| Store
  Ann["Annotation tables<br/>(VEP, ClinVar, gnomAD)"] --> Q
  Store --> Q["Cohort queries:<br/>allele frequency, carriers, burden"]
  Q --> Join["Join to clinical data (OMOP)"]
```

Three storage shapes are in use:

| Shape | Idea | Examples |
| --- | --- | --- |
| **Dense matrix** | One row per site, one column per sample | Project VCF, Hail `MatrixTable` |
| **Sparse cohort representation** | Store variant calls and reference blocks separately; keep allele lists local to each sample | Hail VDS, GenomicsDB, TileDB-VCF |
| **Long table** | One row per sample per call, in a columnar table format | Iceberg or Delta tables, BigQuery tables |

Hail's VDS shows why sparse wins at scale: it keeps a `reference_data` component (reference blocks as intervals) and a `variant_data` component (non-reference calls), and uses "local alleles" so per-sample fields do not grow with the number of alternate alleles seen across the whole cohort.

## Joint genotyping and the three N+1 problems

**Joint genotyping** produces one consistent callset for a cohort: every sample gets a genotype (or an explicit no-call) at every site where any sample varies. It depends on per-sample **gVCFs**, which record reference confidence between variant sites; without them you cannot tell "homozygous reference" from "not sequenced here".

When sample N+1 arrives, three different things may need to happen. Treat them separately, because technologies solve them to different degrees.

| Problem | What it means | Cost driver |
| --- | --- | --- |
| **1. Incremental storage** | Add the new sample's records without rewriting the stored data for samples 1 to N | Size of the new sample only |
| **2. Re-genotyping** | Recompute cohort-level results that depend on all samples: genotypes at newly discovered sites for the old samples, allele frequencies, cohort-trained filters | Size of the cohort |
| **3. Re-release** | Publish a new version of the callset and move analyses to it | Governance, not compute |

How common tools map to problems 1 and 2:

| Tool | Incremental storage | What is recomputed for a new callset |
| --- | --- | --- |
| **GATK GenomicsDB** | `GenomicsDBImport --genomicsdb-update-workspace-path` adds gVCFs to an existing workspace | Joint genotyping is run again over the workspace to emit the new cohort callset |
| **Illumina DRAGEN Iterative gVCF Genotyper** | Only the new batch goes through gVCF aggregation; its census is merged into a global census | Multi-sample VCFs are regenerated per batch against the updated global census. Illumina states it does not adjust genotypes using population information |
| **Hail VDS combiner** | Combines new gVCFs with an existing VDS | Downstream statistics and any dense export |
| **Genomic Variant Store (Broad, on BigQuery)** | Per-sample gVCFs are ingested into a persistent store | A callset is extracted on demand as VCF or VDS; the filtering model is applied at extraction and retrained as data grows |
| **GLnexus** | Merges gVCFs into a joint callset (commonly paired with DeepVariant) | The merge is rerun for the new cohort |
| **Iceberg or Delta long table** | An append commits new files; existing files are untouched | **Nothing is re-genotyped.** Frequencies are computed at query time from whatever rows exist |

Two consequences an architect should state out loud:

- **An appendable table is not incremental joint genotyping.** Appending rows gives you sample N+1's own calls. It does not give the previous N samples a genotype at a site first seen in sample N+1; that needs their gVCF reference blocks in the store, or a re-genotyping step.
- **No tool makes problem 2 free.** The incremental tools avoid re-reading raw reads and re-aggregating old gVCFs, which is the expensive part. Producing a new cohort callset still touches cohort-sized data.

### Worked example: sample 10,001 arrives

A research biobank holds 10,000 genomes in a long Iceberg table loaded from VCFs, with a nightly allele-frequency table.

1. **Storage.** The loader appends about 4 to 5 million rows for the new sample and commits a snapshot. Minutes of work. Problem 1 solved.
2. **A new site.** The sample carries a variant no earlier sample had. The frequency query returns 1 carrier in 10,001. Is that right? Only if all 10,000 earlier samples were confidently homozygous reference there. The table loaded from VCFs cannot say; a table that also holds gVCF reference blocks can, at the price of many more rows.
3. **Cohort statistics.** Every allele frequency changes slightly; a filter trained on cohort-wide annotations is now stale by one sample.
4. **Release.** Analyses that cite "the cohort" need a fixed version. The team defines freezes (for example quarterly): each freeze is a named table snapshot plus the frequency and filter outputs computed from it.

The decision that falls out: a clinical laboratory reporting one patient at a time does not need a joint callset at all, only the patient's calls plus annotation. A research cohort needs problems 1 and 3 continuously and problem 2 at each freeze, not at each sample.

## Approaches to storing variants at scale

| Approach | What it is | Fits |
| --- | --- | --- |
| **Iceberg tables on object storage** | Long tables queried with SQL engines; on AWS, S3 Tables is the managed form | SQL analytics and joins to clinical data on any cloud. AWS build in [Variant store on AWS](./03-variant-store-aws.md) |
| **Hail** | Genomics framework on Spark; `MatrixTable` and VDS | Statistical genetics, GWAS, very large cohorts |
| **Glow** | Open-source Spark toolkit: reads VCF, BGEN and PLINK into DataFrames, with normalisation, liftOver and GWAS functions | Genomics inside a [Databricks](../04-cloud-platforms/04-databricks.md) or other Spark lakehouse |
| **TileDB-VCF** | Sparse-array storage built for variant data | Region and sample slicing, incremental ingest |
| **BigQuery** | Variants as warehouse tables, loaded with the open-source Variant Transforms tool (Beam on Dataflow), whose latest release, v0.11.0, dates from March 2022, so test it before depending on it; also the engine under the Broad's Genomic Variant Store | Google Cloud estates (see [Google Cloud for HLS](../04-cloud-platforms/02-gcp.md)) |
| **GenomicsDB** | GATK's sparse-array datastore for gVCFs | The joint-genotyping step itself, not general analytics |
| **AWS HealthOmics variant store** | Service-hosted variant tables | **Legacy only.** Closed to new customers since 7 November 2025 ([AWS HealthOmics](./01-healthomics.md)) |

The common thread: move from row-oriented per-sample files to a sparse or columnar, sample-aware store; then make it joinable to clinical data.

## Annotation: the other half of the store

A variant row says what was observed. Whether it matters comes from annotation, and annotation changes on its own schedule. The three sources nearly every design uses:

| Source | What it adds | Change cadence to design for |
| --- | --- | --- |
| **Ensembl VEP** | Predicted consequence on transcripts and proteins, overlapping genes, and deleteriousness predictions (for example AlphaMissense, CADD, SpliceAI) | Results depend on the release and cache used. Ensembl 116 (June 2026) was the last release on the classic platform (see below) |
| **ClinVar** | Submitted clinical assertions about variants | FTP files refresh weekly (usually Mondays) and monthly (usually the first Thursday), and only the monthly release is archived |
| **gnomAD** | Population allele frequencies; v4.1 (April 2024) covers 730,947 exomes and 76,215 genomes | Occasional releases that change frequencies; check which reference build the release you load is on |

Design rules that follow:

- **Keep annotation in separate, versioned tables** keyed by reference build, chromosome, position, reference allele and alternate allele, and join at query time. Baking annotation into variant rows forces a rewrite of the largest table whenever ClinVar updates.
- **Normalise before you join.** The same indel can be written at several positions; left-align and split multi-allelic records in both the variant and annotation tables, or the join silently misses.
- **Plan how you will name the VEP annotation version.** New Ensembl data now arrives [only through the new platform](https://www.ebi.ac.uk/about/news/updates-from-data-resources/ensembl-116-release/), which labels integrated releases by year and month, such as [2026-07](https://www.ensembl.info/2026/08/07/the-2026-07-integrated-release-is-now-available-on-the-new-ensembl/), and has already removed an earlier one from the live site. Record the VEP software version, the cache or geneset release and that label, and keep your own copy of the cache you used.
- **Record the source version on every result.** "Pathogenic in ClinVar" is only meaningful with the release date. A variant's classification can change, so a clinical system needs a re-annotation job and a policy for what happens when a previously reported variant is reclassified.
- **ClinVar files are not immutable.** NCBI notes it may modify released files to remove personal information submitted by mistake, so store the file checksum with the release date.

Annotation supports interpretation; it does not replace the laboratory's own classification process (see [Sequencing pipelines](./00-sequencing-pipelines.md) for clinical validation).

## Joining genomics to clinical data

The payoff of a variant store is integration: linking variants to phenotypes, outcomes and treatments. That means joining to clinical data, typically the [OMOP CDM](../02-interoperability/04-omop-cdm.md) in a [lakehouse](../05-data-platforms/00-lakehouse-vs-warehouse.md). Put both in the same platform and Region, and treat the mapping between sample identifiers and `person_id` as the most sensitive table in the design.

## Scale, cost and privacy

- **Storage format matters.** CRAM instead of BAM for alignments, sparse or columnar stores instead of merged VCFs.
- **Archive raw, keep derived hot.** FASTQ and CRAM can move to archive tiers after QC; the variant store stays queryable. Keep gVCFs: they are the input to every future re-genotyping.
- **Co-locate compute and storage.** Cohort-scale joins move terabytes; cross-Region and cross-cloud egress is billed (see [Trade-offs, TCO & cost](../01-foundations/03-tradeoffs-tco.md)). Worked cost figures for AWS are in [Variant store on AWS](./03-variant-store-aws.md).
- **Privacy.** Genomic data identifies a person and their relatives and cannot be anonymised by removing fields. Govern variant stores as high-sensitivity data with strict access control and audit (see [De-identification & consent](../03-compliance/04-deidentification-consent.md)).

## Failure modes

- **Counting carriers without a denominator.** Absence of a row is not a reference call.
- **Mixed reference builds** in one table, or annotation on a different build from the variants.
- **Incremental import without a backup.** GATK's own documentation recommends backing up a GenomicsDB workspace before adding samples, because a failed incremental import can leave it corrupted.
- **Silent cohort drift.** Dashboards that read the live table give different frequencies each week; analyses must name a freeze.
- **Stale annotation** presented without a version.

## Lab

The hands-on lab for this section is [`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws), described in [Variant store on AWS](./03-variant-store-aws.md). A design exercise that needs no cloud account:

1. Read the lab's `docs/adr/ADR-002-n-plus-1-incremental-ingestion.md`. It records a decision to append per-sample rows through Iceberg snapshots. State which of the three N+1 problems that decision solves and which it leaves open.
2. For a 50,000-genome research cohort with monthly sample arrivals, write a one-page freeze policy: what is frozen, how often, what is recomputed at a freeze, and how an analysis cites it.
3. Draw the annotation tables for the same cohort: keys, version columns, refresh schedule for each of VEP, ClinVar and gnomAD, and the re-annotation trigger.

## Design guidance

- Ask which of the three N+1 problems the customer actually has before choosing a store. Clinical single-sample reporting, research cohorts and population programmes give different answers.
- Keep gVCFs (or reference blocks in the store) if anyone will ever ask for an allele frequency.
- Version three things independently: the pipeline that made the calls, the callset freeze, and each annotation source.
- Choose the store by dominant access pattern: SQL joins to clinical data favour long tables; statistical genetics favours Hail; joint genotyping itself uses a purpose-built tool.
- Do not make the variant store carry annotation; join it.

## Check yourself

1. Why does the number of variant sites in a cohort keep growing as samples are added, and what does that do to a dense sites-by-samples matrix?
2. What are the three problems hidden in "the N+1 problem", and which one does appending rows to an Iceberg table solve?
3. After appending sample 10,001 from a VCF, a query shows one carrier of a new variant in 10,001 samples. What must be true for that frequency to be correct?
4. Name one tool that adds gVCFs incrementally, and say what still has to be recomputed to get a new cohort callset.
5. Why should ClinVar, gnomAD and VEP annotation live in separate versioned tables rather than in the variant rows?
6. How often does ClinVar refresh its FTP files, and which release is archived?

## Further reading

- [A global reference for human genetic variation (1000 Genomes Project, Nature 2015)](https://doi.org/10.1038/nature15393)
- [Hail Variant Dataset (VDS)](https://hail.is/docs/0.2/vds/index.html) and [Hail](https://hail.is/)
- [GATK GenomicsDBImport source documentation](https://github.com/broadinstitute/gatk/blob/master/src/main/java/org/broadinstitute/hellbender/tools/genomicsdb/GenomicsDBImport.java) and the [GenomicsDB wiki](https://github.com/GenomicsDB/GenomicsDB/wiki)
- [DRAGEN Iterative gVCF Genotyper](https://help.dragen.illumina.com/dragen-v4.4/product-guide/dragen-v4.4/dragen-dna-pipeline/iterative-gvcf-genotyper)
- [Scaling variant discovery with the Genomic Variant Store (Terra, 2022)](https://terra.bio/scaling-variant-discovery-to-a-million-genomes-with-the-genomic-variant-store)
- [GLnexus](https://github.com/dnanexus-rnd/GLnexus), [Glow](https://projectglow.io/), [TileDB-VCF](https://github.com/TileDB-Inc/TileDB-VCF), [GCP Variant Transforms](https://github.com/googlegenomics/gcp-variant-transforms)
- [Ensembl VEP](https://github.com/Ensembl/ensembl-vep), [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) ([FTP README](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/README.txt)), [gnomAD v4.1 release notes](https://gnomad.broadinstitute.org/news/2024-04-gnomad-v4-1/)
