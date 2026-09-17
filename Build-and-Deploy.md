# Build & Deploy

This page documents the supported local build workflow. Backend deployment is not configured in this template yet; see the deployment TODO in [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting).

## Build screens and themes

Run from the repository root:

```sh
stac build
```

The CLI scans `stac/` (relative to the current directory) for `@StacScreen` and `@StacThemeRef` entries, compiles them into JSON, and writes the artifacts under **`stac/.build/`**. Run from the repo root, this only picks up the root-level `stac/lib/hello_world.dart` sample — the reference app's screens live under `example/stac/lib/`. To build those, either run `stac build --project example` from the repo root, or `cd example && stac build`. Use this to inspect or validate the generated screen/theme payloads locally.

The `--validate` flag is accepted but is currently a no-op:

```sh
stac build --validate
```

## Build output directories

The local build and watch workflows use separate output directories:

| Directory | Written by | Used for |
|---|---|---|
| `stac/.dev-build/` | `stac watch` | Local dev server responses during the watch session |
| `stac/.build/` | `stac build` | Local screen/theme JSON artifacts |

Do not hand-edit either directory. Re-run `stac build` or use `stac watch` after changing a DSL file or a runtime model/parser.

## Serve the built JSON

Use `stac server` to serve the pre-built output from `stac/.build/` over HTTP (same `GET /app-screens` / `GET /app-themes` endpoints as the watch dev server). Unlike `stac watch`, it does not rebuild on save and does not launch the Flutter app:

```sh
# Build first, then serve
stac build
stac server

# Custom port without Tailscale funnel
stac server --port 3000 --no-funnel
```

`stac server` exits with an error if the output directory does not exist, so always run `stac build` first. Full flag list (`--port`, `--output-dir`, `--[no-]funnel`) is in [CLI Reference](CLI-Reference#server-flags).

While the server is running, press `R` or `r` to reload the manifest and JSON from disk while keeping the Funnel URL. Press `Q`, `q`, or `Ctrl+C` to stop it. In non-TTY terminals, type the key and press `Enter`.

Each request is logged with its timestamp, method, path, status, duration, and client IP.

```text
13:37:52 GET /app-screens?screenName=home&isLatest=true -> 200 (9ms) from 127.0.0.1
13:37:52 GET /app-screens?screenName=missing&isLatest=true -> 404 (0ms) from 127.0.0.1
```

## Deployment status

For the **reference app in this repo**, there is no supported deploy command — local `stac build` output under `stac/.build/` is not production content (see [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) TODO).

For **generated Mason projects**, the standard CLI workflow from the README applies:

```bash
stac login
stac init    # creates/updates project config
stac build   # compiles DSL to stac/.build/
stac watch   # Tailscale Funnel dev loop
stac deploy  # publishes via configured Stac service
```

Credentials are read from `~/.stac/.env` (production) / `~/.stac/.env.dev` (development): `STAC_BASE_API_URL`, `STAC_GOOGLE_CLIENT_ID`, `STAC_GOOGLE_CLIENT_SECRET`, `STAC_FIREBASE_API_KEY`.

## Same command on iOS and Android

`stac build` and `stac watch` are platform-agnostic. They generate and serve the same JSON regardless of the target platform. The only platform-dependent setting is the device passed to `stac watch --device`.

## Related pages

- [CLI Reference](CLI-Reference) — command and flag list
- [Development Workflow](Development-Workflow) — local hot-reload loop
- [Runtime Routing](Runtime-Routing) — how the app selects the local or backend screen URL
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — deployment TODO and other sharp edges