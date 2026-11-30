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

Console.WriteLine(<a data-footnote-ref href="#user-content-fn-2">systems.DescribePlan()</a>);
</code></pre>

The three systems write different components, so they run at the same time. `DescribePlan()` shows you how the group planned it, for example in our sample game:

```
MovementSystem
ColorSystem
LifetimeSystem
DebugSystem waits for MovementSystem, ColorSystem, LifetimeSystem (runs alone)
```

Every line is a system, in the order they run in. A system **only waits for the systems it has to wait for**, everything else runs next to it. The first three do not wait for anyone. `DebugSystem` waits for all of them, because it does not say what it touches, more on that below.

{% hint style="success" %}
A system starts as soon as the systems it conflicts with are done. It does not wait for a slow system that has nothing to do with it, so your cores stay busy.
{% endhint %}

## What runs together?

A system tells the group what it touches: `ref` components are **written**, `in` and by-value components are **read**. For systems with generated queries the [source generator](arch.system.sourcegenerator.md) does that for you.

| Situation                                                         | What happens                                         |
|-------------------------------------------------------------------|------------------------------------------------------|
| Both systems only **read** the same components                    | They run at the same time                            |
| One system **writes** what the other one reads or writes          | One after the other, in the order they were added in |
| You ordered one after the other with `UpdateAfter` or `Order<>()` | One after the other                                  |
| A system does not say what it touches                             | It runs alone                                        |

{% hint style="success" %}
Systems that conflict keep the order they were added in, so the result is the same as if you had run the group one system after the other. Parallel does not mean random!
{% endhint %}

Which systems run alone? Everything the group can not look into: a hand written `Update`, a query without components, a `[Query(Parallel = true)]` query and a query that changes the structure of the world. A system that runs alone waits for **everything in front of it**, and everything behind it waits for **it**.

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
* Systems that run at the same time must **not** create or destroy entities, or add and remove components. Record this in a [`CommandBuffer`](../../documentation/utilities/commandbuffer.md), the group applies it for you, see below.
* The calling thread helps with the work, the other systems run on the job scheduler.
{% endhint %}

## When are the commands applied?

Systems that run at the same time must not change the world, so what they record in a `CommandBuffer` waits until **nothing else runs**. That is the case at two points:

* Right **before a system that runs alone**, it sees everything that happened before it.
* When the **phase ends**.

The commands are always applied **in the order the systems were added in**, no matter which system finished first. A system that runs alone applies its own commands right after it.

{% hint style="info" %}
Want to apply the commands at a place you choose? Put a [`CommandBufferSystem`](arch.system.md#changing-entities-safely) there. It runs alone, so it is a sync point: everything above it is done, and everything below it sees the result.
{% endhint %}

```csharp
var playback = new CommandBufferSystem<float>(world);
var systems = new ParallelGroup<float>("Frame",
    new SpawnSystem(world, playback.Buffer),
    new DamageSystem(world, playback.Buffer),
    playback,                                   // The commands are applied here
    new RenderPrepSystem(world));               // Sees the result
```

You can also nest groups: a group applies the commands of its systems when its phase ends, so `new Group<float>("Frame", simulationGroup, postGroup)` makes the end of `simulationGroup` a sync point as well.

## Choosing how it runs

By default the systems run on the [`JobScheduler`](../../documentation/optimizations/jobscheduler.md) of Arch (`World.SharedJobScheduler`) without allocating anything. You can choose another executor:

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

[^2]: Shows the plan, one line per system, and what each one waits for. Handy to check that your systems really can run in parallel.
