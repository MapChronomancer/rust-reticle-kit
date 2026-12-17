# rust-reticle-kit

Configurable desktop reticle: draw it, toggle it, forget it.

![Language](https://img.shields.io/badge/Rust-2021-000000?style=flat-square) ![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D4?style=flat-square)

## Overview

rust-reticle-kit is a crosshair overlay. Configurable desktop reticle: draw it, toggle it, forget it. It is a desktop program with a single responsibility and a plain configuration file; there is no background service and no account to create.

## Quick start

```bash
cargo build --release
```

## Features

| Module | What it does |
|---|---|
| Reticle editor | Dot, cross, T-style, circle and hybrid shapes with independent size, gap, thickness, colour and outline. |
| Per-window profiles | A profile is bound to a window title or process name and applied automatically when that window becomes active. |
| Click-through overlay | The overlay is a transparent layered window: it never takes focus and never intercepts input. |
| Hotkeys | Toggle the overlay, cycle through profiles and open the editor from a global shortcut. |
| Display aware | Correct placement on multi-monitor setups and at 100%-200% Windows scaling. |
| Plain JSON config | Profiles live in a readable file and are reloaded on change; no database, no registry writes. |

## Requirements

- Windows 10 or Windows 11, 64-bit
- Rust 1.75 or newer (stable) for a source build
- A prebuilt archive is attached to each release

## Usage

1. Start the application; a tray icon appears and the overlay is drawn.
2. Press the editor hotkey (default `F8`) and pick a shape, size and colour.
3. Assign a profile to an application in the Profiles tab.
4. Use the toggle hotkey (default `F9`) to show or hide the overlay.

## Configuration

The application reads one JSON file at start and reloads it when the file changes.

```json
{
  "overlay": {
    "enabled": true,
    "toggle_hotkey": "F9",
    "editor_hotkey": "F8",
    "monitor": 0,
    "scale_aware": true
  },
  "profiles": [
    {
      "name": "desktop",
      "match": { "process": "explorer.exe" },
      "shape": "cross",
      "size": 14,
      "gap": 4,
      "thickness": 2,
      "color": "#00E5FF",
      "outline": true
    },
    {
      "name": "editor",
      "match": { "process": "devenv.exe" },
      "shape": "dot",
      "size": 5,
      "thickness": 2,
      "color": "#FFFFFF",
      "outline": false
    }
  ]
}
```

## FAQ

**Does it read or change anything in another application?**

No. The program draws a transparent window on top of the desktop. It does not open, read or write another process and it does not capture input.

**Why is the overlay not visible in a screenshot?**

Layered windows are excluded from capture by default. Enable `capture_compatible` in the config if your capture tool must see it.

**Can I use it on a laptop with two GPUs?**

Yes. The overlay runs on the adapter selected in `render.adapter`; the integrated adapter is the safest default.

## Roadmap

Planned work, not shipped yet:

- Reticle import/export as a shareable preset file
- Per-monitor profile sets

## Download

[Download](DOWNLOADS.md) — download page, archive and installation notes.

## Status

v1.0.0 is the current release. Issues and pull requests are welcome; please include the version from `--version` in a bug report.
