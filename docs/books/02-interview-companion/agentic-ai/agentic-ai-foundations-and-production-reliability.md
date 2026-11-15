---
title: Agentic AI Foundations and Production Architecture — Interview Companion
description: Fast revision for LLMs and embeddings, RAG, LangChain, MCP, LangGraph, capacity, deployment, and evaluation.
status: in-progress
audience: advanced
tags: [interview, agentic-ai, llm, embeddings, langgraph, rag, mcp, reliability]
created: 2026-11-15
---

# Agentic AI Foundations and Production Architecture — Interview Companion

**Canonical lesson:** [Engineering Mastery — Agentic AI foundations](../../../agentic-ai/01-agentic-ai-foundations-and-production-reliability.md).
**Backend cross-link:** [AI-system concurrency](../../../concurrency/23-ai-system-concurrency.md).

> Honest positioning: these are conceptually studied topics and architecture exercises. They are not a claim of a production RAG deployment, complete Python agent implementation, or personal ownership of an organization's AI platform.

## 60-second architecture recall

```mermaid
flowchart LR
  U[Request] --> R[Trusted runtime: identity, policy, budgets]
  R --> L[LLM proposes tool / route]
  L --> G[Validate + authorize + dispatch]
  G --> T[Read-only tool or approval-gated action]
  T --> E[Evidence / structured result]
  E --> L
  L --> A[Grounded, qualified answer]
```

**Core sentence:** *The LLM proposes; the application validates and enforces.*

## Quick comparisons

| Compare | Answer |
| --- | --- |
| LLM vs agent | An LLM performs inference; an agent is application code combining a model, instructions, tools, state, and execution controls. |
| Workflow vs agent | A workflow has developer-defined transitions. An agent uses model judgment within application-defined limits. |
| Direct tool vs REST vs MCP | Direct tool is local integration; REST is a conventional service contract; MCP standardizes discovery/use of selected AI tools, resources, and prompts. |
| Conventional vs agentic RAG | Conventional RAG follows a known retrieve-then-generate path. Agentic RAG may decide whether/where/how to retrieve. |
| LangChain vs LangGraph vs LangSmith | LangChain offers agent/tool abstractions; LangGraph makes stateful orchestration explicit; LangSmith provides tracing/evaluation, not authorization. |
| Retry vs investigation | Retry repeats a failed operation. Investigation obtains new evidence or analysis. |
| Input/output tokens vs embeddings | Generation input/output tokens are what an LLM reads/writes; an embedding model returns a fixed vector used for retrieval, not generated prose. |
| User/conversation/thread/run | User = principal; conversation = product record; `thread_id` = graph checkpoint key; run = one graph invocation. |
| Checkpoint vs queue vs idempotency | Checkpoint preserves graph progress; a queue/runtime schedules retry; idempotency/reconciliation makes external effects safe under repeat execution. |
| Concurrency vs RPM vs TPM | In-flight calls, calls started over time, and tokens consumed/accounted over time are separate budgets. |
| Embedding model vs LLM | An embedding model maps text to a semantic vector for similarity; a generative LLM predicts output tokens from contextual input. |
| Fixed vs structure-aware vs semantic chunking | Fixed is predictable; structure-aware keeps document units intact; semantic uses candidate embeddings to place meaning-change boundaries before final indexing. |
| Single agent vs multi-agent | Start single for a small guarded tool set; add specialists only for separable evidence, ownership, or latency worth added joins/cost/failures. |
| Graph state vs LLM context vs checkpoint | State is workflow facts; prompt context is selected state/history sent to one model call; checkpoint is a persisted version of graph state. |
| Checkpoint vs queue vs scheduler | Checkpoint records progress; queue buffers/delivers work; scheduler/runtime decides redelivery/when a worker executes it. |
| Synchronous vs asynchronous chat | Synchronous waits for a short graph in the HTTP request; asynchronous accepts durable work and returns progress/result through polling or streaming. |
| Semaphore vs rate limiter vs token admission | Semaphore caps local in-flight work; rate limiter caps start rate; token admission reserves global input/output budget. |
| Local vs distributed concurrency | An `asyncio.Semaphore` controls one process; multiple pods require a shared atomic quota/claim or provider-side control. |
| Prompt caching vs summarization | Prefix caching can reduce repeated provider input processing; summarization reduces prompt length but can lose/alter evidence. |
| Deterministic validation vs LLM judge | Code enforces hard policy/schema/evidence rules; an LLM judge offers probabilistic rubric-based quality signal. |
| Managed model vs self-hosted inference | Managed APIs offload GPU serving; self-hosting adds batching, routing, KV-cache, capacity, and operational responsibility. |

