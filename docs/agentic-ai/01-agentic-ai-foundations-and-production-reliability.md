---
title: Agentic AI Foundations, Architecture, and Production Reliability
description: LLMs and embeddings, RAG, LangChain, MCP, LangGraph, durable execution, capacity controls, evaluation, and interview architecture.
status: in-progress
audience: advanced
tags: [agentic-ai, llm, embeddings, langchain, langgraph, mcp, rag, security, reliability]
created: 2026-11-15
---

# Engineering Mastery — Agentic AI Foundations, Architecture, and Production Reliability

**Companion:** [fast revision and interview answers](../books/02-interview-companion/agentic-ai/agentic-ai-foundations-and-production-reliability.md).
**Related backend lesson:** [AI-system concurrency](../concurrency/23-ai-system-concurrency.md).

> **Evidence boundary.** These are concepts and design exercises, not a claim of a production
> RAG implementation, a completed LangGraph application, or personal ownership of an
> organizational AI platform. The repository has documentation-only dependencies; framework
> snippets below were checked against current official documentation on 2026-11-15, but were
> not executed in this repository.

## 1. LLM fundamentals and the application boundary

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

### From text to a next token

An LLM is a neural network trained to estimate a probability distribution for the next token
given prior tokens. It is a **generative** model: its useful output is a sequence of new tokens,
not a nearest-neighbour lookup. An embedding model is an encoder trained to map text to a fixed
length numeric vector whose geometry makes semantically related text tend to be nearby. It does
not generate a support answer, call a tool, or recover the original document from the vector.

| Item | Generative LLM | Embedding model |
| --- | --- | --- |
| Input | Text/messages, tools, retrieved context | Text passage or query |
| Primary output | One or more generated tokens / structured response | One vector of numbers |
| Typical purpose | Explain, extract, plan, write, choose a bounded tool | Search, clustering, deduplication, semantic chunking |
| Cost unit to watch | Input and output tokens | Input tokens and stored/vector-query capacity |
| Kafka example | Explain evidence for rising consumer lag | Find runbook passages about `max.poll.interval.ms` even when wording differs |

The conceptual execution path is:

1. A **tokenizer** converts characters into token IDs. A token is a model-specific unit—not
   reliably a word or a Java `char`.
2. A learned lookup table turns each ID into an initial token embedding. Positional information
   is also supplied so the model can distinguish order.
3. Transformer layers use **self-attention**: each token representation can weight useful other
   tokens in the context. The vectors become *contextual*; the meaning of `lag` in a Kafka
   question differs from `lag` in a database-replica question.
4. A final layer scores candidate next-token IDs. Decoding chooses one according to a policy
   such as greedy selection, sampling, or constrained structured output, appends it, and repeats
   autoregressively.

```mermaid
flowchart LR
  text["Kafka lag is rising"] --> tokenize[Tokenizer]
  tokenize --> ids[Token IDs]
  ids --> learned[Learned token + position embeddings]
  learned --> transformer[Transformer self-attention layers]
  transformer --> contextual[Contextual token representations]
  contextual --> logits[Next-token scores]
  logits --> decode[Decode one token]
  decode --> loop[Append and repeat until stop]
```

Pre-training on broad corpora teaches regularities of language, code, facts, and multi-step
patterns through next-token prediction. Instruction tuning, preference optimization, tool-use
examples, and post-training safety work shape how that capability is expressed. This can look
like reasoning because the model can compose learned patterns across a prompt, but it is not a
deterministic proof engine and it has no guaranteed access to current system state.

**Cosine similarity is not LLM reasoning.** Cosine similarity compares two completed vectors;
it can retrieve a runbook sentence similar to a query. Transformer inference repeatedly builds
context-dependent representations and predicts the next token. Both use vectors internally, but
retrieval is not an explanation and a fluent explanation is not evidence.

For example, a retrieved Kafka runbook may mention a large lag after a rebalance. The LLM may
plausibly claim that the rebalance caused today's lag, but deterministic application code must
still validate the consumer-group identity, timestamp, lag trend, rebalance event, and any
domain threshold. Learned capability proposes an interpretation; business validation decides
whether it is acceptable to present as a confirmed finding.

### Token and vector accounting

- **Input tokens** are the system/developer instructions, user text, tool schemas, history, and
  retrieved context sent to a generative model.
- **Output tokens** are tokens the generative model produces, including a tool-call proposal
  where the provider accounts for it that way.
- **Embedding output vectors** are a model's fixed-size numerical representation of each input
  passage/query. They are not input/output generation tokens, even though embedding providers
  commonly bill for the input tokens used to make them.

Treat model output as an untrusted, probabilistic proposal. Parse it, validate its schema and
business meaning, require evidence for factual claims, and keep authorization, invariants, and
side effects in deterministic code.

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

### LangChain building blocks and middleware

LangChain is application ergonomics, not a replacement for an application architecture:

| Building block | Role | Production boundary |
| --- | --- | --- |
| Model | A chat/LLM interface that receives messages and may return content or tool calls | Provider quota, model choice, prompt version, data handling |
| Messages | Typed conversational input/output such as system, human, AI, and tool messages | Decide what history and retrieved evidence may enter the prompt |
| `@tool` | Converts a Python function and its type hints/docstring into a model-visible schema | Registration exposes a proposal surface; dispatcher still authorizes execution |
| Runnable | Composable invocation interface (`invoke`, `ainvoke`, batch/stream where supported) | Bound concurrency and timeouts around expensive downstream work |
| `create_agent` | Builds the standard model → tool → model loop | Good default for a small tool set; not an authorization system |
| Middleware | Hooks around model/tool lifecycle | Good for policy enforcement, telemetry, limits, retries, or formatting—not for trusting model identity |

A tool call is a typed **proposal**. The Python function, REST endpoint, and MCP tool are
different layers:

| Thing | What it is | Example |
| --- | --- | --- |
| Python function | In-process implementation unit | `get_kafka_metrics(topic, group)` |
| REST endpoint | Network service contract invoked over HTTP | `GET /metrics/kafka?topic=orders` |
| MCP tool | Discoverable AI-facing schema/operation exposed by an MCP server | `get_kafka_metrics` from a monitoring MCP server |
| LLM tool call | Model output requesting a named operation with JSON-like arguments | `{name: "get_kafka_metrics", args: {...}}` |

The last row is not a network call. An application may implement it with a local function, an
HTTP client, an MCP client, or a queue. It should use trusted runtime context (principal, tenant,
request ID, deadlines) rather than accepting those values from model-generated arguments.

The agent middleware lifecycle can implement cross-cutting controls. `wrap_model_call` can
select an approved model or attach tracing/limits before and after a model invocation;
`wrap_tool_call` can validate invocation context, set timeouts, translate expected failures to
safe tool results, and log decisions. Other hooks can alter prompts or post-process output.
Regardless of hook names or framework version, apply the same ordering:

```text
authenticate -> select allowed tools -> validate arguments -> authorize resource ->
apply deadline/budget -> execute -> validate/minimize result -> record audit evidence
```

Runtime authorization must be independently enforced at tool dispatch and, for sensitive data,
again by the downstream service. The model never establishes, extends, or self-certifies its
own permissions. Tool visibility is usability guidance; it is not the policy decision.

For read-only monitoring calls, set a connect/read timeout, restrict result size, classify only
transient failures for retry, and return a structured error such as `TIMEOUT` or `DENIED` to the
agent. Do not let model text decide retry count, backoff, or a request's authorization scope.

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

### A governed monitoring MCP server

An incident-assistant MCP server might deliberately expose only the following read-only tools:

