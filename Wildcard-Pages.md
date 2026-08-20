# Wildcard Pages: One Route, Many Screens

## Why this exists

Screen JSON ships over the air, but **route names do not** — every reachable route has to exist in `example/lib/app/app_pages.dart`. A brand-new screen name means editing app code, which means a rebuild and a store release. That's fine for planned work, but useless for the two cases where server-driven UI actually earns its keep:

- **Special events** — a sale banner, a campaign landing page, a one-off announcement that has to be live this week and gone next week.
- **Any page you don't want to spend an app update on** — a T&C revision, a new help article, a page that only exists for one cohort.

`wildcard_page` is the pre-registered route that absorbs all of these. It's one route in `app_pages.dart` that hosts an arbitrary number of sub-pages, so the generated JSON can be updated without adding a native route or app release once backend delivery is configured.

## How it works

`WildcardPageModel` holds a **map of named children** rather than a single body, and the parser picks one at runtime from the route arguments:

```dart
// lib/stac_runtime/widgets/layout/wildcard_page/wildcard_page_parser.dart
final arg = ModalRoute.of(context)?.settings.arguments;
if (arg is Map<String, dynamic> && arg.containsKey('wildcardPage')) {
  return model.children[arg['wildcardPage']]?.parse(context) ??
      CustomErrorCard(error: 'Unexpected error in parsing');
}
return CustomErrorCard(error: 'No widgets added or argumentIndex is null');
```

The DSL side stays flat — one file per sub-page, composed into the map:

```dart
// example/stac/lib/wildcard_page/wildcard_page.dart
@StacScreen(screenName: "wildcard_page")
StacWidget wildcardPage() =>
    WildcardPageModel(children: {'page1': page1(), 'page2': page2()});
```

Adding `'summer_sale': summerSale()` to that map and building the JSON is the local "new page" flow — no `app_pages.dart` edit. Backend delivery remains a documented TODO; see [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting).

## Why there's a dedicated action

Selecting a sub-page depends on one magic string arriving in the route arguments. Done by hand it looks like this:

```dart
// works, but every call site can silently get it wrong
onPressed: StacNavigator.pushStac(
  'wildcard_page',
  arguments: {'wildcardPage': 'page2'},
)
```

Three ways to break this with **no compile error and no runtime exception** — just the error card:
- Misspell the `'wildcardPage'` key.
- Forget `arguments` entirely.
- Use a navigation style whose `StacNavigator` helper doesn't accept `arguments` (`pushReplacementStac` and `pushAndRemoveAllStac` don't).

The failure shows up as a blank/error page when the generated screen is consumed — the worst place to find it.

`StWildcardPageNavAction` removes the choice. The key is written once inside the action, `wildcardPage` is a **required typed field**, and the navigation style is an **enum** instead of a hand-assembled `arguments` map:

```dart
// example/stac/lib/wildcard_page/pages/page1.dart
onPressed: StWildcardPageNavAction(
  navigationType: WildcardPageNavType.push,
  wildcardPage: 'page2',
)
```

Forget `wildcardPage` and it no longer compiles. The action injects it for **every** navigation type:

```dart
Map<String, dynamic> get navigationArguments => {
  ...?arguments,                 // caller extras, optional
  'wildcardPage': wildcardPage,  // always present, always last
};
```

`WildcardPageNavType` covers `push`, `pushReplacement`, `pushAndRemoveAll`, `pushNamed`, `pushNamedAndRemoveAll`, `pushReplacementNamed`, `pop`, `popAll`. The push variants all carry the merged arguments — including the two whose `StacNavigator` helpers can't, which the parser builds as `StacNavigateAction` directly. `pop`/`popAll` take no arguments by nature. Dispatch goes through `Stac.onCallFromJson`, the same pipeline the built-in `navigate` action uses, so behavior is identical whether triggered from JSON or Dart.

The destination route is hardcoded to `'wildcard_page'` in the parser — deliberately. This action has exactly one job, so there's no `routeName` to get wrong.

## The files

| File | Role |
|---|---|
| `lib/stac_runtime/widgets/layout/wildcard_page/wildcard_page.dart` | `WildcardPageModel` — `@JsonSerializable`, type `st_wildcard_page`, holds `Map<String, StacWidget> children`. |
| `lib/stac_runtime/widgets/layout/wildcard_page/wildcard_page_parser.dart` | `WildcardPageParser` — picks the child from `arguments['wildcardPage']`. |
| `lib/stac_runtime/actions/wildcard_page_nav/st_wildcard_page_nav.dart` | `StWildcardPageNavAction` + `WildcardPageNavType` — `@JsonSerializable`, actionType `wildcard_page_nav`. |
| `lib/stac_runtime/actions/wildcard_page_nav/st_wildcard_page_nav_parser.dart` | `StWildcardPageNavActionParser` — maps the enum to a `StacNavigateAction` and dispatches. |
| `example/stac/lib/wildcard_page/wildcard_page.dart` | DSL entry, `@StacScreen(screenName: "wildcard_page")`. |
| `example/stac/lib/wildcard_page/pages/*.dart` | One unannotated builder per sub-page. |

Both parsers are registered in `lib/stac_runtime/stac_registry.dart` (`WildcardPageParser()` in `parsers`, `StWildcardPageNavActionParser()` in `actionParsers`).

## Adding a sub-page

1. Create `example/stac/lib/wildcard_page/pages/<name>.dart` returning a `StacWidget` (no annotation — it's a helper, not a screen).
2. Add it to the map in `wildcard_page.dart`: `'<name>': <name>()`.
3. Navigate to it with `StWildcardPageNavAction(wildcardPage: '<name>')`.
4. Run `stac build` (or `stac watch`) **from inside `example/`** — from the repo root neither command will see this file. Backend delivery is not configured yet.

Only step 4 reaches production. Steps 1–3 are DSL, so nothing here needs an app release.

## JSON shape

```json
{
  "actionType": "wildcard_page_nav",
  "navigationType": "push",
  "wildcardPage": "page2",
  "arguments": { "anyKey": "anyValue" }
}
```

`navigationType` is decoded leniently — an unknown value falls back to `push` rather than throwing, so a stale or hand-edited payload degrades instead of crashing.

## Gotchas

- **A wrong `wildcardPage` value renders `CustomErrorCard`, not an exception.** The key is validated against the children map at runtime only, so a name that doesn't exist in the map fails quietly on screen. Keep the map and the action call in the same PR.
- **`children` is serialized in full.** Every sub-page ships inside one `wildcard_page` JSON payload on every fetch. It's one route, so it's one document — split into a second wildcard route if a page group ever gets genuinely large.
- **Deep links still need a real route.** `wildcard_page` is reachable by name, but a specific sub-page isn't addressable from outside the app unless you pass the argument yourself.

## Related pages

- [Project Structure](Project-Structure#example-screens-already-built-in-example) — how `wildcard_page` fits among the other registered routes
- [Custom Actions](Custom-Actions) — the general scaffold `StWildcardPageNavAction` is an example of
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — backend delivery TODO