# Clinical NLP

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain what clinical NLP extracts and why unstructured notes matter.
- Lay out an extraction pipeline stage by stage, from note to coded, provenance-tracked output.
- Choose between managed clinical-NLP services, open-source frameworks and LLM-based extraction, knowing which managed services still exist.
- Evaluate an extraction system against a gold standard, including negation and other assertion attributes.
- Design the pipeline under PHI constraints.

## Why clinical NLP

Most clinical information lives in **unstructured text**: progress notes, discharge summaries, radiology and pathology reports. Structured fields capture a fraction of what the clinician knew. Clinical NLP turns free text into structured, coded data: diagnoses, medications, procedures, anatomy, severity, and the context around each mention (negated, historical, about a family member).

The output feeds analytics, [OMOP](../02-interoperability/04-omop-cdm.md) population, cohort selection, registry abstraction, coding support and real-world evidence. It supplies facts that were never in the structured record: smoking history, ejection fraction, tumour stage, the reason a drug was stopped.

```mermaid
flowchart TB
  Note["Clinical note (free text)"] --> Pre["Section detection,<br/>sentence splitting"]
  Pre --> NER["Entity recognition:<br/>conditions, drugs, tests"]
  NER --> Assert["Assertion: negated, uncertain,<br/>historical, family"]
  Assert --> Link["Normalization to SNOMED CT,<br/>RxNorm, LOINC, ICD-10-CM"]
  Link --> Out["Coded output with provenance<br/>(OMOP NOTE_NLP or FHIR)"]
  Out --> QA["Sampled human review<br/>and metrics"]
```

## What makes it hard

- **Negation and uncertainty.** "No chest pain" and "cannot rule out pneumonia" invert or weaken meaning. Keyword matching turns both into diagnoses.
- **Experiencer and time.** "Mother had breast cancer" and "s/p appendectomy 2015" are true statements that are not current problems of the patient.
- **Abbreviations.** "MS" is multiple sclerosis, mitral stenosis or morphine sulfate depending on context.
- **Document structure.** The same phrase means different things under *Family history*, *Assessment* and *Plan*. Templates and copy-forward text repeat stale statements across notes, which inflates counts.
- **Terminology mapping.** An extracted phrase is only useful once it resolves to a standard concept (see [terminologies](../02-interoperability/03-terminologies.md)).
- **Identifiers in prose.** Notes embed names, dates and places in sentences; scrubbing text is harder than dropping columns (see [De-identification & consent](../03-compliance/04-deidentification-consent.md)).

## The pipeline, stage by stage

1. **Ingest.** Pull notes with their metadata (patient, encounter, author, note type, date) from the EHR as FHIR `DocumentReference` resources or from the warehouse. Keep the original text immutable; every later offset points into it.
2. **Pre-process.** Detect sections and split sentences with a clinical splitter. General-purpose splitters break on "Dr." and on lab values.
3. **Recognize entities.** Find mentions and their type (condition, medication, test, procedure, anatomy).
4. **Assign assertion attributes.** For each mention decide: present, negated or uncertain; patient or someone else; current, past or hypothetical. The rule-based ConText algorithm is the classic method; managed services and LLMs return equivalent attributes. Where the use case needs it, also extract relations and attach them to the mention: drug to dose, route and frequency; finding to anatomy and laterality; test to result.
5. **Normalize.** Link each mention to a concept in SNOMED CT, RxNorm, LOINC or ICD-10-CM, then validate the code against a terminology service. Never trust a code that has not been looked up.
6. **Write with provenance.** Store the concept, the assertion attributes, the character offsets, a text snippet and the name and version of the NLP system. In OMOP this is the `NOTE_NLP` table; in FHIR, a resource plus a `Provenance` that points back to the `DocumentReference`.
7. **Review and measure.** Sample outputs for human review continuously, not only at launch.

## Approaches

