# Performance principles

Responsiveness and low idle resource use are product requirements.

- **Keep the main actor for UI and cheap bookkeeping.** File I/O, media decoding, hashing, and large encodings belong off the UI thread.
- **Parallelize independent batch work.** Size workers from available processor capacity and keep shared mutable state isolated behind synchronization.
- **Batch observable updates.** Avoid publishing one UI state mutation for every file or track in a large operation.
- **Do no periodic work while idle.** Prefer device and user-action events over timers or polling loops.
- **Measure hot paths.** Use the repository's database/import benchmark tools with a disposable test library and compare before and after.
- **Deduplicate expensive work.** For example, decode or encode shared album artwork once per relevant batch.

These principles apply to shared code as well as macOS presentation. See [development guide](Development-Guide) for the contribution checklist.
