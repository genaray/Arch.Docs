---
description: >-
  Multithreading, the simultaneous iteration and modification of entities for
  extra speed.
---

# Multithreading

Imagine that you have millions of entities and you want to move them all. It gets a bit difficult on a CPU core. But we have a solution for that too!

This is not a problem, because Arch comes with its own [**`JobScheduler`**](jobscheduler.md). This does not generate any garbage and is incredibly fast, even has dependencies and co. What more could you want? Let's be honest!

## Setup

Not much is needed to set up multithreading. You set it up, you know it and that's it!

<pre class="language-csharp"><code class="lang-csharp">// Create Scheduler and assign it to world
var jobScheduler = new JobScheduler(<a data-footnote-ref href="#user-content-fn-1">threads: 0</a>);
<a data-footnote-ref href="#user-content-fn-2">World.SharedJobScheduler = jobScheduler;</a>

// To dispose the JobScheduler at the end of the lifecycle.
jobScheduler.Dispose();
</code></pre>

{% hint style="info" %}
So the world uses the `JobScheduler` and you don't need direct contact to it, but if you want to, [**you can also use it directly**](jobscheduler.md) for your own jobs! Without a `SharedJobScheduler` a parallel query throws an exception that tells you to assign one.
{% endhint %}

## Example

Wonderful, now we have set up the `JobScheduler`, all we need to do is let it work to utilise the full capacity of our power!

<pre class="language-csharp"><code class="lang-csharp">var queryDesc = new QueryDescription().WithAll&#x3C;Dwarf, Position, Velocity>();
<a data-footnote-ref href="#user-content-fn-3">world.ParallelQuery</a>(in queryDesc, <a data-footnote-ref href="#user-content-fn-4">(ref Position pos, ref Velocity vel)</a> => {
    Move(ref pos, ref vel);
});
</code></pre>

{% hint style="info" %}
This runs a query that processes the entities simultaneously on several cores of your CPU. Arch does everything for you by itself, all you have to do is set it up and change the name of the [`Query`](../query.md) here and there... cool right? Just be careful, you have to synchronise access to other objects yourself!
{% endhint %}

And now we have EVEN more power to march our armies, marvellous, isn't it? Your computer will probably take off, but it's worth it.

Of course, every form of [`Query`](../query.md) is supported again. Even [**inline queries**](query-techniques.md#inline-query)**.**

<pre class="language-csharp"><code class="lang-csharp">public struct VelocityUpdate : IForEach&#x3C;Position, Velocity> {
    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    public void Update(ref Position pos, ref Velocity vel) { 
        Move(ref pos, ref vel);
    }
}

var update = new VelocityUpdate();
world.InlineParallelQuery&#x3C;VelocityUpdate, Position, Velocity>(in queryDesc, <a data-footnote-ref href="#user-content-fn-5">ref update</a>); 
</code></pre>

{% hint style="warning" %}
Each of these calls, whether `world.ParallelQuery` or `world.InlineParallelQuery`, will **block** the **main thread** **until** the [`Query`](../query.md) has been **processed**. The processing itself still takes place in parallel. The main thread does not just wait, it **processes chunks as well**, so a small query runs on it alone and is not slower than a normal one. Parallel queries must only be called from the main thread, not from inside a job.
{% endhint %}

## Lowlevel

If this is all too high level for you, there is also the option of tackling the problem further down. Not below the belt, of course!

<pre class="language-csharp"><code class="lang-csharp">public struct VelocityUpdate : IChunkJob{

   public void Execute(ref Chunk chunk) {
      
      var positions = chunk.GetUsedSpan&#x3C;Position>();
      var velocities = chunk.GetUsedSpan&#x3C;Velocity>();

      for (var index = 0; index &#x3C; positions.Length; index++) {
         Move(ref positions[index], ref velocities[index]);
      }
   }
}

world.InlineParallelChunkQuery(in queryDesc, <a data-footnote-ref href="#user-content-fn-6">new VelocityUpdate()</a>);
</code></pre>

{% hint style="info" %}
This is what it looks like under the bonnet. This is what happens when you call the other two queries, so you can take over the whole thing yourself and add your own logic! Every chunk is processed with its own copy of the job and the chunks are handed out to the threads while they work, so the load balances itself.
{% endhint %}

{% hint style="info" %}
In Arch 3.2.0, `foreach (var index in chunk)` yields `nint` indices. They work directly with `chunk.Get<T>(index)`, `chunk.Entity(index)` and `Unsafe.Add`. A `Span<T>` needs an `int` index, so the example above uses a `for` loop over the used span.
{% endhint %}

## Not waiting

The calls above wait until the query is done. If you have something else to do in the meantime, let the query run and wait for it later:

```csharp
JobHandle handle = world.ScheduleInlineParallelChunkQuery(in queryDesc, new VelocityUpdate());

DoSomethingElse();                              // Do not touch the entities of the query here!

World.SharedJobScheduler.Wait(handle);          // Wait before you use or change the chunks again
```

{% hint style="warning" %}
Nobody else works on the chunks while you wait, so this uses at least one worker thread even for a small query. Do not use or change the queried entities, or create and destroy entities, until you waited for the `JobHandle`.
{% endhint %}

## Good to know

* Parallel queries **do not allocate**, the helper jobs are pooled.
* If your job throws an exception, all threads finish what they do first and the exception is thrown afterwards, on the calling thread.
* The `JobScheduler` lets idle workers sleep, so a game that is not busy does not burn your CPU. Read more about it, and about dependencies, cancellation and more in the [JobScheduler](jobscheduler.md) chapter.

And you'll have even more power for everything you set out to do... honestly, what do you want with so much power anyway?

[^1]: 0 means determine at runtime

[^2]: Worlds can share the \`JobScheduler\`, so only one is required.

[^3]: Sounds familiar, doesn't it? Looks like a normal [`Query`](../query.md), but runs in the `JobScheduler` and takes care of everything on its own!

[^4]: Of course, you can also enter the [`Entity`](../entity.md) here, as with a normal [`Query`](../query.md). But you don't have to.

[^5]: The struct instance, so data can also be processed in the struct.

[^6]: The job. Every chunk is processed with its own copy of it.
