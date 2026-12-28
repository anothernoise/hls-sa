# NVIDIA for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Place NVIDIA's healthcare software (Parabricks, MONAI, BioNeMo, Holoscan, Isaac for Healthcare, NIM) against HLS use cases.
- Explain why NVIDIA is an accelerated-compute layer that spans cloud and on-premises, not a cloud.
- Size a Parabricks host from the published requirements and run a germline pipeline.
- Explain precisely what "PHI stays in your boundary" means for a self-hosted NIM, and what you take on by self-hosting.

## NVIDIA's HLS positioning

NVIDIA is not a cloud and not a clinical-data platform. It is the **accelerated-compute layer** beneath HLS AI, imaging and genomics, plus healthcare-specific software and models on top. Its GPUs are available on AWS, Azure and Google Cloud and in on-premises systems, and **NVIDIA AI Enterprise** is the subscription that adds enterprise support and maintained software branches. You compose it with the platforms in the previous chapters, not instead of them.

A note on naming. Earlier material, including earlier editions of this chapter, presents everything under a **Clara** umbrella brand. As of December 2026 NVIDIA's healthcare page lists the platforms individually (Parabricks, MONAI, Holoscan, Isaac for Healthcare, BioNeMo) and the old Clara product URLs redirect to that page. The name survives in documentation paths and container names, for example `nvcr.io/nvidia/clara/clara-parabricks`. Use the product names.

NVIDIA shows up in three parts of this book: genomics ([Sequencing pipelines](../07-genomics/00-sequencing-pipelines.md)), medical imaging AI ([Medical imaging](../06-ai-ml/01-medical-imaging.md)) and on-premises and hybrid compute ([On-premises & hybrid](./06-on-prem-hybrid.md)).

## The healthcare stack

```mermaid
flowchart TB
  HW["NVIDIA GPUs: cloud instances or on-premises systems"] --> Para["Parabricks<br/>genomics secondary analysis"]
  HW --> MONAI["MONAI<br/>medical imaging AI"]
  HW --> Holo["Holoscan<br/>real-time sensor and device AI"]
  HW --> Bio["BioNeMo<br/>biology and drug discovery"]
  HW --> NIM["NIM<br/>self-hosted inference microservices"]
  AIE["NVIDIA AI Enterprise<br/>(optional support subscription)"] -.-> Para
  AIE -.-> NIM
```

| Component | Domain | What it is | Availability and terms (as of December 2026) |
| --- | --- | --- | --- |
| **Parabricks** | Genomics | GPU-accelerated implementations of BWA-MEM, GATK and DeepVariant for whole-genome and exome secondary analysis. | Free public container on NGC (version 4.8); enterprise support through NVIDIA AI Enterprise. |
| **MONAI** | Medical imaging | Open-source, PyTorch-based framework for medical-imaging deep learning, with pretrained models; MONAI Deploy packages models for clinical integration. | Apache-2.0 open source. |
| **BioNeMo** | Drug discovery | Development platform for AI-driven biology: open models, libraries, datasets and NIM microservices (protein structure, molecular design, virtual screening). | Open framework plus NIM microservices. |
| **Holoscan** | Medical devices | SDK and runtime for multi-rate sensor pipelines: surgical video, ultrasound, endoscopy. | Generally available SDK. |
| **Isaac for Healthcare** | Robotics | Simulation and synthetic-data platform for healthcare robotics. | Developer platform. |
| **NIM** | Deployment | Containerised inference microservices with OpenAI-compatible endpoints that you run yourself. | "NIM" images are free under their licence terms and community-supported; **NIM Certified** production branches need an NVIDIA AI Enterprise subscription. |

NVIDIA's own benchmark for Parabricks is germline analysis of a whole genome reduced from about 16 hours on CPU to under 10 minutes on four RTX PRO 6000 Server Edition GPUs. Treat it as a vendor figure for that hardware; measure on yours. See [Genomics workflow orchestration](../07-genomics/05-workflow-orchestration.md) for the comparison with other accelerated options.

## Cloud, on-premises, or both

Because the stack runs wherever NVIDIA GPUs run, it fits hybrid designs:

- **Cloud GPUs.** Burst Parabricks or imaging-AI jobs onto cloud GPU instances and release them afterwards. Check GPU quota and regional capacity before you promise a turnaround time.
- **On-premises systems.** Keep large genomics or imaging workloads on owned accelerated compute next to the data, for residency or sunk-cost reasons.
- **Edge.** Holoscan runs inference next to the device, where latency and connectivity demand it.

## Worked example 1: sizing and running Parabricks

**Size the host from the published requirements** (Parabricks 4.8):

