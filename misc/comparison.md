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
| Many entities at once (by query) | 🥇 **The fastest**, destroying 4.5 times and adding/removing 3.6 times faster than the next best |
| Growing a world | 🥇 **The fastest**, 1.7 to 1.9 times faster than Frent and Friflo with 42% less memory |
| Giving memory back | 🥇 **The only one besides DefaultEcs that can trim**, and it frees the most |
| Iterating with SIMD | 🥈 **On par** with Frent and Friflo (within 5%) |
| Iterating with a chunk loop | 🥇 **Faster than Friflo and Frent's inline query**, a parallel query faster still |
| Entities that are scattered | 🥇 **No slowdown at all**, like Frent and Friflo |
| Destroying one by one | 🥈 On par with Frent, faster with 100,000 entities |
| Reading and writing through `EntityData` | 🥈 On par with Frent in random order |
| Adding and removing one by one | 🥉 About 2 times slower than Frent and Friflo |
| Convenient iteration (`InlineQuery`) | 🥈 1.2 times slower than Frent's inline query, a hand written `Unsafe.Add` loop is faster |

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
| **Arch, parallel query with SIMD** | **27.1** |
| **Arch, chunk loop with `Unsafe.Add`** | **28.1** |
| Frent, inline query | 31.7 |
| Arch, `InlineQuery` | 38.6 |
| Arch, source generated | 39.0 |
| **Arch, chunk loop with `Span`** | **42.1** |
| Friflo, chunks | 53.4 |
| Svelto.ECS | 190.3 |
| DefaultEcs | 225.9 |

{% hint style="success" %}
With a [**chunk**](../documentation/archetypes-and-chunks.md) loop and SIMD written by hand Arch is within 4% of Frent's SIMD helper and faster than the one of Friflo. Its parallel query is faster than Frent on one thread, the `Unsafe.Add` loop is 11% faster than Frent's inline query, and the `Span` loop is 21% faster than Friflo's chunk loop. `InlineQuery` and the generated code are 1.2 times as slow as Frent's inline query.
{% endhint %}

### Creating entities

Creating 100,000 entities in a new world, in milliseconds. "One by one" is a `Create` call per entity, "bulk" creates all of them with one call.

| Variant | Time |
| --- | ---: |
| **Arch, one by one** | **1.3 to 2.3** |
| **Arch, bulk** | **1.0** |
| Frent, bulk | 2.7 |
| Friflo, one by one | 3.7 |
| Frent, one by one | 6.5 |
| DefaultEcs | 11.5 |
| Svelto.ECS | 39.8 |

{% hint style="success" %}
Every way of creating entities in Arch is faster than any way of the other libraries. Memory is reserved first with `EnsureCapacity`, for Arch as for the others that have such a method.
{% endhint %}

### Many entities at once

Destroying, adding and removing with **one query** instead of one call per entity. This is where [**chunks**](../documentation/archetypes-and-chunks.md) shine, because whole chunks are processed at once. In milliseconds:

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

| Library | Time | Memory | Full garbage collections |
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

Iterating 1,000,000 entities, in microseconds. Frent and Friflo store everything in one big array and have no chunk size, in Arch you can choose one when you create the [`World`](../documentation/world.md) (`chunkSizeInBytes`).

| Variant | 16 KB (default) | 64 KB | 256 KB | Frent / Friflo (SIMD) |
| --- | ---: | ---: | ---: | ---: |
| Arch, `Span` loop | 498 | 435 | **419** | Friflo chunks 492 |
| Arch, SIMD | 223 | 189 | **167** | 167 / 163 |

{% hint style="success" %}
With **256 KB chunks** Arch's SIMD loop is as fast as Frent and within 3% of Friflo, and the `Span` loop is 15% faster than Friflo's. With 100,000 entities the size makes no difference, the default is just as fast.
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
| Destroy | 3.0 | 3.7 | 2.5 | 2.3 |
| Add and remove | 9.2 | 4.2 | 4.9 | 1.6 |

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

* **Adding and removing one at a time.** Adding and removing components one call at a time takes about 2 times longer than in Frent and Friflo, and almost 6 times longer than in DefaultEcs, which moves nothing. With a query Arch is the fastest.
* **Convenient iteration.** Frent's inline query is 1.2 times faster than Arch's `InlineQuery`. In Arch you get more speed with a hand written [**chunk**](../documentation/archetypes-and-chunks.md) loop, with `GetUsedSpan<T>()` or with the parallel query.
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