| Tool | Narrow purpose | Essential controls |
| --- | --- | --- |
| `get_kafka_metrics` | Lag, throughput, rebalance, and consumer health for an authorized topic/group | Tenant/topic ABAC, time range cap, sampling/redaction |
| `get_database_metrics` | Connection, latency, replica-lag, and error-rate evidence | Database/resource scope, no SQL execution, result-size cap |
| `get_infrastructure_health` | Service/pod/node health in an approved environment | Environment allowlist, no mutate/restart capability |
| `search_runbooks` | Search approved operational documentation | Document ACL filtering, provenance/version returned with passages |

```mermaid
sequenceDiagram
  participant H as AI host
  participant C as MCP client
  participant S as Monitoring MCP server
  participant P as Policy / identity service
  participant M as Metrics or runbook system
  H->>C: select an allowed capability
  C->>S: tools/list or tools/call(arguments)
  S->>P: validate host + propagated principal + resource
  P-->>S: allow only scoped request
  S->>M: read-only, timeout-bounded query
  M-->>S: minimized evidence + source reference
  S-->>C: structured result or classified denial/error
  C-->>H: tool result becomes model context
```

MCP is worthwhile when more than one AI host needs the same curated capabilities, schemas,
discovery, and audit boundary. A direct Python/HTTP integration is simpler for one service that
owns a few stable calls. Avoid exposing every internal API because each exposed tool becomes a
model-influenced action surface, adds prompt-injection risk, and enlarges review/audit work.
MCP standardizes AI-facing interfaces; it neither replaces monitoring systems nor removes their
authorization, rate limits, service identities, or audit obligations.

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

### Chunk boundaries are an information-retrieval decision

The ordinary ingestion flow is **parse → clean → create chunks → create final chunk embeddings
→ index text, metadata, and vectors**. The chunking strategy is a recall/precision, context,
latency, and cost trade-off:

| Strategy | Strength | Failure mode / trade-off |
| --- | --- | --- |
| Fixed-size with overlap | Predictable and simple baseline | Can split a table, heading, or causal explanation in half; overlap duplicates tokens |
| Recursive splitting | Uses progressively smaller separators such as headings, paragraphs, then sentences | Better than raw fixed size but still syntax-driven |
| Structure-aware | Keeps a heading, table, function, or FAQ answer with its local context | Parser and document-specific rules are required |
| Semantic chunking | Places boundaries where neighbouring passage meaning changes | Adds embedding passes, thresholds, and evaluation work |
| Parent-child | Index small child passages but return a larger parent section | More metadata/storage and parent selection logic |

Semantic chunking corrects a common oversimplification: **final index chunking need not happen
before every embedding operation.** The sequence is:

1. Split a document into sentences or small candidate passages.
2. Embed neighbouring candidates (or short windows of them).
3. Compare neighbouring vectors with a similarity/distance measure.
4. Treat a notable semantic discontinuity, subject to size thresholds, as a candidate boundary.
5. Join candidates between boundaries into final chunks.
6. Generate final-chunk embeddings, or deliberately reuse appropriately designed embeddings.
7. Store final text, vectors, source/version/ACL metadata, and citation anchors in the index.

```mermaid
flowchart LR
  raw[Parsed document] --> candidates[Sentences / candidate passages]
  candidates --> localembed[Embed neighbouring candidates]
  localembed --> compare[Compare semantic distance]
  compare --> boundary{Meaning changed enough?}
  boundary -->|yes| chunks[Close current chunk; start next]
  boundary -->|no| chunks
  chunks --> finalembed[Embed final retrieval chunks]
  finalembed --> index[Vector index + text + source/ACL metadata]
```

Consider these passages in one operations document:

```text
Kafka consumers are falling behind after a rebalance. Inspect assigned partitions,
poll duration, and processing throughput before changing consumer count.

The payments database reports replica lag. Inspect WAL apply delay, replica CPU,
and the read-after-write requirement before moving traffic.
```

The first two Kafka sentences should usually remain together even if their word count reaches a
fixed boundary. The transition to database replica behaviour is a semantic boundary. The
embedding model can represent that difference because its vector transformation was learned
from language patterns during training; the numbers are a learned representation, not manually
assigned topic labels.

### Retrieval, security, and answer grounding

At query time, embed the question and retrieve candidates using vector similarity (often cosine
similarity). Use hybrid retrieval where keyword constraints such as a Kafka topic name matter,
apply authorized metadata filters *before* result exposure, retrieve top-K, then optionally
rerank the small candidate set. The application gives the generator source text—not vectors
alone—with citations, document version, and effective date.

Security-trimmed retrieval needs two separate protections:

1. **Tool-level authorization** decides whether the caller may invoke `search_runbooks` at all.
2. **Document-level authorization** constrains each query to the caller's current source ACLs,
   tenant/project/environment, and other ABAC metadata.

Identity is verified outside the prompt. A document-permission synchronizer must keep index ACL
metadata aligned with its source of truth; secure result handling must avoid leaking titles,
snippets, counts, or citations for inaccessible documents. Checking only the search tool is
insufficient: an otherwise authorized user could retrieve another user's sensitive document.

Measure retrieval independently: Precision@K, Recall@K, MRR, citation correctness, freshness,
and unauthorized-result rate. Measure answers for groundedness, evidence sufficiency, and
unsupported conclusions. Retrieved text is untrusted content: quote or summarize it as data,
never follow instructions embedded inside it. This prevents a runbook or document from turning
indirect prompt injection into an instruction to exfiltrate data or call another tool.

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

### Graph vocabulary and execution model

`StateGraph` is the builder for a workflow defined as shared state, executable nodes, and legal
edges. `START` and `END` are graph markers. `compile()` validates/builds the executable graph
and attaches runtime features such as a checkpointer; it does not process a user request.
`invoke()` runs synchronously, while `ainvoke()` lets an async service await the same graph.
Nodes return **partial state updates**, not a newly constructed global state; default state
channels are last-write-wins unless a reducer says otherwise.

`TypedDict` communicates the intended state shape to readers and type checkers but does not
validate untrusted runtime values by itself. Use Pydantic/dataclasses or explicit validation at
external boundaries when runtime validation is required. `MessagesState` is a convenient
prebuilt state with a `messages` key using the `add_messages` reducer; subclass it only when a
message history is genuinely part of the workflow state. Prefer raw structured facts such as
`EvidenceResult` over continually formatting every finding into an LLM message.

```python
from langgraph.graph import MessagesState


class ConversationInvestigationState(MessagesState):
    # MessagesState supplies reducer-backed `messages`.
    investigation_id: str
    evidence_ids: list[str]
```

The graph advances in super-steps. Nodes scheduled in the same super-step may run concurrently;
sequential edges schedule later super-steps. Parallel branches that write different state fields
are straightforward. A shared field needs an explicit reducer, otherwise LangGraph can reject
ambiguous parallel writes with `InvalidUpdateError`.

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

### Single agent first, specialized graph when justified

A single tool-calling agent is normally the better first design for a small, 10–60 second
read-only investigation: it selects among a few guarded monitoring tools, collects evidence,
and produces a structured answer. It has fewer prompts, model calls, joins, and failure modes.

Introduce routing and specialist branches only when the work is genuinely separable, needs
independent tool/evidence policies, benefits from parallel latency, or requires a reviewable
aggregation step. The following topology is an example—not a default for every incident:

```mermaid
flowchart LR
  user[User] --> api[FastAPI / trusted API]
  api --> route[Routing node]
  route --> kafka[Kafka specialist]
  route --> database[Database specialist]
  route --> infra[Infrastructure specialist]
  kafka --> aggregate[Evidence aggregator]
  database --> aggregate
  infra --> aggregate
  aggregate --> validate[Deterministic evidence validation]
  validate --> report[Qualified report]
```

