# Clinical RAG

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Turn "answer questions from our documents" into an intended use, requirements and release gates.
- Lay out the containers of a permission-aware retrieval system and the path of one question.
- Choose a model route when provider terms limit clinical use.
- Size the running cost per question and decide when self-hosting a model could pay off.

## Context and requirements

Clinicians and staff need answers grounded in the institution's guidelines, policies and protocols, and, where authorized, in one patient's chart. How retrieval and evaluation work is covered in [RAG over clinical corpora](../06-ai-ml/02-rag-clinical.md). This chapter is about assembling and running the system.

Write the intended use first. "Find and quote the current fasting policy" and "recommend a dose for this patient" are different products, with different regulatory and contractual positions.

| ID | Requirement | Starting target (adjust with the customer) |
| --- | --- | --- |
| NFR-1 | Every answer cites retrieved passages or says it found nothing | 100%, enforced in code |
| NFR-2 | PHI only in services under a BAA or self-hosted | No exceptions |
| NFR-3 | Retrieval obeys the caller's record permissions | Zero cross-patient results on adversarial tests |
| NFR-4 | Quality gates before each release | Recall at 8 ≥ 0.90; citation precision ≥ 0.95; groundedness ≥ 0.95; abstention on unanswerable cases ≥ 0.90; false refusal on answerable cases ≤ 5% |
| NFR-5 | Latency to a displayed answer | p95 under 8 seconds |
| NFR-6 | Corpus freshness | A retired policy leaves the index within 1 hour |
| NFR-7 | Degraded mode | Search results without generation when the model is down |

A starting p95 budget for NFR-5, to measure and adjust: permission check and retrieval 0.5 s, reranking 0.5 s, generation 4 s, support check 2 s, application and chart reads 0.5 s. That totals 7.5 s. Stage percentiles do not simply add, so test end to end.

## Architecture

```mermaid
flowchart TB
  Src["Sources<br/>policy system, guidelines, EHR"] --> Ing["Ingestion<br/>[parse, chunk, ACL, version]"]
  Ing --> Idx["Knowledge index<br/>[vectors + keywords]"]
  User["Clinician"] --> App["Assistant app<br/>[sign-on, patient context]"]
  App --> Orch["Orchestrator<br/>[retrieve, prompt, verify]"]
  Orch --> Idx
  Orch -->|"scoped FHIR reads"| Chart["Chart data<br/>[FHIR server]"]
  Orch --> Rank["Reranker"]
  Orch --> GW["Model gateway<br/>[routing, quotas, logging]"]
  GW --> LLM["Model endpoint"]
  Orch -.-> Audit["Audit and trace store"]
```

The knowledge index and chart access stay separate: policies are indexed in advance; chart facts are read live under the user's own authorization, or indexed with per-patient access lists if volume requires it. The model gateway is described in [the GenAI app stack](../06-ai-ml/10-genai-app-stack.md).

### Path of one question

```mermaid
sequenceDiagram
  participant U as Clinician
  participant O as Orchestrator
  participant I as Index
  participant M as Model
  participant L as Audit log
  U->>O: Question plus session identity
  O->>I: Search filtered by ACL and status
  I-->>O: Ranked passages
  alt no passage above threshold
    O-->>U: Not found in approved sources
  else passages found
    O->>M: Question plus numbered passages
    M-->>O: Claims, each with citation ids
    O->>O: Verify citations and support
    O-->>U: Answer with sources, or refusal
  end
  O->>L: User, patient, time, question, passage ids, model version, output, block reasons
```

The audit record names the user, the patient in context (empty for corpus-only questions) and the time, and keeps the reason for any blocked answer. Without these, PHI access cannot be attributed, and an [incident lookback](../06-ai-ml/08-ai-risk-mitigation.md) cannot find the affected patients.

## Worked example: the contract between stages

Each chunk carries what filtering and audit need:

```json
{
  "chunk_id": "c31",
  "doc_id": "anticoag-endoscopy",
  "doc_version": "7",
  "status": "current",
  "effective_from": "2026-09-01",
  "heading_path": "Direct oral anticoagulants > Renal impairment",
  "acl": ["role:physician", "role:pharmacist"],
  "patient": null
}
```

Splitting free text into sentences to find uncited ones fails open (a sentence starting with a digit, a lowercase drug name or a bullet slips through), so do not do it. Require structured output, one single-sentence claim per object with its own citation ids, and render the answer only from those objects. Code blocks anything that does not fit. This version checks that citations exist, were retrieved, belong to the right patient and are current. It does **not** check that the passage supports the claim; that needs a second model call or a person. An empty claim list displays as "not found".

