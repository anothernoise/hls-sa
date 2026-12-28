# Data mesh in HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain Zhamak Dehghani's four data-mesh principles and what each one decentralizes.
- Apply each principle to the domains of a health or biotech organization.
- Describe a data product with a machine-readable descriptor, and separate global policy from domain decisions.
- Decide when a mesh fits, and explain why federated computational governance decides whether it is safe.

## From a central data lake to a mesh

As an organization grows, one central data team running one
[lakehouse](./00-lakehouse-vs-warehouse.md) becomes a bottleneck. That team cannot understand the
semantics of every domain (a genomics assay, a trial protocol, a claims feed), and everyone waits
in its queue. **Data mesh**, introduced by Zhamak Dehghani in 2019, is the response: move data
ownership to the domains that understand the data, and keep a shared platform and global
governance so that the result stays interoperable and compliant. It is an organizational and
architectural approach, not a product, and it sits inside the wider
[data strategy](./04-data-strategy.md).

## The four principles (Dehghani)

```mermaid
flowchart TB
  P1["1. Domain ownership"] --> Mesh["Data mesh"]
  P2["2. Data as a product"] --> Mesh
  P3["3. Self-serve data platform"] --> Mesh
  P4["4. Federated computational<br/>governance"] --> Mesh
```

## Each principle, applied to HLS

### 1. Domain-oriented ownership

The team that produces and understands the data owns it as a published asset. Typical domains:

- **Discovery and research**: assays, screening, multi-omics.
- **Translational and genomics**: sequencing, variants.
- **Clinical and trials**: data capture systems, EHR extracts, lab results.
- **Real-world and commercial**: claims, linked real-world data, market data.
- **Manufacturing and quality**: batch and GxP records.

A genomics team that owns the [variant data product](../07-genomics/02-variant-stores.md) brings
interpretation expertise that a central team reading VCF files does not have.

### 2. Data as a product

A domain publishes **data products**, not raw tables. A product has an owner, a documented
interface, a [data contract](./03-governance-contracts.md), service levels and a catalog entry.
Examples: an OMOP cohort product, an annotated tumor-variant cohort, a trial outcomes product, a
tokenized real-world linkage product.

### 3. Self-serve data platform

Domains cannot each build infrastructure. A platform team provides the paved road: storage and
compute, the catalog and policy layer
([Unity Catalog](../04-cloud-platforms/04-databricks.md) or
[Snowflake Horizon](../04-cloud-platforms/05-snowflake.md)), pipeline templates, CI/CD, and
monitoring. Domains ship products on it. The compliance controls are part of the road, so a
domain that uses the platform inherits them.

### 4. Federated computational governance

A federated group, with representatives of the domains, the platform, and privacy, security and
quality functions, sets the global rules. Dehghani's description includes regulatory requirements
among them. **Computational** is the important word: the rules are written as policy-as-code and
enforced automatically by the platform on every product.

> **Decentralize ownership, never decentralize compliance.** A mesh in which each domain sets its
> own PHI rules is a breach waiting to happen. See
> [governance and data contracts](./03-governance-contracts.md) and
> [security review](../10-sa-craft/02-security-review.md).

### Global or domain-owned?

| Decision | Global (federated group, enforced by the platform) | Domain (product owner) |
| --- | --- | --- |
| PHI classification scheme and masking rules | Yes | Applies the tags to its own columns |
| De-identification standard and who may approve release | Yes | Requests a determination for its product |
| Consent and data-use conditions vocabulary (for example [DUO](../07-genomics/04-genomics-data-standards.md)) | Yes | Records the conditions on each dataset |
| Patient, sample and study identifiers | Yes | Uses them as keys |
| Standard models and terminologies at product boundaries | Yes | Chooses internal models freely |
| Data residency and retention classes | Yes | Selects the class that applies |
| Schema, semantics and quality thresholds of a product | No | Yes, in its contract |
| Release cadence and roadmap | No | Yes |
| Audit logging and lineage capture | Yes, automatic | Nothing to do |

If the first column is implemented as a review meeting and not as platform behavior, the mesh is
not ready.

## Worked example: a data product descriptor

Product discipline becomes checkable when the product is described in a file. The Bitol project,
which maintains the Open Data Contract Standard, also publishes the **Open Data Product Standard
(ODPS)**; v1.1.0 is current as of December 2026. A descriptor for a genomics product:

