# AI with FHIR

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Describe the four main patterns for combining FHIR data with AI and LLMs, and the main risk of each.
- Explain why raw FHIR JSON is a poor prompt format and show a compact, citable rendering.
- Design the write path for AI-generated FHIR: validation, terminology checks, labelling and provenance.
- Keep PHI inside the boundary and the model inside the user's authorization.

## Why FHIR and AI go together

FHIR gives AI a **standardized, queryable source of patient data**: the same resource model across EHRs, with stable identifiers a model's answer can cite. That is what makes an AI feature portable between sites and auditable afterwards. This chapter is the interoperability view: how FHIR data gets into and out of a model. For retrieval engineering and evaluation see [RAG over clinical corpora](../06-ai-ml/02-rag-clinical.md); for tool-calling agents, MCP and their threat model see [AI agents on FHIR](./14-ai-agents-on-fhir.md).

## The four patterns

```mermaid
flowchart TB
  FHIR["FHIR data"] --> P1["1. FHIR-grounded RAG<br/>(retrieve resources, then answer)"]
  FHIR --> P2["2. FHIR to features<br/>(Bulk export, flatten, train)"]
  FHIR --> P3["3. LLM emits FHIR<br/>(text to structured resources)"]
  FHIR --> P4["4. Natural-language query<br/>(question to FHIR search or SQL)"]
```

| Pattern | Typical use | Main risk | Primary control |
| --- | --- | --- | --- |
| 1. FHIR-grounded RAG | Chart summary, question answering over one patient | Missing or stale context; unsupported claims | Retrieve by date and category; require a resource citation per statement |
| 2. FHIR to features | Risk models, cohort analytics | Label leakage, site-specific coding | Flatten with [SQL-on-FHIR](./07-sql-on-fhir.md); validate per site |
| 3. LLM emits FHIR | Ambient documentation, extraction from notes | Invented codes, wrong patient, plausible but invalid resources | Profile validation, terminology lookup, human review before commit |
| 4. Natural-language query | Self-service analytics, clinician search | Wrong query that returns a confident answer | Show the generated query; restrict to read-only, pre-approved views |

1. **FHIR-grounded RAG.** Fetch the relevant slice of a patient's record over the FHIR API, render it compactly and ground the model on it. Stanford's LLMonFHIR is an open demonstration of an app that uses an LLM to explain a patient's own FHIR records.
2. **FHIR to ML features.** Use [Bulk Data export](./01-fhir.md) to pull a cohort, flatten it, and engineer features for prediction models ([clinical predictive modeling](../06-ai-ml/09-clinical-predictive-modeling.md)). The SMART team's Cumulus project applies this at population scale: bulk FHIR export, de-identification and annotation at each site, with aggregate results shared.
3. **LLM emits FHIR.** Extraction and ambient-documentation tools turn conversation or free text into structured resources. An early study converted 3,671 snippets of clinical text into FHIR MedicationStatement resources with an LLM and reported over 90% exact match against human annotation. Good, but it still leaves up to one mismatch in ten, which is why the write path below matters.
4. **Natural-language query over FHIR.** Translate a question into FHIR searches or into SQL over flattened views, run it, and answer from the result.

How well do models do when they must act through a FHIR API instead of reading a prepared prompt? MedAgentBench, a Stanford benchmark with 300 clinician-written tasks over 100 realistic patients in a FHIR-compliant environment, reported a best success rate of about 70% for the strongest model tested in early 2025. Models have moved since, but the lesson holds: measure on FHIR-shaped tasks, not on question-answering benchmarks.

## The hard part: FHIR is a verbose prompt format

FHIR JSON repeats system URLs, nests codings and carries metadata a model does not need. One laboratory Observation makes the point.

Minified, with only the common elements present, it is 862 characters:

```json
{"resourceType":"Observation","id":"obs-17","meta":{"versionId":"3","lastUpdated":"2026-03-04T10:02:11Z","profile":["http://hl7.org/fhir/us/core/StructureDefinition/us-core-observation-lab"]},"status":"final","category":[{"coding":[{"system":"http://terminology.hl7.org/CodeSystem/observation-category","code":"laboratory","display":"Laboratory"}]}],"code":{"coding":[{"system":"http://loinc.org","code":"4548-4","display":"Hemoglobin A1c/Hemoglobin.total in Blood"}],"text":"HbA1c"},"subject":{"reference":"Patient/p-42"},"effectiveDateTime":"2026-03-04T09:15:00Z","valueQuantity":{"value":7.2,"unit":"%","system":"http://unitsofmeasure.org","code":"%"},"interpretation":[{"coding":[{"system":"http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation","code":"H"}]}],"referenceRange":[{"low":{"value":4.0,"unit":"%"},"high":{"value":5.6,"unit":"%"}}]}
```

