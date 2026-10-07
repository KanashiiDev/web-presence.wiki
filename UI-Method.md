The fastest way to add an activity for a website. You select elements on the page by clicking them, and no code is required.

> [!NOTE]
> Before you start, read [Domain Matching and URL Patterns](Adding-a-New-Website#domain-matching) so you know what to enter in the Domain and Regex fields.

---

## Steps

1. Open the website in your browser.
2. Click the extension icon and press the **"Add Site"** button.
3. In the panel that opens, click the **"+"** icon for each field, then click the corresponding element on the page:

- **Title** _(required)_ - the song or video title
- **Artist** _(optional)_ - the artist name
- **Image** _(optional)_ - album art or thumbnail
- **Time Passed** _(optional)_ - current playback position
- **Duration** _(optional)_ - total track length
- **Source** _(optional)_ - the label displayed on Discord (e.g., the site name)
- **Play Status** _(optional)_ - an element or attribute that is only present while media is playing; used for [cast support](FAQ#what-is-cast-support)

4. In the **"Most Stable Selector"** section, choose the selector you want to use.
5. Check the remaining fields:

- **Domain:** The current page's domain is auto-filled. Change it to `*.example.com` to cover all subdomains, or separate domains with commas to target several: `site.com, app.site.com`.
- **Link** _(optional)_: Leave blank to use the current page URL automatically.
- **Regex** _(optional)_: Leave blank to match all pages, or enter a pattern to restrict the activity to specific pages.

6. Click **"Save"** and refresh the page.

---

## Common Scenarios

**Artist and title in the same element:** Add the same selector to both fields. The extension splits them automatically ([Title Normalization](Extension-Settings#title-normalization) must be enabled).

**Only Duration is available:** Add only the Duration field. The extension estimates the playback time from the moment the track changes.

**Time Passed and Duration are combined** (e.g., `0:12 / 2:20`): Add the same selector to both fields.

---

## Selectors and Flags

If the selector picked by the UI is not stable enough, or the text contains extra parts (badges, prefixes, "feat." labels), you can edit the selector by hand and use flags such as `[ignore]`, `[only]`, `[parent]` and `[strip]`.

See [Selectors](Selectors-and-Helpers#selectors) for the supported selector types and [Selector Flags](Selectors-and-Helpers#selector-flags) for the flags. You do not need the rest of that page for this method.

---

Need more control than the UI offers? Try the [UserScript Method](UserScript-Method).
