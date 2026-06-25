# DMS Greeter — From-Scratch Setup Guide

A step-by-step guide to setting up the DMS greeter on a fresh Arch Linux / CachyOS installation.

## Prerequisites

- A working Arch-based system (CachyOS, Arch Linux, EndeavourOS, etc.)
- System administration (`sudo`) access
- A Wayland compositor installed (niri in this example, but also supports Hyprland, sway, etc.)

## Step 1: Install Packages

```bash
# Core components
sudo pacman -S greetd greetd-agreety quickshell niri

# DMS shell (provides the greeter module)
# Option A: AUR via paru/yay
paru -S dms-shell-niri shorin-dms-niri-git

# Option B: If using the dms-greeter package (newer method)
paru -S greetd-dms-greeter-git
```

Alternatively, install via `dms` CLI directly (if using DMS):
```bash
dms greeter enable
```

## Step 2: Enable greetd Service

```bash
# Disable any existing display manager first
sudo systemctl disable sddm gdm lightdm

# Enable greetd
sudo systemctl enable greetd
```

## Step 3: Create Configuration Files

### 3.1 greetd Config (`/etc/greetd/config.toml`)

```toml
[terminal]
vt = 1

[default_session]
command = "/etc/greetd/greet-niri.sh"
user = "admin"        # ← change "admin" to your actual username
```

### 3.2 Greeter Startup Script (`/etc/greetd/greet-niri.sh`)

```sh
#!/bin/sh

export XDG_SESSION_TYPE=wayland
export QT_QPA_PLATFORM=wayland
export QT_WAYLAND_DISABLE_WINDOWDECORATION=1
export EGL_PLATFORM=gbm

exec niri -c /etc/greetd/dms-niri.kdl
```

Make it executable:
```bash
sudo chmod +x /etc/greetd/greet-niri.sh
```

### 3.3 niri Greeter Config (`/etc/greetd/dms-niri.kdl`)

```kdl
hotkey-overlay {
    skip-at-startup
}

environment {
    DMS_RUN_GREETER "1"        // Tells Quickshell/DMS to render the greeter (not desktop shell)
}

spawn-at-startup "sh" "-c" "qs -p /usr/share/quickshell/dms; niri msg action quit --skip-confirmation"

debug {
   keep-max-bpc-unchanged
}

gestures {
   hot-corners { off }
}

cursor {
    xcursor-theme "breeze_cursors"
    xcursor-size 24
}

output "DP-1" {                // ← Match these to your monitor
    mode "2560x1440@170.001"   // ← Your monitor's native resolution & refresh rate
    scale 1.25                 // ← Your preferred scaling
    position x=0 y=0
    variable-refresh-rate
}

layout {
   background-color "#000000"
}
```

> **IMPORTANT**: The `output` block must match your monitor. See `niri msg outputs` on your desktop session to get the correct values.

### 3.4 PAM Config (`/etc/pam.d/greetd`)

```bash
# Auto-configure PAM for greetd
dms greeter enable

# Or manually:
# The dms-greeter package usually handles this automatically.
# The config typically includes system-auth.
```

## Step 4: Verify the Setup

```bash
# Check greetd service status
sudo systemctl status greetd

# Check that the script exists and is executable
ls -la /etc/greetd/greet-niri.sh

# Check that dms QML files exist
ls /usr/share/quickshell/dms/DMSGreeter.qml
ls /usr/share/quickshell/dms/Modules/Greetd/GreeterContent.qml
```

## Step 5: Reboot or Start greetd

```bash
sudo systemctl start greetd
# OR simply:
reboot
```

The greeter should appear instead of the usual login screen.

## Step 6: Theme Syncing

To sync your DMS desktop theme (colors, wallpaper) to the greeter:

```bash
dms greeter sync
```

Alternatively, for manual ACL-based syncing:

```bash
# Add yourself to the greeter group
sudo usermod -aG greeter $USER

# Set ACLs to allow greeter to traverse your directories
setfacl -m u:greeter:x ~ ~/.config ~/.local ~/.cache ~/.local/state

# Set group ownership on config directories
sudo chgrp -R greeter ~/.config/DankMaterialShell
sudo chgrp -R greeter ~/.local/state/DankMaterialShell
sudo chgrp -R greeter ~/.cache/DankMaterialShell
sudo chmod -R g+rX ~/.config/DankMaterialShell ~/.cache/DankMaterialShell ~/.cache/quickshell

# Create symlinks
sudo ln -sf ~/.config/DankMaterialShell/settings.json /var/cache/dms-greeter/settings.json
sudo ln -sf ~/.local/state/DankMaterialShell/session.json /var/cache/dms-greeter/session.json
sudo ln -sf ~/.cache/DankMaterialShell/dms-colors.json /var/cache/dms-greeter/colors.json
```

## 🚨 Common Issue: TTY flash on boot/logout/restart

### Symptom

When the system boots, restarts, or you log out, the screen shows a Linux TTY (command line) for a moment before the DMS greeter or desktop appears.

### Root Cause

This happens because `exec niri -c /etc/greetd/dms-niri.kdl` in `greet-niri.sh` runs from a Linux TTY (VT). Before niri can take over the display and render the greeter, the underlying VT is briefly visible. This is inherent to how greetd works:

```
greetd.service starts (on VT 1)
     ↓
run /etc/greetd/greet-niri.sh
     ↓
◀──── VT 1 闪一下 ────→ 此时 niri 还没拉起 Wayland 输出
     ↓
niri starts with dms-niri.kdl
     ↓
qs (DMS greeter) loads
     ↓
Greeter UI is visible
```

On fast hardware (SSD, fast GPU, NVMe) this flash is milliseconds and invisible. On slower hardware (spinning disk, slower GPU), it's visible.

### Is it a problem?

No. This is **normal greetd behavior** and does not affect functionality. It happens the same way on all greetd-based systems regardless of greeter software.

### Can it be fixed?

Not meaningfully without replacing greetd itself with a display manager like SDDM/GDM that starts before VT is visible. If this is a concern, consider:

```bash
sudo systemctl enable sddm
sudo systemctl disable greetd
```

Otherwise, the greeter configuration is correct and this TTY flash is expected.

1. Check greetd logs: `journalctl -u greetd`
2. Verify `DMS_RUN_GREETER=1` is set in dms-niri.kdl
3. Try running the command manually as your user: `DMS_RUN_GREETER=1 qs -p /usr/share/quickshell/dms`
4. Verify quickshell is installed: `which qs`

### Greeter exits immediately back to TTY

1. Check the niri logs for errors
2. Make sure the `spawn-at-startup` command in dms-niri.kdl is exactly correct
3. The `qs` process must be started; if it crashes, niri will quit too

### Login fails with "Authentication error"

1. Check `/etc/pam.d/greetd` exists and is correct
2. Check PAM logs: `journalctl -f` while attempting login

### Theme/colors not syncing

1. Run `dms greeter sync` again
2. Check `/var/cache/dms-greeter/settings.json` exists
3. If using manual ACLs, verify greeter group membership

## Architecture Reference

For full details on how the greeter QML works, see [`ARCHITECTURE.md`](./ARCHITECTURE.md).
