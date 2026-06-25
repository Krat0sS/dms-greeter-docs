# DMS Greeter Documentation

Architecture and implementation reference for the DMS (Dank Material Shell) greeter — a modern Qt6/QML login screen for greetd on Wayland compositors (niri/Hyprland).

## Contents

- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — Full architecture overview
- [`system/`](./system/) — Deployed system config files
  - `config.toml` — greetd daemon config
  - `greet-niri.sh` — greeter startup script
  - `dms-niri.kdl` — niri compositor config for greeter
- [`quickshell/`](./quickshell/) — Reference: DMS Greeter module QML source map

## Stack

```
greetd → greet-niri.sh → niri (wayland compositor) → Quickshell → DMS Greeter QML
```

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for details.
