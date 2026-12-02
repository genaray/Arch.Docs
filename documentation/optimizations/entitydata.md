---
description: EntityData, a way to access meta data of entities directly.
---

# EntityData

With EntityData there is now also a way to access the metadata of entities directly. This saves repeated lookups and allows you to optimize your code.

## Example

```csharp
var entity = world.Create(new Dwarf(), new Pickaxe());
ref var data = ref world.GetEntityData(entity);
var archetypes = world.Archetypes;

// Less lookups, faster then doing it the traditional way 
ref var pickaxe = ref data.Get<Pickaxe>(archetypes);
pickaxe.HP = 100;
data.Set(archetypes, new Pickaxe());

// Access archetype, chunk & entity
var archetype = data.GetArchetype(archetypes);
ref var chunk = ref data.GetChunk(archetypes);
var sameEntity = data.GetEntity(archetypes);
```

{% hint style="info" %}
EntityData does not store its [`archetype`](../archetypes-and-chunks.md#archetype), only its id. This keeps the data of all entities small and free of references, which makes structural changes and accessing many entities faster. The methods that need the archetype therefore take the `world.Archetypes`, with which the id is resolved.
{% endhint %}

## Access many components

Every `Get` and `Set` resolves the archetype again. If you access several components of the same entity, you can resolve the [`chunk`](../archetypes-and-chunks.md#chunk) once and reuse it.

```csharp
ref var data = ref world.GetEntityData(entity);
ref var chunk = ref data.GetChunk(world.Archetypes);
var index = data.Slot.Index;

ref var pickaxe = ref chunk.Get<Pickaxe>(index);
ref var position = ref chunk.Get<Position>(index);
```

{% hint style="success" %}
Reading and writing two components of an entity is up to 27% faster with `data.Get` than with `world.Get` for every access, and up to 38% faster when the chunk is resolved once.
{% endhint %}

{% hint style="warning" %}
This means that only **Get** and **Set** operations can be executed, **no Add and Remove**!
{% endhint %}
