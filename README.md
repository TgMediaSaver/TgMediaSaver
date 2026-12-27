# TG Media Saver

![TG Media Saver — save photos, videos, GIFs and voice messages from Telegram Web](docs/assets/hero-banner.png)

[![CI](https://github.com/TgMediaSaver/TgMediaSaver/actions/workflows/ci.yml/badge.svg)](https://github.com/TgMediaSaver/TgMediaSaver/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.2-229ed9.svg)](CHANGELOG.md)
[![Chrome](https://img.shields.io/badge/Chrome-MV3-229ed9.svg)](https://developer.chrome.com/docs/extensions/mv3)

**English | [Chinese](./README.zh-CN.md) | [Russian](./README.ru.md)**

> 🔧 **Modded from** [eiler2005/tg-media-saver](https://github.com/eiler2005/tg-media-saver) by Denis Ermilov (MIT).

**The download button Telegram Web is missing.**

TG Media Saver saves **photos, videos, GIFs and voice messages** from
[Telegram Web](https://web.telegram.org) (the `/k/` and `/z/` clients) — right from the chat
feed, with real file names, in one click. One source, two distribution modes: a Tampermonkey
userscript and a Chrome MV3 extension. Not affiliated with Telegram.

> ⚠️ **Responsible use.** The tool only works with what your account can already see in Telegram.
> Use it only for content you have the rights to (your own files, permitted materials). Respect
> Telegram's Terms of Service and content owners' copyright.

---

## What TG Media Saver does for you

You're watching a lecture in a Telegram channel. A diagram you need. A voice memo worth keeping.
You want a local copy, with its real file name.

TG Media Saver adds a button for that.

| You want to… | You do… | You get… |
|---|---|---|
| Save a video from the feed | Click ⬇ on the video | The original file, real name, streamed straight to disk |
| Keep a voice message | Click ⬇ on the audio | The `.ogg` file |
| Grab a photo or GIF | Click ⬇ on the image | The full-resolution image |
| Save what you're looking at | Click the floating ⬇ (bottom-left) | The photo or video currently on screen |

### What it will not do — by design

- **Post, vote, comment, or log in as you.** It is strictly read-only.
- **Collect or send any data anywhere.** Everything happens locally in your browser.
- **Ask for permissions** beyond running on `web.telegram.org`.

---

## Features

- ⬇ inline save buttons on feed media, plus a floating ⬇ for the last loaded media.
- Real file **names and sizes**, parsed from Telegram's stream descriptor.
- Large files stream **straight to disk** (File System Access API), with an in-memory fallback.
- Bypasses Telegram's strict Content-Security-Policy (content-script injection, not page-world).
- **No telemetry, no accounts, no dependencies** at runtime. MIT-licensed.

---

## How it works

Telegram Web serves media through its own **Service Worker** at `/k/stream/{json descriptor}`.
TG Media Saver runs as a content script (bypassing the strict CSP), discovers the media URL, and
fetches it **in the page context** so the Service Worker serves the bytes — then streams them to
your disk with the real file name.

```mermaid
flowchart LR
  User["You click ⬇"] --> Script["TG Media Saver<br/>(content script)"]
  Script -->|"page.fetch (page context)"| SW["Telegram Service Worker"]
  SW -->|"MTProto"| CDN[("Telegram CDN / DC")]
  CDN -->|"media bytes"| Script
  Script -->|"File System Access"| Disk[("Your disk<br/>real file name")]
```

Full details, ASCII diagrams and the build pipeline: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Demo

A video post in a Telegram Web channel — the address bar shows `web.telegram.org/k/…`.
TG Media Saver adds a ⬇ button right on the media in the feed; click it to save the file with
its real name. No separate app — it runs right in your browser.

![The ⬇ save button appears on a video in the Telegram Web feed](docs/assets/demo-button.png)

---

## Install

### Mode 1 — Chrome extension: download & load unpacked (easiest)

No git, no build, no Tampermonkey.

1. Download [`tg-media-saver-extension.zip`](https://github.com/TgMediaSaver/TgMediaSaver/raw/main/dist/tg-media-saver-extension.zip)
   and unzip it.
2. Open `chrome://extensions` and enable **Developer mode** (top-right).
3. Click **Load unpacked** and select the **unzipped folder** (the one with `manifest.json`).
4. Hard-reload Telegram (Cmd/Ctrl+Shift+R).

> Chrome may show a "Disable developer mode extensions" notice on launch — normal for unpacked
> extensions; just dismiss it (keep Developer mode on).

### Mode 2 — Userscript (Tampermonkey / Violentmonkey)

1. Install [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/).
2. **Chrome (MV3):** enable Tampermonkey's **"Allow user scripts"** in `chrome://extensions`.
3. Install — **one click:** open
   [`tg-media-saver.user.js`](https://raw.githubusercontent.com/TgMediaSaver/TgMediaSaver/main/tg-media-saver.user.js);
   or **manually:** paste its contents into a new script.
4. Hard-reload Telegram (Cmd/Ctrl+Shift+R).

### Mode 3 — From source (for developers & contributors)

To modify, inspect, or build the extension yourself — or to run the latest `main` before a
release zip is published.

1. Open `chrome://extensions` and enable **Developer mode**.
2. Clone the repo, then click **Load unpacked** and select the [`extension/`](extension) folder
   (the one with `manifest.json`). To rebuild from source, see
   [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#building-from-source).
3. Hard-reload Telegram (Cmd/Ctrl+Shift+R).

> Use **one mode at a time** (otherwise the buttons duplicate). The extension is not blocked by
> the page CSP and needs no "Allow user scripts" toggle.

---

## Usage

1. **Play** the video/audio (or open the photo) so the page loads the media.
2. Click ⬇ **on the media** — or the floating ⬇ bottom-left.
3. The file saves with its real name; progress shows as a percent.

Console helpers: `tgSaver.status()`, `tgSaver.downloadLast()`, `tgSaver.debug(true)`.

---

## Documentation

| Document | Topic |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | How it works (diagrams), build pipeline, project structure |
| [`test/README.md`](test/README.md) | What is tested and how (`npm test`, no dependencies) |
| [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md) | No buttons, Service Worker errors, updating |
| [`AGENTS.md`](AGENTS.md) | Notes for developers and AI agents |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history |

---

## Contributing

Bug reports and ideas — in [Issues](https://github.com/TgMediaSaver/TgMediaSaver/issues).
PRs welcome: edit [`src/content.js`](src/content.js), run `./scripts/build.sh`, and make sure
`npm test` passes.

---

## Support

If this tool saves you time, you can send a tip in **GRAM or USDT on the TON network**:

```
UQCieunBYJh8Lq7wzdGyFTvDb8VHEkJLNEJs-bZ1WEy98WZ8
```

Only use the TON network; funds sent over another network may be lost. Tips are optional and
unlock nothing.

---

## License

[MIT](LICENSE) © 2026 Denis Ermilov
