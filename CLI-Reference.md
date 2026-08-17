# CLI Reference

`stac` is a single globally installed CLI (`dart pub global activate`, see [Getting Started](Getting-Started)). Every command below is a subcommand of it, and they behave identically whether the app you're building targets iOS or Android.

## Commands

| Command | Purpose |
|---|---|
| `stac init` | Scaffold a Stac project (`stac/` sample, `default_stac_options.dart`, optional skills install). |
| `stac build` | Compile `stac/` → `stac/.build/` JSON. |
| `stac deploy` | Upload `stac/.build/` JSON to `${STAC_BASE_API_URL}/screens` and `/themes` (backend endpoints are not implemented yet — see [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting)). |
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

## Related pages

- [Build & Deploy](Build-and-Deploy)
- [Development Workflow](Development-Workflow)
