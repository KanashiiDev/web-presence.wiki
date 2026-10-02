You add the activity directly into the extension's source code. This is the most powerful option and provides access to all advanced features.

> In code, an activity is defined with `registerParser`, and the files live in the `extension/parsers/` directory. "Parser" and "activity" refer to the same thing.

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

  // Optional
  homepage: "https://example.com",
  description: "Activity for Example Media.",
  authors: ["yourName"],
  authorsLinks: ["https://github.com/yourName"],
  tags: ["rock", "community"],
  urlPatterns: [/.*/],
  mode: "listen", // "listen" | "watch"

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
});
```

---

## Advanced Features

<details>
<summary>Show advanced features</summary>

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
    source: showArtist ? customLabel : "",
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

> `accessWindow` returns `null` if the property does not exist or throws an error. Always keep this in mind.

### Reading Data from Iframe (iframeFn)

If the player runs inside an iframe, you can extract data from there using `iframeFn`:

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

> `iframeData.lastValidValues` holds the last non-null, non-empty value returned for each field. Use it as a fallback when the iframe temporarily loses data, for example during a track transition or a brief loading state.

### Hiding the Artist Field

Return `"-1"` as the `artist` value when the site has no artist concept (radio stations, podcasts, ambient streams). This suppresses the artist field on Discord entirely instead of showing a placeholder. It works the same way as in the [UserScript Method](UserScript-Method#hiding-the-artist-field).

```js
fn: async function () {
  return {
    title: getText(".track-title"),
    artist: "-1", // No artist, field is hidden on Discord
    source: "My Radio",
  };
},
```

### Clearing the Activity

The `fn` function receives a `clearActivity` helper that immediately removes the Discord status. Use it when a condition means nothing should be shown, rather than returning stale or incomplete data. The behavior matches the [UserScript Method](UserScript-Method#clearing-the-activity).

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

</details>

---

## Helper Functions

`getText`, `getTextAll`, `getImage` and `getImageAll` support all selector types listed in the [Selector Reference](UI-Method#selector-reference) and all [Selector Flags](UI-Method#selector-flags).

### `getText(selector, options?)`

Reads text content or an attribute from a DOM element.

| Parameter           | Type       | Description                                                |
| ------------------- | ---------- | ---------------------------------------------------------- |
| `selector`          | `string`   | CSS selector (e.g., `".now-playing-title"`)                |
| `options.attr`      | `string`   | Read attribute instead of text (e.g., `"href"`, `"title"`) |
| `options.transform` | `function` | Function that modifies the result before returning it      |
| `options.root`      | `Element`  | Search within a specific element instead of the whole page |

```js
getText(".now-playing-title");
getText(".song-link", { attr: "href" });
getText(".song-link", { attr: "href", transform: (v) => v.replace(/^\//, "") });
```

### `getImage(selector, root?)`

Extracts an image URL from a DOM element.

**Search priority:** direct `<img>` src → CSS `background-image` → first child `<img>` src

```js
getImage(".album-cover img");
getImage(".hero-banner"); // works with background-image too
getImage(".track-card"); // also checks the first child img
```

### `getTextAll(selector, options?)`

Same as `getText`, but returns an array for all matching elements.

```js
getTextAll(".track-list .title");
// → ["Song 1", "Song 2", "Song 3"]
```

### `getImageAll(selector, root?)`

Same as `getImage`, but returns an array of image URLs for all matching elements.

```js
getImageAll(".playlist-item img");
// → ["cover1.jpg", "cover2.jpg", "cover3.jpg"]
```

### `querySelectorDeep(selector, root?, all?)`

Searches for elements in the normal DOM and all nested Shadow DOM trees.

Standard `querySelector()` cannot reach inside Web Components or sites that encapsulate elements within a `shadowRoot`; this function solves that problem.

| Parameter  | Type                              | Description                                                                              |
| ---------- | --------------------------------- | ---------------------------------------------------------------------------------------- |
| `selector` | `string`                          | CSS selector to search for                                                               |
| `root`     | `Document - ShadowRoot - Element` | Root node to start searching. Default: `document`                                        |
| `all`      | `boolean`                         | If `true`, returns all matching elements as an array. Otherwise, returns the first match |

```js
querySelectorDeep(".play-button");
querySelectorDeep(".track-title", someShadowRoot);
querySelectorDeep(".menu-item", document, true);
```
