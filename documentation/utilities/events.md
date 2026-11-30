---
description: Events, so that arch notifies you of everything that happens.
---

# Events

**With events, you get to know about all important entity actions and can react accordingly!** This is exactly what the `EVENTS` flag is for, which you can set in Arch to enable all hooks. However, you have to modify the source code for this, it's best to take a look at the chapter on [`PURE_ECS`](../optimizations/pure_ecs.md)!

## Example

There is not much to say. As soon as the `EVENTS` flag has been set, we can get started straight away and hook into all the important methods.

```csharp
world.SubscribeEntityCreated((in Entity entity) => {});    // Listen for entity creation events
world.SubscribeEntityDestroyed((in Entity entity) => {});  // Listen for entity destruction events

world.SubscribeComponentAdded((in Entity entity, ref Position _) => {});    // Listen for newly added components
world.SubscribeComponentSet((in Entity entity, ref Position _) => {});      // Listen for newly set components
world.SubscribeComponentRemoved((in Entity entity, ref Position _) => {});  // Listen for newly removed components
```

{% hint style="info" %}
These methods are called directly after the respective operation, so there is no delay. They are almost direct method calls, i.e. very fast and efficient.
{% endhint %}

{% hint style="warning" %}
Without the `EVENTS` flag the `Subscribe...` methods still exist, but they do nothing. Your handlers are simply never called. The Arch project already comes with the build configurations `Debug-Events` and `Release-Events` which set the flag, for example `dotnet build -c Release-Events`.
{% endhint %}

Operations that are recorded in a [`CommandBuffer`](commandbuffer.md) trigger the events as well, once they are played back.

And now we know what's happening, we're finally complete control freaks!

{% hint style="success" %}
There is now also a nuget that saves you this manual work: [https://www.nuget.org/packages/Arch-Events/](https://www.nuget.org/packages/Arch-Events/)
{% endhint %}

