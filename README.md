# elegoo-web

A web frontend + backend service for Elegoo Centauri Carbon 2 (CC2) FDM printers. The Node.js service maintains a single MQTT connection to the printer and exposes state to browsers via WebSocket, REST API, and Prometheus metrics.

<img width="1837" height="1042" alt="image" src="https://github.com/user-attachments/assets/b03b7c2d-72e8-4883-a61d-82243d4f65d5" />


## Features

- **Two-panel dashboard**: Resizable sidebar + main grid, collapsible/reorderable cards, responsive breakpoints
- **Print status**: Progress with thumbnail, temperatures, fan speeds, toolhead position, active filament
- **3D gcode preview**: Three.js toolpath visualization with layer follow mode and nozzle tracking
- **Live charts**: Temperature, fan speed, print speed, AI confidence, and layer time graphs with zoom/pan
- **Canvas/AMS display**: Spool-style filament slots with colors, types, filament editing, load/unload
- **Camera feed**: Live MJPEG stream with single-upstream fan-out proxy, snapshot button, fullscreen overlay
- **Printer control**: Temperature presets, fans, speed mode, LED toggle, XY/Z movement, emergency stop
- **Print management**: File browser with thumbnails/popovers, start dialog, pause/resume/stop, USB support
- **Zone detection**: Server-side toolhead zone tracking (print area, cutter, purge) for AI/event suppression
- **AI print monitoring**: Motion-based stall detection, SigLIP zero-shot classification, VLM analysis, zone-aware suppression, customizable labels
- **Telegram notifications**: Print events, progress updates, camera snapshots, AI alerts, firmware-update progress (one "do not power off" message when the printer starts an OTA flash, one when it completes or fails)
- **MQTT Log**: Real-time structured log with diff view, method filtering, pinning
- **Debug panel**: Live state tree with change tracking, watched paths, export
- **Event log**: Print events, errors, milestones with timestamps and severity
- **Print history**: Method 1036 history with auto-load on connect
- **Print reports**: PDF generation with stats, charts, snapshots
- **Timelapse viewer**: Download/play timelapse videos
- **Spool calculator**: Remaining weight/meters from measured thickness
- **Moonraker/OctoPrint compatibility**: API layers for Mainsail/Fluidd/KlipperScreen and OctoPrint clients
- **MCP server**: Model Context Protocol for AI agent integration — [6 resources, 31 tools](MCP.md)
- **Prometheus metrics**: `/api/metrics/prometheus` endpoint for monitoring
- **PWA support**: Installable app with manifest + service worker
- **Dark theme**: Modern UI with CSS custom properties, responsive at 1200/800/480px breakpoints

## How It Works

The Node.js backend service (`src/server/`) connects to the printer's MQTT broker over TCP:1883 and acts as a bridge:
- **WebSocket** (`/ws`): Real-time state updates pushed to all connected browsers
- **REST API** (`/api/*`): Snapshots, file operations, camera proxy, commands
- **Static files**: Serves the built `dist/` frontend in production (SPA fallback to `index.html`)
- **Prometheus** (`/api/metrics`): Printer telemetry for monitoring

The CC2 printer runs its own MQTT broker on two ports:
- **Port 1883** — MQTT over TCP (used by the service)
- **Port 9001** — MQTT over WebSocket (legacy direct-connect mode)

### Protocol

Communication uses the CC2 MQTT protocol:
1. **Discovery**: UDP broadcast on port 52700 (not available from browser — IP entered manually)
2. **Connect**: MQTT 3.1.1 over WebSocket, auth `elegoo`/`123456` (or access code)
3. **Register**: Publish to `elegoo/<sn>/api_register`
4. **Subscribe**: `elegoo/<sn>/api_status` for delta status updates
5. **Commands**: Publish to `elegoo/<sn>/<client_id>/api_request`
6. **Heartbeat**: PING every 10 seconds to maintain connection

