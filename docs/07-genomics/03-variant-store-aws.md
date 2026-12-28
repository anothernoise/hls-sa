# Variant store on AWS: design & implementation

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Compare the concrete options for a population-scale variant store on AWS and say which is the default for a new build.
- Design the table schema, partitioning and sort order for variant calls, and explain what each choice does to query cost.
- Size storage and query cost from published prices.
- Name the failure modes that produce wrong counts or lost history, and plan the migration of an existing HealthOmics variant store.

## From "what" to "how" on AWS

[Variant stores & scale](./02-variant-stores.md) explains why per-sample VCF files do not answer cohort questions and what a variant store must do. This chapter is the AWS implementation.

The starting point changed in late 2025. AWS closed HealthOmics **variant stores and annotation stores** to new customers on 7 November 2025; existing customers keep using them. AWS's stated replacement is **Apache Iceberg tables in Amazon S3 table buckets (S3 Tables)**, loaded by a Glue ETL job whose source AWS has published, and queried with Athena, EMR or Redshift. So for a new build the question is no longer "managed store or do it yourself" but "which Iceberg layout, and who maintains it". (See [AWS HealthOmics](./01-healthomics.md) for what remains of that service, and [AWS for HLS](../04-cloud-platforms/01-aws.md).)

## The options

```mermaid
flowchart TB
  VCF["gVCF and VCF files in S3"] --> ETL["ETL: Glue variant ETL,<br/>or Hail or Glow on EMR"]
  ETL --> S3T["S3 Tables<br/>(managed Iceberg, default)"]
  ETL --> Ice["Iceberg on a general purpose bucket<br/>(self-managed)"]
  ETL --> VDS["Hail VDS on S3<br/>(statistical genetics)"]
  S3T --> Cat["Glue Data Catalog<br/>and Lake Formation"]
  Ice --> Cat
  Cat --> Q["Athena, EMR, Redshift"]
  Q --> Join["Join to OMOP clinical tables"]
```

| Option | What it is | Who runs table maintenance | Choose it when |
| --- | --- | --- | --- |
| **S3 Tables** (default) | Iceberg tables in a table bucket; S3 runs compaction, snapshot expiry and unreferenced-file removal | AWS | New builds that want open Iceberg and SQL with little table operations work |
| **Self-managed Iceberg on S3** | Iceberg tables you define on a general purpose bucket, registered in the Glue Data Catalog | You | You need engine features S3 Tables does not offer through Athena (views, renames, `OPTIMIZE`), or one layout across clouds (see [Portability & lock-in](../04-cloud-platforms/08-portability-lock-in.md)) |
| **Hail VDS on S3** | Hail's sparse cohort representation, processed with Spark on EMR | You | Statistical genetics (GWAS, burden tests) on large cohorts rather than SQL; export summary tables to Iceberg for SQL users |
| **Glow on Delta Lake** | Spark genomics library writing Delta tables | You, or Databricks | The clinical lakehouse is already on [Databricks](../04-cloud-platforms/04-databricks.md) |
| **TileDB-VCF** | Sparse-array storage for variant data | You, or the vendor | Array-style region and sample slicing is the main access pattern |
| **HealthOmics variant store** | Service-hosted variant tables | AWS | **Legacy only**: you already have one. New customers cannot create it |

Many platforms run two tiers: an Iceberg table for cohort analytics, and a small indexed operational database for the single-variant lookups a clinical portal makes. Do not ask one store to do both.

## Reference build on S3 Tables

**1. Create the table.** AWS's availability notice gives an example schema that holds VCF and gVCF records in one table. In Athena, against a table-bucket catalog (no `LOCATION` clause, because S3 Tables manages storage):

```sql
CREATE TABLE variant_db.genomic_variants (
  sample_name        string,
  variant_name       string,
  chrom              string,
  pos                bigint,
  ref                string,
  alt                array<string>,
  qual               double,
  filter             string,
  genotype           string,
  info               map<string, string>,
  attributes         map<string, string>,
  is_reference_block boolean)
PARTITIONED BY (bucket(128, sample_name), chrom)
TBLPROPERTIES ('table_type' = 'iceberg');
```

It is one row per sample per record, with `is_reference_block` marking gVCF non-variant blocks. AWS's Python (PyIceberg) version of the same example also sets a sort order of `chrom, pos` and identifier fields; use it if you want the sort order, because S3 Tables compaction switches from bin-packing to sorting only when the table metadata defines one. Use lowercase table and column names: a table with capital letters in its definition is not visible to Athena or Lake Formation.

**2. Load it.** Three routes, in order of effort:

- AWS's [Glue variant ETL reference implementation](https://github.com/aws-samples/aws-healthomics-tutorials/tree/main/glue-variant-etl), the published source of the pipeline behind the closed store. It has a variant import job (VCF, with optional VEP annotation parsing and left-normalisation) and an annotation import job (VCF, TSV, GFF). Treat it as reference code you now own. As published it writes Iceberg tables to a general purpose bucket (Iceberg's `GlueCatalog` with `S3FileIO` over an `s3://` warehouse path, and a table script that sets an S3 `LOCATION`), so to load the table from step 1 you must re-point it to the S3 Tables catalog. Its README also pins Glue 3.0, Spark 3.1.1 and Iceberg 0.14.0, so plan the upgrade work.
- Your own Glue or EMR Spark job, using open-source Hail or Glow to parse VCF.
- For small cohorts, a Python loader using PyIceberg against the S3 Tables Iceberg REST endpoint; AWS's notice shows the catalog configuration.

