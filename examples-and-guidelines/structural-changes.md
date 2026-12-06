---
description: >-
  Structural changes, what you need to consider to avoid shooting yourself in
  the foot.
---

# Structural changes

When making changes to the structure of an [`Entity`](../documentation/entity.md), there are also a few things to consider. In most cases, you can simply edit an entity using `Add` and `Remove`.&#x20;

```csharp
var entity = world.Create<Dwarf, Position, Velocity>();
entity.Add<Pickaxe>(); 
```

{% hint style="success" %}
The entity gets a new component and does not have it yet, that fits.
{% endhint %}

But sometimes you need to take a closer look.&#x20;

```csharp
var entity = GetRandomEntity();  // Returns an entirely random entity
entity.Add<Pickaxe>();           // What if it already has that one?
entity.Remove<Helmet>();         // What if it does NOT have this one? 
```

{% hint style="warning" %}
Add and Remove do not check whether the [`Entity`](../documentation/entity.md) already has these components. Adding one it already has, or removing one it does not have, leaves the entity as it was, as far as we tested, but the `OnComponentAdded` and `OnComponentRemoved` events still fire, so your code can be told about a change that did not happen.
{% endhint %}

{% hint style="danger" %}
In **Arch 3.2.0**, generic `Get<T>` and `Set<T>` throw an `IndexOutOfRangeException` if the entity does not have the requested component, in both Debug and Release builds. Earlier versions used unchecked access in Release builds. Use [`TryGet` or `TryGetRef`](../documentation/entity.md#component-access) when the component is optional. For the non-generic API, check `Has` or use `TryGet`; do not assume the same exception behavior.
{% endhint %}

It is therefore recommended that you always check beforehand if you cannot guarantee that an entity has or does not have a component.

```csharp
var entity = GetRandomEntity();  // Returns an entirely random entity
if(!entity.Has<Pickaxe>()) entity.Add<Pickaxe>();           
if(entity.Has<Helmet>()) entity.Remove<Helmet>();         
```

## Structural changes while querying

Changing entity structure during an ordinary query can move entities or invalidate references used by the iteration. For creating or destroying entities, or adding or removing components during iteration, use one of these approaches:

* **Record the changes** in a [`CommandBuffer`](../documentation/utilities/commandbuffer.md) and play them back after the query.
* **Make them directly** in a structural query. It lets the code change anything while it iterates, and every entity is visited at most once.

```csharp
var description = new QueryDescription().WithAll<Health>();

world.StructuralQuery(in description, (Entity entity, ref Health health) =>
{
    if (health.Value <= 0)
        world.Destroy(entity);          // safe, the iteration is not disturbed
    else if (!world.Has<Alive>(entity))
        world.Add(entity, new Alive()); // safe too, the entity moves to another archetype
});
```

Structural queries require **Arch 3.2.0 or later**. Use `StructuralQuery` for delegates, or `InlineStructuralQuery` and `InlineStructuralEntityQuery` for structs, with up to 10 components. They take a `QueryDescription` or a `Query`, like their normal counterparts. Structural queries run on one thread; use a `CommandBuffer` for changes requested by a parallel query.

{% hint style="info" %}
What you write to a `ref` component **after** moving the entity still reaches the entity, its last values are carried over to the new row. The exception is a `world.Set` on that same component after the move, which is overwritten by the carried over value.
{% endhint %}

### How it works

A structural query runs inside of a `StructuralPass`. While it is open, an entity that is removed from an archetype is only marked as removed. Nothing shifts, so the rows the iteration has not reached yet stay where they are. When the pass ends, the archetypes are closed up. Entities that are created or moved into a matching archetype during the pass are not visited by it.

Because of that, a few things are not allowed while a pass runs, and throw an `InvalidOperationException` instead of silently returning removed entities:

* Normal queries and bulk operations over the **same archetypes**, for example a query inside a structural query.
* A second structural pass over the same archetypes.

### Writing the loop yourself

For a custom loop begin the pass yourself. The rows know how to skip removed entities and to carry values over:

```csharp
using var pass = world.BeginStructuralPass(in description);
foreach (var chunk in pass.Chunks)
{
    foreach (var row in chunk.Rows<Health>())           // the components you write to
    {
        ref var health = ref chunk.Chunk.Get<Health>(row);
        if (health.Value <= 0) world.Destroy(chunk.Chunk.Entity(row));
    }
}
```

`Rows()` only skips removed rows, `Rows<T0, ...>()` also carries the components over, and `Rows(ReadOnlySpan<ComponentType>)` does so for any amount of components, which is what generated code uses.

{% hint style="warning" %}
Keep the loop over the rows in a method of its own, and not in the one that owns the pass. The pass is disposed by a try-finally block, and the JIT then tends to keep the variables of a loop in the same method on the stack, which made it up to 40% slower in the benchmarks.
{% endhint %}

### Cost

A structural query is slower than a normal one, because it checks for removed rows. For a tiny job it takes about 1.4 times as long. The more a job does per entity, the less this shows. Per change it is cheaper than a `CommandBuffer`.

If the structure of your entities is generated by the [source generator](../extensions/page-3/arch.system.sourcegenerator.md#structural-queries), mark the query method with `[StructuralChange]` and it uses all of this for you.

## Why is that?

Ordinary queries iterate directly over the component arrays. Moving or removing entities can change those arrays while the query still uses them. A structural pass keeps the visited rows stable until the pass ends; a command buffer postpones the changes until iteration has finished.

Component bounds checks do not make an ordinary query safe for structural changes. Choose the appropriate query form and use a live entity handle.
