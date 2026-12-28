# Agentic AI

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain what distinguishes an agent from a single LLM call and from a fixed workflow, and decide which one a task needs.
- Design an agentic architecture: orchestrator, tools, identity, state, guardrails and human approval.
- Assign each agent action a level of autonomy and justify it.
- Reason about the failure modes agents add in healthcare, including compounding errors, wrong-patient actions and approval fatigue.
- Specify how an agent is evaluated before and after release.

## From answering to acting

A [RAG](./02-rag-clinical.md) system *answers*. An **agent** *acts*: a model is given a goal and a set of tools, chooses a tool, reads the result, and repeats until it judges the goal met. In HLS the candidates are multi-step, cross-system chores: assembling a prior-authorization packet from the chart, triaging and routing referrals, reconciling a medication list across sources, preparing a pre-visit summary, or running a research-data query across several stores.

```mermaid
flowchart TB
  Goal["Goal from a signed-in user"] --> Orch["Orchestrator: plan, step limit, budget"]
  Orch --> LLM["Model proposes next tool call"]
  LLM --> Gate["Policy gate: allowed tool,<br/>patient bound, scope checked"]
  Gate -->|"read tools"| Tools["Tools: FHIR read, search,<br/>SQL, calculators"]
  Gate -->|"write-shaped tools"| HITL["Human approval"]
  HITL --> Write["Draft or action"]
  Tools --> Orch
  Gate -.-> Audit["Audit: user, patient, tool,<br/>arguments, decision"]
```

**Agent or workflow?** If the steps are known in advance, write a workflow: ordinary code that calls the model at fixed points (extract, classify, summarize). It is cheaper, testable step by step and cannot wander. Use an agent loop only where the next step depends on what the last one found. Many production "agents" in healthcare are workflows with one or two model-chosen branches, and are better for it.

## Building blocks

