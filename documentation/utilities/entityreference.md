---
description: EntityReference, keep entities apart.
hidden: true
---

# EntityReference

You already know what an [`Entity`](../entity.md)  is. However, one thing has not yet been mentioned: the **ID** of an entity **can** **reappear** from time to time. This is called **recycling**, if an [`Entity`](../entity.md) with the ID of ‘25’ is destroyed, one of the next entities will receive its ID. An ID will never appear more than once at the same time, but it can appear more often over time.

So it is possible that you have saved an [`Entity`](../entity.md) struct somewhere that **originally** refers to a **dwarf**... This is destroyed, you don't realise it and the next time you access it, it's **suddenly** an **elf**.

To prevent this, every `Entity` carries a `Version` besides its ID. It increases each time an ID is recycled, so an old `Entity` struct never matches the new one. Older versions of Arch had a separate `EntityReference` for this, which is gone. The `Entity` itself does the job now.

<pre class="language-csharp"><code class="lang-csharp">var entity = world.Create&#x3C;Dwarf, Position, Velocity>();

// Checks if the entity is still the same as before by comparing the version and its id
if(<a data-footnote-ref href="#user-content-fn-1">entity.IsAlive()</a>) {
    Console.WriteLine(entity);
}     
</code></pre>

{% hint style="info" %}
If the `Entity` is destroyed, `Entity.IsAlive()` will return false. Even if the ID of the [`Entity`](../entity.md) has been recycled. **It therefore ensures that we only work with the very same** [**`Entity`**](../entity.md)**.** With [`PURE_ECS`](../optimizations/pure_ecs.md) you ask the [`World`](../world.md) instead: `world.IsAlive(entity)`.
{% endhint %}

And now you can safely and easily handle references to other entities, great, right?

[^1]: Compares the version of the `Entity` with the version the [`World`](../world.md) has stored for its ID. The [`World`](../world.md) also features such a method: `world.IsAlive(entity)`.&#x20;
