> [!IMPORTANT]
> If your issue is related to a specific activity, please submit it to the [activity repository](https://github.com/KanashiiDev/web-presence-activities).

Linux-specific fixes for Web Presence. For general problems, see [Troubleshooting](Troubleshooting).

If the tray icon is visible, run **Tray → Debug → "Run IPC Diagnostic (Linux)"** to auto-check your setup. If there is no tray icon, start with [Tray Icon](#tray-icon).

## Tray Icon

The Web Presence desktop app is tray-only. If the tray icon doesn't appear, the app has no visible interface.

Install `libayatana-appindicator` for your distro:

```bash
sudo apt install libayatana-appindicator3-1        # Debian / Ubuntu / Mint
sudo pacman -S libayatana-appindicator             # Arch / Manjaro
sudo dnf install libayatana-appindicator-gtk3      # Fedora
sudo zypper install libayatana-appindicator3-1     # openSUSE
sudo xbps-install -S libayatana-appindicator       # Void
```

| DE / Compositor           | Status | Notes                                                                                                                                                                                                                                   |
| ------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| KDE, XFCE, MATE, Cinnamon | ✅     | Works out of the box                                                                                                                                                                                                                    |
| GNOME                     | ⚠️     | Requires [AppIndicator extension](https://extensions.gnome.org/extension/615/appindicator-support/): `sudo apt install gnome-shell-extension-appindicator` or `sudo pacman -S gnome-shell-extension-appindicator`. Restart shell after. |
| Hyprland / Sway / i3      | ⚠️     | Requires a tray-capable panel (e.g. `waybar` with `tray` module, `polybar`)                                                                                                                                                             |

---

## Discord Installation Types

| Type                       | IPC Support       | Required setup                                                                      |
| -------------------------- | ----------------- | ----------------------------------------------------------------------------------- |
| **Native** _(recommended)_ | ✅ Best           | None. Discord's official `.deb` / `.tar.gz`, or your distro's own package           |
| **AUR / AppImage**         | ✅ Usually works  | None; check socket path if issues                                                   |
| **Snap**                   | ⚠️ Needs config   | `sudo snap connect discord:discord-ipc`                                             |
| **Flatpak**                | ⚠️ Needs override | `flatpak override --user --filesystem=xdg-run/discord-ipc-0 com.discordapp.Discord` |

**Socket paths by install type:**

```
Native / AUR / AppImage  →  $XDG_RUNTIME_DIR/discord-ipc-0
Snap                     →  $XDG_RUNTIME_DIR/snap.discord/discord-ipc-0
Flatpak                  →  $XDG_RUNTIME_DIR/app/com.discordapp.Discord/discord-ipc-0
```

> [!NOTE]
> **AppImage:** If IPC still fails, try `ln -sf $XDG_RUNTIME_DIR/discord-ipc-0 /tmp/discord-ipc-0`

---

## Distro-Specific Setup

### Debian / Ubuntu / Mint / Pop!\_OS

Discord is not in the default repositories. Install it from the official `.deb` at [discord.com/download](https://discord.com/download) (or use Flatpak), then install the portal packages:

```bash
sudo apt install xdg-desktop-portal xdg-desktop-portal-gtk
```

> [!NOTE]
> **Ubuntu:** Discord may be installed as a Snap. Check with `snap list | grep discord` and run `sudo snap connect discord:discord-ipc` if so.

### Arch / Manjaro / EndeavourOS

```bash
sudo pacman -S discord xdg-desktop-portal xdg-desktop-portal-gtk
# AUR alternative: yay -S discord
```

> [!NOTE]
> **KDE:** Use `xdg-desktop-portal-kde` instead of `-gtk`.

### Fedora

Discord is not in the default Fedora repositories. Enable [RPM Fusion](https://rpmfusion.org/) (nonfree) and install it, or use Flatpak (see [Discord Installation Types](#discord-installation-types)).

```bash
sudo dnf install discord xdg-desktop-portal xdg-desktop-portal-gtk
```

> [!NOTE]
> **RHEL / CentOS / AlmaLinux / Rocky:** Discord is not available in the default repos, so use Flatpak. See [Discord Installation Types](#discord-installation-types).

> [!NOTE]
> **SELinux:** May silently block IPC. Check denials: `ausearch -m avc -ts recent | grep discord`. Temporarily disable it to test: `sudo setenforce 0`. Create a policy module for a permanent fix.

### openSUSE

```bash
# Tumbleweed
sudo zypper install discord xdg-desktop-portal xdg-desktop-portal-gtk

# Leap: Discord not in repos; use Flatpak (see above)
```

### NixOS

```nix
# configuration.nix
environment.systemPackages = with pkgs; [ discord xdg-desktop-portal xdg-desktop-portal-gtk ];
```

```nix
# home-manager
home.packages = with pkgs; [ discord ];
```

If `XDG_RUNTIME_DIR` is missing, add this to Home Manager:

```nix
home.sessionVariables.XDG_RUNTIME_DIR = "/run/user/${toString config.users.users.<yourUser>.uid}";
```

### Void Linux

Void uses `runit`, so `XDG_RUNTIME_DIR` is not set automatically. Discord is in the nonfree repository.

```bash
sudo xbps-install -S void-repo-nonfree
sudo xbps-install -S discord xdg-desktop-portal xdg-desktop-portal-gtk

# Add to ~/.profile:
export XDG_RUNTIME_DIR=/run/user/$(id -u)
mkdir -p $XDG_RUNTIME_DIR && chmod 700 $XDG_RUNTIME_DIR
```

> [!TIP]
> Install `elogind` to manage this automatically: `sudo xbps-install -S elogind && sudo ln -s /etc/sv/elogind /var/service/`

### Alpine Linux

Discord's binary requires `glibc`, so use Flatpak instead.

```bash
sudo apk add flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.discordapp.Discord
flatpak override --user --filesystem=xdg-run/discord-ipc-0 com.discordapp.Discord

# Add to ~/.profile if XDG_RUNTIME_DIR is missing:
export XDG_RUNTIME_DIR=/run/user/$(id -u) && mkdir -p $XDG_RUNTIME_DIR
```

### Gentoo

```bash
eselect repository enable guru && emaint -r guru sync
emerge --ask net-im/discord-bin xdg-desktop-portal xdg-desktop-portal-gtk
```

### Solus

```bash
sudo eopkg install discord xdg-desktop-portal xdg-desktop-portal-gtk
```

### MX Linux / antiX

These run either systemd or SysV, so `XDG_RUNTIME_DIR` may be missing on SysV. Install Discord from the official `.deb` (see [Debian / Ubuntu](#debian--ubuntu--mint--pop_os)), then:

```bash
sudo apt install xdg-desktop-portal xdg-desktop-portal-gtk

# If XDG_RUNTIME_DIR is not set, add to ~/.profile:
export XDG_RUNTIME_DIR=/run/user/$(id -u) && mkdir -p $XDG_RUNTIME_DIR
```

---

## Common Issues

**Do not run Discord as root.** IPC sockets require a regular user session.

**XDG_RUNTIME_DIR not set.** Common on non-systemd distros (Void, Alpine, Gentoo OpenRC, Devuan, MX SysV). Fix:

```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)
mkdir -p $XDG_RUNTIME_DIR && chmod 700 $XDG_RUNTIME_DIR
```

Install `elogind` (OpenRC) or `seatd` to manage this automatically.

**Wayland: portal backend.** Install the backend matching your DE:

| DE             | Package                       |
| -------------- | ----------------------------- |
| GNOME          | `xdg-desktop-portal-gnome`    |
| KDE            | `xdg-desktop-portal-kde`      |
| Hyprland       | `xdg-desktop-portal-hyprland` |
| Sway / wlroots | `xdg-desktop-portal-wlr`      |
| Other          | `xdg-desktop-portal-gtk`      |

Then restart the portal: `systemctl --user restart xdg-desktop-portal`

**AppArmor (Ubuntu/Debian).** Check denials: `sudo dmesg | grep -i apparmor | grep discord`

**Stale sockets.** Discord uses `discord-ipc-0` through `discord-ipc-9`. Remove leftovers if Discord isn't running: `rm $XDG_RUNTIME_DIR/discord-ipc-*`

**Manual socket check:**

```bash
ls -la $XDG_RUNTIME_DIR/discord-ipc-0                       # Native / AUR / AppImage
ls -la $XDG_RUNTIME_DIR/snap.discord/discord-ipc-0          # Snap
ls -la $XDG_RUNTIME_DIR/app/com.discordapp.Discord/         # Flatpak
```

The socket must be owned by your user, not root.

---

## Still Not Working?

1. Run **Tray → Debug → "Run IPC Diagnostic (Linux)"**.
2. Confirm Discord is running and logged in.
3. Verify `$XDG_RUNTIME_DIR` is set and the socket file exists.
4. Check SELinux/AppArmor denials.
5. On non-systemd distros, make sure `elogind` or `seatd` is running.
6. Open an issue with the diagnostic output attached.
