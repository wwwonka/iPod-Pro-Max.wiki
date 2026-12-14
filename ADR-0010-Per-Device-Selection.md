# ADR 0010 — Sync selection belongs to each iPod

**Status:** Accepted.

## Decision

Each iPod has its own sync selection, stored with that iPod. A new device begins with all eligible library items selected; a user can choose a manual selection for that device.

## Rationale

One host can manage several devices, and one device can be used with several hosts. A single host-wide selection would force every device to receive the same content.

## Consequences

- Selection identity must remain stable when library records are loaded on another host.
- UI selection indicators are meaningful only in the context of a connected target device.
- Device selection data is part of the data format that must remain readable across application versions.

See the versioned [ADR 0010](https://github.com/wwwonka/iPod-Pro-Max/blob/main/Docs/D%C3%A9cisions/0010-Sync%20selection%20stock%C3%A9e%20sur%20chaque%20iPod.md).
