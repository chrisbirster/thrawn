# Changelog

All notable changes to Thrawn are documented here.

The project follows Semantic Versioning.

## Unreleased

## 0.3.0 - 2026-12-28

### Added

- Explicit context lifetime contract: positional arguments and parsed option values are borrowed for the duration of the current handler or hook invocation.
- `Context.dupeArgument` and `Context.dupeArguments` for retaining positional values in application-owned memory.
- `Context.dupeOptionValue` and `Context.dupeOptionValueAt` for retaining option values, including repeatable option occurrences.
- Regression coverage for retaining argument and option values after Thrawn parser teardown.

### Changed

- The build script forwards arguments for `zig build run -- …` on Zig 0.17.1 and retains compatibility with Zig 0.16.0.

## 0.2.0 - 2026-08-23

### Added

- Typed application state injection through `RunOptions.state` and `Context.state(T)`.
- `runWithOptions` and `runArgsWithOptions` while preserving the v0.1 `run` and `runArgs` defaults.
- Configurable help tokens through `HelpTokens` and `ResolveOptions`.
- `resolveWithOptions` so applications can own a literal `help` command while retaining `-h` and `--help` behavior.

### Compatibility

- Existing v0.1 call sites continue to use the original default behavior without changes.
- Default help recognition remains `help`, `-h`, and `--help`.

## 0.1.0 - 2026-08-23

### Added

- Composable nested command trees, aliases, defaults, hidden and deprecated commands.
- Positional argument metadata and validation.
- Full long/short option grammar including `--name=value`, attached short values, clusters, and `--`.
- Typed string, integer, float, and choice values.
- Required, default, and repeatable options.
- Option dependency, conflict, and exclusive-group constraints.
- Inherited global options and completion.
- Grouped generated help and full nested command paths.
- Inherited before/after execution hooks.
- Passthrough command mode for wrapped executables.
- Generated Markdown and man-page documentation.
- Bash, Zsh, and Fish completion generation.
- Dynamic application-defined completion callbacks.
- First-class CLI testing harness.
- Command-tree validation and typo suggestions.
- Explicit stdout/stderr execution context and conventional exit codes.
- Native CI verification on Linux, macOS ARM64, macOS x86_64, and Windows x86_64.
- External consumer-package verification in Debug and ReleaseSafe.
- Tag-gated release workflow with package-version validation.

### License

- Released under the MIT License.
