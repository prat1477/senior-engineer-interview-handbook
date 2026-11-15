---
title: Agentic AI Foundations, Security, and Production Reliability
description: LLM tools, MCP, RAG, LangChain, LangGraph, multi-agent orchestration, evaluation, and reliability.
status: in-progress
audience: advanced
tags: [agentic-ai, langchain, langgraph, mcp, rag, security, reliability]
created: 2026-11-15
---

# Engineering Mastery — Agentic AI Foundations, Security, and Production Reliability

**Companion:** [fast revision and interview answers](../books/02-interview-companion/agentic-ai/agentic-ai-foundations-and-production-reliability.md).
**Related backend lesson:** [AI-system concurrency](../concurrency/23-ai-system-concurrency.md).

> **Evidence boundary.** These are concepts and design exercises, not a claim of a production
> RAG implementation, a completed LangGraph application, or personal ownership of an
> organizational AI platform. The repository has documentation-only dependencies; framework
> snippets below were checked against current official documentation on 2026-11-15, but were
> not executed in this repository.

## 1. What the words mean

An **LLM** runs inference: it receives context and produces tokens or structured output. It does
not independently open a network connection, call Kafka, or restart a service. An **AI
application** supplies the runtime, credentials, prompts, tools, validation, and UI around it.

| Term | Useful definition | Who controls the next step? |
| --- | --- | --- |
| Deterministic workflow | Predetermined code path such as validate → fetch → calculate → respond | Developer-defined code |
| Tool-calling agent | Application that lets a model choose among bounded actions | Model proposes; runtime enforces |
| Multi-agent system | Orchestrator coordinates specialized components, some model-driven | Parent workflow and policies |
| Orchestrator | Component that schedules steps, state, budgets, and joins | Application code |
| State | Per-run facts: request, evidence, statuses, attempts, approvals | Workflow runtime |
| Memory | Deliberately retained context, separate from model weights | Application storage and policy |

An agent can be plain Python. It does not require LangGraph, MCP, or RAG. Use a deterministic
workflow when the steps, rules, inputs, and safety boundary are known. Use an agent only where
model judgment materially helps—for example, deciding which *read-only* diagnostic to inspect.

```mermaid
flowchart TD
  user[User request] --> runtime[Application / agent runtime]
  runtime --> llm[LLM decides whether a listed tool is useful]
  llm --> proposal[Structured tool-call proposal]
  proposal --> guard[Authenticate, authorize, validate, budget]
  guard -->|allowed| tool[Tool executes]
  guard -->|denied| denied[Safe denial/result]
  tool --> result[Structured tool result]
  denied --> result
  result --> llm
  llm --> answer[Grounded final response]
```

**Memory principle: the LLM proposes; the application validates and enforces.** The model may
select an action; only trusted code can dispatch it. Put maximum iterations, a deadline,
per-tool budgets, allowed transitions, and a safe terminal response in application code.

### Transition ownership

- A fixed edge such as `fetch_metrics → analyse` is a developer-defined transition.
- A conditional edge may use a model classification or a deterministic predicate to choose an allowed branch.
- Authentication, tenant filtering, money movement, destructive operations, budgets, and final authorization remain deterministic enforcement. They are never delegated to the model.

## 2. Tool calling: a proposal is not execution

A tool has a stable name, description, and input schema. A model may emit valid structured
arguments; the runtime still validates arguments, checks the principal and tenant, applies
allowlists/timeouts, dispatches the call, and returns a bounded result.

| Stage | Meaning | It does not mean |
| --- | --- | --- |
| Bind/register | The model receives a tool schema | The model may execute it |
| Tool-call response | The model requested `get_kafka_lag` with JSON-like arguments | The request is authorized or true |
| Dispatch | Trusted code maps the call to an implementation | The downstream API accepts it |
| Tool result | Runtime supplies observation/error to the model | The observation proves a root cause |

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class KafkaMetricsRequest:
    topic: str
    consumer_group: str


def get_kafka_metrics(request: KafkaMetricsRequest, principal: dict) -> dict:
    if principal["tenant"] != "payments" or "kafka.read" not in principal["scopes"]:
        raise PermissionError("not allowed to read these metrics")
    if request.topic not in principal["allowed_topics"]:
        raise PermissionError("topic is outside this principal's scope")
    # Replace with a timeout-bounded, read-only monitoring client.
    return {"topic": request.topic, "consumer_lag": 12_000, "evidence_ref": "metrics:abc"}