```python
import json
import re

# Fails closed: "e.g. " or "i.v. " is also rejected, so tell the model to avoid them
SECOND_SENTENCE = re.compile(r"[.!?](\s+\S|[A-Za-z])")

def check_citations(answer: str, passages: dict[str, dict], patient: str) -> list[str]:
    """Return reasons to block an answer; an empty list means it may be shown.

    Expected: {"claims": [{"text": "one sentence", "cites": ["c31"]}]}
    """
    try:
        data = json.loads(answer)
    except json.JSONDecodeError:
        return ["not valid JSON"]
    if not (isinstance(data, dict) and set(data) == {"claims"}
            and isinstance(data["claims"], list)):
        return ["wrong shape"]
    problems = []
    for claim in data["claims"]:
        if not (isinstance(claim, dict) and set(claim) == {"text", "cites"}
                and isinstance(claim["text"], str) and claim["text"].strip()
                and isinstance(claim["cites"], list)
                and all(isinstance(c, str) for c in claim["cites"])):
            problems.append("malformed claim")
            continue
        text = claim["text"].strip()
        if len(text.splitlines()) > 1 or SECOND_SENTENCE.search(text):
            problems.append(f"not a single sentence: {text}")
        if not claim["cites"]:
            problems.append(f"uncited: {text}")
        for cid in claim["cites"]:
            p = passages.get(cid)
            if p is None:
                problems.append(f"{cid} was not retrieved")
            elif p["patient"] not in (None, patient):
                problems.append(f"{cid} belongs to another patient")
            elif p["status"] != "current":
                problems.append(f"{cid} is {p['status']}")
    return problems
```

## Decision records

**ADR-1: retrieval, not fine-tuning, for institutional knowledge.**
*Context:* documents change monthly and answers must be traceable. *Decision:* RAG. *Alternatives:* fine-tuning; long-context prompting with whole manuals. *Consequences:* answer quality is bounded by retrieval; updating the corpus needs no retraining.

**ADR-2: model route follows intended use and contract.**
*Context:* Google's [service terms](https://cloud.google.com/terms/service-terms) say customers will not use its generative AI services for clinical purposes, as a substitute for professional medical advice, or in a way that needs regulatory clearance; administrative and non-clinical research uses are not restricted. *Decision:* for each use case, record which terms were read and by whom before choosing a model. *Alternatives:* a provider whose terms and BAA cover the use; a self-hosted open model such as [MedGemma](https://developers.google.com/health-ai-developer-foundations/medgemma), under its own terms. *Consequences:* a point-of-care design may not be able to use the platform your data is on; self-hosting moves validation and operation to you.

**ADR-3: verify before display, without token streaming.**
*Context:* streamed text is read before it can be checked. *Decision:* show progress and retrieved sources first, the answer only after checks. *Alternatives:* stream and retract. *Consequences:* slower perceived response; no unverified clinical text on screen.

**ADR-4: enforce permissions inside the search.**
*Context:* NFR-3. *Decision:* filter on identity from the session before ranking. *Alternatives:* filter results afterwards; one index per role. *Consequences:* the index must support filtered search well; permission changes must reach the index quickly.

## Platform choices

| Role | AWS | Azure | Google Cloud |
| --- | --- | --- | --- |
| Index | OpenSearch, Bedrock Knowledge Bases | Azure AI Search | BigQuery vector search, RAG Engine |
| Hosted models | Amazon Bedrock | Microsoft Foundry | Gemini platform (formerly Vertex AI), subject to ADR-2 |
| Self-hosted | SageMaker AI or EKS | AKS | Model Garden or GKE |

Confirm each service against the provider's HIPAA list. Google has withdrawn MedLM and deprecated its healthcare search product ([Google Cloud](../04-cloud-platforms/02-gcp.md)), so build on general components. [NVIDIA NIM](../04-cloud-platforms/07-nvidia.md) is one way to self-host.

## Security and compliance

| Concern | Control | Reference |
| --- | --- | --- |
| PHI in prompts, embeddings, traces | Same access, encryption and retention as the chart | [HIPAA](../03-compliance/00-hipaa.md) |
| Prompt injection through documents | Treat passages as data; no tools with side effects in this system | [Threat modeling](../06-ai-ml/11-ai-security-threat-modeling.md) |
| Is it a medical device? | Test intended use against the clinical decision support criteria | [FDA and SaMD](../06-ai-ml/05-fda-samd.md) |
| EU deployment | Classify under the AI Act and medical device rules | [EU AI Act](../06-ai-ml/06-eu-ai-act.md) |
| Model and corpus change control | Versioned, evaluated, approved releases | [Regulated AI artifacts](../06-ai-ml/07-regulated-ai-artifacts.md) |

