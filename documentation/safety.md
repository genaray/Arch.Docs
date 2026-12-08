---
description: Arch 3.2.0 component checks, entity lifetimes, reference validity, structural changes and parallel-query rules.
---

# Safety and component access

Arch gives you direct access to component data. **Arch 3.2.0 throws when generic `Get<T>` or `Set<T>` accesses a missing component**, in both Debug and Release builds. These checks cover component presence; entity lifetime, references and concurrent access still need to be handled correctly.

## Choose the right component API

The following methods assume a live entity in a live world:

| Requirement | API | Behavior |
| --- | --- | --- |
| Read or modify a required component | `Get<T>()` | Returns a reference; throws `IndexOutOfRangeException` if missing |
| Replace a required component value | `Set<T>(value)` | Replaces it; throws `IndexOutOfRangeException` if missing |
| Read an optional component | `TryGet<T>(out component)` | Returns `false` if missing; copies struct components |
| Modify an optional component | `TryGetRef<T>(out exists)` | Check `exists` before dereferencing |
| Get or add a component | `AddOrGet<T>()` | Adds it if missing; can cause a structural change |

These exception guarantees describe **generic** access, including generic calls through `World`, `EntityData` and `Chunk`. For the [non-generic API](utilities/non-generic-api.md), use `Has` or `TryGet` when presence is uncertain instead of relying on a particular exception.

Earlier versions used unchecked generic component access in Release builds. Read behavior notes for the Arch version your application actually uses.

## Keep entity handles valid

Store the complete `Entity`, not just its `Id`. IDs can be reused; the entity version distinguishes successive lifetimes. Before accessing a stored handle, check `IsAlive()` while its owning world is still alive.

`TryGet` and `TryGetRef` check component presence. They do **not** validate the entity's lifetime. A successful lifetime check is also not a lock against another thread destroying the entity.

## Keep references short-lived

Adding or removing components can move entities to other archetypes or chunks. Destruction, growth and trimming can also change storage. Obtain component references again after structural changes; do not cache a `ref`, component span or internal row across them.

[Structural queries](../examples-and-guidelines/structural-changes.md#structural-changes-while-querying) provide specific carry-over behavior for their `ref` parameters. Follow that guide's restrictions rather than applying the same assumptions to ordinary queries.

## Choose the right query

| Work | Approach |
| --- | --- |
| Read or modify existing component values | `Query` or `InlineQuery` |
| Create, destroy, add or remove immediately during iteration | A structural query, available in Arch 3.2.0 |
| Request structural changes from a parallel query | Record in a `CommandBuffer`; play back after all query work has finished |

Use `Has<T>()` before `Add<T>()` or `Remove<T>()` when the expected component state is uncertain. Bounds checks on component access do not make structural changes inside an ordinary query safe.

See [Changes during queries](../examples-and-guidelines/page-2.md) for examples.

## Parallel queries and internals

Parallel queries divide chunk processing among workers. Your callback must still avoid data races on shared application state and objects referenced by components. Do not change the world's structure concurrently with ordinary query execution.

[Dangerous extensions](utilities/dangerous-extensions.md) expose internal storage for tooling and specialized integrations. They require understanding Arch's storage invariants and are not needed for normal component access.
