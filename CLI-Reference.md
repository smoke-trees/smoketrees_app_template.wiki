# CLI Reference

`stac` is a single globally installed CLI (`dart pub global activate`, see [Getting Started](Getting-Started)). Every command below is a subcommand of it, and they behave identically whether the app you're building targets iOS or Android.

## Commands

| Command | Purpose |
|---|---|
| `stac init` | Scaffold a Stac project (`stac/` sample, `default_stac_options.dart`, optional skills install). |
| `stac build` | Compile annotated DSL in `stac/` into `stac/.build/` JSON. |
| `stac watch` | Local hot-reload loop (see [Development Workflow](Development-Workflow)). |
| `stac server` | Serve pre-built JSON from `stac/.build/` without watching or launching the app (see below). |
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

`stac watch --device/--no-app` — see [Development Workflow](Development-Workflow#options) for the full table. No `--project` flag exists for `watch`.

## Server flags

`stac server` serves the JSON already compiled by `stac build`. It does not watch for changes and does not launch the Flutter app. Run `stac build` first — the command exits with an error if the output directory does not exist.

```sh
# Serve stac/.build/ with defaults (port 8090, funnel on)
stac server

# Custom port, no Tailscale funnel
stac server --port 3000 --no-funnel

# Serve from a custom directory
stac server --output-dir custom/path
```

| Flag | Default | Purpose |
|---|---|---|
| `-p`, `--port <n>` | `8090` | Port the server listens on. |
| `-o`, `--output-dir <dir>` | `stac/.build` | Directory containing the pre-built JSON files, resolved relative to the current directory. |
| `-f`, `--[no-]funnel` | on | Expose the server via Tailscale Funnel (`--no-funnel` serves local HTTP only). |

Endpoints served:

```
GET /app-screens/get-latest?screenName=<name>&appVersion=<version>
GET /app-themes/get-latest?themeName=<name>&appVersion=<version>
```

### Keys while the server is running

| Key | Action |
|---|---|
| `R` / `r` | Restart the server, reloading the manifest and JSON from disk while keeping the Funnel URL. |
| `Q` / `q` / `Ctrl+C` | Stop the server. |

After running `stac build` or changing JSON files manually, press `R` to reload the server without stopping and starting it again. In non-TTY terminals, such as CI or piped output, type the key and press `Enter`.

### Request logs

Every request includes the timestamp, method, path, status, duration, and client IP:

```text
13:37:52 GET /app-screens/get-latest?screenName=home&appVersion=1.0.0 -> 200 (9ms) from 127.0.0.1
13:37:52 GET /app-screens/get-latest?screenName=missing&appVersion=1.0.0 -> 404 (0ms) from 127.0.0.1
```

See [Build & Deploy](Build-and-Deploy) for the `build` → `server` flow.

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