## API reminder cards

```python
from langchain.tools import tool
from langchain.agents import create_agent

@tool
def get_kafka_lag(topic: str, group: str) -> str:
    """Read-only diagnostic lookup; runtime must authorize it."""
    return "12000"

agent = create_agent(model="provider:model", tools=[get_kafka_lag])
```

Registration makes a schema available; it does **not** authorize or execute an API call.

```python
from typing import Annotated, TypedDict
import operator

class FanoutState(TypedDict):
    findings: Annotated[list[str], operator.add]
```

Use a reducer when parallel branches update the same state key. `operator.add` accumulates but does not deduplicate or impose business ordering.

## 30–60-second senior answer cards

Use the bold labels as a fast answer structure: **definition → use → decision/trade-off → failure → terminology/misconception → answer**.

### LLM, tokenizer, transformer, and embeddings

**Definition:** A tokenizer maps text to token IDs; learned embeddings and transformer attention
turn them into contextual representations; an LLM autoregressively predicts next tokens. An
embedding model returns one learned semantic vector for a passage/query. **Use:** generation/tool
selection versus retrieval. **Decision:** use vector search to find Kafka runbooks; use an LLM to
explain validated evidence. **Failure:** fluent next-token output can invent a cause. **Terms:**
attention, contextual representation, cosine similarity. **Misconception:** cosine similarity is
not LLM reasoning. **Answer:** “Vectors help find related evidence; the generator synthesizes a
response from context. I still validate business facts deterministically.”

### RAG and semantic chunking

**Definition:** RAG parses, cleans, chunks, embeds, indexes, retrieves, and supplies source text
to generation. **Use:** current runbooks/policies without training them into weights. **Decision:**
fixed/recursive splitting is a baseline; structure-aware or parent-child retrieval preserves
meaning; semantic chunking spends embeddings on neighbouring candidate sentences before final
chunks are made. **Failure:** stale, unauthorized, or injected retrieved text produces a bad
answer. **Terms:** Top-K, hybrid search, reranking, Recall@K, citation. **Misconception:** all
embedding must happen after chunking. **Answer:** “For semantic boundaries I embed small
candidates first, locate meaning shifts, then index final chunks with ACL/source metadata.”

### Security-trimmed retrieval and tools

**Definition:** Tool authorization says whether a caller can invoke a capability; document
authorization trims which individual sources can be retrieved. **Use:** internal monitoring and
runbooks. **Decision:** propagate authenticated principal/tenant outside the prompt and enforce
at dispatcher and downstream service. **Failure:** a user allowed to search could otherwise see
another tenant's document. **Terms:** RBAC, ABAC, ACL synchronization, default deny.
**Misconception:** hiding a tool or checking tool access alone secures data. **Answer:** “The LLM
proposes; trusted code authorizes the resource and returns minimized, cited evidence.”

### LangChain tools and MCP

**Definition:** LangChain gives model/message/tool/runnable/agent abstractions and middleware;
MCP standardizes discovery and invocation of curated AI tools/resources/prompts. **Use:** a
small guarded agent or shared monitoring integrations. **Decision:** direct Python/REST is
simpler for one tightly coupled service; MCP is valuable across hosts. **Failure:** a broad tool
catalog enlarges prompt-injection and audit surface. **Terms:** `@tool`, schema, `create_agent`,
`wrap_tool_call`, `wrap_model_call`. **Misconception:** an LLM/MCP server grants itself access.
**Answer:** “Tool schemas let the model request work; application middleware and downstream
services validate identity, arguments, timeouts, and results.”

### LangGraph topology and multi-agent choice

