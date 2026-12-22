# arkfd

**Native, high-performance FUSE3 client for Google Drive on Linux (pure C11).**  
Mount your Google Drive as a local folder on Linux — built for both **desktops** and **headless servers**.

[Website (arkfd.com)](https://arkfd.com) · [Step-by-Step Guide](https://arkfd.com/como-usar) · [Download Releases](https://github.com/EduardoEloyIrgang/arkfd-releases/releases)

![arkfd-gui showing Google Drive mounted locally](https://arkfd.com/arkfd-gui-en.png)

---

## Why arkfd?

- **On-demand local cache (4 MB sparse chunks):** Open and edit files directly in `~/gdrive` without mirroring your entire cloud storage to your SSD. Local cache stays within your configured limit (10 GB default).
- **Native C11 + FUSE3 + SQLite WAL + HTTP/2:** Low memory footprint and predictable performance without Electron or heavy runtimes.
- **Deletion & data safety:** Never calls `files.delete` — deletions move files to Google Drive trash (`trashed: true`), protected by a local circuit breaker, anti-zero-truncation upload guards, and preserved conflict copies.
- **Desktop GUI & Headless Server:** Use `arkfd-gui` (GTK3 + system tray) on the desktop, or run `arkfd` via `systemd` / `mount.arkfd` on servers with `rsync`, `cp`, and standard POSIX tools.
- **30-day free trial:** Test all features locally before activating a Pro license.

---

## Quick Start

### 1. Download & Install

Download the native package for your distribution (`.deb`, `.rpm`, `.pkg.tar.zst`) from [arkfd.com](https://arkfd.com/#precos) or [Releases](https://github.com/EduardoEloyIrgang/arkfd-releases/releases).

### 2. Authenticate & Mount (Desktop)

```bash
arkfd --auth
mkdir -p ~/gdrive
arkfd ~/gdrive
```

To unmount:

```bash
fusermount3 -u ~/gdrive
```

To mount automatically on login via `systemd` user service:

```bash
systemctl --user enable --now arkfd@default.service
```

> **Note (Google Cloud Console):** In **Testing** mode, Google expires OAuth refresh tokens every 7 days (`invalid_grant`). Publish your OAuth consent screen to **Production** in Google Cloud Console (`APIs & Services -> OAuth consent screen -> Audience`) to keep sessions long-lived. See the [step-by-step setup guide](https://arkfd.com/como-usar).

### 3. Headless Server (SSH Tunnel & `mount.arkfd`)

```bash
ssh -L 8080:127.0.0.1:8080 user@server
arkfd --auth --auth-port=8080
sudo mount -t arkfd -o uid=backup,gid=backup,_netdev default /mnt/gdrive

# Check file sync status by Drive path or local path below the active mount
arkfd -F /Documents/report.pdf
arkfd -F /home/eduardo/gdrive/Documents/report.pdf
```

---

## Supported Distributions

### Desktop (`arkfd` + `arkfd-gui` GTK3)

| Distribution | Supported Versions | Desktop Environments |
| --- | --- | --- |
| **Ubuntu** | 22.04, 24.04, 26.04 | GNOME, KDE Plasma, Cinnamon, XFCE, MATE |
| **Linux Mint** | 21 – 22.1 | GNOME, KDE Plasma, Cinnamon, XFCE, MATE |
| **Debian** | 12, 13 | GNOME, KDE Plasma, Cinnamon, XFCE, MATE |
| **Fedora** | 44, 45 | GNOME, KDE Plasma |
| **openSUSE** | 16.0 | GNOME, KDE Plasma |
| **Pop!_OS** | 22.04, 24.04 | COSMIC, GNOME, XFCE |
| **Zorin OS** | 17 – 17.2 | COSMIC, GNOME, XFCE |
| **Arch / Manjaro / EndeavourOS / CachyOS** | Current | KDE Plasma, GNOME, XFCE, Hyprland |
| **Bazzite / SteamOS / NixOS** | Current | KDE Plasma, GNOME, XFCE, Hyprland |

### Server (Headless `arkfd`)

| Distribution | Supported Versions |
| --- | --- |
| **Debian** | 12, 13 |
| **Ubuntu** | 22.04, 24.04, 26.04 |
| **Rocky Linux** | 9.0 – 9.5 |

---

## Release Verification

All release binaries, packages, and `SHA256SUMS` are GPG-signed.  
The desktop auto-updater (`arkfd-update`) verifies both SHA-256 checksums and the GPG signature before applying any update.

---

## Documentation & Support

- **Website:** [https://arkfd.com](https://arkfd.com)
- **Setup Guide (PT / EN / ES):** [https://arkfd.com/como-usar](https://arkfd.com/como-usar)
- **Privacy Policy:** [https://arkfd.com/politica-de-privacidade](https://arkfd.com/politica-de-privacidade)
- **Terms of Use:** [https://arkfd.com/termos-de-uso](https://arkfd.com/termos-de-uso)
