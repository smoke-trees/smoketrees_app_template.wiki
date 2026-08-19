# Build & Deploy

The one-off pipeline for pushing compiled screen/theme JSON to a real backend — distinct from the local [watch loop](Development-Workflow), which never touches production.

## 1. Point the CLI at your backend (one time)

The CLI is installed globally via `dart pub global activate` (see [Getting Started](Getting-Started)). `stac deploy` reads your backend URL from `STAC_BASE_API_URL` — set it in your shell, or in the CLI's `.env` file:

```sh
# macOS / Linux
export STAC_BASE_API_URL="https://your-backend.com/api"

# PowerShell (Windows)
$env:STAC_BASE_API_URL = "https://your-backend.com/api"
```

## 2. Build the screens to JSON

```sh
stac build
```

Scans `stac/` for `@StacScreen` / `@StacThemeRef`, compiles each into JSON under **`stac/.build/`**, printing `✓ Generated screen: <name>.json` per artifact. `--validate` is accepted but is currently a no-op.

## 3. Deploy to the backend

```sh
stac deploy
```

Uploads each JSON in `stac/.build/screens/` to `${STAC_BASE_API_URL}/screens` and each JSON in `stac/.build/themes/` to `${STAC_BASE_API_URL}/themes`, keyed by the `projectId` read from `lib/default_stac_options.dart`.

Flag: `--skip-build` deploys what's already in `stac/.build` without rebuilding.

> **The backend deploy endpoints aren't implemented in this template yet.** `stac deploy` will fail until you create `POST /screens` and `POST /themes` on your backend — see [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting).

Treat `stac build` as the supported local artifact step until those endpoints exist. Do not describe `stac deploy` as a working release step for a fresh clone.

## Dev builds never leak into production

Deploy never touches `stac/.dev-build` — the dev loop and the deploy pipeline write to **separate directories on purpose**, so a watch-mode save can't be published by accident.

| Directory | Written by | Read by |
|---|---|---|
| `stac/.dev-build/` | `stac watch` | The local dev server, during `flutter run` with `STAC_LOCAL_DEV=true` |
| `stac/.build/` | `stac build` | `stac deploy` |

## Same commands on iOS and Android

All of the above — `stac watch`, `stac build`, `stac deploy` — are platform-agnostic. The CLI produces the same JSON and talks to the same backend regardless of which platform the app runs on, so **there is no separate command set for iOS vs Android**. The only platform-dependent bit is which device you point the watch loop at via `--device` (a simulator/emulator ID from `flutter devices`), and even then the command is identical.

## Related pages

- [CLI Reference](CLI-Reference) — full command/flag list
- [Development Workflow](Development-Workflow) — the local loop this pipeline is separate from
- [Runtime Routing](Runtime-Routing) — `STAC_BASE_API_URL` vs `AppUrls.backendUrl`/`stacBaseUrl`
