# CLI Reference

`stac` is a single globally installed CLI (`dart pub global activate`, see [Getting Started](Getting-Started)). Every command below is a subcommand of it, and they behave identically whether the app you're building targets iOS or Android.

## Commands

| Command | Purpose |
|---|---|
| `stac init` | Scaffold a Stac project (`stac/` sample, `default_stac_options.dart`, optional skills install). |
| `stac build` | Compile annotated DSL in `stac/` into `stac/.build/` JSON. |
| `stac deploy` | Upload `stac/.build/` JSON to `${STAC_BASE_API_URL}/screens` and `/themes`; backend endpoints are not implemented in this template yet. |
| `stac watch` | Local hot-reload loop (see [Development Workflow](Development-Workflow)). |
| `stac login` / `logout` / `status` | Cloud auth. |
| `stac project create --name <n>` / `project list` | Cloud project management. |
| `stac skills add` | Install a skill. |
| `stac upgrade` | Self-update the CLI (`--version`, `--force`). |
| `stac --version` / `--help` | Version / usage. |

## Additional flags

| Flag | On command | Purpose |
|---|---|---|
| `--project <dir>` | `build` | Point at a different project directory. |
| `--skip-build` | `deploy` | Deploy the existing `stac/.build` output without recompiling. |
| `--description <d>` | `project create` | Set a description for the cloud project. |
| `-v`, `--verbose` | global | Verbose logging for any command. |

## Watch flags

`stac watch --port/--host/--device/--no-app/--no-dev` — see [Development Workflow](Development-Workflow#options) for the full table.

## Generator commands

These are Dart project commands, not `stac` subcommands:

| Command | Purpose |
|---|---|
| `dart run create_stac_parser.dart <Name> [category] [subdir...]` | Scaffold a model, parser, generated file, export, and parser registry entry. |
| `dart run create_stac_action.dart <Name> [category] [subdir...]` | Scaffold a typed action, action parser, generated file, export, and action registry entry. |
| `fvm dart run build_runner build --delete-conflicting-outputs` | Regenerate `.g.dart` files after model changes. |

## Related pages

- [Build & Deploy](Build-and-Deploy)
- [Development Workflow](Development-Workflow)
