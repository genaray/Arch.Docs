---
description: Arch compared to other ECS frameworks, and why you should choose it.
---

# Comparison

Which ECS should you choose? There are many good ones and none is the best at everything. So here is an honest look at what sets Arch apart, how fast it is next to the others and where they are ahead.

## What sets Arch apart

* **Archetypes & chunks.** Entities with the same components live together in fixed-size [**chunks**](../documentation/archetypes-and-chunks.md). Your world grows chunk by chunk without copying huge arrays, and unused memory can be **trimmed** again.
* **Stable speed.** Arch iterates at the same speed no matter how entities were created or changed. ECS that keep every component in its own pool become several times slower (see below).
* **Fast on many entities.** Creating, destroying, adding and removing with a [**query**](../documentation/optimizations/batch-and-bulk.md) handles thousands of entities in one go, up to **9 times faster** than the others.
* **No garbage.** Queries and iteration do not allocate.
* **Plain C#.** Use classes and structs as [**components**](../documentation/entity.md), no pointers and no code generation required.
* **Runs anywhere.** .NET Standard 2.1, .NET 6 and 8, so in a pure C# project, in Unity, Godot or Stride.
* **Parallel out of the box.** The [**JobScheduler**](../documentation/optimizations/jobscheduler.md) and parallel queries are part of Arch, no extra package.
* **Bare minimum, but not alone.** The core only does what an ECS has to do. [**Arch.Extended**](../extensions/page-3/) adds systems, an event bus, relationships, persistence and an inspector when you need them.

## Arch at a glance

How does Arch do in the benchmarks below? In short:

| | Result |
| --- | --- |
| Creating entities | 🥇 **The fastest**, one by one and in bulk (up to 5 times faster than Frent) |
| Many entities at once (by query) | 🥇 **The fastest**, destroying 4.6 times and adding/removing 3.5 times faster than the next best |
| Growing a world | 🥇 **The fastest**, 1.8 times faster than Frent and Friflo with 42% less memory |
| Giving memory back | 🥇 **The only one besides DefaultEcs that can trim**, and it frees the most |
| Iterating with SIMD | 🥈 **On par** with Frent and Friflo (within 5%) |
| Iterating with a chunk loop | 🥇 **Faster than Friflo**, a parallel query as fast as Frent |
| Entities that are scattered | 🥇 **No slowdown at all**, like Frent and Friflo |
| Destroying one by one | 🥈 On par with Frent |
| Reading and writing through `EntityData` | 🥈 On par with Frent in random order |
| Adding and removing one by one | 🥉 About 2 times slower than Frent and Friflo |
| Convenient iteration (`InlineQuery`) | 🥉 2.3 times slower than Frent's inline query, a hand written loop is as fast |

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
| Frent, SIMD | 10.5 |
| **Arch, chunk loop with SIMD** | **11.0** |
| Friflo, SIMD | 11.2 |
| **Arch, parallel query with SIMD** | **27.7** |
| **Arch, parallel query** | **30.3** |
| Frent, inline query | 31.6 |
| **Arch, chunk loop with `Span`** | **45.6** |
| Friflo, chunks | 51.1 |
| Arch, `InlineQuery` | 71.7 |
| Arch, source generated | 70.4 |
| Svelto.ECS | 216.5 |
| DefaultEcs | 226.0 |

{% hint style="success" %}
With a [**chunk**](../documentation/archetypes-and-chunks.md) loop and SIMD written by hand Arch is within 5% of Frent's SIMD helper and faster than the one of Friflo. Its parallel query is as fast as Frent on one thread, and the `Span` loop is 11% faster than Friflo's chunk loop and 37% faster than `InlineQuery`.
{% endhint %}

### Creating entities

Creating 100,000 entities in a new world, in milliseconds. "One by one" is a `Create` call per entity, "bulk" creates all of them with one call.

| Variant | Time |
| --- | ---: |
| **Arch, one by one** | **1.3 to 2.4** |
| **Arch, bulk** | **1.4** |
| Frent, bulk | 2.7 |
| Friflo, one by one | 3.7 |
| Frent, one by one | 6.4 |
| DefaultEcs | 12.8 |
| Svelto.ECS | 48.4 |

{% hint style="success" %}
Every way of creating entities in Arch is faster than any way of the other libraries. Memory is reserved first with `EnsureCapacity`, for Arch as for the others that have such a method.
{% endhint %}

### Many entities at once

Destroying, adding and removing with **one query** instead of one call per entity. This is where [**chunks**](../documentation/archetypes-and-chunks.md) shine, because whole chunks are processed at once. In milliseconds:

| Operation | Arch, by query | Next best | The others |
| --- | ---: | --- | --- |
| Destroy 100,000 | **0.52** | 2.41 (DefaultEcs) | Friflo 2.44, Frent 3.96 |
| Add and remove a component, 100,000 | **0.51** | 1.79 (DefaultEcs) | Frent 4.59, Friflo 5.09 |
| Destroy 1,000,000 | **6.0** | 33.1 (Frent) | Friflo 37.4, DefaultEcs 49.2 |
| Add and remove a component, 1,000,000 | **11.5** | 19.4 (DefaultEcs) | Frent 48.9, Friflo 55.3 |

{% hint style="success" %}
Arch destroys 1,000,000 entities **5.5 times faster** than the next best, and adds and removes a component on 100,000 entities **9 times faster** than Frent.
{% endhint %}

