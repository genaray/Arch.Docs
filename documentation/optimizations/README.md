---
description: Optimize Arch ECS queries, bulk operations, parallel work and component access using measured bottlenecks.
---

# Performance guide

Arch provides several ways to process the same data. Start with the normal query API, profile your application, then choose the technique that addresses the bottleneck.

Arch combines **top-tier query performance with a bare-minimum core**. Its [optimized query results](../../misc/comparison.md#query-performance) sit alongside Frent and Friflo, while it leads entity creation and bulk structural changes among the libraries in the [C# ECS comparison](../../misc/comparison.md). The [benchmark page](../../misc/benchmarks.md) records the configurations, iteration results and trade-offs.

## Choose an optimization

| Bottleneck or requirement | Start here |
| --- | --- |
| Callback overhead in a small, frequently executed query | [Inline queries and chunk loops](query-techniques.md) |
| Passing update state without capturing a closure | [Passing data to queries](pass-on-data.md) |
| Creating, destroying or changing many entities | [Batch and bulk operations](batch-and-bulk.md) |
| Enough independent work to use multiple cores | [Multithreading](multithreading.md) |
| Scheduling work with dependencies | [Job scheduler](jobscheduler.md) |
| Repeated lookups on one entity | [EntityData](entitydata.md) |
| Tuning memory layout for large entity counts | [Chunk configuration](../world.md#customize) |
| Building without entity convenience methods | [PURE_ECS](pure_ecs.md) |

## Measure the complete operation

* Compare the same work, entity counts and component layouts.
* Reuse query descriptions, buffers and scheduler instances.
* Separate world growth and setup costs from steady-state iteration.
* Account for worker scheduling, synchronization and memory use.
* Recheck component-reference lifetimes after structural changes.

SIMD examples and parallel queries have different costs and requirements. A short query may run faster on one thread. Use the [C# ECS comparison](../../misc/comparison.md) to choose what to measure, then benchmark your application's workload.
