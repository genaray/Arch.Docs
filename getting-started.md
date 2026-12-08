---
description: Install Arch ECS and run your first C# example with entities, components and a movement query.
---

# Quickstart: Arch ECS in C#

Create a world, attach components to an entity and update those components with a query. This guide uses **Arch 3.2.0** and a .NET 8 console project.

## 1. Create a project

With the .NET 8 SDK installed, run:

```sh
dotnet new console --name ArchDemo --framework net8.0
cd ArchDemo
dotnet add package Arch --version 3.2.0
```

For engine projects, see [platforms and engine integration](platforms.md).

## 2. Update an entity

Replace `Program.cs` with the following code:

```csharp
using System;
using Arch.Core;

// Create a world and an entity with position and velocity.
using var world = World.Create();
var player = world.Create(new Position(0, 0), new Velocity(1, 1));

// Move all entities that have both components.
var query = new QueryDescription().WithAll<Position, Velocity>();
world.Query(in query, (Entity entity, ref Position pos, ref Velocity vel) =>
{
    pos.X += vel.Dx;
    pos.Y += vel.Dy;
    Console.WriteLine($"Moved player: {entity.Id}");
});

// Component declarations follow the top-level statements.
public record struct Position(float X, float Y);
public record struct Velocity(float Dx, float Dy);
```

Run the project:

```sh
dotnet run
```

The query runs once for the player, changes its position to `(1, 1)` and prints its entity ID. In a game, keep the world and query description and execute the query each update. The `using` declaration disposes the world when the application exits.

## 3. Access a component directly

To use convenience methods on an `Entity`, add this namespace at the top of `Program.cs`:

```csharp
using Arch.Core.Extensions;
```

Insert this code after the query and before the component declarations:

```csharp
ref var position = ref player.Get<Position>();
position.X = 10;

if (player.TryGet<Velocity>(out var velocity))
{
    Console.WriteLine($"Velocity: {velocity.Dx}, {velocity.Dy}");
}
```

`Get<T>()` returns a reference, so changes update the stored component. `TryGet<T>()` returns a value; struct components are copied. For an optional component you want to modify, use [`TryGetRef<T>()`](documentation/entity.md#component-access).

## Where to go next

* [Entities and components](documentation/entity.md): create, update and destroy entities.
* [Queries](documentation/query.md): combine filters and reuse queries.
* [Changes during queries](examples-and-guidelines/page-2.md): use structural queries or command buffers.
* [Safety and component access](documentation/safety.md): component checks and reference lifetimes.
* [Arch.System](extensions/page-3/arch.system.md): organize update logic into systems.
* [C# ECS comparison](misc/comparison.md): see where Arch leads and which trade-offs matter.