**Definition:** `StateGraph` is typed shared state plus nodes/edges; `compile()` creates an
executable graph and `invoke()`/`ainvoke()` runs it. **Use:** explicit branches, fan-out/fan-in,
loops, persistence, and approval. **Decision:** start with one tool-calling agent; add Kafka,
database, and infrastructure specialists only for separable work/latency/ownership. **Failure:**
parallel writers without a reducer can raise `InvalidUpdateError`; an aggregator can mistake a
timeout for “healthy.” **Terms:** `TypedDict`, `MessagesState`, `Annotated`, `operator.add`,
subgraph. **Misconception:** 50 users automatically require multi-agent design. **Answer:** “The
parent owns bounded routing and typed evidence; specialists are justified only by a measured
benefit.”

### Threads, checkpoints, and human approval

**Definition:** A `thread_id` is the stable graph checkpoint key; a conversation ID is the
application record; a checkpoint ID is a saved version in that thread. **Use:** later chat turns,
failure recovery, and HITL. **Decision:** use a shared durable checkpointer across API pods and
keep chat ownership/lifecycle in application storage. **Failure:** reusing a thread without
actually consuming saved context creates false “memory”; code before `interrupt()` reruns on
resume. **Terms:** `Command(resume=...)`, `exit`/`async`/`sync` durability. **Misconception:** a
checkpoint makes effects exactly once. **Answer:** “Resume the same thread, revalidate current
permissions/action hash, and make prior external effects idempotent.”

### Crash recovery and durable work

**Definition:** Checkpoints preserve workflow state; queue/runtime redelivery schedules work;
workers execute it; idempotency/reconciliation handles repeats. **Use:** a worker crashes after
a downstream call. **Decision:** durable queue/runtime + PostgreSQL checkpoints + bounded retries
and downstream idempotency is the usual default. **Failure:** an acknowledgement can be lost
after a mutation succeeds, so timeout is unknown—not failure. **Terms:** at-least-once,
idempotency key, reconciliation, fencing token. **Misconception:** Redis lease/lock is mandatory.
**Answer:** “I add leases/fencing/advisory locks only when exclusive ownership has a concrete
requirement; a queue alone does not make side effects safe.”

### Concurrency, rate limits, and tokens

**Definition:** Concurrency is in-flight calls; RPM is request starts per minute; TPM is token
budget per minute. **Use:** model/tool protection across fan-out and pods. **Decision:** use
async semaphores/bulkheads for local in-flight LLM calls and atomic shared admission for cluster
RPM/TPM. **Failure:** gateway request throttling does not limit model calls created inside a
graph; nested retries amplify load. **Terms:** token bucket, output reservation, `Retry-After`,
jitter. **Misconception:** 60 RPM implies 60 full prompts fit. **Answer:** “At 60k TPM with 2k
input plus 1k reserved output, token admission allows roughly 20 calls/minute before a 60-RPM
limit does.”

### Chat, deployment, context, and model routing

**Definition:** A chat UI can await a short graph synchronously or submit durable work and
poll/stream progress. **Use:** reliable internal investigation UX. **Decision:** use stateless
FastAPI replicas plus shared metadata/checkpoints; add a queue only for durable/background work.
Keep a stable prompt prefix, selected history/summary, and authorized evidence rather than every
message forever. **Failure:** browser closure is not workflow deletion; summarization can lose
evidence; process-local rate limits do not coordinate pods. **Terms:** SSE, readiness, graceful
shutdown, prompt-prefix cache, KV cache. **Misconception:** prompt caching is Redis response
caching. **Answer:** “I scale API traffic, workflow capacity, and inference throughput as
separate planes and measure cost per successful task.”

### Evaluation and uncertainty

**Definition:** Deterministic validation checks hard rules; offline evaluation uses representative
cases; online evaluation inspects production traces; inline semantic checks are risk-based.
**Use:** catching plausible but unsupported incident reports. **Decision:** require evidence IDs,
citations, and an `INSUFFICIENT_EVIDENCE` terminal state; use LLM-as-a-judge only as calibrated
rubric signal. **Failure:** valid JSON and a judge's agreement can still be wrong. **Terms:**
groundedness, evidence sufficiency, canary, rollback criterion. **Misconception:** sampled
post-response evaluation prevents all bad answers. **Answer:** “I separate answer shape from
truth, retain evidence provenance, and prefer qualified uncertainty to a fabricated root cause.”

## Testing and evaluation cheat sheet

