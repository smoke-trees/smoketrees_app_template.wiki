# CLI Reference

`stac` is a single globally installed CLI (`dart pub global activate`, see [Getting Started](Getting-Started)). Every command below is a subcommand of it, and they behave identically whether the app you're building targets iOS or Android.

## Commands

| Command | Purpose |
|---|---|
| `stac init` | Scaffold a Stac project (`stac/` sample, `default_stac_options.dart`, optional skills install). |
| `stac build` | Compile annotated DSL in `stac/` into `stac/.build/` JSON. |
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
| `--description <d>` | `project create` | Set a description for the cloud project. |
| `-v`, `--verbose` | global | Verbose logging for any command. |

`build --project <dir>` is the only way to point either command at a non-default project — `watch` has **no equivalent flag**. To build or watch the reference app under `example/`, either run `stac build --project example`, or `cd example` first and run the bare command (required for `watch`). See [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting#stac-watch-and-stac-build-target-the-repo-root-by-default).

## Watch flags

`stac watch --port/--host/--device/--no-app/--no-dev` — see [Development Workflow](Development-Workflow#options) for the full table. No `--project` flag exists for `watch`.

## Mason commands (for generated projects)

| Command | Purpose |
|---|---|
| `mason init` | Initialize Mason in target Flutter project |
| `mason add smoketrees_app --git-url https://github.com/smoke-trees/smoketrees_app_template.git` | Add brick from GitHub |
| `mason make smoketrees_app` | Generate files (vars: `project_name`, `description`, `include_example_screens` / `include_network_layer` / `include_firebase`) |

Post-generation hook runs `flutter pub get` + `build_runner` + `stac build`. See [Getting Started](Getting-Started#mason-brick-generating-a-new-project).

## Generator commands

These are Dart project commands, not `stac` subcommands:

| Command | Purpose |
|---|---|
| `dart run create_stac_parser.dart <Name> [category] [subdir...] [--inject-data]` | Scaffold a model, parser, generated file, export, and parser registry entry. `--inject-data` adds Dio + `inject_data.dart` data-driven parser |
| `dart run create_stac_action.dart <Name> [category] [subdir...]` | Scaffold a typed action, action parser, generated file, export, and action registry entry. |
| `fvm dart run build_runner build --delete-conflicting-outputs` | Regenerate `.g.dart` files after model changes. |

## Related pages

- [Development Workflow](Development-Workflow)
- [Build & Deploy](Build-and-Deploy) — local build output only
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — deferred deployment setup