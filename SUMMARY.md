# Table of contents

* [Arch - High-performance C# ECS](README.md "Why Arch as your C# ECS?")

## Getting started

* [Quickstart: Arch ECS in C#](getting-started.md "Quickstart")
* [ECS concepts](documentation/concepts.md)
* [C# ECS comparison: Arch, Friflo, Frent and more](misc/comparison.md "C# ECS comparison")
* [Arch ECS benchmarks](misc/benchmarks.md "Benchmarks")
* [FAQ](misc/faq.md)

## Core API

* [World](documentation/world.md)
* [Entities and components](documentation/entity.md)
* [Queries](documentation/query.md)
* [Archetypes and chunks](documentation/archetypes-and-chunks.md)
* [Safety and component access](documentation/safety.md)
* [Changes during queries](examples-and-guidelines/page-2.md)
* [Structural changes](examples-and-guidelines/structural-changes.md)

## Performance

* [Performance guide](documentation/optimizations/README.md)
  * [Query techniques](documentation/optimizations/query-techniques.md)
  * [Passing data to queries](documentation/optimizations/pass-on-data.md)
  * [Batch and bulk operations](documentation/optimizations/batch-and-bulk.md)
  * [PURE\_ECS](documentation/optimizations/pure_ecs.md)
  * [Multithreading](documentation/optimizations/multithreading.md)
  * [Job scheduler](documentation/optimizations/jobscheduler.md)
  * [EntityData](documentation/optimizations/entitydata.md)

## Utilities

* [Utilities overview](documentation/utilities/README.md)
  * [Component registration](documentation/utilities/component-registration.md)
  * [Non-generic API](documentation/utilities/non-generic-api.md)
  * [EntityReference](documentation/utilities/entityreference.md)
  * [CommandBuffer](documentation/utilities/commandbuffer.md)
  * [Events](documentation/utilities/events.md)
  * [Dangerous extensions](documentation/utilities/dangerous-extensions.md)

## Extensions

* [Arch.Extended](extensions/page-3/README.md)
  * [Arch.System](extensions/page-3/arch.system.md)
    * [Parallel systems](extensions/page-3/arch.system.parallel.md)
  * [Arch.System.SourceGenerator](extensions/page-3/arch.system.sourcegenerator.md)
  * [Arch.EventBus](extensions/page-3/arch.eventbus.md)
  * [Arch.AOT.SourceGenerator](extensions/page-3/arch.aot.sourcegenerator.md)
  * [Arch.LowLevel](extensions/page-3/arch.lowlevel.md)
  * [Arch.Persistence](extensions/page-3/arch.persistence.md)
  * [Arch.Relationships](extensions/page-3/arch.relationships.md)
  * [Arch.Extended.Inspector](extensions/page-3/arch.extended.inspector.md)
* [Arch.JobScheduler](extensions/arch.jobscheduler.md)

## Examples and engine integration

* [Platforms and compatibility](platforms.md)
* [Using Arch ECS with Unity](unity.md "Unity")
* [Example projects](examples-and-guidelines/arch.samples.md)

## Projects using Arch

* [Projects using Arch ECS](projects-using-arch/README.md "Overview")
  * [Cubetory](projects-using-arch/cubetory.md)
  * [Trailblazers](projects-using-arch/skylandkingdoms.md)
  * [Hivetide](projects-using-arch/ss14.md)
  * [Orbital Parcel Recovery](projects-using-arch/orbital-parcel-recovery.md)
  * [Thrive](projects-using-arch/thrive.md)
  * [EquilibriumEngine-CSharp](projects-using-arch/equilibriumengine-csharp.md)
  * [Rougelite-Survivor](projects-using-arch/rougelite-survivor.md)

## Project

* [Roadmap](misc/page-4.md)