| Approach | What you get | When |
| --- | --- | --- |
| **Managed services**: Amazon Comprehend Medical; Text Analytics for health (Azure Language) | Entities, assertion attributes and code linking from one API call, under the cloud provider's BAA | Fast start on standard entity types; no model to run |
| **Open-source frameworks**: spaCy with medspaCy, Apache cTAKES, MedCAT, John Snow Labs (commercial licence) | Full control of rules and models; runs wherever the data is | Custom entities, on-premises data, large batch volumes, non-English text you can write rules for |
| **LLM extraction**: a general model behind a BAA, or a self-hosted open model | Flexible schema, handles unusual phrasing and long-range context, little training data needed | Complex abstraction (staging, reasons for discontinuation), low volumes, or as a second pass on what rules miss |

The managed options, as of December 2026 (see the [cloud platform chapters](../04-cloud-platforms/00-overview-capability-map.md)):

- **Amazon Comprehend Medical** is a HIPAA-eligible service. `DetectEntitiesV2` returns entities with traits such as `NEGATION`, `HYPOTHETICAL`, `PAST_HISTORY` and `PERTAINS_TO_FAMILY`; `InferICD10CM`, `InferRxNorm` and `InferSNOMEDCT` link to codes; `DetectPHI` finds identifiers. It processes English text only.
- **Text Analytics for health**, part of Azure Language in Foundry Tools, performs entity recognition, relation extraction, entity linking to UMLS vocabularies and assertion detection in one call. It accepts English, German, French, Italian, Spanish, Portuguese and Hebrew, can return FHIR-structured output, and is also available as a Docker container for on-premises use. You must hold your own licences for the source vocabularies.
- **Google's Healthcare Natural Language API is gone.** Google deprecated it on 27 May 2025 and its documentation gives a shutdown date of 27 May 2026. Google's stated alternative is a generally available Gemini model on its AI platform, which means Google's answer to clinical extraction is now the LLM approach below.

Both vendors state that their output is no substitute for clinical judgment and should be reviewed by trained professionals before it informs care.

## LLM-based extraction, done properly

An LLM will happily return a plausible list of diagnoses with plausible codes. The engineering work is making its output checkable:

- **Constrain the output to a schema.** Use the provider's structured-output or tool-calling mode with enumerated values for assertion fields, so "possibly present" cannot appear in twenty spellings.
- **Demand evidence.** Require a verbatim quote for every extracted item and verify in code that the quote occurs in the note. An item whose quote is not found is dropped and logged; this is the cheapest hallucination control available.
- **Do not let the model assign codes.** Ask for the mention and its normalized name, then resolve the code with a terminology service or a retrieval step over the vocabulary. Models produce codes that look right and do not exist.
- **Pin the model version** and re-run your evaluation set when it changes; hosted models are retired on the provider's schedule (see [MLOps & model governance](./04-mlops-governance.md)).
- **Control cost and latency.** A full note per call across millions of notes is expensive. A common pattern is rules or a small model first, with the LLM only on sections the first pass flags.

The research case for this approach was made early (Agrawal et al., 2022, in Further reading); what a production system adds is the verification around the model.

**Trade-offs.** Rules and classical models are cheap, fast, deterministic and auditable, and they miss phrasing nobody wrote a rule for. LLMs generalize better and need less annotation, but are slower, costlier, non-deterministic across versions and can fabricate. Many production pipelines are hybrids.

## Worked example: from a sentence to coded rows

Input, from the *Assessment* section of a note:

```text
No evidence of pneumonia. Continue metformin. Mother had atrial fibrillation.
```

The extraction, in the schema the pipeline enforces (offsets count characters from the start of the text):