| Layer | What it proves | Payment-incident example | Common trap |
| --- | --- | --- | --- |
| Unit test | Component correctness | A confirmed cause with no evidence ID is rejected | Calling a mocked model response “quality validated” |
| Integration test | Workflow correctness | Graph retries a 503 once, preserves successful parallel writes, and resumes the failed branch | Assuming `InMemorySaver` proves process-restart recovery |
| Offline evaluation | Model/application quality on known, frozen scenarios | Missing producer throughput produces `INSUFFICIENT_EVIDENCE`, regardless of acceptable wording | Exact-string comparison for a legitimate paraphrase |
| Online evaluation | Quality monitoring on sampled production traces | Experts review redacted unsupported-claim/citation failures and regressions | Treating sampled monitoring as a pre-response safety guarantee |

**TRACE → VALIDATE → EVALUATE → OPTIMIZE → ROLLOUT**

- **TRACE:** record redacted model/tool/route/evidence/cost/latency context.
- **VALIDATE:** enforce deterministic schema, authorization, evidence, and policy invariants.
- **EVALUATE:** compare frozen offline datasets using code/rubric evaluators; sample online traces.
- **OPTIMIZE:** improve prompt, retrieval, tool contract, or model only against the baseline.
- **ROLLOUT:** CI gate, canary, monitor, and roll back against predeclared criteria.

**30–60-second answer:** “I separate tests from evaluation. With Pytest, I unit-test validators
and mock LLM, monitoring, and MCP boundaries; integration tests run a LangGraph with controlled
state to assert routing, retries, and recovery. For quality, I build a LangSmith dataset from
sanitized verified incidents and constructed edge cases, freeze the tool evidence, and evaluate
target versions using code evaluators for status, citations, and uncertainty plus calibrated
expert/LLM review where wording is flexible. CI blocks hard safety regressions, then I canary the
candidate with redacted trace monitoring and a rollback threshold. A missing metric must pass as
an explicit insufficient-evidence answer, not be forced into a root cause.”

## Problem → Risk → Solution framework

Use this sequence when an interviewer asks for an architecture decision:

1. **Problem:** state the user outcome and scale/latency/safety constraint.
2. **Risk:** name the concrete failure—unauthorized retrieval, partial evidence, duplicate side
   effect, provider quota, stale checkpoint, or unsupported claim.
3. **Solution:** give the narrow control and its trade-off—ACL filter, typed result, idempotency
   key/reconciliation, token admission, durable checkpoint, or evidence validation.
4. **Boundary:** say what remains deterministic/application-owned and when you would not add
   more AI infrastructure.

Example: “The problem is a read-only diagnosis in under a minute. The risk is a confident answer
after one specialist timed out. I return typed per-specialist status and evidence IDs, retry only
the transient read within a budget, and otherwise return `INSUFFICIENT_EVIDENCE`. Authorization
and the final evidence rule remain deterministic.”

## 36 senior interview questions

### 1. What is an AI agent, and how is it different from an LLM?

An LLM generates text or structured output from context. An AI agent is an application-level system combining a model with instructions, tools, state, and an execution loop. The model can request an action; the runtime chooses whether to validate, authorize, execute, or stop.

**Memory:** LLM = inference; agent = governed application. **Trap:** Saying an LLM independently calls APIs.

### 2. When would you choose a workflow instead of an agent?

Choose a deterministic workflow when steps, rules, and outcomes are known: validate, fetch, calculate, respond. It is easier to test, bound, audit, and secure. Use agent judgment only where choosing among bounded options materially adds value.

**Memory:** Known path → workflow; uncertain diagnostic choice → constrained agent. **Trap:** Adding a model where a rules engine is clearer and cheaper.

### 3. How does LLM tool calling work internally?

The application sends tool names, descriptions, and schemas with context. The model emits a structured tool-call proposal; trusted code validates arguments, applies identity/policy/budgets, dispatches the implementation, and sends a structured result back for the final answer.

**Memory:** Bind → propose → validate → dispatch → result. **Trap:** Binding a tool is not executing it.

### 4. What is MCP, and how is it different from REST?

MCP lets an AI host connect to servers exposing selected tools, resources, and prompts. REST is a general HTTP service contract. An MCP server can wrap a subset of REST APIs, but it does not automatically expose them or solve authorization.

