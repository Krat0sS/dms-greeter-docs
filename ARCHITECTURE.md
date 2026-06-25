# DMS (Dank Material Shell) Greeter — Architecture

## Overview

The DMS Greeter is a Qt6/QML-based login screen for [greetd](https://github.com/kennylevinsen/greetd), built with [Quickshell](https://quickshell.dev/). It follows the visual style of the DMS desktop shell and provides a modern, feature-rich login experience.

### How It Works (Conceptual)

When the system boots, `greetd.service` starts and immediately launches the "greeter session" defined in its config. This session is a minimal Wayland compositor (niri) running a single full-screen Quickshell application that acts as the login interface. When authentication succeeds, greetd starts the user's actual desktop session and the greeter compositor exits.

In a diagram:

```
System Boot
  ↓
greetd.service starts
  ↓
Spawrns /etc/greetd/greet-niri.sh as user "admin"
  ↓
Script sets Wayland environment variables, starts niri with /etc/greetd/dms-niri.kdl
  ↓
niri runs as a minimal compositor (no keybinds, no window management, solid black background)
  ↓
niri spawns Quickshell (qs) with DMS greeter QML entry point
  ↓       and sets DMS_RUN_GREETER=1
  ↓
Quickshell renders a full-screen login UI:
  - Clock, date, wallpaper
  - Username/password input
  - PAM authentication via greetd D-Bus API
  - Power menu (shutdown, reboot, etc.)
  ↓
User authenticates → greetd starts user's actual session (e.g. dms desktop shell)
  ↓
Quickshell exits → niri quits → greetd transitions to user session
```

```
┌────────────────────────────────────────────────────┐
│                   greetd daemon                     │
│                (systemd: greetd.service)            │
├────────────────────────────────────────────────────┤
│              greeter session script                 │
│           /etc/greetd/greet-niri.sh                 │
├────────────────────────────────────────────────────┤
│              niri (compositor)                      │
│           /etc/greetd/dms-niri.kdl                  │
├────────────────────────────────────────────────────┤
│         Quickshell (QS) + QML greeter               │
│    /usr/share/quickshell/dms/DMSGreeter.qml         │
│    /usr/share/quickshell/dms/Modules/Greetd/        │
├────────────────────────────────────────────────────┤
│         Authentication (PAM)                        │
│    /etc/pam.d/greetd                                │
└────────────────────────────────────────────────────┘
```

## 1. greetd Daemon (`/etc/greetd/config.toml`)

The entry point. greetd is a minimal Wayland-compatible login manager daemon.

```toml
[terminal]
vt = 1

[default_session]
command = "/etc/greetd/greet-niri.sh"
user = "admin"
```

- `vt = 1` — runs on virtual terminal 1
- `command` — the script to execute as the greeter session
- `user = "admin"` — the system user that owns the greeter session (note: greeter processes run as this user, not a dedicated `greeter` user)

## 2. Greeter Startup Script (`/etc/greetd/greet-niri.sh`)

A POSIX shell script that launches niri (Wayland compositor) with DMS greeter config:

```sh
#!/bin/sh

export XDG_SESSION_TYPE=wayland
export QT_QPA_PLATFORM=wayland
export QT_WAYLAND_DISABLE_WINDOWDECORATION=1
export EGL_PLATFORM=gbm

exec niri -c /etc/greetd/dms-niri.kdl
```

Environment variables needed by Qt6/Quickshell for Wayland rendering:
- `XDG_SESSION_TYPE=wayland` — force Wayland session type
- `QT_QPA_PLATFORM=wayland` — use Wayland QPA plugin
- `QT_WAYLAND_DISABLE_WINDOWDECORATION=1` — no CSD decorations in greeter
- `EGL_PLATFORM=gbm` — use GBM for EGL

## 3. niri Login Session Config (`/etc/greetd/dms-niri.kdl`)

A minimal niri configuration that launches only the Quickshell greeter:

```kdl
hotkey-overlay {
    skip-at-startup
}

environment {
    DMS_RUN_GREETER "1"
}

spawn-at-startup "sh" "-c" "qs -p /usr/share/quickshell/dms; niri msg action quit --skip-confirmation"

debug {
   keep-max-bpc-unchanged
}

gestures {
   hot-corners {
     off
   }
}

cursor {
    xcursor-theme "breeze_cursors"
    xcursor-size 24
}

output "DP-1" {
    mode "2560x1440@170.001"
    scale 1.25
    position x=0 y=0
    variable-refresh-rate
}

layout {
   background-color "#000000"
}
```

Key points:
- **`DMS_RUN_GREETER=1`** — environment variable that tells Quickshell/DMS to render in greeter mode (not full desktop shell)
- **`spawn-at-startup`** — launches `qs` (Quickshell binary) pointed at DMS QML entry point; when qs exits, niri also quits (back to greetd)
- **Minimal config** — no keybinds, no window management features; just enough to show the greeter surface
- **Display config** — output mode, scale, position are mirrored from the user's desktop niri config for consistency

## 4. DMS Greeter QML Implementation

### Entry Point

**`/usr/share/quickshell/dms/DMSGreeter.qml`**

```qml
Scope {
    id: root
    GreeterSurface {}
}
```

### Module Tree

```
/usr/share/quickshell/dms/
├── DMSGreeter.qml              ← Entry Point
├── DMSShellIPC.qml             ← IPC for settings sync
├── Modules/
│   └── Greetd/                 ← Greeter Module
│       ├── GreeterContent.qml  ← Main UI (visual layout)
│       ├── GreeterSurface.qml  ← Wayland surface/window layer
│       ├── GreeterState.qml    ← Singleton: auth state machine
│       ├── GreetdSettings.qml  ← Singleton: user-facing settings
│       ├── GreetdMemory.qml    ← Singleton: remember user/session
│       ├── GreetdEnv.js        ← Env var override helper
│       ├── README.md
│       └── assets/
│           ├── greet-niri.sh
│           └── greet-hyprland.sh
├── Modals/
│   └── Greeter/                ← First-run wizard / setup modals
│       ├── GreeterWelcomePage.qml
│       ├── GreeterCompletePage.qml
│       ├── GreeterModal.qml
│       ├── GreeterFeatureCard.qml
│       └── ...
└── Common/                     ← Shared DMS QML components
    └── ...
```

### Component Roles

| Component | Type | Role |
|-----------|------|------|
| `DMSGreeter.qml` | Entry | Determines whether to show shell or greeter based on `DMS_RUN_GREETER` env var |
| `GreeterSurface.qml` | Surface | Creates a fullscreen Wayland `PanelWindow` per screen, exclusive keyboard focus |
| `GreeterContent.qml` | UI | All visual content: clock, date, user avatar, password input, power menu, keyboard layout |
| `GreeterState.qml` | State | Singleton: tracks `username`, `passwordBuffer`, `showPasswordInput`, `pamState`, `unlocking` |
| `GreetdSettings.qml` | Settings | Singleton: reads DMS settings from `/var/cache/dms-greeter/settings.json`, applies theme |
| `GreetdMemory.qml` | Memory | Singleton: saves/loads `lastSuccessfulUser` and `lastSessionId` to memory JSON file |

### Authentication Flow (GreeterState)

```
User types username → submitUsername()
  ↓ (if PAM has fprint/U2F, also auto-start external auth)
showPasswordInput = true, user enters password
  ↓
startAuthSession(true) → Greetd.createSession(username)
  ↓
Greetd.respond(password)
  ↓
PAM validates → success → session starts
             → fail   → pamState = "fail" / "error"
```

The greeter supports three auth modes:
1. **Password** — standard PAM password authentication
2. **Fingerprint** — `pam_fprintd` detected via PAM stack analysis
3. **U2F/FIDO** — `pam_u2f` detected via PAM stack analysis

External auth (fingerprint/U2F) can be auto-started on user selection if enabled.

### Password Attempt Policy (faillock)

The greiter parses PAM configs to detect `pam_faillock.so` / `pam_tally2.so`, reads the `deny=` value, and shows remaining attempt count. Lockout messages are localized.

PAM files monitored via `FileView`:
- `/etc/pam.d/greetd`
- `/etc/pam.d/system-auth`
- `/etc/pam.d/common-auth`
- `/etc/pam.d/password-auth`
- `/etc/pam.d/system-login`
- `/etc/pam.d/system-local-login`
- `/etc/pam.d/common-auth-pc`
- `/etc/pam.d/login`
- `/etc/security/faillock.conf`

## 5. Settings & Memory

### Settings (`/var/cache/dms-greeter/settings.json`)

Read by `GreetdSettings.qml`. Supports all DMS shell settings: theme, fonts, clock format, weather, wallpaper, power menu, and greeter-specific toggles.

Greeter-specific settings:
- `greeterRememberLastSession`, `greeterRememberLastUser` — toggle session/user memory
- `greeterEnableFprint`, `greeterEnableU2f` — toggle fingerprint/U2F on login
- `greeterWallpaperPath` — override wallpaper for the greeter

Environment variable overrides (js `GreetdEnv.readBoolOverride`):
- `DMS_GREET_REMEMBER_LAST_SESSION`, `DMS_SAVE_SESSION` — override session memory
- `DMS_GREET_REMEMBER_LAST_USER`, `DMS_SAVE_USERNAME` — override user memory

### Memory (`/var/cache/dms-greeter/.local/state/memory.json`)

Written by `GreetdMemory.qml`, saves:
```json
{
  "lastSessionId": "niri",
  "lastSuccessfulUser": "admin"
}
```

## 6. Greeter UI Layout

From `GreeterContent.qml` (visual hierarchy from top to bottom):

```
┌────────────────────────────────────────┐
│  Power Menu        [Layout] [Clock]    │  ← top-right corner
│     ┌────────────────────────────────┐ │
│     │         12:45                 │ │  ← large clock (120px)
│     │     Thursday, June 25          │ │  ← date
│     │                                │ │
│     │    [avatar] [username field]   │ │  ← login form
│     │            [password field]    │ │
│     │         [Switch User]          │ │
└────────────────────────────────────────┘
```

Background: DMS wallpaper (blurred) with a semi-transparent black overlay.

## 7. Installation (via `dms` CLI)

```bash
dms greeter enable    # Enable greetd service, configure greeter
dms greeter sync      # Sync DMS theme (wallpaper, colors) to greeter
```

For manual method, see [`Modules/Greetd/README.md`](./quickshell/README.md).

## 8. File Reference

### System Files
| Path | Purpose |
|------|---------|
| `/etc/greetd/config.toml` | greetd daemon configuration |
| `/etc/greetd/greet-niri.sh` | Greeter compositor startup script |
| `/etc/greetd/dms-niri.kdl` | niri compositor config for greeter session |
| `/etc/pam.d/greetd` | PAM config for greeter authentication |

### DMS Greeter Module
| Path | Purpose |
|------|---------|
| `/usr/share/quickshell/dms/DMSGreeter.qml` | Entry point |
| `/usr/share/quickshell/dms/Modules/Greetd/GreeterSurface.qml` | Window/surface layer |
| `/usr/share/quickshell/dms/Modules/Greetd/GreeterContent.qml` | Main UI layout |
| `/usr/share/quickshell/dms/Modules/Greetd/GreeterState.qml` | Auth state machine singleton |
| `/usr/share/quickshell/dms/Modules/Greetd/GreetdSettings.qml` | Settings singleton |
| `/usr/share/quickshell/dms/Modules/Greetd/GreetdMemory.qml` | Session/user memory singleton |
| `/usr/share/quickshell/dms/Modules/Greetd/GreetdEnv.js` | Env var override utilities |

### Runtime Data
| Path | Purpose |
|------|---------|
| `/var/cache/dms-greeter/settings.json` | Synced DMS settings |
| `/var/cache/dms-greeter/.local/state/memory.json` | Last user/session memory |
| `/var/cache/dms-greeter/greeter_wallpaper_override.jpg` | Greeter-specific wallpaper override |

## 9. Session Selection (Post-Authentication)

After successful PAM authentication, DMS greeter reads the selected session from memory or user choice and launches it.

### Available Sessions (`/usr/share/wayland-sessions/`)

Example from a CachyOS system with niri + DMS:

| Desktop File | Exec | Notes |
|---|------|-------|
| `niri.desktop` | `niri-session` | Default for DMS setup |
| `hyprland.desktop` | `hyprland` | Alternative compositor |
| `plasma.desktop` | `startplasma-wayland` | KDE Plasma 6 |
| `cosmic.desktop` | `cosmic-session` | COSMIC desktop |
| `mango.desktop` | `mangowm` | Mango compositor |
| `hyprland-uwsm.desktop` | `hyprland` | Hyprland via uwsm |

### Session Flow

```
User logs in via DMS greeter
  ↓
Greeter reads session from user selection (or last chosen session)
  ↓
Greetd starts the session:
  Exec = niri-session
  ↓
niri reads ~/.config/niri/config.kdl
  → spawn-at-startup "dms" "run"
  → spawn-at-startup "dsearch" "serve"
  → spawn-at-startup "fcitx5"
  → ... (all desktop services)
  ↓
Full DMS desktop environment is now running
```

### ⚠️ Known Issue: TTY Flash on Login

On slower systems, after authentication the screen briefly shows a Linux TTY before the desktop appears. This happens because the greeter compositor (niri) exits before the user session compositor starts, creating a short gap with no Wayland compositor.

This is **normal behavior** for this setup. On fast hardware the gap is invisible; on slower hardware it's noticeable. It does not affect functionality.

No fix is required in the greeter config. The gap is between the greeter niri exiting and the session niri starting. Using `niri-session` for the desktop session helps but may not eliminate it entirely on slower hardware.

### Session Memory

Stored in `/var/cache/dms-greeter/.local/state/memory.json`:

```json
{
  "lastSessionId": "/usr/share/wayland-sessions/niri.desktop",
  "lastSuccessfulUser": "admin"
}
```

This allows the greeter to pre-select the last-used session and user on the next login.

## 10. Quick Reference for AI Agents

If you are an AI agent tasked with understanding or recreating the DMS greeter on a new system, read this section first.

### What files do I need to create?

| # | File | Must create? | Content source |
|---|------|-------------|----------------|
| 1 | `/etc/greetd/config.toml` | ✅ Always | Template in SETUP.md |
| 2 | `/etc/greetd/greet-niri.sh` | ✅ Always | Template in SETUP.md |
| 3 | `/etc/greetd/dms-niri.kdl` | ✅ Always | Template in SETUP.md, **but monitor output config must match target hardware** |
| 4 | `/etc/pam.d/greetd` | ⬜ Auto by dms CLI | Run `dms greeter enable` |

### What packages do I need?

- `greetd` — login manager daemon
- `quickshell` — Qt6 QML engine
- `niri` — Wayland compositor (or Hyprland/sway)
- `dms-shell-niri` (AUR) — DMS QML shell and greeter module
- Optional: `greetd-dms-greeter-git` (AUR) — standalone greeter package

### Debugging checklist (black screen)

1. Can `qs` render the DMS manually? → `DMS_RUN_GREETER=1 qs -p /usr/share/quickshell/dms`
2. Is `greetd.service` running? → `sudo systemctl status greetd`
3. Is the `output` block in dms-niri.kdl correct for the monitor? → `niri msg outputs` on desktop session
4. Is PAM configured? → `ls /etc/pam.d/greetd`
5. Does the dms QML path exist? → `ls /usr/share/quickshell/dms/DMSGreeter.qml`

### The one critical environment variable

**`DMS_RUN_GREETER=1`** — without this, DMS renders as a full desktop shell instead of a login screen.
