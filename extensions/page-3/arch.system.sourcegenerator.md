---
description: Arch.System.SourceGenerator, automatically generates queries for you.
---

# Arch.System.SourceGenerator

The `Arch.System.SourceGenerator` package provides some code generation utils. With them, queries can be written virtually by themselves which saves some boilerplate code.

{% hint style="info" %}
`Arch.System.SourceGenerator` 2.2.0 needs `Arch.System` 1.2.0 or newer, since the generated code uses types of it.
{% endhint %}

**Query** methods can be generated **in** [**all classes**](#user-content-fn-1)[^1] **as long as they are partial**. However it makes most sense in the [`BaseSystem`](arch.system.md). The attributes can be used to meaningfully describe what query to generate, and the query will always call the annotated method. And the best, they can even be called manually!

## Example

Let's take a look at the whole thing and what is possible with it.

<pre class="language-csharp"><code class="lang-csharp">public partial class MovementSystem : BaseSystem&#x3C;World, <a data-footnote-ref href="#user-content-fn-2">float</a>>
{

    public MovementSystem(World world) : base(world) {}
    
    <a data-footnote-ref href="#user-content-fn-3">[Query] </a>
    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    public void MoveEntity(<a data-footnote-ref href="#user-content-fn-4">[Data]</a> in float time, <a data-footnote-ref href="#user-content-fn-5">ref Position pos, in Velocity vel</a>)
    {
        pos.X += time * vel.X;
        pos.Y += time * vel.Y;
    }
    
    [Query]
    <a data-footnote-ref href="#user-content-fn-6">[All&#x3C;Player, Mob, Particle>, Any&#x3C;Moving, Idle>, None&#x3C;Alive>] </a>
    public void StopDeadEntities(ref Velocity vel)
    {
        vel.X = 0;
        vel.Y = 0;
    }
}
</code></pre>

{% hint style="info" %}
Again, there are attributes without generics that accept types. In addition, you can also pass an `entity` in the method signature of a `[Query]` to refer to the current entity. Components can be passed as `ref` or `in`, or by value if you only read them.
{% endhint %}

Each method marked with `[Query]` is extended to a `Query` by the source generation and called once for each `Entity` that matches it. The method signature and additional annotations act as a filter. This means that the `MoveEntity` method from above is called for each `Entity` with `Position` and `Velocity`. We only write the method with which we process each `Entity` and what we need... and `Arch.System.SourceGenerator` takes care of the rest.&#x20;

A method with the same name and query is generated for each of these selected methods. This query method then calls our selected method for each `Entity`. E.g. `MoveEntity` which is getting called for each fitting `Entity` and `MoveEntityQuery`, the generated method that runs the query and calls `MoveEntity` for each `Entity`. This happens for every method within a class that has been marked with `Query`. So also for `StopDeadEntities`.&#x20;

In addition, if `BaseSystem.Update` has not been implemented itself, a `BaseSystem.Update` is generated which calls all `Queries` according to their sequence in the system. So all you have to do is call `BaseSystem.Update()` or the generated query directly.

```csharp
var world = World.Create();
var movementSystem = new MovementSystem(world);

movementSystem.Update(deltaTime);                    // Calls both Querys in order automatically
movementSystem.MoveEntityQuery(world, deltaTime);   // Manually calling the querys, [Data] is passed along
movementSystem.StopDeadEntitiesQuery(world);
```

It can be that easy, I bet that blew your mind, didn't it?

## At a glance

Everything the generator understands fits on one page. What you can write on a `[Query]` method:

| Attribute                                                     | What it does                                                                                                      |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| `[Query]`                                                     | Generates a query from the method and its signature. Takes `Phase`, `Order`, `AutoRun` and `Parallel`, see below. |
| `[StructuralChange]`                                          | On a query method: it may add, remove and destroy entities while it iterates, see [below](arch.system.sourcegenerator.md#structural-queries). |
| `[Data]`                                                      | Marks a parameter that you pass in from outside, for example the time of a frame.                                 |
| `[All<...>]`, `[Any<...>]`, `[None<...>]`, `[Exclusive<...>]` | Filter which entities are processed. Also available without generics, with types.                                 |

And what the parameters of such a method may be:

| Parameter                              | Meaning                                                                                                                |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| `ref Position pos` / `in Velocity vel` | A component of the entity. `ref` changes it, `in` only reads it, and so does passing it by value.                      |
| `in Entity entity`                     | The entity itself.                                                                                                     |
| `[Data] in float time`                 | A value you pass into the query from outside.                                                                          |
| `CommandBuffer buffer`                 | A buffer to record structural changes into, see [below](arch.system.sourcegenerator.md#structural-changes-in-queries). |

## Phases and order

A generated system runs its queries automatically. In which of the three [phases](arch.system.md#groups) they run, and in which order, is up to you:

```csharp
public partial class MovementSystem : BaseSystem<World, float>
{
    public MovementSystem(World world) : base(world) {}

    [Query(Phase = SystemPhase.BeforeUpdate)]       // Update is the default phase
    public void ResetForces(ref Force force) { ... }

    [Query(Order = 1)]                              // Lower orders run first, same orders run in declaration order
    public void Move([Data] in float time, ref Position pos, in Velocity vel) { ... }

    [Query(AutoRun = false)]                        // Only generated, call MoveOnceQuery(World, ...) yourself
    public void MoveOnce(ref Position pos) { ... }
}
```

Derived systems with their own queries run together with the queries of their base systems.

{% hint style="info" %}
A query is only run automatically if its `[Data]` parameters are of the type the system passes to its phases (the `T` of `BaseSystem<World, T>`) and are passed by value or `in`. Otherwise the generator warns ( `ARCHSYS006` ) and you call the generated method yourself.
{% endhint %}

## Overriding Update

If you use the generator as above then an `Update` method is automatically generated for you which calls all queries one after the other. However, if you want to have control over the update method yourself, you can do it this way:

```csharp
public partial class MovementSystem : BaseSystem<World, GameTime>
{
    private readonly QueryDescription _customQuery = new QueryDescription().WithAll<Position, Velocity>();
    public MovementSystem(World world) : base(world) { }

    // Adding this will give you manual control
    public override void Update(in GameTime t)
    {
        World.Query(in _customQuery, (in Entity entity) => /** LOGIC **/ ));
        MoveEntityQuery(World, in t);  // Call source generated query, which calls the MoveEntity method
    }

    [Query]
    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    public void MoveEntity([Data] in GameTime time, ref Position pos, ref Velocity vel)
    {
        pos.X += (float) time.ElapsedGameTime.TotalSeconds * vel.X;
        pos.Y += (float) time.ElapsedGameTime.TotalSeconds * vel.Y;
    }
}
```

{% hint style="info" %}
The same goes for `BeforeUpdate` and `AfterUpdate`. If you provide a phase yourself, the generator leaves it alone and you must also ensure that your generated queries are called! The queries of a phase are still available through the generated `RunQueries(SystemPhase.Update, in data)`.
{% endhint %}

## Structural changes in queries

Creating or destroying entities, or adding and removing components, while a query iterates is not safe. Add a `CommandBuffer` parameter to a query method of a system and record the changes into it:

```csharp
[Query]
public void Kill(in Entity entity, in Health health, CommandBuffer buffer)
{
    if (health.Value <= 0)
        buffer.Destroy(in entity);                  // recorded now, applied right after the query
}
```

The generated code gives every system one buffer (the `CommandBuffer` property) and plays it back after the query. In a [`ParallelGroup`](arch.system.parallel.md) the playback waits until [nothing else runs](arch.system.parallel.md#when-are-the-commands-applied), and applies the commands of the systems in the order they were added in. Static query methods, and methods of classes that are no `BaseSystem`, receive the buffer like any other data, you pass it to the generated method yourself.

If you would rather change the structure right inside the method, see [structural queries](arch.system.sourcegenerator.md#structural-queries).

The generator also looks for **direct** structural calls in query methods and the methods they call in the same project ( `World.Destroy`, `entity.Add<T>()`, anything Arch marks with `[StructuralChange]` ). It warns with `ARCHSYS008` and makes the system run alone in a `ParallelGroup`. A method marked with `[StructuralChange]` itself does not warn. Calls through delegates, virtual methods and other assemblies are not found.

## Structural queries

Mark a query method with `[StructuralChange]` and it may create and destroy entities, and add and remove components, **right inside** the method. The generator then iterates with Arch's [structural pass](../../examples-and-guidelines/structural-changes.md#structural-changes-while-querying) instead of a normal query:

```csharp
[Query, StructuralChange]
public void Kill(in Entity entity, ref Health health, ref Position position)
{
    if (health.Value > 0) return;

    World.Add(entity, new Dead());       // the entity moves to another archetype
    position.X = 0;                      // still reaches the entity, the value is carried over
}
```

The query is called like any other, `KillQuery(world)`, and a generated system runs it automatically. Every entity is visited at most once, also if the method removes entities that were not visited yet.

* **Only the components you write to are carried over.** Those are the `ref` parameters. `in` parameters and parameters by value are only read, so nothing has to be copied for them.
* **No limit on components.** Up to 10 components that are written to are named as generic arguments, more are passed as types, which is a little slower when an entity actually moves.
* **It does not warn** with `ARCHSYS008`, since you say that the method changes the structure. The system still runs alone in a [`ParallelGroup`](arch.system.parallel.md), like it did before.
* **It is not parallel.** `[Query(Parallel = true), StructuralChange]` is an error ( `ARCHSYS009` ), a structural pass changes the world while it iterates and runs on one thread.
* **`[Data]` parameters and a `CommandBuffer`** work as in other queries. The buffer is played back after the pass has ended.

{% hint style="warning" %}
While a structural query runs, normal queries and bulk operations over the **same archetypes** throw an `InvalidOperationException`. Do not call another query of an overlapping archetype from inside the method, and do not `Set` a component after moving the entity if the method also holds it by `ref`, the carried over value replaces it.
{% endhint %}

### What is generated

The generated method begins the pass and hands every chunk to a method of its own, which walks the rows and calls your method. That split is on purpose, it is what keeps the loop fast: a structural query costs about 1.4 times a normal one for a tiny job, and much less for a real one.

```csharp
public void KillQuery(World world)
{
    using (var __pass = world.BeginStructuralPass(_Kill_Cache.Get(world, in Kill_QueryDescription)))
    {
        foreach (var __chunk in __pass.Chunks)
            KillStructuralChunk(__chunk);                      // NoInlining
    }
}

private void KillStructuralChunk(StructuralChunk __chunk)
{
    // first elements of the arrays, then
    foreach (var __index in __chunk.Rows<Health, Position>()) // skips removed rows, carries Health and Position over
    {
        // components at __index
        Kill(in entity, ref health, ref position);
    }
}
```

{% hint style="info" %}
`[StructuralChange]` is the attribute Arch puts on the methods of the world that change the structure, from `Arch.Core`. The structural pass is part of Arch itself, a version of `Arch` that has it is needed.
{% endhint %}

## Generating Queries in custom classes

However, you do not necessarily have to use the `BaseSystem` with the SourceGenerator. Instead, you can have queries generated wherever you want!

<pre class="language-csharp"><code class="lang-csharp"><a data-footnote-ref href="#user-content-fn-7">public partial class MyQueries</a>{

    [Query]
    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    public void MoveEntities([Data] in float time, ref Position pos, ref Velocity vel){
        pos.X += time * vel.X;
        pos.Y += time * vel.Y;
    }
    
    [Query]
    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    public <a data-footnote-ref href="#user-content-fn-8">static</a> void DamageEntities(ref Hitted hit, ref Health health){
        health.value -= hit.value;
    }
}
</code></pre>

{% hint style="info" %}
The same works for static classes, whose performance is better. The advantage is that no class instance is needed.
{% endhint %}

## Multithreading

Arch supports parallel queries directly out of the box. The source generator also does, with a simple attribute you can ensure that the query is executed on multiple threads:

```csharp
[Query(Parallel = true)]  // Method is being called by Archs multithreading. 
[MethodImpl(MethodImplOptions.AggressiveInlining)]
public static void MoveEntities([Data] in float time, ref Position pos, ref Velocity vel){
    pos.X += time * vel.X;
    pos.Y += time * vel.Y;
}
```

{% hint style="warning" %}
A parallel query method must be `static`, and its `[Data]` parameters are copied into the job, so they can not be passed by reference. The generator tells you if you forget ( `ARCHSYS003`, `ARCHSYS004` ).
{% endhint %}

This parallelizes **one** query over all your cores. To run whole **systems** at the same time, see [Parallel systems](arch.system.parallel.md).

## Diagnostics

The generator checks your queries while you type and tells you what is wrong, right in your IDE:

| Id         | Severity | Meaning                                                                                        |
|------------|----------|------------------------------------------------------------------------------------------------|
| ARCHSYS001 | Error    | The type of a query method, or a type around it, is not `partial`.                             |
| ARCHSYS002 | Error    | Unsupported parameter modifier, for example an `out` component or a `ref Entity`.              |
| ARCHSYS003 | Error    | A parallel query method is not `static`.                                                       |
| ARCHSYS004 | Error    | A `[Data]` parameter of a parallel query is passed by reference, it is copied into the job.    |
| ARCHSYS005 | Error    | Two query methods would generate the same method.                                              |
| ARCHSYS006 | Warning  | A query is not run automatically, because its data does not match the system.                  |
| ARCHSYS007 | Error    | A parameter is named `world`, which the generated method uses.                                 |
| ARCHSYS008 | Warning  | A query changes the structure of the world while it iterates, use a `CommandBuffer` parameter or mark it `[StructuralChange]`. |
| ARCHSYS009 | Error    | A query is marked `[StructuralChange]` and `Parallel = true`, a structural pass runs on one thread. |

[^1]: Also static ones, without a `BaseSystem` inheritance.&#x20;

[^2]: A value that we pass into the system with `Update` and which we can access with `[Data]` in the query.

[^3]: Marks this method so that a query is generated from this method and its signature.

[^4]: Specifies that this value is entered into the query from outside in order to process it further here.

[^5]: The components of the individual entity that we access and edit.

[^6]: A filter so that we only process certain entities.

[^7]: Also works if this class is `static`.&#x20;

[^8]: Generating static methods also works!&#x20;
