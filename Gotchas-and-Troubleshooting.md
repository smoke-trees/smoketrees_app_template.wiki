# Gotchas & Troubleshooting

Sharp edges collected from the codebase's own documentation. Check here before filing an issue.

## Port 8090 must be free

A second [watch session](Development-Workflow) (or any leftover process) makes startup die with a raw `SocketException: Failed to create server socket … errno = 10048` rather than a friendly message.

**Fix:** pass `--port 8099`, or find and kill the old session.

## `stacBaseUrl` and `STAC_LOCAL_DEV` are compile-time

Editing `urls.dart` needs a **full restart** of the spawned app (`q`, then relaunch) — a hot reload won't pick it up. Process env vars can't change `fromEnvironment` values either; only `--dart-define` can. This is also why the `STAC_BASE_API_URL` env var in `.vscode/launch.json` has no effect on the running app — see [Runtime Routing](Runtime-Routing).

## Default watch host is a hardcoded LAN IP

The default is `192.168.1.17`. On another network, the spawned app can't reach the dev server until you pass `--host` explicitly (use `localhost` for an emulator on the same machine as the watch session).

## Port mismatch in the fallback default

The watch server defaults to port `8090`, but `urls.dart`'s `STAC_DEV_PORT` fallback default is `8070`. This only matters if the `--dart-define` goes missing somehow — the watch session always passes the real port, so in normal use this is invisible.

## Themes cost a hot restart

Editing `st_theme.dart` is a slower edit cycle than editing a screen, because themes are memoized at `Stac.initialize` time and require a full hot restart to re-resolve. See [Development Workflow](Development-Workflow).

## The `stac` git dependency is unpinned

```yaml
stac:
  git:
    url: https://github.com/RJ2607/mod_stac.git
    ref: main
```

It tracks `main`, not a tag or commit. `flutter pub get` months from now may resolve a different Stac version than what you're developing against today. **Pin a commit SHA** if you need reproducible builds.

## A wrong `wildcardPage` value fails silently on screen

Passing a `wildcardPage` string that isn't a key in the children map renders `CustomErrorCard`, not a crash — because the key is only validated against the map at runtime. See [Wildcard Pages](Wildcard-Pages) for the full explanation and how the typed `StWildcardPageNavAction` avoids the three most common ways to trigger this.

## No-op edits don't trigger a reload

If a screen edit produces byte-identical JSON to what's already built, the watcher won't print a rebuild line or trigger a reload — the manifest hash gate suppresses no-op reloads. This is intentional, not a bug. Press `r` to force a reload anyway.

## `stac.exe login`/`logout`/`status` don't do anything yet

Cloud auth commands exist in the CLI surface but are currently no-ops (the check in `base_command.dart` is commented out). Don't rely on them for access control.

## Related pages

- [Development Workflow](Development-Workflow)
- [Runtime Routing](Runtime-Routing)
- [Wildcard Pages](Wildcard-Pages)