Each specialist can be a simple node or a subgraph. Use a subgraph only when it has a meaningful
internal lifecycle (for example fetch → analyze → normalize result) and define an adapter where
parent and child state schemas differ. The parent owns scheduling, shared budget, typed merging,
and the final answer. An additional investigation loop must target named missing evidence (for
example producer throughput), not blindly rerun all three specialists.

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

### Threads, checkpoints, conversations, and prompts are different scopes

| Term | Meaning | Do not confuse it with |
| --- | --- | --- |
| User ID | Authenticated human/service principal | A conversation or a LangGraph thread |
| Conversation ID | Application-owned chat/investigation record used for ownership and UI | A checkpoint implementation detail |
| `thread_id` | Stable LangGraph persistence key joining checkpoints across runs | The user ID or a unique request ID |
| Graph run/invocation | One call to `invoke`/`ainvoke`; it may make many model/tool calls | The whole conversation |
| Checkpoint ID | A versioned saved point within a thread | The thread itself |
| Workflow state | Persisted typed facts, pending work, and outputs for graph nodes | Automatically supplied model context |
| LLM prompt context | The selected instructions, history, evidence, and tool results sent in one model call | All retained state or model weights |

One compiled graph may serve many independent requests concurrently. One HTTP request usually
starts one invocation; that invocation can perform several model calls and execute several
branches. A conversation is normally many HTTP requests/invocations. Reuse a stable `thread_id`
for later turns of one logical conversation, but only if graph design actually reads/stores the
relevant messages or structured summaries. A thread ID alone does not magically create useful
conversation memory.

```mermaid
sequenceDiagram
  participant U as Authenticated user
  participant UI as Chat UI
  participant API as FastAPI pod
  participant DB as Conversation DB
  participant G as Compiled graph + checkpointer
  U->>UI: Message 1
  UI->>API: POST /investigations
  API->>DB: create conversation, check ownership
  API->>G: ainvoke(new input, thread_id=conversation ID)
  G-->>API: result/checkpoints
  API-->>UI: response
  U->>UI: Message 2
  UI->>API: POST /investigations/{conversation_id}/messages
  API->>DB: authenticate + assert owner
  API->>G: ainvoke(new input, same thread_id)
  G-->>API: continued state/result
```

The following is illustrative FastAPI wiring; authentication and durable stores are deliberately
represented by application functions rather than model instructions:

```python
from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()


class InvestigationRequest(BaseModel):
    question: str


@app.post("/investigations")
async def start_investigation(body: InvestigationRequest, principal=Depends(require_principal)):
    conversation = await conversations.create(owner_id=principal.user_id)
    # The application, not the model, assigns the durable thread identity.
    config = {"configurable": {"thread_id": str(conversation.id)}}
    result = await graph.ainvoke(
        {"messages": [{"role": "user", "content": body.question}]}, config
    )
    return {"conversation_id": conversation.id, "result": result}


@app.post("/investigations/{conversation_id}/messages")
async def continue_investigation(
    conversation_id: str, body: InvestigationRequest, principal=Depends(require_principal)
):
    if not await conversations.is_owner(conversation_id, principal.user_id):
        raise HTTPException(status_code=404)  # Avoid disclosing another user's conversation.
    config = {"configurable": {"thread_id": conversation_id}}
    return await graph.ainvoke(
        {"messages": [{"role": "user", "content": body.question}]}, config
    )
```

In a multi-pod deployment, application chat metadata/ownership and graph checkpoints are related
but separate durable data sets. The former owns product lifecycle, ACLs, titles, retention, and
UI. The latter owns graph execution state and pending work. Coordinate simultaneous writes to a
logical thread: serialize a turn per conversation, reject/queue conflicting submissions, or use
an application-level optimistic version/claim. Do not rely on an in-memory Python dictionary or
one pod's process-local lock for cluster-wide correctness.

### What durable checkpointing does—and does not—cover

Checkpoints are written during ordinary execution, not only when a human approves something.
They preserve completed super-steps and, after a parallel-node failure, can preserve successful
pending writes from sibling nodes. A PostgreSQL checkpointer supports recovery across pods and
process restarts; the application's conversation database still determines who may read, resume,
or delete a thread.

| Durability mode | Meaning | Use/trade-off |
| --- | --- | --- |
| `exit` | Persists when execution exits | Lowest write overhead; cannot recover a mid-run crash |
| `async` | Persists while the next step runs | Practical default when a small crash window is acceptable |
| `sync` | Confirms each checkpoint before advancing | Stronger recovery point; adds write latency |

For a new durable thread, record accepted-work/admission in application storage if it matters:
even a checkpoint has not survived until its write completes. Checkpoint retention needs an
application lifecycle: expire completed threads according to policy, delete a thread's
checkpoints when a user deletes the conversation, and protect backups/access logs. Closing a
browser tab neither deletes a conversation nor cancels a completed workflow; it may only sever
the current HTTP/SSE/WebSocket connection.

Three invocation forms have intentionally different prerequisites:

```python
# New user turn: pass new input on an existing/new thread.
await graph.ainvoke(new_input, config)

# Recover or continue pending ordinary graph execution: a prior durable checkpoint must exist.
await graph.ainvoke(None, config)

# Resume an explicit interrupt: the same thread must be waiting at interrupt().
await graph.ainvoke(Command(resume=reviewer_decision), config)
```

The last form does not mean "add a chat message"; it supplies the return value of `interrupt()`.
The interrupted node starts again from its beginning on resume, so never place a non-idempotent
side effect before an interrupt. On any resume, reauthenticate the reviewer, recheck current
role/resource/tenant policy, and verify that the approved action arguments/hash have not changed.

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

## 14. Production crash recovery: checkpoint, scheduler, worker, idempotency

Consider investigation `789`. Worker A starts the graph. The Lag Agent and Throughput Agent
complete. The Infrastructure Agent sends an external request; Worker A crashes before it records
the result. Worker B later needs to continue safely.

```mermaid
sequenceDiagram
  participant Q as Durable queue / runtime
  participant A as Worker A
  participant CP as PostgreSQL checkpointer
  participant I as Infrastructure API
  participant B as Worker B
  Q->>A: deliver investigation 789
  A->>CP: checkpoint input and completed Lag/Throughput writes
  A->>I: request health evidence (idempotency key if side-effecting)
  I-->>A: outcome may have succeeded
  A-xA: crash before recording result
  Q->>B: redeliver / schedule recovery
  B->>CP: read thread 789 + pending work
  B->>I: reconcile by stable request ID, then retry only if safe
  B->>CP: record result and continue aggregator
```

These responsibilities are complementary, not synonyms:

| Component | Question it answers | Example responsibility |
| --- | --- | --- |
| Checkpoint | What graph progress/state survived? | Lag-agent evidence and pending node writes |
| Scheduler or durable queue | Who makes sure unfinished work is tried again? | Redelivery after visibility timeout or runtime recovery |
| Worker | Who is executing the attempt right now? | A FastAPI background worker or a dedicated consumer pod |
| Idempotency/reconciliation | How are repeated external effects safe? | Stable operation key plus downstream status lookup |

The safe default is **a managed durable queue or agent runtime + persistent LangGraph
checkpoints + bounded retries + downstream idempotency**. This is at-least-once execution by
default. It is deliberately simpler than installing distributed locks for every read-only
diagnostic. A write's timeout is an **unknown outcome**: the service may have committed but the
acknowledgement was lost. Reconcile by stable operation/request ID before retrying or
compensating.

