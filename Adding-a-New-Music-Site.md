This guide explains how to create parsers that extract song information (title, artist, album art, duration, etc.) from music websites.
 
There are **three ways** to add a parser. Choose based on your needs:
 
| Method | Requires code? | Wildcard domain | Multiple domains | Advanced features |
|---|---|---|---|---|
| UI (Popup) | No | ✅ | ✅ | No |
| UserScript | Yes (JS) | ✅ | ✅ | Partial |
| Build Method | Yes (JS) | ✅ | ✅ | Full |
 
---
 
## Domain Matching
 
Understanding how domains are matched is important before setting up any parser.
 
### Exact Match
 
The parser only runs on the exact domain you specify.
 
```
example.com   →   matches example.com only
```
 
### Wildcard Match
 
Adding `*.` before a domain matches all of its subdomains, but not the root domain itself.
 
```
*.example.com   →   matches player.example.com, app.example.com, etc.
                →   does NOT match example.com
```
 
This is useful for sites where each page or user has its own subdomain.
 
### Multiple Domains
 
You can target more than one domain with a single parser. Separate them with a comma in the domain field, or use an array in the Build Method:
 
```
// User parser and user script only
site.com, app.site.com
```
 
```js
// Build Method only
domain: ["site.com", "app.site.com"]
```
 
### URL Patterns
 
URL patterns let you restrict a parser to specific pages. They are regular expressions matched against the page path.
 
```
.*              →  all pages (default)
track/.*        →  only pages whose path contains /track/
album/.*        →  only pages whose path contains /album/
```
 
To use multiple patterns, separate them with a comma:
 
```
track/.*, album/.*
```
 
Leave the pattern field empty (or use `.*`) to match all pages on the domain.
 
---
 
## Option 1 - UI Method (No Code)
 
The fastest way to add a parser. You point and click to select elements on the page - no coding required.
 
### Steps
 
1. Open the music site in your browser.
2. Click the extension icon and press **"Add Music Site"**.
3. In the panel that opens, click the **"+"** icon next to each field and then click the matching element on the page:
   - **Title** *(required)* - the song title
   - **Artist** *(optional)* - the artist name
   - **Image** *(optional)* - the album cover
   - **Time Passed** *(optional)* - current playback position
   - **Duration** *(optional)* - total track length
   - **Source** *(optional)* - the label shown in Discord
   - **Is Playing** *(optional)* - an element that is present only when music is playing
4. In the **"Most Stable Selector"** section, pick the selector that looks the cleanest.
5. Check the **Domain** field:
   - The current page's domain is filled in automatically.
   - To cover all subdomains, change it to `*.example.com`.
   - To target multiple domains, enter them separated by commas: `site.com, app.site.com`.
6. Click **"Save"** and refresh the page.
### Notes
 
- **Artist and title are in the same element:** Add the same selector to both fields. The extension will split them automatically (requires Normalization to be enabled in settings).
- **Only Duration is available:** Add just the Duration field. The extension will estimate playback time starting from when the track changes.
- **Time Passed and Duration are combined** (e.g. `0:12 / 2:20`): Add the same selector to both fields.
- **Link field:** If left blank, the current page URL is used automatically.
- **Regex field:** Leave it empty to match all pages, or enter a pattern to restrict the parser to specific pages.
---
 
## Option 2 - UserScript Method
 
Write a custom JavaScript parser using the built-in UserScript Manager. This gives you full access to the page's DOM and lets you make API calls.
 
### How to Add a UserScript
 
1. In the extension popup, click **"Open Script Manager"**.
2. Click **"+ New Script"**.
3. Fill in the fields:
   - **Script Name** - a name for your parser (e.g. `My Music Parser`)
   - **Description** - a short note about what it does (optional)
   - **Authors** - comma-separated author names (optional)
   - **Domain** - the domain where the script runs (e.g. `example.com` or `*.example.com`)
   - **URL Pattern(s)** - restrict to specific pages (e.g. `player.*`). Leave as `.*` to match all pages.
4. Write your script code (see below).
5. Click **"Save Script"**.
### Required Variables
 
Your script must declare these variables using `let`. The engine reads them automatically - do **not** use `return`.
 
```js
let title = "";        // Song title
let artist = "";       // Artist name
let image = "";        // Album art URL (or null)
let source = "";       // Label shown in Discord (e.g. "My Radio")
let songUrl = "";      // Direct URL to the current track
let timePassed = null; // Playback position in seconds (or null)
let duration = null;   // Total track duration in seconds (or null)
```
 
### Optional Variables
 
```js
let isPlaying = false; // Whether music is currently playing (used for cast support)
let buttons = [        // Up to 2 buttons shown in Discord RPC
  { link: "https://...", text: "Open Track" },
  { link: "https://...", text: "View Artist" },
];
```
 