| Requirement | Value |
| --- | --- |
| GPU memory | At least 16 GB per GPU; some tools default to more and need a low-memory option on 16 GB cards |
| 2-GPU system | At least 100 GB CPU RAM and 24 CPU threads |
| 4-GPU system | At least 196 GB CPU RAM and 32 CPU threads |
| 8-GPU system | At least 392 GB CPU RAM and 48 CPU threads |
| Single GPU | Supported but not recommended; still needs the 2-GPU host specification |
| GPU sharing | Time-sliced vGPU is supported; Multi-Instance GPU (MIG) is not |

The common sizing mistake is to buy GPUs and starve them: a four-GPU node with 64 GB of RAM does not meet the requirement. The MIG line matters on shared clusters where GPUs are partitioned for other teams.

**Run a germline pipeline** (alignment through variant calling with DeepVariant):

```bash
docker run --rm --gpus all \
  --volume "$(pwd)":/workdir --volume "$(pwd)":/outputdir \
  --workdir /workdir \
  nvcr.io/nvidia/clara/clara-parabricks:4.8.0-1 \
  pbrun deepvariant_germline \
    --ref /workdir/GRCh38.fa \
    --in-fq /workdir/sample_R1.fastq.gz /workdir/sample_R2.fastq.gz \
    --out-bam /outputdir/sample.bam \
    --out-variants /outputdir/sample.vcf
```

