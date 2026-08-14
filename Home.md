# smoketrees_app_template Wiki

A **Stac** (Server-Driven UI) Flutter template. Reusable common widgets live in `lib/shared/`, the runnable application lives in `example/lib/`, and screen layouts live as Dart DSL files under `stac/example/`.

Stac lets you ship a Dart DSL description of a screen, compile it to JSON, and serve that JSON to the app at runtime — so new screens, layout tweaks, and copy changes can go out without an app store release.

## Where to start

| I want to... | Go to |
|---|---|
| Clone the repo and get it running | [Getting Started](Getting-Started) |
| Understand how the folders fit together | [Project Structure](Project-Structure) |
| Run the local hot-reload loop day to day | [Development Workflow](Development-Workflow) |
| See what screens already exist | [Project Structure](Project-Structure#example-screens-already-built-in-example) |
| Add a new server-driven widget | [Custom Widgets](Custom-Widgets) |
| Add a new server-driven action | [Custom Actions](Custom-Actions) |
| Ship a new page without an app release | [Wildcard Pages](Wildcard-Pages) |
| Understand `backendUrl` vs `stacBaseUrl` | [Runtime Routing](Runtime-Routing) |
| Compile and push screens to a real backend | [Build & Deploy](Build-and-Deploy) |
| Look up a `stac.exe` command or flag | [CLI Reference](CLI-Reference) |
| Debug something that's gone wrong | [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) |

## Repository at a glance

```
smoketrees_app_template/
├── stac/            # Stac DSL — screens & themes as Dart
├── lib/              # Reusable Flutter widgets, Stac parsers/models, themes
├── example/           # Runnable app, routes, features, backend integration
├── stac_cli/          # CLI + watch tool (separate Dart package)
├── create_stac_parser.sh
├── create_stac_action.sh
└── pubspec.yaml
```

> ⚠️ **Only delete `example/` if you're not using any of its custom widgets.** It's not a sample app — it holds dozens of reusable widgets, the example Stac models/parsers/actions, and the runnable app itself. If your project still relies on widgets from `example/lib/shared/` or `example/lib/stac_runtime/`, removing it breaks the app, the watch loop, and the deploy pipeline.

## Repository

[github.com/smoke-trees/smoketrees_app_template](https://github.com/smoke-trees/smoketrees_app_template)