**Memory:** REST is a service interface; MCP is an AI integration convention. **Trap:** Calling MCP an LLM or security system.

### 5. What is RAG, and how do embeddings work?

RAG retrieves relevant source text at request time and gives it to the LLM as context. Embeddings are numeric vectors used for semantic similarity; they locate separately stored text, metadata, and citations. They are not decoded into the original document.

**Memory:** Vector finds; original text grounds. **Trap:** Keeping vectors but discarding source text and provenance.

### 6. What is the difference between conventional RAG and Agentic RAG?

Conventional RAG usually follows a known retrieval pipeline before generation. Agentic RAG lets a bounded workflow/model choose whether to retrieve, where to query, or whether more evidence is needed. Both need ACL filtering, citations, freshness controls, and limits.

**Memory:** Agentic changes routing, not truth or authorization. **Trap:** Treating agentic RAG as inherently reliable.

### 7. How do you prevent an agent from accessing unauthorized tools?

Pass verified principal, tenant, roles, scopes, and request context outside model text. Allowlist tools and arguments, enforce RBAC/ABAC/resource checks at dispatch, and require downstream services to re-authorize. Default deny, audit calls, and approval-gate sensitive actions.

**Memory:** Visible to model ≠ permitted to execute. **Trap:** Hiding a tool from the model as the only security control.

### 8. How does LangChain differ from LangGraph?

LangChain provides abstractions for models, tools, agents, middleware, and structured output. LangGraph is for explicit stateful graphs with nodes, edges, persistence, interrupts, and controlled loops. Direct LangGraph gives control for complex workflows; LangChain's agent runtime uses LangGraph primitives internally.

**Memory:** Chain/agent ergonomics; graph control. **Trap:** Assuming a framework removes state, policy, or failure design.

### 9. What are LangGraph states, nodes, and edges?

State is shared per-run data, often a `TypedDict`. Nodes are executable steps that return updates; edges define legal transitions, including conditional branches. `StateGraph` builds, `compile()` makes executable, and `invoke()` runs from `START` to `END`.

**Memory:** State = facts, node = work, edge = allowed movement. **Trap:** Treating `TypedDict` as runtime validation.

### 10. What is a reducer, and why is it needed?

A reducer defines how updates to the same state field merge. In parallel fan-out, two agents writing `findings` need a rule such as `Annotated[list[str], operator.add]`; otherwise default replacement is ambiguous.

**Memory:** Parallel same key → declare merge. **Trap:** List addition deduplicates or creates business precedence.

### 11. What happens when parallel nodes update the same state field?

Without a reducer LangGraph can raise `InvalidUpdateError`. Choose an explicit merge: accumulate, key by evidence ID, reject conflict, or use a deterministic custom reducer. Parallel writes to different keys do not have the same conflict.

**Memory:** Same key + parallel = merge policy. **Trap:** Treating graph merge semantics as Java synchronization.

### 12. What is a LangGraph checkpoint?

A checkpoint persists workflow state at execution boundaries under a `thread_id`, allowing recovery, inspection, and human-in-the-loop suspension. It does not make external side effects exactly once; a resumed interrupted node can run from its beginning.

**Memory:** Recovery state, not transaction commit. **Trap:** Putting a restart/payment before an interrupt without idempotency.

### 13. How do you implement human approval?

For a simple agent use approval-gated tool middleware such as `HumanInTheLoopMiddleware`. For a domain workflow, use an explicit approval node that interrupts, stores the exact action and hash durably, and resumes only after an authorized decision.

**Memory:** Requester asks; reviewer approves; runtime rechecks. **Trap:** Approving a vague action rather than immutable arguments.

### 14. How do you resume a paused workflow securely?

Resume the same durable `thread_id` with `Command(resume=...)` after authenticating the reviewer. Verify expiry, separation of duties, action hash, current permissions, tenant, and downstream authorization immediately before execution.

**Memory:** Persisted state ≠ persisted permission. **Trap:** Trusting an old approval after role, target, or arguments changed.

### 15. How do you implement multiple agents using subgraphs?

Give each specialist an internal workflow—fetch, analyze, return typed finding—and compile it as a child graph. The parent orchestrator invokes compatible subgraphs or adapters that map parent state to child inputs and child outputs back to parent state.