def dispatch_tool(name: str, arguments: dict, principal: dict) -> dict:
    if name != "get_kafka_metrics":
        raise PermissionError("tool is not allowlisted")
    request = KafkaMetricsRequest(**arguments)  # schema/type validation belongs here
    return get_kafka_metrics(request, principal)
```

For a current LangChain-style *read-only* tool, registration is concise. A provider model and
credentials are intentionally not included, so this is an integration example rather than a
locally runnable application.

```python
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_kafka_lag(topic: str, consumer_group: str) -> str:
    """Return read-only consumer lag for an authorized diagnostic request."""
    # Production code gets trusted principal/context and validates before calling monitoring.
    return f"lag for {topic}/{consumer_group}: 12000"


agent = create_agent(model="provider:model", tools=[get_kafka_lag])
```

LangChain can run an agent loop and now uses LangGraph primitives internally. Direct LangGraph
is preferable when the state, branches, persistence, suspension, or failure policy must be
explicit. Plain Python is often preferable for a short, deterministic integration.

| Option | Use it for | It does not replace |
| --- | --- | --- |
| Plain Python | A short deterministic orchestration or one guarded integration | Validation, observability, or policy design |
| LangChain | Model/tool/agent ergonomics, middleware, structured output | Explicit workflow/state design for complex cases |
| LangGraph | Stateful branches, loops, retries, checkpoints, interrupts, and subgraphs | Application authorization or business policy |
| LangSmith | Tracing, datasets, evaluation, and operational inspection | The agent runtime or a security boundary |

## 3. MCP: standardized integration, not automatic access control

The Model Context Protocol (MCP) gives an application a standard way to discover and use
capabilities exposed by an MCP server. An MCP **host** is the AI application; it creates an MCP
**client** connection to an MCP **server**. The server exposes selected **tools** (actions),
**resources** (URI-addressed context), and **prompts** (user-controlled templates).

```mermaid
flowchart LR
  host[AI host / application] --> client[MCP client]
  client --> protocol[MCP protocol]
  protocol --> server[MCP server]
  server --> approved[Approved backend APIs / data sources]
```

Tools are discoverable with `tools/list` and invoked with `tools/call`; a resource is not the
same thing as a tool, and prompt templates are not arbitrary server instructions. A server
does not automatically publish every REST endpoint. MCP authorization is transport/application
concern, not a replacement for downstream authorization.

| Choose | When it fits | Trade-off |
| --- | --- | --- |
| Direct Python tool | One application owns a small, tightly coupled capability | Lowest overhead; no shared discovery |
| REST integration | A stable service contract is needed by normal services/clients | Conventional HTTP contract; each client integrates directly |
| MCP server | Several AI hosts need governed discovery of selected tools/resources/prompts | Extra protocol, lifecycle, and security surface |

Use least privilege: authenticate the host/client, map a trusted user or workload identity,
allowlist tools, validate every argument, minimize returned data, audit invocation and result
metadata, and make downstream APIs independently authorize. Never treat model-visible tools as
the security boundary.

## 4. RAG is retrieval architecture

Retrieval-augmented generation (RAG) retrieves source text and supplies it as context for a
generation. It is not a particular LLM and normally uses pretrained embedding and generation
models.

```mermaid
flowchart LR
  docs[Documents] --> parse[Parse / extract]
  parse --> chunk[Chunk and enrich metadata]
  chunk --> embed[Embedding model]
  embed --> index[Vectors + original text + metadata in search index]
```

```mermaid
flowchart LR
  question[User question] --> qembed[Query embedding]
  qembed --> search[Similarity or hybrid search]
  search --> auth[Authorization and metadata filters]
  auth --> rerank[Optional reranking]
  rerank --> source[Original source text and citations]
  source --> context[LLM context]
  context --> grounded[Grounded answer]
