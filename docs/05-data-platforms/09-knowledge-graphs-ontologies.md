# Building knowledge graphs & ontologies for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish a terminology, an ontology, a knowledge graph, and a data model — and know which one a problem actually needs.
- Choose between an RDF/OWL stack and a property graph for a given HLS workload.
- Reuse open ontologies and the Biolink Model, and check the licence of each source before sharing a graph.
- Turn a competency question into a query and a validation shape, and follow a build sequence that starts from the questions.

## Four things people conflate

Most failed "knowledge graph" projects start by treating four different artifacts as one. The
book has met each of them already, in separate chapters; this is how they relate.

| Artifact | What it is | HLS example | Where this book covers it |
| --- | --- | --- | --- |
| **Terminology / code system** | Codes with labels and, at most, a simple hierarchy | ICD-10-CM, LOINC, RxNorm | [Clinical terminologies](../02-interoperability/03-terminologies.md) |
| **Ontology** | Formal, machine-interpretable definitions of classes and relations, with logic that supports inference | SNOMED CT, Human Phenotype Ontology, Gene Ontology, DUO | [Genomics data standards](../07-genomics/04-genomics-data-standards.md) (DUO, Phenopackets) |
| **Knowledge graph** | A populated graph of *entities and relationships*, organized by an ontology or schema | Genes, drugs, diseases, pathways and the evidence linking them | This chapter |
| **Data model** | A schema optimized to store or exchange records for one system | OMOP CDM, FHIR resources | [OMOP CDM](../02-interoperability/04-omop-cdm.md), [FHIR](../02-interoperability/01-fhir.md) |

The shortest correct summary: **the ontology is the meaning; the knowledge graph is the data that
uses it.** A data model optimizes storage and exchange; an ontology optimizes *inference*. You can
have an ontology with no graph (a published vocabulary) and a graph with a thin ad hoc schema (a
common and fragile outcome).

```mermaid
flowchart TB
  Term["Terminologies<br/>(codes and labels)"] --> Onto["Ontologies<br/>(formal classes and relations)"]
  Onto --> KG["Knowledge graph<br/>(entities and relationships)"]
  Sources["Source data<br/>(EHR, claims, literature, assays)"] --> KG
  KG --> Apps["Applications<br/>(grounded RAG, CDS, discovery, cohort search)"]
```

## When a graph earns its place — and when it doesn't

**Build one when:**

- Questions are **multi-hop** across sources: *"which approved drugs act on targets in pathways
  implicated in the disease associated with this patient's variant?"* That is a five-way join in
  SQL and a short traversal in a graph.
- You need **inference over a hierarchy** and want the semantics defined once, not per query.
- You are integrating **external knowledge** (public ontologies, curated databases) with internal
  data, joined on shared identifiers.
- You need **explainable provenance**: why does the system believe this link?

**Don't build one when** the questions are single-source reporting or cohort counts. OMOP already
gives you a relational is-a hierarchy: `concept_ancestor` is a precomputed transitive closure.
A graph that re-implements it is cost without capability.

## RDF/OWL versus property graph

Two mature families, solving overlapping problems with different philosophies:

| | RDF / OWL / SPARQL | Property graph |
| --- | --- | --- |
| **Model** | Triples (subject, predicate, object) identified by IRIs; schema in RDFS/OWL | Nodes and edges that carry their own key-value properties |
| **Strength** | Standards-based identifiers, ontology reuse, formal reasoning, linked-data integration | Developer-friendly traversal and graph analytics; intuitive for application models |
| **Query** | SPARQL (W3C) | openCypher, Gremlin, and the ISO standard **GQL** (ISO/IEC 39075:2024) |
| **Validation** | **SHACL** (W3C) shapes; FHIR itself defines its RDF shapes in ShEx | Schema constraints, varying by engine |
| **Best fit in HLS** | Biomedical ontology integration, semantic interoperability, reasoning | Patient-journey analytics, recommendation, network/fraud analysis |

The decision is less ideological than it looks: **if you must reuse and align with public
biomedical ontologies, RDF/OWL gives you the ecosystem; if you are modeling an application's own
domain for traversal and analytics, a property graph is usually faster to build.** They also
coexist — and SQL itself now has a graph-query part (SQL/PGQ, ISO/IEC 9075-16:2023), so graph
queries over relational data are an increasingly standard option rather than a separate database.

**Version note (December 2026).** Build on the published Recommendations: RDF 1.1, SPARQL 1.1,
OWL 2 and SHACL (2017). RDF 1.2 is a W3C Candidate Recommendation Draft and SHACL 1.2 is a Working
Draft, so treat their new features as not yet stable.

