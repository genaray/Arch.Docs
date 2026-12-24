---
description: Compare Arch ECS query performance, memory use and minimal core with Friflo, Frent, DefaultEcs and Svelto.ECS.
---

# C# ECS comparison: Arch, Friflo, Frent and more

**Arch combines top-tier C# ECS query performance with a bare-minimum core and configurable chunks.** It is a strong all-round choice for games and simulations that need fast queries, efficient structural operations and control over memory growth.

Arch is also the **fastest C# ECS for entity creation and bulk structural changes among the libraries in this published comparison**.

The tables compare Arch with **Friflo.Engine.ECS, Frent, DefaultEcs and Svelto.ECS**. The result depends on the operation, API and configuration: Arch does not lead every row. Use this page to choose a library and the [benchmark details](benchmarks.md) to inspect the recorded methodology.

## Query performance <a href="#query-performance" id="query-performance"></a>

Arch is **among the fastest C# ECS libraries for optimized queries** in the recorded results. The table below compares single-threaded SIMD iteration over two components with one `int` each; times are in microseconds, lower is better.

| Entities | Arch chunk size | Arch SIMD | Frent SIMD | Friflo SIMD |
| --- | --- | ---: | ---: | ---: |
| 100,000 | 16 KB (default) | **10.5 µs** | 10.1 µs | 11.2 µs |
| 1,000,000 | 16 KB (default) | 223 µs | 167 µs | 166 µs |
| 1,000,000 | 256 KB | **167 µs** | 167 µs | 163 µs |

For 100,000 entities, Arch is within 4% of Frent and ahead of Friflo. With 1,000,000 entities and 256 KB chunks, it matches Frent and is within 3% of Friflo. Larger chunks reserve more space per archetype, so choose the layout for your workload.

