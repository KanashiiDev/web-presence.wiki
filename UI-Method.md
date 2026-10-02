The fastest way to add an activity for a website. You select elements on the page by clicking them, and no code is required.

> Before you start, read [Domain Matching and URL Patterns](Adding-a-New-Website#domain-matching) so you know what to enter in the Domain and Regex fields.

---

## Steps

1. Open the website in your browser.
2. Click the extension icon and press the **"Add Site"** button.
3. In the panel that opens, click the **"+"** icon for each field, then click the corresponding element on the page:

- **Title** _(required)_ - song title
- **Artist** _(optional)_ - artist name
- **Image** _(optional)_ - album art
- **Time Passed** _(optional)_ - current playback position
- **Duration** _(optional)_ - total track duration
- **Source** _(optional)_ - the label to be displayed on Discord
- **Play Status** _(optional)_ - an element or attribute that is only present when media is playing; used for cast support

4. Select the selector in the **"Most Stable Selector"** section.
5. Check the **Domain** field:

- The current page's domain is auto-filled.
- Change it to `*.example.com` to cover all subdomains.
- Separate with commas to target multiple domains: `site.com, app.site.com`

6. Click **"Save"** and refresh the page.

---

## Common Scenarios

**Artist and title in the same element:** Add the same selector to both fields. The extension splits them automatically (Normalization must be enabled in settings).

**Only Duration is available:** Add only the Duration field. The extension will estimate the playback time from the moment the track changes.

**Time Passed and Duration are combined** (e.g., `0:12 / 2:20`): Add the same selector to both fields.

**Link field:** If left blank, the current page URL is automatically used.

**Regex field:** Leave blank to match all pages, or enter a pattern to restrict the activity to specific pages.

---

## Selector Reference

The same selectors and flags are also accepted by the helper functions used in the [UserScript](UserScript-Method#helper-functions-optional) and [Build](Build-Method#helper-functions) methods.

The selector system supports the following CSS selector strategies:

<details>
<summary>Show supported selectors</summary>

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

- **Partial class matching**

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

</details>

---

## Selector Flags

Selectors can be extended with flags to control which parts of a matched element are used for text or image extraction.

These flags are appended directly to any selector string and are stripped before the selector is passed to the DOM query engine.

### `[ignore="selector"]`

Removes matching child elements before reading text content. Can be chained or comma-separated.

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

> If the child is not found, the original matched element is used as fallback.

---

### `[parent]` / `[parent="N"]`

Traverses N levels up from the matched element before reading. Defaults to 1.

**When to use:** You can only target a child element but the value or image you need lives on a parent.

```js
".ep-num[parent]"; // 1 level up
'.ep-num[parent="3"]'; // 3 levels up
".thumb[parent]"; // gets background-image from parent wrapper
```

---

### `[strip="pattern"]`

Removes a pattern from the extracted string. Use `/pattern/flags` syntax for regex, plain string for literal replacement.

**When to use:** The extracted text has a consistent prefix, suffix, or wrapper you want to discard.

```js
'.ep[strip="/^[\\s\\-]+/"]'; // "- Episode 1" → "Episode 1"
'.ep[strip="/\\s*\\(dub\\)/i"]'; // "One Piece (Dub)" → "One Piece"
'.ep[strip="Episode "]'; // "Episode 5" → "5"
```

---

### Combining flags

All flags can be combined in any order. Execution is always: `[parent]` → `[only]` → `[ignore]` → `[strip]` → `transform`.

```js
'.ep-num[parent="2"][ignore=".badge"][strip="/^[\\s\\-]+/"]';
'.player[only=".title"][ignore="a"][strip="Episode "]';
'.thumb[parent][only="picture"]';
```

---

Need more control than the UI offers? Try the [UserScript Method](UserScript-Method).
