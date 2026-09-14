# Project Structure

## Generated project layout

After `mason make smoketrees_app`, the generated Flutter project contains:

```
lib/
|-- app/                     # Application routes and bindings
|-- core/                    # Networking, storage, and services
|-- shared/                  # Reusable Flutter widgets
|-- stac_runtime/
|   |-- actions/             # Custom Stac action models and parsers
|   |-- widgets/             # Custom Stac widget models and parsers
|   `-- stac_registry.dart   # Runtime parser registration
|-- default_stac_options.dart
`-- main.dart
stac/
|-- lib/                     # Dart DSL screens and themes
|-- .build/                  # Output from stac build
`-- .dev-build/              # Output from stac watch
create_stac_parser.dart      # Custom widget scaffolder
create_stac_action.dart      # Custom action scaffolder
```

Do not edit `.build/`, `.dev-build/`, or generated `.g.dart` files manually.

### Mason brick layout

The template repository itself organizes the brick under `__brick__/`:

```
smoketrees_app_template/
├── __brick__/               # Files templated into the target project
├── hooks/                   # pre_gen / post_gen hooks
├── brick.yaml               # Brick vars (project_name, description, include_* flags)
├── create_stac_parser.dart
├── create_stac_action.dart
├── lib/ / stac/ / example/  # Reference implementation used to author the brick
└── pubspec.yaml
```

See `brick.yaml:1` for the full list of Mason variables.

## Ownership rule (where new code goes)

| Kind of code | Location in generated project |
|---|---|
| App routes/bindings | `lib/app/` |
| Networking, storage, services | `lib/core/` |
| Reusable Flutter widgets | `lib/shared/` |
| Custom Stac widget models + parsers | `lib/stac_runtime/widgets/` |
| Custom typed actions + parsers | `lib/stac_runtime/actions/` |
| Parser registration | `lib/stac_runtime/stac_registry.dart` |
| Deployable Stac screens and themes | `stac/lib/` |

## Initialize Stac

Initialize Stac before `runApp`. A minimal setup using the generated options is:

```dart
import 'package:flutter/material.dart';
import 'package:stac/stac.dart';

import 'default_stac_options.dart';
import 'stac_runtime/stac_registry.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  await Stac.initialize(
    options: defaultStacOptions,
    parsers: StacParsers.parsers,
    actionParsers: StacParsers.actionParsers,
  );

  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: 'Stac App',
      home: Stac(routeName: 'hello_world'),
    );
  }
}
```

The template also includes `lib/main.dart` as a larger integration example with custom parsers, actions, routes, and initialization error handling.

## Write a Screen

Stac screens live under `stac/lib/`. The included starter screen is:

```dart
import 'package:stac/stac_core.dart';

@StacScreen(screenName: 'hello_world')
StacWidget helloWorld() {
  return StacScaffold(
    backgroundColor: StacColors.white,
    body: StacCenter(
      child: StacText(data: 'Hello World'),
    ),
  );
}
```

The `screenName` is the route name used by `Stac(routeName: 'hello_world')`. Shared DSL helpers can be extracted into ordinary Dart functions and imported by multiple screen files.

Build all annotated screens and themes:

```bash
stac build
```

Generated JSON is written to `stac/.build/`.

## Key flows

- **Dart → JSON.** `stac build` scans `stac/lib/` for `@StacScreen` / `@StacThemeRef`, compiles them into JSON under `stac/.build/`.
- **JSON → UI.** `lib/main.dart` calls `Stac.initialize(baseUrl: ..., parsers: ..., actionParsers: ...)` with parsers from `lib/stac_runtime/stac_registry.dart`.
- **Custom widgets.** Each is a model + `.g.dart` + parser trio under `lib/stac_runtime/widgets/`. See [Custom Widgets](Custom-Widgets).
- **Actions.** Typed `StacActionParser`s under `lib/stac_runtime/actions/`. See [Custom Actions](Custom-Actions).
- **Local dev.** `stac watch` builds into `stac/.dev-build/`, serves via Tailscale Funnel, and injects the HTTPS URL into the debug build. See [Development Workflow](Development-Workflow).

## Related pages

- [Package Configuration](Package-Configuration) — Git-based st_sdui dependencies
- [Custom Widgets](Custom-Widgets) and [Custom Actions](Custom-Actions) — extending `lib/stac_runtime/`
- [Wildcard Pages](Wildcard-Pages) — shipping new pages without an app release
- [Development Workflow](Development-Workflow) — local Tailscale loop
