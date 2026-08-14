<html>
<body>
<!--StartFragment--><html><head></head><body><h1>smoketrees_app_template Wiki</h1>
<p>A <strong>Stac</strong> (Server-Driven UI) Flutter template. Reusable common widgets live in <code>lib/shared/</code>, the runnable application lives in <code>example/lib/</code>, and screen layouts live as Dart DSL files under <code>stac/example/</code>.</p>
<p>Stac lets you ship a Dart DSL description of a screen, compile it to JSON, and serve that JSON to the app at runtime — so new screens, layout tweaks, and copy changes can go out without an app store release.</p>
<h2>Where to start</h2>

I want to... | Go to
-- | --
Clone the repo and get it running | Getting Started
Understand how the folders fit together | Project Structure
Run the local hot-reload loop day to day | Development Workflow
See what screens already exist | Screens
Add a new server-driven widget | Custom Widgets
Add a new server-driven action | Custom Actions
Ship a new page without an app release | Wildcard Pages
Understand backendUrl vs stacBaseUrl | Runtime Routing
Compile and push screens to a real backend | Build & Deploy
Look up a stac.exe command or flag | CLI Reference
Debug something that's gone wrong | Gotchas & Troubleshooting


<h2>Repository at a glance</h2>
<pre><code>smoketrees_app_template/
├── stac/            # Stac DSL — screens &amp; themes as Dart
├── lib/              # Reusable Flutter widgets, Stac parsers/models, themes
├── example/           # Runnable app, routes, features, backend integration
├── stac_cli/          # CLI + watch tool (separate Dart package)
├── create_stac_parser.sh
├── create_stac_action.sh
└── pubspec.yaml
</code></pre>
<blockquote>
<p>⚠️ <strong>Never delete <code>example/</code>.</strong> It's not a sample app — it holds dozens of reusable widgets, the example Stac models/parsers/actions, and the runnable app itself. Deleting it breaks the app, the watch loop, and the deploy pipeline.</p>
</blockquote>
<h2>Repository</h2>
<p><a href="https://github.com/smoke-trees/smoketrees_app_template">github.com/smoke-trees/smoketrees_app_template</a></p></body></html><!--EndFragment-->
</body>
</html># smoketrees_app_template Wiki

A **Stac** (Server-Driven UI) Flutter template. Reusable common widgets live in `lib/shared/`, the runnable application lives in `example/lib/`, and screen layouts live as Dart DSL files under `stac/example/`.

Stac lets you ship a Dart DSL description of a screen, compile it to JSON, and serve that JSON to the app at runtime — so new screens, layout tweaks, and copy changes can go out without an app store release.

## Where to start

| I want to... | Go to |
|---|---|
| Clone the repo and get it running | [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) |
| Understand how the folders fit together | [[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure) |
| Run the local hot-reload loop day to day | [[Development Workflow](https://claude.ai/chat/Development-Workflow)](Development-Workflow) |
| See what screens already exist | [[Screens](https://claude.ai/chat/Screens)](Screens) |
| Add a new server-driven widget | [[Custom Widgets](https://claude.ai/chat/Custom-Widgets)](Custom-Widgets) |
| Add a new server-driven action | [[Custom Actions](https://claude.ai/chat/Custom-Actions)](Custom-Actions) |
| Ship a new page without an app release | [[Wildcard Pages](https://claude.ai/chat/Wildcard-Pages)](Wildcard-Pages) |
| Understand `backendUrl` vs `stacBaseUrl` | [[Runtime Routing](https://claude.ai/chat/Runtime-Routing)](Runtime-Routing) |
| Compile and push screens to a real backend | [[Build & Deploy](https://claude.ai/chat/Build-and-Deploy)](Build-and-Deploy) |
| Look up a `stac.exe` command or flag | [[CLI Reference](https://claude.ai/chat/CLI-Reference)](CLI-Reference) |
| Debug something that's gone wrong | [[Gotchas & Troubleshooting](https://claude.ai/chat/Gotchas-and-Troubleshooting)](Gotchas-and-Troubleshooting) |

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

> ⚠️ **Never delete `example/`.** It's not a sample app — it holds dozens of reusable widgets, the example Stac models/parsers/actions, and the runnable app itself. Deleting it breaks the app, the watch loop, and the deploy pipeline.

## Repository

[[github.com/smoke-trees/smoketrees_app_template](https://github.com/smoke-trees/smoketrees_app_template)](https://github.com/smoke-trees/smoketrees_app_template)