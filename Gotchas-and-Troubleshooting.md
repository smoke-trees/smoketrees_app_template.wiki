# Gotchas & Troubleshooting

Sharp edges collected from the codebase's own documentation. Check here before filing an issue.

## Port 8090 must be free

A second [watch session](Development-Workflow) (or a running `stac server`, or any leftover process — both default to port `8090`) makes startup die with a raw `SocketException: Failed to create server socket … errno = 10048` rather than a friendly message.

**Fix:** stop the old session, or use `stac server --port 8099` when you only need a separately configured server. `stac watch` does not expose a port override.

## `stacBaseUrl` and `STAC_DEV_BASE_URL` are compile-time

Editing `urls.dart` needs a **full restart** of the spawned app (`q`, then relaunch) — a hot reload won't pick it up. Process env vars can't change `fromEnvironment` values either; only `--dart-define` can. See [Runtime Routing](Runtime-Routing).

## Deployment

Deployment is not configured in this template. `stac build` only creates local JSON under `stac/.build/`; publishing production screens and themes requires backend upload endpoints, authentication, and a release workflow that are still TODO. Use `stac watch` or `stac build` locally while those are being configured.

## Tailscale and development URL selection

`stac watch` attempts Tailscale Funnel first, then selects ADB reverse or a LAN URL when needed. If `tailscale` is unavailable or Funnel is not enabled, check `tailscale funnel status` and review the URL printed by the watcher. The same behavior applies to generated projects and the reference app; see [Development Workflow](Development-Workflow).

## Themes cost a hot restart

Editing `st_theme.dart` is a slower edit cycle than editing a screen, because themes are memoized at `Stac.initialize` time and require a full hot restart to re-resolve. See [Development Workflow](Development-Workflow).

## `stac watch` and `stac build` target the repo root by default

Both commands resolve the project from the **current working directory**, not a fixed repository root. `stac build` reads `lib/default_stac_options.dart` when present and otherwise uses `stac/` → `stac/.build/`; `stac build` also accepts `--project <dir>`. `stac watch` has **no `--project` flag** and currently uses `stac/` → `stac/.dev-build/`.

The repo has two `stac/` directories: the top-level `stac/lib/` (only the `hello_world` sample right now) and `example/stac/lib/` (the full reference app — `splash_page`, `sign_in`, `bottom_navigation`, `wildcard_page`, etc.). Run either command from the repo root and it will silently only ever build `hello_world` — no error, no warning, just no reference-app screens rebuilding.

**Fix:** work on the reference app from inside `example/`:

```sh
cd example
stac watch
```

or, for a one-off build:

```sh
stac build --project example
```

## Unpinned `stac` Git dependency

It tracks `main`, not a tag or commit. `flutter pub get` months from now may resolve a different Stac version than what you're developing against today. **Pin a commit SHA** if you need reproducible builds.

## A wrong `wildcardPage` value fails silently on screen

Passing a `wildcardPage` string that isn't a key in the children map renders `CustomErrorCard`, not a crash — because the key is only validated against the map at runtime. See [Wildcard Pages](Wildcard-Pages) for the full explanation and how the typed `StWildcardPageNavAction` avoids the three most common ways to trigger this.

## A parser or action export is not enough

The generator updates both the barrel export and the registry, but manual changes often update only the export. `Stac.initialize` can resolve a widget only when its parser is present in `parsers`, and can resolve an action only when its parser is present in `actionParsers`.

Check these items in order:

1. The model's `type` or action's `actionType` exactly matches the parser.
2. The generated `.g.dart` file exists and is current.
3. The model and parser are exported from the barrel.
4. The parser is in `parsers` or `actionParsers` passed to `Stac.initialize`.
5. The changed screen was rebuilt by `stac build` or the active watch session.

The generated `.g.dart` files should not be edited manually. Run `fvm dart run build_runner build --delete-conflicting-outputs` after changing a model.

## No-op edits don't trigger a reload

If a screen edit produces byte-identical JSON to what's already built, the watcher won't print a rebuild line or trigger a reload — the manifest hash gate suppresses no-op reloads. This is intentional, not a bug. Press `r` to force a reload anyway.

## Related pages

- [Development Workflow](Development-Workflow)
- [Runtime Routing](Runtime-Routing)
- [Wildcard Pages](Wildcard-Pages)
- [Custom Widgets](Custom-Widgets)
- [Custom Actions](Custom-Actions)