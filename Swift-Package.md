# Swift package

`Package.swift` at the repository root is the source of truth for the application, libraries, command-line tool, plugins, and tests.

## Main targets

| Target | Responsibility |
|---|---|
| `iPodProMaxApp` | SwiftCrossUI application |
| `iPodKit` | iPod data formats, device-independent models, and sync engine |
| `MediaKit` | Metadata, artwork, and media processing |
| `DeviceKit` | Device discovery and operating-system integration |
| `PluginKit` | Shared plugin interfaces |
| `ipodpromax` | Command-line interface |

## Common commands

```sh
swift package resolve
swift build --product iPodProMaxApp
swift build --product ipodpromax
swift test
```

For the complete macOS app bundle and its project-specific build steps, use `Tools/Build/build.sh mac`. See the [development guide](Development-Guide).

## Design boundaries

- Keep iPod database serialization and shared sync rules independent of UI frameworks.
- Put native media and device APIs behind service interfaces.
- Keep shared models and behavior reusable; platform-specific code should implement system services rather than duplicate product logic.