**Memory:** Specialist subgraph; parent owns coordination. **Trap:** Sharing one unstructured prompt across all specialists.

### 16. What is fan-out/fan-in?

Fan-out starts independent work in parallel; fan-in joins typed outputs before aggregation. Consumer-lag, throughput, and infrastructure specialists can run in parallel. The join needs state merge, deadlines, and partial-failure policy.

**Memory:** Split work, then join evidence. **Trap:** Assuming a fan-in turns exceptions into successful partial results.

### 17. How should an aggregator handle partial failures?

Read statuses such as `SUCCESS`, `FAILED`, `TIMEOUT`, `PARTIAL`, and `SKIPPED`, not prose alone. Distinguish “no issue found” from unavailable evidence, state what is missing, then retry, qualify, escalate, or block automation according to criticality.

**Memory:** No issue ≠ no result. **Trap:** Declaring root cause when a specialist timed out.

### 18. What is semantic evaluation?

Semantic evaluation judges meaning: relevance, consistency, groundedness, completeness, and unsupported claims. Unlike valid JSON or an allowed enum, it is not fully deterministic and needs a rubric, calibration, and often human-labelled examples.

**Memory:** Schema checks shape; semantic checks meaning. **Trap:** Equating similarity with factual correctness.

### 19. When is LLM-as-a-judge useful?

Use it when qualitative review of many generated answers is valuable and a rubric can be supplied—for example, evidence support and missing evidence. Keep hard constraints in code, calibrate against human review, and do not treat two models agreeing as proof.

**Memory:** Judge is a reviewer signal, not an oracle. **Trap:** Delegating authorization or hard invariants to it.

### 20. How do you prevent unsupported AI conclusions?

Require evidence references, a structured observation/hypothesis/confirmed-cause distinction, deterministic/domain checks, and an insufficient-evidence terminal state. If producer throughput is unknown, increasing lag alone does not prove producer overload.

**Memory:** No evidence → hypothesis or unknown. **Trap:** `CONFIRMED` with no evidence.

### 21. How do you implement bounded investigation loops?

Put attempts and evidence verdict in shared state, route conditionally to an investigation node only while an application-enforced `MAX_INVESTIGATIONS` remains, then qualify or escalate. Set recursion, time, tool-call, and cost budgets too.

**Memory:** Model suggests; code counts and stops. **Trap:** Confusing new-evidence investigation with transient-error retry.

### 22. How does LangGraph's retry policy work?

`RetryPolicy` configures repeat attempts for a failed graph node. Its current controls include `max_attempts` (including the first attempt), intervals/backoff/jitter, and `retry_on`; use it for a classified transient case such as a read-only metrics HTTP 503. It differs from one HTTP request retry and a LangChain tool retry, so coordinate total budgets to avoid amplification.

**Memory:** Node retry is one layer. **Trap:** Retrying authorization or validation failures.

### 23. How do you handle tool timeouts?

Set per-tool and overall deadlines, return a structured `TIMEOUT` or uncertain-outcome status, then decide whether retry is safe. Use backoff/jitter for transient reads, circuit breakers/bulkheads/rate limits for protection, and partial results when evidence is unavailable.

**Memory:** Timeout ≠ failure. **Trap:** Assuming a mutating API did nothing because its response timed out.

### 24. How do you avoid duplicated side effects during retries?

For a restart or payment, use a stable idempotency key/request ID, persist operation identity, expose status/reconciliation lookup, and retry only after checking outcome. Checkpoints resume workflow progress; they do not make downstream writes idempotent.

**Memory:** Retry ≠ safe. **Trap:** Generating a new idempotency key for every retry.

### 25. How do you make Agentic AI workflows production-ready?

Start narrow and retain deterministic policy boundaries. Add trusted identity, least privilege, validation, evidence/citations, typed partial failures, bounded loops/retries/timeouts/costs, idempotent mutation handling, durable state, approval gates, observability, evaluation, and independent load/security testing.

**Memory:** Govern, bound, observe, evaluate. **Trap:** Treating a successful demo as production readiness.

### 26. How would you design a payment incident investigation assistant?

