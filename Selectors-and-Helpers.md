Shared reference for all three ways of adding an activity: [UI Method](UI-Method), [UserScript Method](UserScript-Method) and [Build Method](Build-Method).

## Contents

- [Availability](#availability)
- [Selectors](#selectors)
- [Selector Flags](#selector-flags)
- [Helper Functions](#helper-functions)
- [Common Behaviors](#common-behaviors)

---

## Availability

| Feature                                            | UI  | UserScript | Build |
| -------------------------------------------------- | :-: | :--------: | :---: |
| Selector types and flags                           | ✅  |     ✅     |  ✅   |
| `getText`, `getTextAll`, `getImage`, `getImageAll` | ❌  |     ✅     |  ✅   |
| `querySelectorDeep`                                | ❌  |     ✅     |  ✅   |
| `clearActivity()`                                  | ❌  |     ✅     |  ✅   |

> [!NOTE]
> The UI Method only needs the [Selectors](#selectors) and [Selector Flags](#selector-flags) sections. You can skip the rest.

---

## Selectors

The selector system supports the following CSS selector strategies:

- **ID selectors**

```css
#id
```

- **Class selectors**

```css
.class
.class1.class2
```

- **Tag selectors**

```css
div
button
```

- **Attribute selectors**

```css
[data-testid="button"]
[class*="button"]
[data-testid^="submit"]
[href$=".pdf"]
```

- **Partial class matching**: matches a class by its stable prefix. Useful on sites whose class names end with a changing hash (e.g., `.title_x7Fq2`).

```css
.product-card_
.title_
```

- **Hierarchical selectors**

```css
A > B
A B
A > B > C
```

- **Sibling selectors**

```css
A + B
A ~ B
```

- **Hybrid selectors**

```css
#main > .item
[data-testid="card"] .title
.product-card_ > .title_
```

- **Context-aware selectors**

```css
header > .search-input
footer > .search-input
```

- **Position-based selectors**

```css
A:nth-child(n)
A:nth-of-type(n)
```

---

## Selector Flags

Selectors can be extended with flags to control which parts of a matched element are used for text or image extraction.

These flags are appended directly to any selector string and are stripped before the selector is passed to the DOM query engine.

> [!NOTE]
> **Where this works:** the UI Method (selector fields), and the helper functions in the UserScript and Build methods.

### `[ignore="selector"]`

Removes matching child elements before reading the text content. Can be chained or comma-separated.

**When to use:** The target element contains extra text (badges, labels, tooltips) that pollutes the value you want.

```js
".title[ignore='.feat']";
// <div class="title">Blinding Lights <span class="feat">feat. X</span></div>
// → "Blinding Lights"

".title[ignore='.feat,.remix']"; // comma-separated
".title[ignore='.feat'][ignore='.remix']"; // chained, same result
```

---

### `[only="selector"]`

Narrows the target to a specific child element after the root is found.

**When to use:** The target container holds multiple pieces of text but you only want one specific part.

```js
".player[only='.track-name']";
// <div class="player"><span class="track-name">Starboy</span><span class="artist">...</span></div>
// → "Starboy"
```

> [!NOTE]
> If the child is not found, the original matched element is used as a fallback.

---

### `[parent]` / `[parent="N"]`

Goes up N levels from the matched element before reading. Defaults to 1.

**When to use:** You can only target a child element, but the value or image you need lives on a parent.

```js
".ep-num[parent]"; // 1 level up
'.ep-num[parent="3"]'; // 3 levels up
".thumb[parent]"; // gets background-image from the parent wrapper
```

---

### `[strip="pattern"]`

Removes a pattern from the extracted string. Use `/pattern/flags` syntax for a regular expression (regex), or a plain string for literal replacement.

**When to use:** The extracted text has a consistent prefix, suffix, or wrapper you want to discard.

```js
'.ep[strip="/^[\\s\\-]+/"]'; // "- Episode 1" → "Episode 1"
'.ep[strip="/\\s*\\(dub\\)/i"]'; // "One Piece (Dub)" → "One Piece"
'.ep[strip="Episode "]'; // "Episode 5" → "5"
```

---

### Combining Flags

All flags can be combined in any order. Execution order is always: `[parent]` → `[only]` → `[ignore]` → `[strip]`. In `getText`, the `transform` option (if provided) runs last, after all flags.

```js
'.ep-num[parent="2"][ignore=".badge"][strip="/^[\\s\\-]+/"]';
'.player[only=".title"][ignore="a"][strip="Episode "]';
'.thumb[parent][only="picture"]';
```

---

## Helper Functions

> [!NOTE]
> **Where this works:** [UserScript Method](UserScript-Method) and [Build Method](Build-Method). The [UI Method](UI-Method) does not use helper functions, but the selector and flag syntax is the same.

`getText`, `getTextAll`, `getImage` and `getImageAll` support all selector types listed in [Selectors](#selectors) and all [Selector Flags](#selector-flags).

How you use them depends on the method:

```js
// UserScript Method: assign to the required variables
let title = getText(".track-title[ignore='.feat']");
let image = getImage(".album-art");
```

```js
// Build Method: return them from fn
fn: async function () {
  return {
    title: getText(".track-title[ignore='.feat']"),
    image: getImage(".album-art"),
  };
},
```

### `getText(selector, options?)`

Reads text content or an attribute from a DOM element.

| Parameter           | Type       | Description                                                   |
| ------------------- | ---------- | ------------------------------------------------------------- |
| `selector`          | `string`   | CSS selector (e.g., `".now-playing-title"`)                   |
| `options.attr`      | `string`   | Read an attribute instead of text (e.g., `"href"`, `"title"`) |
| `options.transform` | `function` | Function that modifies the result before returning it         |
| `options.root`      | `Element`  | Search within a specific element instead of the whole page    |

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

Searches for elements in the normal DOM and in all nested Shadow DOM trees.

Standard `querySelector()` cannot reach inside Web Components or sites that encapsulate elements within a `shadowRoot`. This function solves that problem.

| Parameter  | Type                              | Description                                                                              |
| ---------- | --------------------------------- | ---------------------------------------------------------------------------------------- |
| `selector` | `string`                          | CSS selector to search for                                                               |
| `root`     | `Document - ShadowRoot - Element` | Root node to start searching from. Default: `document`                                   |
| `all`      | `boolean`                         | If `true`, returns all matching elements as an array. Otherwise, returns the first match |

```js
querySelectorDeep(".play-button");
querySelectorDeep(".track-title", someShadowRoot);
querySelectorDeep(".menu-item", document, true);
```

---

## Common Behaviors

> [!NOTE]
> **Where this works:** [UserScript Method](UserScript-Method) and [Build Method](Build-Method). The behavior is the same in both, but the syntax differs.

### Hiding the Artist Field

If a site does not have an artist (e.g., a radio station or a podcast), set `artist` to `"-1"`. This tells the extension to intentionally hide the artist field on Discord.

```js
// UserScript Method
let artist = "-1";
```

```js
// Build Method
return { title: getText(".track-title"), artist: "-1", source: "My Radio" };
```

> [!NOTE]
> If you leave `artist` empty (`""`), the extension switches to this mode automatically. Using `"-1"` makes your intent explicit.

### Clearing the Activity

`clearActivity()` removes the Discord status immediately, without waiting for the next polling cycle. Use it when you know the status should be gone, for example when playback stops, an ad starts, or the player becomes inactive.

The call differs by method:

```js
// UserScript Method: global function, then a bare return
if (!document.querySelector(".player--active")) {
  clearActivity();
  return;
}
```

```js
// Build Method: received as an fn parameter, return its result
fn: async function ({ clearActivity }) {
  if (!document.querySelector(".player--active")) {
    return clearActivity();
  }
  // ...
},
```

What each outcome means:

| Situation                        | UserScript                    | Build                      | Discord status                          |
| -------------------------------- | ----------------------------- | -------------------------- | --------------------------------------- |
| Playback stopped / ad playing    | `clearActivity(); return;`    | `return clearActivity()`   | Removed immediately                     |
| DOM not ready yet, still loading | `return`                      | `return null` / `return`   | Current status kept, retried next cycle |
| Data is available                | assign the required variables | `return { title, artist }` | Updated                                 |
