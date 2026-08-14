# Custom Widgets (Scaffolding a Stac Parser)

Custom server-driven widgets use a **model + `.g.dart` + parser trio**. The scaffold places new DSL primitives under **root `lib/stac_runtime/widgets/`**, exports them from the `smoketrees_app_template` barrel, and registers them in `lib/stac_runtime/stac_registry.dart`.

The root-level `create_stac_parser.sh` script scaffolds all of it in one command instead of five hand-written files.

## Usage

```sh
# from the repository root
./create_stac_parser.sh <Name> [category] [subdir...]
```

| Argument | Meaning | Default |
|---|---|---|
| `<Name>` | Widget class name, e.g. `MyCard`. Becomes `st_my_card` files, type `st_my_card`. | — |
| `[category]` | Grouping folder, e.g. `layout`. | `layout` |
| `[subdir...]` | Extra nesting, e.g. `layout custom`. | *none* |

### Examples

```sh
./create_stac_parser.sh MyCard              # → lib/stac_runtime/widgets/layout/my_card/
./create_stac_parser.sh ImageTile layout    # → lib/stac_runtime/widgets/layout/image_tile/
./create_stac_parser.sh ChatBubble inbox    # → lib/stac_runtime/widgets/inbox/chat_bubble/
```

## What it creates

Mirroring the existing `material` widget (`lib/stac_runtime/widgets/layout/material/`), each scaffold creates:

| File | Contents |
|---|---|
| `st_<snake>.dart` | `@JsonSerializable(explicitToJson: true)` `StacWidget` model with a `type` getter, `fromJson`/`toJson`, and a `child` field. |
| `st_<snake>_parser.dart` | `StacParser<Name>` with `type`, `getModel`, and a `parse` placeholder to fill in. |
| `st_<snake>.g.dart` | Generated-code header; `build_runner` fills it in. |

## What it does automatically

1. Exports the model and parser from `lib/smoketrees_app_template.dart` (the barrel the registry imports).
2. Appends `NameParser()` to the `parsers` list in `lib/stac_runtime/stac_registry.dart`.
3. Runs `fvm dart run build_runner build --delete-conflicting-outputs` to generate the real `.g.dart` — or prints the command instead if `fvm` isn't on `PATH`.

## After scaffolding

1. Implement the widget's fields in the model.
2. Implement the render logic in the parser's `parse` method.
3. Re-run `flutter pub run build_runner build` on any later model change.

See `lib/stac_runtime/widgets/layout/material/` for a complete reference implementation.

## Related pages

- [Custom Actions](Custom-Actions) — the equivalent scaffold for behavior instead of layout
- [Project Structure](Project-Structure) — where `lib/stac_runtime/` sits relative to the rest of the repo
