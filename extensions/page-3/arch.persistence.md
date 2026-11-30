---
description: Arch.Persistence, a fast persistence framework that supports JSON & Binary.
---

# Arch.Persistence

With this package you can easily convert your worlds and entities to **JSON** and **binary** and back. This is useful for **save files**, **databases** or **networking**, for example.&#x20;

{% hint style="info" %}
`Arch.Persistence` 3.0.0 builds on Arch 3.0.0 and targets .NetStandard 2.1, .Net 6 and .Net 8. It was rewritten: it is much faster, restored entities are alive, and a save loads in a fresh process. The price is a new file format, **files saved with older versions can not be read** and the error says so.
{% endhint %}

Both serializers support (de)serialization with bytes and streams. The binary one also supports `IBufferWriter<byte>` for streaming purposes, so does the JSON one for convenience.

```csharp
var serializer = new ArchBinarySerializer();         // or new ArchJsonSerializer()

using (var file = File.Create("save.arch"))
{
    serializer.Serialize(file, world);               // also to a byte[] or an IBufferWriter<byte>
}

using var stream = File.OpenRead("save.arch");
var loaded = serializer.Deserialize(stream);         // a new world with all entities in it
```

## Binary or JSON?

Both do the same, they only differ in what they are good for:

|                 | Binary                             | JSON                                           |
|-----------------|------------------------------------|------------------------------------------------|
| **Good for**    | Save files, networking, big worlds | Tests, tools, debugging, data that people read |
| **Speed**       | A million entities in about 50 ms  | Several times slower                           |
| **Size**        | Compact                            | Larger                                         |
| **Allocations** | A few kilobytes when saving        | Allocates                                      |

## What you get

* **Alive entities.** Ids and versions of all entities are saved, and so are the ids that are free again. `World.IsAlive` works for the loaded entities, destroyed entities stay dead, and an `Entity` you saved somewhere, for example in a component, still points at the same entity afterwards.
* **Components by name.** Component types are saved by their name, never by the id Arch gave them, since that depends on the order your program used them in. So a save loads in a new process, before or after other components were registered. If a type is missing, or its size changed, you get a `PersistenceException` that names it.
* **Fast.** Components without references are written and read as the block of memory they are. A million entities with two components take about 50 ms to save and 80 to 120 ms to load.
* **Few allocations.** Saving to a `Stream` or an `IBufferWriter<byte>` allocates a few kilobytes, no matter how many entities the world has. Loading allocates the new world and nothing beyond it. Components with references, for example `string`, are written one by one through MessagePack.
* **Damaged data is reported.** Cut off, damaged or newer data throws a `PersistenceException`, it neither crashes nor uses up your memory.
* **Thread-safe.** A serializer holds no state of the data it works on, use one from several threads.

## Binary

Binary is fast and efficient. However, not human readable. For certain purposes, it is nevertheless perfect.

```csharp
// Initialize the Serializer, and inject custom ones to handle classes or structs in a specific way.
var serializer = new ArchBinarySerializer(new SpriteSerializer{GraphicsDevice = GraphicsDevice}, ...);

var worldBytes = serializer.Serialize(_world);   // Serialize your world to a byte[]
_world = serializer.Deserialize(worldBytes);     // Deserialize it from a byte[].

var entityBytes = serializer.Serialize(_world, someEntity);  // Serialize single Entity to byte[].
var copy = serializer.Deserialize(_world, entityBytes);      // Entity is being deserialized to the given world, with a new id. 

// Example Custom Serializer for Sprites
public class SpriteSerializer : IMessagePackFormatter<Sprite>
{
    public void Serialize(ref MessagePackWriter writer, Sprite value, MessagePackSerializerOptions options)
    {
        // Your logic
    }

    public Sprite Deserialize(ref MessagePackReader reader, MessagePackSerializerOptions options)
    {
        // Your logic
    }
}
```

Since the package uses MessagePack under the hood, you can easily extend it at any time. For an insight into how to create custom serializers, check out the [project](https://github.com/MessagePack-CSharp/MessagePack-CSharp)!

{% hint style="info" %}
A formatter you pass is used for **every** component of its type. Also for components without references, which would otherwise be copied as memory, so you can save them in a smaller or more stable form.
{% endhint %}

## JSON

JSON is the ultimate data exchange format. If you don't know it, you should really catch up. It is meant for data that people read, for example for tests, tools and debugging. It is several times slower and larger than binary, and it allocates. Take a look at the [git-example project](https://github.com/genaray/Arch.Extended/blob/master/Arch.Extended.Sample/Game.cs) or check out the example!

```csharp
// Initialize the Serializer, and inject custom ones to handle classes or structs in a specific way.
var serializer = new ArchJsonSerializer(new SpriteSerializer{GraphicsDevice = GraphicsDevice}, ...);

var worldJson = serializer.ToJson(_world);   // Serialize your world to a json-string
_world = serializer.FromJson(worldJson);     // Deserialize it from a json-string.

var entityJson = serializer.ToJson(_world, someEntity);  // Serialize single Entity to json.
serializer.FromJson(_world, entityJson);                 // Entity is being deserialized to the given world. 

// Example Custom Serializer for Sprites
public class SpriteSerializer : IJsonFormatter<Sprite>
{
    public void Serialize(ref JsonWriter writer, Sprite value, IJsonFormatterResolver formatterResolver)
    {
        // Your logic
    }

    public Sprite Deserialize(ref JsonReader reader, IJsonFormatterResolver formatterResolver)
    {
        // Your logic
    }
}
```

{% hint style="info" %}
One class can implement both formatter interfaces, as the `SpriteSerializer` of the sample does, and be given to both serializers.
{% endhint %}

## Renamed components

You renamed a component, or moved it to another namespace or assembly, and old saves refer to its old name? Tell the serializer where it went:

```csharp
var serializer = new ArchBinarySerializer(new PersistenceOptions
{
    // Gets the full name of the type as it was saved and the name of its assembly
    ResolveType = (typeName, assemblyName) => typeName == "Game.Position" ? typeof(Transform) : null
});
```

Return `null` for everything else, the serializer looks for the type itself then. The size of a component is saved as well. A component that grew or shrank since can not be read with its old layout, you get an exception that names it.

## Limitations

{% hint style="warning" %}
* Single Entity serialization does not support cyclic references and requires custom handling.
* World serialization can handle cyclic entity references.
* Can not handle cross-world references since those are literally unresolvable.
* Components without references are copied as memory. The size is checked, but a struct whose fields were reordered without changing its size reads wrong values. Do not load binary data into a build whose components changed their layout.
* Binary data is little endian.
{% endhint %}

## Networking

Persistence is a good fit for sending a **state once**: a client that joins a running game, a reconnect, or the start of a replay. Both sides must run the same build of the components. It is **not** meant for replicating a game every tick, it always writes the whole world, has no deltas and a single entity is boxed on its way. Use a networking library with snapshots for that.

Data that comes from strangers needs one more step. The names in the data decide which types are created and handed to the formatters, so make that list yours:

```csharp
var serializer = new ArchBinarySerializer(new PersistenceOptions
{
    OnlyResolvedTypes = true,       // Every type that ResolveType does not return is unknown
    ResolveType = (typeName, _) => typeName switch
    {
        "Game.Position" => typeof(Position),
        "Game.Health" => typeof(Health),
        _ => null
    }
});
```
