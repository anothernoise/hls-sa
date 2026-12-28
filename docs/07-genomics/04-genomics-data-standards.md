# Genomics data standards & GA4GH

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why genomics needs data-sharing standards beyond file formats, and how GA4GH's Driver Project model keeps those standards grounded in real deployments.
- Place the key GA4GH standards in their current Work Streams, as reorganised in June 2026.
- Read and produce the core artefacts: a VRS allele with its computed identifier, a Beacon query, DUO terms and a Passport visa.
- Design federated, consent-aware genomic data sharing and name the ways it fails.

## Beyond FASTQ, BAM and VCF

Earlier chapters covered the [pipeline file formats](./00-sequencing-pipelines.md) and [storing variants at scale](./02-variant-stores.md). Discovery across populations also needs **sharing** across institutions and borders, and that needs agreed answers to five questions: how to identify a variant, how to ask who has it, how to fetch only the part you need, who is allowed to, and how to run the same analysis where the data lives. The **Global Alliance for Genomics and Health (GA4GH)** publishes standards for each.

```mermaid
flowchart LR
  VRS["VRS<br/>(variant identity)"] --> Share
  Pheno["Phenopackets<br/>(phenotype and genotype)"] --> Share
  Beacon["Beacon v2<br/>(discovery)"] --> Share
  htsget["htsget<br/>(streaming by region)"] --> Share
  DUO["DUO and Passports<br/>(consent-aware access)"] --> Share
  FA["WES, TES, TRS, DRS<br/>(portable analysis)"] --> Share
  Share["Federated, consent-aware<br/>genomic data sharing"]
```

In this chapter **WES means the GA4GH Workflow Execution Service**, never whole-exome sequencing.

## GA4GH as an organisation: Driver Projects and Work Streams

GA4GH grounds each standard in a real deployment. A **Driver Project** is an initiative that shapes GA4GH products and applies them to real genomic data, and a proposed product must secure interest from two Driver Projects before development starts. As of December 2026 GA4GH lists 24 current Driver Projects, among them **Genomics England**, the US **All of Us Research Program**, **ClinGen**, the **European Genome-phenome Archive (EGA)**, the **Human Pangenome Project**, the **Pan-Canadian Genome Library** and the **Matchmaker Exchange** (covered below). This is why the standards tend to solve problems someone actually had, which matters when you decide between adopting one and building something bespoke.

The standards are developed in **Work Streams**. On 11 June 2026 GA4GH announced a reorganisation: the Cloud Work Stream became the **Federated Analysis Work Stream**, and the Large-Scale Genomics Work Stream's portfolio was distributed to other Work Streams (it is now listed as a past Work Stream). The current set:

| Work Stream | Covers | Standards in this chapter |
| --- | --- | --- |
| **Data Use & Researcher Identities (DURI)** | Who may use which data for what purpose | DUO |
| **Data Security** (foundational) | Security standards and review across GA4GH | Passports, AAI; Crypt4GH since 2026 |
| **Discovery** | Describing and searching data without centralising it | Beacon |
| **Genomic Knowledge Standards (GKS)** | Computable exchange of genomic knowledge | VRS; since 2026 also the file-formats group (VCF, SAM/BAM/CRAM) |
| **Clinical & Phenotypic Data Capture** | Describing traits and clinical care | Phenopackets |
| **Federated Analysis** (formerly Cloud) | Bringing portable workflows to data | WES, TES, TRS, DRS; since 2026 also htsget and refget |
| **Artificial Intelligence** | Standards and governance for AI on genomic data | None yet in this chapter |
| **Regulatory & Ethics** (foundational) | Policy, consent and ethics frameworks | Consent and policy frameworks |

## The key GA4GH standards

