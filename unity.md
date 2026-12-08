---
description: Install Arch ECS in Unity with NuGetForUnity, compatible DLLs or Arch.Unity, and prepare component registration for IL2CPP.
---

# Using Arch ECS with Unity

Arch's .NET Standard 2.1 assemblies can be used in compatible Unity projects. Choose one installation method and keep Arch and its dependencies on compatible versions.

## NuGetForUnity

[NuGetForUnity](https://github.com/GlitchEnzo/NuGetForUnity) installs NuGet packages into a Unity project and resolves their dependencies. Install the `Arch` package at the release you intend to use; these docs use **3.2.0**.

Add [Arch.Extended](extensions/page-3/README.md) packages only for features you need, such as systems or source generators.

## DLLs

Alternatively, use compatible prebuilt assemblies from [Arch releases](https://github.com/genaray/Arch/releases) or [build artifacts](https://github.com/genaray/Arch/actions).

Place the assemblies in your Unity project's `Assets/Plugins` folder. Include **all transitive dependencies for the chosen release**, not only `Arch.dll`. Use the .NET Standard 2.1 assets and avoid mixing dependencies from different releases.

## Arch.Unity

[Arch.Unity](https://github.com/AnnulusGames/Arch.Unity) is a community integration with additional Unity-specific features. Follow its installation guide and check the Arch and Unity versions it supports.

## Sources

Source integration is also possible, but Arch's source can use a newer C# toolchain than your Unity version supports. Prefer packaged assemblies unless you intend to maintain the required source and build adaptations.

## World lifetime and updates

Create a `World` when your scene or simulation starts, keep it across updates and dispose it when the owner shuts down. Run your queries or systems from Unity's update loop.

The [Quickstart](getting-started.md) demonstrates the core API. [Arch.System](extensions/page-3/arch.system.md) organizes logic into reusable systems.

## IL2CPP and AOT

For IL2CPP builds, follow [component registration](documentation/utilities/component-registration.md) and the [AOT source generator guide](extensions/page-3/arch.aot.sourcegenerator.md) where needed. Test a player build with your component and query types; successful execution in the Editor does not validate the AOT build.
