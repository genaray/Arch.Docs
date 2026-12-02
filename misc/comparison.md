---
description: Arch compared to other ECS frameworks, and why you should choose it.
---

# Comparison

Which ECS should you choose? There are many good ones, and none is the best at everything. So here is an honest look at what sets Arch apart, how it performs next to others and where they are ahead.

## What sets Arch apart

* **Archetypes & chunks.** Entities with the same components live in fixed-size [**chunks**](../documentation/archetypes-and-chunks.md). Your world grows chunk by chunk without copying huge arrays and unused memory can be **trimmed** again. This sets Arch apart from many other ECSs.
* **Stable speed.** Arch iterates entities at the same speed no matter how they were created or changed, while ECS that keep every component in its own pool become several times slower (see below).
* **No garbage.** Queries and iteration do not allocate.
* **Plain C#.** Use classes and structs as [**components**](../documentation/entity.md), no pointers, no code generation required.
* **Runs anywhere.** .NET Standard 2.1, .NET 6, 8 and 10, so in a pure C# project, in Unity, Godot or Stride.
* **Parallel out of the box.** The [**JobScheduler**](../documentation/optimizations/jobscheduler.md) and parallel queries are part of Arch, no extra package.
* **Bare minimum, but not alone.** The core only does what an ECS has to do. [**Arch.Extended**](../extensions/page-3/) adds systems, an event bus, relationships, persistence and an inspector when you need them.

## Benchmarks

