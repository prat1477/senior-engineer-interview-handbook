---
title: Agentic AI
description: Agentic AI foundations, production controls, and interview preparation.
status: in-progress
audience: advanced
tags: [agentic-ai, llm, langchain, langgraph, rag]
created: 2026-11-15
---

# Agentic AI

This track adds the application architecture around LLMs: tools, retrieval, workflow state,
authorization, reliability, and honest interview positioning. It complements—not replaces—the
[AI-system concurrency lesson](../concurrency/23-ai-system-concurrency.md), which focuses on
provider fan-out, quotas, and Java backend controls.

| Material | Purpose | Status |
| --- | --- | --- |
| [Engineering Mastery — Agentic AI foundations](01-agentic-ai-foundations-and-production-reliability.md) | Detailed concepts, diagrams, Python examples, failure modes, and trade-offs | Conceptually studied; hands-on implementation pending |
| [Interview Companion — Agentic AI](../books/02-interview-companion/agentic-ai/agentic-ai-foundations-and-production-reliability.md) | 30–90 second answers, traps, API reminders, and recall prompts | Ready for revision; not evidence of independent implementation |

## Scope boundary

This handbook records conceptual study and architecture exercises. It does **not** claim a
production RAG deployment, a complete LangChain/LangGraph application, organizational AI
architecture ownership, benchmark results, or production AI operations.

## Follow-up practice

1. Implement a minimal LangChain read-only tool-calling agent.
2. Implement conditional routing, parallel branches with reducers, and a bounded investigation loop in LangGraph.
3. Add a durable checkpointer and approval gate, then test a resume after a simulated crash.
4. Add failure classification, retries, budgets, tracing, and an independent architecture interview exercise.