Start with corporate SSO/OIDC, stateless FastAPI, a small read-only guarded tool set, structured
evidence results, and qualified cited reports. Add PostgreSQL checkpoints, bounded downstream
concurrency/RPM/TPM, observability, and a single tool-calling agent first. Fan out Kafka,
database, and infrastructure specialists only when it materially improves separability or
latency. Do not expose remediation tools for this requirement.

**Memory:** Read evidence; do not operate production. **Trap:** Equating 50 concurrent users with a need for multi-agent complexity.

### 27. How does RAG protect sensitive documents?

Authenticate the requester before retrieval, map trusted identity to tenant/role/attribute
filters, and apply those filters to each candidate document in the retrieval query. Preserve ACL
metadata/source permissions in sync, minimize results, and avoid leaking unavailable titles or
snippets. Tool-level permission to call search is necessary but does not replace document-level
authorization.

**Memory:** Tool access and document access are separate checks. **Trap:** Letting the LLM decide ACL filters.

### 28. What if the LLM returns 429 while a worker crashes?

Treat the 429 as a classified, bounded retry case: respect `Retry-After`, apply jitter, and
reserve capacity so retries do not amplify overload. A durable queue/runtime redelivers work to a
worker; that worker loads the persisted thread/checkpoint. Completed nodes can be reused, while
unfinished safe reads retry. For mutations, reconcile via a stable idempotency key before any
repeat.

**Memory:** Rate recovery and crash recovery are different layers. **Trap:** Adding unlimited retries at HTTP, tool, graph, and queue layers.

### 29. How does chat history survive separate HTTP requests?

The application stores conversation ownership/metadata and uses a stable LangGraph `thread_id`
for graph checkpoints across invocations. The graph must also deliberately keep and select
messages or structured summaries for the next prompt. Every endpoint authenticates the user and
checks conversation ownership; multiple pods share durable storage, not process memory.

**Memory:** Conversation ID is product identity; thread ID is graph persistence identity. **Trap:** Assuming a repeated thread ID automatically puts history in the model prompt.

### 30. How do you recover a failed graph without rerunning completed work?

Compile with a checkpointer and invoke with a stable `thread_id`. If a parallel super-step has a
successful Lag Agent and a failed Infrastructure Agent, the checkpointer can retain the successful
pending write. Reinvoke with `graph.invoke(None, config)` for the same thread; it reruns the
unfinished task and continues the aggregator. Use a persistent saver for process-crash recovery.

**Memory:** Same thread + durable pending writes. **Trap:** Calling `None` on a new/empty thread or expecting `InMemorySaver` to survive restart.

### 31. What are the limitations of distributed leases?

A lease can expire while a stale worker still runs; clock/network pauses and lost renewal create
overlap. A Redis lease may be useful for a specific short ownership problem, but it is not a
workflow scheduler, durable acceptance record, or idempotency guarantee. Use fencing tokens when
the protected downstream resource must reject stale holders, and use downstream idempotency for
effects.

**Memory:** Lease expiry does not stop a process. **Trap:** Treating a Redis lock as exactly-once execution.

### 32. How would you enforce global concurrency, RPM, and TPM?

Use local semaphores/bulkheads for per-pod in-flight model/tool calls, then an atomic shared
admission store or provider facility for account/model RPM and token reservations. Estimate
input, reserve maximum output, reject/queue when capacity is unavailable, and reconcile actual
usage after completion. Tag capacity by the provider's actual shared quota group.

**Memory:** Local protects a worker; shared admission protects a quota. **Trap:** Assuming API Gateway throttling sees internal fan-out.

### 33. Why might a separate model router be unnecessary?

If one model meets quality, latency, and cost needs, use it with deterministic routing/tool
execution and measure. A model router adds its own prompts, latency, cost, failure state, and
evaluation surface. Introduce routing only when evidence shows different request classes have
meaningfully different model requirements.

**Memory:** Measure a routing benefit. **Trap:** Using an LLM to decide every simple deterministic branch.

### 34. How do you evaluate plausible but incorrect production output?

Require citations/evidence IDs and deterministic checks for allowed tools, fields, policy, and
evidence existence. Build offline cases with known retrieval and root-cause outcomes, run canary
revisions, inspect sampled production traces, and calibrate any LLM judge against humans. Track
groundedness, evidence sufficiency, citation accuracy, regression, latency, and cost.