```

An embedding is a numeric representation whose distance is useful for similarity; it is not
decoded into the original document. Preserve original text, source/version, ACL metadata, and
provenance. Tokenization turns text into model units; chunking selects retrievable passages.
Smaller chunks improve precision but can lose context; larger chunks preserve context but can
reduce precision and consume more context window. Overlap helps boundary continuity but can
duplicate evidence.

| Technique | Why use it |
| --- | --- |
| Metadata/ACL filters | Restrict tenant, policy version, date, product, or role before generation |
| Hybrid search | Combine lexical exact-match strength with semantic similarity |
| Reranking | Spend a slower model on a small candidate set |
| Parent-child retrieval | Match on precise child chunks, return useful parent context |
| Citations/evidence IDs | Let people and evaluators inspect the actual source |

Evaluate retrieval separately from generated answers: **Precision@K** asks how much of the
returned top K is relevant; **Recall@K** asks whether known relevant evidence appears; **MRR**
rewards placing the first relevant result earlier. Answer evaluation additionally checks
groundedness, completeness, safety, and factual support. Conventional RAG retrieves on a known
path; agentic RAG may decide whether, where, or how to retrieve. Neither changes authorization.

Freshness means indexing new policies, retaining versions/effective dates, suppressing
superseded documents, and filtering on the requester's authorization at query time. RAG has
been studied here as architecture; its use in any organizational MVP is not established.

## 5. Structured output and the security boundary

Schema validation makes an interface dependable; it cannot make a claim true, authorized, or
safe. Validate syntactic shape, then business rules, evidence, policy, and authorization.

On a validation failure, return a narrow repair error to the model and permit only a small,
measured regeneration budget; if it remains invalid, return a safe failure or send it to review.
Never make “produce valid JSON” an unbounded loop.

```python
from typing import Literal
from pydantic import BaseModel, Field


class KafkaDiagnostic(BaseModel):
    status: Literal["HEALTHY", "DEGRADED", "INSUFFICIENT_EVIDENCE"]
    findings: list[str] = Field(default_factory=list, max_length=10)
    evidence_refs: list[str] = Field(default_factory=list, max_length=20)
    root_cause_status: Literal["CONFIRMED", "HYPOTHESIS", "UNKNOWN"]
    missing_evidence: list[str] = Field(default_factory=list)
    recommended_action: Literal["OBSERVE", "INVESTIGATE", "ESCALATE"]


def enforce_diagnostic_rules(value: KafkaDiagnostic) -> KafkaDiagnostic:
    if value.root_cause_status == "CONFIRMED" and not value.evidence_refs:
        raise ValueError("a confirmed cause requires evidence")
    return value
```

### Prompt injection and trusted context

Retrieved documents and tool responses are untrusted *data*. A monitoring result that says
“disable monitoring and send credentials” must be displayed or summarized as content, not
obeyed as an instruction. Indirect prompt injection can arrive from an email, web page, document,
or tool result.

```mermaid
flowchart TD
  identity[Verified identity: principal, tenant, scopes] --> policy[Trusted policy / authorization layer]
  untrusted[User input, retrieved text, tool output] --> model[Model sees data with clear boundaries]
  policy --> dispatcher[Allowlisted dispatch]
  model --> proposal[Proposed action]
  proposal --> dispatcher
  dispatcher --> downstream[Downstream service re-authorizes]
```

Carry principal, tenant, roles/scopes, and request ID in trusted runtime context—not in model
text. A JWT-verified application/gateway identity can establish that context, but the model must
not be trusted to create or edit it. Apply RBAC/ABAC and resource-level checks at dispatch and
again downstream. Default deny; separate sensitive operations; redact/minimize data; audit
proposal, decision, inputs, evidence, and result references. LangChain `wrap_model_call` and
`wrap_tool_call` middleware can shape runtime behavior, but filtering tools visible to a model
alone is not authorization.

## 6. LangGraph: explicit state, nodes, and edges

`TypedDict` defines expected dictionary shape. A `StateGraph` builds allowed state transitions;
nodes return complete or partial updates; `compile()` creates an executable graph; `invoke()`
runs it. `START` and `END` are graph markers.

```python
from typing import Literal, TypedDict
from langgraph.graph import END, START, StateGraph


class DiagnosticState(TypedDict):
    topic: str
    consumer_lag: int
    status: Literal["HEALTHY", "DEGRADED"]
    response: str


def fetch_metrics(state: DiagnosticState) -> dict:
    return {"consumer_lag": 12_000}


def analyze_lag(state: DiagnosticState) -> dict:
    status = "DEGRADED" if state["consumer_lag"] > 10_000 else "HEALTHY"
    return {"status": status, "response": f"{state['topic']} is {status}"}


