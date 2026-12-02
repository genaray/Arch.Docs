---
description: >-
  Arch.JobScheduler (ZeroAllocJobScheduler 2.0), the allocation-free job scheduler
  behind Arch's multithreading. Jobs, dependencies, parallel-for, cancellation and more.
---

# Arch.JobScheduler

Arch's [multithreaded queries](../documentation/optimizations/multithreading.md) run on the [**ZeroAllocJobScheduler**](https://github.com/genaray/ZeroAllocJobScheduler), a small scheduler for the work of a game frame: many tiny jobs, a few heavy ones and a lot of parallel-for. It does not know anything about Arch, so you can run **your own** work on it, with or without an ECS.

This page is about the **current version 2.0**. It was reworked from the ground up and is much faster than 1.x, but the API changed, see [Upgrade from version 1](arch.jobscheduler.md#upgrade-from-version-1).

* **Fast.** Work stealing, lock-free queues and cache-friendly data. A small job costs a fraction of a microsecond to schedule and finish.
* **Zero allocations.** Scheduling, waiting, dependencies and parallel-for do not create garbage. A test fails the build if that changes.
* **Polite.** Idle workers sleep, an idle scheduler uses no CPU.
* **Bare minimum.** Three calls to remember: `Schedule`, `Flush`, `Wait`.
* **Complete.** Dependencies, child jobs, parallel-for, SIMD batches, cancellation and exceptions are included.
* **Runs anywhere.** .NET Standard 2.1, so it works in .NET 6 and 8, Unity and Godot.

```console
dotnet add package ZeroAllocJobScheduler --version 2.0.1
```

{% hint style="info" %}
You do not have to install it for Arch, [`Arch`](https://www.nuget.org/packages/Arch) already references it. The namespace is `Schedulers`.
{% endhint %}

## Quickstart

Create a scheduler, schedule a job, flush it and wait for it.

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

Why three calls? `Schedule` only **prepares** the job and gives you a `JobHandle`. In between you can add dependencies. `Flush` hands it to the workers, and `Wait` returns when it is finished. The waiting thread is **not idle**, it runs jobs as well, so it is one more worker instead of a blocked one.

{% hint style="success" %}
Keep **one** scheduler for the lifetime of your program, creating it is the only part that allocates. Want a certain number of workers? `new JobScheduler(threads: 4)`. Jobs can be structs or classes: a struct job does not allocate at all, a class job is your own object, so create it once and reuse it.
{% endhint %}

## Use it with Arch

Arch uses the scheduler for you, you only have to assign one to the world. Then your own jobs can run on the same workers.

```csharp
var scheduler = new JobScheduler(threads: 0);
World.SharedJobScheduler = scheduler;               // Parallel queries and ParallelGroup use it now

world.ParallelQuery(in queryDesc, (ref Position pos, ref Velocity vel) => Move(ref pos, ref vel));

var handle = scheduler.Schedule(new PathfindingJob());   // Your own job, next to the queries
scheduler.Flush(handle);
scheduler.Wait(handle);

scheduler.Dispose();                                // At the end of the lifecycle
```

{% hint style="warning" %}
A parallel query **blocks** the thread that calls it until it is processed, the processing itself runs in parallel. Call it from your main thread, not from inside a job. Without a `SharedJobScheduler` it throws an exception that tells you to assign one. The same scheduler also runs the [parallel systems](page-3/arch.system.parallel.md) of Arch.System.
{% endhint %}

## Dependencies and children

A job can wait for any number of other jobs. Add the dependencies **before** the jobs they wait for are flushed.

```csharp
var load = scheduler.Schedule(new LoadJob());
var physics = scheduler.Schedule(new PhysicsJob());
var render = scheduler.Schedule(new RenderJob());
scheduler.AddDependency(render, load);              // Render waits for load AND physics
scheduler.AddDependency(render, physics);

scheduler.Flush(load);                              // Flush the jobs without dependencies, the rest follows
scheduler.Flush(physics);
scheduler.Wait(render);
```

A job without dependencies is flushed by you, a job **with** dependencies is flushed by the scheduler as soon as its last dependency is done. So never flush `render` yourself.

A job can also have a **parent**. Waiting for the parent then waits for all of its children as well:

```csharp
var parent = scheduler.Schedule(new ParentJob());
var child = scheduler.Schedule(new ChildJob(), parent);   // Waiting for the parent also waits for its children
scheduler.Flush(parent);
scheduler.Flush(child);
scheduler.Wait(parent);
```

A job can schedule more jobs while it runs, they stay on the worker that runs it until another worker is idle and steals them.

{% hint style="info" %}
Several handles at once? `scheduler.Flush(span)` and `scheduler.Wait(first, second)`, `scheduler.Wait(first, second, third)` or `scheduler.Wait(span)` take a bunch of them, which is handy for a frame.
{% endhint %}

## Parallel-for

Process a big range of indices on all workers. The range is cut into a few parts per worker (four), not into one job per index.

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

Every part loops over **batches** of indices, 64 by default. Pass a `batchSize` to change it: `ScheduleParallelFor(job, count, batchSize: 256)`.

### SIMD batches

Implement `IJobParallelForBatch` and use `ScheduleParallelForBatch` to receive whole batches, for example to work with SIMD:

```csharp
public struct ScaleSimd : IJobParallelForBatch
{
    public float[] Data;

    public void Execute(int start, int count)
    {
        var span = Data.AsSpan(start, count);
        // Process the whole batch at once, with Vector<float> for example
    }
}

var handle = scheduler.ScheduleParallelForBatch(new ScaleSimd { Data = data }, data.Length, batchSize: 256);
```

The result is a normal handle, it can be waited for, cancelled and used for dependencies. In our benchmark SIMD batches of 256 are **58% faster** than the same loop with one index at a time.

## Cancellation

```csharp
scheduler.Cancel(handle);                           // Skips jobs that did not start, including children and dependents

if (scheduler.IsCancelled(handle)) return;          // Lets a running job stop by itself, when it has its handle
```

{% hint style="info" %}
Running jobs are never interrupted, cancellation is **cooperative**. A parallel-for looks at the flag between its batches, so it stops early: after the end of the current batch. The smaller the batch, the faster it reacts. A job that depends on a cancelled job is cancelled too.
{% endhint %}

## Exceptions

A job that throws does not kill a worker. The job counts as finished, so waiting threads continue and dependents run. The exception shows up where you wait:

```csharp
try { scheduler.Wait(handle); }
catch (AggregateException e) { /* The exceptions of the jobs that threw */ }

scheduler.JobExceptionHandler = exception => Console.WriteLine(exception);   // Or get notified right away
```

Cancelled jobs are not failures. At most 32 exceptions are stored, so a job that fails every frame cannot fill your memory.

## Idle workers

Workers without jobs look for work for a short time and then sleep, so an idle scheduler uses **no CPU**. How long they look is chosen from the wake-up time of your machine (20 to 500 microseconds). To override that:

```csharp
using Schedulers.Idle;

var scheduler = new JobScheduler(0, new FixedIdleSpinPolicy(TimeSpan.FromMilliseconds(0.1)));   // Or your own IIdleSpinPolicy
```

Looking for work notices new jobs within microseconds but burns a core, sleeping costs nothing but waking up takes tens of microseconds. A longer search time gives lower latency, a shorter one saves CPU.

## Cheat sheet

| What | How |
| --- | --- |
| Create | `new JobScheduler(threads: 0, idleSpinPolicy: null)`, `0` is one worker per processor |
| Schedule a job | `Schedule(job)`, `Schedule(job, parent)` |
| Dependencies | `AddDependency(job, dependsOn)`, before the job `dependsOn` is flushed |
| Run it | `Flush(handle)`, `Flush(span)` |
| Wait | `Wait(handle)`, `Wait(first, second)`, `Wait(span)` |
| Parallel-for | `ScheduleParallelFor(job, count, batchSize)`, `ScheduleParallelForBatch(job, count, batchSize)` with `using Schedulers.Utils;` |
| Cancel | `Cancel(handle)`, `IsCancelled(handle)` |
| Help out | `TryToExecuteRemainingJobs(max)` runs queued jobs on your thread, `0` is without limit |
| Exceptions | `JobExceptionHandler`, or catch the `AggregateException` of `Wait` |
| Information | `ThreadCount` |
| Clean up | `Dispose()` |

## How it works

Every worker owns a **deque**. The owner takes jobs from one end, thieves take them from the other. Jobs reach a worker from **outside** with `Flush`, which puts the handle into the queue of one worker, round robin. Or from **inside**: a job that schedules more jobs, or a finished job that releases its dependents, pushes them straight into the deque of its own worker. A worker without work steals from the others, so work spreads by itself.

* **Handles are small.** A `JobHandle` is 4 bytes, an index into preallocated arrays plus a generation. The job, its parent, its counters and its dependents live in these arrays, there is no object per job.
* **Handles are safe.** A handle is recycled as soon as its job has finished, the generation tells old handles apart. Waiting for an old handle returns at once, cancelling it does nothing and flushing it throws, so it can never touch the job that took its place.
* **Everything is reused.** Handles, dependency nodes, queues and the jobs of a parallel-for come from pools that grow with the highest number of objects in use and never shrink, so a busy frame pays once. Struct jobs travel in a pooled wrapper and are never boxed.
* **No locks on the hot path.** Deques, queues and pools use atomic operations only.
* **Waiting is working.** `Wait` executes jobs, the calling thread is another worker.
* **Counters make the rest.** A job counts its unfinished children, so waiting for a parent waits for its children. A job counts its pending dependencies, and the thread that brings the last one to zero flushes it.

You can read the long version in [how it works](https://github.com/genaray/ZeroAllocJobScheduler/blob/master/docs/how-it-works.md).

## Performance

Measured against the last 1.x release (1.1.2) with BenchmarkDotNet on one laptop, WSL2, 22 logical processors:

| Scenario | 1.1.2 | 2.0 | |
| --- | ---: | ---: | ---: |
| 20,000 independent jobs | 68.8 ms | 4.2 ms | **16x** |
| One job that waits for 1,000 jobs | 5.2 ms | 0.35 ms | **15x** |
| 100 parallel-fors of 2,000 elements, like a frame of queries | 10.4 ms | 2.0 ms | **5x** |
| Parallel-for over 1,000,000 elements | 1.8 ms | 0.29 ms | **6x** |
| Chain of 20,000 dependent jobs | 21.4 ms | 7.8 ms | **2.7x** |
| First job after a pause of 2 ms | 250 µs | 53 µs | **5x** |
| Allocation for 20,000 struct jobs | 469 KB | 0 | |
| CPU usage while idle | 0 | 0 | |

And next to what comes with .NET, the scheduler never allocates and the others do:

* **Many jobs:** 20,000 jobs are 30% faster than `ThreadPool` work items and 43% faster than `Task.Run`, which allocates 1.4 MB.
* **Parallel-for:** 3 to 7 times faster than `Parallel.For` with a delegate per index, within 8% of `Parallel.ForEach` with a range partitioner at 50,000 elements and 28% faster at 1,000,000.
* **Many queries at once:** 33 to 58% faster than `Parallel.For` one after the other, because the scheduler runs them next to each other.

{% hint style="warning" %}
It is not faster at everything. `ThreadPool` work items are 23% faster for 1,000 empty jobs, and `Task.ContinueWith` chains that run inline beat a short chain of dependent jobs, they allocate for it. The numbers are from **one** machine and short runs, almost all jobs do nothing, so they measure the scheduler and not your work. With heavy jobs the difference disappears. Benchmark your own workload!
{% endhint %}

All scenarios and how to run them are in the [benchmarks](https://github.com/genaray/ZeroAllocJobScheduler/blob/master/docs/benchmarks.md).

## Good to know

* At most 65,535 jobs can be scheduled and unfinished at the same time, and 65,535 dependency links.
* Dependencies have to be added before the job they depend on is flushed. Adding one to a job that has finished does nothing, there is nothing to wait for.
* `Wait` also executes jobs on the calling thread, which may include jobs you did not wait for.
* There are no priorities. Jobs run in the order the queues and thieves deliver them.
* After more than the search time without work the first jobs pay a wake-up of roughly 50 to 200 microseconds. That is the price for using no CPU while idle.
* The tests and benchmarks ran on Linux x64 with .NET 8 so far. ARM64 and Windows are not covered by the measurements yet, the tests run on Linux, Windows and macOS.
* `IParallelJobProducer` and `ParallelJobProducer<T>` still work but are obsolete, use `IJobParallelForBatch` instead.

## Upgrade from version 1

Version 2 was reworked from the ground up, the API changed. Moving over is quick:

| 1.x | 2.x |
| --- | --- |
| `new JobScheduler(new JobScheduler.Config { ThreadCount = 0, ... })` | `new JobScheduler(threads: 0)`. `ThreadPrefixName`, `MaxExpectedConcurrentJobs` and `StrictAllocationMode` are gone, everything grows by itself. |
| `scheduler.Schedule(job, dependency)` | `scheduler.Schedule(job)` and `scheduler.AddDependency(job, dependency)`. The second argument of `Schedule` is now the **parent**. |
| `scheduler.Schedule(parallelJob, count)` | `scheduler.ScheduleParallelFor(parallelJob, count)` with `using Schedulers.Utils;` |
| `scheduler.CombineDependencies(handles)` | `AddDependency` once for every handle |
| `scheduler.Flush()` | `scheduler.Flush(handle)` for every job that has no dependencies |
| `handle.Complete()` | `scheduler.Wait(handle)` |
| `JobHandle.CompleteAll(handles)` | `scheduler.Wait(handles)` |

Struct jobs are not boxed anymore and `MaximumConcurrentJobCountExceededException` is gone. Arch moved along with it, `World.SharedJobScheduler` is all you have to set.
