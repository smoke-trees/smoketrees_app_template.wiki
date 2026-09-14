# CLI Reference

## Install

| Task | Command |
|---|---|
| Install Mason | `dart pub global activate mason_cli` |
| Install the stac CLI | `dart pub global activate --source git --git-path packages/stac_cli --git-ref main https://github.com/smoke-trees/st_sdui.git` |
| Verify Mason | `mason --version` |
| Verify stac CLI | `stac --version` |
| Watch help | `stac watch --help` |

If `stac` is not found, add Dart's global bin to `PATH`: `%LOCALAPPDATA%\Pub\Cache\bin` (Windows) or `$HOME/.pub-cache/bin` (macOS/Linux).

## Mason (brick) commands

| Command | Purpose |
|---|---|
| `mason init` | Initialize Mason in a Flutter project |
| `mason add smoketrees_app --git-url https://github.com/smoke-trees/smoketrees_app_template.git` | Add brick from GitHub |
| `mason add smoketrees_app --path "/path/to/smoketrees_app_template"` | Add brick from local clone |
| `mason make smoketrees_app` | Generate files (prompts for `project_name`, `description`, `include_*` flags) |

Post-generation hook runs `flutter pub get`, `dart run build_runner build --delete-conflicting-outputs`, and `stac build`.

## stac commands

| Command | Purpose |
|---|---|
| `stac init` | Scaffold/update Stac project configuration |
| `stac build` | Compile annotated DSL in `stac/` into `stac/.build/` JSON |
| `stac watch` | Local Tailscale Funnel hot-reload loop (see [Development Workflow](Development-Workflow)) |
| `stac login` / `logout` / `status` | Cloud auth |
| `stac deploy` | Publish generated UI through the configured Stac service |
| `stac upgrade` | Self-update the CLI (`--version`, `--force`) |
| `stac --version` / `--help` | Version / usage |

## Watch flags

| Flag | Description |
|---|---|
| `--device <id>` | Run on a specific Flutter device; the CLI prompts when multiple devices are available |
| `--no-app` | Watch and rebuild without launching Flutter |

When using `--no-app`, start the app separately with the debug defines required by your current stac CLI version.

## Generator commands

These are Dart project commands, not `stac` subcommands:

| Command | Purpose |
|---|---|
| `dart run create_stac_parser.dart <Name> [category] [subdir...] [--inject-data]` | Scaffold a widget model, parser, generated file, barrel export, and registry entry |
| `dart run create_stac_action.dart <Name> [category] [subdir...]` | Scaffold a typed action, action parser, generated file, barrel export, and registry entry |
| `dart run build_runner build --delete-conflicting-outputs` | Regenerate `.g.dart` files after model changes |
| `fvm dart run build_runner build --delete-conflicting-outputs` | Same, via FVM-pinned Dart (used by scaffolders) |

## Related pages

- [Development Workflow](Development-Workflow) — `stac watch` + Tailscale Funnel
- [Build & Deploy](Build-and-Deploy) — `stac build` / `stac deploy` + credentials
- [Custom Widgets](Custom-Widgets) / [Custom Actions](Custom-Actions) — scaffolder details
