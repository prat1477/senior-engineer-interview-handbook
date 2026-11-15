---
title: Spring Boot and Microservices
description: Spring Core, Spring Boot, and microservice reliability roadmap for senior backend interviews.
status: in-progress
audience: advanced
tags: [spring, microservices]
created: 2026-10-15
updated: 2026-11-15
---

# Spring Boot and Microservices

**Status: In progress** (Days 5–6). Spring Core Lesson 1 is covered conceptually; implementation assessment remains separate. Focus on production behavior, not beginner tutorials.

## Spring Core sequence

| # | Topic | Status |
| --- | --- | --- |
| 1 | [Inversion of Control (IoC) and Dependency Injection (DI)](01-ioc-and-dependency-injection.md) | **Covered** (conceptual) |
| 2 | Spring Bean Lifecycle | **Covered conceptually** |
| 3 | Spring Bean Scopes | **Covered conceptually** |
| 4 | BeanFactory vs ApplicationContext | **Covered conceptually** |

## Spring Boot and microservices roadmap

| # | Topic |
| --- | --- |
| 1 | Spring Boot architecture and request lifecycle |
| 2 | REST APIs — design, status codes, pagination |
| 3 | Validation and exception handling |
| 4 | Dependency injection and bean scopes |
| 5 | Transactions and transaction boundaries |
| 6 | Connection pools and DB interaction |
| 7 | ORM pitfalls (N+1, lazy loading, flush timing) |
| 8 | Service-to-service communication |
| 9 | Timeouts, retries, and idempotency keys |
| 10 | Circuit breakers and bulkheads |
| 11 | Transactional Outbox Pattern |
| 12 | Saga patterns (orchestration vs choreography) |
| 13 | Cascading failures and graceful degradation |
| 14 | API versioning |
| 15 | Observability — logs, metrics, traces |
| 16 | Production debugging scenarios |

## Authored production deep dives

| Page | Topic | Status |
| --- | --- | --- |
| [Production PR review, caching, and resilience](02-production-pr-review-caching-and-resilience.md) | Singleton cache safety, cache strategies/freshness, Redis failure, HikariCP, and HPA | **Covered conceptually**; independent implementation/pull-request mock pending |
| [Spring Boot internals, transactions, JPA, and batch processing](03-spring-boot-internals-transactions-jpa.md) | Startup/lifecycle, proxy interception, propagation, persistence context, `@Version`, batching, JDBC, and PostgreSQL failure boundaries | **Discussed / conceptually understood**; independent mixed mock and implementation pending |

Cross-links: [Kafka](../kafka/index.md), [Distributed systems](../distributed-systems/index.md), [database scaling](../distributed-systems/database-scaling-replication-and-cqrs.md).

## Planned Java/Spring reliability revision — not yet a completed lesson

This checklist records the bridge from [Agentic AI production reliability](../agentic-ai/01-agentic-ai-foundations-and-production-reliability.md). It is **planned revision**, not evidence of completed study or implementation.

| Area | Follow-up checklist |
| --- | --- |
| Resilience4j / Spring Cloud Circuit Breaker | Retry, Circuit Breaker `CLOSED` / `OPEN` / `HALF_OPEN`, Bulkhead, Rate Limiter, `TimeLimiter`, fallback |
| Spring Retry | `@Retryable`, `@Recover`, `RetryTemplate`, exception classification, AOP self-invocation |
| Spring Kafka | `DefaultErrorHandler`, `@RetryableTopic`, DLT, idempotency and ordering |
| HTTP / database calls | Connection vs response timeouts, retry ordering, idempotency keys, status reconciliation |
| Operations | Spring Boot Actuator, Micrometer, request IDs, retry/circuit/timeout metrics |

Keep these layers distinct: Java semaphores bound concurrent work, Resilience4j bulkheads protect a downstream, rate limiting controls admission over time, and agent-runtime retries repeat a failed tool/node. They can cooperate but are not substitutes.