The FASTA alone is not enough: the reference must be indexed first, with `samtools faidx GRCh38.fa` and `bwa index GRCh38.fa`, and the index files kept beside it (NVIDIA's [whole-genome tutorial](https://docs.nvidia.com/clara/parabricks/v4.7.1/tutorials/detailed-tutorials/wgs-variant-calling) shows both steps).

**What a clinical laboratory must add.** Parabricks documents that its output is equivalent to the open-source tools it accelerates and publishes a comparison with baseline tools. That is evidence for your validation, not a substitute for it: a laboratory that changes its secondary-analysis software re-validates against its own truth sets and records the container tag (here `4.8.0-1`) as part of the pipeline version. See [Sequencing pipelines](../07-genomics/00-sequencing-pipelines.md).

## Worked example 2: a self-hosted NIM and the PHI boundary

The architecturally significant piece for an SA is **NIM**: you run the model container in your own VPC or data centre and call it on a local address.

```bash
export NIM_LLM_IMAGE=nvcr.io/nim/meta/llama-3.1-8b-instruct:2.1.8

docker run --gpus=all \
  -e NIM_SERVED_MODEL_NAME="meta/llama-3.1-8b-instruct" \
  -v "$LOCAL_NIM_CACHE:/opt/nim/.cache" \
  -p 8000:8000 \
  ${NIM_LLM_IMAGE}
# add -e NGC_API_KEY=$NGC_API_KEY for production-branch images, which need an NGC key

curl -s http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "meta/llama-3.1-8b-instruct",
       "messages": [{"role": "user", "content": "Summarise: synthetic note text here"}]}'
```

```mermaid
flowchart LR
  PHI["Clinical text (PHI)"] --> NIM["NIM container<br/>in your VPC or data centre"]
  NIM --> Result["Inference result"]
  NGC["NGC registry"] -.->|"image and model pull at deploy time"| NIM
```

Walk the boundary carefully, because "PHI never leaves" is a property of how you deploy, not of the product:

- **At inference time** the prompt goes to a container you operate. No third party receives it, so the inference call itself does not create a new business associate or a cross-border transfer. See [HIPAA](../03-compliance/00-hipaa.md).
- **At deploy time** the container image and model weights are pulled from NVIDIA's registry. That flow carries no PHI, but it is an outbound dependency. For isolated environments NVIDIA documents an air-gap deployment in which you transfer the image and model cache yourself.
- **A hosted trial endpoint is a different thing.** If you prototype against any vendor-hosted model API, you are back to sending data to a third party. Only the self-hosted container has the in-boundary property. Prototype with synthetic text.
- **Logs and caches are yours to secure.** Prompts can appear in application logs, reverse-proxy logs and tracing systems you add around the container. Those stores now hold PHI.

**What you take on by self-hosting.** GPU capacity planning; patching and CVE handling for the container (the free NIM images are not covered by enterprise support; the maintained production branches need a subscription); model licence compliance for each model you serve; and your own evaluation and monitoring, since no vendor is operating the model for you. Compare this honestly with a hyperscaler model service under a BAA, which trades some boundary control for much less operations. See [The GenAI application stack](../06-ai-ml/10-genai-app-stack.md).

## Failure modes and trade-offs

- **Idle GPUs.** Owned GPUs that run four hours a day are expensive per sample; cloud GPUs that cannot be obtained at 2 a.m. break an SLA. Model utilisation before choosing.
- **Speed without revalidation.** A faster pipeline that has not been validated cannot be used for clinical reporting.
- **Model licences.** Each NIM carries the licence of its model. "Self-hosted" does not mean "unrestricted".
- **Framework is not clearance.** MONAI and MONAI Deploy help you build and package an imaging model. They do not make it a cleared medical device. See [FDA and SaMD](../06-ai-ml/05-fda-samd.md).
- **Version pinning.** Container tags move quickly (Parabricks 4.8, NIM 2.1 at the time of writing). Pin tags and record them with results.
- **Shared-GPU assumptions.** MIG partitioning, common on shared Kubernetes clusters, is not supported by Parabricks.

## When to reach for the NVIDIA stack

- **Genomics at scale or under a turnaround SLA**: Parabricks on your own or rented GPUs. Compare with the managed alternative in [AWS HealthOmics](../07-genomics/01-healthomics.md).
- **Medical imaging AI**: MONAI as the framework for training and packaging imaging models.
- **Drug discovery and computational biology**: BioNeMo.
- **Medical-device and real-time edge AI**: Holoscan.
- **Self-hosted generative AI over PHI**: NIM, when residency or policy rules out a hosted model API and you can staff the operations.

## Lab

There is no dedicated repository for this chapter (an earlier edition linked one that does not exist). Use these self-contained exercises.

1. **Desk sizing (no GPU needed).** A laboratory wants to process 40 whole genomes a day on its own hardware. Using the requirements table, specify a four-GPU node (GPUs, RAM, threads). Using your own measured or assumed minutes per genome, compute how many nodes are needed and what utilisation results. State which number you would measure first.
2. **With one GPU host.** Follow NVIDIA's FQ2BAM tutorial, then repeat the run with a different container tag and compare the outputs. Record both tags.
3. **Pipeline context.** Run the public [`nf-core/rnaseq`](https://github.com/nf-core/rnaseq) pipeline with its `test` profile on CPU to see the workflow structure that a GPU-accelerated step would slot into.
4. **Boundary review.** For the NIM example, list every network flow at deploy time and at inference time and mark which could carry PHI. Add the logs you would need to protect.

Success criterion: a node specification that meets the published requirements, and a data-flow list for the NIM deployment in which every PHI-bearing store is named.

## Design guidance

- Treat NVIDIA software as a layer on your chosen cloud or on-premises platform, and state where each GPU workload runs and why.
- Size CPU RAM and threads with the GPUs; check MIG and vGPU constraints on shared clusters.
- Pin container tags and include them in the validated pipeline version.
- Choose self-hosted NIM for boundary reasons only when you can also staff patching, evaluation and monitoring; otherwise compare with a hosted model service under a BAA.
- Use the production (NIM Certified) branches with a support subscription for clinical or regulated workloads.
- Keep prompts and outputs out of general-purpose logs, or classify those logs as PHI stores.

## Check yourself

1. Why is NVIDIA described as a layer you compose with AWS, Azure and Google Cloud, not an alternative to them?
2. What has happened to the "Clara" umbrella brand, and where does the name still appear?
3. A four-GPU Parabricks node is specified with 64 GB of RAM. What is wrong, and what does the documentation require?
4. A clinical team wants generative AI over patient notes but cannot send PHI to an external API. Which component addresses this, and which two flows at deploy time must you still account for?
5. Name three responsibilities you take on by self-hosting a model that a hosted model service would carry.
6. Why is NVIDIA's "under 10 minutes" figure not a number you can put in an SLA without measurement?

## Further reading

- [NVIDIA AI platforms for healthcare and life sciences](https://www.nvidia.com/en-us/industries/healthcare-life-sciences/)
- [About Parabricks](https://docs.nvidia.com/clara/parabricks/about-parabricks), [installation requirements](https://docs.nvidia.com/clara/parabricks/v4.8.0/get-started/installation-requirements.md) and [deepvariant_germline](https://docs.nvidia.com/clara/parabricks/v4.8.0/tool-reference/tools/deepvariant_germline.md)
- [NVIDIA NIM for LLMs: overview](https://docs.nvidia.com/nim/large-language-models/about-nim-llm/overview), [NIM offerings](https://docs.nvidia.com/nim/large-language-models/2.1.8/about-nim-llm/nim-offerings.md) and [air-gap deployment](https://docs.nvidia.com/nim/large-language-models/2.1.8/deployment/air-gap-deployment.md)
- [MONAI (GitHub)](https://github.com/Project-MONAI/MONAI) and [MONAI Deploy (GitHub)](https://github.com/Project-MONAI/monai-deploy)
- [Holoscan SDK overview](https://docs.nvidia.com/holoscan/sdk-user-guide/introduction/overview)
- [BioNeMo Framework documentation](https://docs.nvidia.com/bionemo-framework/latest/)
- [Isaac for Healthcare](https://developer.nvidia.com/isaac/healthcare)
- [NVIDIA AI Enterprise documentation](https://docs.nvidia.com/ai-enterprise/)
