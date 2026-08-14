# CLI Reference

`stac` (Windows: `stac.exe`) is the compiled full CLI; `dart run stac_cli/bin/stac_watch.dart` is the local watch tool. See [Development Workflow](Development-Workflow) for the watch loop in depth and [Build & Deploy](Build-and-Deploy) for the production pipeline.

## Commands

| Command | Purpose |
|---|---|
| `stac init` | Scaffold a Stac project (`stac/` sample, `default_stac_options.dart`, optional skills install). |
| `stac build` | Compile `stac/` → `stac/.build/` JSON. |
| `stac deploy` | Push `stac/.build/` to `${STAC_BASE_API_URL}/app-screens\|themes/deploy`. |
| `stac login` / `logout` / `status` | Cloud auth — currently **no-ops**; the auth check in `base_command.dart` is commented out. |
| `stac project create --name <n>` | Cloud project management. |
| `stac project list` | Cloud project management. |
| `stac skills add` | Install a skill. |
| `stac upgrade` | Self-update the CLI (`--version`, `--force`). |
| `stac --version` / `--help` | Version / usage. |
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
