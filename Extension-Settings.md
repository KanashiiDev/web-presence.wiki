## Overview

The Settings panel lets you customize how the Web Presence extension looks and behaves. You can change the visual theme, set a background image, adjust colors, configure network ports, control data processing, and manage your backups.

---

## Appearance

### Theme

Choose between **Dark** (default) and **Light** mode. The theme controls the overall color scheme of the popup window.

### Custom Colors

You can override individual UI colors to match your personal preference:

- **Background Color** - Main panel background
- **Foreground Color** - Card and container backgrounds
- **Accent Color** - Buttons and active elements
- **Scrollbar Color** - Custom scrollbar appearance
- **Border Color** - Dividers and outlines
- **Text Color** - All text content
- **Link Color** - Hyperlinks

**How to use:**

1. Click the gear icon next to "Color Settings".
2. Click any color swatch to open the color picker.
3. Select your desired color. Changes apply immediately.

Click the "X" button next to any color to revert it to the theme default. Use the "Remove Colors" button to reset all custom colors at once.

### Background Image

Add a custom background image to personalize the popup and dashboard:

1. Click the gear icon next to "Background Image".
2. Enter an image URL in the text field.
3. Adjust the image using the sliders:

| Control    | Effect                                     |
| ---------- | ------------------------------------------ |
| Blur       | Softens the background image (0-40px)      |
| Brightness | Makes the image lighter or darker (0-200%) |
| Saturation | Controls color intensity (0-200%)          |
| Position   | Shifts the image horizontally (0-100%)     |

Click the "X" button to remove the background image entirely.

### Animation Preferences

Controls UI motion effects throughout the extension:

| Setting | Result                                                     |
| ------- | ---------------------------------------------------------- |
| System  | Follows your operating system's "Reduce motion" preference |
| Always  | All animations enabled                                     |
| Never   | All animations disabled (accessibility friendly)           |

---

## Behavior

### Title Normalization

Many music websites include artist names in the song title (e.g., "Song Title - Artist Name"). Normalization cleans this up before sending it to Discord.

| Mode       | What It Does                                           |
| ---------- | ------------------------------------------------------ |
| Enable     | Extracts artist and title separately, sends clean data |
| Clean Only | Removes separators but doesn't extract artist info     |
| Disable    | Sends the raw title exactly as received                |

Click the "i" icon next to this setting for detailed examples of each mode.

### Debug Mode

Toggle **Activate Debug Mode** to make the extension log detailed information to the browser console. This is useful for:

- Troubleshooting why a website isn't detected
- Reporting issues to developers
- Understanding what data is being captured

> [!NOTE]
> Only enable this while actively debugging, as it creates additional log output.

---

## Network

### Port Configuration

The extension communicates with the Web Presence desktop app. In most cases, you won't need to change these settings.

| Port             | Purpose                                        |
| ---------------- | ---------------------------------------------- |
| RPC Port         | Main communication with the desktop app        |
| Discord Web Port | Communication with the Discord web integration |

**To change a port:**

1. Enter the new port number.
2. Click "Apply".
3. Click "Restart Extension" to activate the change.

The desktop app picks up the new port automatically, so you don't need to change it there.

---

## Data Management

### Backup & Restore

Opens a separate page for safeguarding your configuration:

- **Export Backup** - Creates a JSON file containing:
  - All your settings and preferences
  - Custom activities you've created
  - User scripts you've added
  - Color customizations
- **Import Backup** - Restores from a previously exported file
- **Sync History** - Forces a manual sync between the extension and desktop app history databases

### Factory Reset

Returns all extension settings to their installation defaults.

**How it works:**

1. Click the "Factory Reset" button.
2. The button changes to "Confirm?" for 5 seconds.
3. Click again to confirm.

> [!WARNING]
> This resets everything. Nothing is kept.

### User Script Manager

Opens the Script Manager, where you create and manage custom JavaScript activities for websites. This is an advanced feature for adding support for websites not included by default. See the [UserScript Method](UserScript-Method).

### Restart Extension

Reloads the entire extension. Required after:

- Changing port settings
- Some debug mode toggles
- Certain activity modifications