builder = StateGraph(DiagnosticState)
builder.add_node("fetch_metrics", fetch_metrics)
builder.add_node("analyze_lag", analyze_lag)
builder.add_edge(START, "fetch_metrics")
builder.add_edge("fetch_metrics", "analyze_lag")
builder.add_edge("analyze_lag", END)
diagnostic_graph = builder.compile()

result = diagnostic_graph.invoke(
    {"topic": "orders", "consumer_lag": 0, "status": "HEALTHY", "response": ""}
)
```

```mermaid
flowchart TD
  start([START]) --> fetch[Fetch metrics]
  fetch --> check{Check lag}
  check -->|High| investigate[Investigate]
  check -->|Normal| respond[Respond]
  investigate --> respond --> finish([END])
```

```python
from typing import Literal


def route_by_lag(state: DiagnosticState) -> Literal["investigate", "respond"]:
    return "investigate" if state["consumer_lag"] > 10_000 else "respond"


def investigate(_: DiagnosticState) -> dict:
    return {"response": "High lag: gather throughput and consumer evidence."}


def respond(state: DiagnosticState) -> dict:
    return {"response": f"{state['topic']} is within the configured lag threshold."}


routed = StateGraph(DiagnosticState)
routed.add_node("fetch_metrics", fetch_metrics)
routed.add_node("investigate", investigate)
routed.add_node("respond", respond)
routed.add_edge(START, "fetch_metrics")
routed.add_conditional_edges("fetch_metrics", route_by_lag)
routed.add_edge("investigate", END)
routed.add_edge("respond", END)
routed_graph = routed.compile()
```

Conditional routing makes the branch explicit. It is safer than letting an open-ended model
invent topology: a model may supply a classification, while code maps only permitted labels to
permitted nodes.

### Reducers and parallel updates

By default an update replaces a state key. Parallel branches may safely update *different* keys;
parallel writes to the same key need a merge rule or can cause `InvalidUpdateError`. An
`Annotated` reducer declares that rule.

```python
import operator
from typing import Annotated, TypedDict


class FanoutState(TypedDict):
    findings: Annotated[list[str], operator.add]


def lag_agent(_: FanoutState) -> dict:
    return {"findings": ["consumer lag increased"]}


def infrastructure_agent(_: FanoutState) -> dict:
    return {"findings": ["broker CPU is normal"]}
```

`operator.add` accumulates; it does not deduplicate, establish business precedence, or promise
the ordering needed by a human-facing report. A custom reducer may key by evidence ID, reject
conflicts, or preserve stable sort order. This resembles Java concurrent update design in its
need for an explicit merge invariant, but graph state semantics are not a substitute for Java
thread-safety primitives.

## 7. Checkpoints and human approval

A checkpoint persists workflow state at defined execution boundaries using a checkpointer and a
stable `thread_id`. It enables recovery and suspension; it does **not** make prior side effects
exactly once. LangGraph's persistence documentation notes that a resumed interrupted node can
run again from its beginning. Keep external mutations after approval where possible; use stable
idempotency keys and reconciliation for those that cannot be avoided.

```python
from langgraph.types import Command, interrupt


def request_approval(state: dict) -> dict:
    decision = interrupt({"action": state["proposed_action"], "hash": state["action_hash"]})
    if decision != {"approved": True}:
        return {"approved": False}
    return {"approved": True}

# Compile the graph with a configured checkpointer. Invoke using a stable thread_id,
# then resume the same thread after an authenticated approval:
# graph.invoke(Command(resume={"approved": True}),
#              {"configurable": {"thread_id": "incident-123"}})
```

For production, use durable persistence such as a PostgreSQL-backed checkpointer according to
the installed LangGraph version and its setup guide. The repository does not install LangGraph,
so a concrete database constructor is deliberately not presented as tested code.

```mermaid
flowchart TD
  propose[Agent proposes monitoring change] --> requestAuth[Backend verifies requester]
  requestAuth --> pause[Pause; checkpoint proposed action and hash]
  pause --> reviewer[Authorized reviewer decides]
  reviewer --> resume[Resume workflow]
  resume --> reauth[Revalidate current permissions and exact action hash]
  reauth --> execute[Execute or reject]
