This guide explains how to create parsers that extract song info (title, artist, album image, duration, etc.) from music websites.

You can add a parser in **three ways**:

---

## Option 1: UI Method (No Code)

You don't need to write any code. Just follow these steps:

1. **Click the plugin icon** in your browser.
2. Click **"Add Music Site"**.
3. On the opened section, click the **"+" icon** next to each required element:
   - Title
   - (Optional) Artist / Album Image / Time Passed / Duration
4. In the **"Most Stable Selector"** section, choose the selector that looks the cleanest and most stable.
5. Click **"Save"** and refresh the page.

### Notes

- If the song **"Artist"** and **"Title"** are combined, you can add the same selector to both sections. The application will automatically separate them (if normalization enabled in extension settings).
- If only **"Duration"** is available, you can still add it. The app will calculate playback time starting from when the song changes until the full duration is reached.
- If **"Time Passed"** and **"Duration"** are combined (e.g., `0:12 / 2:20`), you can use the same selector for both.
- You can add any link you want in the **"Link"** field, or leave it blank. If left blank, the current site's address will be used automatically.
- To apply your parser to the entire site, simply leave the **regex** field empty.
- You can add multiple regex patterns. There are two ways to do this:
  1. `regex1,regex2`
  2. `[/regex1/, /regex2/]`

---

## Option 2: UserScript Method

You can add your own custom music parsers directly from the extension using the built-in **UserScript Manager**. This allows you to create and manage scripts that extract track data (title, artist, album art, etc.) from any website.

### How to Add a UserScript

**1. Open the Script Manager**
- In the extension popup, click **"Open Script Manager"**.
- A new window will open showing the list of your current user scripts.

**2. Create a New Script**
- Click the **"+ New Script"** button.
- Fill in the following fields:
  - **Script Name** – A friendly name for your parser (e.g. "My Music Parser").
  - **Description** – A short note about what the script does.
  - **Authors** – Comma-separated list of authors (optional).
  - **Domain** – The website domain where the script should run (e.g. `musicwebsite.com`). Do not include `https://` or trailing slashes.
  - **URL Pattern(s)** – (Optional) Regex patterns to restrict the script to specific pages (e.g. `player.*`). Leave as `.*` to match all pages on the domain.

**3. Write the Script Code**

The script editor runs your code repeatedly in the background to keep the RPC status up to date. Your job is to **assign values to the required variables** using JavaScript - the engine reads them automatically after each run.

The following variables are **required**:

```js
let title = "";       // Song title
let artist = "";      // Artist name
let image = "";       // Album art URL (or null)
let source = "";      // Source label shown in Discord (e.g. "Spotify")
let songUrl = "";     // Direct URL to the current track
let timePassed = null; // Current playback position in seconds (or null)
let duration = null;   // Total track duration in seconds (or null)
```

You can also define these **optional** variables:

```js
let isPlaying = false; // Any truthy value indicating active playback; used for cast support
let buttons = [        // Up to 2 buttons shown in the Discord RPC
  { link: "https://...", text: "Open Track" },
  { link: "https://...", text: "View Artist" },
];
```

> ⚠️ **Important:** These must be declared with `let` at the top level of your script. The engine reads the variable values directly - do **not** use `return`. Any `return` statement will be ignored.

A minimal working example:
```js
let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
let artist = document.querySelector(".artist-name")?.textContent?.trim() ?? "";
let image = document.querySelector(".album-art")?.src ?? null;
let source = "My Music Site";
let songUrl = window.location.href;
let timePassed = null;
let duration = null;
let isPlaying = !document.querySelector("audio")?.paused;
let buttons = [
  { link: songUrl, text: "Open Track" }
];

// You can also use async/await to fetch data from an API:
const response = await fetch("https://api.example.com/now-playing");
const data = await response.json();
title = data.title ?? title;
artist = data.artist ?? artist;
timePassed = data.position ?? null;
duration = data.duration ?? null;
```

**4. Save Your Script**
- Click **"Save Script"** once you're done.
- The script will appear in your list and can be enabled, edited, exported, or deleted at any time.

---

### Optional: Using Custom Settings

Each script can expose **adjustable settings** that appear in the extension popup, such as toggles, text inputs, or dropdowns.

**To create a new setting:**
1. In the Script Editor, scroll to the **"Manage Settings"** section.
2. Click **"Generate Settings"**.
3. Fill in:
   - **Variable Name** – How you'll reference it in your code (e.g. `showArtist`).
   - **Label** – Display name shown in the popup.
   - **Type** – `text`, `checkbox`, or `select`.
   - **Default Value** – The initial value.
4. Click **"Create Setting"** - the generated line will appear and can be copied into your script.

In your script code, use it like this:

```js
const showArtist = await useSetting("showArtist", "Show Artist Name", "checkbox", true);

let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
let artist = showArtist
  ? document.querySelector(".artist-name")?.textContent?.trim() ?? ""
  : "";
// ...
```

To modify an existing setting's label or default value, click **"Edit Settings"** in the editor.

---
## Option 3: Build Method (Developers)

