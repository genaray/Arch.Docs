---
description: Arch ECS utilities for deferred changes, runtime component types, AOT registration, entity references and events.
---

# Utilities

Use these APIs when your application needs deferred changes, runtime component discovery or tooling around the core world and query API.

| Requirement | Guide |
| --- | --- |
| Record changes and apply them after a query | [CommandBuffer](commandbuffer.md) |
| Register component types explicitly, including for AOT | [Component registration](component-registration.md) |
| Access components using runtime types | [Non-generic API](non-generic-api.md) |
| Work with entity references in tooling | [EntityReference](entityreference.md) |
| Enable built-in entity and component events | [Events](events.md) |
| Access internal storage for specialized tools | [Dangerous extensions](dangerous-extensions.md) |

For systems, persistence, relationships, source generators and an inspector, see [Arch.Extended](../../extensions/page-3/README.md). Read [Safety and component access](../safety.md) before keeping references to internal data.
