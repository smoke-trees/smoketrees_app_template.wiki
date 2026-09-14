# Runtime Routing: `AppUrls` and `STAC_LOCAL_DEV`

The app keeps **two** base URLs on purpose (`example/lib/utils/urls.dart`):

| URL | Used for |
|---|---|
| `AppUrls.backendUrl` | All data via `backendDio` (auth, to-dos, settings). |
| `AppUrls.stacBaseUrl` | Screen and theme JSON only, via `Stac.initialize`. |

## How `stacBaseUrl` is decided

`stacBaseUrl` is a **compile-time** getter:

```dart
const isLocalDev = bool.fromEnvironment('STAC_LOCAL_DEV');
if (!isLocalDev) return backendUrl;                       // real backend
const host = String.fromEnvironment('STAC_DEV_HOST', defaultValue: 'localhost');
const port = String.fromEnvironment('STAC_DEV_PORT', defaultValue: '8070');
return 'http://$host:$port';                              // local dev server
```

So one codebase points at either target, decided entirely by `--dart-define=STAC_LOCAL_DEV=true`:

- The [watch session](Development-Workflow) passes that define (plus host and port) automatically.
- A plain `flutter run` doesn't pass it, and stays on `backendUrl`.

`main.dart` reads the same flag to switch Stac's cache to `networkOnly` during dev, so you always see the latest JSON rather than a cached copy.

## Common trap

`AppUrls.backendUrl` and `AppUrls.stacBaseUrl` are resolved at **compile time**, not read from a runtime environment variable. Editing `urls.dart`, or expecting a shell/`launch.json` env var to override them, silently does nothing until you pass the value via `--dart-define` and rebuild. See [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) for the full list.

## Related pages

- [Getting Started](Getting-Started) — where `backendUrl` is first set
- [Development Workflow](Development-Workflow) — how the watch session sets `STAC_LOCAL_DEV` automatically
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — deferred deployment configuration