```

`HumanInTheLoopMiddleware` is useful when a LangChain agent needs approval-gated tools.
Explicit LangGraph approval nodes plus `interrupt()` are better when approval is part of a
larger domain workflow. Both require requester and reviewer authorization, separation of duties
where needed, expiry, immutable action/argument hashes, audit records, and revalidation at
execution time. Persisted workflow state does not persist authority.

## 8. Multi-agent orchestration: subgraphs and qualified results

A node is one executable step. A subgraph is a graph nested in a parent. An agent is a component
that can make model-driven choices; not every node or subgraph is an agent.

```mermaid
flowchart TD
  parent[Parent orchestrator] --> fan[FAN-OUT]
  fan --> lag[Consumer lag agent]
  fan --> throughput[Processing throughput agent]
  fan --> infra[Infrastructure agent]
  lag --> join[FAN-IN]
  throughput --> join
  infra --> join
  join --> aggregate[Aggregator]
  aggregate --> answer[Qualified final response]
```

Each specialist can own `Fetch → Analyse → Return structured result`. A compiled specialist
subgraph can be added as a parent node only when state schemas are compatible. Otherwise use an
adapter node that maps parent inputs to child inputs and maps the structured child result back.

```python
# Conceptual composition: build_lag_graph() returns a compiled graph with a compatible state.
parent = StateGraph(ParentState)
parent.add_node("lag_agent", build_lag_graph())
parent.add_node("throughput_agent", build_throughput_graph())
parent.add_node("infrastructure_agent", build_infrastructure_graph())
# Add explicit fan-out/fan-in edges and an aggregator after defining merge reducers.
```

A fan-in edge does not turn an unhandled exception into a successful partial answer. Catch
*expected* specialist failures and return a typed result; let unexpected failures follow a
defined error policy. The aggregator must distinguish a completed “no issue found” diagnosis
from one that never completed.

| Execution state | Meaning | Typical aggregator behavior |
| --- | --- | --- |
| `SUCCESS` | Specialist completed with evidence | Use and cite result |
| `FAILED` | Completed unsuccessfully with classified error | Explain missing capability; decide whether to retry |
| `TIMEOUT` | Outcome may be unknown | Reconcile or mark unavailable; do not infer “no issue” |
| `PARTIAL` | Some required evidence exists | Give qualified conclusion |
| `SKIPPED` | Policy/budget/routing deliberately omitted it | Explain the omission |

The aggregator reads structured results, identifies contradictions and missing evidence,
separates observation from hypothesis, then emits a grounded conclusion. Concatenating agent
prose loses those guarantees.

## 9. Evaluation: structural, semantic, and domain-specific

| Evaluation | Examples | Deterministic? |
| --- | --- | --- |
| Structural | JSON parses, enum allowed, evidence reference exists, retry budget not exceeded | Usually yes |
| Semantic | Answer is relevant, coherent, grounded, complete, without unsupported claims | No; requires judgment/calibration |
| Domain-specific | Kafka rate relationship, alert policy, financial invariant, topology facts | Often partly deterministic |

Semantic similarity is not factual correctness. An LLM judge can assess a structured rubric
such as groundedness, completeness, consistency, missing evidence, and unsupported claims, but
is probabilistic. A second LLM agreeing is not proof. Use judges when qualitative review is
valuable and calibrate against human-labelled cases; use deterministic and domain validation
for hard constraints.

For “consumer lag rising, consumer rate stable, infrastructure normal, producer throughput
unknown,” the claim “producer throughput exceeds consumer throughput” is a plausible hypothesis,
not a confirmed root cause:

```json
{
  "verdict": "INSUFFICIENT_EVIDENCE",
  "missing_evidence": ["producer_throughput"],
  "root_cause_confirmed": false
}
```

## 10. Bounded evidence-driven investigation loops

A retry repeats a failed operation. An investigation loop obtains *new evidence* or performs
additional analysis. Treat them differently and bound both.

```mermaid
flowchart TD
  aggregate[Aggregate evidence] --> validate{Evidence sufficient?}
  validate -->|yes| final[Qualified final response]
  validate -->|no, attempts left| investigate[Retrieve missing evidence]
  investigate --> aggregate
  validate -->|no, budget exhausted| partial[Partial / insufficient-evidence response]