### Growing and shrinking

Because chunks have a fixed size, Arch grows without copying big arrays. Creating 1,000,000 entities in a new world **without reserving memory**:

| Library | Time | Memory | Full garbage collections |
| --- | ---: | ---: | ---: |
| **Arch** | **27.3 ms** | **42 MB** | **0** |
| Frent | 50.2 ms | 76 MB | 2 |
| Friflo | 48.1 ms | 72 MB | 4 |
| DefaultEcs | 121.3 ms | 127 MB | 3 |

And Arch gives memory back. After destroying 95% of 1,000,000 entities, `world.TrimExcess()` brings it from 54 MB down to **36 MB**. Frent and Friflo have no way to trim (46 and 55 MB), DefaultEcs ends at 91 MB.

{% hint style="info" %}
We expected chunks to also make single creates smoother, since nothing is copied. The measurement does not show that, the longest create takes 5 to 16 ms in all libraries.
{% endhint %}

### Chunk size

Iterating 1,000,000 entities, in microseconds. Frent and Friflo store everything in one big array and have no chunk size, in Arch you can choose one when you create the [`World`](../documentation/world.md) (`chunkSizeInBytes`).

| Variant | 16 KB (default) | 64 KB | 256 KB | Frent / Friflo (SIMD) |
| --- | ---: | ---: | ---: | ---: |
| Arch, `Span` loop | 541 | 567 | **455** | Friflo chunks 554 |
| Arch, SIMD | 274 | 214 | **188** | 182 / 182 |

{% hint style="success" %}
With **256 KB chunks** Arch's SIMD loop is within 3% of Frent and as fast as Friflo, and the `Span` loop is 18% faster than Friflo's. With 100,000 entities the size makes no difference, the default is just as fast.
{% endhint %}

### Entities that are scattered

What if the entities you iterate are not stored next to each other? That happens in every game that creates, destroys and changes entities over time. The same iteration with padding between the entities, in microseconds, measured with the reduced [Ecs.CSharp.Benchmark](https://github.com/Doraku/Ecs.CSharp.Benchmark) (a separate benchmark, so the absolute numbers differ from the table above):

| Library | Next to each other | Scattered | Slower by |
| --- | ---: | ---: | ---: |
| **Arch** | **67.5** | **67.0** | **none** |
| DefaultEcs | 105.7 | 410.4 | 3.9x |
| Svelto.ECS | 215.6 | 1,173.3 | 5.4x |

{% hint style="success" %}
[**Chunks**](../documentation/archetypes-and-chunks.md) keep the components of entities together, so Arch does not care where they were created. Libraries that store every component in its own pool become up to 5.7x slower. Frent and Friflo are archetype based as well and are not affected either.
{% endhint %}

### One entity at a time

Destroying and changing entities **one call per entity**, in milliseconds for 100,000 entities:

| Operation | Arch | Frent | Friflo | DefaultEcs |
| --- | ---: | ---: | ---: | ---: |
| Destroy | 3.5 | 4.0 | 2.4 | 2.4 |
| Add and remove | 9.4 | 4.6 | 5.1 | 1.8 |

Reading one component and writing another one of every entity, in microseconds:

| Variant | Creation order | Random order |
| --- | ---: | ---: |
| Friflo | 585 | 1,035 |
| Frent | 633 | 1,134 |
| **Arch, [entity data](../documentation/optimizations/entitydata.md) looked up once** | **704** | **1,142** |
| DefaultEcs | 734 | 1,442 |
| Arch, through the world | 803 | 1,300 |
| Svelto.ECS | 6,770 | 11,892 |

{% hint style="success" %}
Looking up the [**EntityData**](../documentation/optimizations/entitydata.md) once makes Arch as fast as Frent in random order and faster than DefaultEcs when you read and write several components of an entity.
{% endhint %}

## Where others are ahead

{% hint style="info" %}
We want you to choose Arch for the right reasons, so this is where others are better:

* **Adding and removing one at a time.** Adding and removing components one call at a time takes about 2 times longer than in Frent and Friflo, and 5 times longer than in DefaultEcs, which moves nothing. With a query Arch is the fastest.
* **Convenient iteration.** Frent's inline query is 2.3 times faster than Arch's `InlineQuery`. In Arch you get the same speed with a hand written [**chunk**](../documentation/archetypes-and-chunks.md) loop, with `GetUsedSpan<T>()` or with the parallel query.
* **SIMD helpers.** Frent and Friflo.Engine.ECS ship helpers to process components with SIMD. In Arch you write the loop yourself.
* **Less out of the box.** Arch is [**bare minimum**](../documentation/concepts.md#archs-promise) by design, so systems, events or persistence come with [**Arch.Extended**](../extensions/page-3/) and not with the core.
{% endhint %}

## Choose Arch if...

* your entities change a lot, and you want that to **never make your iteration slower**.
* you create, destroy or change **many entities at once**, for example waves of enemies, projectiles or particles.
* you want **no garbage** and a world that can **grow and shrink** at runtime.
* you want to use **classes and structs** without pointers or code generation.
* you work in **Unity, Godot, Stride** or a plain .NET project.
* you want a small core that is **easy to learn** and tools around it ONLY when you need them.

You can find more benchmarks in the public [**Ecs.CSharp.Benchmark**](https://github.com/Doraku/Ecs.CSharp.Benchmark) and answers about the results in the [**FAQ**](faq.md).
