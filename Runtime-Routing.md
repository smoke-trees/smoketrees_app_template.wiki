# Runtime Routing

## Mason brick: `defaultStacOptions` + injected Funnel URL

In the generated project (`lib/default_stac_options.dart` + `lib/main.dart`), Stac is initialized as:

```dart
await Stac.initialize(
  options: defaultStacOptions,
  parsers: StacParsers.parsers,
  actionParsers: StacParsers.actionParsers,
);
```

During `stac watch`, the CLI **injects the Tailscale Funnel HTTPS URL** into the Flutter debug process automatically. Do not hardcode the `https://your-machine.your-tailnet.ts.net` URL in app code — the CLI provides it via `--dart-define` at launch. See [Development Workflow](Development-Workflow).

For production, `defaultStacOptions` points at the configured Stac service (see [Build & Deploy](Build-and-Deploy) credentials at `~/.stac/.env`).

## Legacy reference-app routing (`AppUrls` / `STAC_LOCAL_DEV`)

> This section documents the reference `example/` app inside the template repository. Generated projects from `mason make` do not use this path.

The reference app keeps two base URLs (`example/lib/utils/urls.dart`):

| URL | Used for |
|---|---|
| `AppUrls.backendUrl` | All data via `backendDio` (auth, to-dos, settings) |
| `AppUrls.stacBaseUrl` | Screen and theme JSON only, via `Stac.initialize` |

`stacBaseUrl` was a compile-time getter:

```dart
const isLocalDev = bool.fromEnvironment('STAC_LOCAL_DEV');
if (!isLocalDev) return backendUrl;
const host = String.fromEnvironment('STAC_DEV_HOST', defaultValue: 'localhost');
const port = String.fromEnvironment('STAC_DEV_PORT', defaultValue: '8070');
return 'http://$host:$port';
```

`stac watch` passed `STAC_LOCAL_DEV` / `STAC_DEV_HOST` / `STAC_DEV_PORT` to `flutter run` automatically. A plain `flutter run` stayed on `backendUrl`.

### Common trap (legacy)

`AppUrls.backendUrl` and `AppUrls.stacBaseUrl` are resolved at **compile time**, not from runtime env vars. Editing `urls.dart` required a full restart; shell env vars could not override `fromEnvironment` — only `--dart-define` could.

## Related pages

- [Development Workflow](Development-Workflow) — Tailscale Funnel loop
- [Getting Started](Getting-Started) — first `stac watch`
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting)