**FHIR and RDF.** FHIR defines a Turtle (RDF) serialization (`application/fhir+turtle`), so FHIR
resources can enter an RDF graph without bespoke mapping. FHIR's RDF spec validates with **ShEx**
rather than SHACL — a detail worth knowing before you plan your validation tooling.

## The ontologies you should reuse instead of inventing

The most valuable rule in ontology work is **reuse before you build**. Check the licence of each
source before you design around it, because the licence decides who may receive the graph.

**Open ontologies in the OBO Foundry.** The OBO Foundry is a community registry whose principles
include open use, a common format and a shared identifier space.

| Ontology | Covers | Licence in the OBO registry |
| --- | --- | --- |
| **Human Phenotype Ontology (HPO)** | Phenotypic abnormalities; used by GA4GH [Phenopackets](../07-genomics/04-genomics-data-standards.md) | HPO's own licence terms |
| **Gene Ontology (GO)** | Gene and gene-product function | CC BY 4.0 |
| **Mondo** | Diseases, harmonized across sources | CC BY 4.0 |
| **ChEBI** | Chemical entities | CC BY 4.0 |
| **Uberon** | Anatomy across species | CC BY 3.0 |

**Licence-restricted clinical resources. These are not OBO Foundry ontologies.**

- **SNOMED CT** covers clinical findings and procedures, and its description-logic definitions are
  what make subsumption meaningful. It is owned by SNOMED International and used under its
  Affiliate licence. Use is free in member territories, including the United States, and fees may
  apply elsewhere.
- **UMLS Metathesaurus** maps many vocabularies onto shared concepts and is the practical glue
  when sources use different code systems (see
  [terminologies](../02-interoperability/03-terminologies.md)). The licence is free of charge but
  is issued to individuals, and some source vocabularies inside it carry their own restrictions.

The consequence: a reference graph built only from open OBO ontologies can be published. Once it
contains SNOMED CT or UMLS content, redistribution is governed by those licences, so keep that
content in a separable layer.

**A shared schema: the Biolink Model.** Reusing ontologies gives you classes; you still need a
schema for the graph itself. The **Biolink Model** is an open, high-level data model that
standardizes entity types (gene, disease, chemical, phenotype) and the associations between them
in biological knowledge graphs, including how the source of each edge is recorded. The **Monarch
Initiative** publishes an open knowledge graph of genes, phenotypes and diseases across species
built on these ontologies. Start a reference graph from Biolink categories and predicates and
exchange it in KGX, the node-and-edge format that Biolink defines. Do not invent edge types.

An ontology you invent that overlaps these is one no outside tool can interoperate with. Extend
theirs with local classes; do not fork.

## A build sequence

```mermaid
flowchart LR
  Q["1. Competency<br/>questions"] --> O["2. Reuse and extend<br/>ontologies"]
  O --> M["3. Map sources<br/>to the graph"]
  M --> E["4. Resolve entities,<br/>normalize concepts"]
  E --> V["5. Load and validate<br/>(shapes)"]
  V --> R["6. Reason<br/>(materialize or query time)"]
  R --> S["7. Serve<br/>(API, hybrid with vectors)"]
  S -.->|"new questions"| Q
```

1. **Write the competency questions first.** A dozen concrete questions the graph must answer.
   They define scope, show which ontologies you need, and become the acceptance tests.
2. **Reuse and extend ontologies.** Add only the classes that are yours, under stable, owned IRIs.
3. **Map sources to the graph.** For relational sources, a declarative mapping (R2RML or RML) is
   reviewable in a way hand-written ETL is not. For FHIR, use the RDF serialization or flatten
   with [SQL-on-FHIR](../02-interoperability/07-sql-on-fhir.md) first. Build from the
   [lakehouse](./08-building-health-lakehouse.md) silver layer so the graph is reproducible.
4. **Resolve entities and normalize concepts.** The same drug arrives as an RxNorm code, a brand
   name and a free-text mention; the same patient as three record numbers. Normalize concepts
   through a terminology service and match people with the
   [identity-matching](../02-interoperability/13-patient-provider-identity.md) discipline.
5. **Load and validate against shapes.** SHACL (or ShEx for FHIR-shaped data) rejects invalid
   nodes at load time. It is the graph's [data contract](./03-governance-contracts.md).
6. **Decide where reasoning happens.** Materialize inferred triples at load time (fast queries,
   more storage, re-run when the ontology changes) or reason at query time (current, slower).
7. **Serve it** through a query endpoint, often combined with vector search.

## Worked example: from competency question to query and shape

