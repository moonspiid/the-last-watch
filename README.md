![The Last Watch cover: a lighthouse on a dark sea, its beam reaching toward the harbor, the title The Last Watch on the right](store/cover-630x500.png)


# The Last Watch

**A free browser game about one lighthouse, six boats and one night.** You are the
keeper on the last watch before dawn. Your beam is all the boats have: drag to aim it
across the rocks, hold to widen it, and guide every trawler to the harbor before the
battery runs out and the sun comes up.

**[Play The Last Watch in your browser](https://moonspiid.github.io/the-last-watch/)** —
no download, no install, works on desktop and on a phone.

## What's new in v1.0

- **First release** — the full game in one HTML file: start screen, three-minute night,
  pause, sound settings and the logbook.
- **Six boats** — each trawler crosses the rocks at its own pace and angle; light its
  way and it turns for the harbor.
- **Battery** — the beam drains the lighthouse battery. A wide beam drains it much
  faster; every boat brought home gives a little charge back.
- **Six rare fish** — bring home four boats or more and you win a rare fish for the
  logbook. All six are kept on your device.
- **Logbook** — the story in three pages and the six fish cards, from the start screen,
  the end screen or the history button during a run.
- **Orientation** — one button switches the game to landscape and fullscreen, with the
  controls kept in the bottom-left corner.
- **Audio settings** — separate Music and Effects sliders, saved between runs.
- **Offline cache** — a service worker with `?v=1.0` URLs keeps the game playable
  offline and replaces the old cache on a new build.

![A boat crossing the beacon's light on its way to the harbor](store/screenshot-1.png)

![The logbook: six rare fish, one caught and five still locked](store/screenshot-2.png)

![Dawn: four boats brought home, and a rare fish as the reward](store/screenshot-3.png)


## What it is

A short, quiet game you finish in three minutes. The night is always the same length,
but the sea is dark and the boats do not wait. Every run is a small story: who you
save, who you miss, and what the lighthouse holds until dawn.

## How a run works

- **Light up** — the night lasts three minutes. Six boats cross the rocks between the
  lighthouse and the harbor.
- **Aim** — drag on the sea, or move the pointer, to turn the beam. `ArrowLeft` and
  `ArrowRight` also steer it.
- **Widen** — hold the mouse button, hold `Space`, or hold the Widen button. A wide
  beam catches more boats, but the battery drains much faster.
- **Battery** — the beam uses power all the time; a wide beam uses about five times
  more. A boat brought home gives a small charge back. At 0% the light goes out.
- **Dawn** — the game ends when the clock reaches zero or all six boats are resolved.
  Four boats or more and the lighthouse holds; fewer and it goes dark.
- **Rare fish** — four boats or more wins one of six rare fish, saved in your logbook.
- **Score** — how many boats you brought home, out of six. Your fish stay on your
  device between runs.

## Controls

| Action | Keyboard | Mouse / touch |
| --- | --- | --- |
| Aim the beam | `ArrowLeft` / `ArrowRight` | move the pointer or drag on the sea |
| Widen the beam | hold `Space` | hold the mouse button, or hold the Widen button |
| Mute | — | Mute button |
| Change orientation (landscape + fullscreen) | — | Orientation button |
| Pause / resume | `Esc` | Pause button |
| Sound settings | — | Set button |
| Logbook | — | History button (top-right) or Fish / Story |
| Close a panel | `Esc` | Close button, or the X |

On a phone the controls sit in the bottom-left corner: the big light button, with
Widen, Pause, Set and Mute around it. On a desktop the History button is top-right.
In landscape the layout stays the same, with the lighthouse moved so it is not hidden.

## Install it as an app

The game is a web page, so there is nothing to download. Chrome can still install it:
open the link, then use the install icon in the address bar (or **Menu → Cast, save and
share → Install page as app**, or **Add to Home screen** on Android and iOS). It then
opens in its own window and runs offline.

## Download the apps

Prefer a separate app? Get v1.0 from the
[releases page](https://github.com/moonspiid/the-last-watch/releases/tag/v1.0):

| Platform | File | How to run |
| --- | --- | --- |
| Android | `The-Last-Watch-Android-v1.0.apk` | Open the file on the phone and allow installs from this source if asked. Android 6.0 or newer. |
| Windows | `The-Last-Watch-Windows-x64.zip` | Unzip the folder, then double-click `The Last Watch.exe`. If SmartScreen warns, choose **More info → Run anyway**. |
| Linux | `The-Last-Watch-Linux-x64.tar.gz` | Unpack the archive, then run `The Last Watch/The Last Watch` (or `./The Last Watch` from inside the folder). |

The desktop and Android apps run offline and use the same game files as the web
version. Fish and settings stay on the device.

## Running it locally

No build step, no dependencies. Open `index.html` in a browser, or serve the folder
over HTTP:

```bash
python3 -m http.server 8080
```

Then open http://127.0.0.1:8080/.

## Sound

Everything is synthesised live with the Web Audio API: a low sea drone, a soft bell
when a boat reaches the harbor, a small chime when a rare fish is caught, and a wave
of fireworks at dawn. Music and effects have separate volume sliders in SETTINGS; the
Mute button silences both.

## Under the hood

Canvas and plain JavaScript, no engine and no external asset: the lighthouse, the sea,
the boats and the fish are drawn in code, and every sound is synthesised. The whole
game is one HTML file — no build step, no dependency, no network call at runtime.

```
index.html        the complete game: HTML, CSS, canvas, game loop and audio
favicon.svg       the lighthouse icon
manifest.json     installable app manifest
sw.js             offline cache with versioned precache
icon-192.png      app icon (192x192)
icon-512.png      app icon (512x512)
store/            cover and screenshots used in this README
pc/               desktop app source (Electron wrapper for Windows and Linux)
android/          Android app source (fullscreen WebView wrapper)
BUILD.md          how to rebuild the desktop and Android apps
```

## Credits

Game, code, art and sound by **moonspiid** — [@moonspiid on X](https://x.com/moonspiid).

## License

MIT, see [LICENSE](LICENSE). © 2026 moonspiid.
