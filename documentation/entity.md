---
description: Create Arch ECS entities, read and modify components, check entity lifetimes and choose the right component-access API.
---

# Entities and components

An `Entity` is a small handle identifying an object in a [world](world.md). Components hold its data. Use ordinary structs or classes as components; no component interface is required.

The examples use application-defined component types such as `Position`, `Velocity` and `Health`. See the [Quickstart](../getting-started.md) for a complete program. Entity convenience methods require both namespaces:

```csharp
using Arch.Core;
using Arch.Core.Extensions;
```

## Lifecycle

Create a world and an entity with initial component values:

```csharp
using var world = World.Create();
var player = world.Create(new Position(0, 0), new Velocity(1, 1));
```

Use `world.Create<Position, Velocity>()` to create the same component structure with default values. Use `world.Destroy(player)` when the entity is no longer needed.

For many entities, see [batch and bulk operations](optimizations/batch-and-bulk.md). For component types selected at runtime, use the [non-generic API](utilities/non-generic-api.md).

## Change

Get a reference to change a component in place, or replace its value with `Set`:

```csharp
ref var position = ref player.Get<Position>();
position.X += 1;
position.Y += 1;

player.Set(new Velocity(2, 0));
```

Add or remove components when the entity's structure changes:

```csharp
if (!player.Has<Health>())
{
    player.Add(new Health(100));
}

if (player.Has<Velocity>())
{
    player.Remove<Velocity>();
}
```

Adding or removing components can move the entity to another archetype. Obtain component references again after the change. To ensure a component exists and get a reference in one call, use `AddOrGet<T>()`.

Generic overloads can operate on several components at once, up to 25 depending on the operation. For example, `player.Add<Health, Armor>()` adds both in one structural operation rather than moving the entity once per component. Check their expected presence before adding or removing.

## Component access

In **Arch 3.2.0**, generic `Get<T>` and `Set<T>` require the component to exist. A missing component throws an `IndexOutOfRangeException` in both Debug and Release builds. This also applies to generic access through `World`, `EntityData` and `Chunk`, including generic calls requesting several components.

| Method | Result | If the component is missing |
| --- | --- | --- |
| `Get<T>()` | A reference to the existing component | Throws `IndexOutOfRangeException` |
| `Set<T>(value)` | Replaces the existing component value | Throws `IndexOutOfRangeException` |
| `TryGet<T>(out component)` | The value; struct components are copied | Returns `false` and sets `component` to `default` |
| `TryGetRef<T>(out exists)` | A reference to the component | Sets `exists` to `false`; do not dereference the returned reference |
| `AddOrGet<T>()` | A reference to the existing or newly added component | Adds the component |

Use `TryGet` to read an optional component, or `TryGetRef` to modify it in place:

```csharp
if (player.TryGet<Health>(out var health))
{
    Console.WriteLine(health.Value);
}

ref var healthRef = ref player.TryGetRef<Health>(out var hasHealth);
if (hasHealth)
{
    healthRef.Value = 100;
}
```

{% hint style="warning" %}
Component access assumes a live entity. `TryGet` and `TryGetRef` check component presence, not the entity's lifetime. Check `IsAlive()` before using a stored handle while its world is still alive.
{% endhint %}

The exception behavior above describes generic access. With the [non-generic API](utilities/non-generic-api.md), use `Has` or `TryGet` when a component may be missing; do not rely on a particular exception from `Get` or `Set`.

## Reference

Keep the complete `Entity` when referencing another entity. Its version distinguishes successive lifetimes even when an ID is reused.

```csharp
var original = world.Create<Position>();
world.Destroy(original);
var replacement = world.Create<Position>();

Console.WriteLine(original == replacement); // False, even if an ID was reused.
Console.WriteLine(original.IsAlive());      // False.
```

Compare entities directly rather than comparing only their IDs. For serialization and other tooling, also see [EntityReference](utilities/entityreference.md).

## Inspect

```csharp
var componentTypes = player.GetComponentTypes();
var components = player.GetAllComponents();
Console.WriteLine(player);
```

`GetAllComponents()` boxes struct components. Use it for inspection or tooling rather than a performance-critical update loop. The entity's debugger view also exposes its components.

## Pitfalls

Use a normal query to change existing component values. To create or destroy entities, or add or remove components during iteration, use a [structural query](../examples-and-guidelines/structural-changes.md#structural-changes-while-querying) or defer changes with a [CommandBuffer](utilities/commandbuffer.md).

See [Safety and component access](safety.md) for reference lifetimes, parallel access and version-specific behavior.
