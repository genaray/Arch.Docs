---
description: CommandBuffer, to record operations and play them back at any time.
---

# CommandBuffer

It's often like this... we have a lot planned, but we can't do it all at once, **we have to work through it piece by piece**. The same applies to your world and entities, of course... and we have something for that here! The **CommandBuffer** is exactly for that. You can give it your **commands**, **it saves them** and **executes them at a later time**. Practical, especially for **multithreading** and if you want to postpone changes until later.

## Example

<pre class="language-csharp"><code class="lang-csharp">// Our dwarf
var dwarf = world.Create(new Dwarf(), new Position(), new Velocity());

// Buffering actions on entities to play them back later
var commandBuffer = new CommandBuffer();
<a data-footnote-ref href="#user-content-fn-1">commandBuffer.Add(dwarf, new Pickaxe());</a>
commandBuffer.Set(dwarf, new Position(10,10));
commandBuffer.Remove<Velocity>(dwarf);

// Buffering a whole entity
<a data-footnote-ref href="#user-content-fn-2">var nonExistingDwarf = commandBuffer.Create(new Signature(typeof(Dwarf), typeof(Position), typeof(Velocity)));</a>
commandBuffer.Set(nonExistingDwarf, new Position(5,5));  // It can be used in further commands, even if it does not exist yet

// Playing everything back
<a data-footnote-ref href="#user-content-fn-3">commandBuffer.Playback(world, dispose: true);</a>
</code></pre>

{% hint style="info" %}
Actions on entities can therefore be postponed and executed at a later time. This is sometimes more effective than executing them directly, all actions are thread-safe from the`CommandBuffer` and can also be executed in `ParallelQuery`s.
{% endhint %}

Every thread records into its very own list of commands, so there are no locks and recording is fast. If you only ever record from a single thread, you can make it even a little faster with `new CommandBuffer(threadSafe: false)`.

## Playback

The `Playback` should only happen on one thread, while no other thread is still recording. It then applies the commands in phases:

1. All buffered entities are created.
2. For every entity, the `Add`, `Set` and `Remove` commands that one thread recorded for it are applied together as **one** structural change. The entity moves only once, no matter how many components you added or removed.
3. All `Destroy` commands are executed last, so the other commands can still target these entities.

{% hint style="info" %}
A component that is added and removed again in the same `CommandBuffer` simply does nothing, the entity stays as it was. If [`EVENTS`](events.md) are enabled, the usual events are raised during playback.
{% endhint %}

{% hint style="warning" %}
As always, Arch trusts you. If an entity no longer exists when the commands are played back, nobody stops you from changing it anyway.
{% endhint %}

The `CommandBuffer` is `IDisposable`. Call `Dispose` once you do not need it anymore to give its memory back.

And now we can record changes and play them back at any time, that's cool, isn't it?

[^1]: Do not add the components immediately, but at a later time.

[^2]: Not only can changes be postponed, but entire [`entities`](../entity.md) can also be created and edited at a later date.

[^3]: Transfers the changes into the [**world**](../world.md). Executes the changes. If \`disposal\` is false, we can playback the same changes multiple times without rerecording them.
