# Project Structure

## Full layout

```
smoketrees_app_template/
├── stac/                       # Stac DSL — screens & themes as Dart
│   ├── example/
│   │   ├── st_theme.dart       #   @StacThemeRef(name: 'main_theme')
│   │   ├── st_splash_page.dart
│   │   ├── hello_world.dart    #   helper, no annotation
│   │   ├── auth/                #   sign_in, sign_up
│   │   ├── bottom_navigation/
│   │   ├── wildcard_page/       #   wildcard_page + pages/{page1,page2}
│   │   └── test page/           #   note: directory name contains a space
│   ├── .build/                  # stac.exe build output (deploy pipeline)
│   └── .dev-build/               # watch output (dev loop)
├── lib/
│   ├── shared/                  # reusable common Flutter widgets
│   ├── core/                     # support required by common widgets
│   ├── features/auth/            # common-widget dependency closure
│   ├── features/splash/          # common-widget dependency closure
│   ├── theme/
│   ├── stac_runtime/widgets/     # DSL primitive models/parsers (root-level)
│   ├── stac_runtime/actions/     # DSL action models/parsers (root-level)
│   └── utils/
├── example/
│   └── lib/
│       ├── main.dart             # Hive init → Stac.initialize → StacApp
│       ├── app/                   # routes, navigation, bindings, options
│       ├── core/
│       ├── features/               # counter and to-do examples
│       ├── shared/                 # example-specific UI (buttons, cards, dialogs, fields...)
│       ├── stac_runtime/           # example-specific parser/action composition
│       └── utils/
├── stac_cli/                     # the CLI + watch tool (separate Dart package)
│   ├── bin/stac_cli.dart          #   stac build/deploy/init/… entrypoint
│   ├── bin/stac_watch.dart        #   watch-loop entrypoint (dart run)
│   └── lib/watch/                  #   server, watcher, process controller, key_commands, manifest
├── .stac/manifest.json            # build ledger (version/hash per screen/theme)
├── .fvmrc                         # Flutter 3.44.0
├── build_stac.bat                 # compile stac.exe with baked-in API URL
├── create_stac_parser.sh          # scaffold a custom Stac widget parser
├── create_stac_action.sh          # scaffold a custom Stac action parser
└── pubspec.yaml
```

> ⚠️ **Only delete `example/` if you're not using any of its custom widgets.** It contains dozens of reusable widgets under `example/lib/shared/` (buttons, cards, dialogs, fields, pages, players, chips, app-wide widgets), the example Stac models/parsers/actions under `example/lib/stac_runtime/` and `example/lib/features/`, and the runnable app itself. Those widgets can be copied or imported into the main `lib/` folder. If your project still depends on any of them, removing `example/` breaks the app, the watch loop, and the deploy pipeline.

## Ownership rule (where new code goes)

| Kind of code | Location |
|---|---|
| Reusable Flutter widgets, Stac models/parsers, editable themes | root `lib/` |
| Application features, routes, controllers, backend integrations, app-specific widgets | `example/lib/` |
| Deployable Stac screens and themes | `example/stac/lib/` |

## Key flows

- **Dart → JSON.** `stac build` and the watch loop each run an annotated function in a temp wrapper and `jsonEncode` the resulting `StacWidget`. The **annotation argument** (`screenName: "…"`), not the filename, becomes the screen name.
- **JSON → UI.** `example/lib/main.dart` calls `Stac.initialize(baseUrl: AppUrls.stacBaseUrl, …)` with every parser from `example/lib/stac_runtime/stac_registry.dart`. `example/lib/app/app_pages.dart` maps `splash_page`, `bottom_navigation`, `sign_in`, `sign_up` to `Stac(routeName:)`.
- **Custom widgets.** Reusable common Flutter widgets remain in `lib/shared/`. DSL primitives live in `lib/stac_runtime/widgets/`; each is a model + `.g.dart` + parser trio. See [Custom Widgets](Custom-Widgets).
- **Actions.** Two mechanisms coexist: proper `StacActionParser`s under `example/lib/stac_runtime/actions/` (`to_do/{delete,reorder,toggle}`, `wildcard_page_nav/`), and `action_registry.dart`, a string-keyed callback map (`hello_world`, `back_profile_test_page`, `go_to_tab_1`) used by `StMainButton` via `actionKey`.
- **Runtime data.** Controllers hit the backend via `backendDio` (`/to-do`, `/user/sign-in`, `/application-settings`, …) and publish changes through `StDataRefreshController`, so server-driven lists patch in place instead of refetching.

## Example: screens already built in `example/`

| Screen | DSL entry file | Notes |
|---|---|---|
| `splash_page` | `stac/example/st_splash_page.dart` | Home route. Waits ~5s, then routes to `sign_in` or `bottom_navigation` depending on whether a user is in Hive. |
| `sign_in` | `stac/example/auth/st_sign_in_page.dart` | Thin wrapper returning `SignInModel`; the real form is `example/lib/features/auth/sign_in/sign_in_page.dart` → `/user/sign-in`. |
| `sign_up` | `stac/example/auth/st_sign_up_page.dart` | `/user/sign-up`; reads tokens from a nested `result.tokens`. |
| `bottom_navigation` | `stac/example/bottom_navigation/st_bottom_navigation_bar.dart` | 5-tab shell (`StCustomBottomBar` + `StPageView`). Tab 2 is the DSL showcase: reorderable to-do list with swipe actions, animations, conditional styling. |
| `wildcard_page` | `stac/example/wildcard_page/wildcard_page.dart` | One route hosting many sub-pages, selected at runtime by a `wildcardPage` argument. See [Wildcard Pages](Wildcard-Pages). |
| `profile_test_page` | `stac/example/test page/profile_test_page.dart` | Placeholder. |
| `main_theme` (theme) | `stac/example/st_theme.dart` | App theme. Editing it forces a hot restart. |

`stac/example/hello_world.dart`, `stac/example/bottom_navigation/st_to_do_list_view.dart`, and `stac/example/wildcard_page/pages/*.dart` carry no `@StacScreen`/`@StacThemeRef` annotation — they're composition helpers inlined into their parent screen, so they don't produce JSON of their own.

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