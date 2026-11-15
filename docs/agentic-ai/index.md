---
title: Agentic AI
description: Agentic AI foundations, production architecture, reliability controls, and interview preparation.
status: in-progress
audience: advanced
tags: [agentic-ai, llm, langchain, langgraph, rag]
created: 2026-11-15
---

# Agentic AI

This track adds the application architecture around LLMs: token/embedding fundamentals, tools,
retrieval, workflow state, authorization, durable recovery, capacity controls, deployment,
evaluation, and honest interview positioning. It complements—not replaces—the
[AI-system concurrency lesson](../concurrency/23-ai-system-concurrency.md), which focuses on
provider fan-out, quotas, and Java backend controls.

| Material | Purpose | Status |
| --- | --- | --- |
| [Engineering Mastery — foundations, architecture, and reliability](01-agentic-ai-foundations-and-production-reliability.md) | Detailed LLM/RAG/tool/graph architecture, diagrams, recovery, testing/evaluation strategy, capacity, deployment, and trade-offs | Conceptually studied; code is documentation/integration templates, not independently verified implementation |
| [Interview Companion — Agentic AI](../books/02-interview-companion/agentic-ai/agentic-ai-foundations-and-production-reliability.md) | 30–60 second answers, 36 interview questions, comparisons, testing cheat sheet, traps, and recall prompts | Ready for revision; not evidence of independent implementation |

## Scope boundary

This handbook records conceptual study and architecture exercises. The in-memory guided recovery
example explains framework semantics but is not a real durable restart test. The track does
**not** claim a production RAG deployment, a complete LangChain/LangGraph application,
organizational AI architecture ownership, benchmark results, or production AI operations.

## Evidence needed before documenting a real implementation

Do not infer implementation facts from this study material. Accurate project-specific
documentation would need the approved source repository/design, actual tool and data-source
contracts, identity/ACL model, deployed model/provider and quota configuration, checkpoint/run
store schema, observability/evaluation evidence, and security review. Any claim that a historical
internal MVP used RAG additionally needs primary evidence such as its design, code, or accepted
implementation record.

## Follow-up practice

1. Implement a minimal LangChain read-only tool-calling agent.
2. Implement conditional routing, parallel branches with reducers, and a bounded investigation loop in LangGraph.
3. Add a PostgreSQL checkpointer and approval gate, then test a real process restart and concurrent resume behaviour.
4. Implement authenticated document-level retrieval and verify ACL changes cannot leak metadata or passages.
5. Build Pytest/LangGraph tests and a frozen-evidence LangSmith evaluation baseline before testing model/prompt changes.
6. Load-test failure classification, retries, global RPM/TPM admission, tracing, and an independent architecture interview exercise.
