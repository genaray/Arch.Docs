---
description: Recorded Arch ECS benchmarks against Friflo, Frent, DefaultEcs and Svelto.ECS, with methodology, API variants and reproduction commands.
---

# Arch ECS benchmarks

This page records Arch's performance against other C# ECS libraries and an Arch 3.0.0 baseline. Start with the [**C# ECS comparison**](comparison.md) for the main results and selection criteria.

{% hint style="info" %}
These are archived measurements of a **development build after Arch 3.0.0**, not a fresh run of the 3.2.0 package used in the Quickstart. They were measured on **one machine** (WSL, 22 cores), mostly in **one run**. The original record does not identify an exact commit, CPU model or run date. Preserve that scope when citing the results; new runs should record all three.
{% endhint %}

* [**Arch next to other ECS**](benchmarks.md#arch-next-to-other-ecs): iterating, creating, destroying, adding and removing, reading and writing, chunk sizes, growing, memory and latency.
* [**Compared with Arch 3.0.0**](benchmarks.md#arch-next-to-its-last-release): the recorded development changes, including adding and removing.
* [**Run them yourself**](benchmarks.md#run-them-yourself)

## Arch next to other ECS

[`Arch.Benchmarks.Comparison`](https://github.com/genaray/Arch/tree/master/src/Arch.Benchmarks.Comparison) measures Arch next to [**DefaultEcs**](https://github.com/Doraku/DefaultEcs) 0.17.2, [**Friflo.Engine.ECS**](https://github.com/friflo/Friflo.Engine.ECS) 3.6.0, [**Frent**](https://github.com/itsBuggingMe/Frent) 0.4.0-beta and [**Svelto.ECS**](https://github.com/sebas77/Svelto.ECS) 3.3.2.

* Entities have two components with one `int` each, 100,000 entities if not said otherwise. .NET 8, BenchmarkDotNet 0.15.2, one process per benchmark, `--job short --iterationCount 10 --warmupCount 4`.
* Every library is used the way its documentation does it. Memory is reserved first where a library can do that.
* **Steady state:** the numbers were measured with the JIT fully optimizing every method from its first call (`DOTNET_TieredCompilation=0`), like in a game that runs for longer than a few seconds. A short run ends before the JIT is done and makes generic code several times slower than it is later. All libraries were measured the same way.
* Svelto.ECS entities have a fixed set of components, so it is not part of the adding and removing.
* The multithreaded variants of Friflo and DefaultEcs take milliseconds in this environment, the public results show microseconds. They are not part of it.

### Iterating entities

Adds the value of one component to the other one, in µs, **lower is better**.

| Variant | µs |
| --- | ---: |
| Frent, SIMD | 10.1 |
| **Arch, chunk loop with SIMD** | **10.5** |
| Friflo, SIMD | 11.2 |
| **Arch, parallel query** | **25.8** |
| **Arch, parallel chunk query with SIMD** | **27.1** |
| **Arch, chunk loop with `Unsafe.Add`** | **28.1** |
| Frent, `QueryInline` | 31.7 |
| Arch, `InlineQuery` | 38.6 |
| Arch, source generated (`Arch.System.SourceGenerator`) | 39.0 |
| **Arch, chunk loop with `Span`** | **42.1** |
| Friflo, chunks | 53.4 |
| Arch, `Query` with a delegate | 152.1 |
| Frent, `QueryDelegate` | 182.6 |
| Svelto.ECS | 190.3 |
| DefaultEcs, `EntitySetSystem` | 225.9 |

`InlineQuery` and the generated code are now 1.2 times as slow as Frent's inline query (they were 2.3 times), the `Unsafe.Add` chunk loop is faster than it. The delegate variants depend on the dynamic PGO of the JIT, which is off in this run. With the default JIT settings Arch's delegate query took 60.6 µs and Frent's 40.9 µs.

### Creating entities

Creating 100,000 entities in a new world, in ms.

| Variant | ms |
| --- | ---: |
| **Arch, bulk (`Create<T0, T1>(amount)`)** | **1.01** |
| **Arch, one by one with a `Signature`** | **1.32** |
| **Arch, one by one generic (`Create<T0, T1>()`)** | **2.07** |
| **Arch, one by one with values (`Create(new T0(), new T1())`)** | **2.17** |
| **Arch, one by one with `ComponentType[]`** | **2.26** |
| Frent, bulk | 2.70 |
| Friflo, from a resolved archetype | 3.69 |
| Friflo, `CreateEntity(new T0(), new T1())` | 6.52 |
| Frent, one by one | 6.55 |
| DefaultEcs | 11.47 |
| Svelto.ECS | 39.79 |

### Destroying entities

Destroying entities in the order they were created, in ms.

| Variant | 100,000 entities | 1,000,000 entities |
| --- | ---: | ---: |
| **Arch, by query (`Destroy(in QueryDescription)`)** | **0.53** | **5.7** |
| DefaultEcs | 2.34 | 41.4 |
| Friflo | 2.49 | 25.2 |
| Arch, one by one | 2.97 | 31.8 |
| Frent | 3.71 | 31.3 |
| Svelto.ECS | 16.1 | 174.3 |

### Adding and removing components

Adding a third component to every entity and removing it again, in ms.

| Variant | 100,000 entities | 1,000,000 entities |
| --- | ---: | ---: |
| **Arch, by query** | **0.45** | **9.3** |
| DefaultEcs | 1.63 | 18.0 |
| Frent | 4.25 | 44.5 |
| Friflo | 4.86 | 49.4 |
| Arch, one by one | 9.24 | 92.3 |

For **100,000 entities**, Arch's query took **0.45 ms**. The fastest competing per-entity implementation, DefaultEcs, took 1.63 ms. Arch's own per-entity calls took **9.24 ms**, about 2.17× as long as Frent and 1.90× as long as Friflo. Arch moves entities between archetypes when their component sets change. DefaultEcs stores components in separate pools.

The [comparison with Arch 3.0.0](#adding-and-removing) below uses a separate benchmark to measure changes between Arch builds.

### Reading and writing components

Reads one component and writes another one of every entity, in µs.

| Variant | Creation order | Random order |
| --- | ---: | ---: |
| Friflo | 522 | 983 |
| Frent | 606 | 1,127 |
| **Arch, [EntityData](../documentation/optimizations/entitydata.md) looked up once** | **659** | **1,161** |
| DefaultEcs | 674 | 1,339 |
| Arch, `World.Get` / `World.Set` | 763 | 1,272 |
| Arch, `entity.Get` / `entity.Set` | 858 | 1,514 |
| Svelto.ECS | 6,069 | 9,350 |

### Chunk size

Iterating 1,000,000 entities with two components, in µs. Frent and Friflo store everything in one array and have no chunk size. At 100,000 entities the tested chunk sizes were within 10% of each other.

| Variant | 16 KB (default) | 64 KB | 256 KB |
| --- | ---: | ---: | ---: |
| Arch, `Span` loop | 498 | 435 | **419** |
| Arch, SIMD | 223 | 189 | **167** |
| Friflo, chunks | 508 | 516 | 492 |
| Friflo, SIMD | 166 | 169 | 163 |
| Frent, SIMD | 167 | 168 | 167 |

With 256 KB chunks Arch's SIMD loop is as fast as Frent and within 3% of Friflo, and its `Span` loop is 15% faster than Friflo's chunk loop. With the default 16 KB the SIMD loop is 34% behind Frent. The single runs vary by about 10% at this size. A plain loop over one big array against Arch's chunks gives the same picture: 16 KB chunks cost 32% with 1,000,000 entities, 64 KB are equal and 256 KB are 5% faster.

### Growing and giving memory back

Creating 1,000,000 entities one by one in a new world **without reserving memory**:

| Library | Time | Allocated | Full collections (gen 2) |
| --- | ---: | ---: | ---: |
| **Arch** | **25.1 ms** | **42 MB** | **0** |
| Frent | 47.0 ms | 76 MB | 2 |
| Friflo | 41.8 ms | 72 MB | 4 |
| DefaultEcs | 118.4 ms | 127 MB | 3 |

1,000,000 entities are created, 95% are destroyed and the managed memory is measured after a full garbage collection, in MB:

| Library | All entities | After destroying 95% | After trimming |
| --- | ---: | ---: | ---: |
| **Arch** | 46.2 | 54.2 | **35.9** |
| Frent | 45.6 | 45.6 | cannot trim |
| Friflo | 51.4 | 55.4 | cannot trim |
| DefaultEcs | 86.2 | 115.1 | 91.2 |

Arch frees chunks with `world.TrimExcess()` and ends with the least memory. It does not get close to the 5% that are left, because the table of entity ids stays.

### Latency of single creates

Creating 1,000,000 entities one by one without reserving memory and measuring **every** create, the median of five rounds, in µs.

| Library | Mean | 99.9th percentile | Longest | Creates over 1 ms | Collections gen 0 / 1 / 2 |
| --- | ---: | ---: | ---: | ---: | --- |
| Arch | 0.06 | 4.6 | 6,190 | 1 | 4 / 3 / 1 |
| Frent | 0.06 | 1.5 | 7,798 | 3 | 0 / 0 / 0 |
| Friflo | 0.07 | 3.5 | 4,959 | 3 | 0 / 0 / 0 |
| DefaultEcs | 0.14 | 4.2 | 15,559 | 8 | 2 / 1 / 0 |

We expected chunks to make single creates smoother, since nothing is copied. They do not, the longest create takes 5 to 16 ms in all libraries and no library is clearly smoother.

### Entities that are scattered

The same iteration when the entities were created, destroyed and changed over time (padding between them), in µs. From the reduced [Ecs.CSharp.Benchmark](https://github.com/Doraku/Ecs.CSharp.Benchmark), a separate benchmark with other components, so the absolute numbers differ from the iteration table above:

| Framework | Next to each other | Scattered | Slower by |
| --- | ---: | ---: | ---: |
| **Arch** | **67.5** | **67.0** | **none** |
| DefaultEcs | 105.7 | 410.4 | 3.9x |
| Svelto.ECS | 215.6 | 1,173.3 | 5.4x |

The archived table has no scattered iteration results for Frent or Friflo.

## Compared with Arch 3.0.0 <a href="#arch-next-to-its-last-release" id="arch-next-to-its-last-release"></a>

The recorded development build against the package `Arch 3.0.0` with the same dependencies, 174 benchmarks of `Arch.Benchmarks` on both sides, in-process, `--job short --iterationCount 10 --warmupCount 4`, one pass per variant. A difference counts as real if it is larger than the sum of both error margins (`~` marks the ones that are not). The change is the geometric mean over all rows of a benchmark, negative is faster.

| Area | Benchmark | Change | Real differences |
| --- | --- | ---: | --- |
| Iterating queries | `QueryBenchmark` | -17% (up to -42% with 1,000,000 entities) | 15 faster, none slower |
| Accessing single entities | `EntityAccessBenchmark` | -11% | 30 faster, 2 slower |
| Creating entities in bulk | `BulkCreateBenchmark` | -13% | 6 faster, none slower |
| Create, destroy, add, remove | `StructuralChangeBenchmark` | -14% (destroy in random order -31% / -43%) | 7 faster, none slower |
| CommandBuffer | `CommandBufferBenchmark` | -5% (create -10 to -25%) | 2 faster, none slower |
| `TryGet` | `TryGetBenchmark` | -2% | 2 faster, none slower |
| Add and remove single components | `AddRemoveBenchmark` | 0% (reported aggregate) | The archive reports no significant changes here but lists improvements for [combined calls](#adding-and-removing) below |
| Bulk operations by query | `BulkStructuralChangeBenchmark` | -12% | none, too noisy |

Nothing got slower overall. The only real regressions are two cache-hot cases of single entity access (+9% and +11%).

### Adding and removing

| Benchmark | 3.0.0 | Measured development build | Change |
| --- | ---: | ---: | ---: |
| `AddAndRemove`, add and remove one component (10,000) | 901 µs | 804 µs | 🟢 -11% |
| `AddAndRemove` (100,000) | 9.33 ms | 8.33 ms | 🟢 -11% |
| `AddAndRemove` (1,000,000) | 96.8 ms | 88.6 ms | 🟢 -9% |
| `Add` (10,000 / 100,000 / 1,000,000) | 481 µs / 4.82 ms / 49.6 ms | 467 µs / 4.94 ms / 46.5 ms | -3% / +3% / -6% ~ |
| `Remove` (10,000 / 100,000 / 1,000,000) | 285 µs / 2.85 ms / 27.9 ms | 296 µs / 2.81 ms / 29.2 ms | +4% / -1% / +5% ~ |
| `CommandBuffer`, record and play back add and remove (100,000) | 21.1 ms | 20.4 ms | -3% ~ |
| `AddAndRemoveValues` by query (1,000,000, 16 KB chunks) | 17.7 ms | 16.0 ms | -9% ~ |
| `AddAndRemoveReferences` by query (1,000,000, 16 KB chunks) | 16.8 ms | 14.1 ms | -16% ~ |
| `AddAndRemoveValues` by query (1,000,000, 512 B chunks) | 27.5 ms | 27.2 ms | -1% ~ |
| `AddAndRemoveReferences` by query (1,000,000, 512 B chunks) | 38.3 ms | 47.6 ms | +24% ~ |

In this Arch-only run, the combined `AddAndRemove` time fell from **9.33 ms to 8.33 ms** for 100,000 entities. The individual `Add` and `Remove` measurements and the query results all fall within the reported error margins. Use the [cross-library results](#adding-and-removing-components) to compare Arch with other libraries.

### Iterating queries

| Benchmark (1,000,000 entities) | 3.0.0 | Measured development build | Change |
| --- | ---: | ---: | ---: |
| `Query` | 2.05 ms | 1.37 ms | 🟢 -33% |
| `EntityQuery` | 2.57 ms | 1.89 ms | 🟢 -26% |
| `Iterator` | 1.92 ms | 1.11 ms | 🟢 -42% |
| `StructQuery` | 1.84 ms | 1.15 ms | 🟢 -38% |
| `StructEntityQuery` | 2.05 ms | 1.69 ms | 🟢 -18% |
| `WorldEntityQuery` | 9.64 ms | 7.89 ms | 🟢 -18% |

With 100,000 entities the queries are mostly 12 to 14% faster.

### Creating, destroying and accessing

| Benchmark | 3.0.0 | Measured development build | Change |
| --- | ---: | ---: | ---: |
| `BulkCreate`, by components (100,000) | 1.87 ms | 1.54 ms | 🟢 -18% |
| `BulkCreate`, by signature (100,000) | 1.84 ms | 1.47 ms | 🟢 -20% |
| `BulkCreate`, one by one (100,000) | 2.93 ms | 2.75 ms | -6% ~ |
| `CreateAndDestroy` (1,000,000) | 59.4 ms | 50.4 ms | 🟢 -15% |
| `CreateAndDestroyInRandomOrder` (100,000) | 12.15 ms | 8.44 ms | 🟢 -31% |
| `CreateAndDestroyInRandomOrder` (1,000,000) | 841 ms | 483 ms | 🟢 -43% |
| `DestroyAndCreateChurn` (1,000,000) | 52.2 ms | 48.7 ms | -7% ~ |
| `CommandBuffer` create (100,000) | 3.65 ms | 2.75 ms | 🟢 -25% |

Single entity access with 1,000,000 entities in random order and 32 archetypes:

| Benchmark | 3.0.0 | Measured development build | Change |
| --- | ---: | ---: | ---: |
| `World.Get` | 97.9 ms | 93.6 ms | -4% |
| `entity.Get` | 115.4 ms | 98.4 ms | 🟢 -15% |
| `World.Set` | 110.3 ms | 80.5 ms | 🟢 -27% |
| `World.Has` | 42.7 ms | 32.2 ms | 🟢 -25% |
| `World.TryGet` | 86.5 ms | 69.4 ms | 🟢 -20% |
| `World.IsAlive` | 51.1 ms | 32.5 ms | 🟢 -36% |
| four accesses with `World.Get` | 303.3 ms | 223.3 ms | 🟢 -26% |
| four accesses with `EntityData.Get` | 235.0 ms | 199.8 ms | 🟢 -15% |
| four accesses, chunk resolved once | 199.3 ms | 185.6 ms | -7% |

With 10,000 entities everything fits into the cache and the additional lookup of the archetype shows: `World.Get<T0, T1>` is 11% slower (55.1 to 61.0 µs) and the four accesses with `World.Get` 9% (131.9 to 144.0 µs).

## Run them yourself

The benchmark projects are in the [Arch repository](https://github.com/genaray/Arch/tree/master/src). Run the commands from a checkout and record its commit SHA, package versions, CPU, OS and runtime alongside the results. The current repository targets .NET 10 as well as .NET 8, so install the SDKs required by that checkout before building.

```console
# Arch against other ECS, one process per benchmark, optionally with a fully optimizing JIT
DOTNET_TieredCompilation=0 dotnet run -c Release --project src/Arch.Benchmarks.Comparison -- --job short --filter "*CreateBenchmark*"

# Memory and the time of every single create are no BenchmarkDotNet benchmarks
dotnet run -c Release --project src/Arch.Benchmarks.Comparison -- memory
dotnet run -c Release --project src/Arch.Benchmarks.Comparison -- latency

# The benchmarks of Arch itself
dotnet run -c Release --project src/Arch.Benchmarks -- --filter "*AddRemoveBenchmark*"
```

The comparison can also run in [Arch's GitHub Actions workflow](https://github.com/genaray/Arch/actions). Start it manually with `run_comparison` set to `yes`, or label a pull request with `benchmark-comparison`. The job publishes tables in its run summary and uploads a `comparison-results` artifact containing benchmark reports and the memory and latency measurements. Locally, BenchmarkDotNet writes its reports to `BenchmarkDotNet.Artifacts` unless you specify another artifacts directory.
