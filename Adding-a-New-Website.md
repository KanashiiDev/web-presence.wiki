This guide explains how to add support for a website by creating an **activity**: a set of rules that extracts song information (title, artist, album art, duration) from the page and displays it on Discord.

> In code, an activity is called a **parser**, and a script written in the Script Manager is a **UserScript activity**. All of these are the same thing from the user's point of view.

---

## Which Method Should You Choose?

| Method                              | Requires Code? | When to use?                                                                       |
| ----------------------------------- | -------------- | ---------------------------------------------------------------------------------- |
| **[UI Method](UI-Method)**          | No             | If you want a quick setup and point-and-click configuration is enough for the site |
| **[UserScript](UserScript-Method)** | Yes (JS)       | If you know JavaScript and the UI Method isn't enough for the site                 |
| **[Build Method](Build-Method)**    | Yes (JS)       | If you're a developer and want to add a built-in website                           |

Not sure where to start? Read the two sections below first, then pick a method. Having trouble? Check the [FAQ](FAQ#adding-a-website).

---

## Domain Matching

The domain determines which websites the activity runs on. It is important to understand this before moving on to setup.

### Exact Match

The activity only runs on the exact domain you specify.

```
example.com   →   only runs on example.com
```

### Wildcard Match

You can cover all subdomains of a domain by adding `*.`. Note that the root domain is **not** included.

```
*.example.com   →   runs on subdomains like player.example.com, app.example.com
                →   does not run on example.com
```

This is useful for sites where every user or page has its own subdomain.

> [!TIP]
> To cover both the root domain and all subdomains, list both: `example.com, *.example.com`

### Multiple Domains

You can target multiple domains with a single activity:

```
// In UI and UserScript methods
site.com, app.site.com
```

```js
// Only in Build Method
domain: ["site.com", "app.site.com"];
```

---

## URL Patterns

If you want to restrict your activity to specific pages, use URL patterns. These are regular expressions (regex) matched against the page path. A leading `/` is optional, so `track/.*` and `/track/.*` behave the same.

```
.*              →  all pages (default)
track/.*        →  track pages (e.g. /track/123)
album/.*        →  album pages (e.g. /album/456)
```

To use multiple patterns, separate them with a comma:

```
track/.*, album/.*
```

If you leave the pattern field blank (or type `.*`), it matches all pages on the domain.
