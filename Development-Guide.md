# Development guide

The current release target is macOS. Keep presentation code thin and put reusable behavior in the shared Swift modules where it belongs. Do not add background polling or periodic refresh work.

## Requirements

- A Mac with Xcode command-line tools and Swift Package Manager.
- macOS 10.15.4 or newer for the application target.
- The repository's documented dependencies, resolved by Swift Package Manager.

## Build and test

From the repository root:

```sh
swift package resolve
swift build --product iPodProMaxApp
swift build --product ipodpromax
swift test
Tools/Build/build.sh mac
```

`Tools/Build/build.sh mac` performs the project-specific macOS build and packaging steps. To launch the built application during development:

```sh
Tools/Build/build.sh mac --run
```

The package build commands are useful for fast module-level checks; the project build script applies the repository's build preparation and creates the macOS app bundle.

## Contribution checklist

1. Keep changes scoped to the macOS V1 unless a shared boundary requires a platform-neutral change.
2. Keep disk I/O, media decoding, hashing, and batch work off the main actor.
3. Use event-driven updates; do not introduce idle timers or polling.
4. Run the relevant build and tests, and describe the exact commands and results in the pull request.
5. Link the work with `Closes #<issue-number>` when it resolves an issue.

See the repository's [contribution templates](https://github.com/wwwonka/iPod-Pro-Max/tree/main/.github) for issue and pull request details.