Competency question: *which trials enrolled a participant with myocardial infarction or any more
specific form of it?* In an RDF graph that reuses HPO (`HP:0001658`, Myocardial infarction):

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX obo:  <http://purl.obolibrary.org/obo/>
PREFIX ex:   <https://example.org/kg/>

SELECT DISTINCT ?trial WHERE {
  ?phenotype rdfs:subClassOf* obo:HP_0001658 .
  ?participant ex:hasPhenotype ?phenotype ;
               ex:enrolledIn   ?trial .
}
```

The property path `rdfs:subClassOf*` walks the asserted is-a links. Subsumption that follows only
from logical definitions needs a reasoner, or a release that has been classified in advance.

The shape that guards the load (SHACL, in Turtle):

```turtle
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix ex: <https://example.org/kg/> .

ex:ParticipantShape a sh:NodeShape ;
  sh:targetClass ex:Participant ;
  sh:property [ sh:path ex:enrolledIn ; sh:class ex:Trial ; sh:minCount 1 ] ;
  sh:property [ sh:path ex:hasPhenotype ; sh:nodeKind sh:IRI ;
                sh:pattern "^http://purl.obolibrary.org/obo/HP_[0-9]{7}$" ] .
```

A participant with no trial, or with a phenotype that is free text and not an HPO IRI, fails
validation at load time. Now the test for whether you need a graph at all. If the question were
only "which patients have myocardial infarction or a descendant", OMOP answers it with one join:

```sql
SELECT DISTINCT co.person_id
FROM condition_occurrence co
JOIN concept_ancestor ca ON ca.descendant_concept_id = co.condition_concept_id
WHERE ca.ancestor_concept_id = 4329847;   -- Myocardial infarction
```

The graph earns its place when the question continues across sources: the genes associated with
that phenotype, the drugs that act on them, the trials that test those drugs.

## Where to run it

| Option | Model | Notes |
| --- | --- | --- |
| **Amazon Neptune** | RDF (SPARQL) and property graph (Gremlin, openCypher) | One managed service covering both families |
| **Neo4j** | Property graph (Cypher) | Widely used; managed offerings on the major clouds |
| **Google Cloud Spanner Graph** | Property graph via ISO GQL and SQL/PGQ | Graph queries over a relational, globally distributed store |
| **Graph in Microsoft Fabric** | Labeled property graph, queried with ISO GQL | Graph analytics over data in OneLake; check [region availability](https://learn.microsoft.com/en-us/fabric/graph/overview) |
| **Azure Cosmos DB for Apache Gremlin** | Property graph (Gremlin) | Operational graphs; Microsoft [points](https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/overview) analytical graph and Gremlin-migration users to Graph in Microsoft Fabric |
| **Triple stores** (GraphDB, Stardog, Virtuoso, Apache Jena) | RDF / OWL / SPARQL, reasoning | Choose when OWL reasoning and ontology tooling are central |

Confirm current feature support before committing. **Keep the ontology and mappings in open
standards (OWL, RDF, SHACL, R2RML) even if the store is proprietary**: the store is replaceable
and the semantics are the asset (see [portability](../04-cloud-platforms/08-portability-lock-in.md)).

## Patient data and the knowledge graph: separate them

A *reference* knowledge graph (genes, drugs, diseases, public evidence) holds no PHI and can be
shared as far as the licences of its sources allow. A *patient* graph is PHI and inherits
everything from [HIPAA](../03-compliance/00-hipaa.md) and
[consent](../03-compliance/09-consent-management-architecture.md). **Keep them as separate graphs
and join at query time.** Mixing them makes the whole graph PHI, and per-triple authorization is
hard to get right. Record which source, version and curator asserted each fact, using named graphs
or edge properties (see [data lineage and provenance](./07-data-lineage-provenance.md)).

## Knowledge graphs and LLMs

- **Graph-grounded retrieval.** A multi-hop traversal returns structured, attributable facts,
  which helps with relationship questions that plain [RAG](../06-ai-ml/02-rag-clinical.md) handles
  poorly. It improves grounding and does not remove confabulation, so the
  [GenAI application stack](../06-ai-ml/10-genai-app-stack.md) controls still apply.
- **LLM-assisted construction.** Models can propose entities and relations from text, but an
  extraction error becomes a false fact that later reasoning treats as true. Keep human curation
  and record extraction confidence and provenance.
- **Ontologies as guardrails.** A formal ontology constrains what an agent may assert or call
  (see [agentic AI](../06-ai-ml/03-agentic-ai.md)).

## Common failure modes

- **No competency questions**: modeling with no definition of done.
- **Reinvented ontologies** that nothing else can interoperate with.
- **Unstable identifiers**: IRIs that change between loads break every downstream link.
- **The hairball**: no entity resolution, so one real thing is many disconnected nodes.
- **Unowned curation**: errors propagate along edges, so a graph decays faster than a table.
- **Licence discovered late**: restricted content is mixed into a graph that was meant to be shared.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise.

1. Write five competency questions for a rare-disease use case. Mark which need more than one
   source, and which OMOP's `concept_ancestor` already answers.
2. Download the HPO release from `http://purl.obolibrary.org/obo/hp.owl` and load it with an RDF
   library such as RDFLib or Apache Jena. Read the licence terms first.
