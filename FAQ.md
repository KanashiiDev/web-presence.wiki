## Setup & Basic Usage

**Do I need to be logged in to any service?**

No. Web Presence requires no login or account. Just make sure Discord is running on your desktop.

**Can I use it without the desktop app?**

No. The desktop app is required to communicate with Discord. Both the browser extension and the desktop app must be installed and running.

**Which version of Discord does it support?**

Only the stable release of Discord is supported. Discord Canary and PTB are not officially supported. On Linux, your Discord installation type (Native, Snap, Flatpak) also matters. See [Discord Installation Types](Troubleshooting-Linux#discord-installation-types).

**Can I use it on mobile?**

No. Web Presence is a desktop-only application.

---

## Privacy & Security

**Does it collect or send any data?**

No. Web Presence does not collect, store, or send any data to external servers. Everything runs locally on your machine.

**Is it safe to use?**

Yes. The project is fully open-source (MIT License) and can be reviewed by anyone.

**Why does the extension need certain permissions?**

The extension requires permissions for tab access, iframe detection, and playback state detection. These are essential for the extension to function and are not used for any other purpose.

**Is this against Discord's Terms of Service?**

No. Web Presence uses the official Discord Rich Presence API, which is provided by Discord for exactly this purpose.

---

## Discord Status

**Why are the buttons not showing on my Discord status?**

This is a Discord limitation: buttons are intentionally hidden from the user whose status it is. Other users will see your buttons normally. To test them yourself, log into Discord via a browser using a separate account.

**Why does my status disappear when I pause?**

This is intended behavior. Web Presence clears the activity when music or video is paused. When you resume playback, the status will reappear automatically.

---

## Adding a Website

These questions are about [adding a new website](Adding-a-New-Website).

**My activity only works on one subdomain, I want it to work on all of them.**

Change the domain to `*.example.com`. This matches all subdomains (like `app.example.com`, `player.example.com`), but the root domain `example.com` is not included. To cover both, use `example.com, *.example.com`. See [Domain Matching](Adding-a-New-Website#domain-matching).

**The site uses different layouts based on the URL. How do I handle this?**

Use the [UserScript Method](UserScript-Method) and check the URL path inside the code:

```js
const path = window.location.pathname;
let title = "";

if (path.startsWith("/track/")) {
  // Title element on the track page
  title = document.querySelector(".track-title")?.textContent?.trim() ?? "";
} else if (path.startsWith("/album/")) {
  // Title element on the album page
  title = document.querySelector(".album-title")?.textContent?.trim() ?? "";
}
```

**I added `timePassed` and `duration` but the progress bar does not appear.**

Make sure the values are numbers in seconds or strings in `"m:ss"` format (e.g., `"1:23"`). Sending `null` or an empty string disables the progress bar.

**My activity runs on pages where it shouldn't.**

Restrict it using [URL patterns](Adding-a-New-Website#url-patterns). For example, `player.*` matches player pages (like `/player/123`). You can combine multiple patterns with a comma: `track/.*, album/.*`

**What is cast support?**

Normally, an activity stays alive while the tab is playing audio. When you cast media to another device, the tab itself is silent, so the activity would be closed. Cast support is a fallback that keeps the activity alive regardless of the tab's audio. It relies on the `isPlaying` value (or the **Play Status** field in the UI Method).

**What does `isPlaying` do?**

It tells Web Presence whether media is actively playing, which cast support uses to keep the activity alive. Return `true` if media is playing, and `false` when paused or stopped.

```js
// From audio element
let isPlaying = !document.querySelector("audio")?.paused;

// From visible pause button (if the pause button is visible, media is playing)
let isPlaying = Boolean(document.querySelector(".pause-button"));
```
