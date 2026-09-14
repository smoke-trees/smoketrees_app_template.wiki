# Custom Actions (Scaffolding a Stac Action)

Use a typed custom action when behavior must be triggerable from server-driven JSON as well as from Dart DSL. Actions follow the same **model + `.g.dart` + parser** pattern as widgets, but live under `lib/stac_runtime/actions/`.

## Usage

```bash
dart run create_stac_action.dart <Name> [category] [subdir...]
```

| Argument | Meaning |
|---|---|
| `<Name>` | `^[A-Z][A-Za-z0-9]*$`, e.g. `SubmitOrder` → `st_submit_order_action.dart`, `actionType: 'st_submit_order'` (actually `snake_case`) |
| `[category]` | Grouping folder, default `actions` |
| `[subdir...]` | Extra nesting after the category. `.`/`..` rejected. |

No `--inject-data` flag for actions.

### Examples

```bash
dart run create_stac_action.dart SubmitOrder               # -> lib/stac_runtime/actions/actions/submit_order/
dart run create_stac_action.dart SubmitOrder checkout      # -> lib/stac_runtime/actions/checkout/submit_order/
```

## What it creates

| File | Contents |
|---|---|
| `st_<snake>_action.dart` | `@JsonSerializable` `StacAction` model with `actionType` getter |
| `st_<snake>_action_parser.dart` | `StacActionParser<St<Name>Action>` with `getModel` + `onCall(BuildContext, model)` stub |
| `st_<snake>_action.g.dart` | Generated serialization code. Never edit manually. |

The generator also:

1. Exports the model and parser from the package barrel (after `st_wildcard_page_nav_parser.dart`).
2. Adds `St<Name>ActionParser()` to `actionParsers` in `lib/stac_runtime/stac_registry.dart` (anchor `StWildcardPageNavActionParser(),`).
3. Runs `fvm dart run build_runner build --delete-conflicting-outputs` when FVM is available (`create_stac_action.dart:157`).

Example: `SubmitOrder` → `st_submit_order_action.dart` / `st_submit_order_action_parser.dart` / `st_submit_order_action.g.dart` under `lib/stac_runtime/actions/<category>/<snake>/` with `StSubmitOrderAction extends StacAction` and `StSubmitOrderActionParser extends StacActionParser`.

Always verify the `stac_registry.dart` entry was inserted. Exporting is not sufficient — the parser must be in `actionParsers` passed to `Stac.initialize`.

## Worked example: open a profile

Generate the action skeleton:

```bash
dart run create_stac_action.dart OpenProfile navigation
```

The generated class is `StOpenProfileAction`, its JSON `actionType` is `open_profile`, files under `lib/stac_runtime/actions/navigation/open_profile/`.

Add typed data to the model:

```dart
@JsonSerializable(explicitToJson: true)
class StOpenProfileAction extends StacAction {
  const StOpenProfileAction({required this.userId});

  final String userId;

  @override
  String get actionType => 'open_profile';

  factory StOpenProfileAction.fromJson(Map<String, dynamic> json) =>
      _$StOpenProfileActionFromJson(json);

  @override
  Map<String, dynamic> toJson() => _$StOpenProfileActionToJson(this);
}
```

Implement `onCall` in the parser. Dispatch through `Stac.onCallFromJson` so JSON-triggered and Dart-triggered actions use the same pipeline:

```dart
class StOpenProfileActionParser
    extends StacActionParser<StOpenProfileAction> {
  const StOpenProfileActionParser();

  @override
  String get actionType => 'open_profile';

  @override
  StOpenProfileAction getModel(Map<String, dynamic> json) =>
      StOpenProfileAction.fromJson(json);

  @override
  Future<void> onCall(
    BuildContext context,
    StOpenProfileAction action,
  ) async {
    final navigate = StacNavigator.pushStac(
      'profile',
      arguments: {'userId': action.userId},
    );
    await Stac.onCallFromJson(navigate.toJson(), context);
  }
}
```

Use it from a server-driven button:

```dart
StMainButton(
  title: 'Open profile',
  onPressed: StOpenProfileAction(userId: userId),
)
```

The final flow is:

1. DSL creates a typed action.
2. `stac build` serializes it with `actionType: "open_profile"`.
3. Runtime resolves that value through `StOpenProfileActionParser`.
4. Parser performs the application behavior through the Stac action pipeline.

## Finish the registration

After scaffolding:

1. Add required, typed fields to the model.
2. Implement `onCall` in the parser. Keep network/services in the app layer; the parser translates the Stac action into those services.
3. Confirm `StOpenProfileActionParser()` is in the `actionParsers` list passed to `Stac.initialize`.
4. Regenerate serialization:

```bash
fvm dart run build_runner build --delete-conflicting-outputs
```

## Two action mechanisms

This template contains two ways to wire behavior:

1. **Typed `StacActionParser`s**, under `lib/stac_runtime/actions/`. Use this for reusable or server-driven behavior.
2. **String-keyed callbacks** (e.g. `ActionRegistry` with `actionKey`). Use only for simple, app-local callbacks that do not need typed JSON data.

Prefer a typed action for API calls, form submissions, navigation with arguments, dialogs, analytics, and behavior shared by multiple screens. See `lib/stac_runtime/actions/wildcard_page_nav/` for a complete production example.

## Related pages

- [Custom Widgets](Custom-Widgets) — the equivalent scaffold for layout
- [Wildcard Pages](Wildcard-Pages) — a complete custom action example
- [Hooks](https://github.com/smoke-trees/smoketrees_app_template/blob/main/hooks/post_gen/hook.dart) — post_gen runs build_runner automatically
