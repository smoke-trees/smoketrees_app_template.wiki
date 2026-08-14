# Build & Deploy

The one-off pipeline for pushing compiled screen/theme JSON to a real backend — distinct from the local [watch loop](Development-Workflow), which never touches production.

## 1. Compile the CLI (one time)

`stac.exe` is a compiled binary with your backend URL baked in. `build_stac.bat` wraps the compile:

```bat
build_stac.bat "http://192.168.1.17:8080/api"
```

or by hand:

```sh
dart compile exe stac_cli\bin\stac_cli.dart -D STAC_BASE_API_URL="https://your-backend.com/api" -o stac.exe
```

The URL is baked in **at compile time** — recompile `stac.exe` if the backend URL changes.

## 2. Build the screens to JSON

```sh
stac.exe build
```

Scans `stac/` for `@StacScreen` / `@StacThemeRef`, compiles each into JSON under **`stac/.build/`**, printing `✓ Generated screen: <name>.json` per artifact. `--validate` is accepted but is currently a no-op.

## 3. Deploy to the backend

```sh
stac.exe deploy
```

POSTs every file in `stac/.build` to `${STAC_BASE_API_URL}/app-screens/deploy` and `/app-themes/deploy`.

Flag: `--skip-build` deploys what's already in `stac/.build` without rebuilding.

## Dev builds never leak into production

Deploy never touches `stac/.dev-build` — the dev loop and the deploy pipeline write to **separate directories on purpose**, so a watch-mode save can't be published by accident.

| Directory | Written by | Read by |
|---|---|---|
| `stac/.dev-build/` | `stac_watch` | The local dev server, during `flutter run` with `STAC_LOCAL_DEV=true` |
| `stac/.build/` | `stac.exe build` | `stac.exe deploy` |

## Related pages

- [CLI Reference](CLI-Reference) — full command/flag list
- [Development Workflow](Development-Workflow) — the local loop this pipeline is separate from
- [Runtime Routing](Runtime-Routing) — `STAC_BASE_API_URL` vs `AppUrls.backendUrl`/`stacBaseUrl`
