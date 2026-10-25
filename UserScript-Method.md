You can write a custom JavaScript activity with the built-in Script Manager to access the page's DOM and make API calls.

> [!NOTE]
> Before you start, read [Domain Matching and URL Patterns](Adding-a-New-Website#domain-matching).

---

## How to Add a UserScript

1. Click **"Open Script Manager"** in the extension popup.
2. Click **"+ New Script"**.
3. Fill in the fields:

- **Script Name** - name of the activity (e.g., `My Media Site`)
- **Description** - a brief note about the target website (optional)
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
let isPlaying = false; // Whether media is currently playing (used for cast support)
let buttons = [
  // Maximum 2 buttons shown on Discord RPC
  { link: "https://...", text: "Open Track" },
  { link: "https://...", text: "View Artist" },
];
```

`isPlaying` is used for [cast support](FAQ#what-is-cast-support).

---

## Minimal Example

The example below shows what a basic activity looks like. Each line explains what is being done:

```js
// Get the song title from the page; returns an empty string if not found
let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";

// Get the artist name
let artist = document.querySelector(".artist-name")?.textContent?.trim() ?? "";

// Get the URL of the album art image
let image = document.querySelector(".album-art")?.src ?? null;

// Label to display on Discord
let source = "My Media Site";

// URL of the current page
let link = window.location.href;

// Playback position and duration: fill if available on your site, otherwise leave null
let timePassed = null;
let duration = null;

// If the audio element is not paused, media is playing
let isPlaying = !document.querySelector("audio")?.paused;

// Button to display on Discord
let buttons = [{ link: link, text: "Open Track" }];
```

---

## Helper Functions (Optional)

Instead of writing `document.querySelector` yourself, you can use the built-in helpers: `getText`, `getTextAll`, `getImage`, `getImageAll` and `querySelectorDeep` (for Shadow DOM). They support all selector types and flags.

```js
let title = getText(".track-title[ignore='.feat']");
let artist = getText(".artist-name");
let image = getImage(".album-art");
```

For the full list of parameters and examples, see [Helper Functions](Selectors-and-Helpers#helper-functions). For selector syntax and flags, see [Selectors](Selectors-and-Helpers#selectors) and [Selector Flags](Selectors-and-Helpers#selector-flags).

---

## Hiding the Artist Field

If a site does not have an artist (e.g., a radio station or a podcast), set `artist` to `"-1"`. This tells the extension to intentionally hide the artist field on Discord. If you leave `artist` empty, the extension switches to this mode automatically, but `"-1"` makes your intent explicit.

```js
let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
let artist = "-1"; // No artist, hide the field on Discord
let source = "My Radio";
```

See [Hiding the Artist Field](Selectors-and-Helpers#hiding-the-artist-field) for details.

---

## Clearing the Activity

Call `clearActivity()` inside your script when you want to remove the Discord status immediately, without waiting for the next polling cycle.

```js
const playerActive = Boolean(document.querySelector(".player--active"));

if (!playerActive) {
  clearActivity(); // Remove Discord status right away
  return;
}

let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
let artist = document.querySelector(".artist-name")?.textContent?.trim() ?? "";
```

| Situation                        | What to use                                         |
| -------------------------------- | --------------------------------------------------- |
| Playback stopped / ad playing    | `clearActivity()`: remove immediately               |
| DOM not ready yet, still loading | `return`: keep current status, try again next cycle |

A bare `return` without `clearActivity()` leaves the current status visible until the next update cycle. See [Clearing the Activity](Selectors-and-Helpers#clearing-the-activity) for details.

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

## Execution World

By default, your script runs in the extension's **isolated world**. It can read and change the page's DOM, but it has its own JavaScript globals, so it cannot see variables or functions that the page itself defines on `window`.

If you need access to the page's global variables (for example `window.player`), add `// @world main` at the top of your script. It must be within the first four lines.

```js
// @world main

let title = window.player?.currentTrack?.title ?? "";
```

| Directive            | Runs in                                                  |
| -------------------- | -------------------------------------------------------- |
| `// @world isolated` | The extension's own world (default, no need to write it) |
| `// @world main`     | The page's own JavaScript world                          |

DOM-only work such as `querySelector` or a `MutationObserver` works in either world, so you only need `main` when you read page globals or hook page APIs such as `fetch`.

> [!WARNING]
> In the main world, your script shares the page's JavaScript environment. The page can inspect or replace your code, and it can see the messages your script posts (including the session nonce). Never treat anything in a main-world script as secret.

---

## Init Code Blocks

Your script normally runs every 4 seconds. An **init code block** is a part of the script that runs **only once**, as early as possible, before the page's own scripts start. Use it to hook `fetch`, `XMLHttpRequest` or `history`, or for any setup that must not be repeated.

```js
// @world main
// @init-code-start
const originalFetch = window.fetch;
window.fetch = async function (...args) {
  const response = await originalFetch.apply(this, args);
  try {
    const url = typeof args[0] === "string" ? args[0] : args[0] && args[0].url;
    if (url && url.includes("/api/now-playing")) {
      response
        .clone()
        .json()
        .then((data) => {
          shared.nowPlaying = data;
        })
        .catch(() => {});
    }
  } catch (_) {}
  return response;
};
// @init-code-end

let title = shared.nowPlaying ? shared.nowPlaying.title : "";
let artist = shared.nowPlaying ? shared.nowPlaying.artist : "";
```

The code between the markers runs once. The code after it is your normal script. It reads what the hook collected through `shared`.

> [!NOTE]
> This example uses `// @world main` because it hooks the page's own `fetch`. See [Execution World](#execution-world).

### How It Works

|               | Init block                       | Normal code                                                  |
| ------------- | -------------------------------- | ------------------------------------------------------------ |
| Runs          | Once per page load, immediately  | Every 4 seconds, after the page is ready                     |
| DOM available | No (the page is still loading)   | Yes                                                          |
| Purpose       | Hooks and one-time setup         | Reads the page and sets `title`, `artist`, `image` and so on |
| Result        | Ignored. Pass data with `shared` | Sent to Discord                                              |

If a script has an init block, it is injected at `document_start`. Otherwise it is injected at `document_idle`. There is no per-script setting for this.

### Markers

- Each marker must be on its own line, written as a `//` comment. Leading spaces are fine, and any text after the marker on the same line is ignored.
- Start: `// @init-code-start`
- End: `// @init-code-end`
- The block can be anywhere in the script.
- Only the **first** block is used. Markers of any later block stay as plain comments, and the code between them stays in the normal code.
- An empty block counts as no block.

> [!WARNING]
> If you write a start marker without an end marker, it is ignored. The code stays in your normal code and runs every 4 seconds, the script is injected at `document_idle`, and a warning (`@init-code-start without a matching @init-code-end`) is logged.

### Sharing Data with `shared`

Variables and functions declared inside the init block are **local to it**. Your normal code cannot see them. Use `shared` instead. It is a plain object that both parts can read and write, and it lives until the page unloads.

```js
// @init-code-start
new MutationObserver(() => {
  const el = document.querySelector("[data-track-title]");
  if (el) shared.title = el.textContent.trim();
}).observe(document.documentElement, { childList: true, subtree: true });
// @init-code-end

let title = shared.title || "";
```

This works early because it observes `document.documentElement`, which exists before `document.body` does.

### Helpers in Init

- `shared`: the persistent object described above.
- `once(key, fn)`: runs `fn` only once for the given key. The init block already runs once, so this is mostly useful in normal code.
- `setMemo()`: safe to call early. Writes are held back until the extension is ready. See [Memo](#sharing-data-between-pages-memo).
- `getMemo()`: may return `null` in init, because memo is loaded on the first normal run. Read memo in your normal code instead.
- `useSetting()`: safe to call early. It waits until the extension is ready.
- `async` and `await` work, but the extension does not wait for the block to finish, so the first normal run can happen before your async code is done.

### Errors

- An error or rejected promise inside the init block is logged as `init.failed`. The normal code keeps running.
- A **syntax error** in the init block breaks the whole script, just as it would in normal code.

### Best Practices for Hooks

- Always call the original function and return its result unchanged.
- Wrap your own logic in `try/catch` so it can never throw into the page's code.
- Call `response.clone()` before reading a response body.
- Expect `shared` values to be missing at first. The first run can happen before the request you are waiting for.

### Limitations

- Hooks only run in the top frame, not inside iframes.
- There is no `document.body` while the init block runs. Use `document.documentElement`, or wait for `DOMContentLoaded` inside the block.
- The block runs once per full page load. Route changes in single-page apps do not run it again, and your hooks stay active until the page is closed or reloaded.
- The 4 second interval cannot be changed.

### Troubleshooting

| Problem                                                              | Likely cause                                                                                               |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| The hook never fires                                                 | `// @world main` is missing, or it is more than four lines from the top                                    |
| `shared.x` is `undefined` in normal code                             | The request has not happened yet. Handle the missing value                                                 |
| Init code runs every 4 seconds                                       | The end marker is missing or misspelled. Check the log for the warning                                     |
| The script is injected at `document_idle` even though it has a block | The block is empty, or the markers are not on their own `//` comment lines                                 |
| The hook is installed twice                                          | The hook is in the normal code, not between the markers. Move it inside the markers or wrap it in `once()` |

---

## Custom Settings

You can add settings that appear in the extension popup (toggle, text input, dropdown menu):

```js
// Define settings that the user can change from the popup
const showArtist = await useSetting("showArtist", { en: "Show Artist Name" }, "checkbox", true);
const customLabel = await useSetting("customLabel", { en: "Source Label" }, "text", "My Station");
const quality = await useSetting("quality", { en: "Stream Quality" }, "select", [
  { value: "high", label: { en: "High" }, selected: true },
  { value: "medium", label: { en: "Medium" } },
]);

let title = document.querySelector(".track-title")?.textContent?.trim() ?? "";

// Show or hide the artist based on the setting
let artist = showArtist ? (document.querySelector(".artist-name")?.textContent?.trim() ?? "") : "";

let source = customLabel;
```

**Setting types:** `"text"`, `"checkbox"`, `"select"`

> [!TIP]
> Use the **"Generate Settings"** button in the Script Manager to create these lines automatically.

---

## Sharing Data Between Pages (Memo)

Some sites only show certain data on one page. For example, the poster may be on the anime info page, but the watch page has no image. `setMemo` and `getMemo` let you save a value on one page and read it on another.

```js
// Info page: save the data
const animeId = location.pathname.match(/\/anime\/(\d+)/)?.[1];
setMemo({ animeImage: getImage(".poster img"), animeTitle: getText("h1") }, animeId);
```

```js
// Watch page: read it back
const animeId = location.pathname.match(/\/watch\/(\d+)/)?.[1];

let image = getMemo("animeImage", animeId) || "https://example.com/fallback.png";
```

| Function               | Description                                                                      |
| ---------------------- | -------------------------------------------------------------------------------- |
| `setMemo(data, scope)` | Saves the values in `data` (a plain object). A value of `null` removes that key. |
| `getMemo(key, scope)`  | Returns the saved value, or `null` if there is none.                             |

### Scope

`scope` is required. It tells the extension which item the data belongs to (an anime ID, a slug, a video ID...). Data saved with one scope can only be read with the same scope, so opening a different anime never returns the previous one's image. A number and its string form are the same scope (`51235` and `"51235"`).

If `scope` is empty or invalid (for example, when your regex finds no match), `setMemo` saves nothing and `getMemo` returns `null`, so your fallback is used. If debug is enabled for the script, a warning is also printed to the console. If the site has nothing to identify the item, use a fixed string such as `"default"`.

### Lifetime

- Memo is kept **per tab**, in memory only. It is never saved to disk and is not shared between tabs.
- It stays while you navigate between pages of the **same site**.
- It is cleared when the tab is closed or navigates to a different site.
- Each script has its own memo. Other scripts cannot read it.
- Only the main page is supported. Scripts running inside iframes cannot use memo.

> [!WARNING]
> Memo is best-effort. It can be lost (for example, if the browser restarts the extension's background process), so **always provide a fallback**.

### Fallback Values

Use `||` for strings such as image URLs. If the value can legitimately be `0`, `false` or an empty string, use `??` instead, because `||` treats those as missing:

```js
let image = getMemo("animeImage", animeId) || "https://example.com/fallback.png";
const episode = getMemo("episode", animeId) ?? 1;
```

### Timing and Limits

- A script that calls `setMemo` also runs once right after the page loads, then continues with the normal update cycle. Data is saved as soon as the element exists on the page.
- It is safe to call `setMemo` on every cycle. Unchanged values are not sent again.
- Values must be JSON-compatible (strings, numbers, booleans, arrays and plain objects). DOM elements are not saved.
- Each script keeps up to 10 scopes per tab (the least recently used is dropped), 50 keys per scope, and each value can be up to 8 KB.

---

## iframeSelectors

Some media players run inside an iframe, where your normal script code cannot read the page. `iframeSelectors` lets you describe what to read from the iframe, and your script then receives the result.

> [!NOTE]
> If you only need basic data from an iframe (title, playback status, timing), `getIframeData()` alone is the simpler choice. Use `iframeSelectors` when you need structured field extraction, multiple field types, or fallback logic.

### How It Works

1. **Define** the fields you want in the `iframeSelectors` JSON, in the script's edit screen in the Script Manager.
2. The extension runs those rules **inside the iframe** and collects the values. The rules are plain JSON rather than functions, so each field uses one of the built-in [field types](#field-types-and-parameters) such as `text` or `attr`.
3. **Read** the result in your script with `await getIframeData()`. It returns an object with the same field names you defined.

### Example

1. In the edit screen, define the fields:

```json
{
  "fields": {
    "title": {
      "type": "text",
      "selector": ".custom-track-title"
    },
    "playing": {
      "type": "exists",
      "selector": ".player--active"
    }
  }
}
```

2. In your script, read them:

```js
const iframe = await getIframeData();

let title = iframe?.title ?? "";
let isPlaying = Boolean(iframe?.playing);
```

### Video Status and the `$video` Key

> [!IMPORTANT]
> If you use `iframeSelectors`, the **Auto Detect Video Status** option (in the script's edit screen) is **ignored** to avoid data conflicts.
>
> To keep using auto-detection, add the special `$video` key to your `fields` object:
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

### Field Types and Parameters

<details>
<summary>Show field types</summary>

#### `video`

**Parameters:** none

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
- Set `trim: false` to preserve the original spacing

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

- a `number` if valid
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

Checks whether the element has the required CSS classes.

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

Reads a meta tag by `name` or `property` and returns its `content`. Works with both `<meta name="">` and `<meta property="">`.

```json
{
  "type": "meta",
  "name": "og:title"
}
```

#### `count`

**Parameters:** `selector`

Returns the number of elements that match the selector.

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

> [!WARNING]
> `0` and `false` are treated as valid values and will stop evaluation.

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

Resolves a value from the global `window` object using a dot-notation path.

If any part of the path is missing, the result is `null`.

If the resolved value is a function, it is executed immediately:

- without arguments
- without preserving the `this` context

If the function throws an error, the result is `null`.

```json
{
  "type": "prop",
  "path": "jwplayer.getPosition"
}
```

</details>
