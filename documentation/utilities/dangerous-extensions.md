---
description: When to use Arch ECS dangerous extensions and which storage invariants specialized tools must preserve.
---

# Dangerous extensions

Dangerous extensions expose internal world, archetype, chunk and entity storage. They are intended for specialized tools and integrations, such as persistence implementations.

Normal gameplay code should use the [world](../world.md), [entity](../entity.md) and [query](../query.md) APIs. They do not require dangerous extensions.

## Before accessing internals

* Use only live worlds and entities.
* Treat internal arrays, row indices and references as temporary. Structural changes can invalidate them.
* Do not mutate storage while an ordinary or parallel query is using it.
* Preserve the relationships between entity metadata, archetypes, chunks and component arrays.

These APIs do not provide a general safety guarantee for arbitrary internal mutations. Test tooling against the exact Arch version it integrates with.

See [Safety and component access](../safety.md) for the public API's guarantees, and the [dangerous extension source](https://github.com/genaray/Arch/tree/master/src/Arch/Core/Extensions/Dangerous) for the available methods.
