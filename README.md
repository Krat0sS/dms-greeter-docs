# DMS Greeter Documentation

Architecture and implementation reference for the DMS (Dank Material Shell) greeter — a modern Qt6/QML login screen for [greetd](https://github.com/kennylevinsen/greetd) on Wayland compositors (niri/Hyprland/sway).

## Quick Start (New System)

If you're setting up a fresh system, start with the setup guide:

➡️ [`SETUP.md`](./SETUP.md)

## Contents

- [`SETUP.md`](./SETUP.md) — From-scratch setup guide (for new installs)
- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — Full architecture & implementation overview
- [`system/`](./system/) — Deployed system config files
  - `config.toml` — greetd daemon config
  - `greet-niri.sh` — greeter startup script
  - `dms-niri.kdl` — niri compositor config for greeter
- [`quickshell/`](./quickshell/) — Reference: DMS upstream QML source map

## Stack

```
greetd → greet-niri.sh → niri (wayland compositor) → Quickshell → DMS Greeter QML
```

## What This Covers

- 🏗️ Architecture: how greetd, niri, Quickshell, and DMS QML components fit together
- 🔧 Setup: step-by-step from-scratch install with all config files
- 📁 Config reference: exact file contents for each component
- 🧠 Understanding: QML module tree, authentication flow, PAM integration
- 🔄 Theme syncing: how to sync DMS desktop settings to the greeter