Rendered for the prompt, it is 85 characters and loses nothing the model needs:

```
[Observation/obs-17] 2026-03-04 HbA1c (LOINC 4548-4): 7.2 % (H; ref 4.0-5.6 %), final
```

That is a ten-fold reduction for this resource. A patient with a few thousand observations cannot be prompted as raw JSON at all, and even when it fits, long prompts cost more and bury the relevant facts. The mitigations, in order of value:

- **Retrieve, do not dump.** Use FHIR search to select by patient, category, code and date (`Observation?patient=p-42&category=laboratory&date=ge2026-01-01`), not `$everything`.
- **Render compactly and keep the reference.** The bracketed `Observation/obs-17` is what lets the answer cite its source and lets the application verify the citation exists.
- **Flatten for breadth.** For trends and counts, give the model rows from a [ViewDefinition](./07-sql-on-fhir.md), or better, let a tool compute the aggregate and return only the result.
- **Summarize hierarchically.** Pre-summarize old encounters; keep recent data verbatim; allow drill-down on demand.
- **Preserve negation and status.** Drop `entered-in-error` resources before rendering, and render `verificationStatus` (refuted, unconfirmed) and `status` (cancelled, not-done) explicitly, or the model will read a ruled-out diagnosis as a diagnosis.

## The write path: when a model produces FHIR

A model can produce JSON that parses, looks clinical and is wrong. Treat generated resources as untrusted input and run a fixed pipeline before anything reaches the record.

```mermaid
flowchart LR
  Gen["LLM output<br/>(candidate resource)"] --> Val["Validate against profile"]
  Val --> Term["Check codes against<br/>a terminology server"]
  Term --> Ref["Resolve references<br/>(patient, encounter)"]
  Ref --> Rev["Clinician review"]
  Rev --> Write["Write resource<br/>with AI label and Provenance"]
  Val -->|"errors"| Fix["Return errors to model<br/>or reject"]
  Term -->|"unknown code"| Fix
```

1. **Structure.** Call `$validate` with the target [profile](./06-fhir-profiles-us-ca.md), for example `POST [base]/Observation/$validate?profile=http://hl7.org/fhir/us/core/StructureDefinition/us-core-observation-lab`. Feed the OperationOutcome back for one or two repair attempts, then stop.
2. **Terminology.** Models invent codes that look real. Confirm every code exists and means what the display says with a [terminology server](./03-terminologies.md) (`CodeSystem/$validate-code`). Better still, have the model emit text and let a lookup assign the code.
3. **References.** The subject must be the patient in context, taken from the session, never from model output.
4. **Review.** A clinician accepts, edits or rejects. Record which.
5. **Label and provenance.** HL7's **AI Transparency on FHIR** guide (STU 1, December 2026) requires the security label `AIAST` in `meta.security` on any resource that AI produced or changed, and optionally a Provenance resource, a Device describing the AI system and a DocumentReference holding the model card or prompt:

```json
{
  "resourceType": "Observation",
  "meta": {
    "security": [{
      "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationValue",
      "code": "AIAST",
      "display": "Artificial Intelligence asserted"
    }]
  },
  "status": "preliminary"
}
```

The guide is explicit that consumers must not treat a missing Provenance as proof that no AI was involved; the label is the indicator. Downstream, the label lets analytics exclude or separately weight AI-asserted data, which matters as soon as models are trained on records that other models helped write.

## Keep PHI in-boundary and the model in scope

FHIR data is PHI, so the AI architecture inherits every [HIPAA](../03-compliance/00-hipaa.md) constraint.

- **Where inference runs.** Use a model endpoint covered by a business associate agreement, or self-hosted inference ([NVIDIA NIM](../04-cloud-platforms/07-nvidia.md), for example). Check retention, training-use and region settings for prompts, not only for stored data.
- **Whose authority.** Retrieval must run with the user's token and [SMART scopes](./05-smart-on-fhir.md), so the model sees only what that user may see. A service account that can read everything turns every prompt into a privilege escalation.
- **Sensitive segments.** Honour security labels and consent before rendering; substance-use and behavioral-health data carry extra rules ([behavioral health data](../03-compliance/07-behavioral-health-data.md)).
- **Audit.** Log who asked, which resources were retrieved (by reference and version), the model and prompt version, and what was shown or written. Store references, not copies of PHI, where you can.
- **Untrusted content.** Clinical notes and uploaded documents can contain text that reads as instructions. Chapter 14 walks through that attack.

