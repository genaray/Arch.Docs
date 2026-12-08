---
description: Understand Arch ECS worlds, entities, components, queries and systems, and how archetypes and chunks store their data.
---

# ECS concepts

An **Entity Component System (ECS)** separates data from the code that processes it. Compose objects from components instead of building an inheritance hierarchy. Arch groups entities by their component types so queries can process matching data efficiently.

## ECS in a nutshell

| Concept | Meaning in Arch | Example |
| --- | --- | --- |
| World | Owns entities and their component storage | A game session or simulation |
| Entity | A small handle identifying an object | A player or projectile |
| Component | Data attached to an entity | `Position`, `Velocity`, `Health` |
| Query | Selects entities by component types | All entities with `Position` and `Velocity` |
| System | Application logic that processes components | Move matching entities each update |

Components can be structs or classes; they do not need a component interface or base class. Queries can require, exclude or match any of several component types. See the [Quickstart](../getting-started.md) for a runnable example.

## How Arch stores data

An **archetype** groups entities with exactly the same component types. Its **chunks** store dense arrays of entities and component data. Adding or removing a component moves an entity to the matching archetype; changing an existing component value does not.

Chunks let component storage grow in steps instead of resizing one large component array for an entire archetype. They are also the units of work for parallel queries. Read [Archetypes and chunks](archetypes-and-chunks.md) for the layout and memory trade-offs.

## Arch's promise

* **Performance:** top-tier queries, fast entity creation and bulk operations. See the [C# ECS comparison](../misc/comparison.md) for measured results.
* **A small core:** use worlds, entities and queries directly. Add higher-level tools when your application needs them.
* **Explicit behavior:** control when queries run, structural changes happen and unused chunks are released.
* **Extensibility:** [Arch.Extended](../extensions/page-3/README.md) adds systems, persistence, relationships, source generators and an inspector.

Arch 3.2.0 checks for missing components in generic `Get<T>` and `Set<T>` calls. Entity lifetime, reference validity and query mutation still have rules; see [Safety and component access](safety.md).

## Additional features

| Task | Guide |
| --- | --- |
| Create, update and destroy entities | [Entities and components](entity.md) |
| Choose a query API | [Query techniques](optimizations/query-techniques.md) |
| Change many entities in one operation | [Batch and bulk operations](optimizations/batch-and-bulk.md) |
| Process chunks on multiple threads | [Multithreading](optimizations/multithreading.md) |
| Defer changes until after iteration | [CommandBuffer](utilities/commandbuffer.md) |
| Work with component types known at runtime | [Non-generic API](utilities/non-generic-api.md) |
| Use the world API without entity convenience methods | [PURE_ECS](optimizations/pure_ecs.md) |

Continue with [World](world.md) or go directly to [Queries](query.md).