```yaml
apiVersion: v1.1.0
kind: DataProduct
id: 5b1f0c7e-2a44-4d6e-9f0b-8c3d2e1a7b90
name: Annotated tumor variant cohort
version: 1.2.0
status: active
domain: translational-genomics
type: aggregate
team:
  name: translational-genomics
  members:
    - username: variant.product.owner@example.org
      role: owner
description:
  purpose: Somatic variants with annotations, joined to de-identified clinical context.
  limitations: Research use only, under the data-use conditions recorded per sample.
  usage: Query through the governed SQL endpoint. No direct file access.
inputPorts:
  - name: called-variants
    version: v3.0.0
    contractId: 9d2a6f10-0c1b-4e7a-b6a1-3f5e7c9a1d22
  - name: omop-deidentified
    version: v1.3.0
    contractId: 3e8b5c21-94a7-4d0f-8b62-1f7a9c4e6d35   # the de-identified view, not the identified table
outputPorts:
  - name: variant-cohort
    description: One row per sample and variant, with annotation and cohort attributes
    type: tables
    version: v1.2.0
    contractId: c7e1b3a4-58d2-4f6b-a1c9-7e2d4b6f8a13
```

What this gives the platform and the consumer:

- **Input ports** name the upstream contracts, so a breaking change upstream can be traced to the
  products it affects.
- **The output port** points to a data contract that holds the schema, quality rules and service
  levels. Consumers depend on the port and its version. They do not depend on the tables behind it.
- **Global policy can attach automatically.** Neither ODPS nor ODCS enforces anything. The
  platform team builds the job that reads the classification tags in the contract and applies
  masks, row filters, residency and audit, so that each domain does not implement them.
- **CI can check it**: the descriptor is valid, every port has a contract, the owner exists, and
  no output exposes a column tagged as a direct identifier.

## When a data mesh fits (and when not)

| Lean toward a mesh when | Stay centralized when |
| --- | --- |
| Many distinct domains, each with data expertise | One or few domains; a small data team |
| The central team is the delivery bottleneck | The central team keeps up |
| A self-serve platform and policy-as-code already exist | Controls are still applied by hand |
| Compliance can be enforced computationally across domains | Compliance would fragment if decentralized |

Most organizations should start centralized, adopt product discipline, and move toward a mesh as
domains and the platform mature. A mesh answers scale and organizational complexity. It is not a
starting architecture.

**Costs to state openly.** A mesh needs data engineering skills in every domain, a platform team
with a product mindset, and time from domain leaders for governance. Cross-domain questions, such
as a patient journey across clinical, genomic and claims data, need agreed identifiers and usually
a team that owns the combined product.

## Pitfalls

| Pitfall | What it looks like | Countermeasure |
| --- | --- | --- |
| Compliance fragmentation | Each domain interprets PHI and consent rules differently | Global rules as policy-as-code, enforced by the platform |
| Premature adoption | Domains named, no platform, silos with new labels | Build the paved road first; move one willing domain |
| Mesh-washing | Existing silos renamed "domains" with no products or contracts | Require a descriptor, a contract and an owner per product |
| Duplicated infrastructure | Each domain runs its own stack | Platform templates; exceptions need a reason |
| Orphaned cross-domain questions | Nobody owns the linked patient journey | Create an aggregate product with a named owner |
| Identity divergence | Domains use different patient or sample keys | Global identity service ([patient identity](../02-interoperability/13-patient-provider-identity.md)) |

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise.

1. List the domains of an organization you know and one data product each would publish.
2. Write an ODPS descriptor for one product, with at least one input port and one output port.
3. Fill in the "global or domain-owned" table for that organization. Mark every global row that
   is currently enforced by a meeting and not by the platform.
4. Using the fit table, decide whether the organization should adopt a mesh now. Give two reasons.

## Design guidance

1. **Start centralized with product discipline**; adopt a mesh for scale, not for fashion.
2. **Automate the global rules before decentralizing ownership.**
3. **Describe every product in a file**: descriptor, contract, owner, ports.
4. **Standardize at product boundaries** (identifiers, models, terminologies) and leave internals to the domain.
5. **Assign an owner to every cross-domain product.**
6. **Move one domain first** and measure consumer adoption before moving the next.

## Check yourself

1. What does data mesh decentralize, and what does it keep global?
2. Why does the word "computational" matter in the fourth principle for regulated data?
3. In the descriptor, what do input ports and output ports each tell the platform?
4. Give three decisions that are global and two that belong to the domain.
5. Give two signals that an organization should adopt a mesh, and two that it should stay centralized.
6. Who should own a patient-journey product that spans three domains, and why does it need an owner?

## Further reading

- Dehghani, [How to Move Beyond a Monolithic Data Lake to a Distributed Data Mesh](https://martinfowler.com/articles/data-monolith-to-mesh.html) (2019) · [Data Mesh Principles and Logical Architecture](https://martinfowler.com/articles/data-mesh-principles.html)
- [*Data Mesh* (Dehghani, O'Reilly)](https://www.oreilly.com/library/view/data-mesh/9781492092384/) · [datamesh-architecture.com](https://www.datamesh-architecture.com/)
- [Open Data Product Standard](https://bitol-io.github.io/open-data-product-standard/latest/) · [Open Data Contract Standard](https://bitol-io.github.io/open-data-contract-standard/latest/)
- [Data strategy in an HLS/biotech company](./04-data-strategy.md) · [Governance and data contracts](./03-governance-contracts.md)