See [CC2 Protocol Documentation](https://github.com/danielcherubini/elegoo-homeassistant/blob/main/docs/CC2_PROTOCOL.md) for the full protocol reference.

## Docker

For this Slim fork, [Docker Compose](#docker-compose) is the recommended setup.
It pulls the slim base image and adds the AI worker only when enabled in `.env`.
For a new checkout:

```bash
git clone --branch Slim --single-branch https://github.com/Heistergand/elegoo-web.git
cd elegoo-web
```

### Quick Start (docker run, without AI)

Create your settings file once, or keep and edit an existing one:

```bash
test -f .env || cp .env.example .env
vim .env  # Set PRINTER_IP and PRINTER_PASSWORD.
```

The following alternatives run only the base service. Use Compose for local AI.

```bash
docker run -d \
  --name elegoo-web-slim \
  --restart unless-stopped \
  -p 8088:8088 \
  -p 7125:7125 \
  --env-file .env \
  -e AI_ENABLED=false -e AI_LOCAL_ENABLED=false -e AI_VLM_ENABLED=false \
  -v elegoo-data:/app/data \
  ghcr.io/heistergand/elegoo-web:slim
```

Web UI: `http://localhost:8088` · Moonraker API: `http://localhost:7125`

To keep the data on a host path you can browse, instead of a named volume:

```bash
mkdir -p ./elegoo-data
docker run -d \
  --name elegoo-web-slim \
  --restart unless-stopped \
  -p 8088:8088 \
  -p 7125:7125 \
  --env-file .env \
  -e AI_ENABLED=false -e AI_LOCAL_ENABLED=false -e AI_VLM_ENABLED=false \
  -v ./elegoo-data:/app/data \
  ghcr.io/heistergand/elegoo-web:slim
```

Everything then appears under `./elegoo-data` — `reports/`, `gcode-cache/`, `logs/`,
`state.json`, `moonraker-db.json`.

> **Mount the directory, not the individual files.** A bind mount whose source does not
> exist yet is created by Docker as a **directory**, so `-v ./elegoo-data/state.json:
> /app/data/state.json` gives the service a directory where it expects a file. It does
> not crash — the container stays `Up` and the UI works — it just logs
> `EISDIR: illegal operation on a directory` and silently never persists anything.

### Docker Compose

Copy the single Compose template and create your local settings file:

```bash
cp compose.example.yaml compose.yaml
cp .env.example .env  # New installations only; keep an existing .env.
vim .env             # Set PRINTER_IP and PRINTER_PASSWORD.
```

The template reads printer credentials, Telegram settings, `AI_ENABLED`,
`AI_LOCAL_ENABLED`, `AI_LOCAL_MODEL`, and the `AI_VLM_*` settings from `.env`.
Compose itself reads `COMPOSE_PROFILES` from the same file. Other optional settings are
shown as comments in the Compose file; uncomment and configure them there.
Keep your personal `compose.yaml` and `.env` out of Git (both are ignored).
The default host port is 8088 and the data directory is `./elegoo-data`; adjust
these in `compose.yaml` if another installation already uses them.

**Without AI (default):** leave `COMPOSE_PROFILES` empty and all three
`AI_ENABLED`, `AI_LOCAL_ENABLED`, and `AI_VLM_ENABLED` switches false. Run:

```bash
docker compose up -d
```

**With local CPU AI:** set `COMPOSE_PROFILES=ai`, `AI_ENABLED=true` and
`AI_LOCAL_ENABLED=true` in `.env`,
then run:

```bash
docker compose up -d
```

The `ai` profile adds the worker; it does not change the web service's environment.
The base image is identical in both modes. Model selection comes from the same
`AI_LOCAL_MODEL` variable for both services, so they stay aligned.
With `COMPOSE_PROFILES=ai` still set, use `docker compose down` to stop both containers.
To disable local AI later, run that command first, clear `COMPOSE_PROFILES`, set both switches false, and
start again. Data and model-cache directories are retained.

The example pulls `ghcr.io/heistergand/elegoo-web:slim` and, only when the `ai`
profile is enabled, `ghcr.io/heistergand/elegoo-web-ai:slim`. With `pull_policy: always`,
`docker compose up -d` checks the registry for the current Slim release.
`docker compose pull` downloads the selected images without starting containers.
No local build is required. To pin a release, replace `:slim` on both images with
the same version, such as `:1.3.0-slim`.

The Git branch does not select Docker images. Updating this repository updates the
example, but does not change your ignored personal `compose.yaml`. Existing users
must update its image references, remove local `build` blocks and set
`pull_policy: always`, keeping their own ports, data mounts and settings.

The base image contains no Transformers/ONNX runtime. It retains the camera overlay,
motion detection, notifications, and printer APIs. Only the base service connects
to printer MQTT. The worker performs classification over the private Compose
network, receives no printer credentials, and reports loading/ready/error through
`/v1/health`. Do not publish its unauthenticated port to the host.

Model weights are downloaded on worker startup, not bundled in either image.
`./elegoo-model-cache/models` is mounted at `/models` and persists them across
container recreation. This reuses the old container's `./elegoo-model-cache` mount
at `/app/.cache`. Keep the cache when upgrading. After a failed model download,
check worker logs and restart the worker to retry.

For external VLM without local inference, set `AI_ENABLED=true` and
`AI_LOCAL_ENABLED=false`, `AI_VLM_ENABLED=true`, and leave `COMPOSE_PROFILES` empty
in `.env`. Configure `AI_VLM_PROVIDER`, `AI_VLM_BASE_URL`, `AI_VLM_MODEL`, and
`AI_VLM_API_KEY` there, then use the same `docker compose up -d` command.
No local worker or model download is needed. The API can be a cloud service or
your own Ollama server; its address must be reachable from the container.
Non-Docker installations need a separate worker for local AI:
`AI_MODEL_CACHE=./data/models pnpm ai:worker`; configure `AI_WORKER_URL` in the base
service (default `http://127.0.0.1:8090`).

Isolated development verification (no real printer):

```bash
docker build -t elegoo-web:slim --target base .
docker build -t elegoo-web-ai:slim --target ai-worker .
docker build -t elegoo-web:slim-checks --target checks .
docker run --rm --network none elegoo-web:slim-checks
```

For service tests use a TEST-NET printer address, disable Telegram, and bind test
ports to loopback. Never run a second MQTT client against the live printer.
Windows Docker Desktop supports these Linux images; Git Bash users may need
`MSYS_NO_PATHCONV=1` when passing Linux paths to `docker run`.
The publish matrix builds both images for amd64 and arm64. Development installs
include worker dependencies; production installs are filtered per workspace package.

### Image tags

These tags describe published registry images, not the locally built example tags.

| Tag | What it is |
|-----|------------|
| `latest` | Latest `main` build; not the Slim update channel |
| `slim` | Latest successfully published Slim release, for both base and AI worker |
| `x.y.z-slim` | A specific Slim release; use the same version for base and worker |
| `x.y.z`, `x.y` | Non-Slim release tags |

Slim releases never update `latest` or the non-Slim `x.y` tags. The `slim` channel
is updated only after both versioned images build successfully. Published version
tags are kept unchanged; use a digest when an immutable image reference is required.
Local builds named `elegoo-web-slim:latest` are separate from these registry tags.

Images are built for **linux/amd64 and linux/arm64**, so a Raspberry Pi next to the
printer works. The base image carries its build stamp — the version shows in the web UI's
status dropdown, which is the first thing to quote when reporting a problem.

### Build Locally

```bash
test -f .env || cp .env.example .env
vim .env  # Set PRINTER_IP and PRINTER_PASSWORD.
docker build --target base -t elegoo-web:slim-local .
docker run -d --name elegoo-web-slim --restart unless-stopped \
  -p 8088:8088 -p 7125:7125 --env-file .env \
  -e AI_ENABLED=false -e AI_LOCAL_ENABLED=false -e AI_VLM_ENABLED=false \
  -v elegoo-data:/app/data elegoo-web:slim-local
```

This builds the checked-out Slim source and starts it without AI. The resulting
image is stored locally; nothing is published to a registry.

A locally built image reports its version as `unknown`, which is expected: the stamp is
supplied by the publish workflow, not by `docker build`.

### Local AI model cache

The optional worker stores models at `/models`; the Compose example mounts
`./elegoo-model-cache/models` there. Keep this volume across container recreation
so the worker does not download the model again. The base container needs no model
cache mount.

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PRINTER_IP` | **required** | Printer IPv4 address. The service refuses to start without it |
| `PRINTER_PASSWORD` | `123456` | Printer access code |
| `PRINTER_SN` | — (discovered) | Printer serial number, e.g. `F01U3UD3798YT8K`. Normally discovered automatically and then cached in `<DATA_DIR>/printer-sn.json`, so this is rarely needed. Set it if a **first** start hangs at "registering": the printer only publishes while a client is registered, so a service that has never learned the serial has nothing to overhear |
| `SERVICE_PORT` | `8088` | Web UI / API / WebSocket port |
| `MOONRAKER_PORT` | `7125` | Moonraker compatibility API port |
| `BIND_ADDRESS` | `0.0.0.0` | Interface both HTTP servers listen on. IPv4 only — see [`.agents/security.md`](.agents/security.md) before narrowing it in production |
| `CAMERA_ENABLED` | `true` | Enable camera MJPEG proxy |
| `CAMERA_URL` | `http://<PRINTER_IP>:8080` | Override camera URL. Applies to the `PRINTER_IP` printer only; a saved connection preset uses `http://<its address>:8080` |
| `SERVICE_API_KEY` | — (writes open) | Shared key that every `/api/*` **write** needs: uploads, the print queue, settings changes, debug commands and connection presets — and every `/ws` printer command that is not a proven read (the WebSocket stream itself stays open). Send it as `Authorization: Bearer <key>` or `X-Api-Key: <key>` (on `/ws`, as an `{"type":"auth","key":"…"}` frame or on the upgrade request); in the web UI, enter it under **Settings → API key**. At least 32 characters (`openssl rand -hex 32`), or the service refuses to start. Reads stay open — status, metrics, `/api/metrics/prometheus` and the camera — but a **wrong** key is refused on any request. Unset keeps writes open and logs a warning at startup; `/api/health` reports `writeAuth: "enabled"` or `"disabled"`. The `/mcp` control tools need it too, as a Bearer header on every request — see [MCP.md](MCP.md#authentication). OctoPrint writes need it too, on `/octoprint/*` and `:7125/api/*` (ELEG-143; refused with 403) — see [Slicers](#slicers-octoprint-host). Moonraker writes need it too, on `/moonraker/*` and on `:7125` HTTP and WebSockets (ELEG-142; refused with Moonraker's 401) — see [Moonraker clients](#moonraker-clients) for what that means for KlipperScreen, Mainsail and Fluidd. Every write surface is enforced once the key is set — see [`.agents/security.md`](.agents/security.md) |
| `CONNECTION_PRESETS_API` | `false` | Allow adding, removing and switching saved printer connection presets from Settings (`/api/printers`). Off by default: with it on, anyone who can make a write can re-point the service at another address — set `SERVICE_API_KEY` too, so that takes the key. Listing presets always works. `PRINTER_IP` is always the built-in default preset, and `PRINTER_PASSWORD` is only ever sent to that printer |
| `CORS_ALLOWED_ORIGINS` | — (same-origin) | Comma-separated origins allowed to make cross-origin requests to `/api/*`, `/mcp`, `/moonraker/*`, `/octoprint/*` and `:7125`. Unset means **no cross-origin access**. `*` restores the old allow-everything behaviour |
| `TELEGRAM_BOT_TOKEN` | — | Telegram bot token (enables notifications) |
| `TELEGRAM_CHAT_ID` | — | Telegram chat ID — where notifications are **sent** |
| `TELEGRAM_ALLOWED_CHAT_IDS` | `TELEGRAM_CHAT_ID` | Comma-separated numeric sender ids permitted to **issue** bot commands. Anyone else is ignored silently |
| `TELEGRAM_CONNECTION_NOTIFICATIONS` | `true` | Set to `false` to stop only the "Printer connected" / "Printer disconnected" messages. Print notifications and bot commands are unaffected |
| `PROGRESS_INTERVAL` | `25` | Notify every N% progress |
| `DATA_DIR` | `./data` | Data directory for state, reports, logs |
| `AI_ENABLED` | `false` | Enable AI print monitoring |
| `AI_VLM_ENABLED` | `false` | Enable VLM analysis. Opt-in: `AI_ENABLED` alone does **not** turn this on |
| `AI_VLM_PROVIDER` | `ollama` | VLM provider: `ollama` or `openai` |
| `AI_VLM_API_KEY` | — | API key for OpenAI VLM provider |
| `AI_VLM_BASE_URL` | `http://localhost:11434` | VLM API endpoint (ollama's default port) |
| `AI_VLM_MODEL` | `llava` | VLM model name |
| `AI_LOCAL_ENABLED` | `true` | Enable local SigLIP zero-shot classification |
| `AI_WORKER_URL` | `http://127.0.0.1:8090` | Optional local-inference worker endpoint; Compose example uses `http://ai-worker:8090` |
| `AI_LOCAL_MODEL` | `Xenova/siglip-base-patch16-224` | Local classification model; must match the worker |
| `AI_INTERVAL` | `60` | Seconds between AI analysis |
| `AI_ALERT_THRESHOLD` | `3` | Consecutive alerts before notification |
| `AI_ALERT_COOLDOWN` | `300` | Seconds between alert notifications |
| `UPDATE_CHECK_ENABLED` | `false` | Opt-in read-only check against GitHub Releases (`GET /api/update`). Exactly `true` enables it. Off by default: zero outbound network requests. Sends only a fixed `User-Agent`, nothing identifying the install or the printer. Never downloads or installs anything |
| `UPDATE_CHECK_REPO` | `runnane/elegoo-web` | GitHub `owner/repo` queried when `UPDATE_CHECK_ENABLED=true`. Anything that is not `owner/repo` fails boot |
| `UPDATE_CHECK_INTERVAL_HOURS` | `6` | Cache duration between GitHub checks, integer `1`-`168`. `?refresh=1` is capped at one fetch per 60 s. Anything else fails boot |

### Volumes

All persistent data lives under `/app/data` inside the container:

| Path | Contents |
|------|----------|
| `/app/data/state.json` | Persisted printer state (survives restarts) |
| `/app/data/connection-presets.json` | Saved printer connection presets and which one is active, including any per-printer access codes (written `0600`) |
| `/app/data/moonraker-db.json` | Moonraker compatibility database |
| `/app/data/reports/` | Print reports with snapshots and PDFs |
| `/app/data/gcode-cache/` | Downloaded gcode files for 3D preview |
| `/app/data/gcode-cache-meta/` | Which printer file version each cached gcode file is, so a re-sliced file under the same name is fetched again |
| `/app/data/logs/` | MQTT capture logs (from debug panel) |

### Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 8088 | HTTP/WS | Web UI, REST API, WebSocket, camera proxy, MCP |
| 7125 | HTTP/WS | Moonraker compatibility API (for Mainsail/Fluidd/KlipperScreen) |

### Moonraker clients

With `SERVICE_API_KEY` set, the Moonraker layer — `/moonraker/*`, the `:7125` HTTP routes
and both `:7125` WebSockets — answers reads to anyone and refuses writes (print control,
emergency stop, G-code, file/queue/history/webcam changes, restarts) with Moonraker's own
`401 Unauthorized` until the key is presented. **KlipperScreen works**: put the key in its
`moonraker_api_key` option and it sends it in `server.connection.identify`. HTTP clients
send it as `X-Api-Key` (or `Authorization: Bearer`). **Mainsail and Fluidd connect
read-only**: neither can send a static API key, so they show status, temperatures, files
and the camera, and their controls are refused. That is deliberate (ELEG-145): there is no
Moonraker login and no IP allowlist to give them one. To control the printer, use the web
UI, KlipperScreen or a slicer, which all present the key.

### Slicers (OctoPrint host)

OrcaSlicer, PrusaSlicer and other slicers with an **OctoPrint** physical-printer type can
point at `http://<host>:7125` or `http://<host>:8088/octoprint`. When `SERVICE_API_KEY` is
set, enter that key in the printer's **API Key** field: the slicer sends it as
`X-Api-Key`, and every OctoPrint write (print start/cancel/pause, temperatures, jogging
and homing) needs it. Without it, writes are refused with **403**; a **wrong** key is refused
on every request, so the slicer's "Test" button tells you whether the key is right. With
`SERVICE_API_KEY` unset, leave the field empty.

## Prerequisites

- Node.js 22.22.2+
- pnpm 12. The exact version is pinned by `packageManager` in `package.json`. A pnpm 10 or 11 global switches to it by itself; a different pnpm 12+ global does not, and `pnpm gates` fails on a major mismatch.
- An Elegoo CC2 printer on the same network, set to **LAN-only mode**

## Development Quick Start

Run these commands from the Slim checkout. Unlike the production base image,
a development install includes the worker dependencies too.

```bash
test -f .env || cp .env.example .env
vim .env  # Set PRINTER_IP and PRINTER_PASSWORD; AI is disabled by default.
pnpm install
pnpm dev
```

This starts both the backend service and Vite dev server. Open `http://localhost:5173`.

The dev server answers to `localhost` only. To reach it by another name — a machine
hostname, a LAN address, a tunnel — list them in `.env` (which is gitignored), so that
no environment-specific hostname is committed:

```bash
VITE_ALLOWED_HOSTS=my-box.example.internal,10.0.0.5
```

This is a **dev-server** setting: `vite build` ignores it, and production never runs vite.

## Build

```bash
pnpm build
```

Production output goes to `dist/`. The service serves it automatically on port 8088.

## Releasing

For this fork, cut Slim releases from the tested `Slim` branch. Do not use the
inherited `release.yml` workflow for this: it explicitly checks out `main`.

1. Update `Slim`, confirm a clean working tree, and run `pnpm gates`.
2. Choose a new, unused tag in the form `vX.Y.Z-slim`. Check existing remote tags
   and releases first; do not move or overwrite a previously published version.
3. Create an annotated tag on the tested Slim commit and push that tag to the fork.
4. Wait for the **Publish image** workflow to build both base and AI worker images
   for amd64 and arm64. After both builds succeed, it updates their `:slim` aliases.
   Slim releases do not change the `:latest` channel, which belongs to `main`.
5. Verify both versioned images are accessible, then publish the GitHub release
   for the same tag with English release notes and any upgrade instructions.

Publishing a release does not update running installations. Users pull the images
and recreate their containers separately.

Every pull request is checked for a conventional subject (`feat(ui): …`, `fix: …`,
`chore(deps): …`) so that nothing merges that the changelog would then leave out.

## Production Deployment

Install as a systemd service:

```bash
pnpm build
sudo bash contrib/install.sh
```

This creates:
- Service user `elegooweb`
- Installation at `/opt/elegooweb/`
- systemd unit `elegooweb.service` (auto-start on boot)
- Default `.env` config at `/opt/elegooweb/.env`

Edit `/opt/elegooweb/.env` to configure printer IP, Telegram, AI monitoring, etc.

```bash
sudo systemctl status elegooweb       # Check status
sudo journalctl -u elegooweb -f       # Tail logs
sudo systemctl restart elegooweb      # Restart after config changes
sudo bash contrib/uninstall.sh        # Uninstall
```

Web UI: `http://<host>:8088`

## Project Structure

```
src/
├── main.ts              # Entry point, WsClient, render loop, sidebar resize
├── ws-client.ts         # WebSocket client (connects to service, not printer)
├── types.ts             # CC2 protocol types, status codes, zone detection
├── printer-state.ts     # Browser-side state with delta merge + zones
├── log-store.ts         # Ring buffer (500 entries) for MQTT log
├── chart-store.ts       # Ring-buffer time-series store for charts
├── server/
│   ├── index.ts             # Service entry point
│   ├── mqtt-bridge.ts       # Singleton MQTT connection to printer
│   ├── state-store.ts       # Centralized state, event detection, zone tracking
│   ├── ws-transport.ts      # WebSocket server for browsers
│   ├── rest-api.ts          # REST API, MJPEG fan-out proxy, Prometheus
│   ├── config.ts            # Environment-based configuration (.env)
│   ├── logger.ts            # Winston structured logging with rotation
│   ├── telegram.ts          # Telegram bot notifications
│   ├── allowlist.ts         # Who may talk to the Telegram bot
│   ├── ai-monitor.ts        # AI print monitoring (SigLIP + VLM + motion)
│   ├── moonraker-compat.ts  # Moonraker API compatibility
│   ├── moonraker-server.ts  # Moonraker standalone server (:7125)
│   ├── octoprint-compat.ts  # OctoPrint API compatibility
│   ├── mcp-server.ts        # Model Context Protocol server
│   ├── state-persistence.ts # Persist/restore state across restarts
│   ├── print-report-collector.ts  # Collect print data for reports
│   └── print-report-pdf.ts       # PDF report generation
├── ui/
│   ├── dashboard.ts       # Re-export barrel for all UI modules
│   ├── helpers.ts         # Shared DOM/formatting utilities
│   ├── print-status.ts    # Print status sidebar card
│   ├── service-status.ts  # Header badge + dropdown (service health + system info)
│   ├── canvas.ts          # Canvas/AMS spool visualization
│   ├── files.ts           # File browser with popovers
│   ├── controls.ts        # Control event handlers
│   ├── charts.ts          # Canvas 2D live charts with zoom/pan
│   ├── gcode-preview.ts   # 3D gcode toolpath (Three.js)
│   ├── log.ts             # MQTT log panel
│   ├── log-methods.ts     # MQTT method ID labels and filtering
│   ├── structured-log.ts  # Structured log with diff/pin/filter
│   ├── system-info.ts     # System information display component
│   ├── debug-panel.ts     # Live state tree, change tracking, export
│   ├── settings.ts        # Card layout + tab management
│   ├── event-log.ts       # Print event log
│   ├── ai-panel.ts        # AI monitor panel
│   ├── print-history.ts   # Print history
│   ├── print-reports.ts   # PDF print reports
│   ├── print-dialog.ts    # Print start confirmation dialog
│   ├── maintenance.ts     # Self-check, auto-level, vibration, PID
│   ├── timelapse.ts       # Timelapse viewer
│   ├── layer-chart.ts     # Layer time chart
│   ├── filament-editor.ts # Canvas filament editor
│   ├── spool-calc.ts      # Spool calculator
│   ├── toast.ts           # Toast notifications
│   ├── help.ts            # Help tab / API docs
│   └── ui-settings.ts    # UI preference persistence
└── styles/
    └── main.css           # Dark theme, two-panel layout, responsive
```

## Supported Printers

- Elegoo Centauri Carbon 2
- Other CC2-protocol printers (Elegoo Cura, etc.)

Resin printers (Mars, Saturn) use a different protocol (SDCP over WebSocket) and are not currently supported.

## Limitations

- **Max 2 MQTT connections**: The printer limits concurrent MQTT clients. The service uses one slot.
- **No UDP discovery**: Browsers can't send UDP — printer IP must be configured in `.env`.
- **Camera CORS**: The MJPEG stream on port 8080 is proxied through the service to avoid CORS issues.
- **LAN-only**: Cloud mode is not supported.

## Protocol Quirks

- Method 1045 (thumbnail) requires `file_name` (with underscore), but 1046 (file detail) requires `filename` (no underscore). Using the wrong form returns error 1003.
- `total_layer` is often missing from delta status updates — fetched separately via method 1046.
- Fan speed is PWM 0-255, not percentage. Convert: `pct = Math.round(speed / 255 * 100)`.
- `gcode_move` (not `gcode_move_inf`) — code normalizes the old name at ingest for firmware compat.
- Sub-status 1066 is undocumented but observed during Canvas filament swaps (firmware 01.03.01.89).
- Canvas filament swaps: sub_status mostly stays at 2075 (Printing) with brief flickers to 1045/1066; `zones.current` is the reliable indicator (toolhead moves to cutter/purge areas).
- Sensor-based filament runout (`filament_detected` 1→0) during `machineStatus === 2` always means filament change, never actual runout. Real runouts trigger exception codes 109/1211.

## Zone Detection

Server-side toolhead zone tracking based on `gcode_move.x/y` coordinates:

| Zone | Center | Boundary | Purpose |
|------|--------|----------|---------|
| `cutter_area` | X=254, Y≈3.5 | X:245-265, Y:-5-15 | Filament cutter |
| `purge_area` | X=52.5, Y=264 | X:40-65, Y:257-275 | Purge/poop area |
| `print_area` | — | X:0-256, Y:0-256 | Normal printing |
| `outside` | — | everything else | Fallback |

Used to suppress false AI stall alerts and filament runout events during Canvas filament changes.

## AI Print Monitoring

Enable with `AI_ENABLED=true`. Three detection backends run in parallel:

**SigLIP zero-shot classification** (`AI_LOCAL_ENABLED`): Runs the `Xenova/siglip-base-patch16-224` model locally via `@huggingface/transformers`. Classifies camera frames against configurable text labels (spaghetti, bed adhesion, stringing, layer shift, warping, blob, empty bed, etc.). SigLIP uses per-label sigmoid scores (each 0–1 independently), normalized to a relative distribution for threshold comparison. Labels are customizable via Settings UI or `GET/POST/DELETE /api/config/ai-labels`.

**Motion-based stall detection**: Computes frame-to-frame pixel diff (160×120 grayscale via sharp). If motion drops below 0.5% for 3 consecutive frames while printing, injects a `print_stalled` issue.

**VLM analysis** (`AI_VLM_ENABLED`, off by default): Sends camera snapshots to an external vision-language model (Ollama or OpenAI-compatible API). Can detect issues SigLIP cannot: `under_extrusion`, `nozzle_clog`, `print_stalled`.

**Zone-aware filtering**: Analysis only runs when `sub_status === 2075` (Printing) AND `zones.current === 'print_area'`. Skipped during heating, filament changes, and when the toolhead is in the cutter/purge area.

**Alert logic**: Each cycle, critical issues add +2 and warnings add +1 to a consecutive counter (OK decays by -1). When the counter reaches `AI_ALERT_THRESHOLD` (default 3), an alert fires and is sent to Telegram (if configured) with a camera snapshot. Alerts are rate-limited by `AI_ALERT_COOLDOWN` (default 300s).

**Charts**: AI data is shown as 5 score groups: Print in Progress, Spaghetti/Failure, Empty Bed, Paused/Stopped, Other — plus a motion percentage line.

## Credits

- [gcode-preview](https://github.com/remcoder/gcode-preview) — Three.js gcode toolpath visualization
- [elegoo-link](https://github.com/ELEGOO-3D/elegoo-link) — Elegoo's official C++ SDK
- [elegoo-homeassistant](https://github.com/danielcherubini/elegoo-homeassistant) — CC2 protocol documentation
- [Fluidd](https://github.com/fluidd-core/fluidd) — UI design inspiration
- [mqtt.js](https://github.com/mqttjs/MQTT.js) — MQTT client library

## License

MIT
