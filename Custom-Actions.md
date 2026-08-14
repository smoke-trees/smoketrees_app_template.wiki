# Custom Actions (Scaffolding a Stac Action)

Actions follow the same model + `.g.dart` + parser pattern as widgets, but under **root `lib/stac_runtime/actions/`**. `create_stac_action.sh` scaffolds the trio, exports them from the barrel, and registers the parser in the `actionParsers` list.

## Usage

```sh
# from the repository root
./create_stac_action.sh <Name> [category] [subdir...]
```

### Examples

```sh
./create_stac_action.sh SubmitOrder               # → lib/stac_runtime/actions/actions/submit_order/
./create_stac_action.sh SubmitOrder checkout      # → lib/stac_runtime/actions/checkout/submit_order/
```

## What it creates

| File | Contents |
|---|---|
| `st_<snake>_action.dart` | `@JsonSerializable` `StacAction` model with an `actionType` getter. |
| `st_<snake>_action_parser.dart` | `StacActionParser<St<Name>Action>` with an `onCall` placeholder. |
| `st_<snake>_action.g.dart` | Generated-code header; `build_runner` fills it in. |

Mirroring `lib/stac_runtime/actions/wildcard_page_nav/`, the generated model extends `StacAction` and the parser extends `StacActionParser<St<Name>Action>`. Dispatch through `Stac.onCallFromJson` (as `StWildcardPageNavActionParser` does) so behavior is identical whether the action is triggered from JSON or from imperative Dart code.

## What it does automatically

1. Exports both files from the barrel.
2. Registers the parser in the `actionParsers` list in `lib/stac_runtime/stac_registry.dart`.
3. Runs `build_runner` to generate the real `.g.dart`.

## After scaffolding

1. Fill in the model's fields.
2. Implement the `onCall` body in the parser.
3. Run `build_runner` again after any later model change.

See `lib/stac_runtime/actions/wildcard_page_nav/` for a complete reference implementation — it's also documented in depth on the [Wildcard Pages](Wildcard-Pages) page.

## The two action mechanisms in this repo

This template actually has **two** coexisting ways to wire up behavior:

1. **Proper `StacActionParser`s** — under `example/lib/stac_runtime/actions/` (`to_do/{delete,reorder,toggle}`, `wildcard_page_nav/`). This is what `create_stac_action.sh` scaffolds.
2. **`action_registry.dart`** — a string-keyed callback map (`hello_world`, `back_profile_test_page`, `go_to_tab_1`) used by `StMainButton` via an `actionKey` string. Simpler, but untyped and not code-generated.

Prefer the typed `StacActionParser` route for anything beyond a trivial one-off callback.

## Related pages

- [Custom Widgets](Custom-Widgets) — the equivalent scaffold for layout instead of behavior
- [Wildcard Pages](Wildcard-Pages) — a fully worked example of a custom action (`StWildcardPageNavAction`)
