# Gotchas & Troubleshooting

Sharp edges collected from the codebase's own documentation. Check here before filing an issue.

## Port 8090 must be free

A second [watch session](Development-Workflow) (or any leftover process) makes startup die with a raw `SocketException: Failed to create server socket … errno = 10048` rather than a friendly message.

**Fix:** pass `--port 8099`, or find and kill the old session.

## `stacBaseUrl` and `STAC_LOCAL_DEV` are compile-time

Editing `urls.dart` needs a **full restart** of the spawned app (`q`, then relaunch) — a hot reload won't pick it up. Process env vars can't change `fromEnvironment` values either; only `--dart-define` can. This is also why the `STAC_BASE_API_URL` env var in `.vscode/launch.json` has no effect on the running app — see [Runtime Routing](Runtime-Routing).

## `stac deploy` has no backend endpoint to talk to yet

The deploy pipeline is **not configured out of the box** — the template ships without the backend-side deploy endpoints, so `stac deploy` fails with upload errors until you create them. The CLI POSTs each JSON in `stac/.build/screens/` to `${STAC_BASE_API_URL}/screens` and each JSON in `stac/.build/themes/` to `${STAC_BASE_API_URL}/themes`, with payloads like `{projectId, screenName, stacJson}` / `{projectId, themeName, themeJson}`.

Before `stac deploy` can succeed, you need to:

1. **Create the deploy method** — implement `POST ${STAC_BASE_API_URL}/screens` and `POST ${STAC_BASE_API_URL}/themes` on your backend to persist the uploaded JSON for the project.
2. **Set `STAC_BASE_API_URL`** (see [Build & Deploy](Build-and-Deploy)) — otherwise deploy throws `Missing required environment variable: STAC_BASE_API_URL`.
3. **Have a `lib/default_stac_options.dart` with a `projectId`** — deploy reads it from that file and aborts if missing (`Run "stac init" first.`).

The CLI's auth check is currently disabled (commented out), so `stac deploy` runs without requiring `stac login` — but it still needs the endpoints above.

## Port mismatch in the fallback default

The watch server defaults to port `8090`, but `urls.dart`'s `STAC_DEV_PORT` fallback default is `8070`. This only matters if the `--dart-define` goes missing somehow — the watch session always passes the real port, so in normal use this is invisible.

## Themes cost a hot restart

Editing `st_theme.dart` is a slower edit cycle than editing a screen, because themes are memoized at `Stac.initialize` time and require a full hot restart to re-resolve. See [Development Workflow](Development-Workflow).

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