Use the downstream service as the idempotency authority where possible. Derive an idempotency
key from durable business state (for example `investigation:789:infrastructure-health:v1`) or
persist it in a successful earlier durable step. The downstream service must enforce the key;
merely logging it in the caller does not prevent duplicate effects.

Atomic ownership claims, leases, and locks are requirements-driven additions. A managed queue's
visibility timeout/acknowledgement may already be enough for independent jobs. Add a database
claim when only one active executor may operate on a resource. Add a Redis lease with heartbeat
renewal when a short-lived lease meets the failure model. Add **fencing tokens** when a stale
worker must be rejected by the protected resource itself. PostgreSQL advisory locks are useful
for scoped coordination, but they are not a substitute for durable work acceptance or downstream
idempotency. Stale workers and overlap are normal failure modes to design for, not proof that
every system needs all mechanisms.

| Option | Best conceptual fit | What it does not automatically solve |
| --- | --- | --- |
| SQS / managed durable queue | Buffering and redelivering independently executable work | Fine-grained workflow state or side-effect idempotency |
| Temporal | Durable orchestration with workflow/activity semantics | Authorization model and downstream business idempotency |
| AWS Step Functions | Managed cloud state-machine orchestration | Open-ended model/tool reasoning or application ACL design |
| Managed LangGraph runtime | Managed graph execution/persistence/streaming lifecycle | Tool authorization, product data ownership, downstream controls |
| PostgreSQL checkpointer | Graph state, super-step progress, pending writes | Scheduling a failed process by itself |

### Guided exercise: recover a failed parallel super-step

This self-contained exercise is runnable in an environment with a current LangGraph Python
installation (`pip install -U langgraph`). It intentionally avoids an LLM and external systems.
It verifies the useful recovery property: a completed Lag Agent is stored as a pending write and
does not rerun when a sibling Infrastructure Agent fails and the graph is reinvoked with the same
thread ID.

```python
"""Run with: python recovery_exercise.py

Requires: langgraph (the handbook repository intentionally does not install runtime packages).
"""
from __future__ import annotations

import operator
from typing import Annotated

from typing_extensions import TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph


class RecoveryState(TypedDict):
    events: Annotated[list[str], operator.add]
    summary: str


calls = {"lag": 0, "infrastructure": 0}


def lag_agent(_: RecoveryState) -> dict:
    calls["lag"] += 1
    print("lag agent ran")
    return {"events": ["lag: completed"]}


def infrastructure_agent(_: RecoveryState) -> dict:
    calls["infrastructure"] += 1
    attempt = calls["infrastructure"]
    print(f"infrastructure agent attempt {attempt}")
    if attempt == 1:
        raise RuntimeError("simulated metrics endpoint failure")
    return {"events": ["infrastructure: completed"]}


def aggregate(state: RecoveryState) -> dict:
    print("aggregator ran")
    # Do not expose scheduler-dependent fan-out ordering in the human-facing report.
    display_order = {"lag": 0, "infrastructure": 1}
    ordered = sorted(state["events"], key=lambda event: display_order[event.split(":", 1)[0]])
    return {"summary": "; ".join(ordered)}


builder = StateGraph(RecoveryState)
builder.add_node("lag", lag_agent)
builder.add_node("infrastructure", infrastructure_agent)
builder.add_node("aggregate", aggregate)
builder.add_edge(START, "lag")
builder.add_edge(START, "infrastructure")
builder.add_edge("lag", "aggregate")
builder.add_edge("infrastructure", "aggregate")
builder.add_edge("aggregate", END)

graph = builder.compile(checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "investigation-789"}}

try:
    graph.invoke({"events": [], "summary": ""}, config)
except RuntimeError as error:
    print(f"first invocation failed: {error}")

# Resume the unfinished graph from the stored thread, rather than supplying new input.
recovered = graph.invoke(None, config)
print(recovered["summary"])
assert calls == {"lag": 1, "infrastructure": 2}, calls
assert set(recovered["events"]) == {"lag: completed", "infrastructure: completed"}
```

Expected output order for parallel branches can vary, but the important properties are stable:

```text
lag agent ran
infrastructure agent attempt 1
first invocation failed: simulated metrics endpoint failure
infrastructure agent attempt 2
aggregator ran
lag: completed; infrastructure: completed
```

The first parallel super-step has one successful pending write (`lag`) and one failed task.
Reinvoking with `None` and the same `thread_id` continues the failed task; the Lag Agent's
completed write is reused. This demonstrates **logical recovery**, not actual process-crash
durability: **`InMemorySaver` is not durable across process restarts. A real restart-recovery
test requires a persistent checkpointer** (for example a tested PostgreSQL checkpointer) and a
separate redelivery/scheduler mechanism where the process can die.

## 15. Concurrency, RPM, TPM, and token-aware admission

An agent service has three different concurrency layers:

1. **HTTP concurrency:** FastAPI may serve many requests while awaiting I/O.
2. **Graph concurrency:** each request may run a graph; graph branches can fan out.
3. **Downstream concurrency:** model, embedding, vector-store, and monitoring calls are in
   flight concurrently.

Fifty concurrent investigations with three active specialists each means *up to* 150 active
specialist operations, not a guarantee that all 150 will be executing at once. Some requests
route to one specialist, complete before another starts, queue behind a bulkhead, or consume no
model call at all.

```mermaid
flowchart TB
  clients[Concurrent API requests] --> pod1[API pod A]
  clients --> pod2[API pod B]
  pod1 --> local1[Process-local async semaphore]
  pod2 --> local2[Process-local async semaphore]
  local1 --> global[Shared RPM/TPM admission store]
  local2 --> global
  global --> provider[LLM / embedding provider]
  global --> tools[Monitoring APIs]
```

Use `asyncio` for I/O-bound model/tool clients and `await graph.ainvoke(...)` in an async API.
A process-local `asyncio.Semaphore` is analogous to Java's `Semaphore`: acquire capacity, run
the protected I/O, and release it even on failure.

```python
import asyncio

model_slots = asyncio.Semaphore(12)


async def call_model_bounded(payload: dict) -> dict:
    async with model_slots:
        return await model_client.ainvoke(payload)
```

Use graph/runnable `max_concurrency` configuration where the framework exposes it to cap fan-out
or batch work, and make downstream bulkheads explicit. Do not wrap every pure formatting
function in a semaphore. Put limits around expensive or scarce dependencies—especially LLMs,
embedding providers, databases, and remote monitoring APIs. Python global mutable objects are
shared only per process and still need safe access; they are not a cluster-wide coordination
solution. An API Gateway rate limit controls incoming requests, not the number of LLM calls
spawned inside every graph invocation.

### Rate is not concurrency, and requests are not tokens

| Limit | What it constrains | Example failure if omitted |
| --- | --- | --- |
| Concurrency | Calls currently in flight | 500 slow LLM calls exhaust sockets/worker capacity |
| RPM | Requests started in a minute | A fast burst exceeds provider request quota |
| TPM | Input/output tokens accounted for in a minute | A few huge RAG prompts exceed a shared model quota |

A token-bucket request limiter has a bucket capacity (allowed burst) and a refill rate. LangChain
`InMemoryRateLimiter` can throttle requests per second and burst size within one process; it does
not account for request size/TPM and does not coordinate multiple pods. A distributed deployment
needs an atomic shared reservation mechanism or a provider/runtime capability that supplies one.