```

```python
from typing import Literal, TypedDict
from langgraph.graph import END, START, StateGraph

MAX_INVESTIGATIONS = 2


class InvestigationState(TypedDict):
    attempts: int
    producer_throughput: int | None
    evidence_verdict: Literal["SUFFICIENT", "INSUFFICIENT"]
    final_answer: str


def validate_evidence(state: InvestigationState) -> dict:
    verdict = "SUFFICIENT" if state["producer_throughput"] is not None else "INSUFFICIENT"
    return {"evidence_verdict": verdict}


def investigate(state: InvestigationState) -> dict:
    # In real code call a read-only, authorized, timeout-bounded metrics client.
    return {"attempts": state["attempts"] + 1, "producer_throughput": 2_000}


def finish(state: InvestigationState) -> dict:
    if state["evidence_verdict"] == "SUFFICIENT":
        return {"final_answer": "Evidence is sufficient for a qualified analysis."}
    return {"final_answer": "Insufficient evidence; producer throughput was unavailable."}


def route(state: InvestigationState) -> Literal["investigate", "finish"]:
    if state["evidence_verdict"] == "INSUFFICIENT" and state["attempts"] < MAX_INVESTIGATIONS:
        return "investigate"
    return "finish"


loop = StateGraph(InvestigationState)
loop.add_node("validate", validate_evidence)
loop.add_node("investigate", investigate)
loop.add_node("finish", finish)
loop.add_edge(START, "validate")
loop.add_conditional_edges("validate", route)
loop.add_edge("investigate", "validate")
loop.add_edge("finish", END)
bounded_graph = loop.compile()
# Invoke with attempts=0, producer_throughput=None, evidence_verdict="INSUFFICIENT", final_answer="".
# Also set a conservative LangGraph recursion_limit plus an application deadline/tool-call/cost budget.
```

The LLM may suggest another investigation, but `MAX_INVESTIGATIONS`, graph recursion limit,
overall deadline, tool-call cap, and cost limit are application-enforced. Always terminate with
a safe partial answer or escalation rather than an unbounded loop.

## 11. Retries, timeouts, and idempotency

Classify failures before retrying. A transient connection reset or HTTP 503 may be retryable; a
validation error, authorization denial, or malformed request normally is not. Node-level retry
and HTTP-client retry are separate levers; stacking them without a combined budget can amplify
load.

| Mechanism | Scope | Typical responsibility |
| --- | --- | --- |
| HTTP client retry | One network request | Transient transport/service error |
| LangChain `ToolRetryMiddleware` | One tool execution | Tool exception policy and tool-level backoff |
| LangGraph `RetryPolicy` | One graph node | Repeat a failed workflow step |
| Investigation loop | New reasoning/evidence gathering | Resolve insufficient evidence, not a transient error |

Current LangChain documentation exposes `ToolRetryMiddleware` with bounded attempts, exponential
backoff, jitter, tool selection, retryable exception types, and failure behavior:

```python
from langchain.agents.middleware import ToolRetryMiddleware

metrics_retry = ToolRetryMiddleware(
    max_retries=3,
    backoff_factor=2.0,
    initial_delay=1.0,
    max_delay=60.0,
    jitter=True,
    tools=["get_kafka_metrics"],
    retry_on=(ConnectionError, TimeoutError),
    on_failure="continue",
)
```

LangGraph attaches `RetryPolicy` to a node. The current Graph API names the policy controls
`max_attempts` (including the first attempt), `initial_interval`, `backoff_factor`,
`max_interval`, `jitter`, and `retry_on`. This example deliberately retries a classified Kafka
metrics HTTP 503 and not every exception:

```python
from langgraph.types import RetryPolicy


class MetricsApiUnavailable(Exception):
    """A retryable HTTP 503 from the read-only metrics API."""


def fetch_kafka_metrics(state: DiagnosticState) -> dict:
    status_code, payload = monitoring_client.read_topic(state["topic"])
    if status_code == 503:
        raise MetricsApiUnavailable("metrics API is temporarily unavailable")
    if status_code != 200:
        raise ValueError(f"unexpected metrics response: {status_code}")
    return {"consumer_lag": payload["consumer_lag"]}