### Minimal Example
 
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
```
 
### Fetching Data from an API
 
```js
let title = "";
let artist = "";
let image = null;
let source = "My Music Site";
let songUrl = window.location.href;
let timePassed = null;
let duration = null;
 
const response = await fetch("https://api.example.com/now-playing");
const data = await response.json();
 
title = data.title ?? "";
artist = data.artist ?? "";
timePassed = data.position ?? null;
duration = data.duration ?? null;
```
 
### Custom Settings
 
You can add settings that appear in the extension popup (toggles, text inputs, dropdowns).
 
```js
const showArtist = await useSetting("showArtist", "Show Artist Name", "checkbox", true);
const customLabel = await useSetting("customLabel", "Source Label", "text", "My Station");
 
let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
let artist = showArtist
  ? document.querySelector(".artist-name")?.textContent?.trim() ?? ""
  : "";
let source = customLabel;
// ...
```
 
**Setting types:** `"text"`, `"checkbox"`, `"select"`
 
Use the **"Generate Settings"** button in the Script Manager to create these lines automatically.

---

### iframeSelectors
Some media players run inside iframes. Since functions cannot be serialized in user scripts, `iframeSelectors` allows structured DOM-based extraction that runs inside the iframe context and returns a plain object via `getIframeData()`.

#### Usage

```js
const iframe = await getIframeData();

let title = getText(".title");
let playing = iframe?.playing;
let time = iframe?.currentTime;
```

##### Iframe Metadata

```json
{
  "fields": {
    "$video": {
      "type": "video"
    }
  }
}
```

---

#### Schema

```json
{
  "match": ["hostname-fragment"],
  "fields": {
    "fieldName": FieldRule
  }
}
```

| Key      | Description                |
| -------- | -------------------------- |
| `fields` | Extraction rules per field |
| `match`  | Optional hostname filter   |

Result is returned as a plain object via `getIframeData()`.

---

#### Field Types

##### Core extraction

* **exists** → boolean presence of element
* **not** → inverse of exists
* **text** → textContent of element
* **attr / aria** → attribute value
* **src / href** → URL properties
* **number** → parseFloat(text)
* **time** → MM:SS / HH:MM:SS → seconds
* **count** → number of matched elements
* **classContains** → class check
* **dataset** → element.dataset[key]
* **meta** → meta tag content

---

#### Advanced

##### `video`

Returns `getVideoInfo()` output.

```json
{ "type": "video" }
```

---

##### `prop`

Reads `window` property (dot path), optionally calling functions.

```json
{ "type": "prop", "path": "jwplayer.getPosition" }
```

> Requires `//@world main`

---

##### `or`

Fallback chain (first valid result wins).

```json
{
  "type": "or",
  "rules": [
    { "type": "prop", "path": "player.time" },
    { "type": "text", "selector": ".time" }
  ]
}
```

---

#### Special Field: `$video`

```json
{
  "fields": {
    "$video": { "type": "video" }
  }
}
```

* Injects full video metadata
* Can be overridden by custom fields

---

#### Standard Output Fields

These are recognized by the extension:

| Field         | Type    |
| ------------- | ------- |
| `playing`     | boolean |
| `paused`      | boolean |
| `currentTime` | number  |
| `duration`    | number  |

---

#### Behavior

* If iframe matches → rules executed
* If no match or no result → `null`
* Output is a plain object merged from all fields
* `$video` can be partially overridden

---

#### Minimal Examples

##### Video iframe

```json
{ "fields": { "$video": { "type": "video" } } }
```

#### Simple play detection

```json
{
  "fields": {
    "playing": {
      "type": "exists",
      "selector": ".playing"
    }
  }
}
```

#### API + fallback chain

```json
{
  "fields": {
    "currentTime": {
      "type": "or",
      "rules": [
        { "type": "prop", "path": "player.getTime" },
        { "type": "text", "selector": ".time" }
      ]
    }
  }
}
```

---
 
## Option 3 - Build Method (Developers)
 
Add a parser directly to the extension's source code. This is the most powerful option and gives access to all advanced features.
 
### Step 1 - Create the Parser File
 
Inside the project folder, go to `extension/parsers/` and create a new `.js` file named after the site (e.g. `myMusicSite.js`).
 
### Step 2 - Register the Parser
 
