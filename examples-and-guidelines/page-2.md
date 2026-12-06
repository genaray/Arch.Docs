---
description: How to update components and change entity structure during queries.
---

# Entities in Query

Changing a component value and changing an entity's structure need different approaches. Choose the query form before writing the loop:

| Operation | Approach |
| --- | --- |
| Read or update component values | A normal `Query` or `InlineQuery` |
| Create or destroy entities, or add or remove components immediately | A `StructuralQuery`, available since Arch 3.2.0 |
| Defer changes until after iteration, including changes requested by parallel queries | A `CommandBuffer`, followed by `Playback` |

The examples below assume the component types are already defined. Import `Arch.Core` and `Arch.Core.Extensions`; command buffers also need `Arch.Buffer`.

## Create in Query

Use a structural query when a spawner creates entities during iteration:

```csharp
var spawnerQuery = new QueryDescription().WithAll<DwarfSpawner>();

world.StructuralQuery(in spawnerQuery, (ref DwarfSpawner spawner) =>
{
    if (spawner.CanSpawnDwarf())
    {
        world.Create<Dwarf, Position, Velocity>();
    }
});
```

Entities created or moved into a matching archetype during the structural pass are not visited by that pass.

## Modify in Query

A normal query can update the values of existing components:

```csharp
var dwarfQuery = new QueryDescription().WithAll<Dwarf>();

world.Query(in dwarfQuery, (ref Dwarf dwarf) =>
{
    dwarf.Health++;
});
```

Adding or removing a component changes the entity's structure. Use a structural query for these operations:

```csharp
world.StructuralQuery(in dwarfQuery, (Entity entity, ref Dwarf dwarf) =>
{
    dwarf.Health++;

    if (!entity.Has<Pickaxe>())
    {
        entity.Add<Pickaxe>();
    }

    if (entity.Has<Helmet>())
    {
        entity.Remove<Helmet>();
    }
});
```

A structural query carries changes to its `ref` components over if an entity moves. See [Structural changes](structural-changes.md#structural-changes-while-querying) for the restrictions, including nested queries and `Set` after a move.

## Delete in Query

A structural query can destroy entities immediately without disturbing its iteration:

```csharp
world.StructuralQuery(in dwarfQuery, (Entity entity, ref Dwarf dwarf) =>
{
    if (dwarf.Health <= 0)
    {
        world.Destroy(entity);
    }
});
```

If you want to delete **all** matching entities, use the bulk operation outside another query:

```csharp
world.Destroy(in dwarfQuery);
```

## Defer changes with a CommandBuffer

A command buffer records operations and applies them when you call `Playback`. It also supports recording changes from a parallel query. Keep one buffer for the lifetime of the system that uses it and play it back after the query has finished:

```csharp
using var commandBuffer = new CommandBuffer();

world.Query(in dwarfQuery, (Entity entity, ref Dwarf dwarf) =>
{
    if (dwarf.Health <= 0)
    {
        commandBuffer.Destroy(entity);
    }
});

commandBuffer.Playback(world);
```

The example shows one use and disposal. In a frame loop, reuse the buffer across updates. See [CommandBuffer](../documentation/utilities/commandbuffer.md) for recording other operations.

## Why is that?

Normal queries read directly from the world's component arrays. Creating or moving entities can replace arrays or change which rows belong to an archetype; destroying an entity can move another row into its place. Code that happens to work for one iteration order may fail when the world changes.

Use a structural query or a command buffer for changes during iteration instead of relying on the current row order. Structural queries run on one thread. Parallel queries should record structural changes in a command buffer and play them back after all work has finished.
