# Service and DTO Patterns

This file explains the likely service-layer design pattern used by OneStream.

## Important note

This file is based on controller names, visible DTO namespaces, service classes, and supporting host classes.

# 1. Main conclusion

OneStream appears to use a structured service pattern like:

1. controller receives request
2. request DTO carries inputs
3. service/domain logic executes
4. shared domain objects and/or response structures are returned

# 2. Confirmed evidence

Examples include:
- controller families in `OneStreamWcfService`
- DTO namespaces such as `CubeServiceDto`
- service classes like `CubeService`

This is strong evidence of an application/service layer rather than a purely internal-only DLL set.

# 3. Likely pattern by example

## Cube example
- controller/service request
- DTO with request parameters
- service class executes cube-related action
- shared domain objects like `Cube` / `CubeInfo` participate

## Journals/forms/stage example
- controller receives request DTO
- closure/action methods indicate a domain operation
- service/engine/shared logic likely performs the real work

# 4. Practical answering rules

When the user asks:
- what service handles X
- what DTOs are involved
- how the web/service side maps to domain logic

the skill should:
- start with `service-layer-map.md`
- then look for matching DTO/service classes
- then relate them back to shared domain objects and engine layers

# 5. Best concise summary

A good short explanation is:

OneStream appears to follow a structured service-layer pattern built around controllers, request DTOs, service/support classes, and shared domain objects. This makes the service layer a good source for understanding exposed capabilities, even when the deeper engine implementation is elsewhere.