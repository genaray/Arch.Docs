---
description: Answers about Arch ECS performance, Friflo comparisons, component safety, supported engines, AOT and optional extensions.
---

# FAQ

## Which projects is Arch suitable for?

Games, simulations and data-oriented applications that process many objects with flexible component sets. Arch works independently of a game engine. Start with the [Quickstart](../getting-started.md) or check [platform compatibility](../platforms.md).

## Is Arch the fastest C# ECS?

**Arch is among the fastest C# ECS libraries for optimized queries in our [C# ECS query comparison](comparison.md#query-performance)** and leads its entity-creation and bulk structural-change cases. In the 100,000-entity SIMD test, Arch measured 10.5 µs against Frent's 10.1 µs and Friflo's 11.2 µs.

Performance depends on the operation, API and configuration. The comparison also shows where other libraries lead, including some per-entity operations. Read the [benchmark methodology and results](benchmarks.md) before applying a result to your workload.

## Why is Arch a strong all-round choice?

Arch combines top-tier queries, fast creation and bulk changes, configurable memory layout and a bare-minimum core. Use the core directly, then add [systems and tools](../extensions/page-3/README.md) as your application needs them. This is a useful balance for developers who value both performance and a small, explicit API.

## How does Arch compare with Friflo?

Arch emphasizes top-tier query performance, a small core, configurable chunks, growth and trimming, and fast bulk operations. Friflo provides more integrated features and is faster in some measured per-entity operations. The [Arch vs Friflo section](comparison.md#arch-vs-friflo-ecs) explains the choices and links to the measurements.

## Are component accesses checked?

In **Arch 3.2.0**, generic `Get<T>` and `Set<T>` throw `IndexOutOfRangeException` for a missing component in Debug and Release builds. Use `TryGet` or `TryGetRef` when a component is optional.

These checks do not validate entity lifetimes or make arbitrary structural changes safe during iteration. See [Safety and component access](../documentation/safety.md) for the exact guarantees.

## Can I use classes as components?

Yes. Components can be structs or classes, without a required interface or base class. Structs without managed references are a useful starting point for data processed in tight loops. Choose based on your data and ownership requirements.

## Can I change entities while querying?

Use a [structural query](../examples-and-guidelines/structural-changes.md#structural-changes-while-querying) for immediate creation, destruction, additions or removals during iteration. Use a [CommandBuffer](../documentation/utilities/commandbuffer.md) to defer changes, including changes requested by parallel queries.

## Can queries run on multiple threads?

Yes. [Parallel queries](../documentation/optimizations/multithreading.md) distribute chunks across the shared job scheduler and let the calling thread participate. Reuse the scheduler and keep callbacks free of data races on shared state.

## Which engines and .NET versions are supported?

Arch targets .NET Standard 2.1, .NET 6, .NET 8 and .NET 10. It can be integrated with Unity, Godot, MonoGame, Stride and compatible .NET applications. Engine packages, AOT backends and source integration have different requirements; see [Platforms and compatibility](../platforms.md).

## Is Arch AOT compatible?

Arch supports AOT usage with explicit [component registration](../documentation/utilities/component-registration.md) where needed. [Arch.AOT.SourceGenerator](../extensions/page-3/arch.aot.sourcegenerator.md) can generate registration code. Validate the component and generic query combinations used by your target build.

## Why are systems, persistence and other tools separate?

The core provides ECS storage and processing. [Arch.Extended](../extensions/page-3/README.md) adds systems, persistence, relationships, source generators and an inspector. Install only the tools your application needs.

## Does Arch replace a spatial index or a game engine?

No. Combine it with a renderer, physics engine, spatial index or other application-specific tools. Queries filter component types; they do not automatically provide spatial lookup.

## How can I contribute?

[Report issues or contribute code](https://github.com/genaray/Arch), share an integration or example, or [sponsor development](https://github.com/sponsors/genaray).
