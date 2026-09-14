# Package Configuration

The root `pubspec.yaml` defines the Flutter application, its runtime dependencies, the Stac packages used by the template, development-only tooling, and the asset directories bundled into the app.

## Package identity

These fields identify the application package:

```yaml
name: smoketrees_app_template
description: "A new Flutter project."
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: ^3.12.0
```

- `name` is the Dart package and import name used by the project.
- `description` describes the package in package metadata.
- `publish_to: 'none'` prevents accidental publication to pub.dev.
- `version` contains the app version and build number.
- `environment.sdk` declares the Dart SDK range accepted by the project. Flutter supplies the Dart SDK, so use the SDK bundled with the pinned Flutter version.

## Runtime dependencies

Packages required by the application belong under `dependencies`. The template includes Flutter UI, networking, storage, authentication, device integration, media, and Stac runtime packages:

```yaml
dependencies:
  flutter:
    sdk: flutter

  dio: 5.10.0
  hive:
  hive_flutter:
  shimmer: ^3.0.0
  json_class: ^3.0.1
  json_annotation: ^4.9.0
```

The complete dependency list in `pubspec.yaml` also includes packages such as `get`, `google_fonts`, `flutter_svg`, `lottie`, `image_picker`, `connectivity_plus`, `firebase_messaging`, `flutter_local_notifications`, `share_plus`, `url_launcher`, and `webview_flutter`. Keep a package here only when application code imports it at runtime.

## Stac packages from Git

Stac is defined from the `smoke-trees/st_sdui` Git repository rather than pub.dev. The `path` field selects a package inside the monorepo:

```yaml
dependencies:
  stac:
    git:
      url: https://github.com/smoke-trees/st_sdui.git
      ref: main
      path: packages/stac
```

This means:

- `stac` is the package imported by application and DSL code.
- `url` points at the Stac monorepo.
- `ref: main` follows the repository's main branch.
- `path: packages/stac` selects the package from that repository.

The repository also contains the lower-level Stac packages. They are pinned through `dependency_overrides` so the entire project uses matching packages from the same monorepo revision:

```yaml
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

Use an override when a transitive package must resolve to a local Git package or when several Stac packages must stay on the same development revision. An override affects dependency resolution for the whole application; it is not an additional direct import.

The current configuration follows `main`, so dependency resolution can change as the upstream repository changes. Pin the same commit SHA in every Stac Git entry when reproducible builds are required.

## Development dependencies

Packages used only for testing, linting, code generation, or development belong under `dev_dependencies`:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
  build_runner:
  json_serializable:
  hive_generator:
```

These packages support generated Stac models/actions, Hive adapters, tests, and linting. They are not bundled as application runtime dependencies.

After changing any dependency, run:

```sh
fvm flutter pub get
```

When changing a generated model or action, regenerate its serialization files as well:

```sh
fvm dart run build_runner build --delete-conflicting-outputs
```

## Flutter assets

The `flutter` section enables Material Icons and declares the asset directories bundled into the application:

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/
    - assets/svgs/
    - assets/svgs/tabs/
    - assets/images/
    - assets/lotties/
```

Adding a file under an already-declared directory makes it available to Flutter asset loading. Add a new directory to this list when introducing another asset location, then restart the application if the toolchain does not pick up the manifest change through hot reload.

## Where package changes belong

| Change | Location |
|---|---|
| Runtime package imported by app code | `dependencies` |
| Test, lint, or code-generation package | `dev_dependencies` |
| Stac monorepo package resolution | `stac` and `dependency_overrides` |
| App version/build number | `version` |
| Dart compatibility range | `environment.sdk` |
| Bundled images, SVGs, or Lottie files | `flutter.assets` |

## Related pages

- [Getting Started](Getting-Started) — install dependencies and run the app
- [Project Structure](Project-Structure) — where package-layer code lives
- [Custom Widgets](Custom-Widgets) — generated parser dependencies
- [Custom Actions](Custom-Actions) — generated action dependencies