**3. Query it.** Carriers and allele frequency for one variant:

```sql
SELECT
  count(*)                                             AS carriers,
  sum(IF(genotype IN ('1/1', '1|1'), 2, 1))            AS allele_count,
  (SELECT count(*) FROM variant_db.samples) * 2        AS allele_number,
  CAST(sum(IF(genotype IN ('1/1', '1|1'), 2, 1)) AS double)
    / ((SELECT count(*) FROM variant_db.samples) * 2)  AS allele_frequency
FROM variant_db.genomic_variants
WHERE chrom = 'chr21'
  AND pos = 25891796
  AND ref = 'A'
  AND contains(alt, 'G')
  AND filter = 'PASS'
  AND genotype IN ('0/1', '1/0', '0|1', '1|0', '1/1', '1|1');
```

Three things in this query are design decisions, not syntax:

- **The denominator.** A long table built from VCFs has no row for a sample that is homozygous reference, so allele number cannot be counted from rows. Here it comes from a `samples` table and assumes every sample was callable at this position. If that is not safe (exomes, mixed assays, low coverage), ingest gVCF reference blocks and count the samples whose block covers the position with adequate quality. The example also assumes diploid, biallelic, normalised records.
- **Call quality.** `filter = 'PASS'` drops records that failed the caller's filters; their samples still count in the denominator. A callset that leaves FILTER as `.` needs a different condition, and the query applies no genotype-quality threshold, so add one if your loader keeps it.
- **Pruning.** `chrom = 'chr21'` prunes partitions. `pos = ...` prunes files only through column statistics, which works when files are sorted by position. The `bucket(128, sample_name)` partition helps per-sample loads and per-sample queries, but a cohort-wide locus query must still open files in all 128 buckets. If locus queries dominate, test a layout partitioned by `chrom` and a position bin instead. Iceberg partition evolution lets you change this later without rewriting queries.

## Worked example: sizing and cost