- **Orchestrator.** A managed runtime (Amazon Bedrock AgentCore, Microsoft Foundry Agent Service, the agent runtime in Google's Gemini Enterprise Agent Platform) or a framework such as LangGraph that you host. It owns the loop, the step limit, the budget and the state; none of those belong to the model.
- **Tools.** Narrow, typed functions: a FHIR search for one resource type, a governed SQL view, a guideline lookup, a dose calculator. The Model Context Protocol (MCP, specification version 2026-07-28 as of December 2026) is the common way to expose them; its own text says hosts must obtain user consent before invoking a tool and that the protocol cannot enforce this for you. Tool design over FHIR is covered in [AI agents on FHIR](../02-interoperability/14-ai-agents-on-fhir.md).
- **Identity.** An interactive agent acts *as the signed-in user, for the patient in context*. Its FHIR tools use a delegated token with patient-level or user-level [SMART](../02-interoperability/05-smart-on-fhir.md) scopes such as `patient/Observation.rs`, and the orchestrator, not the model, supplies the patient. A `system/` scope gives the agent more authority than the person using it, which makes it a confused deputy; reserve it for batch jobs whose context contains no user-supplied or retrieved text. The manifest that writes this down is in [threat-modeling clinical AI](./11-ai-security-threat-modeling.md).
- **State and memory.** Task state lives in the orchestrator, scoped to one user and one patient, and is discarded or archived when the task ends. Long-lived memory shared across patients is a leak waiting to happen.
- **Models.** A managed model under a BAA or a self-hosted one ([NIM](../04-cloud-platforms/07-nvidia.md)); see [the GenAI app stack](./10-genai-app-stack.md) for the gateway around it.

**One agent or several?** Start with one. Splitting work among agents adds handoffs that each need their own evaluation and audit, and errors compound across them. It can be justified when parts of a task need different tools, permissions or owners, such as a chart-reading agent with no write tools feeding a separate drafting agent, or a payer's agent run by another organisation and reached over an agent-to-agent protocol such as [A2A](https://a2a-protocol.org/). Identity must not widen at a handoff: the receiving agent gets a delegated token for the same user and patient with no more than the scopes it needs (OAuth 2.0 token exchange, [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693), is one way), its input is treated as untrusted, and the audit record keeps the run ID and the chain of agents that acted.

## Levels of autonomy

Decide autonomy per action, not per agent. This chapter uses four levels:

| Level | The agent... | Suitable for | Example |
| --- | --- | --- | --- |
| 0. Suggest | Produces text for a human to use or ignore | Anything | Pre-visit summary |
| 1. Draft | Creates an unsigned draft in the system of record | Documentation, forms, messages | Prior-authorization packet, draft note |
| 2. Act with approval | Executes after a named human approves that specific action | Consequential, reviewable actions | Send a referral, queue an order for signature |
| 3. Act alone | Executes without review; humans audit samples | Low-risk, reversible, non-clinical steps only | Re-file a document, schedule a reminder |

Orders, prescriptions, diagnoses, claim submissions and anything else that changes care or money stay at level 2 or below. The approver must see what will be done and the evidence for it, not just a button.

## Worked example: a prior-authorization packet

A clinic nurse asks the agent to prepare the payer's documentation for a lumbar-spine MRI. The payer's requirements arrive through the Da Vinci prior-authorization APIs described in [payer & value-based care](../02-interoperability/11-payer-value-based-care.md). The agent runs under the nurse's delegated token for the patient she has open.

| Step | Model proposes | Policy gate | Result |
| --- | --- | --- | --- |
| 1 | `get_coverage_requirements(service="MRI lumbar spine")` | Allowed, read | Six weeks of conservative therapy and a documented neurological exam are required |
| 2 | `search_notes(since="2026-09-01")` | Allowed, `patient/DocumentReference.rs`, patient bound from launch | Four notes |
| 3 | `search_service_requests(category="physical therapy")` and `search_procedures(category="physical therapy")` | Allowed, `patient/ServiceRequest.rs` and `patient/Procedure.rs` | One referral (the order); eight attended sessions, recorded here as `Procedure` resources |
| 4 | `search_notes(patient="Patient/9912")` | **Denied**: tool has no patient parameter; attempt logged | The model had read an instruction embedded in a scanned letter |
| 5 | `draft_packet(evidence=[...])` | Allowed as draft, level 1 | Unsigned `DocumentReference` with each statement linked to its source note |
| 6 | (human) | Nurse reviews, corrects one date, signs; staff submit through the payer API | Agent never submits |

Each step writes one audit record:

```json
{"run_id": "pa-20261221-0042", "step": 2,
 "user": "Practitioner/128", "patient": "Patient/5567",
 "tool": "search_notes", "arguments": {"since": "2026-09-01"},
 "fhir_request": "GET DocumentReference?patient=5567&date=ge2026-09-01",
 "scope": "patient/DocumentReference.rs", "decision": "allowed",
 "result_count": 4, "model_version": "pinned-model-2026-10"}
```

Step 3 needs both searches: a [`ServiceRequest`](https://hl7.org/fhir/R4/servicerequest.html) records that therapy was ordered, not that the patient attended. Where a site records attendance as encounters or only in notes, the tool and scope must follow it, and an agent that finds only the order must report attendance as unknown.

Three design points carry the example. The denial at step 4 came from the tool's shape and the gate, not from the model noticing an attack. The agent's output is a draft with citations, so the nurse checks evidence instead of re-doing the work. And submission, the step with financial and care consequences, is a human action.

## Reliability is arithmetic

Steps compound. If each step succeeds 95% of the time and a task needs ten steps, the whole task succeeds about 60% of the time (0.95 to the tenth power); at 99% per step it is about 90%. Four steps at 95% give 81%. The engineering response:

- **Shorten the chain.** Do deterministic work in code and give the model fewer, larger decisions.
- **Validate every tool result** before the model sees it (schema, empty versus error, plausible ranges).
- **Checkpoint.** Persist state after each step so a failure resumes instead of restarting.
- **Bound the run.** A step limit, a wall-clock limit and a cost budget per task, enforced by the orchestrator.
- **Make writes idempotent.** A retried step must not create a second draft; use an idempotency key or FHIR conditional create (`If-None-Exist`).

## Why healthcare raises the stakes

Agents are useful because they act, and that is the risk. OWASP ranks **Excessive Agency** third in the 2026 edition of its Top 10 for LLM Applications (`LLM03:2026`) and publishes a separate Top 10 for Agentic Applications (December 2025) whose first entries are goal hijack, tool misuse, and identity and privilege abuse. The controls:

- **Least-privilege tools.** Each tool gets the minimum scope; an agent reading a patient's medications holds no delete and no cross-patient access. This is [HIPAA](../03-compliance/00-hipaa.md) minimum-necessary applied to software.
- **Authorize every call as the user.** Treat the model as an untrusted actor at the boundary. Its output never carries more authority than the person using it.
- **Human approval for consequential actions**, designed so approvals are rare enough to be read.
- **Treat everything the agent reads as untrusted input**: notes, PDFs, web pages, other agents' messages.
- **Full audit.** Log the goal, every proposed and executed tool call, arguments, decisions and outputs, both for HIPAA audit and for debugging non-deterministic behaviour.
- **PHI boundary.** Models, tools, state and traces stay inside the governed environment.

### Failure modes

- **Goal hijack through content**, as in step 4 above. Mitigated by tool shape and identity, not by prompt wording.
- **Wrong patient.** The model carries an identifier from an earlier turn or another document. Bind the patient outside the model.
- **Error read as absence.** A 403 or a timeout summarized as "no allergies on file". Tools must return errors as errors, and the agent must surface them.
- **Partial completion.** Two of three writes succeed. Design tasks so that incomplete output is visibly incomplete.
- **Runaway loops and cost.** Repeated tool calls without progress; the orchestrator's limits end the run and alert.
- **Approval fatigue.** An agent that asks twenty times a shift trains its user to click through. Batch approvals, show diffs and measure how often approvers change anything.
- **Stale or poisoned memory.** Remembered "facts" outlive the chart or come from an injected document. Prefer re-reading the source of truth.
- **Automation bias.** A fluent draft is trusted more than it deserves; require source links on every statement.

**Trade-offs.** More autonomy saves more clicks and needs more evidence, monitoring and rollback. Narrow tools are safer and more numerous to maintain. A managed runtime shortens delivery and ties identity, logging and data location to one vendor; check each against your BAA.

## Evaluating an agent

Final answers are not enough; score the path as well.

- **Task success** on a suite of realistic tasks built from synthetic or de-identified charts, run several times each.
- **Trajectory checks**: only allowed tools called, only for the bound patient, no write without approval, within the step limit.
- **Unsafe-action rate** on an adversarial suite (injected documents, cross-patient probes); the target is zero executed unsafe actions, with attempts logged.
- **Cost and latency per completed task**, including failed runs.
- **In production**: approval-rejection rate, human edit distance on drafts, and denied-call counts by tool.

The harness and CI gate are specified in [the GenAI app stack](./10-genai-app-stack.md); the attack-derived test cases are in [threat-modeling clinical AI](./11-ai-security-threat-modeling.md). Whether the product is a regulated device depends on its intended use (see [FDA & SaMD](./05-fda-samd.md)).

## Lab

No hosted lab exists for this chapter; this exercise is self-contained and uses synthetic data only. The reference design is in [the agentic AI reference architecture](../09-reference-architectures/04-agentic-ai.md).

1. Pick one chore from the opening section. List its steps and mark which are deterministic. Decide: workflow or agent?
2. Write the tool list (name, read or write, SMART scope, autonomy level). No tool may take a patient identifier.
3. Write the step trace for one run, as in the worked example, including one injected instruction and the gate's response.
4. Estimate end-to-end success from your per-step guesses, then remove or merge steps until it exceeds 90%.
5. Define five evaluation tasks and the trajectory checks each must pass.
6. To run it for real, follow the lab in [AI agents on FHIR](../02-interoperability/14-ai-agents-on-fhir.md), which uses an open-source FHIR MCP server against a public test server.

## Design guidance

1. **Prefer a workflow; use an agent loop only where the path cannot be known in advance.**
2. **Start at "draft"**: the agent prepares, a human acts. Raise autonomy only for low-risk, reversible steps, one action type at a time.
3. **Make tools narrow and typed**, with the patient and token bound by the orchestrator from the user's session.
4. **Use delegated, user-scoped tokens** for interactive agents; no `system/` scopes where untrusted text is in context.
5. **Put limits in the orchestrator**: steps, time, cost, and idempotent writes.
6. **Evaluate trajectories, not just answers**, and track unsafe-action rate and cost per task.
7. **Audit every proposed and executed call.**

## Check yourself

1. What distinguishes an agent from a RAG system and from a fixed workflow, and when is the workflow the better choice?
2. Why should an interactive agent use a delegated, patient- or user-scoped token instead of a `system/` scope?
3. In the worked example, what stopped the cross-patient request at step 4?
4. If each step succeeds 95% of the time, what is the success rate of a ten-step task, and name three ways to raise it.
5. Which actions belong at autonomy level 2 or below in a clinical setting, and what must the approver be shown?
6. Name four things an agent evaluation measures beyond the final answer.

## Further reading

- [OWASP Top 10 for LLM Applications, 2026 edition](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/latest)
- [SMART App Launch: scopes and launch context](https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html) · [SMART Backend Services](https://hl7.org/fhir/smart-app-launch/backend-services.html) (for batch jobs only)
- [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/) · [Microsoft Foundry Agent Service](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/overview) · [LangGraph](https://langchain-ai.github.io/langgraph/)
- [AI agents on FHIR](../02-interoperability/14-ai-agents-on-fhir.md) · [AI risk & mitigation](./08-ai-risk-mitigation.md) · [Building a production GenAI application for HLS](./10-genai-app-stack.md)
