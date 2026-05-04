This guide explains how to create parsers that extract song info (title, artist, album image, duration, etc.) from music websites.

You can add a parser in **three ways**:

---

## Option 1: UI Method (No Code)

You don't need to write any code. Just follow these steps:

1. **Click the plugin icon** in your browser.
2. Click **"Add Music Site"**.
3. On the opened section, click the **"+" icon** next to each required element:
   - Title
   - Artist
   - Album Image
   - (Optional) Time Passed / Duration
4. In the **"Most Stable Selector"** section, choose the selector that looks the cleanest and most stable.
5. Click **"Save"** and refresh the page.

### Notes

- If **"Artist"** or **"Title"** is missing, you can select the same selector for both. The source field will replace the artist field.
- If the song **"Artist"** and **"Title"** are combined, you can add the same selector to both sections. The application will automatically separate them.
- If only **"Duration"** is available, you can still add it. The app will calculate playback time starting from when the song changes until the full duration is reached.
- If **"Time Passed"** and **"Duration"** are combined (e.g., `0:12 / 2:20`), you can use the same selector for both.
- You can add any link you want in the **"Link"** field, or leave it blank. If left blank, the current site's address will be used automatically.
- To apply your parser to the entire site, simply leave the **regex** field empty.
- You can add multiple regex patterns. There are two ways to do this:
  1. `regex1,regex2`
  2. `[/regex1/, /regex2/]`

---

## Option 2: UserScript Method

You can add your own custom music parsers directly from the extension using the built-in **UserScript Manager**.
This allows you to create and manage scripts that extract track data (title, artist, album art, etc.) from any website.

### How to Add a UserScript

1. **Open the Script Manager**
   - In the extension popup, click **"Open Script Manager"**.
   - A new window will open showing the list of your current user scripts.

2. **Create a New Script**
   - Click the **"+ New Script"** button.
   - Fill in the following fields:
     - **Script Name** – A friendly name for your parser (e.g. "Spotify Parser").
     - **Description** – A short note about what the script does.
     - **Authors** – Comma-separated list of authors (optional).
     - **Domain** – The website where the script should run (e.g. `musicwebsite.com`).
     - **URL Pattern(s)** – (Optional) Regex patterns to match specific pages (e.g. `player.*`).

3. **Write the Script Code**
   - In the code editor, define the required variables:

```js
let title = "";
let artist = "";
let image = "";
let source = "";
let songUrl = "";
let timePassed = null;
let duration = null;
```

   - These variables are **required** for the Discord RPC to detect and display the music status correctly.
   - Use JavaScript to fetch these values from the target webpage (supports async functions).

4. **Save Your Script**
   - Once you've filled everything out, click **"Save Script"**.
   - The new script will appear in your list and can be enabled, edited, exported, or deleted anytime.

### Optional: Using Custom Settings

Each user script can also include **custom settings** that appear in the extension popup.
This allows your parser to have adjustable options (e.g., toggles, custom text inputs, or selectors).

To add them:

1. In the **Script Editor**, scroll to the **"Manage Settings"** section.
2. Click **"Generate Settings"** to create a new variable.
3. Fill in:
   - **Variable Name** – Used in your code (e.g. `mySetting`).
   - **Label** – Display name shown in the popup.
   - **Type** – Choose between `text`, `checkbox`, or `select`.
   - **Default Value** – Starting value.
4. Click **"Create Setting"** to generate it.
5. You can later modify it by clicking **"Edit Settings"**.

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

> `accessWindow` returns `null` if the property doesn't exist or throws an error — always handle this gracefully.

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

> `iframeData.lastValidValues` holds the last non-null values for each field — useful as a fallback when data is temporarily unavailable.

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

- Always return at least `title` and `artist` — these are required for the Discord status to display.
- Set `artist` to `-1` to intentionally hide the artist and show only the `source` label instead.
- Use `urlPatterns` to prevent your parser from running on pages where it isn't needed.
- Include `timePassed` and `duration` whenever available — they enable the progress bar and timestamps in Discord.
- Use your browser's **DevTools** (F12 → Elements tab) to inspect the page and find the right CSS selectors.
- Discord desktop does **not** show your parser's buttons. To test them, open Discord in a browser on a separate account.