Inputs, all published (prices as of December 2026; re-check the [S3](https://aws.amazon.com/s3/pricing/) and [HealthOmics](https://aws.amazon.com/healthomics/pricing/) pricing pages):

- A typical genome differs from the reference at 4.1 to 5.0 million sites ([1000 Genomes Project, 2015](https://doi.org/10.1038/nature15393)).
- AWS's variant-store pricing example: 3,202 VCF files ingest to 1.5 TB, which is about 0.48 GB per sample.
- S3 Tables storage: $0.0265 per GB-month for the first 50 TB (US West (Oregon) example); bin-pack compaction $0.005 per GB processed.
- Athena: $5 per TB scanned.

| Cohort | Variant-call rows | Table size | Storage per month | One unpruned full scan |
| --- | --- | --- | --- | --- |
| 3,202 samples | about 13 to 16 billion | 1.5 TB | 1,536 GB × $0.0265 = about $41 | 1.5 TB × $5 = $7.50 |
| 100,000 samples | 410 to 500 billion | about 47 TB (linear extrapolation) | about $1,270 | about $234 |

AWS's own example adds 1,000 Athena queries a month scanning 50 GB each: $244, about six times the S3 Tables storage figure above. The conclusions: query cost, not storage, is what the layout must control; at 100,000 samples one query that scans the whole table costs about $234; and the table size is an extrapolation from a different storage engine, so measure your own bytes per sample on the first thousand samples before committing a budget. gVCF reference blocks add rows well beyond the variant-site counts above.

## Incremental ingest

Appending a new sample is cheap in every Iceberg option: the load writes new data files and commits a snapshot, and existing files are untouched. That solves incremental *storage*. It does not re-genotype the cohort: genotype calls and quality scores that depend on joint evidence across samples are not updated by appending rows. Decide which of the two you need; [Variant stores & scale](./02-variant-stores.md) separates them. Frequent small appends create many small files, which S3 Tables compaction merges for you (default target file size 512 MB) and which a self-managed table must compact on a schedule.

## Joining to clinical data

Keep the variant tables and the [OMOP](../02-interoperability/04-omop-cdm.md) tables (see [OMOP on cloud](../05-data-platforms/01-omop-on-cloud.md)) in the same Region and catalog so a genotype-to-phenotype question is one SQL join, not a data movement. The join key is a research subject identifier mapped to `person_id`; keep that mapping table under tighter access than either side, because it is what re-identifies the genomes.

## Governance

Integrate the table bucket with the Glue Data Catalog (it appears under the federated catalog `s3tablescatalog`) and choose Lake Formation access control rather than IAM-only if you need column-level or row-level grants, for example hiding `sample_name` and `genotype` from an aggregate-statistics role. Encrypt with KMS keys you manage, and log access with CloudTrail. Genomic data cannot be de-identified by dropping columns (see [De-identification & consent](../03-compliance/04-deidentification-consent.md) and [Governance & data contracts](../05-data-platforms/03-governance-contracts.md)); column filters reduce exposure, they do not make the remaining data anonymous.

## Failure modes

- **Wrong counts from unnormalised variants.** The same indel can be written at different positions, and multi-allelic records pack several alternates into one row. Left-normalise and split before loading, or carrier counts will be silently low.
- **Mixed reference builds.** GRCh37 and GRCh38 coordinates in one table produce false matches. Record the build per table and reject mismatches at load.
- **Short history by default.** S3 Tables snapshot management keeps a minimum of one snapshot and expires those older than 120 hours unless you change it. A study that must be reproduced from "the table as of the analysis date" needs a longer retention or an exported copy. User-defined Iceberg tags or branches, or Iceberg snapshot-retention table properties, make snapshot management fail for the whole table.
- **Athena limits on S3 Tables.** `CREATE VIEW`, `ALTER TABLE RENAME`, `OPTIMIZE` and `VACUUM` are not supported, and write statements fail in a workgroup that has SSE-KMS or CSE-KMS result encryption enabled. Do loads from Glue or EMR, and deliver restricted projections with Lake Formation column grants or separate tables rather than views.
- **Sort compaction cost.** Sort and z-order compaction can cost more than bin-packing; watch the first month's bill after a large backfill.
- **Reference ETL drift.** The published Glue job is a sample, not a service. Nobody patches it for you.

## Migrating an existing HealthOmics variant store

Existing customers are not forced to move, but new work should not deepen the dependency. AWS's route: create a table bucket and target schema, open a support case asking the HealthOmics team to copy the store's data into it, repoint queries, then delete the store. Budget for query changes, because the example Iceberg schema is not identical to the variant store's table structure.

## Lab

[`hls-variant-store-aws`](https://github.com/anothernoise/hls-variant-store-aws) is the public starter lab for this chapter (its README notes that the full reference solution is kept in a private repository). What is in it:

- a deterministic generator for synthetic multi-sample gVCF and OMOP data;
- starter loaders for S3 Tables, self-managed Iceberg and Delta Lake, and a Hail VDS export (the S3 Tables loader parses VCF and writes Parquet, and leaves the Iceberg commit as a stub for you to complete);
- the same four Athena queries per engine (allele frequency, carrier lookup, gene burden, OMOP phenotype join);
- Terraform for the storage, Athena, Lake Formation and KMS resources, with selectable topologies;
- a benchmark harness, a FastAPI service and a Plotly Dash explorer with an offline mode, and a unit-test suite.

Per its README you can generate the data, run the tests and use the explorer in offline mode without an AWS account; deploying the Terraform creates billable resources. Two cautions: the repository still contains a HealthOmics variant store path, which an account that did not have one before 7 November 2025 cannot deploy, so skip it; and the lab's table uses different column names (`reference_name`, `start`, `reference_bases`) from the AWS example above.

Exercise: complete the S3 Tables loader with a PyIceberg append, run the allele-frequency query, then rewrite it for the AWS example schema in this chapter and decide where the allele-number denominator should come from for the lab's synthetic cohort.

## Design guidance

- Draw Iceberg tables you own. Never put a HealthOmics variant store in a new design.
- Fix the reference build, normalisation rule and sample-identifier scheme before the first load; changing them later means a full reload.
- Choose partitioning from the dominant query, and prove it with scanned-bytes measurements on real data, not on a ten-sample demo.
- Set snapshot retention deliberately; the default suits pipelines, not reproducible research.
- Budget queries, not just storage, and give analysts workgroup scan limits.
- Keep the subject-to-person mapping in its own, more restricted table.

## Check yourself

1. What changed for HealthOmics variant and annotation stores on 7 November 2025, and what does AWS recommend instead?
2. In the example schema, what do the two partition fields do for a per-sample load and for a cohort-wide query at one position?
3. Why can allele number not be computed by counting rows in a table loaded from VCFs, and what are two ways to get a correct denominator?
4. Using the published inputs, roughly what does one unpruned full scan cost at 100,000 samples, and why does that matter more than storage?
5. What is the default snapshot retention in S3 Tables, and why is it a problem for a reproducible study?
6. Appending sample N+1 to an Iceberg table solves which problem, and leaves which one unsolved?

## Further reading

- [HealthOmics variant store and annotation store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html) (includes the example DDL and PyIceberg code)
- [Glue variant ETL reference implementation](https://github.com/aws-samples/aws-healthomics-tutorials/tree/main/glue-variant-etl)
- [Working with Amazon S3 Tables and table buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html) and [maintenance for tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)
- [Query S3 Tables from Athena](https://docs.aws.amazon.com/athena/latest/ug/gdc-register-s3-table-bucket-cat.html)
- [S3 Tables integration with Glue Data Catalog and Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/create-s3-tables-catalog.html)
- [Apache Iceberg](https://iceberg.apache.org/), [Hail VDS](https://hail.is/docs/0.2/vds/index.html), [Glow](https://projectglow.io/), [TileDB-VCF](https://github.com/TileDB-Inc/TileDB-VCF)
