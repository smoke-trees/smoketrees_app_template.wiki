# Gotchas & Troubleshooting

Sharp edges collected from the codebase and CLI. Check here before filing an issue.

## Tailscale Funnel

| Problem | Resolution |
|---|---|
| `tailscale` is not recognized | Restart the terminal after installation or add Tailscale to `PATH` |
| Funnel is not enabled | Open the authorization URL from Tailscale and approve Funnel |
| `No serve config` | Run `tailscale funnel http://127.0.0.1:8090` once and complete authorization |
| Device cannot load the screen | Confirm the device has internet access and `stac watch` is still running |
| Port `8090` is in use | Stop the process using the port before starting the watcher |

If Tailscale is missing, `stac watch` exits before launching Flutter and prints the installation and setup instructions. Verify with:

```bash
tailscale funnel status
stac watch --help
```

## `mason make` did not run `flutter pub get` / `stac build`

The post-generation hook (`hooks/post_gen/hook.dart:1`) runs `flutter pub get`, `dart run build_runner build --delete-conflicting-outputs`, and `stac build` automatically. If `stac` was not on `PATH` during generation, install it and run `stac build` manually:

```bash
dart pub global activate --source git --git-path packages/stac_cli --git-ref main https://github.com/smoke-trees/st_sdui.git
stac build
```

## Port 8090 must be free

A second `stac watch` session (or any leftover process) makes startup fail with `SocketException: Failed to create server socket … errno = 10048` (Windows) / `EADDRINUSE` (macOS/Linux) rather than a friendly message. Pass `--port` if needed or kill the old session.

## Unpinned `stac` Git dependency

The template pins `stac` to `ref: main` (see [Package Configuration](Package-Configuration)). `flutter pub get` months later may resolve a different revision. **Pin a commit SHA** consistently across `stac` / `stac_core` / `stac_framework` / `stac_logger` if you need reproducible builds, then run `flutter pub get`.

## Themes cost a hot restart

Editing a theme DSL file is a slower cycle than editing a screen, because themes are memoized at `Stac.initialize` time and require a full hot restart to re-resolve.

## A parser or action export is not enough

The generator updates both the barrel export and the registry, but manual changes often update only the export. `Stac.initialize` can resolve a widget only when its parser is present in `parsers`, and an action only when its parser is present in `actionParsers`.

Check in order:

1. Model `type` / action `actionType` exactly matches the parser's `type` / `actionType`.
2. Generated `.g.dart` file exists and is current (`dart run build_runner build --delete-conflicting-outputs`).
3. Model and parser are exported from the barrel.
4. Parser is in `parsers` or `actionParsers` passed to `Stac.initialize` (`lib/stac_runtime/stac_registry.dart:1`).
5. Changed screen was rebuilt by `stac build` or the active `stac watch` session.

## A wrong `wildcardPage` value fails silently on screen

Passing a `wildcardPage` string that isn't a key in the children map renders `CustomErrorCard`, not a crash. Keep the map and the action call in the same PR. See [Wildcard Pages](Wildcard-Pages).

## Scaffold name validation

`create_stac_parser.dart:1` and `create_stac_action.dart:1` require `^[A-Z][A-Za-z0-9]*$` for `<Name>`. Extra path args reject `.`/`..`. The scripts patch the barrel after `wildcard_page_parser.dart` / `st_wildcard_page_nav_parser.dart` and the registry at `WildcardPageParser(),` / `StWildcardPageNavActionParser(),` via `_insertAfter` — verify the entry if you renamed those anchors.

## Do not edit generated files

Do not hand-edit `stac/.build/`, `stac/.dev-build/`, or any `.g.dart`. Re-run `stac build` / `stac watch` after DSL or model changes.

## Related pages

- [Development Workflow](Development-Workflow) — Tailscale setup
- [Runtime Routing](Runtime-Routing) — Funnel URL injection vs legacy `STAC_LOCAL_DEV`
- [Wildcard Pages](Wildcard-Pages)
- [Custom Widgets](Custom-Widgets)
- [Custom Actions](Custom-Actions)
