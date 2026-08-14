# CLI Reference

`stac.exe` (compiled) is the full CLI; `dart run stac_cli/bin/stac_watch.dart` is the local watch tool. See [Development Workflow](Development-Workflow) for the watch loop in depth and [Build & Deploy](Build-and-Deploy) for the production pipeline.

## Commands

| Command | Purpose |
|---|---|
| `stac.exe init` | Scaffold a Stac project (`stac/` sample, `default_stac_options.dart`, optional skills install). |
| `stac.exe build` | Compile `stac/` → `stac/.build/` JSON. |
| `stac.exe deploy` | Push `stac/.build/` to `${STAC_BASE_API_URL}/app-screens\|themes/deploy`. |
| `stac.exe login` / `logout` / `status` | Cloud auth — currently **no-ops**; the auth check in `base_command.dart` is commented out. |
| `stac.exe project create --name <n>` | Cloud project management. |
| `stac.exe project list` | Cloud project management. |
| `stac.exe skills add` | Install a skill. |
| `stac.exe upgrade` | Self-update the CLI (`--version`, `--force`). |
| `stac.exe --version` / `--help` | Version / usage. |
| `dart run stac_cli/bin/stac_watch.dart` | Local hot-reload loop. |

## Additional flags

| Flag | On command | Purpose |
|---|---|---|
| `--project <dir>` | `build` | Point at a different project directory. |
| `--skip-build` | `deploy` | Deploy the existing `stac/.build` output without recompiling. |
| `--description <d>` | `project create` | Set a description for the cloud project. |
| `-v`, `--verbose` | global | Verbose logging for any command. |

## Watch tool flags

See [Development Workflow](Development-Workflow#options) for the full table (`--port`, `--host`, `--device`, `--no-app`, `--no-dev`).

## Related pages

- [Build & Deploy](Build-and-Deploy)
- [Development Workflow](Development-Workflow)
