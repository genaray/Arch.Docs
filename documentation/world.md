---
description: Create and dispose Arch ECS worlds, configure chunk sizes and capacity, and release unused memory.
---

# World

A `World` owns entities, component storage and queries. Use one world for a game session or simulation, or multiple worlds for independent sets of entities.

Import `Arch.Core` for the APIs on this page.

## Lifecycle

```csharp
using var world = World.Create();
```

Keep the world for as long as its entities are needed. The `using` declaration calls `Dispose()` when the scope ends. If your engine owns the lifetime, create the world during initialization and call `world.Dispose()` during shutdown instead. `World.Destroy(world)` also disposes the world; choose one disposal approach.

Entity handles and queries belong to their world. Do not use them after that world has been disposed.

### Release unused memory

After a large reduction in entity count, call this outside query iteration:

```csharp
world.TrimExcess();
```

This releases unused storage and removes empty archetypes. It is a structural operation, so run it at a suitable maintenance point rather than every frame. Memory use also includes entity metadata and array pools; trimming does not promise a proportional drop in process memory.

## Customize

The defaults work without configuration. For a measured memory or iteration bottleneck, adjust the chunk budget and initial capacities:

```csharp
using var customizedWorld = World.Create(
    chunkSizeInBytes: 16_384,
    minimumAmountOfEntitiesPerChunk: 100,
    archetypeCapacity: 8,
    entityCapacity: 64
);
```

`chunkSizeInBytes` and `minimumAmountOfEntitiesPerChunk` determine chunk layout. An archetype can use a larger multiple of the base size to fit the minimum number of entities. The capacity arguments reserve initial storage; they are not limits on world growth.

To change the defaults for subsequently created worlds, set these once during application startup:

```csharp
World.DefaultChunkSizeInBytes = 16_384;
World.DefaultMinimumAmountOfEntitiesPerChunk = 100;
```

Existing worlds keep their configuration. Larger chunks can improve iteration with many entities, but reserve more space per archetype. See [Archetypes and chunks](archetypes-and-chunks.md) and the [chunk-size benchmarks](../misc/benchmarks.md#chunk-size).

## Good to know

The world API provides entity creation, component access, queries, bulk operations and parallel queries. [Entity extension methods](entity.md) are a convenient alternative for operations on a single entity; both APIs work on the same storage.

* [Entities and components](entity.md): create entities and access their data.
* [Queries](query.md): select and process entities.
* [Structural changes](../examples-and-guidelines/structural-changes.md): add or remove components safely.
* [Batch and bulk operations](optimizations/batch-and-bulk.md): process many entities with one operation.
* [PURE_ECS](optimizations/pure_ecs.md): a separate build without entity convenience methods.