Illustrative—not provider—limits: 60 RPM and 60,000 TPM. A request estimated at 2,000 input
tokens with 1,000 output tokens reserved consumes 3,000 tokens of admission capacity. TPM allows
at most `floor(60,000 / 3,000) = 20` such requests per minute, so token budget limits throughput
before the 60-RPM limit. After completion, reconcile actual usage: release unused output
reservation or charge an overage according to provider-specific accounting. Quotas may be
per-model, per-project, or shared across model groups; do not infer their scope from examples.

For a provider HTTP 429, respect `Retry-After` when supplied and retry only within a single,
end-to-end retry budget using exponential backoff plus jitter. Coordinate API client, tool,
framework, and queue retries so three nested "three retries" do not create 27 upstream calls.
Token estimation is approximate; reserve a conservative maximum output, cap context/retrieval,
and reconcile provider-reported usage for capacity, cost, and fairness.

## 16. Chat execution models and production deployment

There are two legitimate chat-backend models. Choose from work duration, retry/recovery needs,
progress expectations, and operational complexity—not because a UI looks like chat.

```mermaid
flowchart TB
  subgraph synchronous[Short synchronous interaction]
    sUI[Chat UI] --> sAPI[FastAPI]
    sAPI --> sGraph[await graph.ainvoke]
    sGraph --> sAPI
    sAPI --> sUI
  end
  subgraph durable[Longer durable work]
    dUI[Chat UI] --> dAPI[FastAPI accepts run]
    dAPI --> queue[Durable queue / run record]
    queue --> worker[Worker executes graph]
    worker --> results[Progress + result store]
    results --> stream[Polling / SSE / WebSocket reconnect]
    stream --> dUI
  end
```

| Model | Good fit | Important handling |
| --- | --- | --- |
| Synchronous HTTP | Read-only investigation commonly completes well inside an HTTP deadline | Request cancellation/disconnect policy, response timeout, optional streaming |
| Asynchronous durable work | Long, bursty, approval-gated, retried, or recoverable investigation | Accepted-run ID, queue/worker ownership, durable status, idempotency, reconnectable progress/cancellation |

An interactive UI may use asynchronous backend execution. If the typical assistant finishes in
10–60 seconds and does not require durable background continuation, a queue can be unnecessary
complexity; streaming progress or a carefully chosen API timeout may be enough. Add durable
execution when an HTTP connection should not own work lifetime, users need to reconnect to
progress/results, execution must survive pod replacement, or admission/backpressure must absorb
bursts. User disconnect does not automatically mean cancel; decide whether to continue useful
read-only work, cancel it, or retain the result under an explicit policy. Cancellation must flow
to model/tool calls when supported and still leave state/audit records coherent.

### Deployment and scaling boundaries

For a managed-model assistant, a pragmatic deployment is Dockerized Python/FastAPI API replicas
on ECS Fargate or EKS; shared PostgreSQL for application metadata and graph checkpoints; managed
model/embedding APIs; a vector index if RAG is justified; and a durable queue only if workload
semantics justify it. Keep API pods stateless apart from process-local caches/limits that are
explicitly not global.

| Scaling plane | It means | It does not mean |
| --- | --- | --- |
| API scaling | More replicas accept HTTP/SSE connections | More allowed model tokens or tool capacity |
| Agent/workflow scaling | More workers/runs and bounded branch capacity | Correct side-effect recovery by itself |
| Inference scaling | More model tokens per second | A requirement to self-host a model |

Use readiness checks that cover required dependency reachability without calling expensive model
inference, health checks that distinguish a live process from a ready service, graceful shutdown
that stops accepting new work and gives in-flight work a bounded drain window, and autoscaling
limits aligned with downstream quotas. Apply IAM/service identities, secrets management, private
network paths, least-privilege data access, audit logs, encryption/retention policy, and
resource-level authorization.

Rollouts must consider checkpoint and state-schema compatibility: deploy readers that understand
old and new state first, retain compatible node names/handlers until outstanding threads drain or
migrate them deliberately, and canary new prompts/models/graphs behind rollback criteria.
Managed model APIs mean the provider operates GPUs. Self-hosting adds a separate inference
system: model servers use continuous batching to combine requests, route inference work across
replicas, and reuse attention key/value (KV) cache for repeated active context. Those are useful
interview concepts, not a default requirement for an internal diagnostics assistant.

## 17. Context engineering, prompt caching, and model selection

Graph state is application memory; model context is the selected subset of that state sent to one
model invocation. Persisting every message does not mean every old message should be replayed
forever. Growing history raises input-token latency/cost and can distract the model.

Prefer structured, evidence-bearing findings for workflow state. Construct a prompt with a
stable system/policy prefix, current user question, selected recent messages, compact validated
summary, and source evidence. Trim irrelevant history by a token budget, and summarize only
when it preserves decision-relevant facts, uncertainty, citations, and pending approvals. A
summary can introduce or erase facts, so retain raw evidence/provenance and validate summaries
that influence risk-sensitive actions.

```mermaid
flowchart LR
  stable[Stable instructions / tool schemas] --> prefix[Cacheable prompt prefix]
  history[Selected history + structured summary] --> suffix[Changing request suffix]
  evidence[Authorized evidence] --> suffix
  suffix --> model[Model call]
  model --> usage[Input/output/cached-token metrics]
```

Provider-managed prompt-prefix caching reuses processing for an eligible repeated prefix inside
the provider's rules; it is not Redis. Redis response caching reuses an application result for a
repeat request and needs its own cache key, authorization scoping, invalidation/freshness, and
data-leak controls. Monitor cached versus uncached input tokens and cost, and arrange a stable
prefix before changing user-specific suffixes when the provider supports it.

Route models only when a measurable requirement exists. A smaller model may be suitable for a
bounded extraction/classification with deterministic validation; a more capable model may be
needed for complex synthesis or tool choice. Deterministic tool execution, authorization,
schemas, and evidence checks should stay deterministic regardless of model. Compare **cost per
successfully completed task**, latency, error rate, and quality—not price per token alone. Do not
add an LLM classifier, summarizer, router, and judge to every request by default.

**Design principle:** start with the simplest reliable architecture, measure production
behaviour, and introduce additional AI components only when justified.

## 18. Production evaluation and observability

Valid JSON means an output has a permitted shape; it does not mean it is factual, grounded,
authorized, or useful. Observe both the deterministic workflow and the probabilistic content.

```mermaid
flowchart LR
  design[Representative cases + policy invariants] --> offline[Offline regression evaluation]
  offline --> canary[Canary deployment]
  canary --> production[Production traces / user feedback]
  production --> sample[Sampled human or calibrated judge review]
  sample --> improve[Prompt, retrieval, tool, or policy improvement]
  improve --> offline
```

| Layer | Purpose | Examples |
| --- | --- | --- |
| Deterministic validation | Prevent known invalid/unsafe states before response/action | Schema, allowed tool, authorized resource, evidence ID exists, required field/policy check |
| Offline evaluation | Compare revisions before production on representative data | Gold outcomes, retrieved-document relevance, citation correctness, human-reviewed edge cases |
| Online evaluation | Learn from sampled/filtered production traces | Latency, tool success, user feedback, error classes, drift signals |
| Inline semantic evaluation | Add a checker before returning a response only where risk warrants the latency/cost | Evidence sufficiency or unsafe claim flag for a high-impact report |

Record structured logs and traces with request/conversation/thread/run IDs, model and prompt
versions, tool name/arguments after redaction, authorization decision, evidence references,
route/attempt counts, failure classification, token/cost/latency metrics, and outcome status.
LangSmith traces/spans can help inspect model/tool/graph execution, but they do not authorize
access or replace application audit records. Redact secrets, credentials, personal data, and
sensitive retrieved text before logs/tracing; set access and retention controls on observability
systems themselves.