```json
[
  {"quote": "pneumonia", "start": 15, "end": 24, "type": "condition",
   "certainty": "negated", "experiencer": "patient", "temporality": "current",
   "code": {"system": "http://snomed.info/sct", "code": "233604007", "display": "Pneumonia"}},
  {"quote": "metformin", "start": 35, "end": 44, "type": "medication",
   "certainty": "present", "experiencer": "patient", "temporality": "current",
   "code": {"system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "6809", "display": "metformin"}},
  {"quote": "atrial fibrillation", "start": 57, "end": 76, "type": "condition",
   "certainty": "present", "experiencer": "family", "temporality": "past",
   "code": {"system": "http://snomed.info/sct", "code": "49436004", "display": "Atrial fibrillation"}}
]
```

Written to OMOP `NOTE_NLP`, the three mentions become three rows. The convention for `term_exists` is that negation, a subject other than the patient, a conditional or a rule-out all make it false:

| lexical_variant | note_nlp_concept_id | term_exists | term_temporal | term_modifiers | nlp_system |
| --- | --- | --- | --- | --- | --- |
| pneumonia | standard concept for SNOMED 233604007 | N | | negation=true | notes-nlp 2.3.1 |
| metformin | standard concept for RxNorm 6809 | Y | | | notes-nlp 2.3.1 |
| atrial fibrillation | standard concept for SNOMED 49436004 | N | past | subject=family | notes-nlp 2.3.1 |

A cohort query that forgets `term_exists = 'Y'` would give this patient pneumonia and atrial fibrillation. That single filter is the most common defect in NLP-derived cohorts. In FHIR, write only the asserted-present findings as resources, or carry the negated one as a `Condition` with `verificationStatus` of `refuted`; do not create an active Condition from a family-history mention.

## Evaluating an extraction system

- **Build a gold standard.** Clinically trained annotators label a sample of your own notes following a written guideline. Have two annotators label an overlapping subset and measure their agreement; if humans disagree, the task definition is the problem, not the model.
- **Sample deliberately.** Stratify by note type, specialty, site and author type. A model tuned on discharge summaries degrades on nursing notes and on another hospital's templates.
- **Report per entity type and per assertion attribute**, with precision, recall and F1, and say whether span matching is exact or overlapping. One aggregate number hides the failures that matter.
- **Evaluate the downstream use.** If the purpose is a cohort, measure cohort-level sensitivity and positive predictive value against chart review.
- **Keep measuring.** New templates, a new EHR version or an ambient-scribe rollout change the text. Re-sample on a schedule.

A worked calculation: the gold standard holds 200 condition mentions. The system returns 190, of which 171 are correct. Precision is 171 / 190 = 0.90; recall is 171 / 200 = 0.855; F1 is 0.877. That looks healthy. But suppose 40 of the gold mentions are negated, the system found all 40, and it marked only 30 as negated and the other 10 as present. Ten absent conditions were recorded as present. Report that number on its own line, because in a registry it means ten false diagnoses.

## Ambient documentation changes the input

Notes are increasingly drafted by ambient scribes: an LLM turns the visit audio into a note that the clinician reviews. For NLP this means cleaner structure but a new error source, since the drafting model can omit or invent content before your pipeline sees it. Record whether a note was AI-drafted when that metadata is available, and evaluate on those notes separately. The scribe itself is worked through in [the GenAI app stack](./10-genai-app-stack.md); its effect on clinician workload is in [EHR usability & documentation burden](../08-integration/07-ehr-usability-documentation-burden.md).

## Design under PHI constraints

- **Keep PHI in-boundary.** Use a service covered by your BAA, or self-hosted models (for example on [NVIDIA NIM](../04-cloud-platforms/07-nvidia.md)), so notes never reach an uncovered API. Check where a hosted LLM processes and retains prompts.
- **De-identify for secondary use**, and measure the de-identifier's recall on your own notes; residual identifiers in free text are the usual finding.
- **Human review for clinical use.** Extraction that changes the chart or drives care needs a clinician to confirm it.
- **Store offsets and system version** with every output, so any extracted fact can be traced to its sentence and reproduced.

