# Enigma Browser

A minimalist, privacy-focused Gecko browser featuring a frosted-glass UI, floating rounded viewport, zero telemetry, and uBlock Origin pre-installed.

## Download & Install (Standalone)
Download the latest standalone builds from the **[Releases](../../releases)** page:
- **Linux (Universal):** `Enigma-Browser-x86_64.AppImage` (`chmod +x` and double-click to run)
- **Linux (Portable Archive):** `Enigma-Browser-Linux-x86_64.tar.xz`
- **Windows Setup** `Enigma-Browser-Windows-x64-Setup.exe`
- **Windows (Portable Archive)** `Enigma-Browser-Windows-x64-Portable.zip`

## Frosted Glass Blur Setup
- **KDE Plasma (Wayland):** Enable **Better Blur DX** / **Force Blur**.
- **Hyprland / Sway:** Enable `decoration { blur { enabled = true } }`.
- **GNOME:** Install **Blur my Shell**, disable *Opaque focused window*, and set Opacity to `254`.
- **No Blur Compositor:** Toggle frosted glass off anytime in **Settings -> Appearance**.

## Windows 11 - Frosted Glass blur Works out of the box.
- In case it doesn't work, check these:
Windows Settings → Personalization → Colors → Transparency effects must be On (this is Windows 11's default).
