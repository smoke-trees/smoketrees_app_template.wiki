# Screens

Screens already built in this template, and how they're wired up.

| Screen | DSL entry file | Notes |
|---|---|---|
| `splash_page` | `stac/example/st_splash_page.dart` | Home route. Waits ~5s, then routes to `sign_in` or `bottom_navigation` depending on whether a user is in Hive. |
| `sign_in` | `stac/example/auth/st_sign_in_page.dart` | Thin wrapper returning `SignInModel`; the real form is `example/lib/features/auth/sign_in/sign_in_page.dart` → `/user/sign-in`. |
| `sign_up` | `stac/example/auth/st_sign_up_page.dart` | `/user/sign-up`; reads tokens from a nested `result.tokens`. |
| `bottom_navigation` | `stac/example/bottom_navigation/st_bottom_navigation_bar.dart` | 5-tab shell (`StCustomBottomBar` + `StPageView`). Tab 2 is the DSL showcase: reorderable to-do list with swipe actions, animations, conditional styling. |
| `wildcard_page` | `stac/example/wildcard_page/wildcard_page.dart` | One route hosting many sub-pages, selected at runtime by a `wildcardPage` argument. See [Wildcard Pages](Wildcard-Pages). |
| `profile_test_page` | `stac/example/test page/profile_test_page.dart` | Placeholder. |
| `main_theme` (theme) | `stac/example/st_theme.dart` | App theme. Editing it forces a hot restart. |

## Files with no JSON output

`stac/example/hello_world.dart`, `stac/example/bottom_navigation/st_to_do_list_view.dart`, and `stac/example/wildcard_page/pages/*.dart` carry no `@StacScreen`/`@StacThemeRef` annotation — they're composition helpers inlined into their parent screen, so they don't produce JSON of their own.

## Every reachable route must be registered

Screen JSON ships over the air, but **route names do not**. Every reachable route has to exist in `example/lib/app/app_pages.dart`:

```dart
static final Map<String, Widget Function(BuildContext)> stacPages = {
  'bottom_navigation': (p0) => Stac(routeName: 'bottom_navigation'),
  'sign_in':           (p0) => Stac(routeName: 'sign_in'),
  'wildcard_page':     (p0) => Stac(routeName: 'wildcard_page'),
  …
};
```

Adding a brand-new named screen means editing app code (a rebuild + release). If you want to ship new pages *without* an app release, use [Wildcard Pages](Wildcard-Pages) instead.

## Related pages

- [Development Workflow](Development-Workflow) — editing a screen and seeing it hot-reload
- [Wildcard Pages](Wildcard-Pages) — shipping new pages without touching `app_pages.dart`
- [Custom Widgets](Custom-Widgets) / [Custom Actions](Custom-Actions) — extending what a screen can express
