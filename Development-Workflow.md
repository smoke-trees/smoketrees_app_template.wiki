# Development Workflow

## Local Development With Tailscale Funnel

`stac watch` builds JSON into `stac/.dev-build/`, serves it from a local HTTP server, exposes the server through Tailscale Funnel, and injects the generated HTTPS URL into the Flutter debug process. Android and iOS test devices only need internet access; they do not need Tailscale installed.

### Set Up Tailscale

Install Tailscale from [tailscale.com/download](https://tailscale.com/download), then authenticate the development computer:

```bash
tailscale version
tailscale up
tailscale status
```

Enable Funnel once for the tailnet:

```bash
tailscale funnel http://127.0.0.1:8090
```

If Tailscale prints an authorization URL, open it and approve Funnel. After approval, stop the foreground command with `Ctrl+C`. The stac CLI will start Funnel automatically during future watch sessions.

Inspect the current Funnel configuration with:

```bash
tailscale funnel status
```

### Run the Watcher

From the Flutter project root, run:

```bash
stac watch
```

On success, the CLI prints an address similar to:

```text
Stac server running on https://your-machine.your-tailnet.ts.net
```

Do not hardcode this URL in the app. The CLI injects it into the debug Flutter process automatically. Saving a screen or theme rebuilds the affected JSON and triggers the appropriate Flutter reload or restart.

Available watch options:

| Flag | Description |
|---|---|
| `--device <id>` | Run on a specific Flutter device; the CLI prompts when multiple devices are available |
| `--no-app` | Watch and rebuild without launching Flutter |

When using `--no-app`, start the app separately with the debug defines required by your current stac CLI version.

### What happens on save

- Rebuilds only screens/themes affected by the changed file.
- Writes new JSON to `stac/.dev-build/`.
- Triggers a hot reload; a changed theme forces a hot restart (themes are memoized at `Stac.initialize` time).
- Failed builds are skipped — the error is printed and the last good build stays live.

Stop with `q` or `Ctrl+C`.

### Tailscale Troubleshooting

| Problem | Resolution |
|---|---|
| `tailscale` is not recognized | Restart the terminal after installation or add Tailscale to `PATH` |
| Funnel is not enabled | Open the authorization URL from Tailscale and approve Funnel |
| `No serve config` | Run `tailscale funnel http://127.0.0.1:8090` once and complete authorization |
| Device cannot load the screen | Confirm the device has internet access and `stac watch` is still running |
| Port `8090` is in use | Stop the process using the port before starting the watcher |

If Tailscale is missing, `stac watch` exits before launching Flutter and prints the installation and setup instructions.

> **Legacy LAN mode:** Earlier versions of this template used a LAN dev server on `0.0.0.0:8090` with `STAC_LOCAL_DEV` / `STAC_DEV_HOST` / `STAC_DEV_PORT` defines and `AppUrls.stacBaseUrl`. The Mason brick now uses Tailscale Funnel; `tailscale funnel status` replaces manual host/port wiring. See [Runtime Routing](Runtime-Routing) for the compile-time routing note.

## Related pages

- [Getting Started](Getting-Started) — prerequisites and first `stac watch`
- [Runtime Routing](Runtime-Routing) — how the app selects the screen URL
- [Gotchas & Troubleshooting](Gotchas-and-Troubleshooting) — port conflicts and other sharp edges
- [CLI Reference](CLI-Reference) — all `stac` commands and flags