3. Add ten synthetic participants, two of them deliberately invalid. Give every participant and
   trial an `rdf:type` (`a` in Turtle). `sh:targetClass` selects only typed participants, so
   untyped data passes without being checked, and `sh:class` fails for an untyped trial.

   ```turtle
   @prefix ex:  <https://example.org/kg/> .
   @prefix obo: <http://purl.obolibrary.org/obo/> .

   ex:trial1 a ex:Trial .

   ex:p01 a ex:Participant ;              # valid
     ex:hasPhenotype obo:HP_0001658 ;
     ex:enrolledIn ex:trial1 .

   ex:p09 a ex:Participant ;              # invalid: no trial
     ex:hasPhenotype obo:HP_0001658 .

   ex:p10 a ex:Participant ;              # invalid: free text, not an HPO IRI
     ex:hasPhenotype "heart attack" ;
     ex:enrolledIn ex:trial1 .
   ```

   Run the SPARQL query above and check the result by hand.
4. Validate the data against the shape with a SHACL engine and confirm that both invalid
   participants are reported.
5. List every source you would add to answer your multi-source questions, with its licence, and
   say whether the resulting reference graph could be shared with an external partner.

## Design guidance

1. **Start from competency questions**, and keep them as the regression suite.
2. **Reuse open OBO Foundry ontologies and the Biolink Model**; extend, don't fork. Keep
   licence-restricted content (SNOMED CT, UMLS) in a separable layer.
3. **Separate the reference graph from the patient graph** and join at query time.
4. **Validate with shapes at load time** — the graph's data contract.
5. **Store semantics in open standards**, so the graph engine remains replaceable.
6. **Treat LLM-extracted triples as untrusted** until curated, with provenance recorded.

## Check yourself

1. A colleague says "we need an ontology" and means a list of ICD-10 codes with labels. Which of the
   four artifacts is that, and what would make it an ontology?
2. A cohort question needs "all patients with any descendant of diabetes mellitus." Does that
   justify a knowledge graph in an OMOP environment? What already answers it?
3. Why keep a reference knowledge graph and a patient graph separate rather than loading patient
   facts into one shared graph?
4. Which of HPO, GO, Mondo, SNOMED CT and UMLS are OBO Foundry ontologies, and how do the licences of
   the others limit sharing of a reference graph?
5. What do the Biolink Model and KGX each give you when you start a reference graph?
6. In the worked example, what does `rdfs:subClassOf*` not find without a reasoner, and what does
   the SHACL shape reject?

## Further reading

- [OBO Foundry](https://obofoundry.org/) · [Human Phenotype Ontology](https://hpo.jax.org/) · [Gene Ontology](https://geneontology.org/)
- [Biolink Model](https://biolink.github.io/biolink-model/) · [Monarch Initiative](https://monarchinitiative.org/) · Putman et al., [The Monarch Initiative in 2024](https://doi.org/10.1093/nar/gkad1082), Nucleic Acids Res 2024
- [UMLS](https://www.nlm.nih.gov/research/umls/index.html) and [how to license it](https://www.nlm.nih.gov/databases/umls.html) · [SNOMED International](https://www.snomed.org/) · [SNOMED CT licensing (NLM)](https://www.nlm.nih.gov/healthit/snomedct/snomed_licensing.html)
- [W3C SPARQL 1.1](https://www.w3.org/TR/sparql11-overview/) · [W3C SHACL](https://www.w3.org/TR/shacl/) · [W3C OWL 2](https://www.w3.org/TR/owl2-overview/)
- [FHIR RDF (Turtle) and ShEx](https://hl7.org/fhir/rdf.html) · [ISO/IEC 39075 GQL (JTC 1 overview)](https://www.jtc1info.org/wp-content/uploads/2024/04/2024-Article-39075-Database-Language-GQL.docx.pdf)
- [Clinical terminologies](../02-interoperability/03-terminologies.md) · [OMOP CDM](../02-interoperability/04-omop-cdm.md) · [RAG over clinical corpora](../06-ai-ml/02-rag-clinical.md)
