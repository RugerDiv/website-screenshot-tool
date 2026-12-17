<div align="center">

# Website Screenshot Tool

**Single-page Liquid Glass screenshot utility to fetch and download PNG captures of public webpages via Microlink and Thum.io.**

[![Zero Backend](https://img.shields.io/badge/Static_App-Zero_Backend-ff453a?style=for-the-badge&labelColor=09070a)](#how-it-works)
[![Theme](https://img.shields.io/badge/UI-Black_Hole_Liquid_Glass-f5f5f7?style=for-the-badge&labelColor=09070a)](#features)
[![License](https://img.shields.io/badge/License-MIT-34d399?style=for-the-badge&labelColor=09070a)](./LICENSE)

<br>

<img src="./docs/images/preview.png" alt="Website Screenshot Tool in Black Hole Liquid Glass UI" width="100%">

</div>

---

## Features

- **Black Hole Liquid Glass UI**: Dark obsidian backdrop with frosted specular glass cards, clean pill CTAs, and `lucide` icons.
- **Automatic Provider Fallback**: Requests **Microlink** first and automatically falls back to **Thum.io** if needed.
- **One-Click Download & Fullscreen Viewer**: Inspect captured previews at full viewport width or save directly from memory.

## Run Locally

```powershell
git clone https://github.com/RugerDiv/website-screenshot-tool.git
cd website-screenshot-tool
py -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Privacy & Limits

- Submitted URLs are fetched externally by Microlink or Thum.io; submit only public pages without secret tokens or intranet links.
- For IndexedDB screenshot caching and history, see [`WebPeek Studio`](https://github.com/RugerDiv/webpeek).

Licensed under [MIT](./LICENSE).
