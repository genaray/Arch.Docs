---
description: Arch ECS target frameworks and integration options for .NET, Unity, Godot, MonoGame, Stride and AOT.
---

# Platforms and compatibility

Arch is an engine-independent C# ECS. The core project targets **.NET Standard 2.1, .NET 6, .NET 8 and .NET 10**. Use the package asset compatible with your application's runtime.

## Choose an integration

| Environment | Starting point | Notes |
| --- | --- | --- |
| .NET console application or service | [Quickstart](getting-started.md) | Install the `Arch` NuGet package and own the world's update loop |
| Unity | [Unity installation guide](unity.md) | Use compatible assemblies and include the package's dependencies |
| Godot with C# support | [Quickstart](getting-started.md) and the [integration guides](https://github.com/genaray/Arch/wiki/Integration-Guides) | Create the world during initialization, run systems from your update loop and dispose it on shutdown |
| MonoGame | [Arch.Samples](examples-and-guidelines/arch.samples.md) | A sample application demonstrating ECS processing |
| Stride | [Community integration](https://github.com/Doprez/stride-arch-ecs) | An example with entity and system inspection |
| Native AOT or Unity IL2CPP | [Component registration](documentation/utilities/component-registration.md) and [AOT source generator](extensions/page-3/arch.aot.sourcegenerator.md) | Register component types as needed and validate the actual target build |

The engine integrations and tools linked here may be maintained separately from Arch. Check their supported Arch and engine versions before updating dependencies.

## Package and source integration

Prefer the NuGet package or compatible prebuilt assemblies. Copying source into an engine project can require adapting language features or build settings to that engine's C# toolchain.

Use **Arch 3.2.0** for the [Quickstart](getting-started.md) and version-specific examples in these docs. The [benchmark comparison](misc/comparison.md) identifies its own measured versions; its archived results should not be read as a new run for every release.

## AOT setup

A compatible target framework alone does not guarantee that every generic API combination is available in an AOT build. Follow the [registration guide](documentation/utilities/component-registration.md), include the generated registration code where applicable, and test the build on your target platform.

## Optional engine tools

* [Arch.Unity](https://github.com/AnnulusGames/Arch.Unity): community Unity integration.
* [Godot entity debugger](https://github.com/RoadTurtleGames/ArchGodotEntityDebugger): inspect Arch entities in Godot.
* [Arch.Extended.Inspector](extensions/page-3/arch.extended.inspector.md): inspect worlds, entities, systems and timings.