## Failure modes and operations

| Failure | Detection | Response |
| --- | --- | --- |
| Model endpoint down or throttled | Error rate, latency | Return ranked passages only (NFR-7) |
| Provider retires the model version | Lifecycle notices | Pin versions; keep the evaluation set ready to qualify a successor |
| Retired policy still retrieved | Scheduled test questions with known current answers | Status filter; alert on ingestion lag |
| Permission sync lags | Reconcile index ACLs with the source | Fail closed for documents with unknown ACLs |
| Quality drifts | Sampled clinician review, refusal and feedback rates | Roll back prompt, index or model |

**Recovery.** The index is derived data. Keep the source corpus, parser version and embedding model version, and measure how long a full rebuild takes at your embedding quota. The audit store is not derived; back it up.

## Cost model

Volumes are **assumptions**: 500 users, 8 questions a day, 22 days, so 88,000 questions a month. Each uses 6,000 input and 500 output tokens to generate, and 5,500 input and 200 output tokens to check support. Prices are Gemini 3.8 Flash [list prices](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing), global endpoint, standard from 1 January 2027: $1.50 per million input tokens, $7.50 per million output. The output price covers reasoning tokens as well as the answer, so the 500 and 200 output tokens are totals that assume very little reasoning; measure actual usage, because reasoning can exceed the visible answer. Used here only as a price point; ADR-2 still applies.

| Line | Calculation | USD per month |
| --- | --- | --- |
| Generation input | 528M tokens × $1.50 | 792 |
| Generation output | 44M × $7.50 | 330 |
| Support check input | 484M × $1.50 | 726 |
| Support check output | 17.6M × $7.50 | 132 |
| **Model subtotal** | about $0.023 per question | **1,980** |

Embedding is small: 20,000 documents of 5,000 tokens at $0.00015 per thousand is about $15 to index once. Index capacity, application hosting, logging and clinician review time come on top, and review is usually the largest.

**Self-hosting break-even.** Two GPU instances running all month, for availability, cost 2 × 730 × your hourly rate. That equals $1,980 at about $1.36 per GPU-instance hour. Compare with your actual rate, and add the engineering time to run and validate the model. At this volume, self-host for a contractual, residency or control reason, not to save money, unless your rate is below that line.

## Lab

[`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) is a general-purpose RAG starter with an offline mode, not a clinical system. Adapt it with the steps in [RAG over clinical corpora](../06-ai-ml/02-rag-clinical.md), then add what this architecture requires:

1. Add `status`, `acl` and `patient` metadata to your sample chunks.
2. Run `check_citations` on answers that must all be blocked: a superseded chunk; an uncited claim; `Hold the drug. 10 mg may be given.` in one claim; the same with a lowercase drug name starting the second sentence; a second line `- double the next dose`; and plain prose instead of JSON.
3. Turn NFR-4 into a script that fails when a threshold is missed.
4. Recompute the cost table with your own volumes and one other model's published prices.

## Design guidance

- **Agree the intended use in writing** before choosing a model; it decides terms, regulation and testing.
- **Spend on retrieval and corpus ownership** first. Someone must be accountable for retiring documents.
- **Build the degraded mode early**; search with citations is useful on its own.
- **Trade-off:** verification adds a second model call, about 43% of the model bill here, and delay. For policy lookup, a citation-existence check plus sampled review may be enough; for anything informing care it is not.
- **Do not let the assistant act.** Tool use belongs in the [agentic design](./04-agentic-ai.md), with its own controls.

## Check yourself

1. Why must the intended use be written before the model is chosen?
2. What does the citation check in code verify, and what does it not?
3. Why is the answer not streamed token by token?
4. What still works when the model endpoint is down?
5. In the cost model, what share of model spend is the support check, and what would you lose by dropping it?
6. What must be kept to rebuild the index, and what cannot be rebuilt?

## Further reading

- [Google Cloud service specific terms (healthcare restrictions)](https://cloud.google.com/terms/service-terms)
- [Gemini platform pricing](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing)
- [MedGemma](https://developers.google.com/health-ai-developer-foundations/medgemma)
- [MedLM deprecation notice](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/medlm/overview)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP)
