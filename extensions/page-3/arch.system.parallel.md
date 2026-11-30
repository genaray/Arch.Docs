---
description: Parallel systems, running systems at the same time if they do not touch the same components.
---

# Parallel systems

A [parallel query](../../documentation/optimizations/multithreading.md) uses all your cores for **one** query. A `ParallelGroup<T>` goes one step further: it runs **several systems at the same time**, as long as they do not get in each other's way. Your movement, AI and health systems have nothing to do with each other? Then why should they wait for one another!

## Example

<pre class="language-csharp"><code class="lang-csharp">World.SharedJobScheduler = new JobScheduler();      // The scheduler of Arch, the group runs on it too

var systems = new <a data-footnote-ref href="#user-content-fn-1">ParallelGroup&#x3C;float></a>(
    "Systems",
    new MovementSystem(world),      // Writes Position
    new AiSystem(world),            // Writes Target
    new HealthSystem(world),        // Writes Health
    new CommandBufferSystem&#x3C;float>(world)
);

systems.Initialize();
systems.Update(in deltaTime);

Console.WriteLine(<a data-footnote-ref href="#user-content-fn-2">systems.DescribeStages()</a>);
</code></pre>

The three systems write different components, so they run at the same time. `DescribeStages()` shows you how the group planned it, for example in our sample game:

```
Stage 0: MovementSystem, ColorSystem, LifetimeSystem
Stage 1: DebugSystem
```

A **stage** is a set of systems that run at the same time. The stages themselves run one after the other. `DebugSystem` is in a stage of its own, because it does not say what it touches. More on that below.

## What runs together?

A system tells the group what it touches: `ref` components are **written**, `in` and by-value components are **read**. For systems with generated queries the [source generator](arch.system.sourcegenerator.md) does that for you.

| Situation                                                | What happens                                         |
|----------------------------------------------------------|------------------------------------------------------|
| Both systems only **read** the same components           | They run at the same time                            |
| One system **writes** what the other one reads or writes | One after the other, in the order they were added in |
| A system does not say what it touches                    | It runs alone                                        |

{% hint style="success" %}
Systems that conflict keep the order they were added in, so the result is the same as if you had run the group one system after the other. Parallel does not mean random!
{% endhint %}

Which systems run alone? Everything the group can not look into: a hand written `Update`, a query without components, a `[Query(Parallel = true)]` query and a query that changes the structure of the world.

## Telling the group what a system touches

If your system does not use generated queries, describe what it touches yourself:

```csharp
public class PhysicsSystem : BaseSystem<World, float>
{
    public PhysicsSystem(World world) : base(world) { }

    // Tells the group what Update touches
    public override void DescribeAccess(ComponentAccess access)
    {
        access.Write<Position>().Read<Velocity>();
        // access.RequireExclusive();    // Or: nothing else may run next to this system
    }
}
```

## Rules for systems that run together

{% hint style="warning" %}
* A query method must only touch the components it asks for.
* Systems that run at the same time must **not** create or destroy entities, or add and remove components. Record this in a [`CommandBuffer`](../../documentation/utilities/commandbuffer.md), the group plays all of them back when the systems are done, **in the order the systems were added in**.
* The calling thread runs the first system of a stage itself, the others run on the job scheduler.
{% endhint %}

## Choosing how it runs

By default the stages run on the [`JobScheduler`](../../documentation/optimizations/jobscheduler.md) of Arch (`World.SharedJobScheduler`) without allocating anything. You can choose another executor:

```csharp
// A scheduler of your own
new ParallelGroup<float>("Systems", new JobSchedulerExecutor(myScheduler), mySystems);

// The .Net thread pool, no setup needed
new ParallelGroup<float>("Systems", ParallelForExecutor.Default, mySystems);

// Or implement IParallelExecutor yourself
```

{% hint style="info" %}
A profiler set as `Observer` is called from several threads at the same time by a `ParallelGroup`, so it has to be thread-safe.
{% endhint %}

[^1]: Works like a `Group<T>`, so you can swap one for the other. Systems added later are planned again.

[^2]: Shows which systems run together, one line per stage. Handy to check that your systems really can run in parallel.
