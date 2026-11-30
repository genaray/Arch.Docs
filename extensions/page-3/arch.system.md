---
description: Arch.System, a basis for nesting logic in systems.
---

# Arch.System

&#x20;With `Arch.System` you can organize your queries in `Systems` and call and reuse them at will.&#x20;

## Example

<pre class="language-csharp"><code class="lang-csharp">public class MovementSystem : <a data-footnote-ref href="#user-content-fn-1">BaseSystem&#x3C;World, float></a>
{
    private QueryDescription _desc = new QueryDescription().WithAll&#x3C;Position, Velocity>();
    public MovementSystem(World world) : base(world) {}
    
    // Can be called once per frame
    public override void Update(in <a data-footnote-ref href="#user-content-fn-2">float deltaTime</a>)
    {
        // Run query, can also run multiple queries inside the update method
        World.Query(in _desc, (ref Position pos, ref Velocity vel) => {
            pos.X += vel.X;
            pos.Y += vel.Y;
        });  
    }
}
</code></pre>

{% hint style="info" %}
The example above is of course kept simple. You can simply put anything you want to group into such a `System`, e.g. a `System` for everything that moves your creatures... another `System` that contains everything that causes your creatures to suffer damage and heals them etc. There is no limit to your imagination!
{% endhint %}

Now we already have a `MovementSystem`, a `System` that groups everything that makes our [`Entities`](../../documentation/entity.md) move. But how do we integrate this now?&#x20;

```csharp
// Create a world and a group of systems which will be controlled 
var world = World.Create();
var _systems = new Group<float>(
    "Systems",                  // The name of the group, shows up in profilers and error messages
    new MovementSystem(world),  
    new PhysicsSystem(world),
    new DamageSystem(world),
    new WorldGenerationSystem(world),
    new OtherGroup(world)
);

_systems.Initialize();                  // Inits all registered systems
_systems.BeforeUpdate(in deltaTime);    // Calls .BeforeUpdate on all systems ( can be overriden )
_systems.Update(in deltaTime);          // Calls .Update on all systems ( can be overriden )
_systems.AfterUpdate(in deltaTime);     // Calls .AfterUpdate on all System ( can be overriden )
_systems.Dispose();                     // Calls .Dispose on all systems ( can be overriden )
```

{% hint style="info" %}
A `Group<T>` can also contain other `Group<T>`. `BeforeUpdate`, `Update` and `AfterUpdate` should be called at will to update the systems and queries. The three of them are the **phases** of a frame, every system gets them in this order.
{% endhint %}

And we have already divided our `Systems` into `Group<T>`s to bring order into it. What more could you want?

## Managing systems

Systems run in the order they were added in, and you can look them up and change the group at any time:

```csharp
_systems.Add(new LateSystem(world));         // Systems added after Initialize are initialized immediately
_systems.Remove(someSystem);                 // Removes a system, true if it was in the group

var movement = _systems.Get<MovementSystem>();            // Finds a system, also inside nested groups
foreach (var damage in _systems.Find<DamageSystem>()) {}  // Finds all of them
```

## Order

Adding the systems in the right order is not always possible, for example if they come from different places. Tell the group what has to run before or after what, it sorts the systems **once** when it is initialized:

```csharp
_systems.Order<MovementSystem>().After<InputSystem>().Before<RenderSystem>();

// Or with attributes on the systems
[UpdateAfter(typeof(InputSystem))]
public partial class MovementSystem : BaseSystem<World, float> { ... }

_systems.Initialize();    // Brings the systems in order. A cycle ( A after B after A ) throws an InvalidOperationException
```

{% hint style="info" %}
Systems that are not mentioned in any rule keep the order they were added in. Updating a group never sorts anything, so ordering costs nothing per frame.
{% endhint %}

## Enable and disable

Every system, and every group, can be switched off. A disabled system skips `BeforeUpdate`, `Update` and `AfterUpdate`, `Initialize` and `Dispose` still run.

```csharp
movementSystem.Enabled = false;   // The pause menu is open
_systems.Enabled = false;          // Or a whole group
```

## Fixed time steps

Physics and other simulations want the same time step in every update, no matter how fast your game renders. The `FixedStepGroup<T>` collects the time that passes and runs its systems once for each full step:

```csharp
var physics = new FixedStepGroup<float>(
    "Physics",
    1f / 60f,               // The length of one step in seconds
    delta => delta,         // How much time passed since the last update, taken from the data you update it with
    1f / 60f,               // What the systems get as data in every step
    maxStepsPerUpdate: 5,   // If a frame takes much longer, the rest of the time is dropped instead of falling further behind
    new MovementSystem(world), new CollisionSystem(world)
);

physics.Update(in deltaTime);                   // Runs the systems zero, one or more times
var interpolation = physics.Alpha;              // How far we are towards the next step ( 0 to 1 ), to interpolate what is drawn
```

## Structural changes

Creating or destroying entities while a query runs is not safe. Let a `CommandBufferSystem<T>` play the recorded changes back at the place **you** choose in the group. The systems before it record into its `Buffer`:

```csharp
var playback = new CommandBufferSystem<float>(world);
var _systems = new Group<float>("Systems",
    new SpawnSystem(world, playback.Buffer),     // Records Create/Destroy/Add... into the buffer
    new DamageSystem(world, playback.Buffer),
    playback                                     // Applies everything, here
);
```

{% hint style="info" %}
If you use the [source generator](arch.system.sourcegenerator.md), systems do not even need that: a query method just asks for a `CommandBuffer` parameter and the generated code plays it back after the query.
{% endhint %}

## Measuring systems

Every group can tell an `ISystemObserver<T>` how long each system took, for example to feed a profiler or a metrics library. A group without an observer measures nothing and costs nothing:

```csharp
public class Profiler : ISystemObserver<float>
{
    public void OnSystemExecuted(ISystem<float> system, SystemPhase phase, TimeSpan elapsed)
    {
        Console.WriteLine($"{system} took {elapsed.TotalMilliseconds} ms in {phase}");
    }
}

_systems.Observer = new Profiler();
```

`OnSystemExecuting`, `OnCommandsPlayingBack` and `OnCommandsPlayedBack` are optional, they let an observer measure what a system did, for example how much it allocated.

## Next

Is one core not enough? Systems that do not touch the same components can run at the same time, read how in [Parallel systems](arch.system.parallel.md)!

[^1]: `BaseSystem` provides several usefull methods for interacting and structuring systems. `float` is the value that is transmitted to the system. This can be any type.

[^2]: Can be any type based on the generics of this instance.
