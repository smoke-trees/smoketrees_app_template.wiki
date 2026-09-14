# smoketrees_app_template Wiki

A **Mason template** for adding [st_sdui](https://github.com/smoke-trees/st_sdui) Server-Driven UI (SDUI) infrastructure to a Flutter application.

st_sdui lets you define screens with a Dart DSL, compile them to JSON, deliver them from a server, and render them as native Flutter widgets at runtime. This makes it possible to update layouts, run experiments, personalize screens, and launch campaigns without submitting a new app-store build.

## What This Template Includes

- Stac initialization and parser registration (`lib/default_stac_options.dart`, `lib/stac_runtime/stac_registry.dart`)
- A starter `hello_world` Stac screen under `stac/lib/`
- Custom widget and action parser examples
- Parser and action scaffolding scripts (`create_stac_parser.dart`, `create_stac_action.dart`)
- Networking, storage, theming, and shared-widget foundations
- Optional example screens, network code, and Firebase dependencies (Mason prompts)
- Git-based st_sdui package configuration (`stac` + `dependency_overrides`)
- Local development through `stac watch` and Tailscale Funnel

The template **adds files to an existing Flutter project**. It does not replace the project's `android/`, `ios/`, `web/`, or other platform directories.

## Use cases

- **Content-heavy apps** — news, e-commerce, marketplace screens that change frequently
- **Marketing & promotions** — swap banners, offers, and timed campaigns from the server
- **Personalization** — render different layouts per segment/region from one codebase
- **A/B testing** — experiment with screen variants without shipping builds
- **Onboarding & feature flags** — server-controlled rollout and flows
- **Operational dashboards & admin tools** — update forms/workflows as business logic evolves
- **White-labeling** — drive logos, colors, themes from the server
- **Rapid prototyping** — validate UI in a running app with `stac watch` hot-reload

## Where to start

| I want to... | Go to |
|---|---|
| Install prerequisites and generate the template | [Getting Started](Getting-Started) |
| Understand package and Git dependency setup | [Package Configuration](Package-Configuration) |
| Understand how the folders fit together | [Project Structure](Project-Structure) |
| Initialize Stac and write a screen | [Project Structure](Project-Structure#initialize-stac) |
| Run the local hot-reload loop with Tailscale | [Development Workflow](Development-Workflow) |
| Add a new server-driven widget | [Custom Widgets](Custom-Widgets) |
| Add a new server-driven action | [Custom Actions](Custom-Actions) |
| Ship a new page without an app release | [Wildcard Pages](Wildcard-Pages) |
| Understand local vs backend routing | [Runtime Routing](Runtime-Routing) |
| Build and deploy JSON | [Build & Deploy](Build-and-Deploy) |
| Look up a `stac` command or flag | [CLI Reference](CLI-Reference) |
| Debug something that's gone wrong | [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) |

## Repository at a glance

```
smoketrees_app_template/          # Mason brick root
├── __brick__/                    # Template files copied by mason make
├── hooks/                        # pre_gen / post_gen (flutter pub get, build_runner, stac build)
├── brick.yaml                    # Mason brick definition
├── lib/                          # Reusable runtime (also templated into generated project)
├── stac/                         # DSL screens & themes
├── create_stac_parser.dart
├── create_stac_action.dart
└── pubspec.yaml
```

Generated Flutter project (`mason make` output):

```
my_app/
├── lib/
│   ├── app/                     # Routes and bindings
│   ├── core/                    # Networking, storage, services
│   ├── shared/                  # Reusable Flutter widgets
│   ├── stac_runtime/
│   │   ├── actions/             # Custom Stac action models and parsers
│   │   ├── widgets/             # Custom Stac widget models and parsers
│   │   └── stac_registry.dart   # Runtime parser registration
│   ├── default_stac_options.dart
│   └── main.dart
├── stac/
│   ├── lib/                     # Dart DSL screens and themes
│   ├── .build/                  # Output from stac build
│   └── .dev-build/              # Output from stac watch
├── create_stac_parser.dart
└── create_stac_action.dart
```

> Do not edit `.build/`, `.dev-build/`, or generated `.g.dart` files manually.

## Repository

[github.com/smoke-trees/smoketrees_app_template](https://github.com/smoke-trees/smoketrees_app_template)
