# Runtime Routing: `AppUrls` and `STAC_DEV_BASE_URL`

The app keeps **two** base URLs on purpose (`example/lib/utils/urls.dart`):

| URL | Used for |
|---|---|
| `AppUrls.backendUrl` | All data via `backendDio` (auth, to-dos, settings). |
| `AppUrls.stacBaseUrl` | Screen and theme JSON only, via `Stac.initialize`. |

## How `stacBaseUrl` is decided

`stacBaseUrl` is a **compile-time** getter:

```dart
const devBaseUrl = String.fromEnvironment('STAC_DEV_BASE_URL');

if (kDebugMode && devBaseUrl.isNotEmpty) {
  return devBaseUrl;
}
return backendUrl;
```

So one codebase points at either target, decided entirely by the debug build's `STAC_DEV_BASE_URL` define:

- The [watch session](Development-Workflow) passes the selected development URL automatically. It prefers Tailscale Funnel where available, with ADB reverse or a LAN URL as fallbacks.
- A plain `flutter run` passes no define, so screens and data both use `backendUrl`.

The development override is only used in debug builds. Release builds continue to use the configured backend URL.

## Common trap

`AppUrls.backendUrl` and `AppUrls.stacBaseUrl` are resolved at **compile time**, not read from a runtime environment variable. Editing `urls.dart`, or expecting a shell/`launch.json` env var to override them, silently does nothing until you pass a value via `--dart-define` and rebuild. See [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) for the full list.

## Related pages

- [Getting Started](Getting-Started) — where `backendUrl` is first set
- [Development Workflow](Development-Workflow) — how the watch session selects and passes the development URL
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — deferred deployment configuration