This method lets you write a JavaScript parser directly into the extension's source code. It's the most powerful approach and gives you access to advanced helper functions not available in the other options.

### Step 1 - Create Your Parser File

Inside the project folder, navigate to `extension/parsers/` and create a new file named after the site you're adding (e.g., `myMusicSite.js`).

### Step 2 - Register the Parser

Your file must call `registerParser()` with a configuration object. Here's a clean, minimal template to get started:

```js
registerParser({
  // --- Required ---
  domain: "example.com",
  title: "Example",
  category: "platform", // One of: "radio", "platform", "aggregator"

  // --- Optional ---
  homepage: "https://example.com",
  description: "My parser for Example Music.",
  authors: ["yourName"],
  authorsLinks: ["https://github.com/yourName"],
  tags: ["rock", "community"],
  urlPatterns: [/.*/],
  mode: "listen", // "listen" or "watch"

  fn: async function ({ accessWindow, useSetting, iframeData }) {
    return {
      title: getText(".now-playing-title"),
      artist: getText(".now-playing-artist"),
      image: getImage("img.album_art"),
      timePassed: getText(".time-display-played"),
      duration: getText(".time-display-total"),
      source: "Example",
      songUrl: "https://example.com/song",
      isPlaying: Boolean(document.querySelector("#pauseSongButton")),
      buttons: [
        { text: "Listen Along", link: "https://example.com/song" },
      ],
    };
  },
});
```

### Step 3 - Use Advanced Features (Optional)

#### Custom Settings (useSetting)

```js
fn: async function ({ useSetting }) {
  const showArtist = await useSetting("showArtist", { en: "Show Artist Name" }, "checkbox", true);
  const customLabel = await useSetting("customLabel", { en: "Custom Source Label" }, "text", "My Station");
  const quality = await useSetting("quality", { en: "Stream Quality" }, "select", [
    { value: "high", label: { en: "High" }, selected: true },
    { value: "medium", label: { en: "Medium" } },
  ]);

  return {
    source: showArtist ? customLabel : "",
  };
},
```

#### Accessing JavaScript Variables on the Page (accessWindow)

```js
fn: async function ({ accessWindow }) {
  const track = await accessWindow("player.getCurrentAudio");
  const [audio, playlist] = await Promise.all([
    accessWindow("player.getCurrentAudio"),
    accessWindow("player.getPlaylist"),
  ]);

  return {
    title:  audio?.title  ?? "",
    artist: audio?.artist ?? "",
  };
},
```

> `accessWindow` returns `null` if the property doesn't exist or throws an error - always handle this gracefully.

#### Reading Data from Iframes (iframeFn)

```js
registerParser({
  domain: "example.com",
  title: "Example",
  category: "platform",
  iframeOrigins: ["player.example.com"],

  fn: async function ({ iframeData }) {
    if (!iframeData) return {};

    return {
      title: iframeData.title,
      isPlaying: iframeData.isPlaying,
      timePassed: String(iframeData.currentTime),
      duration: String(iframeData.duration),
    };
  },

  iframeFn: function () {
    const video = document.querySelector("video");
    return {
      title: document.querySelector(".track-title")?.textContent ?? "",
      isPlaying: !video?.paused,
      currentTime: video?.currentTime,
      duration: video?.duration,
    };
  },
});
```

> `iframeData.lastValidValues` holds the last non-null values for each field - useful as a fallback when data is temporarily unavailable.

---

### Available Helper Functions

#### getText(selector, options?)

Reads the text content (or an attribute) of a DOM element matching the given CSS selector.

| Parameter | Type | Description |
|---|---|---|
| `selector` | `string` | CSS selector (e.g., `".now-playing-title"`) |
| `options.attr` | `string` | Read an attribute instead of text (e.g., `"href"`, `"title"`) |
| `options.transform` | `function` | A function to modify the result before returning it |
| `options.root` | `Element` | Search within a specific element instead of the whole page |

```js
getText(".now-playing-title");
getText(".song-link", { attr: "href" });
getText(".song-link", { attr: "href", transform: (v) => v.replace(/^\//, "") });
```

#### getImage(selector, root?)

Extracts an image URL from a DOM element.

```js
getImage(".album-cover img");
getImage(".hero-banner");
getImage(".track-card");
```

**Search priority:** direct `<img>` src → CSS `background-image` → first child `<img>` src.

#### getTextAll(selector, options?)

Same as `getText`, but returns an array of results for all matching elements.

```js
getTextAll(".track-list .title");
// → ["Song 1", "Song 2", "Song 3"]
```

#### getImageAll(selector, root?)

Same as `getImage`, but returns an array of image URLs for all matching elements.

```js
getImageAll(".playlist-item img");
// → ["cover1.jpg", "cover2.jpg", "cover3.jpg"]
```

---

### Tips

- Use `urlPatterns` to prevent your parser from running on pages where it isn't needed.
- Include `timePassed` and `duration` whenever available - they enable the progress bar and timestamps in Discord.
- Use your browser's **DevTools** (F12 → Elements tab) to inspect the page and find the right CSS selectors.
- Discord desktop does **not** show your parser's buttons. To test them, open Discord in a browser on a separate account.