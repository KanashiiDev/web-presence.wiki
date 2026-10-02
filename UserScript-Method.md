You can write a custom JavaScript activity with the built-in UserScript Manager to access the page's DOM and make API calls.

> Before you start, read [Domain Matching and URL Patterns](Adding-a-New-Website#domain-matching).

---

## How to Add a UserScript

1. Click **"Open Script Manager"** in the extension popup.
2. Click **"+ New Script"**.
3. Fill in the fields:

- **Script Name** - name of the activity (e.g., `My Media Site`)
- **Description** - A brief note about the target website (optional)
- **Authors** - comma-separated author names (optional)
- **Domain(s)** - comma-separated list of domains where the script runs (e.g., `example.com` or `example.com,example2.com`)
- **URL Pattern(s)** - comma-separated regex patterns for matching URLs (e.g., `player.*` or `player.*,.song.*`). Use `.*` for all pages.

4. Write the script code (see below).
5. Click **"Save Script"**.

---

## Required Variables

Your script must assign values to the required variables using `let`. The engine automatically reads these variables as output.

Do not use `return` at the top-level script scope. `return` is allowed inside functions.

```js
let title = ""; // Song title
let artist = ""; // Artist name
let image = ""; // Album art URL (or null)
let source = ""; // Label to show on Discord (e.g., "My Radio")
let link = ""; // Direct URL of the current track
let timePassed = null; // Playback position in seconds (or null)
let duration = null; // Total track duration in seconds (or null)
```

## Optional Variables

```js
let isPlaying = false; // Whether media is currently playing (for cast support)
let buttons = [
  // Maximum 2 buttons shown on Discord RPC
  { link: "https://...", text: "Open Track" },
  { link: "https://...", text: "View Artist" },
];
```

---

## Minimal Example

The example below shows what a basic activity looks like. Each line explains what is being done:

```js
// Get song title from page; returns empty string if not found
let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";

// Get artist name
let artist = document.querySelector(".artist-name")?.textContent?.trim() ?? "";

// Get the URL of the album art image
let image = document.querySelector(".album-art")?.src ?? null;

// Label to display on Discord
let source = "My Media Site";

// URL of the current page
let songUrl = window.location.href;

// Playback position and duration: fill if available on your site, otherwise leave null
let timePassed = null;
let duration = null;

// If the audio element is not paused, media is playing
let isPlaying = !document.querySelector("audio")?.paused;

// Button to display on Discord
let buttons = [{ link: songUrl, text: "Open Track" }];
```

---

## Helper Functions (Optional)

You can use the same helper functions as the [Build Method](Build-Method#helper-functions) (`getText`, `getTextAll`, `getImage`, `getImageAll`) instead of writing `document.querySelector` yourself. They support all selector types and flags from the [Selector Reference](UI-Method#selector-reference).

```js
let title = getText(".track-title[ignore='.feat']");
let artist = getText(".artist-name");
let image = getImage(".album-art");
```

---

## Hiding the Artist Field

If a site does not have an artist (e.g. a radio station or a podcast), set `artist` to `"-1"` instead of leaving it empty. This tells the extension to intentionally hide the artist field on Discord rather than falling back to a placeholder.

```js
let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
let artist = "-1"; // No artist, hide the field on Discord
let source = "My Radio";
```

> Leaving `artist` as `""` may cause the source name to be shown in its place depending on settings. Use `"-1"` when you want the field to be completely absent.

---

## Clearing the Activity

Call `clearActivity()` inside your script when you want to remove the Discord status immediately, without waiting for the next polling cycle.

```js
const isPlaying = Boolean(document.querySelector(".player--active"));

if (!isPlaying) {
  clearActivity(); // Remove Discord status right away
  return;
}

let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
let artist = document.querySelector(".artist-name")?.textContent?.trim() ?? "";
```

Use `clearActivity()` when you know the status should be gone, for example when playback stops, an ad starts, or the player becomes inactive. A bare `return` without `clearActivity()` leaves the current status visible until the next update cycle.

| Situation                        | What to use                                          |
| -------------------------------- | ---------------------------------------------------- |
| Playback stopped / ad playing    | `clearActivity()`: remove immediately                |
| DOM not ready yet, still loading | `return`: keep current status, try again next cycle  |

---

## Fetching Data from an API

Some sites provide song information through an API rather than in the DOM. In this case, you can use `fetch`:

```js
let title = "";
let artist = "";
let image = null;
let source = "My Media Site";
let link = window.location.href;
let timePassed = null;
let duration = null;

// Call the site's "now playing" endpoint
const response = await fetch("https://api.example.com/now-playing");
const data = await response.json();

// Fill fields from the incoming data
title = data.title ?? "";
artist = data.artist ?? "";
timePassed = data.position ?? null;
duration = data.duration ?? null;
```

---

## Custom Settings

You can add settings that appear in the extension popup (toggle, text input, dropdown menu):

```js
// Define settings that the user can change from the popup
const showArtist = await useSetting("showArtist", { en: "Show Artist Name" }, "checkbox", true);
const customLabel = await useSetting("customLabel", { en: "Source Label" }, "text", "My Station");

let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";

// Show or hide the artist based on the setting
let artist = showArtist ? (document.querySelector(".artist-name")?.textContent?.trim() ?? "") : "";

let source = customLabel;
```

**Setting types:** `"text"`, `"checkbox"`, `"select"`

Use the **"Generate Settings"** button in the Script Manager to automatically create these lines.

---

## iframeSelectors

> If you only need data from an iframe (title, playback status, timing), `getIframeData()` is the simpler choice. Use `iframeSelectors` when you need structured field extraction, multiple field types, or fallback logic.

Some media players run inside an iframe. Since functions cannot be serialized in UserScripts, `iframeSelectors` provides a structured DOM-based extraction system that runs inside the iframe context and returns a plain object through `getIframeData()`.

> [!IMPORTANT]
> If you use `iframeSelectors`, the **Auto Detect Video Status** option will be **ignored** due to technical limitations and to avoid data conflicts.
>
> If you still want to use the auto-detection engine, you must explicitly include the `$video` macro key inside your `fields` object:
>
> ```json
> {
>   "fields": {
>     "title": {
>       "type": "text",
>       "selector": ".custom-track-title"
>     },
>     "$video": {
>       "type": "video"
>     }
>   }
> }
> ```

### Usage

```js
const iframe = await getIframeData();

const title = getText(".title");
const playing = iframe?.playing;
const time = iframe?.currentTime;
```

### Field Types & Parameters

<details>
<summary>Show field types</summary>

#### `video`

Returns `{ duration, currentTime, paused }` from the video element on the page.

When used with the special `$video` key, the result is automatically assigned to the corresponding variables.

```json
{
  "fields": {
    "video": {
      "type": "video"
    }
  }
}
```

#### `exists`

**Parameters:** `selector`

Returns `true` if an element matching the selector exists; otherwise `false`.

```json
{
  "type": "exists",
  "selector": ".playing"
}
```

#### `not`

**Parameters:** `selector`

Returns `true` if no matching element exists; otherwise `false`.

```json
{
  "type": "not",
  "selector": ".loading"
}
```

#### `text`

**Parameters:** `selector`, `trim?`

Extracts `textContent` from an element.

- Default: `trim: true`
- Set `trim: false` to preserve original spacing

```json
{
  "type": "text",
  "selector": "#track-title",
  "trim": false
}
```

#### `attr`

**Parameters:** `selector`, `attr`

Returns the raw attribute value.

```json
{
  "type": "attr",
  "selector": ".player",
  "attr": "data-id"
}
```

#### `aria`

**Parameters:** `selector`, `attr`

Alias of `attr`. Reads an attribute from the element, typically used for ARIA attributes. Returns the raw string value.

```json
{
  "type": "aria",
  "selector": ".play-btn",
  "attr": "aria-label"
}
```

#### `src`

**Parameters:** `selector`

Returns the `.src` property of media elements.

```json
{
  "type": "src",
  "selector": "video"
}
```

#### `href`

**Parameters:** `selector`

Returns the resolved absolute URL from an anchor element.

```json
{
  "type": "href",
  "selector": "a.track-link"
}
```

#### `number`

**Parameters:** `selector`

Parses `textContent` using `parseFloat()`.

Returns:

- `number` if valid
- `null` otherwise

```json
{
  "type": "number",
  "selector": ".rating"
}
```

#### `time`

**Parameters:** `selector`

Parses time strings like `MM:SS` or `HH:MM:SS` into seconds.

Invalid values return `null`, including:

- `--:--`
- `-:-`
- empty strings
- malformed numbers

```json
{
  "type": "time",
  "selector": ".current-time"
}
```

#### `classContains`

**Parameters:** `selector`, `class`

Checks if element contains required CSS classes.

- string → single class check
- array → all classes must exist

```json
{
  "type": "classContains",
  "selector": ".volume-btn",
  "class": ["icon-mute", "active"]
}
```

#### `dataset`

**Parameters:** `selector`, `key`

Returns `element.dataset[key]`.

```json
{
  "type": "dataset",
  "selector": ".track",
  "key": "trackId"
}
```

#### `meta`

**Parameters:** `name`

Reads a meta tag by `name` or `property` and returns its `content`.

- `<meta name="">`
- `<meta property="">`

Returns `content`.

```json
{
  "type": "meta",
  "name": "og:title"
}
```

#### `count`

Returns the number of matching elements:

```js
document.querySelectorAll(selector).length;
```

```json
{
  "type": "count",
  "selector": ".playlist-item"
}
```

#### `or`

**Parameters:** `rules`

Evaluates rules in order and returns the first valid result.

A value is considered valid if it is:

- not `null`
- not `undefined`
- not an empty string (`""`)

> ⚠️ `0` and `false` are treated as valid values and will stop evaluation.

If no rule returns a valid value, the result is `null`.

```json
{
  "type": "or",
  "rules": [
    {
      "type": "prop",
      "path": "player.getTime"
    },
    {
      "type": "time",
      "selector": ".current-time-display"
    }
  ]
}
```

#### `prop`

**Parameters:** `path`

Resolves a value from the global `window` object using dot-notation path traversal.

If any part of the path is missing, the result is `null`.

If the resolved value is a function, it is executed immediately:

- without arguments
- without preserving `this` context

If function execution throws an error, the result is `null`.

```json
{
  "type": "prop",
  "path": "jwplayer.getPosition"
}
```

</details>

---

Building a built-in activity instead? See the [Build Method](Build-Method).
