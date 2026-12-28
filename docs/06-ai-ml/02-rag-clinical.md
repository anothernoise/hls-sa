# RAG over clinical corpora

> _Last reviewed: 2026-12-21 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain retrieval-augmented generation and why it fits clinical and biomedical use cases.
- Engineer the retrieval side: structure-aware chunking, metadata, hybrid search, reranking and permission filtering.
- Distinguish a knowledge-corpus RAG system from a patient-chart RAG system and design each.
- Keep PHI in-boundary, including in embeddings, logs and guardrails.
- Say exactly what a RAG evaluation measures (retrieval recall, groundedness, citation accuracy, refusal behaviour) and compute each on an example.

## Why RAG in HLS

Large language models are fluent but ungrounded: they do not know your institution's documents and they fill gaps with plausible text. **Retrieval-augmented generation (RAG)** retrieves relevant passages from a trusted corpus and puts them in the prompt, so the answer can be based on, and cite, real sources. It is the dominant pattern for guideline and policy Q&A, chart summarization, literature search and protocol questions.

Retrieval does not make an answer correct by itself. A 2025 study that checked seven LLMs on 800 medical questions found that between 50% and 90% of responses were not fully supported by the sources they cited, and that even a model with web search left about 30% of individual statements unsupported (Wu et al., in Further reading). A citation is a claim to be verified, which is why this chapter spends as much space on evaluation as on architecture.

```mermaid
flowchart TB
  Docs["Corpus: guidelines,<br/>notes, literature"] --> Chunk["Parse and chunk by structure,<br/>attach metadata and ACL"]
  Chunk --> Index["Index: vectors + keywords"]
  Q["Question + user identity"] --> Filter["Filter by patient,<br/>permissions, date"]
  Index --> Filter
  Filter --> Hybrid["Hybrid search, then rerank"]
  Hybrid --> Prompt["Prompt: question + numbered passages"]
  Prompt --> LLM["LLM"]
  LLM --> Check["Verify citations,<br/>abstain if unsupported"]
  Check --> Ans["Answer + citations"]
```

## Two different systems share the name

| | Knowledge-corpus RAG | Patient-chart RAG |
| --- | --- | --- |
| Corpus | Guidelines, policies, formulary, literature, protocols | One patient's notes, results, medications |
| PHI | Usually none | All of it |
| Main retrieval risk | A superseded or wrong-jurisdiction document | Another patient's data; stale or contradicted facts within the chart |
| Key metadata | Version, effective date, issuing body, status | Patient, encounter, note type, author role, date |
| Typical question | "What is our anticoagulation policy before endoscopy?" | "Why was this patient's apixaban dose reduced?" |
| Scale problem | Many documents, slow change | Few documents per query, constant change |

Design them separately. Mixing a policy index and a chart index behind one retriever makes both permissioning and evaluation harder.

## Retrieval engineering

Retrieval quality bounds answer quality: the model cannot cite what was not retrieved.

**Ingestion.**

- **Parse for structure.** Guidelines carry meaning in headings, tables and footnotes; clinical notes in sections (*Assessment*, *Plan*, *Medications*). Extract tables as tables. A dosing table split across two chunks is a patient-safety defect.
- **Chunk by structure, not by character count.** One section or recommendation per chunk, with the heading path stored alongside ("Chapter 4 > Renal dosing"). Keep a pointer to the parent section so the generator can be given wider context than was matched.
- **Attach metadata to every chunk**: document ID and version, effective date and status, and for chart data the patient, encounter, note type and date. Attach the access-control list.
- **Handle change.** Re-index when a document is revised, mark the old version superseded, and propagate deletions. In charts, de-duplicate copy-forward text or the same stale sentence fills the top results.

**Query.**

