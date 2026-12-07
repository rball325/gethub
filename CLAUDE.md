# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Home temperature monitoring system using a Hubitat hub. Two Python scripts run as systemd user services:

- **`get_hub.py`** — reads initial temperatures from the Hubitat REST API, then listens on the hub's event WebSocket and appends a row to a monthly CSV file at `~/.logs/monitoring/` whenever a temperature changes
- **`plot.py`** — Flask web server (port 5000) that serves a browser UI to select and plot CSV files using Plotly

## Running the scripts

Run the monitoring script directly (runs forever):
```bash
python3 get_hub.py
```

Run the web server directly:
```bash
python3 plot.py
```
Then open `http://localhost:5000` in a browser.

## Service management

Services are installed as systemd user units at `~/.config/systemd/user/`.

```bash
# Install/reinstall service files
cp monitoring.service web-server.service ~/.config/systemd/user/

# Enable and start
systemctl --user enable monitoring web-server
systemctl --user start monitoring web-server

# Check status / logs
systemctl --user status monitoring
journalctl --user -u monitoring -f
```

## Architecture

**Data flow:** `get_hub.py` → Hubitat hub (`hubitat.local`): REST API for the initial values, then `wss://…/eventsocket` for updates → `~/.logs/monitoring/YYYY_MM.csv`

**CSV format:** One file per month; `get_hub.py` rolls over to a new file when the month changes and appends if the file already exists. The header row is written only when the file is new or empty, using the temperature device labels found in the initial REST poll. Each row is a timestamp plus the latest value for every sensor, written whenever any sensor reports a change (so rows are irregularly spaced, typically a few minutes apart). The `@Time` column is named with `@` to force alphabetical-first ordering, which matters because `plot.py` relies on `Object.keys(data)[0]` being the time axis after Flask's `jsonify` sorts keys.

**Error handling:** Temperature events outside 0–200°F are ignored (the previous value is kept) and logged to the month's `.err` file (`YYYY_MM.err`), along with WebSocket errors and closes. The WebSocket reconnects automatically after 5 seconds and sends a keepalive ping every 60 seconds to detect stalled connections. At startup, resolving `hubitat.local` and the initial REST poll are retried every 5 seconds until they succeed (mDNS can take a few minutes after boot); the first failure and the eventual recovery are logged to the `.err` file. The hub's IP is resolved only at startup, so the WebSocket reconnects to that same IP.

**Dependencies:** `get_hub.py` requires `websocket-client`; `plot.py` requires `flask` and `pandas`. The services run the system `/usr/bin/python3`, so install these as Fedora packages (`python3-websocket-client`, `python3-flask`, `python3-pandas`) rather than with `pip install --user`. Packages installed with `pip --user` only work for one Python version, so a Fedora upgrade to a new Python version breaks both services.

## Key constants to know

- Hubitat hub hostname: `hubitat.local` (mDNS, in `get_hub.py`)
- Hub API path: `API_PATH` in `get_hub.py`; Maker API access token is read from `~/.config/gethub/token` (not in git — `get_hub.py` fails at startup if it is missing)
- WebSocket reconnect delay 5 s, keepalive ping 60 s (`ws_app.run_forever` in `get_hub.py`)
- Startup retry delay 5 s, initial poll timeout 30 s (retry loop in `monitor()` in `get_hub.py`)
- Web server port: 5000 (`plot.py:142`)
- Data/log directory: `~/.logs/monitoring/`
