---
description: Optional Arch ECS packages for systems, source generation, events, persistence, relationships, low-level utilities and inspection.
---

# Arch.Extended

[Arch.Extended](https://github.com/genaray/Arch.Extended) adds tools around Arch's core storage and query API. Choose the packages your application needs; basic entity creation and queries work without them.

| Package | Use it to… |
| --- | --- |
| [Arch.System](arch.system.md) | Organize queries into systems, order updates and run fixed or parallel groups |
| [Arch.System.SourceGenerator](arch.system.sourcegenerator.md) | Generate query code from annotated methods |
| [Arch.EventBus](arch.eventbus.md) | Publish and handle application events |
| [Arch.AOT.SourceGenerator](arch.aot.sourcegenerator.md) | Generate component registration for AOT builds |
| [Arch.LowLevel](arch.lowlevel.md) | Use low-level collections and utilities |
| [Arch.Persistence](arch.persistence.md) | Serialize and restore world data |
| [Arch.Relationships](arch.relationships.md) | Represent relationships between entities |
| [Arch.Extended.Inspector](arch.extended.inspector.md) | Inspect entities, memory, systems and timings |

Start with [Arch.System](arch.system.md) if you want to structure the update logic from the [Quickstart](../../getting-started.md). Check each package's compatibility and setup before adding it.

Built-in entity and component events are a separate core build option; see [Events](../../documentation/utilities/events.md). They are distinct from Arch.EventBus.
