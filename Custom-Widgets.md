# Custom Widgets (Scaffolding a Stac Parser)

Use a custom Stac parser when a widget must be described in server-driven JSON and rendered by Flutter. Keep ordinary, app-specific Flutter widgets in `lib/shared/`. A parser is appropriate for a reusable JSON-safe primitive that can be used by screen DSL and by screens received from the backend.

Custom server-driven widgets use a **model + `.g.dart` + parser trio** under `lib/stac_runtime/widgets/`. The Dart scaffold exports the files from the package barrel, registers the parser, and runs code generation.

## Usage

```bash
dart run create_stac_parser.dart <Name> [category] [subdir...] [--inject-data]
```

| Argument | Meaning | Default |
|---|---|---|
| `<Name>` | Widget class name, `^[A-Z][A-Za-z0-9]*$`, e.g. `MyCard`. Becomes `st_my_card` files and `type: 'st_my_card'`. | Required |
| `[category]` | Grouping folder, e.g. `layout` or `controls`. | `layout` |
| `[subdir...]` | Extra nesting after the category. `.`/`..` rejected. | None |
| `--inject-data` | Generate a Dio + ActionRegistry + `inject_data.dart` parser with `endpoint`/`items`/`actionKey` | off |

### Examples

```bash
dart run create_stac_parser.dart MyCard              # -> lib/stac_runtime/widgets/layout/my_card/
dart run create_stac_parser.dart ImageTile layout    # -> lib/stac_runtime/widgets/layout/image_tile/
dart run create_stac_parser.dart ChatBubble inbox    # -> lib/stac_runtime/widgets/inbox/chat_bubble/
dart run create_stac_parser.dart ProductCard collections
dart run create_stac_parser.dart ProductList collections --inject-data
```

## What it creates

| File | Contents |
|---|---|
| `st_<snake>.dart` | `@JsonSerializable(explicitToJson: true)` `StacWidget` model with `type` getter and `fromJson`/`toJson`. |
| `st_<snake>_parser.dart` | `StacParser<Name>` with `type`, `getModel`, and `parse`. |
| `st_<snake>.g.dart` | Generated serialization code. Never edit manually. |

The generator also:

1. Exports the model and parser from the package barrel (after `wildcard_page_parser.dart`).
2. Adds `NameParser()` to `parsers` in `lib/stac_runtime/stac_registry.dart` (anchor `WildcardPageParser(),`).
3. Runs `fvm dart run build_runner build --delete-conflicting-outputs` when FVM is available; falls back to a placeholder `part of 'st_<snake>.dart';` (`create_stac_parser.dart:357`).

### Parser variants

- **Without `--inject-data`**: model has `StacWidget? child`; parser returns `SizedBox(child: model.child?.parse(context))` — simple composition.
- **With `--inject-data`**: model has `endpoint`/`items`/`actionKey` + `childTemplate` with `{{key}}` placeholders; parser is a `FutureBuilder` with branches `_buildWithAction` / `_buildWithEndpoint` / `_buildWithItems` / `_buildList` using `Dio` + `ActionRegistry` + `inject_data.dart`.

Always verify the `stac_registry.dart` entry was inserted. Every custom parser must be included in the lists passed to `Stac.initialize` — exporting is not sufficient by itself.

## Worked example: a primary button

`lib/stac_runtime/widgets/controls/main_button/` is a complete reference implementation separating the Flutter widget from the server-safe model and parser:

- `main_button.dart` owns loading, disabled state, colors, padding, tap handling.
- `st_main_button.dart` contains JSON-safe values (`StacColor`, `StacTextStyle`, `StacEdgeInsets`, `StacAction`).
- `st_main_button_parser.dart` resolves the model and creates `MainButton`.

Generate a starting point:

```bash
dart run create_stac_parser.dart PrimaryButton controls
```

Adapt the generated model to the fields your Flutter widget needs:

```dart
@JsonSerializable(explicitToJson: true)
class PrimaryButton extends StacWidget {
  const PrimaryButton({
    this.title,
    this.onPressed,
    this.color,
    this.textColor,
    this.disabled = false,
  });

  final String? title;
  final StacAction? onPressed;
  final StacColor? color;
  final StacColor? textColor;
  final bool disabled;

  @override
  String get type => 'st_primary_button';

  factory PrimaryButton.fromJson(Map<String, dynamic> json) =>
      _$PrimaryButtonFromJson(json);

  @override
  Map<String, dynamic> toJson() => _$PrimaryButtonToJson(this);
}
```

Implement the parser as the translation boundary between JSON and Flutter:

```dart
class PrimaryButtonParser extends StacParser<PrimaryButton> {
  @override
  String get type => 'st_primary_button';

  @override
  PrimaryButton getModel(Map<String, dynamic> json) =>
      PrimaryButton.fromJson(json);

  @override
  Widget parse(BuildContext context, PrimaryButton model) {
    return MainButton(
      title: model.title,
      disabled: model.disabled,
      color: model.color?.toColor(context),
      textColor: model.textColor?.toColor(context),
      onTap: () async {
        await model.onPressed?.parse(context);
      },
    );
  }
}
```

The DSL can use the parser-backed model like any other `StacWidget`:

```dart
PrimaryButton(
  title: 'Continue',
  color: StacColors.black,
  textColor: StacColors.white,
  onPressed: StacNavigateAction(
    routeName: 'profile',
    navigationStyle: NavigationStyle.push,
  ),
)
```

## Finish the implementation

After scaffolding:

1. Add only JSON-safe fields to the model. Use Stac types for colors, text styles, edge insets, actions, nested widgets.
2. Implement `parse` to resolve those values and return the ordinary Flutter widget.
3. Confirm the model export and `NameParser()` entry in the registry. An export alone does not register a parser with `Stac.initialize`.
4. Regenerate serialization after every model change:

```bash
dart run build_runner build --delete-conflicting-outputs
# or
fvm dart run build_runner build --delete-conflicting-outputs
```

5. Add the model to a screen DSL file, run `stac build` or `stac watch`, and verify the resulting `type` is handled by the running app.

If the widget renders as an error card, check the model `type`, parser `type`, barrel export, and registry before debugging the Flutter widget itself.

## Related pages

- [Custom Actions](Custom-Actions) — the equivalent scaffold for behavior
- [Project Structure](Project-Structure) — where reusable runtime code lives
- [CLI Reference](CLI-Reference) — generator commands
