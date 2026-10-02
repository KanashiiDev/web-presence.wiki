This guide explains how to add support for a website by creating an **activity** that extracts song information (title, artist, album art, duration) from the page and displays it on Discord.

> **For developers:** In code, an activity is defined by a _parser_ (`registerParser`, `extension/parsers/`). The two terms mean the same thing. This wiki uses "activity" everywhere except in code.

---

## Which Method Should You Choose?

| Method                              | Requires Code? | When to use?                                                                       |
| ----------------------------------- | -------------- | ---------------------------------------------------------------------------------- |
| **[UI (Popup)](UI-Method)**         | No             | If you want a quick setup and point-and-click configuration is enough for the site |
| **[UserScript](UserScript-Method)** | Yes (JS)       | If you know JavaScript and the UI Method isn't enough for the site                 |
| **[Build Method](Build-Method)**    | Yes (JS)       | If you're a developer and want to add a built-in website                           |

Not sure where to start? Read the two sections below first, then pick a method. Having trouble? Check the [FAQ](FAQ#adding-a-website).

---

## Domain Matching

You determine which pages the activity will run on using the domain. It is important to understand this before moving on to setup.

### Exact Match

The activity will only run on the exact domain you specify.

```
example.com   →   only runs on example.com
```

### Wildcard Match

You can cover all subdomains of a domain by adding `*.`. But beware: the root domain is **not** included.

```
*.example.com   →   runs on subdomains like player.example.com, app.example.com
                →   does not run on example.com
```

This is useful for sites where every user or page has its own subdomain.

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

If you want to restrict your activity to specific pages, you use URL patterns. These are regexes matched against the page path.

```
.*              →  all pages (default)
track/.*        →  only paths containing /track/
album/.*        →  only paths containing /album/
```

To use multiple patterns, separate them with a comma:

```
track/.*, album/.*
```

If you leave the pattern field blank (or type `.*`), it matches all pages on the domain.
