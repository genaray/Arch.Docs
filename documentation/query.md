---
description: Filter Arch ECS entities with All, None, Any and Exclusive, update components, and count or reuse query results.
---

# Queries

A query selects entities by their component types. Define the filter with a `QueryDescription`, then let the world process the matching entities.

The snippets assume a live `world` and application-defined component types. Import `Arch.Core`; entity convenience methods also need `Arch.Core.Extensions`. Start with the [Quickstart](../getting-started.md) for a complete example.

| Filter | Matches entities that… |
| --- | --- |
| `WithAll<A, B>()` | Have both `A` and `B`, with any additional components |
| `WithNone<A, B>()` | Have neither `A` nor `B` |
| `WithAny<A, B>()` | Have at least one of `A` or `B` |
| `WithExclusive<A, B>()` | Have exactly `A` and `B`, with no additional component types |

## All

Move every entity with both a position and a velocity:

```csharp
var movementQuery = new QueryDescription().WithAll<Position, Velocity>();

world.Query(in movementQuery, (Entity entity, ref Position pos, ref Velocity vel) =>
{
    pos.X += vel.Dx;
    pos.Y += vel.Dy;
});
```

The `ref` parameters access stored components directly. You can omit the `Entity` parameter when only the component data is needed.

Keep and reuse the description instead of constructing it every update. Its filter methods can be chained and accept multiple component types.

## None

Combine required and excluded components. This query moves entities unless they have a `Frozen` component:

```csharp
var activeMovement = new QueryDescription()
    .WithAll<Position, Velocity>()
    .WithNone<Frozen>();
```

The callback can still request `Position` and `Velocity` because every matching entity has both.

## Any

Match at least one of several component types. This query reduces health for entities that are poisoned, burning, or both:

```csharp
var damageQuery = new QueryDescription()
    .WithAll<Health>()
    .WithAny<Poisoned, Burning>();

world.Query(in damageQuery, (ref Health health) =>
{
    health.Value -= 1;
});
```

`WithAny` does not guarantee that each of its component types exists. If you need one of those optional components, use `TryGet` or `TryGetRef` on the entity. Only request required components as callback parameters.

## Exclusive

Match exactly one component structure:

```csharp
var exactMovement = new QueryDescription().WithExclusive<Position, Velocity>();
```

An entity with `Position`, `Velocity` and `Health` matches `WithAll<Position, Velocity>()`, but not this exclusive filter.

## Count and reuse

Count matches or collect entity handles without writing a callback:

```csharp
var count = world.CountEntities(in movementQuery);
var entities = new Entity[count];
world.GetEntities(in movementQuery, entities);
```

The array allocation belongs to your application. Reuse an appropriately sized buffer when collecting entities frequently.

You can also keep the world's cached `Query` and pass it directly to subsequent operations:

```csharp
var movement = world.Query(in movementQuery);
var movingEntities = movement.CountEntities();

world.Query(movement, (ref Position pos, ref Velocity vel) =>
{
    pos.X += vel.Dx;
    pos.Y += vel.Dy;
});
```

The query can be reused with other [query techniques](optimizations/query-techniques.md), including inline and chunk queries. Reuse it only with its owning world.

## Changes during iteration

Ordinary queries can read and modify existing component values. Creating or destroying entities, or adding or removing components, requires a [structural query or command buffer](../examples-and-guidelines/page-2.md).

For parallel execution, read [Multithreading](optimizations/multithreading.md). For component presence and reference validity, read [Safety and component access](safety.md).
