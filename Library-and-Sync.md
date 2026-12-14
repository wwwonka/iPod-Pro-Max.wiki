# Library and sync

iPod Pro Max separates the computer's music library from data owned by an individual iPod. Device identity and sync state are associated with the target device, so connecting a different iPod does not silently reuse the first device's selection.

## Transfer behavior

- A user selects music in the library and targets a connected iPod.
- Additive transfers preserve tracks and database content that were not part of the transfer.
- Sync preparation, media work, and database publication are handled by shared modules, with device and media services supplied at the platform boundary.
- File operations should preserve recoverability: prepare changes before publishing updated device databases, and report failures rather than silently replacing unreadable state.

## Data ownership

The library is managed on the computer. Device-specific databases and settings belong to the iPod. Caches and other derived data must follow the ownership rules documented in the repository's architecture decisions.

## Performance and safety

Batch file and media work away from the UI thread, bound concurrency to available resources, and avoid periodic scans when idle. Tests should use a simulated device or explicit fixtures; do not use a connected personal device as an implicit test target.

See [ADR 0001](ADR-0001-Data-Ownership), [ADR 0010](ADR-0010-Per-Device-Selection), and the [V1 macOS roadmap](https://github.com/users/wwwonka/projects/5).
