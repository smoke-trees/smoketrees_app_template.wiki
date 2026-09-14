# Custom Widgets (Scaffolding a Stac Parser)

Use a custom Stac parser when a widget must be described in server-driven JSON and rendered by Flutter. Keep ordinary, app-specific Flutter widgets in `lib/shared/` or the reference app. A parser is appropriate for a reusable JSON-safe primitive that can be used by screen DSL and by screens received from the backend.

Custom server-driven widgets use a **model + `.g.dart` + parser trio** under `lib/stac_runtime/widgets/`. The Dart scaffold exports the files from the package barrel, registers the parser, and runs code generation.

## Usage

Run this from the repository root:

```sh
dart run create_stac_parser.dart <Name> [category] [subdir...] [--inject-data]
```

| Argument | Meaning | Default |
|---|---|---|
| `<Name>` | Widget class name, for example `MyCard`. Becomes `st_my_card` files and type `st_my_card`. | Required |
| `[category]` | Grouping folder, for example `layout` or `controls`. | `layout` |
| `[subdir...]` | Extra nesting after the category. | None |
| `--inject-data` | Data-driven parser with `endpoint`/`items`/`actionKey` + `childTemplate` `{{key}}`, `FutureBuilder` (`_buildWithEndpoint` etc.) | off |

### Examples

```sh
dart run create_stac_parser.dart MyCard              # -> lib/stac_runtime/widgets/layout/my_card/
dart run create_stac_parser.dart ImageTile layout    # -> lib/stac_runtime/widgets/layout/image_tile/
dart run create_stac_parser.dart ChatBubble inbox    # -> lib/stac_runtime/widgets/inbox/chat_bubble/
dart run create_stac_parser.dart ProductList collections --inject-data  # data-driven (Dio + ActionRegistry)
```

## What it creates

Mirroring the existing `lib/stac_runtime/widgets/layout/material/` widget, the scaffold creates:

| File | Contents |
|---|---|
| `st_<snake>.dart` | `@JsonSerializable(explicitToJson: true)` `StacWidget` model with a `type` getter and `fromJson`/`toJson`. |
| `st_<snake>_parser.dart` | `StacParser<Name>` with `type`, `getModel`, and a `parse` placeholder. |
| `st_<snake>.g.dart` | Generated serialization code. Never edit it manually. |

The generator also:

1. Exports the model and parser from `lib/smoketrees_app_template.dart`.
2. Adds `NameParser()` to `parsers` in `lib/stac_runtime/stac_registry.dart`.
3. Runs `fvm dart run build_runner build --delete-conflicting-outputs` when FVM is available.

## Worked example: a primary button

`lib/stac_runtime/widgets/controls/main_button/` is the complete reference implementation. It separates the normal Flutter widget from the server-safe model and the parser:

- `main_button.dart` owns loading, disabled state, colors, padding, and tap handling.
- `st_main_button.dart` contains JSON-safe values such as `StacColor`, `StacTextStyle`, `StacEdgeInsets`, and `StacAction`.
- `st_main_button_parser.dart` resolves the model and creates `MainButton`.

Generate a starting point:

```sh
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

1. Add only JSON-safe fields to the model. Use Stac types for colors, text styles, edge insets, actions, and nested widgets instead of Flutter-only types.
2. Implement `parse` to resolve those values and return the ordinary Flutter widget.
3. Confirm the model export and `NameParser()` entry in the registry. An export alone does not register a parser with `Stac.initialize`.
4. Regenerate serialization after every model change:

```sh
fvm dart run build_runner build --delete-conflicting-outputs
```

5. Add the model to a screen DSL file, run `stac build` or `stac watch`, and verify the resulting `type` is handled by the running app.

If the widget renders as an error card, check the model `type`, parser `type`, barrel export, and registry before debugging the Flutter widget itself.

## Related pages

- [Custom Actions](Custom-Actions) — the equivalent scaffold for behavior
- [Project Structure](Project-Structure) — where reusable runtime code and the reference app live
