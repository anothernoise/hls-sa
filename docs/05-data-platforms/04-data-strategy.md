# Data strategy in an HLS/biotech company

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Frame a data strategy for a health or biotech organization as value, governance, architecture, people and delivery.
- Translate each FAIR principle into a platform feature and a metric you can report.
- Prioritize data products with an explicit scoring table, and choose an architecture style for the organization's shape.
- Recognize the ways data strategies fail, and the architect's part in preventing them.

## Why strategy, not just a platform

In biotech and healthcare, data is the output of expensive experiments, trials and care, and
increasingly the input to AI. Most of it sits in silos: instruments, the LIMS, the EHR, a contract
research organization's systems, claims feeds. A **data strategy** is the plan that turns that
scattered data into a governed, reusable asset tied to business goals. The
[lakehouse](./00-lakehouse-vs-warehouse.md) and [OMOP](./01-omop-on-cloud.md) chapters describe
how to build. Strategy decides what to build, why, and in what order.

```mermaid
flowchart LR
  Vision["1. Vision and value"] --> Gov["2. Governance"]
  Gov --> Arch["3. Architecture"]
  Arch --> People["4. People and<br/>operating model"]
  People --> Value["5. Value delivery"]
  Value --> Vision
```

## A five-part framework

1. **Vision and value.** Name the outcomes: faster target selection, evidence for a regulatory
   submission, fewer avoidable readmissions. Without a value thesis, the strategy becomes a
   platform shopping list. An executive, often a chief data officer, owns it.
2. **Governance.** Quality, lineage, access and compliance as platform features
   ([governance and data contracts](./03-governance-contracts.md)), plus FAIR, plus
   [GxP data integrity](../03-compliance/02-gxp-part11.md) where records support submissions.
3. **Architecture.** A style that matches the organization (below), on standard models such as
   FHIR and OMOP.
4. **People and operating model.** Roles, funding and decision rights. This part decides success
   more often than the technology does.
5. **Value delivery.** Ship data products in increments and measure their use.

## FAIR, made concrete

**FAIR** (Wilkinson et al., 2016) says data and metadata should be Findable, Accessible,
Interoperable and Reusable, with an emphasis on use by machines as well as people. Two points are
often missed. Accessible does not mean open: principle A1.2 expects authentication and
authorization where needed, so access-controlled PHI can be FAIR. And FAIR is about metadata as
much as data: A2 asks that metadata stay available even when the data are gone.

| Principle (abridged) | Platform feature | Metric to report |
| --- | --- | --- |
| **F1, F4**: persistent identifiers; indexed in a searchable resource | Every dataset registered in the catalog with a stable ID | Share of production tables registered with an owner |
| **F2**: rich metadata | Descriptions, classifications and data contracts | Share of columns with a description and a sensitivity tag |
| **A1, A1.2**: retrievable by a standard protocol, with authorization | Standard interfaces (SQL, FHIR API, open table formats) behind policy | Median time from access request to grant |
| **I1, I2**: shared, formal vocabularies | OMOP, FHIR profiles, standard [terminologies](../02-interoperability/03-terminologies.md) | Share of coded values mapped to a standard concept |
| **I3**: links to other data | Shared keys: patient identity, sample ID, study ID | Share of samples linkable to a subject and a consent record |
| **R1.1**: clear usage licence | Consent and data-use terms attached as metadata | Share of datasets with machine-readable use conditions |
| **R1.2**: provenance | [Lineage and provenance](./07-data-lineage-provenance.md) captured by the platform | Share of gold tables with lineage back to a raw source |

A strategy that reports these numbers each quarter is being executed. One that only names the
principles is not.

## Choosing a data-architecture style

| Style | Idea | Fits when | Main risk |
| --- | --- | --- | --- |
| **Central lakehouse** | One governed platform with medallion layers | Most organizations; the default | The central team becomes a queue |
| **Data mesh** | Domains own data products on a shared platform with federated governance ([Data mesh](./05-data-mesh.md)) | Large organizations with strong domains and a mature platform | Compliance fragments if governance is not automated |
| **Data fabric** | A metadata and virtualization layer over many sources | Legacy systems you cannot consolidate yet | Query performance and hidden copies |
| **Data as a product** | Each dataset has an owner, a contract and service levels | A discipline to adopt inside any of the above | Becomes a label if nobody is accountable |

A common path is a central lakehouse with product discipline, moving toward a mesh as domains mature.

## Worked example: choosing the first data products

A mid-size biotech with one marketed product has four candidate data products. Score each from 1
to 5. The scores below are illustrative; the method is the point.

| Candidate | Value to a named decision | Data readiness | Compliance complexity (5 = simple) | Reuse by other teams | Total |
| --- | --- | --- | --- | --- | --- |
| Tokenized claims linked to trial participants, for a post-approval study | 5 | 2 | 2 | 3 | 12 |
| Assay results in one schema with sample and protocol metadata | 4 | 4 | 4 | 5 | 17 |
| OMOP instance from a partner hospital's EHR extract | 4 | 3 | 2 | 4 | 13 |
| Company-wide "customer 360" | 2 | 2 | 3 | 2 | 9 |

Reading the table:

- The assay product goes first (17). It has a named consumer, the data exists, and other teams
  can reuse it.
- The partner-hospital OMOP instance is second (13).
- The tokenized claims product is third (12). It has the highest value but low readiness:
  contracts, consent review and an Expert Determination come first ([RWD and RWE](./02-rwd-rwe.md)).
  Start that paperwork now so it does not delay the build. If the post-approval study has a
  deadline, weight the value column openly and re-total; do not override the table silently.
