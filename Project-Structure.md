# Project Structure

## Abbreviated root layout (this repo)

```
smoketrees_app_template/
├── example/                     # runnable reference app (its own lib/ and stac/)
├── __brick__/                   # Mason template source (copied via mason make)
├── brick.yaml / hooks/          # Mason vars + post_gen hook
├── lib/
│   ├── app/                     # pages routing and controller bindings
│   ├── core/                    # networking, storage, auth, settings
│   ├── enums/                   # define enums here
│   ├── features/                # all main pages like auth, bottom_navigation, and etc
│   ├── shared/                  # reusable common Flutter widgets
│   ├── stac_runtime/            # reusable Stac widgets, parsers, actions
│   ├── theme/
│   |── utils/
├── stac/                        # root package Stac DSL/helpers
|   ├── lib/                     # screen and theme DSL
|   ├── .build/                  # generated JSON output
|   └── .dev-build/              # watch-mode output
├── .stac/manifest.json          # build ledger (version/hash per screen/theme)
├── .fvmrc                       # Flutter 3.44.0
├── pubspec.yaml                 # package, dependency, override, and asset definitions
├── create_stac_parser.dart      # cross-platform Stac widget parser scaffold
└── create_stac_action.dart      # cross-platform Stac action parser scaffold
```

### Generated project via Mason

When you run `mason make smoketrees_app` in a target Flutter app, the generated project follows the README layout:

```
my_app/
├── lib/
│   ├── app/                     # Application routes and bindings
│   ├── core/                    # Networking, storage, and services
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
├── create_stac_parser.dart      # Custom widget scaffolder
└── create_stac_action.dart      # Custom action scaffolder
```

See README "Project Structure" and [Getting Started — Mason brick](Getting-Started#mason-brick-generating-a-new-project) for `mason make` vars and iOS Podfile `15.0`.

> **The `example/` folder is the reference app.** It contains the runnable app, routes, backend integration, feature modules, and examples of Stac models, parsers, and actions. Replace it as a unit when creating your product, while keeping reusable runtime code in root `lib/`.

### Minimal Stac setup (from README)

In a generated project, initialize before `runApp`:

```dart
await Stac.initialize(
  options: defaultStacOptions,
  parsers: StacParsers.parsers,
  actionParsers: StacParsers.actionParsers,
);
```

Render a screen with `Stac(routeName: 'hello_world')`; define it under `stac/lib/` with `@StacScreen(screenName: 'hello_world')` → `stac build` → `stac/.build/`. See README "Initialize Stac" / "Write a Screen".

## Ownership rule (where new code goes)

| Kind of code | Location |
|---|---|
| Reusable common Flutter widgets and their support code | root `lib/shared/`, `lib/core/`, `lib/features/`, `lib/theme/`, and `lib/utils/` |
| Custom DSL primitive models and parsers scaffolded by `create_stac_parser.dart` | root `lib/stac_runtime/` |
| Custom typed actions scaffolded by `create_stac_action.dart` | root `lib/stac_runtime/actions/` |
| Runnable app, routes, backend integrations, example models/parsers/actions, and app features | `example/lib/` |
| Deployable Stac screens and themes | `stac/` |

## Key flows

- **Dart → JSON.** `stac build` and the watch loop each run an annotated function in a temp wrapper and `jsonEncode` the resulting `StacWidget`. The **annotation argument** (`screenName: "…"`), not the filename, becomes the screen name.
- **JSON → UI.** `example/lib/main.dart` calls `Stac.initialize(baseUrl: AppUrls.stacBaseUrl, …)` with every parser from `lib/stac_runtime/stac_registry.dart`. `example/lib/app/app_pages.dart` maps `splash_page`, `bottom_navigation`, `sign_in`, `sign_up` to `Stac(routeName:)`.
- **Custom widgets.** Reusable common Flutter widgets remain in `lib/shared/`. DSL primitives live in `lib/stac_runtime/widgets/`; each is a model + `.g.dart` + parser trio. See [Custom Widgets](Custom-Widgets).
- **Actions.** Typed `StacActionParser`s live under `lib/stac_runtime/actions/`; the reference app also demonstrates feature-specific actions. A string-keyed `action_registry.dart` remains available for simple app-local callbacks, but typed actions are the reusable server-driven path.
- **Runtime data.** Controllers hit the backend via `backendDio` (`/to-do`, `/user/sign-in`, `/application-settings`, …) and publish changes through `StDataRefreshController`, so server-driven lists patch in place instead of refetching.

## Example: screens already built in `example/`

All paths below are relative to the repo root and live under `example/stac/lib/` — **not** the top-level `stac/lib/`, which currently only contains the `hello_world` sample. Because `stac watch`/`stac build` resolve `stac/` relative to the current directory (see [Getting Started](Getting-Started) and [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting#stac-watch-and-stac-build-target-the-repo-root-by-default)), you need to be inside `example/` for the CLI to see any of these:

| Screen | DSL entry file | Notes |
|---|---|---|
| `splash_page` | `example/stac/lib/st_splash_page.dart` | Home route. Waits ~5s, then routes to `sign_in` or `bottom_navigation` depending on whether a user is in Hive. |
| `sign_in` | `example/stac/lib/auth/st_sign_in_page.dart` | Thin wrapper returning `SignInModel`; the real form is `example/lib/features/auth/sign_in/sign_in_page.dart` → `/user/sign-in`. |
| `sign_up` | `example/stac/lib/auth/st_sign_up_page.dart` | `/user/sign-up`; reads tokens from a nested `result.tokens`. |
| `bottom_navigation` | `example/stac/lib/bottom_navigation/st_bottom_navigation_bar.dart` | 5-tab shell (`StCustomBottomBar` + `StPageView`). Tab 2 is the DSL showcase: reorderable to-do list with swipe actions, animations, conditional styling. |
| `wildcard_page` | `example/stac/lib/wildcard_page/wildcard_page.dart` | One route hosting many sub-pages, selected at runtime by a `wildcardPage` argument. See [Wildcard Pages](Wildcard-Pages). |
| `profile_test_page` | `example/stac/lib/test page/profile_test_page.dart` | Placeholder. |
| `main_theme` (theme) | `example/stac/lib/st_theme.dart` | App theme. Editing it forces a hot restart. |

`example/stac/lib/hello_world.dart`, `example/stac/lib/bottom_navigation/st_to_do_list_view.dart`, and `example/stac/lib/wildcard_page/pages/*.dart` carry no `@StacScreen`/`@StacThemeRef` annotation — they're composition helpers inlined into their parent screen, so they don't produce JSON of their own.

Screen JSON ships over the air, but **route names do not** — every reachable route still has to exist in `example/lib/app/app_pages.dart`:

```dart
static final Map<String, Widget Function(BuildContext)> stacPages = {
  'bottom_navigation': (p0) => Stac(routeName: 'bottom_navigation'),
  'sign_in':           (p0) => Stac(routeName: 'sign_in'),
  'wildcard_page':     (p0) => Stac(routeName: 'wildcard_page'),
  …
};
```

Adding a brand-new named screen means editing app code (a rebuild + release). To ship new pages without touching `app_pages.dart`, use [Wildcard Pages](Wildcard-Pages) instead.

## Related pages

- [Package Configuration](Package-Configuration) — package identity, dependencies, Stac Git overrides, and assets
- [Custom Widgets](Custom-Widgets) and [Custom Actions](Custom-Actions) — extending `lib/stac_runtime/`
- [Wildcard Pages](Wildcard-Pages) — shipping new pages without an app release
- [Runtime Routing](Runtime-Routing) — how `backendUrl` and `stacBaseUrl` fit in