# ezviz-view

Multi-camera RTSP viewer for EZVIZ / Hikvision / JOOAN cameras on Linux,
with ONVIF PTZ control, per-camera motion detection, and a TOML config.

A lightweight desktop app (Rust + FFmpeg + SDL2) that decodes several
camera streams in parallel and shows them in a resizable grid. Motion
alerts (flash + per-camera audible beep) with freeform detection zones,
double-click to maximize a tile, and ONVIF pan/tilt/zoom for JOOAN/CloudEdge
cameras are built in.

## Features

- Multi-camera grid view (1 / 4 / 9 tiles, paging, fullscreen)
- Double-click a tile to view it full-window; double-click again to restore
- Per-camera RTSP decoding via FFmpeg, TCP or UDP transport
- Motion detection (frame differencing) with configurable sensitivity
- Freeform detection zones drawn by right-dragging on a tile; right-click
  clears the zone
- Audible beep per camera (distinct pitch) + terminal bell, with external
  player fallback (paplay / pw-play / aplay / ffplay)
- ONVIF PTZ: arrow keys pan/tilt, +/- zoom, `p` selects the target camera
- CPU savers: `max_fps` and `max_width` per camera
- Persisted window size and per-camera motion zones/thresholds
- Sample config generator (`--print-sample-config`)

## Requirements

- Linux with an X11/Wayland display (`DISPLAY` set)
- FFmpeg and SDL2 development libraries
- Rust toolchain (edition 2021)

Debian/Ubuntu:

```sh
sudo apt install build-essential pkg-config libavcodec-dev libavformat-dev \
  libavutil-dev libswscale-dev libsdl2-dev libssl-dev
```

## Build

```sh
cargo build --release
# binary: target/release/ezviz-view
```

## Usage

```sh
# Create/edit the config (a sample is written on first run if missing)
./target/release/ezviz-view

# Use a specific config file
./target/release/ezviz-view -c /path/to/ezviz-view.toml

# Quick check against one or more RTSP URLs
./target/release/ezviz-view --url rtsp://admin:pass@192.168.1.64:554/Streaming/Channels/101

# Print a sample config and exit
./target/release/ezviz-view --print-sample-config > ezviz-view.toml

# Enable motion alerts on every camera at startup
./target/release/ezviz-view --motion
```

## Configuration

EZVIZ / Hikvision (scrambled RTSP password, uses the device verification
code):

```toml
transport = "tcp"

[[cameras]]
name = "Front door"
host = "192.168.1.64"
brand = "ezviz"
username = "admin"
password = "VERIFYCODE"
motion_alert = true
motion_threshold = 0.012
```

JOOAN / CloudEdge with ONVIF PTZ:

```toml
[[cameras]]
name = "Driveway"
host = "192.168.1.70"
brand = "jooan"
username = "admin"
password = "admin123"
channel = 1
stream = 1

[cameras.ptz]
onvif_port = 8899
speed = 0.5
```

See `--print-sample-config` for the full reference, including `max_fps`,
`max_width`, `channel`, `stream`, and `scramble_password`.

## Keybindings

| Key | Action |
|---|---|
| `1` / `4` / `9` | 1 / 4 / 9 tile layout |
| `Space` | cycle layout |
| `[` / `]` | previous / next page |
| `F` / `F11` | fullscreen |
| `M` | arm/disarm motion alerts on all cameras |
| `X` | clear the motion zone on the PTZ-selected camera |
| `P` | cycle PTZ target camera |
| Arrow keys | pan/tilt (PTZ camera) |
| `+` / `-` | zoom in/out |
| Double-click tile | maximize / restore |
| Right-drag on tile | draw a motion zone |
| Right-click on tile | clear the motion zone |
| Click badge | toggle motion alerts for that camera |
| Shift+click badge | cycle sensitivity |
| `Q` / `Esc` | quit |

## Notes

- EZVIZ cameras use a scrambled RTSP password derived from the verification
  code printed on the device label; JOOAN cameras use plain RTSP auth.
- Motion zones and per-camera thresholds are saved under
  `$XDG_CONFIG_HOME/ezviz-view/` (default `~/.config/ezviz-view/`).

## Project

Source: <https://github.com/ashrufr/ezviz-view>