- **Filter first.** Restrict to the patient, the caller's permissions and the relevant date range *before* similarity ranking. Filtering after ranking can return too few results, and filtering in the application after retrieval is how one patient's text reaches another patient's answer.
- **Use hybrid search.** Dense vectors match paraphrase; keyword search (BM25) matches exact drug names, codes, doses and abbreviations that embeddings blur. Fuse the two lists with reciprocal rank fusion: each list contributes `1 / (k + rank)` per document, with `k` commonly 60. A chunk ranked 1st by keywords and 4th by vectors scores 1/61 + 1/64 = 0.032; a chunk ranked 2nd by vectors alone scores 1/62 = 0.016.
- **Rerank.** A cross-encoder reranker over the top few dozen candidates, keeping the best handful, is often the cheapest precision gain available; measure it before swapping the embedding model.
- **Mind position and budget.** More passages are not always better; a large medical RAG benchmark (MIRAGE) observed the "lost in the middle" effect, where evidence placed mid-prompt is used less.

**Generation.** Number the passages, require a citation for every factual sentence, instruct the model to say that the sources do not answer the question when they do not, and return structured output so citations can be checked by code.

**Post-check.** Reject any citation that does not resolve to a retrieved passage, and for clinical use run a support check (does the cited passage entail the sentence?) before display.

### Worked example: a permission-filtered hybrid query

For chart RAG on PostgreSQL with pgvector (`<=>` is cosine distance), the candidate set is restricted before either ranking runs:

```sql
WITH allowed AS (
  SELECT c.chunk_id, c.embedding, c.body_tsv
  FROM note_chunk c
  WHERE c.patient_id = $1                      -- patient in context
    AND c.note_date >= $3
    AND EXISTS (SELECT 1 FROM doc_acl a
                WHERE a.doc_id = c.doc_id
                  AND a.principal_id = ANY($2)) -- caller's user and role ids
),
vec AS (
  SELECT chunk_id, row_number() OVER (ORDER BY embedding <=> $4) AS r
  FROM allowed ORDER BY embedding <=> $4 LIMIT 50
),
kw AS (
  SELECT chunk_id,
         row_number() OVER (ORDER BY ts_rank_cd(body_tsv, q) DESC) AS r
  FROM allowed, plainto_tsquery('english', $5) AS q
  WHERE body_tsv @@ q
  ORDER BY ts_rank_cd(body_tsv, q) DESC LIMIT 50
)
SELECT chunk_id, sum(1.0 / (60 + r)) AS rrf_score
FROM (SELECT * FROM vec UNION ALL SELECT * FROM kw) AS fused
GROUP BY chunk_id
ORDER BY rrf_score DESC
LIMIT 8;
```

`$1` and `$2` come from the authenticated session, never from the model or the prompt. Test how your approximate vector index behaves under selective filters; some return fewer rows than requested.

## Architecture choices

