# Architecture overview

The application is a Swift package with a macOS presentation layer and shared modules. Keep platform-specific system access behind narrow module boundaries so shared data and synchronization behavior remain testable.

```text
iPod Pro Max/
  App, UI, Library, Platforms
Sources/
  iPodKit       iPod database formats, models, and sync engine
  MediaKit      tags, artwork, and media conversion
  DeviceKit     device discovery, identity, and eject
  PluginKit     plugin protocol and shared plugin types
  ipodpromax    command-line interface
Tests/
  module test targets
```

## Responsibilities

- **Application/UI:** macOS window composition, navigation, interaction, and presentation.
- **iPodKit:** device-independent models, iPod database formats, file operations, and sync logic.
- **MediaKit:** media metadata and artwork services, with platform-specific implementations behind shared interfaces.
- **DeviceKit:** operating-system integrations for discovering, identifying, watching, and ejecting devices.
- **PluginKit:** shared contracts used by optional media-source plugins.

## Dependency direction

Shared libraries should not depend on the application UI. Platform APIs belong in the modules that own the relevant system integration, not in the shared sync engine. Inject media and device services through protocols where behavior differs by platform.

See [Swift package](Swift-Package) for targets and build commands.