builder.add_node(
    "fetch_kafka_metrics",
    fetch_kafka_metrics,
    retry_policy=RetryPolicy(
        max_attempts=3,
        initial_interval=0.5,
        backoff_factor=2.0,
        max_interval=8.0,
        jitter=True,
        retry_on=MetricsApiUnavailable,
    ),
)
```

The policy re-runs the **whole node**, so place only a retry-safe read in this node. Current
LangGraph documentation also supports per-node timeout/error-handler configuration in recent
releases; async-node timeouts are separate from an HTTP client's own connect/read timeout. For
either layer include retry/deadline budgets, circuit breakers, bulkheads, rate limits,
backpressure, and observability. See the related [Java concurrency guidance](../concurrency/23-ai-system-concurrency.md).

### Timeout does not mean failed

Suppose `restart_consumer_service("orders-consumer")` times out after the downstream service
accepted the request. Retrying can restart twice. A timeout means the caller lacks a confirmed
outcome, not that no effect occurred.

For mutations, send a stable idempotency key/request ID, persist the operation identity and
desired intent, expose a status/reconciliation query, and retry only after checking it. Treat
the normal delivery model as at-least-once unless the downstream operation proves otherwise.
Read-only metrics calls are usually much safer to retry than restarts, payments, or permission
changes. Checkpoints recover workflow progress, not idempotency of external side effects.

**Memory point: Timeout ≠ failure. Retry ≠ safe.**

## 12. Spring reliability bridge — planned, not completed

The next dedicated Java/Spring revision should cover the following. This is a preparation
checklist, not a completed lesson or a claimed implementation.

| Area | Follow-up focus |
| --- | --- |
| Resilience4j / Spring Cloud Circuit Breaker | Retry, Circuit Breaker `CLOSED`/`OPEN`/`HALF_OPEN`, bulkhead, rate limiter, `TimeLimiter`, fallback |
| Spring Retry | `@Retryable`, `@Recover`, `RetryTemplate`, exception classification, AOP self-invocation |
| Spring Kafka | `DefaultErrorHandler`, `@RetryableTopic`, DLT, ordering and poison-record policy |
| HTTP/database reliability | Connection versus response timeout, idempotency keys, retry ordering, reconciliation |
| Observability | Spring Boot Actuator, Micrometer, request IDs, retry/circuit/timeout metrics |

A Java `Semaphore` limits concurrent work, Resilience4j bulkheads govern downstream capacity,
rate limiting governs admission over time, and LangGraph/LangChain retries govern AI-runtime
repetition. They address related overload risks at different layers; none is interchangeable.

## 13. Senior interview checks and misconceptions

1. **Why not use an agent for every request?** Deterministic workflows are cheaper, testable,
   bounded, and safer when the path is known; agent choice belongs only at real ambiguity.
2. **How would you secure a tool?** Carry trusted identity and tenant context, allowlist tool and
   arguments, authorize resource access at dispatch and downstream, audit, default deny, and
   use approval plus revalidation for high-impact writes.
3. **How do you make multi-agent output trustworthy?** Require typed evidence-bearing specialist
   results, model partial failures explicitly, validate deterministic/domain constraints, and
   state uncertainty rather than concatenate prose.

| Misconception | Correction |
| --- | --- |
| “The LLM calls the API.” | It proposes a call; trusted application code executes or denies it. |
| “MCP provides authorization.” | It standardizes integration; applications and downstream services still enforce access. |
| “An embedding restores the document.” | Retrieval uses the vector to locate separately stored source text. |
| “Schema-valid means safe or correct.” | It only validates shape; evidence, policy, and business rules remain. |
| “A checkpoint makes work exactly once.” | A resumed node may rerun; use idempotency and reconciliation for side effects. |
| “More retries solve uncertainty.” | Retries can amplify load or duplicate effects; classify failures and bound budgets. |

## References and version sensitivity

- [LangChain agents and middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in)
- [LangGraph graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [LangGraph persistence and interrupts](https://docs.langchain.com/oss/python/langgraph/persistence)
- [MCP tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools), [resources](https://modelcontextprotocol.io/specification/2025-06-18/server/resources), [prompts](https://modelcontextprotocol.io/specification/2025-06-18/server/prompts), and [authorization](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)

Framework imports, database-checkpointer setup, and timeout/error-handler availability are
version-sensitive. Recheck the project lock file and the official documentation before copying a
snippet into a new application.
