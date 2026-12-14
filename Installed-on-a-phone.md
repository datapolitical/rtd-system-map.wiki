**In short:** a web page that from the second launch feels like an app, with
no native build and no app store.

The site is a web page and stays one. On a phone it should be
indistinguishable from an app from the second launch onward, and everything
here is reachable from a URL: no app store, no native build, no Mac.

Nothing here asks for a change to what V3 is building. It is the layer around
it: how the page is installed, what it stops doing that only browsers do, and
the three things a device can tell a transit map held in the hand.

## Added to the Home Screen

From iOS 26, every site added to the Home Screen opens as a web app, with
Safari's chrome gone and no manifest required. The site ships a manifest
anyway, because it decides the icon and the name instead of leaving them to
the browser, and because Android and older iPhones still need one.

- `display: standalone`, `start_url` the map, and `background_color` the map's
  own land color, so the launch shows one color instead of white and then
  gray. Both themes, following ["Dark mode"](Map-design#dark-mode).
- An `apple-touch-icon` beside the manifest's icons, because it is how iOS
  picks an icon rather than photographing the page.
- The icon is the map itself: a square of the map as drawn, nothing hidden
  but the page's buttons, centred on the hub (sheets.json `hub`, Union
  Station) on sheet 2 in the dark theme, with Union Station, its line letters,
  Auraria and downtown's streets. `scripts/icons.mjs` crops it in the build,
  after the loading pictures, so a redrawn map redraws its icon. The maskable
  icon is a wider square shrunk to fit, so a launcher's circle keeps the
  station. The favicon is the same square at 32 pixels.
- `theme-color` per theme, and a translucent status bar, so the map runs under
  it.

Installing is what makes the offline caching in ["Quality floor"](Quality-floor) and milestone
6 dependable rather than lucky. Safari deletes a site's service worker, caches
and databases after seven days of browser use without a visit. A Home Screen
web app is not part of Safari: it counts its own days, and they reset whenever
it is opened. So the offline map survives a week of not riding only once
installed.

iOS gives a page no way to offer the install. So the page never asks on a
first visit; on a later visit it offers once, in one line, and never again
once dismissed.

## Nothing that reads as a browser

Each of these is a tell that the thing in your hand is a web page, and each
one goes:

- No rubber-band bounce and no pull-to-refresh: `overscroll-behavior: none`
  (iOS 16).
- No gray flash on every tap: `-webkit-tap-highlight-color: transparent`.
- No long-press callout or selection on the controls, while panel text stays
  selectable, because stop numbers and addresses get copied.
- No wait for a second tap: `touch-action: manipulation` on buttons.
- No page zoom when the search field takes focus: inputs at 16px or more.
- Heights in `dvh` rather than `vh` (iOS 15.4), so nothing shifts as the
  browser's toolbars collapse.

Page zoom itself stays. `user-scalable=no` would remove the last tell and take
the quality floor's WCAG AA with it.

## Back closes what's open

The back gesture is the test of whether this reads as an app. If opening a
station and swiping back leaves the site, it is a web page; if it closes the
station, it is an app. An installed web app has no toolbar but keeps the
gesture, so this matters most once the chrome is gone.

The panel already exists (V2 step 5, `public/js/panel.js` and `select.js`).
What it needs is a history entry per opened thing and `popstate` to close it.
The state to push is the one ["Shareable links"](Interface#shareable-links) defines — `#route=15`,
`#station=…`, `#here=…` — which V3 step 11 writes anyway. Done together, a
shared link and the back gesture are one mechanism instead of two, and neither
costs the other anything. The page then owns the whole hash, the map view
included, which means taking it over from MapLibre's `hash` option
(`public/js/main.js:157`); that only ever replaced history entries, so panning
never filled the back stack and never will.

## The panel follows the thumb

The panel tracks the finger, keeps its velocity when released, snaps to its
heights, and resists past the ends. A panel that jumps between heights is the
loudest tell left once the ones above are gone. Content changing inside it (a
station, then one of its routes) uses a view transition where there is one
(iOS 18), and nothing animates for a reader who prefers reduced motion.

## While you're holding it

- **The screen stays awake while Live is on,** and only then, and only while
  the tab is visible, beside the live updates that already stop when it isn't.
  A rider watching the next train should not have the screen dim at them.
  Screen Wake Lock works in Home Screen web apps from iOS 18.4, and Live is
  already remembered between visits, so this follows the pill.
- **Which way you're facing.** Where the device reports a heading, the locate
  dot gets a cone for it, so coming up out of a station tells you which way
  you are pointed — the objective's "sense of place", at street level. An
  enhancement, never a dependency: heading asks for a permission of its own,
  iOS support is partial, and the sensors vary.
- **The keyboard never covers the panel.** Search exists (added 2026-11-06),
  and on a phone its keyboard takes half the screen. The panel is held above
  it using the visual viewport, not the layout viewport.

## What a web app cannot do here

Worth stating so that no plan rests on it: no widget, no Live Activity, no
Siri, no background location, and no work in the background at all, since
Background Sync has never shipped in Safari. The Home Screen icon has no
long-press actions, because manifest shortcuts are not supported on iOS. And
there is no haptic feedback: Safari has no vibration API, and the switch trick
that produced one is a hack that newer iOS reportedly closed.

Push notifications are the exception: they do work, for installed web apps,
from iOS 16.4, with badging and without an Apple Developer membership. They
are deferred, not ruled out. See ["Open questions"](Open-questions).

---

This page is the "Installed on a phone" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#installed-on-a-phone).
