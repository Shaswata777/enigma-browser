[README.md](https://github.com/user-attachments/files/36320223/README.md)
# Enigma Browser

A minimalist, privacy-focused Gecko browser featuring a frosted-glass UI, floating rounded viewport, zero telemetry, and uBlock Origin pre-installed.

## Download & Install (Standalone)
Download the latest standalone builds from the **[Releases](../../releases)** page:
- **Linux (Universal):** `Enigma-Browser-x86_64.AppImage` (`chmod +x` and double-click to run)
- **Linux (Portable Archive):** `Enigma-Browser-Linux-x86_64.tar.xz`
- **Arch / CachyOS:** `enigma-browser-1.0.0-1-x86_64.pkg.tar.zst` (`sudo pacman -U ...`)

## Frosted Glass Blur Setup
- **KDE Plasma (Wayland):** Enable **Better Blur DX** / **Force Blur**.
- **Hyprland / Sway:** Enable `decoration { blur { enabled = true } }`.
- **GNOME:** Install **Blur my Shell**, disable *Opaque focused window*, and set Opacity to `254`.
- **No Blur Compositor:** Toggle frosted glass off anytime in **Settings -> Appearance**.