## Failure modes

- **Stale grounding.** The summary was built from a cache and misses this morning's result. Stamp answers with the retrieval time and the newest resource date.
- **Truncation without notice.** Retrieval caps at the first page of a search Bundle and the model reports "no recent potassium". Follow `next` links or state the limit.
- **Unit and code variety.** The same analyte arrives under several LOINC codes and units across sites; a prompt-level comparison goes wrong quietly. Normalize before rendering.
- **Hallucinated identifiers.** A cited `Observation/obs-99` that does not exist. Verify every cited reference against the retrieved set and drop statements that fail.
- **Feedback loops.** AI-drafted notes become tomorrow's retrieval corpus and training data. The `AIAST` label is the control.
- **Evaluation drift.** A prompt tuned on one EHR's data shape degrades on another's. Keep a per-site regression set.

## Lab

[`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) is a public RAG starter with grounded answers and citations, an offline mode that runs without cloud credentials, evaluation scaffolding and Terraform. It is not FHIR-specific, so the exercise is to make it so:

1. Pull 20 to 50 resources for one synthetic patient from a public test server such as `https://hapi.fhir.org/baseR4` (never real PHI).
2. Write a renderer that turns each Observation, Condition and MedicationRequest into one line with its reference, as in the example above. Measure characters before and after.
3. Put each rendered line into the corpus of the offline lab script in
   [clinical RAG](../06-ai-ml/02-rag-clinical.md), with the resource reference as the document id, ask five
   questions, and check that every statement in each answer cites a reference that exists in your input.
   If you use the starter's `POST /ingest` instead, the text must be in `metadata.text`: a top-level
   `text` field is silently ignored.
4. Ask a model to produce a FHIR Observation from the sentence "HbA1c today was 7.2 percent". Validate it (the test server's `$validate` for base FHIR, or the HL7 validator with US Core as in [chapter 6](./06-fhir-profiles-us-ca.md)), list the errors, and add the `AIAST` label.

## Design guidance

1. **Ground, do not free-generate.** Answer from retrieved resources and say "not found in the record" otherwise.
2. **Render, do not dump.** Compact, reference-bearing lines; aggregates computed by tools.
3. **Run retrieval with the user's authorization**, never a broader service identity.
4. **Never write model output directly.** Validate structure, verify codes, fix the subject from context, get review, label with `AIAST`, record Provenance.
5. **Evaluate on FHIR-shaped tasks per site**, and re-run when the model, prompt or source profile changes.
6. **Decide early whether the feature is clinical decision support** under [FDA rules](../06-ai-ml/05-fda-samd.md); it changes the evidence you must keep.

## Check yourself

1. Why does putting a full FHIR record into a prompt often reduce accuracy, and what are three mitigations?
2. In the rendered Observation line, what is the bracketed reference for?
3. A model emits a MedicationRequest with a plausible RxNorm code. Which checks must it pass before it is written, and in what order?
4. Which label marks a resource as AI-produced, where does it go, and why can you not rely on Provenance alone?
5. Why should retrieval use the user's SMART token and not a service account?
6. Name two ways a FHIR-grounded answer can be wrong even when the model made no reasoning error.

## Further reading

- [HL7 AI Transparency on FHIR](https://hl7.org/fhir/uv/aitransparency/) · [FHIR Provenance](https://hl7.org/fhir/R4/provenance.html) · [`$validate`](https://hl7.org/fhir/R4/resource-operation-validate.html) · [FHIR search](https://hl7.org/fhir/R4/search.html)
- [MedAgentBench: a virtual EHR environment to benchmark medical LLM agents](https://arxiv.org/abs/2501.14654)
- [Enhancing health data interoperability with large language models: a FHIR study](https://arxiv.org/abs/2310.12989)
- [LLMonFHIR (Stanford)](https://github.com/StanfordBDHG/LLMonFHIR) · [Cumulus (SMART Health IT)](https://docs.smarthealthit.org/cumulus/)
- [Bulk Data Access](https://hl7.org/fhir/uv/bulkdata/) · [RAG over clinical corpora](../06-ai-ml/02-rag-clinical.md) · [Agentic AI](../06-ai-ml/03-agentic-ai.md) · [AI agents on FHIR](./14-ai-agents-on-fhir.md)
