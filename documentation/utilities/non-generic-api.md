---
description: Non-generic API, so that you can also work easily with types.
---

# Non-generic API

Sometimes we **don't know** the **types** and **generics** at runtime... For example, if we do a lot of dynamic programming such as saving/loading or similar cases. Sometimes we simply cannot express everything using generics, but are forced to fall back on types. And that's where this chapter comes in!

So far, you have only learned about the generic API, which is primarily used in all examples. However, for EVERY single generic method there is also a counterpart that is not generic. This variant uses `ComponentType` and `Signature`.

## The backbone

Generic values are always known at compile time. To make these available at runtime, there is first of all `ComponentType`. This abstracts a component, i.e. expresses the **component** and its **metadata**.

<pre class="language-csharp"><code class="lang-csharp"><a data-footnote-ref href="#user-content-fn-1">var componentType = Component&#x3C;Dwarf>.ComponentType;  </a>   
Console.WriteLine(componentType);  // See what meta-data exists
</code></pre>

{% hint style="info" %}
This compile-time-static method registers the component and returns its meta data. This happens under the hood.
{% endhint %}

```csharp
var componentType = Component.GetComponentType(typeof(Dwarf));
var sameComponentType = (ComponentType)typeof(Dwarf);
```

{% hint style="info" %}
However, it is slower than the generic variant. If the component is not registered yet, it is registered on the fly.
{% endhint %}

And we have already received the `ComponentType` without knowing it at runtime. Practical, isn't it? Well, we're almost there, but there's one more important thing.

## Signature

You now know what a `ComponentType` is. What is a `Signature`? In the end, a `Signature` is just a collection of `ComponentTypes`. It is used in different areas, for example to specify the structure of an [`Entity`](../entity.md) without generics.

```csharp
var signature = new Signature(typeof(Dwarf), typeof(Position), typeof(Velocity));
var dwarf = world.Create(signature);
```

{% hint style="info" %}
The generic alternative to this is `Component<Dwarf, Position, Velocity>.Signature`, which is used in many places under the hood.
{% endhint %}

A `Signature` is therefore used in many different places. Among other things, it is also used to define queries.

```csharp
var queryDesc = new QueryDescription(
    all: new Signature(typeof(Dwarf), typeof(Velocity), typeof(Position)),
    any: Signature.Null,
    none: Signature.Null
);
world.Query(in queryDesc, entity => {});
```

It's as easy as this. Now you should know roughly what a `Signature` is good for, shouldn't you?

## Example

You should have the basics down now, right? Otherwise there are many other cases where the non-generic API is used.

```csharp
// Create our beloved dwarf
var signature = new Signature(typeof(Dwarf), typeof(Position), typeof(Velocity));
var dwarf = world.Create(signature);

// Telepor the dwarf, the component comes boxed as an object
var position = (Position)dwarf.Get(typeof(Position));

position.X++;
position.Y++;

// Force him to move on its own
dwarf.Set((object)position);

// Give the dwarf a pickaxe and make him sad by taking it away
if(!dwarf.Has(typeof(Pickaxe))) dwarf.Add((object)new Pickaxe());
world.Remove(dwarf, typeof(Pickaxe));
```

## Optional components

For a component selected at runtime, use `TryGet` when its presence is uncertain:

```csharp
if (dwarf.TryGet(typeof(Position), out var component))
{
    var position = (Position)component!;
    position.X++;
    dwarf.Set((object)position);
}
```

The returned struct component is boxed: changing the unboxed value does not update the entity until you call `Set`. Check `Has(type)` before setting a component whose presence is uncertain.

The generic `Get<T>` exception behavior in Arch 3.2.0 does not apply to every non-generic access path. Do not rely on `Get(type)` or `Set` throwing a particular exception for a missing component; use `Has` or `TryGet` instead.

[^1]: It is also possible to obtain the `ComponentType`s of several `Types` at the same time, as a `Signature`: `Component<Dwarf, Pickaxe>.Signature;`