- "Customer 360" scores lowest because no decision is waiting for it. Drop it.

Then write one page per chosen product: owner, consumers, the decision it serves, its
[data contract](./03-governance-contracts.md), and the measure of adoption.

## People and operating model

| Role | Accountable for |
| --- | --- |
| Executive sponsor or chief data officer | Value thesis, funding, arbitration between domains |
| Data product owner (in the domain) | A product's roadmap, contract, quality and consumers |
| Data steward | Definitions, classification, vocabulary mapping decisions |
| Platform team | The shared platform, templates, automated policy |
| Privacy, security and quality assurance | Global rules; review of new data uses |
| Solution architect | Turning the strategy into a target architecture and a sequence |

Fund the platform as a product with a roadmap. Fund data products through the business case of
the decision they serve.

## Biotech-specific wrinkles

- **Research and commercial data differ** in shape, owner and regulation. The strategy must bridge
  them through shared identifiers. It cannot treat them as one.
- **Instrument and lab data** is high-volume and heterogeneous (see
  [LIS architecture](../08-integration/05-lis-architecture.md)). Capture metadata at the source,
  because it cannot be reconstructed later.
- **GxP data integrity.** Data that supports a submission or batch release must meet ALCOA+ and
  [21 CFR Part 11](../03-compliance/02-gxp-part11.md).
- **External data.** Much value comes from licensed claims, registries and partner data. Licence
  terms, permitted uses and linkage rights are strategy decisions, not procurement details.
- **Build or buy.** Specialist platforms for lab and clinical operations against a general
  lakehouse is a recurring [trade-off](../01-foundations/03-tradeoffs-tco.md). Whatever you buy,
  require export in open formats.

## A maturity ladder

| Level | Looks like | Next step |
| --- | --- | --- |
| 1. Ad hoc | Silos, manual copies, no catalog | One platform, one catalog, one real use case |
| 2. Managed | Central platform, basic access control | Classification, contracts, quality monitoring |
| 3. FAIR | Cataloged, standard-modeled, monitored, reusable | Lineage end to end; product ownership in domains |
| 4. AI-ready | Governed data feeds models and studies with reproducibility | Automate policy; consider a mesh if the central team is the bottleneck |

### Regulatory outlook for AI-ready data (December 2026)

Level 4 carries obligations that are cheaper to design for now:

- **EU AI Act.** High-risk obligations apply from 2 December 2027 (Annex III systems) and 2 August
  2028 (AI in Annex I products such as medical devices), and include data governance for training,
  validation and test data ([EU AI Act](../06-ai-ml/06-eu-ai-act.md)).
- **Medicines.** EMA and FDA published [ten principles of good AI practice](https://www.ema.europa.eu/en/news/ema-fda-set-common-principles-ai-medicine-development-0)
  for the medicines lifecycle in January 2026.
- **European Health Data Space.** Secondary use under permit starts for most data categories in
  March 2029 and extends to genomic data in March 2031
  ([regional compliance](../03-compliance/05-regional-compliance.md)).

## How data strategies fail

| Failure | Symptom | Countermeasure |
| --- | --- | --- |
| Platform first | Two years of building, no consumer | Deliver one data product for one decision in the first quarter |
| No owner in the business | Data products nobody maintains | Product owners sit in the domain and are measured on adoption |
| FAIR as a slogan | Catalog exists, nothing is findable | Report the FAIR metrics above |
| Governance as a committee | Policies in documents, exceptions in practice | Policy as code on the platform |
| Consent and licence ignored | Data that cannot legally be reused | Record use conditions as metadata at ingestion |
| Strategy without sequence | Everything is priority one | Score candidates; publish what is not being done |

## The SA's role

You are rarely the chief data officer. You turn the strategy into an architecture: the platform
style, FAIR and governance encoded as infrastructure-as-code and data contracts, the FHIR and OMOP
backbone, and a delivery sequence in which the first data product ships before the platform is
"finished".

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise.

1. List five candidate data products for an organization you know and score them with the table above.
2. For the winner, write the one-page definition: owner, consumers, decision served, contract and
   adoption measure.
3. Pick three FAIR metrics from this chapter and say how you would compute each from catalog metadata.
4. Place the organization on the maturity ladder and name the single next step.

## Design guidance

1. **Start from decisions**, and name the person who will make each one.
2. **Make FAIR measurable** and report it.
3. **Default to a central lakehouse with product discipline**; move to a mesh for scale reasons only.
4. **Put product owners in the domains** and fund the platform as a product.
5. **Record consent, licence and provenance as metadata at ingestion.**
6. **Sequence openly**: publish the scoring and the list of what waits.

## Check yourself

1. Why is a data strategy more than choosing a lakehouse?
2. Does FAIR require data to be open? Which principle answers that?
3. Give one platform feature and one metric for Findable and for Reusable.
4. In the worked example, why does the highest-value candidate not go first?
5. Name two biotech-specific factors a generic enterprise data strategy would miss.
6. Which failure mode does "one data product for one decision in the first quarter" prevent?

## Further reading

- Wilkinson et al., [The FAIR Guiding Principles for scientific data management and stewardship](https://www.nature.com/articles/sdata201618), Scientific Data 2016
- [GO FAIR: the FAIR principles](https://www.go-fair.org/fair-principles/)
- [Data mesh principles (Zhamak Dehghani)](https://martinfowler.com/articles/data-mesh-principles.html)
- [DAMA-DMBOK](https://www.dama.org/cpages/body-of-knowledge)
- [Data mesh in HLS](./05-data-mesh.md) · [Governance and data contracts](./03-governance-contracts.md)
