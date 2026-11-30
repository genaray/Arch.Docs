---
description: Arch.Extended.Inspector, a dashboard inside your game that shows what your world and systems are doing.
---

# Arch.Extended.Inspector

Why is my game slow? Which system allocates? Why does this archetype waste so much memory? With the `Inspector` you open a page in your browser while your game runs and **see** it: the memory of your world, every system with its timings, a timeline of what ran on which thread, and every entity with its live values.

<figure><img src="../../.gitbook/assets/inspector-overview.png" alt=""><figcaption><p>The dashboard watching a demo game</p></figcaption></figure>

{% hint style="warning" %}
The inspector is not published as NuGet packages yet. Build it from the [repository](https://github.com/genaray/Arch.Extended) and reference the projects.
{% endhint %}

## Example

Not much is needed to set it up. Create a session for your world and your systems, start the server and tell the session once per frame that a frame is over:

<pre class="language-csharp"><code class="lang-csharp">// After all systems were added to the groups
using var session = new <a data-footnote-ref href="#user-content-fn-1">InspectorSession&#x3C;float>(world, new[] { updateGroup, drawGroup })</a>;
using var server = new <a data-footnote-ref href="#user-content-fn-2">InspectorServer(session)</a>;
server.Start();                  // http://localhost:5180

// Once per frame, on the game thread, while no system runs
<a data-footnote-ref href="#user-content-fn-3">session.Tick();</a>
</code></pre>

Now open <http://localhost:5180> while your game runs and have a look around!

{% hint style="info" %}
The server never touches your world. It only reads what the session published, so it costs your frame nothing. Looking at entities is the only thing that needs the world, that request waits for the next `Tick()` and is answered there.
{% endhint %}

## What you see

| Tab          | What it shows                                                                                                                                                                                                           |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Overview** | Four key figures, one chart with tabs (time, allocations, entities, changes, frames, garbage collector) and a short list of what needs your attention.                                                                  |
| **Systems**  | The tree of your groups with timings, what each system allocates and how many entities it creates, destroys or moves. A system opens to show **why** it runs when it does, and its slow runs.                           |
| **Timeline** | What ran on which thread and core, with zoom down to microseconds. Slow runs are outlined.                                                                                                                              |
| **World**    | The memory as a treemap, your archetypes, how they are connected, every chunk as a square and your components. A component shows how it lies in memory: its fields, the unused bytes and what that means for the cache. |
| **Entities** | Browse and filter the entities, also by values (`Position.X > 500`), and look into one: all components with live values. Two entities can be compared.                                                                  |
| **Findings** | What the advisor found, with a suggested fix.                                                                                                                                                                           |
| **Metrics**  | Every metric with its value, and how to scrape them.                                                                                                                                                                    |

The **Share** menu saves the current state as a file, opens such a file later, even without the game, and copies a Markdown report for a bug report.

## Findings

The inspector does not only show numbers, it tells you what to do about them. The advisor checks your world and your systems, for example:

* A component with **padding**: bytes between its fields that nobody uses, and are loaded into the cache anyway.
* Archetypes that keep **chunks no entity needs** or hold only a handful of entities.
* A system that **allocates** in every update, or sits in a parallel group without saying what it touches, so nothing runs next to it.
* A system that usually takes a fraction of a millisecond, but now and then spikes, and what probably caused it: a garbage collection, or a large allocation.

{% hint style="info" %}
You can add rules of your own, see `IAdvisorRule` and `WorldAdvisor.CreateDefault()`.
{% endhint %}

## Metrics

The server exposes everything it knows as metrics, ready for the tools you may already use:

| Endpoint                      | What you get                                                                |
|-------------------------------|-----------------------------------------------------------------------------|
| `/metrics`                    | The Prometheus text format. Scrape it with Prometheus or Grafana Alloy.     |
| `/api/metrics`                | The same metrics as JSON.                                                   |
| `/api/grafana-dashboard.json` | A Grafana dashboard for these metrics, import it and pick your Prometheus.  |
| `/api/trace.json`             | The execution trace, open it in [ui.perfetto.dev](https://ui.perfetto.dev). |

The metrics live in the meter `Arch.Extended.Inspector`, so OpenTelemetry and `dotnet-counters` can read them as well. You do not need the server for that: the exporter is in the core project and can serve the metrics from an endpoint of your own.

## Performance budgets in tests

You fixed a slow system? Make sure it stays fast. Run your game for a few seconds in a test and check the limits:

```csharp
var budget = new PerformanceBudget()
    .MaxMean("MovementSystem", TimeSpan.FromMilliseconds(1))
    .MaxAllocatedPerUpdate("MovementSystem", 0)
    .MaxStructuralChangesPerUpdate("SpawnSystem", 50);

budget.AssertWithin(session.Refresh());   // Throws and lists everything that is over its limit
```

## What does it cost?

Not much. A system run costs about **160 nanoseconds** more and allocates nothing, which is not measurable in a real frame. Every half second the session takes a look at the world, that takes **well below a millisecond** for most worlds, and more for worlds with hundreds of archetypes. It reads chunk headers and not entities, so the number of entities does not matter. If you want it even cheaper, raise `InspectorSessionOptions.RefreshInterval`.

## Good to know

{% hint style="warning" %}
* The dashboard listens on `localhost` only and has **no login**. Think twice before you expose it.
* The server needs ASP.NET Core 8, the rest of the inspector only needs Arch and runs on .NetStandard 2.1.
* Looking into components uses reflection, so it does not work with trimming or AOT. The inspector only reads, it can not change values.
{% endhint %}

[^1]: Measures every system of these groups, watches the world and publishes the result.

[^2]: Serves the dashboard and the data. Pass an `InspectorServerOptions` to change the address.

[^3]: Ends the frame. Call it **once per frame**, and at a moment where no system runs.
