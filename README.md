# WifiRDR — Wi-Fi Signal 3D Heatmap (WiMap3D)

> A cross-platform desktop application that ingests live Wi-Fi signal samples over WebSocket and renders them as a real-time 3D point cloud coloured by RSSI.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=flat&logo=python" alt="Python" />
  <img src="https://img.shields.io/badge/GUI-PyQt6-green?style=flat&logo=qt" alt="PyQt6" />
  <img src="https://img.shields.io/badge/Render-OpenGL-blue?style=flat" alt="OpenGL" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat" alt="License" />
</p>

---

## Overview

WiMap3D listens on a WebSocket endpoint for Wi-Fi survey samples (`x`, `y`, `z`, `rssi`, …)
and plots them as a coloured point cloud in an OpenGL viewport. A threaded asyncio loop owns
the WebSocket server; the Qt event loop owns the UI; a bounded in-memory ring buffer
(`PointCloudData`) decouples the two so a fast sender cannot starve the renderer.

Because the transport is a plain WebSocket with a small JSON schema, any scanner can drive
it — a laptop walk-around, a Raspberry Pi, or the bundled synthetic generator.

## Features

| Feature | Description |
|:--------|:------------|
| **Real-time point cloud** | `QOpenGLWidget` renderer with orbit / pan / zoom |
| **RSSI colour mapping** | Signal strength drives point colour |
| **Bounded storage** | `PointCloudData` caps stored points (`--max-points`), tracks drops |
| **Live statistics** | Point count, bounds, received/dropped counters |
| **Connection status** | Client count and connect/disconnect events in the UI |
| **Scrollback log** | Capped, read-only log pane with a Clear button |
| **Synthetic sender** | `scripts/sample_sender.py` with random / walk / scan / helix patterns |

## Requirements

- Python 3.9+ (verified on CPython 3.12 with PyQt6 6.12)
- A GPU/driver with OpenGL support (for the 3D viewport)
- No Wi-Fi adapter is required — the app consumes WebSocket JSON, not raw frames

## Installation

```bash
git clone https://github.com/alizafarbati/WifiRDR.git
cd WifiRDR
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

Dependencies: `PyQt6`, `PyOpenGL`, `websockets`, `numpy`.

## Quick Start

Terminal 1 — start the visualiser:

```bash
python src/main.py
```

Terminal 2 — feed it synthetic data:

```bash
python scripts/sample_sender.py --mode helix --rate 20 --count 500
```

The point cloud appears as samples arrive. `--mode scan` produces a grid sweep,
`walk` a random walk, `random` uniform scatter.

### Command-line options

`src/main.py`:

| Flag | Default | Description |
|:-----|:--------|:------------|
| `--host` | `127.0.0.1` | WebSocket bind address |
| `--port` | `8765` | WebSocket port |
| `--max-points` | `100000` | Maximum stored points |
| `--verbose`, `-v` | off | Debug-level logging |

`scripts/sample_sender.py`:

| Flag | Default | Description |
|:-----|:--------|:------------|
| `--host` | `localhost` | Target host |
| `--port` | `8765` | Target port |
| `--rate` | `10.0` | Samples per second |
| `--count` | *(infinite)* | Total samples to send |
| `--mode` | `random` | `random` \| `walk` \| `scan` \| `helix` |
| `--batch` | `1` | Samples per WebSocket frame |

## WebSocket schema

Send one JSON object per message (or a JSON array when using `--batch`):

```json
{
  "x": 1.25,
  "y": -0.5,
  "z": 1.0,
  "rssi": -58.0,
  "ssid": "lab-net",
  "bssid": "aa:bb:cc:dd:ee:ff",
  "timestamp": 1765497600.0
}
```

| Field | Type | Required | Notes |
|:------|:-----|:--------:|:------|
| `x`, `y` | float | yes | Metres in the survey plane |
| `z` | float | no | Height; defaults to 0 |
| `rssi` | float | yes | dBm; drives the colour scale |
| `ssid` | string | no | Network name |
| `bssid` | string | no | Access point MAC |
| `timestamp` | float | no | Unix seconds; defaults to receive time |

Samples failing validation (`WiFiSample.is_valid()`) are counted as dropped, not rendered.

## Architecture

| Component | Module | Technology |
|:----------|:-------|:-----------|
| Entry point / wiring | `src/main.py` | `QApplication` + `AsyncHelper` bridge |
| Data model | `src/data_model.py` | `WiFiSample`, `PointCloudData` |
| WebSocket ingest | `src/ws_server.py` | `asyncio` + `websockets` |
| 3D viewport | `src/gl_view.py` | `QOpenGLWidget` + PyOpenGL |
| Panels / window | `src/ui.py` | `QMainWindow`, `StatsPanel`, `LogPanel` |
| Synthetic data | `scripts/sample_sender.py` | `asyncio` client |

**Threading model.** `AsyncHelper` runs a private asyncio event loop on a daemon thread.
`WebSocketServer.start()` is submitted to it, and the helper pumps the loop until a stop
event is set. `PointCloudData` is the only shared state between threads — it is append-only
with a hard cap, so the renderer always reads a consistent snapshot.

**Note on imports.** `src/main.py` uses flat imports (`from data_model import …`), which is
why the documented entry point is `python src/main.py` (the script directory is placed on
`sys.path`). Running `python -m src.main` will not resolve those imports.

## Project Structure

```
WifiRDR/
├── src/
│   ├── main.py          # QApplication, AsyncHelper, argument parsing
│   ├── data_model.py    # WiFiSample + PointCloudData (bounded buffer, stats, bounds)
│   ├── ws_server.py     # Async WebSocket server and message decoding
│   ├── gl_view.py       # PointCloudGLView — OpenGL point rendering
│   ├── ui.py            # MainWindow, StatsPanel, LogPanel, ConnectionStatusWidget
│   └── __init__.py
├── scripts/
│   ├── sample_sender.py # Synthetic data generator / WebSocket client
│   └── __init__.py
├── requirements.txt · SECURITY.md · LICENSE
└── .github/workflows/cross-platform-ci.yml
```

## Verification

Exercised headlessly (`QT_QPA_PLATFORM=offscreen`) on CPython 3.12 / PyQt6 6.12:

- all modules import (`data_model`, `ws_server`, `ui`, `gl_view`, `main`)
- `WiFiSample.from_json` parses and validates
- `PointCloudData.add / get_stats / get_bounds / get_all / clear` behave as documented
- `MainWindow` constructs, and `set_connected` / `set_client_count` / `log_message` work
- `WebSocketServer` constructs with the documented signature

The OpenGL viewport itself needs a real display/GPU and was not rendered headlessly.

## Troubleshooting

| Symptom | Cause / Fix |
|:--------|:------------|
| `ModuleNotFoundError: data_model` | Run `python src/main.py`, not `python -m src.main` |
| Blank/black viewport | No usable OpenGL context. Update GPU drivers; on a VM enable 3D acceleration |
| `Address already in use` | Another instance holds `--port`; pick a different port |
| Nothing renders | Confirm the sender targets the same host/port and reports successful connects |
| Very low frame rate | Reduce `--max-points`, or lower the sender's `--rate` |
| `qt.qpa.plugin: could not load the Qt platform plugin` | Install the platform plugin for your OS, or set `QT_QPA_PLATFORM=offscreen` for headless tests |

## Security

See [SECURITY.md](SECURITY.md). The WebSocket server binds to `127.0.0.1` by default and
has **no authentication** — bind it to a public interface only on a trusted network.

## License

MIT — see [LICENSE](LICENSE).

---

*Visualize your Wi-Fi world.*
