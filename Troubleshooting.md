> [!IMPORTANT]
> If your issue is related to a specific activity, please submit it to the [activity repository](https://github.com/KanashiiDev/discord-music-rpc-activities).

## Activity Not Showing in Discord?

- Desktop app is running in system tray
- Website is supported and extension is enabled
- A song is actually playing (not paused or muted)
- The music tab is not minimized
- **"Share my activity"** is enabled in Discord:
  - User Settings (gear icon) → Activity Privacy → Toggle on
- If Discord runs as administrator, run Web Presence as administrator too
- Check logs for errors:
  - **Server logs:** Tray app → "Open logs" (Debug section)
  - **Extension logs:** Extension popup → Settings → Toggle "Activate Debug Mode" → Check browser console


## Browser Related Issues

Modern browsers use methods such as freezing background tabs and restricting JavaScript to save resources. This can cause issues with rich presence updates.

### Chrome

#### Disable Memory Saver and Energy Saver

1. Open:

   ```
   chrome://settings/performance
   ```

2. Turn **OFF "Memory Saver"**

3. Turn **OFF "Energy Saver"**

---

#### Add Site Exception

1. Open:

   ```
   chrome://settings/performance
   ```

2. Click **"Add"** next to:

   ```
   Always keep these sites active
   ```

3. Add your website.

---

#### Disable Background Throttling & Window Occlusion

Chrome sometimes slows down background tabs. If your site is not updating properly, you can apply advanced settings:

##### Windows

You can run a pre-made Registry file and restart Chrome.
[**[Click here to download Registry file]**](https://github.com/KanashiiDev/discord-music-rpc/blob/7c2d3a66ede1fea870ba80c6ecd55f9001c8123f/scripts/chrome-occlusion-disable.reg)

This file sets the following registry keys:

```reg
[HKEY_LOCAL_MACHINE\Software\Policies\Google\Chrome]
"IntensiveWakeUpThrottlingEnabled"=dword:0
"WindowOcclusionEnabled"=dword:0

[HKEY_CURRENT_USER\Software\Policies\Google\Chrome]
"IntensiveWakeUpThrottlingEnabled"=dword:0
"WindowOcclusionEnabled"=dword:0
```

What this does:
Stops Chrome from slowing down background tabs. Prevents "window occlusion" from pausing tabs when they're hidden.

---

##### Linux

> **Note:** If you are using **Chromium** instead of Google Chrome, replace the path with:
> `/etc/chromium/policies/managed/`

1. Open the terminal (Ctrl+Alt+T on most distributions).
2. Create the managed policies folder if it doesn't exist:

```bash
sudo mkdir -p /etc/opt/chrome/policies/managed/
```

3. Create the policy file:

```bash
sudo nano /etc/opt/chrome/policies/managed/background_throttle.json
```

4. Paste this content into the file:

```json
{
  "IntensiveWakeUpThrottlingEnabled": false,
  "WindowOcclusionEnabled": false
}
```

5. Save the file (`Ctrl+O` in nano) and exit (`Ctrl+X`).
6. Restart Chrome.

---

##### macOS

1. Open **Terminal** (`Applications → Utilities → Terminal`)

2. Create the managed policies folder if it doesn't exist:

```bash
sudo mkdir -p "/Library/Managed Preferences/"
```

3. Create the policy file:

```bash
sudo nano "/Library/Managed Preferences/com.google.Chrome.plist"
```

4. Paste this content into the file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>IntensiveWakeUpThrottlingEnabled</key>
    <false/>
    <key>WindowOcclusionEnabled</key>
    <false/>
</dict>
</plist>
```

5. Save the file (`Ctrl+O` in nano) and exit (`Ctrl+X`).

6. Restart Chrome.

> **Note:** If policies are not applying, try placing the file in the user-specific folder instead:
> `/Library/Managed Preferences/<your_username>/com.google.Chrome.plist`

---



## Firefox
### About Config Method

1. Open:

   ```
   about:config
   ```

2. Click **Accept the Risk**

3. Search and set the following values to **false**:

   ```
   dom.suspend_inactive.enabled
   widget.windows.window_occlusion_tracking.enabled
   widget.windows.window_occlusion_tracking_display_state.enabled
   widget.windows.window_occlusion_tracking_session_lock.enabled
   ```

4. Search and set the following values to **0**:

   ```
   dom.min_background_timeout_value
   dom.timeout.background_throttling_max_budget
   dom.min_background_timeout_value_without_budget_throttling
   ```

---

### Performance Settings

1. Open:

   ```
   about:preferences
   ```

2. Scroll to **Performance**

3. Uncheck:

   ```
   Use recommended performance settings
   ```

---


## Linux-Specific Issues

Run **Tray → Debug → "Run IPC Diagnostic (Linux)"** to auto-check your setup.

---

### Tray Icon

Web Presence Desktop App is tray-only. If the tray icon doesn't appear, the app has no visible interface.

Install `libayatana-appindicator` for your distro:

```bash
sudo apt install libayatana-appindicator3-1        # Debian / Ubuntu / Mint
sudo pacman -S libayatana-appindicator             # Arch / Manjaro
sudo dnf install libayatana-appindicator-gtk3      # Fedora
sudo zypper install libayatana-appindicator3-1     # openSUSE
sudo xbps-install -S libayatana-appindicator       # Void
```

| DE / Compositor           | Status | Notes                                                                                                                                                                                                                                    |
| ------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| KDE, XFCE, MATE, Cinnamon | ✅     | Works out of the box                                                                                                                                                                                                                     |
| GNOME                     | ⚠️     | Requires [AppIndicator extension](https://extensions.gnome.org/extension/615/appindicator-support/) — `sudo apt install gnome-shell-extension-appindicator` or `sudo pacman -S gnome-shell-extension-appindicator`. Restart shell after. |
| Hyprland / Sway / i3      | ⚠️     | Requires a tray-capable panel (e.g. `waybar` with `tray` module, `polybar`)                                                                                                                                                              |

---

### Discord Installation Types

| Type                       | IPC Support       | Required setup                                                                      |
| -------------------------- | ----------------- | ----------------------------------------------------------------------------------- |
| **Native** _(recommended)_ | ✅ Best           | None                                                                                |
| **AUR / AppImage**         | ✅ Usually works  | None; check socket path if issues                                                   |
| **Snap**                   | ⚠️ Needs config   | `sudo snap connect discord:discord-ipc`                                             |
| **Flatpak**                | ⚠️ Needs override | `flatpak override --user --filesystem=xdg-run/discord-ipc-0 com.discordapp.Discord` |

**Socket paths by install type:**

```
Native / AUR / AppImage  →  $XDG_RUNTIME_DIR/discord-ipc-0
Snap                     →  $XDG_RUNTIME_DIR/snap.discord/discord-ipc-0
Flatpak                  →  $XDG_RUNTIME_DIR/app/com.discordapp.Discord/discord-ipc-0
```

> **AppImage:** If IPC still fails, try `ln -sf $XDG_RUNTIME_DIR/discord-ipc-0 /tmp/discord-ipc-0`

---

### Distro-Specific Setup

#### Debian / Ubuntu / Mint / Pop!\_OS

```bash
sudo apt install discord xdg-desktop-portal xdg-desktop-portal-gtk
```

> **Ubuntu:** May auto-install Discord as Snap. Check with `snap list | grep discord` and run `sudo snap connect discord:discord-ipc` if so.

#### Arch / Manjaro / EndeavourOS

```bash
sudo pacman -S discord xdg-desktop-portal xdg-desktop-portal-gtk
# AUR alternative: yay -S discord
```

> **KDE:** Use `xdg-desktop-portal-kde` instead of `-gtk`.

#### Fedora

```bash
sudo dnf install discord xdg-desktop-portal xdg-desktop-portal-gtk
```

> **RHEL / CentOS / AlmaLinux / Rocky:** Discord not in default repos — use Flatpak. See the [Flatpak setup](#discord-installation-types) above.
>
> **SELinux:** May silently block IPC. Check denials: `ausearch -m avc -ts recent | grep discord`. Temporarily disable to test: `sudo setenforce 0`. Create a policy module for a permanent fix.

#### openSUSE

```bash
# Tumbleweed
sudo zypper install discord xdg-desktop-portal xdg-desktop-portal-gtk

# Leap — Discord not in repos; use Flatpak (see above)
```

#### NixOS

```nix
# configuration.nix
environment.systemPackages = with pkgs; [ discord xdg-desktop-portal xdg-desktop-portal-gtk ];
```

```nix
# home-manager
home.packages = with pkgs; [ discord ];
```

If `XDG_RUNTIME_DIR` is missing, add to Home Manager:

```nix
home.sessionVariables.XDG_RUNTIME_DIR = "/run/user/${toString config.users.users.<yourUser>.uid}";
```

#### Void Linux

Void uses `runit` — `XDG_RUNTIME_DIR` is not set automatically.

```bash
sudo xbps-install -S discord xdg-desktop-portal xdg-desktop-portal-gtk

# Add to ~/.profile:
export XDG_RUNTIME_DIR=/run/user/$(id -u)
mkdir -p $XDG_RUNTIME_DIR && chmod 700 $XDG_RUNTIME_DIR
```

> Install `elogind` to manage this automatically: `sudo xbps-install -S elogind && sudo ln -s /etc/sv/elogind /var/service/`

#### Alpine Linux

Discord's binary requires `glibc`; use Flatpak instead.

```bash
sudo apk add flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.discordapp.Discord
flatpak override --user --filesystem=xdg-run/discord-ipc-0 com.discordapp.Discord

# Add to ~/.profile if XDG_RUNTIME_DIR is missing:
export XDG_RUNTIME_DIR=/run/user/$(id -u) && mkdir -p $XDG_RUNTIME_DIR
```

#### Gentoo

```bash
eselect repository enable guru && emaint -r guru sync
emerge --ask net-im/discord-bin xdg-desktop-portal xdg-desktop-portal-gtk
```

#### Solus

```bash
sudo eopkg install discord xdg-desktop-portal xdg-desktop-portal-gtk
```

#### MX Linux / antiX

Runs either systemd or SysV — `XDG_RUNTIME_DIR` may be missing on SysV.

```bash
sudo apt install discord xdg-desktop-portal xdg-desktop-portal-gtk

# If XDG_RUNTIME_DIR is not set, add to ~/.profile:
export XDG_RUNTIME_DIR=/run/user/$(id -u) && mkdir -p $XDG_RUNTIME_DIR
```

---

### Common Issues

**Do not run Discord as root** — IPC sockets require a regular user session.

**XDG_RUNTIME_DIR not set** — Common on non-systemd distros (Void, Alpine, Gentoo OpenRC, Devuan, MX SysV). Fix:

```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)
mkdir -p $XDG_RUNTIME_DIR && chmod 700 $XDG_RUNTIME_DIR
```

Install `elogind` (OpenRC) or `seatd` to manage this automatically.

**Wayland — portal backend** — Install the backend matching your DE:

| DE             | Package                       |
| -------------- | ----------------------------- |
| GNOME          | `xdg-desktop-portal-gnome`    |
| KDE            | `xdg-desktop-portal-kde`      |
| Hyprland       | `xdg-desktop-portal-hyprland` |
| Sway / wlroots | `xdg-desktop-portal-wlr`      |
| Other          | `xdg-desktop-portal-gtk`      |

Then restart: `systemctl --user restart xdg-desktop-portal`

**AppArmor (Ubuntu/Debian)** — Check denials: `sudo dmesg | grep -i apparmor | grep discord`

**Stale sockets** — Discord uses `discord-ipc-0` through `discord-ipc-9`. Remove leftovers if Discord isn't running: `rm $XDG_RUNTIME_DIR/discord-ipc-*`

**Manual socket check:**

```bash
ls -la $XDG_RUNTIME_DIR/discord-ipc-0                       # Native / AUR / AppImage
ls -la $XDG_RUNTIME_DIR/snap.discord/discord-ipc-0          # Snap
ls -la $XDG_RUNTIME_DIR/app/com.discordapp.Discord/          # Flatpak
```

Socket must be owned by your user, not root.

---

### Still Not Working?

1. Run **Tray → Debug → "Run IPC Diagnostic (Linux)"**.
2. Confirm Discord is running and logged in.
3. Verify `$XDG_RUNTIME_DIR` is set and the socket file exists.
4. Check SELinux/AppArmor denials.
5. On non-systemd: ensure `elogind` or `seatd` is running.
6. Open an issue with the diagnostic output attached.