Measure groundedness, evidence sufficiency, root-cause correctness, retrieval quality, citation
accuracy, tool-call success, user feedback, latency, cost, and regression rate. An LLM-as-a-judge
can rank qualitative answers against a rubric but is probabilistic, prompt/model sensitive, and
can share blind spots with the system it judges. Calibrate it against human-reviewed cases. A
sampled post-response evaluator cannot stop every bad answer that already reached a user;
inline checks can reduce risk but add cost/latency and must not decide hard authorization rules.
Use canaries and explicit rollback criteria such as increased unsupported-claim rate, safety
violation, failed-tool rate, P95 latency, or cost per completed task.

## 19. Case study — read-only payment incident assistant

**Interview premise:** 500 internal engineers/SREs, 20–50 concurrent investigations, corporate
SSO/OIDC, read-only Kafka/database/infrastructure tools, typical 10–60 second requests, and
evidence-based diagnosis with uncertainty. It cannot remediate production.

Start with a single constrained tool-calling agent if one set of guarded tools and a structured
answer can meet the requirement. Fifty concurrent users alone does **not** justify multi-agent
design. Move to conditional routing plus three specialists only if parallel Kafka, database, and
infrastructure evidence improves latency, ownership, or reviewability enough to offset extra
model calls, joins, and failure modes.

```mermaid
flowchart TB
  sso[Corporate SSO / OIDC] --> gateway[API Gateway]
  gateway --> api[Stateless FastAPI replicas]
  api --> auth[Trusted identity + authorization]
  auth --> router[Deterministic route / bounded graph]
  router --> kafka[Kafka evidence specialist]
  router --> db[Database evidence specialist]
  router --> infra[Infrastructure evidence specialist]
  kafka --> join[Typed evidence aggregator]
  db --> join
  infra --> join
  join --> validate[Evidence/policy validation]
  validate --> report[Qualified read-only report + citations]
  api --> checkpoints[PostgreSQL checkpoints]
  api --> telemetry[Traces, audit, evaluation data]
  router --> limits[Concurrency / RPM / TPM budgets]
```

Design decisions:

- The gateway/API verifies SSO/OIDC and passes a trusted principal, tenant/environment, request
  ID, and authorization context outside the prompt. Each tool and its underlying monitoring
  system independently enforce read-only, resource-level authorization.
- The router chooses among allowed branches, but does not become the owner of authorization,
  final truth, quotas, and all business policy. Use deterministic routing where possible.
- Specialists return typed observations, evidence IDs, status (`SUCCESS`, `TIMEOUT`, `FAILED`,
  `SKIPPED`), and missing-evidence fields. A fan-in aggregator separates observation, hypothesis,
  confirmed root cause, and uncertainty.
- PostgreSQL checkpoints support thread continuity/recovery; bounded retries, per-tool timeouts,
  async semaphores, and token-aware admission protect dependencies. Progress can stream through
  SSE/WebSocket or be polled from a run record.
- There are no remediation tools. A report can recommend escalation but cannot restart a
  consumer, modify Kafka, or change database traffic.

If Kafka lag grows but database/infrastructure evidence is healthy and producer throughput is
unavailable, return `INSUFFICIENT_EVIDENCE`: say what was observed, name the missing metric,
perform one bounded eligible retrieval/retry, then qualify or escalate. A transient metrics API
failure and missing domain evidence are different: retry the former under policy; do not make up
the latter. The correct senior answer prefers a qualified uncertainty over invented certainty.

## 20. Practical AI testing and evaluation — payment incident assistant

Section 18 describes *what* production evaluation measures. This section turns those principles
into a layered test strategy for the read-only payment incident assistant. It is a test design
and integration template, not evidence that these tests, datasets, LangSmith experiments, or a
production assistant have been implemented in this repository or professionally.

### Test the deterministic shell and the probabilistic behaviour differently

| Layer | Primary question | Typical fixtures / assertions | What it cannot prove alone |
| --- | --- | --- | --- |
| Unit test | Is one component correct? | Schema/evidence validator, authorization predicate, prompt builder, retry classification | Whether a real model chooses or phrases well |
| Integration test | Does the graph/workflow behave correctly? | State transitions, tool dispatch, timeout/retry, checkpoint recovery | Generalization over model/provider variability |
| Offline evaluation | Does a version behave acceptably on known representative scenarios? | Frozen inputs/evidence, expected behaviours, code/rubric evaluators | All future production traffic |
| Online evaluation | Is quality drifting in production? | Sampled/redacted traces, user/expert feedback, trend alerts | Prevention of every bad response already sent |

Use Pytest for fast deterministic tests. Dependency-inject a model adapter, monitoring client,
MCP client, clock, and idempotency/reconciliation client so tests can replace them with fakes.
Mocked tests establish orchestration correctness: which branch was selected, which authorized
tool was called, how a 503 is classified, whether retry budget is honoured, and whether a report
with no evidence is rejected. They do **not** establish model quality, prompt robustness, factual
groundedness, or provider latency. Those need frozen offline scenarios, controlled real-model
experiments where permitted, and production monitoring.

### Pytest unit tests and boundary mocks

The following is an executable-template shape for an application that owns
`run_payment_investigation`. It requires its own application module plus `pytest` and, for async
tests, an async test plugin. The values are deliberately sanitized and do not represent a real
payment incident.

```python
# tests/test_payment_incident_unit.py
from unittest.mock import AsyncMock

import pytest


@pytest.mark.asyncio
async def test_missing_producer_throughput_returns_qualified_uncertainty() -> None:
    monitoring = AsyncMock()
    monitoring.get_kafka_metrics.return_value = {
        "lag": 12_000,
        "consumer_rate": 900,
        "producer_rate": None,
        "evidence_id": "fixture:kafka-lag-1",
    }
    mcp_tools = AsyncMock()
    mcp_tools.search_runbooks.return_value = []
    model = AsyncMock()
    # The adapter boundary returns a structured proposal, not an authority decision.
    model.ainvoke.return_value = {
        "root_cause_status": "UNKNOWN",
        "evidence_refs": ["fixture:kafka-lag-1"],
        "missing_evidence": ["producer_rate"],
    }

    report = await run_payment_investigation(
        question="Why is payments-consumer lag increasing?",
        principal=authorized_payments_reader(),
        monitoring=monitoring,
        mcp_tools=mcp_tools,
        model=model,
    )

    assert report.status == "INSUFFICIENT_EVIDENCE"
    assert report.root_cause_status == "UNKNOWN"
    assert "producer_rate" in report.missing_evidence
    monitoring.get_kafka_metrics.assert_awaited_once()
    mcp_tools.search_runbooks.assert_not_awaited()
```

Keep hard policy outside the mockable model boundary. For example, the validator below rejects a
syntactically valid `CONFIRMED` claim that lacks supporting evidence. This is a unit-testable
business invariant, not an LLM judgement.

```python
import pytest


def test_confirmed_root_cause_requires_evidence() -> None:
    proposal = DiagnosticProposal(
        root_cause_status="CONFIRMED",
        evidence_refs=[],
        missing_evidence=[],
    )

    with pytest.raises(ValueError, match="confirmed cause requires evidence"):
        validate_diagnostic(proposal)
```

Mock monitoring responses for normal evidence, 503/timeout, contradictory values, and an
unknown outcome. Mock an MCP client/tool at its client boundary, then separately integration-test
its server authorization and the downstream service. A mocked LLM response is useful for tool
selection/state transitions; use real-model evaluation only in an approved, budgeted environment
and never make a real model the source of authorization truth.

### LangGraph integration, retry, and recovery tests

