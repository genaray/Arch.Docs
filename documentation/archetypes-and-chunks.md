---
description: How Arch ECS archetypes and configurable chunks keep component data dense, support parallel queries and manage growing worlds.
---

# Archetypes and chunks

Arch groups entities by their component types and stores their data in chunks. This combines dense iteration with component storage that can grow and release unused chunks.

## Archetype

An **archetype** contains entities with exactly the same component types. Component values do not determine the archetype.

```csharp
var player = world.Create(new Position(0, 0), new Velocity(1, 1));
var enemy = world.Create(new Position(10, 0), new Velocity(-1, 0));
var stationary = world.Create(new Position(5, 5));
```

`player` and `enemy` share an archetype. `stationary` belongs to another because it has no `Velocity` component. The world creates archetypes automatically.

Adding or removing a component moves the entity to a matching archetype. Updating a component value leaves it in the same archetype. A query matches archetypes first, then processes their chunks.

An archetype's `Version` changes when entities enter or leave it. This tracks membership changes, not writes to component values.

## Chunk

A **chunk** stores a group of entities and their component arrays. Each component type has its own dense array, so a query reads values of the same type sequentially.

* Growing component storage adds chunks instead of resizing one component array across the entire archetype.
* [Parallel queries](optimizations/multithreading.md) distribute chunks among workers.
* `World.TrimExcess()` releases unused storage after the world shrinks.

Chunks use a **16 KB base size by default**. This is a layout budget, not a guarantee of one allocation or exactly 16 KB of total managed memory. Arch increases the layout to a multiple of the base size when necessary to fit the configured minimum entity count.

## Choose a chunk size

Configure `chunkSizeInBytes` and `minimumAmountOfEntitiesPerChunk` when [creating a world](world.md#customize). Existing worlds keep their configuration.

Larger chunks can improve iteration with many entities. In the [recorded chunk-size benchmark](../misc/benchmarks.md#chunk-size), increasing the base size from 16 KB to 256 KB improved SIMD iteration over 1,000,000 entities from 223 µs to 167 µs. The trade-off is more reserved space per archetype, especially when many archetypes have few entities.

Start with the default and measure with your component sizes and entity counts.

## Grow and release storage

Destroying entities makes their slots available for reuse. After a substantial reduction in entity count, call `world.TrimExcess()` outside iteration to release unused chunks and remove empty archetypes. Do this at a maintenance point rather than every update.

Metadata and pooled arrays also contribute to memory use. Trimming reduces unused storage but does not guarantee that process memory falls in proportion to the surviving entity count.

See the [C# ECS comparison](../misc/comparison.md#growing-and-shrinking) for growth measurements and [Safety and component access](safety.md) before keeping references to chunk data.
