---
description: The Entity, an abstract being, equipped with data.
---

# Entity

In an [entity component system (ECS)](concepts.md), an entity is simply a **unique ID** tag. It represents **an object** in the game or application, but has no logic or data itself. The data and behavior come from **components** that are attached to this entity.

An `Entity` is nothing more than a simple `readonly struct Entity{ int Id, int WorldId, int Version }`. Either you work directly on this entity and its methods, or you simply use [`PURE_ECS`](optimizations/pure_ecs.md). More on this later.

{% hint style="info" %}
Its components can be **anything**, **primitive data types**, **structs** and even **classes**! YOU determine which components and attributes an entity receives, there are **no restrictions** here!
{% endhint %}

Entity convenience methods such as `Get<T>()` and `Has<T>()` are extension methods. Import both namespaces to use the examples below:

```csharp
using Arch.Core;
using Arch.Core.Extensions;
```

## Lifecycle

Creating entities is really simple!&#x20;

<pre class="language-csharp"><code class="lang-csharp">var world = World.Create(); // World must exist somewhere

// A dwarf with a string, position and velocity component was born and killed
<strong>var dwarf = world.Create(new Dwarf("Gimli"), new Position(0,0), new Velocity());
</strong><strong>if(dwarf.IsAlive()) world.Destroy(dwarf);
</strong></code></pre>

{% hint style="info" %}
Components may vary and this example uses generics, if you don't feel like using generics, there are still [plenty of APIs without them](utilities/non-generic-api.md).
{% endhint %}

How does it feel to be a god? Now lets step one further.&#x20;

## Change

Changing entities is of course also possible and also very easy.

<pre class="language-csharp"><code class="lang-csharp">// Create our beloved dwarf
var dwarf = world.Create(new Dwarf("Gimli"), new Position(0,0), new Velocity());

// Telepor the dwarf
ref var position = ref <a data-footnote-ref href="#user-content-fn-1">dwarf.Get&#x3C;Position>();</a>
position.X++;
position.Y++;

// Force him to move on its own
dwarf.Set(new Velocity(1,1));

// Give the dwarf a pickaxe and make him sad by taking it away
if(!dwarf.Has&#x3C;Pickaxe>()) <a data-footnote-ref href="#user-content-fn-2">dwarf.Add(new Pickaxe());</a>
dwarf.Remove&#x3C;Pickaxe>();
</code></pre>

{% hint style="warning" %}
Use `.Has<T>()` before adding or removing a component when its presence is uncertain. For reading or updating an optional component, use `TryGet` or `TryGetRef` as described below.
{% endhint %}

We have now added a component to the entity (the pickaxe) and removed it again immediately. Now let's see how we can do this for several components at the same time.

```csharp
// Adding components to our dwarf in batch (We could also pass them as parameters)
dwarf.Add<Pickaxe, DwarfArmor, LeatherBoots, IronHelmet>();

// Receiving components in batch and modifying them
var equipment = dwarf.Get<Pickaxe, DwarfArmor, LeatherBoots, IronHelmet>();
equipment.t0.Durability = 100f;
equipment.t1.Defence = 100f;
equipment.t3.Weight = 0.5f;

// Overwriting components since, why not? 
dwarf.Set(new DwarfArmor(110f), new LeatherBoots(Sole.GRIPPY));

// Dwarf happy now, lets ensure he does not wear any other gear by removing it
if(dwarf.Has<Bow, ElvishArmor, LongWhiteHair>()){
    dwarf.Remove<Bow, ElvishArmor, LongWhiteHair>();
}
```

{% hint style="info" %}
Up to 25 generic overloads are available, order does not matter. This often saves code and is often faster, since the entity moves to its new archetype only once instead of once per component.
{% endhint %}

## Component access

In **Arch 3.2.0**, generic `Get<T>` and `Set<T>` require the component to exist. A missing component throws an `IndexOutOfRangeException` in both Debug and Release builds. This also applies when accessing the component through `World`, `EntityData` or `Chunk`, and to generic calls that request several components.

Choose the method that matches what you need:

| Method | Result | If the component is missing |
| --- | --- | --- |
| `Get<T>()` | A reference to the existing component | Throws `IndexOutOfRangeException` |
| `Set<T>(value)` | Replaces the existing component value | Throws `IndexOutOfRangeException` |
| `TryGet<T>(out component)` | The value; struct components are copied | Returns `false` and sets `component` to `default` |
| `TryGetRef<T>(out exists)` | A reference to the component | Sets `exists` to `false`; do not dereference the returned reference |
| `AddOrGet<T>()` | A reference to the existing or newly added component | Adds the component |

`TryGet` is useful for reading an optional component. Use `TryGetRef` to modify it in place:

```csharp
if (dwarf.TryGet<Pickaxe>(out var pickaxe))
{
    Console.WriteLine(pickaxe.Durability);
}

ref var pickaxeRef = ref dwarf.TryGetRef<Pickaxe>(out var hasPickaxe);
if (hasPickaxe)
{
    pickaxeRef.Durability = 100f;
}
```

{% hint style="warning" %}
Component access assumes a live entity. When keeping an entity handle for later, check `IsAlive()` before accessing it. `TryGet` and `TryGetRef` check component presence; they do not validate the entity's lifetime.
{% endhint %}

The exception behavior above describes generic access. With the [non-generic API](utilities/non-generic-api.md), use `Has` or `TryGet` when a component may be missing; do not rely on a particular exception from `Get` or `Set`.

## Reference

We can easily reference other entities using the `Entity` struct. Even if the entities recycle (and thus the Id of an entity can reappear), each `Entity` has an `Entity.Version` which functions as a timestamp.

```csharp
var dwarf = world.Create<Dwarf, Position, Velocity>();
world.Destroy(dwarf);
var recycledDwarf = world.Create<Dwarf, Position, Velocity>();

Console.WriteLine($"Dwarf-Id: {dwarf.Id} and RecycledDwarf-Id: {recycledDwarf.Id}");
Console.WriteLine(dwarf == recycledDwarf); // False, same Id but different versions
```

{% hint style="warning" %}
We should always compare the `Entity`s directly, never just via the Id!
{% endhint %}

You can store an `Entity` as a reference to it. Check `IsAlive()` before using a stored handle, since the entity may have been destroyed.

## Inspect

Inspecting entities is also a rather simple task.&#x20;

```csharp
var types = dwarf.GetComponentTypes();       // Getting all types, readonly
var components = dwarf.GetAllComponents();   // Getting all components by boxing
Console.WriteLine(dwarf);                    // Printing the entity
```

{% hint style="info" %}
The entity also has a debug view which reveals even more information.
{% endhint %}

## Pitfalls

Use a normal query to change component values. To create or destroy entities, or add or remove components during iteration, use a [structural query](../examples-and-guidelines/structural-changes.md#structural-changes-while-querying) or record the changes in a [CommandBuffer](utilities/commandbuffer.md) and play them back afterwards.

Outside structural queries, do not keep component references across structural changes. An entity may move to another chunk or archetype; obtain its component references again after the change.

[^1]: Use `TryGet` or `TryGetRef` for optional components. See [Component access](entity.md#component-access) for their return values and missing-component behavior.

[^2]: `AddOrGet` also exists. It only adds the component if the entity does not have it yet and returns a reference to it.