```js
registerParser({
  // Required
  domain: "example.com",    // or "*.example.com" or ["site.com", "app.site.com"]
  title: "Example",
  category: "platform",     // "radio" | "platform" | "aggregator"
 
  // Optional
  homepage: "https://example.com",
  description: "Parser for Example Music.",
  authors: ["yourName"],
  authorsLinks: ["https://github.com/yourName"],
  tags: ["rock", "community"],
  urlPatterns: [/.*/],
  mode: "listen",           // "listen" | "watch"
 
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
 
### Advanced: Custom Settings (useSetting)
 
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
 
### Advanced: Reading Page JavaScript Variables (accessWindow)
 
Some sites store track data in JavaScript variables rather than the DOM. Use `accessWindow` to read them.
 
```js
fn: async function ({ accessWindow }) {
  const audio = await accessWindow("player.getCurrentAudio");
 
  return {
    title:  audio?.title  ?? "",
    artist: audio?.artist ?? "",
  };
},
```
 
> `accessWindow` returns `null` if the property does not exist or throws an error. Always handle this gracefully.
 
### Advanced: Reading Data from Iframes (iframeFn)
 
If the player lives inside an iframe, use `iframeFn` to extract data from it.
 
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
 
> `iframeData.lastValidValues` holds the last non-null values for each field. Use it as a fallback when data is temporarily unavailable.
 
### Helper Functions
 
#### `getText(selector, options?)`
 
Reads the text content or an attribute from a DOM element.
 
| Parameter | Type | Description |
|---|---|---|
| `selector` | `string` | CSS selector (e.g. `".now-playing-title"`) |
| `options.attr` | `string` | Read an attribute instead of text (e.g. `"href"`, `"title"`) |
| `options.transform` | `function` | A function to modify the result before returning |
| `options.root` | `Element` | Search within a specific element instead of the whole page |
 
```js
getText(".now-playing-title");
getText(".song-link", { attr: "href" });
getText(".song-link", { attr: "href", transform: (v) => v.replace(/^\//, "") });
```
 
#### `getImage(selector, root?)`
 
Extracts an image URL from a DOM element.
 
**Search priority:** direct `<img>` src → CSS `background-image` → first child `<img>` src
 
```js
getImage(".album-cover img");
getImage(".hero-banner");   // also works with background-image
getImage(".track-card");    // also checks the first child img
```
 
#### `getTextAll(selector, options?)`
 
Same as `getText`, but returns an array of results for all matching elements.
 
```js
getTextAll(".track-list .title");
// → ["Song 1", "Song 2", "Song 3"]
```
 
#### `getImageAll(selector, root?)`
 
Same as `getImage`, but returns an array of image URLs for all matching elements.
 
```js
getImageAll(".playlist-item img");
// → ["cover1.jpg", "cover2.jpg", "cover3.jpg"]
```

#### `querySelectorDeep(selector, root?, all?)`

Searches for DOM elements recursively across the regular DOM and all nested Shadow DOM trees.

Useful when working with Web Components or sites that encapsulate elements inside `shadowRoot`, where normal `querySelector()` cannot reach.

| Parameter  | Type                                | Description                                                                             |
| ---------- | ----------------------------------- | --------------------------------------------------------------------------------------- |
| `selector` | `string`                            | CSS selector to search for                                                              |
| `root`     | `Document \| ShadowRoot \| Element` | Root node to start searching from. Defaults to `document`                               |
| `all`      | `boolean`                           | If `true`, returns all matching elements as an array. Otherwise returns the first match |

```js
querySelectorDeep(".play-button");
querySelectorDeep(".track-title", someShadowRoot);
querySelectorDeep(".menu-item", document, true);
```

---
 
## Frequently Asked Questions
 
**My parser only works on one subdomain but I need it on all of them.**
 
Change the domain to `*.example.com`. This matches all subdomains (e.g. `app.example.com`, `player.example.com`) but not the root domain `example.com` itself.
 
**The site uses different layouts depending on the URL. How do I handle that?**
 
Use the UserScript or Build Method and check the URL path inside your code:
 
```js
const path = window.location.pathname;
let title = "";
 
if (path.startsWith("/track/")) {
  title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
} else if (path.startsWith("/album/")) {
  title = document.querySelector(".album-title")?.textContent?.trim() ?? "";
}
```
 
**I added `timePassed` and `duration` but the progress bar is not showing.**
 
Make sure the values are either a number in seconds or a string in `"m:ss"` format (e.g. `"1:23"`). Sending `null` or an empty string disables the progress bar.
 
**My parser runs on pages where it should not.**
 
Use URL patterns to restrict it. For example, `player.*` will only match pages whose path starts with `/player`. You can combine multiple patterns with a comma: `track/.*, album/.*`.
 
**Buttons are not showing in Discord.**
 
The Discord desktop app does not display buttons. To test them, open Discord in a browser using a separate account.
 
**What does `isPlaying` do?**
 
It controls cast support. Return `true` when music is actively playing and `false` when paused or stopped.
 
```js
// From an audio element
let isPlaying = !document.querySelector("audio")?.paused;
 
// From a visible pause button (if the pause button is visible, music is playing)
let isPlaying = Boolean(document.querySelector(".pause-button"));
```
 
---
 
## Tips
 
- Use your browser's **DevTools** (F12 → Elements tab) to find the right CSS selectors.
- Always include `timePassed` and `duration` when they are available - they enable the progress bar and timestamps in Discord.
- Use URL patterns to limit your parser to only the pages it needs to run on.
- `accessWindow` is only available in the Build Method.
