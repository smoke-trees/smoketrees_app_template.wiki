# Getting Started

This walks a new developer from a fresh clone to a running app with local hot-reload.

## Prerequisites

| Tool | Notes |
|---|---|
| **Flutter 3.44.0** | Pinned by `.fvmrc`. Install via FVM: `fvm use` or `fvm install`. A plain Flutter SDK on `PATH` also works, but FVM keeps every `flutter`/`dart` call on the pinned version. |
| **Dart SDK** | Ships with Flutter; the CLI targets `^3.8.1`. |
| **A backend** | The app talks to a real backend over HTTP for data (auth, to-dos, settings). There is no mock backend in this repo — only screen/theme JSON is served locally. |
| **A device or emulator** | Needed for the watch session's auto-launch. `flutter devices` to list them. |

## First-time setup

### 1. Get the app's dependencies

```sh
flutter pub get
```

Run the example entrypoint with:

```sh
flutter run -t example/lib/main.dart
```

Use `fvm flutter` instead of `flutter` when you want to enforce the version pinned in `.fvmrc`.

The `stac` package and its overridden support packages are pulled from the `smoke-trees/st_sdui` Git monorepo, not pub.dev. See [Package Configuration](Package-Configuration) for the full dependency and asset setup:

```yaml
dependencies:
  stac:
    git:
      url: https://github.com/smoke-trees/st_sdui.git
      ref: main
      path: packages/stac

dependency_overrides:
  stac_core:
    git:
      url: https://github.com/smoke-trees/st_sdui.git
      ref: main
      path: packages/stac_core
```

> These entries track `main` unpinned. Running `flutter pub get` months from now may resolve a different Stac version. Pin one commit SHA consistently across the Stac Git entries if you need reproducible builds.

### 2. Install the `stac` CLI (one time)

**Required.** The CLI is a globally activated package pulled from the `st_sdui` monorepo — it is *not* a dependency of the root project, so step 1 does not resolve it:

```sh
dart pub global activate --source git --git-path packages/stac_cli --git-ref main https://github.com/smoke-trees/st_sdui.git
```

Verify the install with `stac --version`. If `stac` is not found on your `PATH`, add Dart's global executables directory: `%LOCALAPPDATA%\Pub\Cache\bin` on Windows, `$HOME/.pub-cache/bin` on macOS/Linux.

### 3. Point the app at your backend (one time)

Open `example/lib/utils/urls.dart` and set:

```dart
static String backendUrl = "http://192.168.1.17:8080"; // your real backend
```

This file is not generated — it's yours to edit. There's a second URL behind a compile-time flag; see [Runtime Routing](Runtime-Routing).

### 4. First run — confirm the app boots against the backend

```sh
fvm flutter run
```

A plain `flutter run` passes no `STAC_LOCAL_DEV`, so the app fetches **both** data and screen JSON from `backendUrl`. This isolates backend problems before adding the watch loop — a bad `backendUrl` otherwise surfaces as a blank splash screen or an auth error with no obvious cause.

The first screen is `splash_page`, which auto-routes after ~5s to `sign_in` (no saved user) or `bottom_navigation` (user persisted in Hive).

### 5. Start the watch session

`stac watch` resolves `stac/` and `lib/` relative to your **current directory** — it has no `--project` flag. The reference screens (`splash_page`, `sign_in`, etc.) live under `example/stac/lib/`, not the repo-root `stac/lib/` (which only has `hello_world.dart`). To watch the reference app, run the command from inside `example/`:

```sh
cd example
stac watch
```

Running `stac watch` from the repo root instead will start successfully but will only ever build `hello_world` — it silently won't see any reference-app screen changes. See [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting#stac-watch-and-stac-build-target-the-repo-root-by-default) for the full explanation.

That's the whole setup. Local dev routing is **on by default** — no flag needed. See [Development Workflow](Development-Workflow) for daily usage.

## Next steps for extending the template

- Understand package, dependency override, code-generation, and asset definitions: [Package Configuration](Package-Configuration)
- Add a reusable Flutter widget directly under `lib/shared/`.
- Add a reusable server-driven widget with `dart run create_stac_parser.dart`; see [Custom Widgets](Custom-Widgets).
- Add typed server-driven behavior with `dart run create_stac_action.dart`; see [Custom Actions](Custom-Actions).
- Add a product screen under `stac/` and register its native route in `example/lib/app/app_pages.dart`.

## Next steps

- Understand how the repo is organized: [Project Structure](Project-Structure)
- Learn the daily edit → hot-reload loop: [Development Workflow](Development-Workflow)