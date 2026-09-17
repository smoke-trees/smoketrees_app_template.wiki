# Gotchas & Troubleshooting

Sharp edges collected from the codebase's own documentation. Check here before filing an issue.

## Port 8090 must be free

A second [watch session](Development-Workflow) (or a running `stac server`, or any leftover process — both default to port `8090`) makes startup die with a raw `SocketException: Failed to create server socket … errno = 10048` rather than a friendly message.

**Fix:** pass `--port 8099`, or find and kill the old session.

## `stacBaseUrl` and `STAC_LOCAL_DEV` are compile-time

Editing `urls.dart` needs a **full restart** of the spawned app (`q`, then relaunch) — a hot reload won't pick it up. Process env vars can't change `fromEnvironment` values either; only `--dart-define` can. See [Runtime Routing](Runtime-Routing).

## Deployment (generated Mason projects vs this repo)

- **This repo (reference app):** `stac build` only creates local JSON under `stac/.build/`; deployment is TODO (needs `POST /screens`/`POST /themes` endpoints, auth, release verification). Use `stac watch`/`stac build` locally.
- **Generated Mason projects:** `stac deploy` is supported via the Stac service — see [Build & Deploy](Build-and-Deploy) for `stac login`/`init`/`deploy` and `~/.stac/.env` keys (`STAC_BASE_API_URL`, `STAC_GOOGLE_CLIENT_ID`, etc.) from the README.

## Tailscale note (generated projects)

Generated projects use `tailscale funnel http://127.0.0.1:8090` for `stac watch` (see [Development Workflow](Development-Workflow)). If `tailscale` missing, `stac watch` exits with setup instructions; check `tailscale funnel status`. This supplements the LAN `0.0.0.0:8090` flow documented below for the reference app.

## Port mismatch in the fallback default

The watch server defaults to port `8090`, but `urls.dart`'s `STAC_DEV_PORT` fallback default is `8070`. This only matters if the `--dart-define` goes missing somehow — the watch session always passes the real port, so in normal use this is invisible.

## Themes cost a hot restart

Editing `st_theme.dart` is a slower edit cycle than editing a screen, because themes are memoized at `Stac.initialize` time and require a full hot restart to re-resolve. See [Development Workflow](Development-Workflow).

## `stac watch` and `stac build` target the repo root by default

Both commands resolve `stac/` and `lib/` relative to the **current working directory**, not a fixed project root. `stac build` accepts `--project <dir>` to point elsewhere; `stac watch` has **no such flag**.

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