**Memory:** Valid shape is not truth. **Trap:** Treating a sampled post-response judge as a pre-release safety gate.

### 35. How do prompt caching, summarization, and model routing affect cost?

Stable eligible prompt prefixes may receive provider caching benefits; Redis response caching is a
different application concern. Summaries can reduce growing history but cost model calls and may
lose evidence, so retain provenance. Model routing can lower cost only if its own calls and
quality regressions do not exceed savings. Optimize cost per successful task, not a single token
price.

**Memory:** Stable prefix, validated summary, measured route. **Trap:** Adding all three before measuring the simple path.

### 36. How would you implement and test an AI incident assistant?

Use Pytest unit tests for deterministic validators and mocks at the LLM, monitoring, and MCP
boundaries. Run LangGraph integration tests for legal state transitions, retries, fan-in, and
checkpoint recovery; use a persistent environment for actual restart tests. Build a LangSmith
offline dataset from sanitized verified incidents and edge cases with frozen evidence, evaluate
candidate targets with code evaluators for evidence/status/citations and calibrated qualitative
review, then compare experiments. Gate CI on safety/regression thresholds, canary with redacted
tracing and expert sampling, and roll back on predeclared quality, access-control, latency, or
cost regressions.

**Memory:** TRACE → VALIDATE → EVALUATE → OPTIMIZE → ROLLOUT. **Trap:** Testing only the happy-path prose rather than tool failures, access denials, and insufficient evidence.

## Production scenario: incomplete Kafka evidence

Consumer lag is growing; consumer processing is stable; broker health is normal; producer throughput timed out. Say: “Available evidence rules out some infrastructure signals but does not confirm producer overload. Return `INSUFFICIENT_EVIDENCE`, retry or reconcile the read-only throughput query within budget, and do not automate a restart.”

## Architecture answer: read-only payment incident assistant

“For 500 internal engineers with 20–50 concurrent 10–60 second investigations, I would begin
with a stateless FastAPI service behind SSO/OIDC and a single guarded read-only tool-calling
agent. Tools independently authorize Kafka, database, infrastructure, and runbook access using
trusted user/resource context. If evidence is independently valuable and latency warrants it, I
would route to bounded parallel specialists and fan in typed evidence to an aggregator. Shared
PostgreSQL checkpoints provide recovery and conversation continuity; semaphores plus distributed
RPM/TPM admission protect providers. The report must cite evidence, distinguish confirmed causes
from hypotheses, and return uncertainty when a source is missing. I would not expose remediation
tools. More agents are justified only after measuring a benefit.”

## Mock interview feedback from this study session

These are learning-session assessments, **not production performance metrics**:

| Scenario | Technical | Communication |
| --- | ---: | ---: |
| AI architecture | 8.5/10 | 7.5/10 |
| RAG, MCP, security | 8/10 | 8/10 |
| Production reliability | 8/10 | 7.5/10 |
| Evaluation and costs | 8.5/10 | 8/10 |
| **Overall average** | **8.25/10** | **7.75/10** |

Improvement priorities:

- Justify architectural complexity rather than defaulting to multi-agent components.
- Distinguish routing, authorization, and model-selection responsibilities.
- Explain transient retries and insufficient-evidence investigation separately.
- Improve concise, structured interview delivery.
- Strengthen independent Python and LangGraph implementation fluency.
- Practice offline AI evaluations with expert-reviewed reference scenarios.

## Honest interview positioning and independent practice

Say: “I have studied and designed the architecture for RAG, MCP, LangChain/LangGraph, approval, and reliability. I can explain state graphs, reducers, partial failures, bounded loops, and authorization boundaries. I would not claim a production AI deployment or complete independent Python implementation until I have built and verified it.”

- [ ] Minimal authorized LangChain read-only tool agent
- [ ] LangGraph conditional route and typed state
- [ ] Parallel branches with reducer and partial-failure result
- [ ] Bounded investigation loop with safe terminal state
- [x] Guided `InMemorySaver` recovery exercise (guided completion; not a durable process-restart test)
- [ ] Durable checkpointer and HITL approval/resume test
- [ ] Fault classification, retry policy, timeout, and idempotent mutation exercise
- [ ] Pytest/LangGraph test suite and frozen-evidence LangSmith evaluation experiment
- [ ] Independent architecture interview explanation
