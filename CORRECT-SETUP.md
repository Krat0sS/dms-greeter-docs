# DMS Greeter Setup — Correct Implementation

This is the verified working configuration from a production CachyOS + niri + DMS system. Follow this exactly.

## Critical: greetd user

**`user` must be the desktop user's own username, NOT `greeter`.**

```toml
# /etc/greetd/config.toml
[terminal]
vt = 1

[default_session]
command = "/etc/greetd/greet-niri.sh"
user = "admin"   # ← THIS IS THE KEY: your actual username, not "greeter"
```

Using `user = "greeter"` adds a user context switch after authentication, which causes the TTY flash on boot/logout. Using the desktop user's own account eliminates this.

## All files needed

### 1. greetd config → `/etc/greetd/config.toml`

See above.

### 2. Greeter startup script → `/etc/greetd/greet-niri.sh`

```sh
#!/bin/sh
export XDG_SESSION_TYPE=wayland
export QT_QPA_PLATFORM=wayland
export QT_WAYLAND_DISABLE_WINDOWDECORATION=1
export EGL_PLATFORM=gbm
exec niri -c /etc/greetd/dms-niri.kdl
```

```bash
chmod +x /etc/greetd/greet-niri.sh
```

### 3. niri greeter config → `/etc/greetd/dms-niri.kdl`

> **Update the `output` block to match the target monitor.** Run `niri msg outputs` on a desktop session to get the correct values.

```kdl
hotkey-overlay { skip-at-startup }

environment { DMS_RUN_GREETER "1" }

spawn-at-startup "sh" "-c" "qs -p /usr/share/quickshell/dms; niri msg action quit --skip-confirmation"

debug { keep-max-bpc-unchanged }
gestures { hot-corners { off } }

cursor {
    xcursor-theme "breeze_cursors"
    xcursor-size 24
}

output "DP-1" {
    mode "2560x1440@170.001"   # ← CHANGE to match target monitor
    scale 1.25                 # ← CHANGE if needed
    position x=0 y=0
    variable-refresh-rate
}

layout { background-color "#000000" }
```

### 4. Wayland session → `/usr/share/wayland-sessions/niri.desktop`

```desktop
[Desktop Entry]
Name=Niri
Comment=A scrollable-tiling Wayland compositor
Exec=niri-session
Type=Application
DesktopNames=niri
```

## Packages needed

```bash
sudo pacman -S greetd quickshell niri
paru -S dms-shell-niri
```

## Enable

```bash
sudo systemctl disable sddm gdm lightdm   # Disable any other DM
sudo systemctl enable greetd
reboot
```

## Note on TTY flash

- **Correct setup (user = your own username):** No flash on fast systems. Minimal on slow ones.
- **Wrong setup (user = greeter):** TTY flash on boot/logout is guaranteed because greetd must switch user contexts after authentication.
