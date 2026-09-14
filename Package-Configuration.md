# Package Configuration

This template consumes `stac` from GitHub and overrides its related packages so all framework packages resolve from the same st_sdui revision:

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

  stac_framework:
    git:
      url: https://github.com/smoke-trees/st_sdui.git
      ref: main
      path: packages/stac_framework

  stac_logger:
    git:
      url: https://github.com/smoke-trees/st_sdui.git
      ref: main
      path: packages/stac_logger
```

Using `ref: main` follows the latest repository state. For reproducible builds, replace `main` in every entry with the same tested release tag or commit SHA.

After changing the revision, update dependencies:

```bash
flutter pub get
```

To pull newer commits from the configured branch:

```bash
flutter pub upgrade
```

## Mason-controlled variants

The brick exposes conditional dependencies via `brick.yaml` vars:

| Var | Effect on `pubspec.yaml` |
|---|---|
| `include_network_layer` (default `true`) | Includes `dio`, networking, storage, auth interceptors under `lib/core/` |
| `include_firebase` (default `false`) | Adds `firebase_messaging` + `flutter_local_notifications` |
| `include_example_screens` (default `false`) | Adds reference screens for learning |

Inspect `__brick__/pubspec.yaml` for the conditional blocks.

## Development dependencies

Packages for code generation and linting belong under `dev_dependencies`:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
  build_runner:
  json_serializable:
```

After changing a generated model or action, regenerate its serialization files:

```bash
dart run build_runner build --delete-conflicting-outputs
# or with FVM (used by the scaffolders):
fvm dart run build_runner build --delete-conflicting-outputs
```

## Flutter assets

The `flutter` section enables Material Icons and declares bundled asset directories:

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/
    - assets/svgs/
    - assets/images/
    - assets/lotties/
```

Adding a file under an already-declared directory makes it available. Add a new directory to `flutter.assets` when introducing another asset location.

## Related pages

- [Getting Started](Getting-Started) — `mason make` and `flutter pub get`
- [Project Structure](Project-Structure) — where generated code lives
- [Custom Widgets](Custom-Widgets) — generated parser dependencies
- [Custom Actions](Custom-Actions) — generated action dependencies
