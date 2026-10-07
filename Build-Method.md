You add the activity directly into the extension's source code. This is the most powerful option and provides access to all advanced features.

> [!NOTE]
> In code, an activity is defined with `registerParser`, and the files live in the `extension/parsers/` directory. "Parser" and "activity" refer to the same thing.

> [!NOTE]
> Before you start, read [Domain Matching and URL Patterns](Adding-a-New-Website#domain-matching).

---

## Step 1 - Create the Activity File

In the project folder, go to the `extension/parsers/` directory and create a new `.js` file named after the site (e.g., `myMediaSite.js`).

## Step 2 - Register the Activity

```js
registerParser({
  // Required
  domain: "example.com", // or "*.example.com" or ["site.com", "app.site.com"]
  title: "Example",
  category: "platform", // "radio" | "platform" | "aggregator"
  fn: async function ({ accessWindow, useSetting, iframeData }) {
    return {
      title: getText(".now-playing-title"), // song title
      artist: getText(".now-playing-artist"), // artist name
      image: getImage("img.album_art"), // album art
      timePassed: getText(".time-display-played"),
      duration: getText(".time-display-total"),
      source: "Example",
      link: "https://example.com/song",
      isPlaying: Boolean(document.querySelector("#pauseSongButton")),
      buttons: [{ text: "Listen Along", link: "https://example.com/song" }],
    };
  },

  // Optional
  homepage: "https://example.com",
  description: "Activity for Example Media.",
  authors: ["yourName"],
  authorsLinks: ["https://github.com/yourName"],
  tags: ["rock", "community"],
  urlPatterns: [/.*/],
  mode: "listen", // "listen" | "watch"
});
```

`category` and `mode` appear in the extension popup controls, where they are used for filtering and grouping activities.

> [!NOTE]
> `getText`, `getImage` and the other helpers are shared with the UserScript Method. See [Helper Functions](Selectors-and-Helpers#helper-functions) for the full reference, and [Selectors](Selectors-and-Helpers#selectors) / [Selector Flags](Selectors-and-Helpers#selector-flags) for the selector syntax.

## Step 3 - Build and Test

Build the extension and load it in your browser:

```bash
npm run build:chrome    # or: npm run build:firefox
```

Then load the built extension as an unpacked (Chrome) or temporary (Firefox) extension. See [Developer Setup](Developer-Setup) for all build commands.

---

## Advanced Features

### Custom Settings (useSetting)

```js
fn: async function ({ useSetting }) {
  const showArtist = await useSetting("showArtist", { en: "Show Artist Name" }, "checkbox", true);
  const customLabel = await useSetting("customLabel", { en: "Custom Source Label" }, "text", "My Station");
  const quality = await useSetting("quality", { en: "Stream Quality" }, "select", [
    { value: "high", label: { en: "High" }, selected: true },
    { value: "medium", label: { en: "Medium" } },
  ]);

  return {
    title: getText(".now-playing-title"),
    artist: showArtist ? getText(".now-playing-artist") : "",
    source: customLabel,
  };
},
```

### Reading Page JavaScript Variables (accessWindow)

Some sites store track data in JavaScript variables instead of the DOM. You can read them using `accessWindow`:

```js
fn: async function ({ accessWindow }) {
  // Get current audio info from the site's global player object
  const audio = await accessWindow("player.getCurrentAudio");

  return {
    title:  audio?.title  ?? "",  // returns empty string if not found
    artist: audio?.artist ?? "",
  };
},
```

> [!NOTE]
> `accessWindow` returns `null` if the property does not exist or throws an error. Always handle that case.

### Reading Data from an Iframe (iframeFn)

If the player runs inside an iframe, you can extract data from there using `iframeFn`. List the iframe's origins in `iframeOrigins` so the extension knows which iframes to read from:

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
      timePassed: iframeData.currentTime,
      duration: iframeData.duration,
    };
  },

  // This function runs inside the iframe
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

> [!TIP]
> `iframeData.lastValidValues` holds the last non-null, non-empty value returned for each field. Use it as a fallback when the iframe temporarily loses data, for example during a track transition or a brief loading state.

### Hiding the Artist Field

Return `"-1"` as the `artist` value when the site has no artist concept (radio stations, podcasts, ambient streams). This hides the artist field on Discord. If you leave `artist` empty, the extension switches to this mode automatically, but `"-1"` makes your intent explicit.

```js
fn: async function () {
  return {
    title: getText(".track-title"),
    artist: "-1", // No artist, field is hidden on Discord
    source: "My Radio",
  };
},
```

See [Hiding the Artist Field](Selectors-and-Helpers#hiding-the-artist-field) for details.

### Clearing the Activity

The `fn` function receives a `clearActivity` helper that immediately removes the Discord status. Use it when a condition means nothing should be shown, rather than returning stale or incomplete data.

```js
fn: async function ({ clearActivity }) {
  // Remove status immediately when the player is inactive
  if (!document.querySelector(".player--active")) {
    return clearActivity();
  }

  // Remove status during ads
  if (document.querySelector(".ad-overlay")) {
    return clearActivity();
  }

  return {
    title: getText(".now-playing-title"),
    artist: getText(".now-playing-artist"),
    source: "Example",
  };
},
```

`clearActivity()` is different from returning `null` or `undefined`:

| Return value               | Meaning           | Discord status                          |
| -------------------------- | ----------------- | --------------------------------------- |
| `return clearActivity()`   | Actively clear    | Removed immediately                     |
| `return null` / `return`   | No data yet, wait | Current status kept, retried next cycle |
| `return { title, artist }` | Update with data  | Updated                                 |

See [Clearing the Activity](Selectors-and-Helpers#clearing-the-activity) for the comparison with the UserScript Method.

---

Don't need to modify the extension's source? See the [UserScript Method](UserScript-Method).
