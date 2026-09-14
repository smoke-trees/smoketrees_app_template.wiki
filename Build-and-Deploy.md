# Build & Deploy

## Build screens and themes

From the Flutter project root:

```bash
stac build
```

The CLI scans `stac/lib/` for `@StacScreen` and `@StacThemeRef` entries, compiles them into JSON, and writes artifacts under **`stac/.build/`**.

```bash
stac build --validate   # accepted but currently a no-op
```

## Build output directories

| Directory | Written by | Used for |
|---|---|---|
| `stac/.dev-build/` | `stac watch` | Local dev server responses during the watch session |
| `stac/.build/` | `stac build` | Local screen/theme JSON artifacts |

Do not hand-edit either directory. Re-run `stac build` or use `stac watch` after changing a DSL file or a runtime model/parser.

## Deploy

The standard CLI workflow is:

```bash
stac login
stac init
stac build
stac watch
stac deploy
```

- `stac init` creates or updates the project configuration.
- `stac build` compiles Dart DSL screens and themes to JSON.
- `stac watch` runs the local Funnel-based development loop.
- `stac deploy` publishes generated UI through the configured Stac service.

The CLI reads credentials from:

```text
~/.stac/.env       # production
~/.stac/.env.dev   # development
```

Expected keys:

```text
STAC_BASE_API_URL
STAC_GOOGLE_CLIENT_ID
STAC_GOOGLE_CLIENT_SECRET  # optional
STAC_FIREBASE_API_KEY
```

Until backend endpoints and auth are configured for your Stac service, `stac build` and `stac watch` are the supported local workflows — do not treat local build output as deployed production content.

## Same command on iOS and Android

`stac build` and `stac watch` are platform-agnostic. They generate and serve the same JSON regardless of the target platform. The only platform-dependent setting is the device passed to `stac watch --device`.

## Related pages

- [CLI Reference](CLI-Reference) — command and flag list
- [Development Workflow](Development-Workflow) — local hot-reload loop with Tailscale
- [Runtime Routing](Runtime-Routing) — how the app selects the local or backend screen URL
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — deployment TODO and other sharp edges