Callback style, SIMD, chunk size and threading affect query costs. See [all iteration variants](benchmarks.md#iterating-entities) for delegate, inline, chunk and parallel results, and [chunk sizes](#chunk-size) for the memory/performance choice.

## Performance with a bare-minimum core

Arch keeps the core focused on entity storage and processing. Use ordinary C# components and queries directly; add systems, persistence, relationships, source generators and inspection through [Arch.Extended](../extensions/page-3/README.md).

The combination of query speed, efficient bulk operations, configurable storage and optional tooling is Arch's main design strength. Choose the [query technique](../documentation/optimizations/query-techniques.md) you need and install the higher-level tools your application uses.

## Arch vs Friflo ECS

Choose **Arch** when you want top-tier query performance together with fast entity creation, query-based bulk changes, configurable chunks and a small core with optional tools. In the recorded growth test, Arch created 1,000,000 entities in 25.1 ms with 42 MB allocated, compared with Friflo's 41.8 ms and 72 MB.

Friflo was faster for the recorded per-entity component reads and writes, and for adding and removing components one entity at a time. It also provides integrated features such as systems and SIMD helpers; Arch offers systems through [Arch.Extended](../extensions/page-3/README.md) and lets you write SIMD chunk loops directly.

For current Arch 3.2.0 component checks and reference rules, see [Safety and component access](../documentation/safety.md). The benchmark run below used an earlier development build, identified in the version table.

## What sets Arch apart

* **Archetypes & chunks.** Entities with the same components live together in fixed-size [**chunks**](../documentation/archetypes-and-chunks.md). Your world grows chunk by chunk without copying huge arrays, and unused memory can be **trimmed** again.
* **Top-tier queries.** [SIMD chunk loops](#query-performance) place Arch among the fastest measured libraries; inline and parallel APIs let you choose the execution style.
* **Dense iteration.** Arch avoids the scattered-pool slowdown in the recorded iteration test.
* **Bulk operations.** Arch led the recorded tests for bulk creation, destruction and component changes. See the [bulk API](../documentation/optimizations/batch-and-bulk.md).
* **Allocation-free iteration.** Queries can process existing component data without allocations. Application callbacks and world growth can still allocate.
* **Plain C#.** Use classes and structs as [**components**](../documentation/entity.md), no pointers and no code generation required.
* **Engine-independent.** Targets .NET Standard 2.1, .NET 6, .NET 8 and .NET 10. See [platforms and compatibility](../platforms.md) for engine and AOT integration.
* **Parallel out of the box.** The [**JobScheduler**](../documentation/optimizations/jobscheduler.md) and parallel queries are part of Arch, no extra package.
* **Bare minimum, but not alone.** The core only does what an ECS has to do. [**Arch.Extended**](../extensions/page-3/) adds systems, an event bus, relationships, persistence and an inspector when you need them.

## Arch at a glance

Results cover 100,000 entities unless specified. The growth and trimming tests start with a target of 1,000,000 entities.

| | Result |
| --- | --- |
| Creating entities | 🥇 **The fastest**, one by one and in bulk (up to 5 times faster than Frent) |
| Many entities at once (by query) | 🥇 **The fastest recorded paths**, destroying 4.4 times and adding/removing 3.6 times faster than the next best at 100,000 entities |
| Growing a world | **Lowest time and allocation** for 1,000,000 entities without preallocation (25.1 ms, 42 MB allocated) |
| Giving memory back | **Lowest managed memory after trimming** (35.9 MB) |
| Iterating with SIMD | Within 4% of Frent at 100,000 entities. At 1,000,000, Arch took 223 µs with default chunks and matched Frent at 167 µs with 256 KB chunks. |
| Iterating with a chunk loop | Arch's `Unsafe.Add` loop took 28.1 µs and its `Span` loop took 42.1 µs |
| Scattered entities | No measured slowdown for Arch (67.5 µs contiguous, 67.0 µs scattered) |
| Destroying one by one | 2.97 ms, behind DefaultEcs and Friflo and ahead of Frent at 100,000 entities |
| Reading and writing through `EntityData` | 1,161 µs in random order, close to Frent's 1,127 µs |
| Adding and removing a component | [By query](#many-entities-at-once) **0.45 ms** vs. [one entity at a time](#one-entity-at-a-time) **9.24 ms** for 100,000 entities |
| Inline iteration | Arch `InlineQuery` took 38.6 µs vs. 31.7 µs for Frent |

## Benchmarks

We measured Arch next to four other ECS with the [**Arch.Benchmarks.Comparison**](https://github.com/genaray/Arch/tree/master/src/Arch.Benchmarks.Comparison) project. This is what was compared:

| Library | Version |
| --- | --- |
| **Arch** | **the development version after 3.0.0** (`master`, with the performance changes of the next release) |
| [**DefaultEcs**](https://github.com/Doraku/DefaultEcs) | 0.17.2 |
| [**Friflo.Engine.ECS**](https://github.com/friflo/Friflo.Engine.ECS) | 3.6.0 |
| [**Frent**](https://github.com/itsBuggingMe/Frent) | 0.4.0-beta |
| [**Svelto.ECS**](https://github.com/sebas77/Svelto.ECS) | 3.3.2 |
| Measured with | .NET 8, BenchmarkDotNet 0.15.2, Linux (WSL), 22 cores |

* Entities have **two components** with one `int` each, 100,000 entities if not said otherwise. Every library is used the way its own documentation does it, and Arch with all its ways to iterate.
* **Steady state:** the code is fully optimized by the JIT from the first call, like in a game that runs for more than a few seconds. All libraries were measured the same way.
* Time is always **lower is better**. The benchmarks are made differently and none is the same as your game, so use the numbers to get a feeling and measure with your own data if it matters!

{% hint style="info" %}
You can find **all results**, including adding and removing with 1,000,000 entities, the comparison with Arch 3.0.0 and how to run the benchmarks yourself, on the page [**Benchmarks**](benchmarks.md).
{% endhint %}

### Iterating entities

Adds the value of one component to another one, in microseconds. SIMD means that several values are added with one CPU instruction.

| Variant | Time |
| --- | ---: |
| Frent, SIMD | 10.1 |
| **Arch, chunk loop with SIMD** | **10.5** |
| Friflo, SIMD | 11.2 |
| **Arch, parallel query** | **25.8** |
| **Arch, parallel chunk query with SIMD** | **27.1** |
| **Arch, chunk loop with `Unsafe.Add`** | **28.1** |
| Frent, inline query | 31.7 |
| Arch, `InlineQuery` | 38.6 |
| Arch, source generated | 39.0 |
| **Arch, chunk loop with `Span`** | **42.1** |
| Friflo, chunks | 53.4 |
| Arch, delegate query | 152.1 |
| Frent, delegate query | 182.6 |
| Svelto.ECS | 190.3 |
| DefaultEcs | 225.9 |

{% hint style="success" %}
With a hand-written [**SIMD chunk loop**](../documentation/archetypes-and-chunks.md), Arch is within 4% of Frent and faster than Friflo in this 100,000-entity test. The parallel rows use multiple cores; the other rows use one thread. The `Unsafe.Add` loop is 11% faster than Frent's inline query, while Arch's `InlineQuery` is 1.2 times as slow.
{% endhint %}

### Creating entities

Creating 100,000 entities in a new world, in milliseconds. "One by one" is a `Create` call per entity, "bulk" creates all of them with one call.

| Variant | Time |
| --- | ---: |
| **Arch, one by one** | **1.3 to 2.3** |
| **Arch, bulk** | **1.0** |
| Frent, bulk | 2.7 |
| Friflo, resolved archetype | 3.69 |
| Friflo, component values | 6.52 |
| Frent, one by one | 6.55 |
| DefaultEcs | 11.5 |
| Svelto.ECS | 39.8 |

{% hint style="success" %}
All recorded Arch creation variants are faster than the competing creation variants listed here. Memory is reserved first with `EnsureCapacity` where available. See the [complete results](benchmarks.md#creating-entities) for the exact APIs.
{% endhint %}

### Many entities at once

Destroying, adding and removing with **one query** instead of one call per entity is a strength of Arch's [bulk API](../documentation/optimizations/batch-and-bulk.md). The table compares these bulk operations with the recorded per-entity paths in the other libraries; it measures the chosen API as well as storage design. In milliseconds:

| Operation | Arch, by query | Next best | The others |
| --- | ---: | --- | --- |
| Destroy 100,000 | **0.53** | 2.34 (DefaultEcs) | Friflo 2.49, Frent 3.71 |
| Add and remove a component, 100,000 | **0.45** | 1.63 (DefaultEcs) | Frent 4.25, Friflo 4.86 |
| Destroy 1,000,000 | **5.7** | 25.2 (Friflo) | Frent 31.3, DefaultEcs 41.4 |
| Add and remove a component, 1,000,000 | **9.3** | 18.0 (DefaultEcs) | Frent 44.5, Friflo 49.4 |

{% hint style="success" %}
Arch destroys 1,000,000 entities **4.4 times faster** than the next best, and adds and removes a component on 100,000 entities **9.4 times faster** than Frent.
{% endhint %}

### Growing and shrinking

Because chunks have a fixed size, Arch grows without copying big arrays. Creating 1,000,000 entities in a new world **without reserving memory**:

| Library | Time | Allocated | Full garbage collections |
| --- | ---: | ---: | ---: |
| **Arch** | **25.1 ms** | **42 MB** | **0** |
| Frent | 47.0 ms | 76 MB | 2 |
| Friflo | 41.8 ms | 72 MB | 4 |
| DefaultEcs | 118.4 ms | 127 MB | 3 |

And Arch gives memory back. After destroying 95% of 1,000,000 entities, `world.TrimExcess()` brings it from 54 MB down to **36 MB**. Frent and Friflo have no way to trim (46 and 55 MB), DefaultEcs ends at 91 MB.

{% hint style="info" %}
We expected chunks to also make single creates smoother, since nothing is copied. The measurement does not show that, the longest create takes 5 to 16 ms in all libraries.
{% endhint %}

### Chunk size

Iterating 1,000,000 entities, in microseconds. Only Arch uses the chunk size set on the [`World`](../documentation/world.md) (`chunkSizeInBytes`). The other rows show the timings recorded alongside each Arch configuration.

| Variant | 16 KB (default) | 64 KB | 256 KB |
| --- | ---: | ---: | ---: |
| Arch, `Span` loop | 498 | 435 | **419** |
| Arch, SIMD | 223 | 189 | **167** |
| Friflo, chunks | 508 | 516 | 492 |
| Friflo, SIMD | 166 | 169 | 163 |
| Frent, SIMD | 167 | 168 | 167 |

{% hint style="success" %}
With **256 KB chunks** Arch's SIMD loop is as fast as Frent and within 3% of Friflo, and the `Span` loop is 15% faster than Friflo's. At 100,000 entities the tested chunk sizes were within 10% of each other.
{% endhint %}

### Entities that are scattered

What if the entities you iterate are not stored next to each other? That happens in every game that creates, destroys and changes entities over time. The same iteration with padding between the entities, in microseconds, measured with the reduced [Ecs.CSharp.Benchmark](https://github.com/Doraku/Ecs.CSharp.Benchmark) (a separate benchmark, so the absolute numbers differ from the table above):

| Library | Next to each other | Scattered | Slower by |
| --- | ---: | ---: | ---: |
| **Arch** | **67.5** | **67.0** | **none** |
| DefaultEcs | 105.7 | 410.4 | 3.9x |
| Svelto.ECS | 215.6 | 1,173.3 | 5.4x |

{% hint style="success" %}
Arch's iteration time barely changed with padding. DefaultEcs took 3.9× as long and Svelto.ECS took 5.4× as long in this test.
{% endhint %}

### One entity at a time

Destroying and changing entities **one call per entity**, in milliseconds for 100,000 entities:

| Operation | Arch | Frent | Friflo | DefaultEcs |
| --- | ---: | ---: | ---: | ---: |
| Destroy | 2.97 | 3.71 | 2.49 | 2.34 |
| Add and remove | 9.24 | 4.25 | 4.86 | 1.63 |

Arch took **2.17× as long as Frent** and **1.90× as long as Friflo** for per-entity add/remove calls. The [separate comparison with Arch 3.0.0](benchmarks.md#adding-and-removing) measures how Arch changed between builds. In that test, time fell from 9.33 ms to 8.33 ms (11%).

Reading one component and writing another one of every entity, in microseconds:

| Variant | Creation order | Random order |
| --- | ---: | ---: |
| Friflo | 522 | 983 |
| Frent | 606 | 1,127 |
| **Arch, [entity data](../documentation/optimizations/entitydata.md) looked up once** | **659** | **1,161** |
| DefaultEcs | 674 | 1,339 |
| Arch, through the world | 763 | 1,272 |
| Svelto.ECS | 6,069 | 9,350 |

{% hint style="success" %}
Looking up the [**EntityData**](../documentation/optimizations/entitydata.md) once makes Arch within 3% of Frent in random order and faster than DefaultEcs when you read and write several components of an entity.
{% endhint %}

## Where others are ahead

{% hint style="info" %}
We want you to choose Arch for the right reasons, so this is where others are better:

* **Adding and removing one at a time.** DefaultEcs, Frent and Friflo all finished ahead of Arch in the [per-entity test](#one-entity-at-a-time). When a single query selects the whole group, Arch recorded the [lowest time](#many-entities-at-once).
* **Inline iteration.** Frent's inline query took 31.7 µs. Arch's `InlineQuery` took 38.6 µs. Arch's hand-written `Unsafe.Add` loop took 28.1 µs.
* **SIMD helpers.** Frent and Friflo.Engine.ECS ship helpers to process components with SIMD. In Arch you write the loop yourself.
* **Optional higher-level tools.** Arch keeps the core small. Systems, persistence and an inspector come through [**Arch.Extended**](../extensions/page-3/README.md); built-in entity events are a separate core build option.
{% endhint %}

## Choose Arch if...

* you want **top-tier query performance and a bare-minimum core**, with higher-level tools added only when needed.
* you want **dense component storage** as entities are created, removed and regrouped.
* you create, destroy or change **many entities at once**, for example waves of enemies, projectiles or particles.
* you want **allocation-free query iteration** and control over a world's **growth and unused storage**.
* you want to use **classes and structs** without pointers or code generation.
* you work in **Unity, Godot, Stride** or a plain .NET project.
* you want a small core that is **easy to learn** and tools around it ONLY when you need them.

You can find more benchmarks in the public [**Ecs.CSharp.Benchmark**](https://github.com/Doraku/Ecs.CSharp.Benchmark) and answers about the results in the [**FAQ**](faq.md).
