# Development Workflow

`stac watch` is the daily loop for editing screens/themes and seeing them hot-reload in the running app. For serving already-built JSON without the watch loop or app launch (e.g. pointing a device at a stable build), use `stac server` instead — see [CLI Reference](CLI-Reference#server-flags) and [Build & Deploy](Build-and-Deploy#serve-the-built-json).

> **Generated projects (Mason brick):** `stac watch` uses **Tailscale Funnel** — it builds into `stac/.dev-build/`, serves on `127.0.0.1:8090`, exposes via `tailscale funnel`, and injects the `https://your-machine.your-tailnet.ts.net` URL into the debug build automatically (devices need only internet, not Tailscale). See README "Local Development With Tailscale Funnel" for `tailscale funnel http://127.0.0.1:8090` setup and `tailscale funnel status`. The LAN `0.0.0.0:8090` + `STAC_LOCAL_DEV`/`STAC_DEV_HOST` flow below is the reference-app path inside *this* repo.

## What it is

`stac watch` is a **subcommand of the globally installed `stac` CLI**, alongside `build`. Run it with `stac watch` (or `fvm dart ... stac` if you need the FVM-pinned Dart on `PATH`):

```sh
stac watch
```

`stac watch` has no `--project` flag — it always resolves `stac/` and `lib/` relative to wherever you run it. To work on the reference app's screens (the ones documented below), run it from inside `example/`, not the repo root:

```sh
cd example
stac watch
```

## What it does on startup

1. Reads the build ledger `.stac/manifest.json`.
2. Starts a local dev server on **`0.0.0.0:8090`**.
3. Spawns `flutter run --machine`, passing `--dart-define=STAC_LOCAL_DEV`, `STAC_DEV_HOST`, `STAC_DEV_PORT`.
4. Scans `stac/` and `lib/` for `@StacScreen` / `@StacThemeRef` entries, builds every screen and theme once into **`stac/.dev-build/`**, then watches both directories. Changes to a parser/model under `lib/` rebuild screens that import it.

## What happens on every save

On every save of a `.dart` file (excluding `*.g.dart`, debounced 300 ms):

1. Rebuilds only the screens/themes that transitively depend on the changed file — editing a model or parser under `lib/` rebuilds the screens that import it.
2. Writes new JSON to `stac/.dev-build/` and bumps the version in `.stac/manifest.json` **only when the output hash actually changed**.
3. Triggers a **hot reload** (`app.restart`, `fullRestart: false`) via the Flutter daemon. A changed **theme** forces a **hot restart** (`fullRestart: true`), because themes are memoized at `Stac.initialize` time.

Failed builds are skipped — the error is printed and the last good build stays live.

The dev server mimics the backend's two read endpoints, so the app fetches screens from it instead of the real backend:

```
GET /app-screens?screenName=<name>   -> {"result": [{"name", "screenJson", "version"}]}
GET /app-themes?themeName=<name>     -> {"result": [{"name", "themeJson", "version"}]}
```

Stop with **`q`** or **Ctrl+C** — both restore the terminal, cancel the watchers, stop the dev server, and kill the spawned app.

## Options

| Flag | Default | Effect |
|---|---|---|
| `--port <n>` | `8090` | Dev server port, also passed as `STAC_DEV_PORT`. |
| `--host <s>` | `192.168.1.17` | Host advertised to the app as `STAC_DEV_HOST`. Use your machine's LAN IP for physical devices, `localhost` for emulators on the same machine. |
| `--device <id>` | auto | Passed to `flutter run` as `-d <id>`. `flutter devices` lists IDs. |
| `--no-app` | app spawns | Run the server and watch loop without launching the app. |
| `--no-dev` | dev routing on | Opts **out** of local-dev routing: the app is built with `STAC_LOCAL_DEV=false` and fetches screens from `backendUrl` instead of the dev server. |

## Two common invocations

```sh
# Standard local loop
stac watch

# Watch only, no app — you run the app yourself (e.g. from an IDE)
stac watch --no-app
# then, from another terminal:
fvm flutter run --dart-define=STAC_LOCAL_DEV=true \
  --dart-define=STAC_DEV_HOST=localhost --dart-define=STAC_DEV_PORT=8090
```

## Editing a screen (example)

Open the reference DSL entry under `example/stac/lib/`, for example `example/stac/lib/st_splash_page.dart`:

```dart
import 'package:stac/stac_core.dart';
import 'package:smoketrees_app_template/features/splash/stac/splash_page_model.dart';
import 'package:smoketrees_app_template/utils/assets.dart';

@StacScreen(screenName: "splash_page")
StacWidget stSplashPage() {
  return SplashPageModel(logoAsset: AppAssets.animatedAppLogo);
}
```

Save → the watcher prints `✓ built screen "splash_page" (v<n>)` → the app hot-reloads.

If your edit produces byte-identical JSON, you'll see no rebuild line and no reload — that's intentional, the manifest hash gate suppresses no-op reloads. Press `r` to force one anyway.

Editing the `@StacThemeRef` entry under `stac/` triggers a full hot restart instead.

## Adding a parser or action during the watch session

The generators modify Dart source, so the normal loop applies:

```sh
dart run create_stac_parser.dart ProductBadge controls
dart run create_stac_action.dart OpenProduct navigation
fvm dart run build_runner build --delete-conflicting-outputs
```

Implement the generated model and parser/action parser, confirm the registry entry, then save. The watcher rebuilds any annotated screen that depends on the changed runtime code. See [Custom Widgets](Custom-Widgets) and [Custom Actions](Custom-Actions) for complete examples.

## Key commands: `r`, `R`, `q`

The watch session reads single keypresses while it runs:

| Key | Action |
|---|---|
| `r` | **Hot reload** — re-push the current build to the running app. |
| `R` | **Hot restart** — full restart, re-running `main()` and re-resolving the theme. |
| `q` (or `Q`) | **Quit** — clean shutdown. |
| `Ctrl+C` | Also quits, same shutdown path. |

`r` and `R` are independent of the file watcher — they re-push whatever is already in `stac/.dev-build/` without rebuilding anything. Useful when the app has drifted but no source file changed: stale backend data, a widget stuck in a bad state, or a reload you suppressed by saving identical output. Manual reloads log `↻ hot reload (manual)` / `↻ hot restart (manual)`, distinguishable from watcher-driven `↻ hot reload` and `↻ hot restart (theme changed)`.

### Two input modes

The hint printed at startup tells you which mode you're in.

**Real terminal** (`stdin.hasTerminal`):
```
watching for changes… (r = hot reload, R = hot restart, q = quit)
```
Keys fire on the keypress itself — no Enter, character not echoed. Puts stdin into raw mode.

**Piped/non-TTY** (piped output, CI, some IDE run consoles):
```
watching for changes… (r/R/q then Enter, or Ctrl+C to stop)
```
Raw mode isn't available, so keys are read line-buffered: type `r` and press Enter.

Raw mode is a global terminal setting, so the session captures the incoming mode on start and restores it on every exit path. If a session is killed hard (Task Manager, a crash) before restore runs, your shell can be left without echo — always prefer `q` or Ctrl+C.

With `--no-app` there's no app to talk to, so `r`/`R` print an advisory instead of reloading.

## Related pages

- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — deployment is a future TODO and is not configured
- [Runtime Routing](Runtime-Routing) — how `STAC_LOCAL_DEV` decides where screens are fetched from
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — port conflicts and other sharp edges