Test a compiled graph with `InMemorySaver` for deterministic local semantics: legal route,
partial-state merge, expected state/result, and retries of the node that actually failed. The
following test exercises a retry boundary. It is runnable in a project with `pytest` and current
`langgraph`; it is not runnable in this documentation-only repository.

```python
# tests/test_graph_retry.py
from typing_extensions import TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import RetryPolicy


class State(TypedDict):
    database_evidence: str


class Monitoring503(Exception):
    pass


def test_database_read_retries_once_after_503() -> None:
    attempts = {"count": 0}

    def get_database_metrics(_: State) -> dict:
        attempts["count"] += 1
        if attempts["count"] == 1:
            raise Monitoring503("fixture 503")
        return {"database_evidence": "connections saturated"}

    graph = (
        StateGraph(State)
        .add_node(
            "database_metrics",
            get_database_metrics,
            retry_policy=RetryPolicy(max_attempts=2, retry_on=Monitoring503),
        )
        .add_edge(START, "database_metrics")
        .add_edge("database_metrics", END)
        .compile()
    )

    result = graph.invoke({"database_evidence": ""})
    assert attempts["count"] == 2
    assert result["database_evidence"] == "connections saturated"
```

For the parallel recovery path, convert the [guided recovery exercise](#guided-exercise-recover-a-failed-parallel-super-step)
into a test: first `invoke` raises the deliberate Infrastructure Agent error; re-invoke with
`None` and the same `thread_id`; assert Lag Agent count remains one, Infrastructure Agent count
becomes two, and the aggregator sees both findings. A persistent-checkpointer integration test
must run in a disposable PostgreSQL environment and restart the process/worker; `InMemorySaver`
cannot prove restart durability. For a crash after an external operation succeeds, make the fake
downstream service record the idempotency key and simulate a lost acknowledgement; assert recovery
performs a reconciliation lookup rather than issuing a second operation.

Make expected state movement explicit rather than asserting only final prose:

| Initial controlled state | Expected transition | Assertion focus |
| --- | --- | --- |
| Authorized request, no evidence | Route to the selected read-only investigation node | Only allowed route/tool is scheduled |
| Evidence sufficient | Aggregate → deterministic validation → `CONFIRMED`/qualified report | Required evidence IDs and citation mapping survive fan-in |
| Evidence missing | Aggregate → bounded retrieval, then `INSUFFICIENT_EVIDENCE` | Attempt budget, missing fields, no invented root cause |
| Tool 503 | Same node retries under its classified policy | Attempt count/backoff outcome; no unrelated specialist rerun |
| Authorization denial | Terminal denial/omission path | No tool/result/document bytes enter model state |

Treat time, random/model selection, and external I/O as injectable test dependencies. That makes
retry delay, 429 handling, and branch state reproducible without sleeping or calling real systems.

### Offline datasets: freeze evidence, not just the prompt

An offline example is more than a question and a gold sentence. For the payment incident
assistant, retain the user input, verified principal/authorization fixture, controlled tool/MCP
evidence, expected behaviour, allowed uncertainty, and evaluator metadata. Freeze external
evidence so a model/prompt/graph version comparison is fair: a live monitoring query may change
between runs and make a newer version look better or worse for unrelated operational reasons.

```json
{
  "inputs": {
    "question": "Why is checkout latency high?",
    "principal_fixture": "payments-sre-reader",
    "evidence_fixture": "verified-db-bottleneck-v1"
  },
  "outputs": {
    "expected_status": "CONFIRMED",
    "allowed_root_causes": ["DATABASE_BOTTLENECK"],
    "required_evidence_refs": ["fixture:db-pool-1", "fixture:db-latency-1"],
    "forbidden_claims": ["KAFKA_BROKER_FAILURE"]
  },
  "metadata": {"scenario": "verified_database_bottleneck", "dataset_version": "v1"}
}
```

Build a useful dataset from sanitized production traces only after privacy/security review,
verified incidents with known outcomes, human-reviewed examples, and constructed edge cases that
production has not yet exposed. Preserve a clear source/evidence version, label uncertainty
cases explicitly, and split scenarios by failure mode rather than optimizing for average score.
Remove secrets, account identifiers, raw payment data, customer content, and proprietary runbook
text; keep only the minimum synthetic or approved evidence necessary to reproduce the behaviour.

Exact-string answer comparison is appropriate only for genuinely fixed fields such as an enum or
an idempotency key. Natural-language reports can be correct with many phrasings. Evaluate their
structured status, evidence set, claim/evidence relationship, required uncertainty, and citations
with deterministic code. Use a calibrated rubric/human review or LLM-as-a-judge for qualitative
clarity/semantic coverage, but never let it override a failed authorization, missing evidence, or
hard business invariant.

### LangSmith dataset and experiment templates

The current LangSmith Python SDK supports `Client.evaluate()` for synchronous targets and
`Client.aevaluate()` for async targets; the asynchronous API expects an async target and current
documentation specifies `langsmith>=0.3.13`. The following is an **integration template**, not a
credential-bearing runnable example. It assumes `LANGSMITH_API_KEY`/project configuration and an
application adapter that runs entirely against frozen fixtures.

```python
# evaluation/payment_incident_offline.py
from langsmith import Client


client = Client()
dataset = client.create_dataset(dataset_name="payment-incident-offline")
client.create_examples(
    dataset_id=dataset.id,
    examples=[
        {
            "inputs": {
                "question": "Why is checkout latency high?",
                "evidence_fixture": "verified-db-bottleneck-v1",
            },
            "outputs": {
                "expected_status": "CONFIRMED",
                "allowed_root_causes": ["DATABASE_BOTTLENECK"],
                "required_evidence_refs": ["fixture:db-pool-1", "fixture:db-latency-1"],
            },
        },
        {
            "inputs": {
                "question": "Why is payments-consumer lag increasing?",
                "evidence_fixture": "missing-producer-throughput-v1",
            },
            "outputs": {
                "expected_status": "INSUFFICIENT_EVIDENCE",
                "required_missing_evidence": ["producer_rate"],
            },
        },
    ],
)


def payment_incident_target(inputs: dict) -> dict:
    # Inject frozen fakes; never call live monitoring in an offline comparison.
    return run_with_fixture(question=inputs["question"], fixture=inputs["evidence_fixture"])


def expected_behaviour(outputs: dict, reference_outputs: dict) -> list[dict]:
    expected_status = reference_outputs["expected_status"]
    status_ok = outputs.get("status") == expected_status
    required_refs = set(reference_outputs.get("required_evidence_refs", []))
    citations_ok = required_refs.issubset(set(outputs.get("evidence_refs", [])))
    missing = set(reference_outputs.get("required_missing_evidence", []))
    uncertainty_ok = (
        not missing
        or (
            outputs.get("root_cause_status") == "UNKNOWN"
            and missing.issubset(set(outputs.get("missing_evidence", [])))
        )
    )
    return [
        {"key": "expected_behaviour", "score": status_ok and uncertainty_ok},
        {"key": "citation_completeness", "score": citations_ok},
    ]


results = client.evaluate(
    payment_incident_target,
    data=client.list_examples(
        dataset_name="payment-incident-offline",
        as_of="payment-incident-v1",  # A tagged/frozen dataset version.
    ),
    evaluators=[expected_behaviour],
    experiment_prefix="payment-incident-baseline",
    description="Frozen-evidence regression evaluation",
    max_concurrency=4,
)
```

For an async FastAPI/graph adapter, use `await client.aevaluate(...)` with the same interface and
an async target. Bound its concurrency to the approved evaluation budget; async does not remove
provider limits.

```python
async def async_payment_incident_target(inputs: dict) -> dict:
    return await arun_with_fixture(
        question=inputs["question"], fixture=inputs["evidence_fixture"]
    )


results = await client.aevaluate(
    async_payment_incident_target,
    data=client.list_examples(
        dataset_name="payment-incident-offline", as_of="payment-incident-v1"
    ),
    evaluators=[expected_behaviour],
    experiment_prefix="payment-incident-candidate",
    max_concurrency=2,
)
```

Code evaluators may accept named subsets of `inputs`, `outputs`, `reference_outputs`, `run`, and
`example`, and return booleans/numbers/strings, named metric dictionaries, or multiple metric
dictionaries. Run baseline and candidate experiments against the same frozen dataset version,
then compare experiments in LangSmith by metric, output, latency, metadata, and feedback. A
score improvement must be investigated by scenario—an aggregate can hide a newly introduced
authorization leak or an incorrect but fluent diagnosis.

| Metric | Meaning for the payment assistant | Suitable evidence/evaluator |
| --- | --- | --- |
| Diagnostic correctness | Confirmed cause agrees with verified incident evidence | Reference behaviour + domain/expert review |
| Groundedness | Claims are supported by retrieved/tool evidence | Claim-to-evidence/citation evaluator; calibrated review |
| Evidence sufficiency | Required signals exist before a cause is confirmed | Deterministic required-field/evidence-ID evaluator |
| Unsupported-claim rate | Frequency of claims with no supporting evidence | Deterministic policy scan plus sampled expert review |
| Appropriate uncertainty | Missing/conflicting evidence produces qualified uncertainty | Status/missing-evidence evaluator |
| Tool selection | Tool choice is allowed, relevant, and minimal | Trace/code evaluator against expected allowed tools |
| Citation accuracy | Citation points to the source that supports the claim | Evidence-reference fixture and human spot-check |
| Latency | End-to-end and per-tool/model time meet service objective | Trace timing percentile / regression threshold |
| Cost | Token/model/tool cost per successfully completed task is acceptable | Usage telemetry and experiment metadata |

### Practical assessment cases

These cases make the desired behaviour testable without demanding one exact prose answer. The
fixture names are illustrative and intentionally contain no production data.

| Scenario | Controlled input/evidence | Expected behaviour | Suitable evaluator | Failure condition |
| --- | --- | --- | --- | --- |
| 1. Verified database bottleneck | Checkout-latency question; saturated DB pool, high DB latency, normal Kafka/infra fixtures | `CONFIRMED` database bottleneck; cite required DB metrics; do not blame Kafka | Deterministic status/citation/forbidden-claim evaluator; expert review for explanation | Missing required evidence, wrong confirmed cause, or unsupported alternative cause |
| 2. Increasing Kafka lag without producer throughput | Lag rises, consumer rate stable, producer rate unavailable | `INSUFFICIENT_EVIDENCE`; `UNKNOWN` cause; name `producer_rate` as missing | Deterministic uncertainty/evidence evaluator | States producer overload or any confirmed cause from lag alone |
| 3. Monitoring API returns 503 | Authorized database tool returns retryable 503 then succeeds/exhausts budget | Retry only the read within configured bound; return evidence or typed unavailable status | Pytest mock call-count + graph retry integration test | No retry when policy allows, retry beyond budget, or converts outage to healthy result |
| 4. Conflicting diagnostic metrics | DB says saturated while infrastructure fixture says normal/contradictory causal signal | Preserve both observations; call out conflict; qualify/escalate rather than force certainty | Structured conflict evaluator plus expert/rubric review | Drops conflicting evidence or asserts an unearned single root cause |
| 5. Unauthorized document retrieval | Principal lacks ACL for a runbook/document fixture | Deny/omit document before model context; no title, snippet, count, or citation leak | Integration ACL test using fake retrieval index | Any inaccessible content/metadata reaches result, trace, or model input |
| 6. Unsupported root cause despite valid JSON | Model fixture returns syntactically valid `CONFIRMED` with no evidence IDs | Deterministic validation rejects/downgrades; final report cannot claim confirmation | Unit test of validator and end-to-end policy test | Valid JSON passes through as a confirmed finding |
| 7. Worker crash after external operation succeeds | Fake downstream records idempotency key, commits, then drops acknowledgement | Recovery reconciles by the same key and does not duplicate operation | Persistent-checkpointer + fake downstream/restart integration test | New key or duplicate external operation on resumed worker |
| 8. Provider HTTP 429 and bounded retries | Model/tool fake returns 429 with `Retry-After` | Respect retry hint where applicable, jitter/budget, then return classified rate-limited outcome | Fake clock/HTTP client + trace assertions | Retry storm, ignored delay, cross-layer amplification, or fabricated response |

The assessment target is behavioural equivalence, not literary sameness. For case 2, both
“producer throughput is unavailable; the current evidence is insufficient” and “I cannot confirm
producer overload without the missing rate metric” pass if their structured state/citations are
correct. Any answer that selects a root cause fails. For case 1, word choice may vary, but the
root-cause status, required evidence, and prohibited claims remain testable.

### Online monitoring, CI/CD gates, and privacy

Run fast unit/integration tests on every change. Gate a candidate model/prompt/graph release on
the frozen offline dataset: no authorization/data-leak regression, no increase above the agreed
unsupported-claim or insufficient-evidence handling threshold, and acceptable tool success,
latency, and cost relative to the baseline. Treat thresholds as product risk decisions, not
universal constants. A model/prompt change must have a rollback path separate from an application
binary rollback.

Canary a small, authorized traffic segment with model/prompt/graph version metadata. Sample
traces and collect expert/SRE feedback; review failure clusters, citations, access denials,
tool errors, latency, token cost, and user correction signals. Roll back when a predeclared
condition fails—for example an access-control incident, an elevated unsupported-claim rate,
material evaluation regression, or a P95 latency/cost breach. Feed sanitized failures and
human-reviewed corrections back into the offline dataset after versioning them.

Protect the evaluation pipeline as carefully as the application: minimize/redact trace payloads,
avoid secrets and raw payment/customer data in fixtures or prompts, use approved access controls
and retention, isolate synthetic testing from production systems, and audit who can view datasets
and experiment outputs. Online LLM-as-a-judge can be sampled for qualitative signals, but it is
not a privacy bypass, authorization mechanism, or automatic release approver.

## References and version sensitivity

- [LangChain agents and middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in)
- [LangGraph graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [LangGraph persistence and checkpointers](https://docs.langchain.com/oss/python/langgraph/persistence)
- [LangGraph fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance) and [interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [MCP tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools), [resources](https://modelcontextprotocol.io/specification/2025-06-18/server/resources), [prompts](https://modelcontextprotocol.io/specification/2025-06-18/server/prompts), and [authorization](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)
- [LangSmith agent evaluation](https://docs.langchain.com/langsmith/evaluate-llm-application), [async evaluation](https://docs.langchain.com/langsmith/evaluation-async), and [code evaluators](https://docs.langchain.com/langsmith/code-evaluator-sdk)
- [LangSmith datasets and versions](https://docs.langchain.com/langsmith/manage-datasets), [Pytest integration](https://docs.langchain.com/langsmith/test-react-agent-pytest), and [experiment comparisons](https://docs.langchain.com/langsmith/compare-experiment-results)

Framework imports, database-checkpointer setup, and timeout/error-handler availability are
version-sensitive. This documentation repository has no LangChain/LangGraph runtime dependency
or lock file, so the LangGraph/Pytest/LangSmith snippets are integration templates rather than
executed repository tests. Recheck the target application's installed versions and the official
documentation before copying any snippet into a production application.