## Lab

No hosted lab is dedicated to this chapter. [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) is a working retrieval lab that consumes text, and [`hls-lakehouse-rwd`](https://github.com/anothernoise/hls-lakehouse-rwd) is a scaffold (build-out planned). Use this self-contained exercise instead; it needs only Python and synthetic text.

```python
# pip install medspacy
import medspacy
from medspacy.ner import TargetRule

nlp = medspacy.load()
nlp.get_pipe("medspacy_target_matcher").add([
    TargetRule("pneumonia", "PROBLEM"),
    TargetRule("atrial fibrillation", "PROBLEM"),
    TargetRule("metformin", "MEDICATION"),
])
doc = nlp("No evidence of pneumonia. Continue metformin. Mother had atrial fibrillation.")
for ent in doc.ents:
    print(ent.text, ent.label_, ent._.is_negated, ent._.is_family, ent._.is_historical)
```

1. Run it and compare the output with the worked example above.
2. Write ten more synthetic sentences that should defeat it ("pneumonia was ruled out", "denies chest pain or SOB", "if fever recurs, start antibiotics") and record which fail.
3. Hand-label your sentences, then compute precision and recall for entities and, separately, the share of negated mentions correctly flagged.
4. Stretch: send the same sentences to an LLM with a JSON schema and the quote-verification check, and compare errors. For real notes, MIMIC-IV-Note on PhysioNet is de-identified but requires credentialed access and a data use agreement; read its terms before sending any of it to a hosted model.

## Design guidance

1. **Start from the use case and its tolerance for error.** Cohort discovery tolerates noise; anything that writes to the chart does not.
2. **Treat assertion status as a first-class output.** A system that finds mentions but not negation is worse than no system.
3. **Separate extraction from coding**, and validate every code against a terminology service.
4. **Prefer a managed service or rules for standard entities; use an LLM where the schema is complex**, with schema-constrained output and quote verification.
5. **Evaluate on your own notes, by note type**, and re-evaluate when the text or the model changes.
6. **Keep provenance**: offsets, snippet, system and version on every row.

## Check yourself

1. Why is negation detection essential, and what goes wrong in a cohort query without it?
2. Name the seven pipeline stages and say where a terminology service is used.
3. Which managed clinical-NLP services are available as of December 2026, which one was retired, and what did its vendor recommend instead?
4. Give three controls that make LLM-based extraction checkable.
5. In the worked evaluation, why is an F1 of 0.877 not enough to accept the system?
6. How do you keep PHI in-boundary when running NLP over clinical notes?

## Further reading

- [Amazon Comprehend Medical: Detect entities (Version 2)](https://docs.aws.amazon.com/comprehend-medical/latest/dev/textanalysis-entitiesv2.html)
- [Text Analytics for health (Azure Language)](https://learn.microsoft.com/en-us/azure/ai-services/language-service/text-analytics-for-health/overview) · [assertion detection](https://learn.microsoft.com/en-us/azure/ai-services/language-service/text-analytics-for-health/concepts/assertion-detection)
- [Google Cloud Healthcare API deprecations (Healthcare Natural Language API)](https://docs.cloud.google.com/healthcare-api/docs/deprecations)
- [medspaCy](https://github.com/medspacy/medspacy) and [its paper](https://arxiv.org/abs/2106.07799) · [Apache cTAKES](https://ctakes.apache.org/) · [MedCAT](https://github.com/CogStack/MedCAT)
- [OMOP CDM v5.4: NOTE and NOTE_NLP tables](https://ohdsi.github.io/CommonDataModel/cdm54.html)
- [Agrawal et al., "Large language models are few-shot clinical information extractors" (EMNLP 2022)](https://aclanthology.org/2022.emnlp-main.130/)
- [MIMIC-IV-Note: de-identified free-text clinical notes (PhysioNet)](https://physionet.org/content/mimic-iv-note/)
