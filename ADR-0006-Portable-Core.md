# ADR 0006 — Portable core boundaries

**Status:** Accepted.

## Decision

The iPod data and synchronization core must not depend on Apple-only frameworks. System-specific behavior is provided by platform services, while shared formats and rules remain in the common Swift modules.

## Rationale

The same iPod data must be interpreted consistently by the application and command-line tools. Keeping system APIs at the boundary also makes shared logic easier to test.

## Consequences

- iPod database serialization and shared models remain platform-neutral.
- Media and device APIs are provided through explicit interfaces.
- Native acceleration can be retained behind those interfaces without moving platform dependencies into the core.
- Tests verify shared behavior and serialized output.

See the versioned [ADR 0006](https://github.com/wwwonka/iPod-Pro-Max/blob/main/Docs/D%C3%A9cisions/0006-Noyau%20portable%20sans%20d%C3%A9pendance%20Apple.md).
