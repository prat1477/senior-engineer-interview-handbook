---
title: Agentic AI Foundations — Interview Companion
description: Fast revision for LLM tools, MCP, RAG, LangGraph, security, and production reliability.
status: in-progress
audience: advanced
tags: [interview, agentic-ai, langgraph, rag, mcp]
created: 2026-11-15
---

# Agentic AI Foundations — Interview Companion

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

## 25 senior interview questions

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

## Production scenario: incomplete Kafka evidence

Consumer lag is growing; consumer processing is stable; broker health is normal; producer throughput timed out. Say: “Available evidence rules out some infrastructure signals but does not confirm producer overload. Return `INSUFFICIENT_EVIDENCE`, retry or reconcile the read-only throughput query within budget, and do not automate a restart.”

## Honest interview positioning and independent practice

Say: “I have studied and designed the architecture for RAG, MCP, LangChain/LangGraph, approval, and reliability. I can explain state graphs, reducers, partial failures, bounded loops, and authorization boundaries. I would not claim a production AI deployment or complete independent Python implementation until I have built and verified it.”

- [ ] Minimal authorized LangChain read-only tool agent
- [ ] LangGraph conditional route and typed state
- [ ] Parallel branches with reducer and partial-failure result
- [ ] Bounded investigation loop with safe terminal state
- [ ] Durable checkpointer and HITL approval/resume test
- [ ] Fault classification, retry policy, timeout, and idempotent mutation exercise
- [ ] Independent architecture interview explanation
