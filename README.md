<div align="center">
  <img src="docs/assets/app_icon.png" width="100" alt="Kazeru logo" />
  <h1>Kazeru</h1>

  <p>
    <a href="https://github.com/kouzen-neo/kazeru/releases/latest"><img src="https://img.shields.io/github/v/release/kouzen-neo/kazeru?style=for-the-badge&color=f0a43a" alt="Latest release"></a>
    <img src="https://img.shields.io/badge/Windows-10%2F11-0078D4.svg?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
    <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000.svg?style=for-the-badge&logo=apple&logoColor=white" alt="macOS">
    <img src="https://img.shields.io/badge/Linux-x86__64-FCC624.svg?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
    <img src="https://img.shields.io/badge/Rust-native-b7410e.svg?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  </p>

  <p>
    <a href="README.md"><img src="https://img.shields.io/badge/EN-0078D4.svg?style=for-the-badge" alt="English"></a>
    <a href="README.id.md"><img src="https://img.shields.io/badge/ID-6e7681.svg?style=for-the-badge" alt="Bahasa Indonesia"></a>
  </p>
</div>

Kazeru is a desktop manga and comic translator written in Rust. It finds the speech bubbles and
free text on a page with on-device AI, translates them with the LLM provider you choose (or a
local one such as Ollama or LM Studio), erases the original lettering and typesets the
translation back onto the page. A full page editor, a reader and CBZ/PDF export are built in.

This repository hosts the **releases** and the changelog; the source is private.

---

## Download

Get the latest version from **[Releases](https://github.com/kouzen-neo/kazeru/releases/latest)**.

| System | File | How to install |
|---|---|---|
| Windows 10/11 (64-bit) | `KZRS-Setup-<version>-x64.exe` | Run it and follow the steps (no admin needed). `KZRS-<version>-x64.msi` is the same app for IT / company PCs. |
| Linux x86_64 (Ubuntu 24.04, Debian 13, Fedora 39, Mint 22 or newer) | `KZRS-<version>-x86_64.AppImage` | Make it executable (`chmod +x`, or Properties → Allow executing) and open it. A `.tar.gz` with an `install.sh` menu installer is there too. |
| macOS 13.4 or newer (Apple Silicon: M1 to M5) | `KZRS-<version>-macos-arm64.dmg` | Open the `.dmg` and drag **Kazeru** to **Applications**. Intel Macs are not supported. |

The apps are not code-signed yet, so the system asks once:

- **Windows**: "Windows protected your PC" → **More info** → **Run anyway**.
- **macOS**: open Kazeru once, then **System Settings** → **Privacy & Security** → **Open Anyway**.
- **Linux AppImage**: if it does not start, install `libfuse2`, or run it with `--appimage-extract-and-run`.

Hayai inpainting comes with the app. The optional OCR, LaMa and AI Upscaler models download from inside the app the first time they are
needed (Settings > Models). The AI Upscaler is Real-ESRGAN realesr-animevideov3, Copyright (c) 2021
Xintao Wang, BSD 3-Clause License.

---

## Highlights

- **Many inputs**: images, folders, ZIP / CBZ, EPUB and PDF.
- **Local vision**: bubble detection, OCR, inpainting and typesetting run on your computer; the
  translation provider only gets the cut-out bubbles and text lines (one picture of them per
  request), never your whole pages or files.
- **Any LLM or no-key MT**: Google Gemini, Anthropic Claude, OpenAI, OpenRouter, Zen, OpenCode Go,
  any OpenAI-compatible endpoint (Ollama, LM Studio, vLLM...), offline Kazeru Local (KazeGemPT via
  llama.cpp), or keyless machine translation (DeepL, Google Translate, Bing, Yandex),
  with offline English to Indonesian behind it.
- **Clean results**: Hayai / LaMa inpainting, bubble-aware line breaking, vertical Japanese,
  22 bundled comic fonts and style presets.
- **English and Indonesian interface**: follows your computer, or pick one in Settings.
- **Page editor**: type right in the box on the page, move, resize, restyle and line up boxes, 16 bubbles and shapes to draw, bold /
  italic / colour / font / size inside a line, Translate area, brush with its own eraser, restore / erase tools,
  pictures and layers, Review queue, batch edits, undo per page.
- **Backup**: settings, glossary, styles and fonts in one file, with projects and API keys if you want them.
- **Reader and export**: page or webtoon reading, opens PDF / CBZ / ZIP / EPUB from your file
  manager, export to CBZ, PDF or layered PSD (Pro), or a `.kz` project file that keeps every edit and also opens in
  [Kazeko](https://github.com/kouzen-neo/kazeko) on Android.
- **AI agents (Pro)**: an MCP server and a CLI, so Claude Code, OpenCode, Codex or Antigravity can
  check and fix pages for you.

---

## Screenshots

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/translate-dark.webp"><img src="docs/assets/screenshots/translate.webp" width="900" alt="Translate"></picture></p>
<p align="center"><sub>Translate: drop pages, pick a language and a translator, press Translate.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/progress-dark.webp"><img src="docs/assets/screenshots/progress.webp" width="900" alt="Each page shows how far it is while the chapter translates."></picture></p>
<p align="center"><sub>Each page shows how far it is while the chapter translates.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/editor-dark.webp"><img src="docs/assets/screenshots/editor.webp" width="900" alt="Editor"></picture></p>
<p align="center"><sub>Editor: every bubble is a text box you can retype, restyle or move.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/projects-dark.webp"><img src="docs/assets/screenshots/projects.webp" width="900" alt="Projects"></picture></p>
<p align="center"><sub>Projects: every run is kept, with its pages, to read, edit or export again.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/reader-dark.webp"><img src="docs/assets/screenshots/reader.webp" width="900" alt="Reader"></picture></p>
<p align="center"><sub>Reader: page or webtoon mode, the original side by side if you want.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/glossary-dark.webp"><img src="docs/assets/screenshots/glossary.webp" width="900" alt="Glossary"></picture></p>
<p align="center"><sub>Glossary: your names and terms, plus the names Kazeru learned from your chapters.</sub></p>

<p align="center"><sub>Comic pages in the screenshots: Blue Archive © NEXON Games &amp; Yostar, shown only to demonstrate the app. Kazeru is not affiliated with them.</sub></p>

---

## Free and Pro

Kazeru is free to use. Plans and buying a Pro code with QRIS or PayPal on the website: [kazeru.kouzen.my.id/supporter](https://kazeru.kouzen.my.id/supporter/).

---

## Feedback

Bugs and ideas: [Issues](https://github.com/kouzen-neo/kazeru/issues), [Discord](https://discord.gg/ghD2aAU6nM) or [Facebook](https://www.facebook.com/yannkiniku).

Changes per version: [CHANGELOG.md](CHANGELOG.md).

---

## Support

<a href="https://ko-fi.com/kouzenakashi"><img src="https://ko-fi.com/img/githubbutton_sm.svg" height="36" alt="Support me on Ko-fi"></a>
<a href="https://github.com/kouzen-neo/kouzen-neo/blob/main/images/qris.png"><img src="https://raw.githubusercontent.com/kouzen-neo/kouzen-neo/main/images/qris-button.png" height="36" alt="Support with QRIS (Indonesia)"></a>

Donations do not include a Pro code; Pro is sold on the [website](https://kazeru.kouzen.my.id/supporter/).

---

## License

Proprietary freeware. All rights reserved.
