> [!IMPORTANT]
> If your issue is related to a specific activity, please submit it to the [activity repository](https://github.com/KanashiiDev/web-presence-activities).

## Activity Not Showing in Discord?

Using Linux? See [Troubleshooting (Linux)](Troubleshooting-Linux) for tray, IPC and distro-specific fixes.

Check the following:

- The desktop app is running in the system tray.
- The website is supported and the extension is enabled.
- Media is actually playing (not paused or muted).
- The music tab is not minimized.
- **"Share my activity"** is enabled in Discord: User Settings (gear icon) → Activity Privacy → toggle on.
- If Discord runs as administrator, run Web Presence as administrator too.

If it still doesn't work, check the logs:

- **Desktop app logs:** Tray icon → Debug → "Open logs"
- **Extension logs:** Extension popup → Settings → toggle **Activate Debug Mode** → check the browser console

---

## Browser-Related Issues

Modern browsers use methods such as freezing background tabs and restricting JavaScript to save resources. This can cause issues with rich presence updates.

### Chrome

#### Disable Memory Saver and Energy Saver

1. Open:

```
chrome://settings/performance
```

2. Turn **OFF "Memory Saver"**.
3. Turn **OFF "Energy Saver"**.

---

#### Add a Site Exception

1. Open:

```
chrome://settings/performance
```

2. Click **"Add"** next to:

```
Always keep these sites active
```

3. Enter the address of your music site (e.g. `music.example.com`).

---

#### Disable Background Throttling and Window Occlusion

Chrome sometimes slows down background tabs. If your site is not updating properly, you can apply advanced settings.

These settings do two things:

- Stop Chrome from slowing down background tabs.
- Prevent "window occlusion" from pausing tabs when they are hidden.

##### Windows

Run a pre-made Registry file and restart Chrome.

[**[Click here to download the Registry file]**](https://github.com/KanashiiDev/web-presence/blob/7c2d3a66ede1fea870ba80c6ecd55f9001c8123f/scripts/chrome-occlusion-disable.reg)

This file sets the following registry keys:

```reg
[HKEY_LOCAL_MACHINE\Software\Policies\Google\Chrome]
"IntensiveWakeUpThrottlingEnabled"=dword:0
"WindowOcclusionEnabled"=dword:0

[HKEY_CURRENT_USER\Software\Policies\Google\Chrome]
"IntensiveWakeUpThrottlingEnabled"=dword:0
"WindowOcclusionEnabled"=dword:0
```

---

##### Linux

> [!NOTE]
> If you are using **Chromium** instead of Google Chrome, replace the path with `/etc/chromium/policies/managed/`.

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

5. Save the file (`Ctrl+O`, then `Enter`) and exit (`Ctrl+X`).
6. Restart Chrome.

---

##### macOS

1. Open **Terminal** (`Applications → Utilities → Terminal`).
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

5. Save the file (`Ctrl+O`, then `Enter`) and exit (`Ctrl+X`).
6. Restart Chrome.

> [!NOTE]
> If the policies are not applied, try placing the file in the user-specific folder instead: `/Library/Managed Preferences/<your_username>/com.google.Chrome.plist`

---

### Firefox

#### Option 1: about:config

1. Open:

```
about:config
```

2. Click **Accept the Risk**.
3. Search for the following preferences and set them to **false**:

```
dom.suspend_inactive.enabled
widget.windows.window_occlusion_tracking.enabled
widget.windows.window_occlusion_tracking_display_state.enabled
widget.windows.window_occlusion_tracking_session_lock.enabled
```

4. Search for the following preferences and set them to **0**:

```
dom.min_background_timeout_value
dom.timeout.background_throttling_max_budget
dom.min_background_timeout_value_without_budget_throttling
```

---

#### Option 2: Performance Settings

1. Open:

```
about:preferences
```

2. Scroll to **Performance**.
3. Uncheck **Use recommended performance settings**.
