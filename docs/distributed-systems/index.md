---
title: Distributed Systems and System Design
description: Scalability, consistency, and senior system-design scenarios.
status: planned
audience: advanced
tags: [system-design, distributed-systems]
created: 2026-10-15
updated: 2026-10-15
---

# Distributed Systems and System Design

**Status: In progress** — supporting pages and one worked location-dashboard scenario are
documented; broader design practice remains in progress.

**Interview cheat sheet (diagrams):** [Book 2 distributed quick reference](../books/02-interview-companion/distributed-systems/module-visual-quick-reference.md).

## Authored pages

| Page | Topic |
| --- | --- |
| [Database concurrency and isolation](database-concurrency-and-isolation.md) | Locks, MVCC, atomic SQL |
| [Distributed locks, fencing, ScyllaDB](distributed-locks-fencing-and-scylladb.md) | Leases, LWT, hot partitions |
| [Database scaling, replication, and CQRS](database-scaling-replication-and-cqrs.md) | Read replicas, WAL, physical/logical replication, CQRS, partitioning/sharding |
| [Latest vehicle location dashboard](latest-vehicle-location-dashboard.md) | Live telemetry, offline replay, accepted-change cursors, dashboard freshness |

Payment idempotency depth: [Concurrency L22](../concurrency/22-backend-concurrency-scenarios.md), [M8 idempotency](../books/01-engineering-mastery/core-java/module-08-exception-handling/03-production-spring-retries-idempotency.md).

## Core topics (roadmap)

- Scalability and availability
- Consistency models and failure modes
- Idempotency and deduplication
- Message delivery, retries, ordering
- Distributed locks and leases
- Caching, rate limiting, load balancing
- Fault tolerance and recovery
- Database transactions in distributed flows
- Outbox, sagas, circuit breakers, backpressure
- Hot partitions and bottlenecks
- Observability in distributed systems

## Future curriculum (not scheduled into immediate preparation)

- **Database Selection — Choosing the Right Database for a Workload:** compare relational OLTP,
  ScyllaDB/Cassandra, Redis, MongoDB, search engines, ClickHouse/warehouses, and CQRS projections
  by access pattern, consistency, query flexibility, growth, hot partitions, durability, and
  operations. This is a later HLD lesson, not a near-term calendar item.

## Design scenarios

| Scenario | Focus |
| --- | --- |
| Payment processing | ACID vs eventual consistency, idempotent payments, reconciliation |
| Real-time transactions / fraud | Stream ingestion, rules engine, low-latency paths, false positives |
| Data-platform architecture | Ingestion, lakehouse layers, batch vs stream, SLAs |
| [Latest vehicle location dashboard](latest-vehicle-location-dashboard.md) | Live vs replay lanes, latest-state correctness, snapshot recovery, freshness |

The dashboard is a **coached design exercise**, not an independent mock or evidence that the full
system-design track is covered. Progress and the next practice gap are recorded in the root
[progress tracker](../PROGRESS.md).
