# smoketrees_app_template Wiki

A **Stac** (Server-Driven UI) Flutter template. Reusable common widgets and Stac runtime primitives live in `lib/`, the runnable reference application lives in `example/lib/`, and screen layouts live as Dart DSL files under `stac/`.

> **Using this as a Mason brick:** This repo is a [Mason](https://pub.dev/packages/mason_cli) template. To add Stac SDUI infrastructure to an *existing* Flutter app, you don't need to clone this repo — run `mason init` → `mason add smoketrees_app --git-url https://github.com/smoke-trees/smoketrees_app_template.git` → `mason make smoketrees_app` in your target project. See [Getting Started](Getting-Started#mason-brick-generating-a-new-project) for the full `mason` flow, vars table, and iOS Podfile `15.0` setup. The `__brick__/` folder in this repo is the template source; the sections below describe the reference implementation *inside* this repo.

Stac lets you ship a Dart DSL description of a screen, compile it to JSON, and serve that JSON to the app at runtime — so new screens, layout tweaks, and copy changes can go out without an app store release.

## Use cases

This template is built for teams that move UI decisions to the backend. Screens and themes can be compiled locally with `stac build`; deployment is not configured until the backend upload endpoints are provided. Once configured, server-driven layout changes do not require an app store submission:

- **Content-heavy apps** — news, e-commerce, and marketplace apps where layouts, product pages, and landing screens change frequently. Edit the screen DSL under `stac/` and build it.
- **Marketing & promotions** — swap banners, feature cards, and offers on the fly, and run timed campaigns from the server. The [`wildcard_page`](Wildcard-Pages) route exists exactly for this: a sale or campaign page can be live this week and gone next week with no app update.
- **Personalization** — render different layouts per user segment, region, or device from a single codebase. Screens ship as JSON, so the backend picks which variant to serve per request.
- **A/B testing** — experiment with variants of a screen or theme and measure engagement without shipping new builds. The watch loop's hot-reload and theme hot-restart make iterating on variants fast.
- **Operational dashboards & admin tools** — update forms, tables, and workflows as business logic evolves, without re-submitting to the app store.
- **Onboarding & feature flags** — roll out new screens gradually, or tailor onboarding flows per market. Routing is data-driven: `splash_page` decides between `sign_in` and `bottom_navigation` at runtime.
- **White-labeling** — reuse one Flutter binary across brands by driving logos, colors, and themes from the server. `main_theme` (`@StacThemeRef`) can be swapped server-side; editing it just costs a hot restart in the dev loop.
- **Rapid prototyping** — validate UI ideas in a running app by changing Dart source and hot-reloading via the dev server. See [Development Workflow](Development-Workflow).

## What this template provides (Mason brick)

Beyond the reference app inside this repo, generating via `mason make` gives you:

- Stac initialization and parser registration (`lib/default_stac_options.dart`, `lib/stac_runtime/stac_registry.dart`)
- Starter `hello_world` Stac screen under `stac/lib/`
- `create_stac_parser.dart` / `create_stac_action.dart` scaffolders (with `--inject-data` for data-driven widgets)
- Networking, storage, theming, shared-widget foundations
- Optional example screens / network layer / Firebase (Mason prompts)
- Git-based `stac` + `stac_core`/`stac_framework`/`stac_logger` overrides (see [Package Configuration](Package-Configuration))
- Tailscale Funnel local dev via `stac watch` (see [Development Workflow](Development-Workflow))

The brick adds files to an existing Flutter project — it does not replace `android/`/`ios/`/`web/`.

## Where to start

| I want to... | Go to |
|---|---|
| **Generate a new Stac app via Mason** | [Getting Started — Mason brick](Getting-Started#mason-brick-generating-a-new-project) |
| Clone the repo and get it running | [Getting Started](Getting-Started) |
| Understand package and dependency definitions | [Package Configuration](Package-Configuration) |
| Understand how the folders fit together | [Project Structure](Project-Structure) |
| Run the local hot-reload loop day to day | [Development Workflow](Development-Workflow) |
| See what screens already exist | [Project Structure](Project-Structure#example-screens-already-built-in-example) |
| Add a new server-driven widget | [Custom Widgets](Custom-Widgets) |
| Add a new server-driven action | [Custom Actions](Custom-Actions) |
| Ship a new page without an app release | [Wildcard Pages](Wildcard-Pages) |
| Understand `backendUrl` vs `stacBaseUrl` | [Runtime Routing](Runtime-Routing) |
| Compile screen/theme JSON locally | [Build & Deploy](Build-and-Deploy) |
| Look up a `stac` command or flag | [CLI Reference](CLI-Reference) |
| Debug something that's gone wrong | [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) |

## Repository at a glance

```
smoketrees_app_template/          # This repo (reference implementation)
├── stac/            # Stac DSL — screens & themes as Dart
├── lib/              # Reusable Flutter widgets, Stac parsers/models, themes
├── example/           # Runnable app, routes, features, backend integration
├── __brick__/         # Mason template source (what mason make copies)
├── brick.yaml         # Mason vars: project_name, description, include_*
├── hooks/             # post_gen: flutter pub get + build_runner + stac build
├── create_stac_parser.dart
├── create_stac_action.dart
└── pubspec.yaml
```

Generated project after `mason make smoketrees_app` (see [Project Structure](Project-Structure#generated-project-via-mason)):

```
my_app/
├── lib/
│   ├── app/                     # Routes and bindings
│   ├── core/                    # Networking, storage, and services
│   ├── enums/                   # Shared enums
│   ├── features/                # Feature modules (when included)
│   ├── shared/                  # Reusable widgets
│   ├── stac_runtime/            # Custom widget/action models and parsers
│   ├── theme/                   # Theme helpers
│   ├── utils/                   # Shared utilities
│   ├── default_stac_options.dart
│   ├── main.dart
│   └── <project_name>.dart
├── stac/lib/                    # DSL screens and themes
├── stac/.build/ / .dev-build/   # Generated JSON
├── assets/                      # Template assets
├── create_stac_parser.dart / create_stac_action.dart
└── ios/Podfile                  # Platform config is not replaced
```

The generated `example/` content and optional features depend on the Mason prompts. Existing platform directories such as `android/`, `ios/`, and `web/` remain in the target project.

> **The `example/` folder is the reference app.** It contains runnable routes, features, backend integration, and examples of app-level models, parsers, and actions. Keep or replace it as a unit when turning the template into an application.
>
> **Note:** `example/` has its own `stac/lib/` and `lib/` directories, separate from the top-level ones shown above. `stac watch`/`stac build` resolve `stac/`+`lib/` relative to wherever you run them, so working on the reference app's screens means running those commands from inside `example/` — see [Getting Started](Getting-Started) and [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting#stac-watch-and-stac-build-target-the-repo-root-by-default).

## Repository

[github.com/smoke-trees/smoketrees_app_template](https://github.com/smoke-trees/smoketrees_app_template)