Versions are those listed as approved on the GA4GH product pages in December 2026; check the [product list](https://www.ga4gh.org/our-products/) before pinning one.

| Standard | Purpose | Version |
| --- | --- | --- |
| **VRS** (Variation Representation Specification) | A computable, normalised representation of a variant with a digest-based identifier, so independent systems derive the same ID for the same variant | 2.1.1 |
| **Phenopackets** | A computable package of one individual's phenotype, disease and genotype information | 2.0.0 |
| **Beacon** | A discovery API: "does any dataset have this variant?" answered as yes/no, a count, or records | 2.3.0 |
| **htsget** | HTTP streaming of reads or variants by genomic region, so a client fetches a gene, not a file | 1.3.1 |
| **refget** | Retrieves a reference sequence by a checksum of its content rather than by name | 2.0 |
| **DUO** (Data Use Ontology) | Machine-readable terms for a dataset's permitted uses | 1.0 |
| **Passports** and **AAI** | Researcher identity and authorisations carried as signed claims | Passports 1.2 |
| **Crypt4GH** | File encryption that keeps genomic files encrypted at rest and in transit, used by archives such as EGA | See the specification |
| **DRS** (Data Repository Service) | One way to resolve a data object ID to access URLs, whatever the repository | 1.5 |
| **Workflow Execution Service (WES)** | A REST API to submit and monitor a workflow run on any compliant engine | 1.1.0 |
| **Task Execution Service (TES)** | An API to run one containerised task on a compute backend | 1.1 |
| **Tool Registry Service (TRS)** | An API to describe and discover versioned tools and workflows; Dockstore implements it | 2.0.2 |

## Worked example: one variant through four standards

Take the single-base change `NC_000019.10:g.44908822C>T` (chromosome 19, GRCh38), the example used in the VRS documentation.

**1. Identity (VRS).** The variant becomes an Allele: a location on a reference sequence plus the state at that location. The reference is named by its refget accession, not by "chr19", and coordinates are inter-residue (they look like 0-based, half-open), so position 44908822 becomes start 44908821, end 44908822.

```json
{
  "id": "ga4gh:VA.0AePZIWZUNsUlQTamyLrjm2HWUw2opLt",
  "type": "Allele",
  "location": {
    "type": "SequenceLocation",
    "sequenceReference": {
      "type": "SequenceReference",
      "refgetAccession": "SQ.IIB53T8CNeJJdUqzn9V_JnRtQadwWCbl"
    },
    "start": 44908821,
    "end": 44908822
  },
  "state": { "type": "LiteralSequenceExpression", "sequence": "T" }
}
```

The identifier is computed, not assigned: serialise the normalised object in the canonical form, take the first 24 bytes of its SHA-512 digest, base64url-encode them, and prefix `ga4gh:VA.`. Two laboratories that never talk to each other get the same ID. They get different IDs if one of them skips normalisation or uses a different reference sequence, which is the point.

**2. Discovery (Beacon v2).** A researcher asks a Beacon whether any dataset holds this variant. Beacon v2 uses 0-based start coordinates and accepts the RefSeq accession as the reference name:

```text
GET /g_variants?referenceName=NC_000019.10&start=44908821&referenceBases=C&alternateBases=T
```

The Beacon answers at one of three granularities: `boolean` (exists or not), `count`, or `record`. Which one a caller gets is a policy decision per Beacon and per caller.

**3. Permitted use (DUO).** The dataset that matched is tagged with data-use terms, for example `DUO:0000007` (disease specific research) with the modifier `DUO:0000018` (not for profit, non commercial use only). `DUO:0000042` is general research use; `DUO:0000006` is health, medical or biomedical research.

**4. Authorisation (Passport).** The researcher's identity provider and the data access committee issue **visas**, signed JWTs whose `ga4gh_visa_v1` claim says what was asserted, by whom and when:

```json
{
  "iss": "https://dac.example.org",
  "sub": "researcher-1234",
  "iat": 1780000000,
  "exp": 1782592000,
  "ga4gh_visa_v1": {
    "type": "ControlledAccessGrants",
    "asserted": 1780000000,
    "value": "https://example.org/datasets/cohort-710",
    "source": "https://dac.example.org",
    "by": "dac"
  }
}
```

The standard visa types are `AffiliationAndRole`, `AcceptedTermsAndPolicies`, `ResearcherStatus`, `ControlledAccessGrants` and `LinkedIdentities`. The service holding the data (the *Passport Clearinghouse*) verifies the signature and expiry and decides. Only then does **htsget** stream the reads around the variant, and **Crypt4GH** keeps any file that leaves the archive encrypted to the recipient's key.

## The Federated Analysis standards: portable execution

This is the part of GA4GH closest to [workflow orchestration](./05-workflow-orchestration.md): the Workflow Execution Service, the Task Execution Service and the Tool Registry Service sit as a common API layer around the workflow engines that chapter covers.

```mermaid
flowchart TB
  Client["Client or platform"] -->|"submit run through WES"| WES["WES endpoint"]
  TRS["TRS registry<br/>(versioned workflow)"] -.-> Client
  WES --> Cromwell["Cromwell (WDL)"]
  WES --> Toil["Toil (CWL)"]
  WES --> NFEngine["Nextflow"]
  Cromwell -->|"run task through TES"| TES["TES compute backend"]
  Toil -->|"run task through TES"| TES
  NFEngine -->|"run task through TES"| TES
  DRS["DRS data repository"] -.->|"data object IDs"| WES
```

- **Workflow Execution Service** lets a platform submit a run and poll its status through one API without caring which engine executes it.
- **Task Execution Service** standardises the layer below: how one containerised task runs on a given backend, so an engine can target several clouds through one interface.
- **Tool Registry Service** answers "which version of this pipeline did you run, and where do I get it", the provenance question raised in [Data lineage & provenance](../05-data-platforms/07-data-lineage-provenance.md).
- **Data Repository Service** gives data objects stable IDs that resolve to access URLs, so a workflow can name its inputs without embedding one cloud's storage paths.

A common API does not make the workflow itself portable: engine-specific parameters, container registries, reference data locations and instance types still differ per site. Adopt these APIs when you submit work to infrastructure you do not control; on your own cluster the engine's native interface is usually enough.

## Reference genomes: get this right first

Every coordinate is relative to a **reference genome**, and mixing references silently corrupts analysis.

- **GRCh37 (hg19)** is legacy but still present in older pipelines and databases.
- **GRCh38 (hg38)** is the mainstream reference and the one most annotation resources target.
- **T2T-CHM13** is the first complete human genome sequence: 3.055 billion base pairs, gapless for every chromosome except Y in the 2022 publication, adding nearly 200 million base pairs that earlier references lacked.
- **Pangenome references** replace one linear sequence with a graph of many. The Human Pangenome Reference Consortium's 2023 draft contains 47 phased diploid assemblies; using it to analyse short reads reduced small-variant discovery errors by 34% and more than doubled the structural variants detected per haplotype compared with GRCh38-based workflows. Those are results from the draft. HPRC's [Data Release 2](https://humanpangenome.org/hprc-data-release-2/) (May 2025, released ahead of publication) has phased genomes from 232 individuals, so check which release a pangenome-aware tool was built on.

For an architect the consequences are practical. A new reference means new coordinates, so variant stores, annotation tables and identifiers must all record which one they use. Graph-based mapping can improve calls while results are still reported on GRCh38 coordinates, which is the low-risk way to adopt it. **refget** removes the remaining ambiguity: a label such as "hg38" can mean slightly different sequence sets depending on the source, whereas a refget accession is a checksum of the bytes.

## Federated, consent-aware sharing

The worked example is the general pattern: **data stays home and answers travel**. Beacon handles discovery, DUO and Passports handle permission at query time, htsget retrieves only the needed regions, Crypt4GH protects files so the archive operator does not need plaintext access, and VRS and Phenopackets (with FHIR) keep variant identity and phenotype linked. It is the genomics counterpart of the patterns in [De-identification & consent](../03-compliance/04-deidentification-consent.md), [Consent management architecture](../03-compliance/09-consent-management-architecture.md) and [RWD tokenization](../05-data-platforms/02-rwd-rwe.md): genomic data cannot be made anonymous, so federation with consent-aware access beats copying data around.

## Case study: Matchmaker Exchange

**Matchmaker Exchange** is a running federated network for rare-disease diagnosis and a GA4GH Driver Project. A clinician with an undiagnosed patient's genotype and phenotype profile queries the network, which fans the query out across independently operated nodes (including **PhenomeCentral**, **GeneMatcher** and **DECIPHER**) to find others who have seen a similar profile, without any node exposing its full patient dataset. It solves a problem no single institution can: for ultra-rare diseases nobody has enough cases alone.

## Failure modes

- **Beacon re-identification.** Repeated yes/no queries about rare variants can reveal whether a known person is in a dataset. Mitigate with authentication, the `boolean` or `count` granularity for untrusted callers, and query budgets.
- **Consent that is not machine-readable.** DUO only helps if consent forms were mapped to terms. Legacy free-text consent needs a manual mapping, and the conservative reading is often "not shareable".
- **Stale authorisation.** A visa has an expiry, and access must be re-checked against it; a long-lived session that ignores expiry keeps a departed researcher connected.
- **Identifier mismatch.** VRS identifiers differ if the input was not normalised or was expressed on another reference. Treat the normalisation tool and its version as part of the interface contract.
- **API portability mistaken for workflow portability.** See the note above.

## Lab

A self-contained exercise; it needs only Python 3.

1. **Compute a VRS identifier by hand.** The VRS documentation gives the canonical serialisation of the example allele as
   `{"location":"wIlaGykfwHIpPY2Fcxtbx4TINbbODFVz","state":{"sequence":"T","type":"LiteralSequenceExpression"},"type":"Allele"}`.
   Run:

   ```python
   import base64, hashlib
   blob = b'{"location":"wIlaGykfwHIpPY2Fcxtbx4TINbbODFVz","state":{"sequence":"T","type":"LiteralSequenceExpression"},"type":"Allele"}'
   print("ga4gh:VA." + base64.urlsafe_b64encode(hashlib.sha512(blob).digest()[:24]).decode())
   ```

   You should get `ga4gh:VA.0AePZIWZUNsUlQTamyLrjm2HWUw2opLt`. Change the state to `"C"` and note that the identifier changes completely.
2. **Write the access decision.** For a dataset tagged `DUO:0000007` (disease specific research, for a cardiac condition) and a researcher holding a `ControlledAccessGrants` visa for a different dataset plus a `ResearcherStatus` visa, write the rule a clearinghouse should apply to a Beacon `record` request and to a `boolean` request.
3. **Map your consent.** Map one sample consent form to DUO terms and list the sentences you could not map.

## Design guidance

- **Adopt GA4GH for cross-organisation sharing** instead of bespoke APIs; it is the common language of national programmes and consortia.
- **Pin the reference assembly everywhere** and use VRS and refget for variant and reference identity that survives a system boundary.
- **Enforce DUO and Passport checks at query time** in the access layer of the [variant store](./02-variant-stores.md), not by trusting the caller.
- **Choose Beacon granularity per audience**, and treat a public record-level Beacon as a publication of the data.
- **Bridge to the clinic** with Phenopackets and FHIR so genotype and phenotype stay linked (see [Oncology data](../02-interoperability/10-oncology-data.md)). To exchange variant results with clinical systems, use the HL7 [FHIR Genomics Reporting](https://hl7.org/fhir/uv/genomics-reporting/) implementation guide (STU 3).
- **Use the Workflow Execution, Task Execution and Tool Registry services when you submit workflows to infrastructure you do not own**, and pin product versions, because Work Stream ownership and versions changed in 2026.

## Check yourself

1. What does a VRS computed identifier guarantee that a chromosome-position-ref-alt string does not, and what two things must both parties do the same way to get the same identifier?
2. In the worked example, why is the VRS start coordinate 44908821 when the HGVS position is 44908822?
3. Which Work Stream replaced the Cloud Work Stream in June 2026, and what happened to the Large-Scale Genomics Work Stream's standards?
4. How do Beacon granularity, DUO terms and Passport visas combine to share data without copying it?
5. What does a refget accession identify that the label "hg38" does not?
6. Why does a common Workflow Execution Service API not by itself make a workflow portable between two institutions?
7. What problem does the Matchmaker Exchange solve that a single institution's database cannot?

## Further reading

- [GA4GH products](https://www.ga4gh.org/our-products/), [Driver Projects](https://www.ga4gh.org/our-community/driver-projects/) and [Work Streams](https://www.ga4gh.org/what-we-do/work-streams/)
- [GA4GH Work Streams evolve to match the scale of modern genomics (11 June 2026)](https://www.ga4gh.org/news_item/ga4gh-work-streams-evolve-to-match-the-scale-of-modern-genomics/)
- [VRS documentation](https://vrs.ga4gh.org/en/stable/) and [product page](https://www.ga4gh.org/product/variation-representation-specification-vrs/); [Phenopackets](https://www.ga4gh.org/product/phenopackets/)
- [Beacon v2 documentation](https://docs.genomebeacons.org/) ([variant queries](https://docs.genomebeacons.org/variant-queries/)); [Data Use Ontology](https://www.ga4gh.org/product/data-use-ontology-duo/)
- [GA4GH Passport specification](https://github.com/ga4gh-duri/ga4gh-duri.github.io/blob/master/researcher_ids/ga4gh_passport_v1.md)
- [htsget](https://samtools.github.io/hts-specs/htsget.html), [refget sequences](https://www.ga4gh.org/product/refget-sequences/), [Crypt4GH specification (PDF)](https://samtools.github.io/hts-specs/crypt4gh.pdf)
- [WES](https://www.ga4gh.org/product/workflow-execution-service-wes/), [TES](https://www.ga4gh.org/product/task-execution-service-tes/), [TRS](https://www.ga4gh.org/product/tool-registry-service-trs/), [DRS](https://www.ga4gh.org/product/data-repository-service-drs/), [Dockstore](https://dockstore.org/)
- [The complete sequence of a human genome (T2T-CHM13, Science 2022)](https://doi.org/10.1126/science.abj6987), [A draft human pangenome reference (Nature 2023)](https://doi.org/10.1038/s41586-023-05896-x), [T2T-CHM13 repository](https://github.com/marbl/CHM13)
- [Matchmaker Exchange](https://www.matchmakerexchange.org/)
- [Building knowledge graphs & ontologies for HLS](../05-data-platforms/09-knowledge-graphs-ontologies.md)