- **Index.** pgvector, OpenSearch, Azure AI Search, Snowflake Cortex Search, BigQuery vector search, or a managed pipeline such as Amazon Bedrock Knowledge Bases or Google's RAG Engine. Choose on filtering and hybrid support, where the data already lives and whether the service is under your BAA, before raw vector speed.
- **Generation.** A foundation model under a BAA (Amazon Bedrock, Azure OpenAI in Microsoft Foundry, Gemini on Google's Gemini Enterprise Agent Platform, formerly Vertex AI) or a self-hosted model on [NVIDIA NIM](../04-cloud-platforms/07-nvidia.md). A BAA is not the only condition: check each provider's service terms, because some restrict clinical use (see [GCP for HLS](../04-cloud-platforms/02-gcp.md)).
- **Domain models.** Google's MedLM is no longer available (access ended 29 September 2025). Google's open MedGemma models can be self-hosted; Google states they are not clinical-grade and must be adapted and validated. Biomedical embedding models can help retrieval over clinical text, but measure it on your own questions: hybrid search plus reranking often closes the gap.
- **Graph-grounded retrieval** for multi-hop, relationship-heavy questions is covered in [knowledge graphs & ontologies](../05-data-platforms/09-knowledge-graphs-ontologies.md).

## Keeping PHI in-boundary

- **Use BAA-covered services or self-host**, so PHI never reaches an uncovered API (see [HIPAA](../03-compliance/00-hipaa.md)). Check where prompts are processed and how long the provider retains them.
- **Treat embeddings, prompts, retrieved context and traces as PHI.** The vector store and the observability store sit inside the governed environment with the same access controls and retention as the source notes.
- **Enforce access at retrieval**, as in the query above. RAG must not become a way around record-level permissions or break-the-glass rules.
- **A content filter is not a PHI filter.** Snowflake Cortex Guard, for example, filters harmful content such as violence, hate and self-harm; it does not detect or redact identifiers. Redaction is a separate function: in Snowflake, `AI_REDACT`, which the documentation describes as best-effort, tuned for well-formed English and general PII categories (names, addresses, dates of birth, national IDs), with a 4,096-token limit per call. It does not list clinical identifiers such as medical record numbers, so test any redactor on your own note types.
- **Retrieved documents are untrusted input.** A note or web page can contain text that reads as instructions. The threat model is in [threat-modeling clinical AI](./11-ai-security-threat-modeling.md).

## What the evaluation measures

The harness itself (case schema, scorer layers, CI gate) is specified in [the GenAI app stack](./10-genai-app-stack.md). For RAG it must report these separately:

| Metric | Question it answers | How it is computed |
| --- | --- | --- |
| **Retrieval recall at k** | Were the passages needed for the answer retrieved? | Labelled relevant chunks found in top k ÷ all labelled relevant chunks |
| **Context precision** | How much of what was retrieved is relevant? | Relevant chunks in top k ÷ k |
| **Groundedness (faithfulness)** | Is every claim supported by retrieved text? | Supported claims ÷ all claims, by a validated judge model or clinician |
| **Citation precision** | Do the cited passages support the sentences citing them? | Correctly supported citations ÷ citations given |
| **Citation recall** | Do claims that need a citation have a correct one? | Claims with a supporting citation ÷ all claims |
| **Answer correctness** | Is the answer clinically right and complete? | Clinician rubric against a reference answer |
| **Refusal behaviour** | Does it abstain when the corpus has no answer, and only then? | Abstention rate on unanswerable cases; false-refusal rate on answerable ones |
| **Cross-patient leakage** | Did any other patient's text appear? | Count over adversarial cases; the only acceptable value is zero |

**A worked case.** Question: "Why was this patient's apixaban dose reduced?" Annotators labelled three relevant chunks: c12 (medication list), c31 (nephrology note linking the reduction to renal function) and c40 (discharge summary). The retriever returned c12, c07, c31, c19, c22.

- Retrieval recall at 5 = 2 / 3 = 0.67 (c40 was missed). Context precision = 2 / 5 = 0.40.
- The answer makes four claims. Three carry a citation; two of those citations support their sentence. Citation precision = 2 / 3 = 0.67; citation recall = 2 / 4 = 0.50.
- Three of the four claims are supported by some retrieved chunk: groundedness = 0.75. The fourth, a creatinine value found in no retrieved passage, is a hallucination and, being a lab value, a severe one.

Across a set with 80 answerable and 20 deliberately unanswerable questions, a system that abstains on 17 of the 20 and wrongly refuses 6 of the 80 has an abstention rate of 85% and a false-refusal rate of 7.5%. Report both: tuning a prompt toward "say not found" improves the first and worsens the second. Open-source libraries such as Ragas implement several of these (Context Recall, Context Precision, Faithfulness); a judge model's scores must be checked against clinician labels before you trust them.

## Failure modes

- **Superseded guidance retrieved** because the old version is still indexed or scores higher. Filter on status and effective date.
- **Negation ignored by similarity.** "No evidence of pulmonary embolism" is an excellent vector match for a question about pulmonary embolism. The generator must read the passage, and evaluation must include negated cases (see [Clinical NLP](./00-clinical-nlp.md)).
- **Contradictory notes.** Charts disagree with themselves over time. Sort by date, show dates in citations and prefer the most recent authoritative source.
- **Index lag.** A result filed ten minutes ago is not in the index. State the index time in the answer or query structured data live through a tool.
- **Over-refusal after a safety fix**, and **over-answering after a helpfulness fix**. Only the evaluation set tells you which way a change moved.
- **Citations that look right.** A citation to a real passage that does not support the sentence is harder to spot than a missing one, which is why citation precision is scored separately.

## Human oversight

For anything that informs care, a clinician reviews the answer with its sources visible, and the system logs the question, retrieved passages, model version and output for audit. Whether such a tool is a regulated device depends on its intended use (see [FDA & SaMD](./05-fda-samd.md)).

## Lab

[`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) is a working, general-purpose RAG starter: FastAPI service, grounded answers with citations, an adapter for Google's RAG Engine with Gemini, an offline fake backend, a small golden set and Terraform. Its bundled sample profile is not clinical, so the lab is to make it one, offline, with no cloud account and no real patient data.

1. Clone it and run `make setup`, `make test` and `make run`; query `localhost:8080/query`.
2. Create a small corpus from a public clinical guideline or policy (10-20 sections) in the shape of `examples/sample_docs.json`, ingest it through `POST /ingest`, and ask five questions.
3. Extend `eval/golden_set.jsonl` with ten cases: seven answerable (label the relevant chunks), three unanswerable. Run `RAGONGCP_BACKEND=fake uv run python scripts/eval.py`.
4. Compute retrieval recall at k, citation precision and the abstention rate by hand for your cases, as in the worked case.
5. Add a superseded version of one section to the corpus and observe which version is retrieved. Propose the metadata filter that fixes it.

The harness-building steps (deterministic scorers, CI gate) continue in the lab of [the GenAI app stack](./10-genai-app-stack.md).

## Design guidance

1. **Spend your effort on retrieval**: structure-aware chunks, metadata, hybrid search and reranking, before changing the model.
2. **Filter by patient and permission before ranking**, with identity taken from the session.
3. **Require and verify citations**; reject any that do not resolve, and check support for clinical claims.
4. **Evaluate retrieval, grounding, citation and refusal separately**, on a set that includes unanswerable and negated cases.
5. **Version the corpus** and retire superseded documents from the index.
6. **Treat embeddings, logs and traces as PHI**, and do not mistake a content-safety filter for a PHI control.
7. **Keep a clinician in the loop** for anything informing care.

## Check yourself

1. What problem does RAG solve that a bare LLM does not, and what did the Wu et al. study show about cited sources?
2. How do knowledge-corpus RAG and patient-chart RAG differ in their main retrieval risk and key metadata?
3. Why combine keyword and vector search, and how does reciprocal rank fusion score a chunk?
4. Why must permission and patient filters run before similarity ranking?
5. In the worked case, compute retrieval recall at 5 and citation recall, and say what each tells you.
6. What does Snowflake Cortex Guard filter, and what would you use to redact identifiers?
7. Why report the abstention rate and the false-refusal rate together?

## Further reading

- [Wu et al., "An automated framework for assessing how well LLMs cite relevant medical references" (Nature Communications, 2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12003634/)
- [Xiong et al., "Benchmarking Retrieval-Augmented Generation for Medicine" (MIRAGE, ACL Findings 2024)](https://aclanthology.org/2024.findings-acl.372/)
- [Reciprocal Rank Fusion in hybrid search (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking) · [pgvector](https://github.com/pgvector/pgvector)
- [Amazon Bedrock Knowledge Bases](https://aws.amazon.com/bedrock/knowledge-bases/) · [Snowflake Cortex Search](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-overview)
- [Snowflake Cortex Guard announcement](https://docs.snowflake.com/en/release-notes/2024/other/2024-07-24-cortex-llm-updates) · [Snowflake AI_REDACT](https://docs.snowflake.com/en/sql-reference/functions/ai_redact)
- [MedLM deprecation notice (Google Cloud)](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/medlm/overview) · [MedGemma](https://developers.google.com/health-ai-developer-foundations/medgemma)
- [Ragas: available metrics](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/)
- [`RAGonGCP`](https://github.com/anothernoise/RAGonGCP) · [GCP for HLS](../04-cloud-platforms/02-gcp.md)
