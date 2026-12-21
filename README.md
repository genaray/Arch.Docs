---
description: Arch is a high-performance C# ECS for games and simulations. Explore archetype and chunk storage, fast queries, optional multithreading and a minimal core.
cover: .gitbook/assets/arch-banner-2.png
coverY: 547.5749999999999
layout:
  width: default
  cover:
    visible: true
    size: hero
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Arch — High-performance C# ECS

Arch is a high-performance **C# ECS (Entity Component System)** built on archetypes and configurable chunks. It combines **top-tier query performance, efficient memory growth and a bare-minimum core** for games, simulations and data-oriented applications. Use ordinary C# components and add higher-level tools when you need them.

## Why choose Arch?

* **Top-tier query performance.** Arch is among the fastest C# ECS libraries in the [optimized query comparison](misc/comparison.md#query-performance). Choose delegate, inline, chunk, SIMD or parallel queries to suit the workload.
* **Leading structural performance.** Arch is the **fastest C# ECS for entity creation and bulk structural changes among the libraries in our [C# ECS comparison](misc/comparison.md)**, which includes Friflo, Frent, DefaultEcs and Svelto.ECS.
* **Worlds that grow and shrink.** [Archetypes and configurable chunks](documentation/archetypes-and-chunks.md) keep component data dense, grow component storage in steps and let you release unused chunks with `World.TrimExcess()`.
* **Plain C# components.** Use structs or classes without implementing a component interface. Start with a delegate query; use inline queries, chunk loops or source generation when you need them.
* **Parallel processing.** [Parallel queries](documentation/optimizations/multithreading.md) distribute chunks across workers using Arch's allocation-free job scheduler.
* **A small, extensible core.** Add systems, persistence, relationships, source generators and an inspector through [Arch.Extended](extensions/page-3/README.md).

Together, these features make Arch a strong all-round choice when you want leading ECS performance, control over memory and a small, extensible framework. Read the [C# ECS comparison](misc/comparison.md) for results, configuration and trade-offs, or go straight to the [benchmark details](misc/benchmarks.md).

## Get started

Install the package in your C# project:

```sh
dotnet add package Arch --version 3.2.0
```

Follow the [Quickstart](getting-started.md) to create a project, run a complete example and learn the basic API.

## Example <a href="#preparing-for-an-adventure" id="preparing-for-an-adventure"></a>

This complete `Program.cs` creates an entity and updates its position:

```csharp
using System;
using Arch.Core;

// Create a world and an entity with position and velocity.
using var world = World.Create();
var player = world.Create(new Position(0, 0), new Velocity(1, 1));

// Move all entities that have both components.
var query = new QueryDescription().WithAll<Position, Velocity>();
world.Query(in query, (Entity entity, ref Position pos, ref Velocity vel) =>
{
    pos.X += vel.Dx;
    pos.Y += vel.Dy;
    Console.WriteLine($"Moved player: {entity.Id}");
});

// Component declarations follow the top-level statements.
public record struct Position(float X, float Y);
public record struct Velocity(float Dx, float Dy);
```

{% hint style="info" %}
Arch targets .NET Standard 2.1, .NET 6, .NET 8 and .NET 10. See [platforms and engine integration](platforms.md) for Unity, Godot, MonoGame, Stride and AOT setup.
{% endhint %}

## Next steps <a href="#setting-off-on-an-odyssey" id="setting-off-on-an-odyssey"></a>

| I want to… | Read |
| --- | --- |
| Understand entities, components and systems | [ECS concepts](documentation/concepts.md) |
| Create entities and access their data | [Entities and components](documentation/entity.md) |
| Filter and update entities | [Queries](documentation/query.md) |
| Create, destroy or change entities while iterating | [Changes during queries](examples-and-guidelines/page-2.md) |
| Understand component checks and reference lifetimes | [Safety and component access](documentation/safety.md) |
| Optimize a measured bottleneck | [Performance guide](documentation/optimizations/README.md) |

## Projects using Arch

Explore [games and tools built with Arch ECS](projects-using-arch/README.md), including [Thrive](projects-using-arch/thrive.md), [Orbital Parcel Recovery](projects-using-arch/orbital-parcel-recovery.md), [Cubetory](projects-using-arch/cubetory.md) and [Trailblazers](projects-using-arch/skylandkingdoms.md).

## Community and support

Arch is open source under the Apache 2.0 license. Visit the [Arch C# ECS website](https://genaray.github.io/Arch/), browse the [source and releases](https://github.com/genaray/Arch), ask questions on [Discord](https://discord.gg/htc8tX3NxZ), or [support development](https://github.com/sponsors/genaray).