We measured Arch next to [**DefaultEcs**](https://github.com/Doraku/DefaultEcs), [**Friflo.Engine.ECS**](https://github.com/friflo/Friflo.Engine.ECS), [**Frent**](https://github.com/itsBuggingMe/Frent) and [**Svelto.ECS**](https://github.com/sebas77/Svelto.ECS) with the [**Arch.Benchmarks.Comparison**](https://github.com/genaray/Arch/tree/master/src/Arch.Benchmarks.Comparison) project, 100,000 entities with two components, .NET 8. Every library is used the way its documentation does it, and Arch with all its ways to iterate. All numbers are the steady state: the code is fully optimized by the JIT, like in a game that runs for longer than a few seconds.

{% hint style="info" %}
Every benchmark is made differently and none is the same as your game. Use these numbers to get a feeling, and measure with your own data if it matters!
{% endhint %}

### Iterating entities

Adds the value of one component to another one, in microseconds, **lower is better**.

| Variant                              |      Time |
|--------------------------------------|----------:|
| Frent, SIMD                          |      10.5 |
| **Arch, chunk loop with SIMD**       |  **11.0** |
| Friflo, SIMD                         |      11.2 |
| **Arch, parallel chunk query, SIMD** |  **27.7** |
| **Arch, parallel query**             |  **30.3** |
| Frent, inline query                  |      31.6 |
| **Arch, chunk loop with `Span`**     |  **45.6** |
| Friflo, chunks                       |      51.1 |
| Arch, `InlineQuery`                  |      71.7 |
| Arch, source generated               |      70.4 |
| DefaultEcs                           |     226.0 |
| Svelto.ECS                           |     216.5 |

{% hint style="success" %}
With a [**chunk**](../documentation/archetypes-and-chunks.md) loop and SIMD written by hand Arch is within 5% of Frent's SIMD helper and faster than the one of Friflo. Its parallel query is as fast as Frent on one thread, and the `Span` loop is 11% faster than Friflo's chunk loop and 37% faster than `InlineQuery`.
{% endhint %}

### Creating and many entities at once

Operations on many entities and creating entities are where Arch is the fastest, in milliseconds for 100,000 entities:

| Operation                    |  Arch | Best of the others            |
| ---------------------------- | ----: | ----------------------------- |
| Create (one by one)          |  1.28 | 3.65 (Friflo)                 |
| Create (bulk)                |  1.37 | 2.70 (Frent, bulk)            |
| Destroy (by query)           |  0.52 | 2.41 (DefaultEcs)             |
| Add and remove (by query)    |  0.51 | 1.79 (DefaultEcs)             |

### Many entities at once, 1,000,000 entities

With a million entities the gap grows, in milliseconds. Arch does it with one query, the others one entity at a time:

| Operation                  | Arch, by query | Frent | Friflo | DefaultEcs |
| -------------------------- | -------------: | ----: | -----: | ---------: |
| Destroy                    |        **6.0** |  33.1 |   37.4 |       49.2 |
| Add and remove a component |       **11.5** |  48.9 |   55.3 |       19.4 |

### Growing and shrinking

Because [**chunks**](../documentation/archetypes-and-chunks.md) have a fixed size, Arch grows without copying big arrays. Creating 1,000,000 entities in a new world without reserving memory:

| Library    |        Time | Allocated | Full collections (gen 2) |
|------------|------------:|----------:|-------------------------:|
| **Arch**   | **27.3 ms** | **42 MB** |                        0 |
| Frent      |     50.2 ms |     76 MB |                        2 |
| Friflo     |     48.1 ms |     72 MB |                        4 |
| DefaultEcs |    121.3 ms |    127 MB |                        3 |

And it gives memory back. After destroying 95% of 1,000,000 entities `world.TrimExcess()` brings Arch from 54 MB down to **36 MB**. Frent and Friflo have no way to trim (46 and 55 MB), DefaultEcs ends at 91 MB.

{% hint style="info" %}
We expected chunks to also make single creates smoother, since nothing is copied. The measurement does not show that, the longest create takes 5 to 16 ms in all libraries.
{% endhint %}

### Chunk size

Iterating 1,000,000 entities with two components, in microseconds. Frent and Friflo store everything in one array and have no chunk size:

| Variant           | 16 KB (default) | 64 KB | 256 KB | Frent / Friflo (SIMD) |
|-------------------|----------------:|------:|-------:|----------------------:|
| Arch, `Span` loop |             541 |   567 |    455 |     Friflo chunks 554 |
| Arch, SIMD        |             274 |   214 |    188 |             182 / 182 |

{% hint style="success" %}
Bigger chunks make Arch faster with many entities. With 256KB chunks its SIMD loop is within 3% of Frent and as fast as Friflo, and the `Span` loop is 18% faster than Friflo's. The size is set with `chunkSizeInBytes` when you create the [`World`](../documentation/world.md). With 100,000 entities it makes no difference.
{% endhint %}

### One entity at a time

Creating, destroying and changing entities one by one, in milliseconds for 100,000 entities:

| Operation              | Arch | Frent | Friflo | DefaultEcs |
| ---------------------- | ---: | ----: | -----: | ---------: |
| Create                 |  1.3 |   6.4 |    3.7 |       12.8 |
| Destroy                |  3.5 |   4.0 |    2.4 |        2.4 |
| Add and remove         |  9.4 |   4.6 |    5.1 |        1.8 |

Arch creates with a `Signature` here. The generic `Create<T0, T1>()` takes 2.4 ms and `Create(new T0(), new T1())` 2.4 ms, still faster than all others.

Reading one component and writing another one of every entity, in microseconds for 100,000 entities:

| Variant                                        | Creation order | Random order |
| ---------------------------------------------- | -------------: | -----------: |
| Friflo                                         |            585 |        1,035 |
| Frent                                          |            633 |        1,134 |
| **Arch, entity data looked up once**           |        **704** |    **1,142** |
| DefaultEcs                                     |            734 |        1,442 |
| Arch, through the world                        |            803 |        1,300 |
| Svelto.ECS                                     |          6,770 |       11,892 |

{% hint style="success" %}
Looking up the [**EntityData**](../documentation/optimizations/entitydata.md) once makes Arch as fast as Frent in random order and faster than DefaultEcs when you read and write several components of an entity.
{% endhint %}

### Entities that are scattered

What if the entities you iterate are not stored next to each other? That happens in every game that creates, destroys and changes entities over time. The same iteration with padding, in microseconds:

| Framework         | Next to each other | Scattered | Slower by |
| ----------------- | -----------------: | --------: | --------: |
| **Arch**          |           **67.5** |  **67.0** |  **none** |
| DefaultEcs        |              105.7 |     410.4 |      3.9x |
| Svelto.ECS        |              215.6 |   1,173.3 |      5.4x |

{% hint style="success" %}
[**Chunks**](../documentation/archetypes-and-chunks.md) keep the components of entities together, so Arch does not care where they were created. Libraries that store every component in its own pool become up to 5.7x slower. Frent and Friflo are archetype based as well and are not affected either.
{% endhint %}

## Where others are ahead

{% hint style="info" %}
We want you to choose Arch for the right reasons, so this is where others are better:

* **Adding and removing one at a time.** Adding and removing components one by one takes about 2 times longer than in Frent and Friflo, and 5 times longer than in DefaultEcs, which moves nothing. By query Arch is the fastest.
* **Convenient iteration.** Frent's inline query is 2.3 times faster than Arch's `InlineQuery`. In Arch you get the same speed with a hand written [**chunk**](../documentation/archetypes-and-chunks.md) loop, with `GetUsedSpan<T>()`, the source-generator or with the parallel query. Improvements are planned here.
* **SIMD helpers.** Frent and Friflo.Engine.ECS ship helpers to process components with SIMD. In Arch you write the loop yourself.
* **Less out of the box.** Arch is [**bare minimum**](../documentation/concepts.md#archs-promise) by design, so systems, events or persistence come with [**Arch.Extended**](../extensions/page-3/) and not with the core.
{% endhint %}

## Choose Arch if...

* your entities change a lot, and you want that to **never make your iteration slower**.
* you want **no garbage** and a world that can **grow and shrink** at runtime.
* you want to use **classes and structs** without pointers or code generation.
* you work in **Unity, Godot, Stride** or a plain .NET project.
* you want a small core that is **easy to learn** and tools around it ONLY when you need them.

You can find more benchmarks in the public [**Ecs.CSharp.Benchmark**](https://github.com/Doraku/Ecs.CSharp.Benchmark) and answers about the results in the [**FAQ**](faq.md).
