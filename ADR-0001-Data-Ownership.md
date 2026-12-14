# ADR 0001 — Library and device data ownership

**Status:** Accepted.

## Decision

The computer owns its music library and related host-side data. Each iPod owns its device databases and device-specific settings. The application must keep these two ownership domains distinct.

## Rationale

An iPod may be connected to more than one computer, and a computer may manage more than one iPod. Keeping ownership explicit prevents one host's library state from being mistaken for the authoritative device state.

## Consequences

- Sync operations identify their target device and preserve data outside their declared scope.
- Device-specific selections and settings belong with that device.
- Shared sync logic should be testable without UI code or assumptions about a particular host.

See the repository's `Docs/Décisions/0001-Bibliothèque sur l'hôte, données de l'iPod sur l'iPod.md` for the versioned decision record.
