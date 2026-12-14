# iPod Pro Max — Developer Wiki

iPod Pro Max is a Swift application for managing music libraries and classic iPods. The current product focus is **macOS V1**; shared Swift modules keep the architecture ready for future platform work without expanding the current release scope.

## Start here

- [Development guide](Development-Guide) — build, test, and contribute on macOS.
- [Architecture overview](Architecture-Overview) — application and shared-module boundaries.
- [Swift package](Swift-Package) — targets, dependencies, and test commands.
- [Library and sync model](Library-and-Sync) — data ownership and transfer behavior.
- [Performance principles](Performance-Principles) — responsiveness and idle behavior.

## Decisions

- [ADR 0001 — Library and device data ownership](ADR-0001-Data-Ownership)
- [ADR 0006 — Portable core boundaries](ADR-0006-Portable-Core)
- [ADR 0010 — Sync selection belongs to each iPod](ADR-0010-Per-Device-Selection)

## Project links

- [Source repository](https://github.com/wwwonka/iPod-Pro-Max)
- [V1 macOS roadmap](https://github.com/users/wwwonka/projects/5)
- [Open issues](https://github.com/wwwonka/iPod-Pro-Max/issues)
