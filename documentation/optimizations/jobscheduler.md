---
description: >-
  JobScheduler, the allocation-free job scheduler that runs the multithreading of
  Arch.
---

# JobScheduler

[ZeroAllocJobScheduler](https://github.com/genaray/ZeroAllocJobScheduler) is the little engine that runs Arch's [multithreaded queries](multithreading.md). It is written for the jobs of a game frame: many small ones, a few big ones and a lot of parallel-for. But it does not know anything about Arch, so you can use it for **your own** work too!

* **Fast.** Work stealing, lock-free queues and cache-friendly data. A small job costs a fraction of a microsecond to schedule and finish.
* **Zero allocations.** Scheduling, waiting, dependencies and parallel-for do not create garbage, and tests make sure it stays that way.
* **Polite.** Idle workers sleep, so your game keeps its CPU for rendering, audio and the rest.
* **Bare minimum.** Three calls to remember: `Schedule`, `Flush`, `Wait`.
* **Complete.** Dependencies, child jobs, parallel-for, SIMD batches, cancellation and exception handling are included.

```console
dotnet add package ZeroAllocJobScheduler --version 2.0.1
```

{% hint style="success" %}
**Do I need this chapter?** If you only use Arch's [parallel queries](multithreading.md), no, Arch uses the scheduler for you. Read on if you want to run **your own** jobs on it.
{% endhint %}

{% hint style="info" %}
Arch 3.0.0 comes with ZeroAllocJobScheduler 2.0, so you already have it. Coming from version 1.x? Have a look at the [upgrade guide](jobscheduler.md#upgrade-from-version-1) at the end.
{% endhint %}

{% hint style="info" %}
The full story with the cheat sheet, how it works and the benchmarks is on the page [**Arch.JobScheduler**](../../extensions/arch.jobscheduler.md).
{% endhint %}

## Quickstart

Let's say you want to run some work on all your cores... sounds complicated? It's not! Create a scheduler, schedule a job, flush it and wait for it.

```csharp
using Schedulers;

// A job is a class or a struct
public struct HelloJob : IJob
{
    public void Execute() => Console.WriteLine("Hello from a worker!");
}

using var scheduler = new JobScheduler();           // One worker per processor

var handle = scheduler.Schedule(new HelloJob());    // Prepares the job
scheduler.Flush(handle);                            // Hands it to the workers
scheduler.Wait(handle);                             // Returns when it is done, and helps working meanwhile
```

{% hint style="info" %}
Keep one scheduler for the lifetime of your program, creating it is the only part that allocates. If you want a certain number of workers, pass it: `new JobScheduler(threads: 4)`. Jobs can be structs or classes. A struct job does not allocate at all, a class job is your own object, so create it once and reuse it.
{% endhint %}

`Schedule` and `Flush` are separate on purpose: in between you can add dependencies. And `Wait` is not idle, the waiting thread runs jobs as well, so it is one more worker instead of a blocked one.

## Dependencies and children

A job can wait for any number of other jobs. Add the dependencies **before** the jobs they wait for are flushed.

```csharp
var load = scheduler.Schedule(new LoadJob());
var physics = scheduler.Schedule(new PhysicsJob());
var render = scheduler.Schedule(new RenderJob());
scheduler.AddDependency(render, load);              // render waits for load AND physics
scheduler.AddDependency(render, physics);

scheduler.Flush(load);                              // Flush the jobs without dependencies, the rest follows
scheduler.Flush(physics);
scheduler.Wait(render);
```

A job can also have a parent. Waiting for the parent then waits for all of its children as well:

```csharp
var parent = scheduler.Schedule(new ParentJob());
var child = scheduler.Schedule(new ChildJob(), parent);   // Waiting for the parent also waits for its children
scheduler.Flush(parent);
scheduler.Flush(child);
scheduler.Wait(parent);
```

Several handles at once? `scheduler.Flush(span)` and `scheduler.Wait(first, second)` or `scheduler.Wait(span)` take a bunch of them, which is handy for a frame.

## Parallel-for

Process a big range of indices on all workers. The range is cut into a few parts per worker, not into one job per index.

```csharp
using Schedulers.Utils;

public struct Scale : IJobParallelFor
{
    public float[] Data;
    public void Execute(int index) => Data[index] *= 2f;
}

var data = new float[100_000];
var handle = scheduler.ScheduleParallelFor(new Scale { Data = data }, data.Length);
scheduler.Flush(handle);
scheduler.Wait(handle);
```

Implement `IJobParallelForBatch` and use `ScheduleParallelForBatch` to receive `Execute(int start, int count)` with whole batches, for example to work with SIMD. Like every other handle, the result can be waited for, cancelled and used for dependencies.

## Cancellation

```csharp
scheduler.Cancel(handle);                           // Skips jobs that did not start, including children and dependents

if (scheduler.IsCancelled(handle)) return;          // Lets a running job stop by itself, when it has its handle
```

{% hint style="info" %}
Running jobs are never interrupted, cancellation is cooperative. A parallel-for looks at the flag between its batches, so it stops early.
{% endhint %}

## Exceptions

A job that throws does not kill a worker. The job counts as finished, so waiting threads continue and dependents run. The exception shows up where you wait:

```csharp
try { scheduler.Wait(handle); }
catch (AggregateException e) { /* the exceptions of the jobs that threw */ }

scheduler.JobExceptionHandler = exception => Console.WriteLine(exception);   // Or get notified right away
```

## Idle workers

Workers without jobs look for work for a short time and then sleep, so an idle scheduler uses no CPU. How long they look is chosen from the wake-up time of your machine. To override that:

```csharp
using Schedulers.Idle;

var scheduler = new JobScheduler(0, new FixedIdleSpinPolicy(TimeSpan.FromMilliseconds(0.1)));   // Or your own IIdleSpinPolicy
```

## Good to know

* At most 65,535 jobs can be scheduled and unfinished at the same time.
* Handles are recycled once their job has finished. Using an old handle is safe: waiting for it returns at once, cancelling it does nothing and flushing it throws.
* `Wait` also executes jobs on the calling thread, which may include jobs you did not wait for.
* There are no priorities. Jobs run in the order the queues and thieves deliver them.
* `IParallelJobProducer` and `ParallelJobProducer<T>` still work but are obsolete, use `IJobParallelForBatch` instead.

If you want to know what happens under the hood, read [how it works](https://github.com/genaray/ZeroAllocJobScheduler/blob/master/docs/how-it-works.md) and look at the [benchmarks](https://github.com/genaray/ZeroAllocJobScheduler/blob/master/docs/benchmarks.md).

## Upgrade from version 1

Version 2 was reworked from the ground up and is much faster, but the API changed. Moving over is quick:

| 1.x | 2.x |
| --- | --- |
| `new JobScheduler(new JobScheduler.Config { ThreadCount = 0, ... })` | `new JobScheduler(threads: 0)`. `ThreadPrefixName`, `MaxExpectedConcurrentJobs` and `StrictAllocationMode` are gone, everything grows by itself. |
| `scheduler.Schedule(job, dependency)` | `scheduler.Schedule(job)` and `scheduler.AddDependency(job, dependency)`. The second argument of `Schedule` is now the **parent**. |
| `scheduler.Schedule(parallelJob, count)` | `scheduler.ScheduleParallelFor(parallelJob, count)` with `using Schedulers.Utils;` |
| `scheduler.CombineDependencies(handles)` | `AddDependency` once for every handle |
| `scheduler.Flush()` | `scheduler.Flush(handle)` for every job that has no dependencies |
| `handle.Complete()` | `scheduler.Wait(handle)` |
| `JobHandle.CompleteAll(handles)` | `scheduler.Wait(handles)` |

Struct jobs are not boxed anymore, and `MaximumConcurrentJobCountExceededException` is gone. Arch moved along with it, `World.SharedJobScheduler` is all you have to set.
