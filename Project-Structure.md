# Project Structure

## Full layout

```
smoketrees_app_template/
├── stac/                       # Stac DSL — screens & themes as Dart
│   ├── st_theme.dart            #   @StacThemeRef(name: 'main_theme')
│   ├── st_splash_page.dart
│   ├── hello_world.dart         #   helper, no annotation
│   ├── auth/                     #   sign_in, sign_up
│   ├── bottom_navigation/
│   ├── wildcard_page/           #   wildcard_page + pages/{page1,page2}
│   └── test page/                #   note: directory name contains a space
│   ├── .build/                  # stac build output
│   └── .dev-build/               # watch output (dev loop)
├── lib/
│   ├── shared/                  # reusable common Flutter widgets
│   ├── core/                     # support required by common widgets
│   ├── features/auth/            # common-widget dependency closure
│   ├── features/splash/          # common-widget dependency closure
│   ├── theme/
│   └── utils/
├── example/
│   └── lib/
│       ├── main.dart             # Hive init → Stac.initialize → StacApp
│       ├── app/                   # routes, navigation, bindings, options
│       ├── stac_runtime/         # example Stac models, parsers, and actions
│       └── features/             # counter and to-do examples
├── .stac/manifest.json            # build ledger (version/hash per screen/theme)
├── .fvmrc                         # Flutter 3.44.0
├── create_stac_parser.dart        # scaffold a custom Stac widget parser
├── create_stac_action.dart        # scaffold a custom Stac action parser
└── pubspec.yaml
```

> **The `example/` folder is the reference app.** It contains the runnable app, routes, backend integration, feature modules, and examples of Stac models, parsers, and actions. Replace it as a unit when creating your product, while keeping reusable runtime code in root `lib/`.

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

| Screen | DSL entry file | Notes |
|---|---|---|
| `splash_page` | `stac/st_splash_page.dart` | Home route. Waits ~5s, then routes to `sign_in` or `bottom_navigation` depending on whether a user is in Hive. |
| `sign_in` | `stac/auth/st_sign_in_page.dart` | Thin wrapper returning `SignInModel`; the real form is `example/lib/features/auth/sign_in/sign_in_page.dart` → `/user/sign-in`. |
| `sign_up` | `stac/auth/st_sign_up_page.dart` | `/user/sign-up`; reads tokens from a nested `result.tokens`. |
| `bottom_navigation` | `stac/bottom_navigation/st_bottom_navigation_bar.dart` | 5-tab shell (`StCustomBottomBar` + `StPageView`). Tab 2 is the DSL showcase: reorderable to-do list with swipe actions, animations, conditional styling. |
| `wildcard_page` | `stac/wildcard_page/wildcard_page.dart` | One route hosting many sub-pages, selected at runtime by a `wildcardPage` argument. See [Wildcard Pages](Wildcard-Pages). |
| `profile_test_page` | `stac/test page/profile_test_page.dart` | Placeholder. |
| `main_theme` (theme) | `stac/st_theme.dart` | App theme. Editing it forces a hot restart. |

`stac/hello_world.dart`, `stac/bottom_navigation/st_to_do_list_view.dart`, and `stac/wildcard_page/pages/*.dart` carry no `@StacScreen`/`@StacThemeRef` annotation — they're composition helpers inlined into their parent screen, so they don't produce JSON of their own.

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

- [Custom Widgets](Custom-Widgets) and [Custom Actions](Custom-Actions) — extending `lib/stac_runtime/`
- [Wildcard Pages](Wildcard-Pages) — shipping new pages without an app release
- [Runtime Routing](Runtime-Routing) — how `backendUrl` and `stacBaseUrl` fit in
