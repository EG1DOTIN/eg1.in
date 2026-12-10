---
id: "eg-lipi"
name: "EG Lipi"
slug: "eg-lipi"
category: "Tools/Language"
product_type: "Desktop App"
version:
  version-string: "1.1.0"
  fetch-github: "false"
active: "1"
createdAt: "2026-11-29T00:00:00+05:30"
updatedAt: "2026-12-10T13:26:35.640717+05:30"
icon: "./assets/img/apps/eg-lipi.png"
# webapp_link: "https://eg1.in/apps?title=eg-lipi"
short_description: "A fast, portable desktop toolkit for Unicode 16.0 emojis, 929 math & special characters, offline phonetic Hindi typing, and 100% offline neural translation."
# button1:
  # WEBSITE: "https://eg1.in/apps?title=eg-lipi"
  # sameTab: "false"
  # icon: "icon-external-link"
button2:
  SOURCE: "https://github.com/EG1DOTIN/eg-lipi"
  sameTab: "false"
  icon: "icon-github"
---

# EG Lipi — A Fast Portable Emoji & Language Toolkit

<p align="center">
  <img src="../../assets/img/apps/eg-lipi-emoji-picker.png" alt="EG Lipi Emoji Picker Interface" />
</p>

*EG Lipi* is a lightweight, portable, cross-platform desktop utility built with Python and unified `wxPython` UI that brings together four everyday writing and language tools in one clean dark-slate window: a full **Unicode 16.0 Emoji Picker**, a **Math & Special Characters Palette**, an **Offline Phonetic Hindi Typing Engine**, and a **100% Offline Neural Translator**.

Designed to work cleanly from a native desktop installation or straight off a USB flash drive in **Portable Mode**, EG Lipi keeps your data local, avoids cloud surveillance, and skips multi-gigabyte runtime bloat.

---

## 💡 Why EG Lipi?

Everyday writing across code, documentation, math, and multilingual communication often forces you to juggle OS-specific emoji popups, browser symbol cheat sheets, cloud-based Hindi IMEs, and online translation tabs:

* **Fragmented OS Utilities**: Built-in emoji pickers vary wildly across Windows, macOS, and Linux, and rarely include comprehensive math symbols or phonetic Indic typing.
* **Heavy Cloud Dependencies**: Many typing and translation tools send every keystroke or sentence to remote servers, failing completely when you are offline.
* **Bloated AI Runtimes**: Traditional neural translation setups often bundle 3–5 GB PyTorch stacks just to translate a paragraph locally.

**EG Lipi unifies all four workflows into a single, offline-first toolkit.** With a lightweight `ctranslate2` + `sentencepiece` translation runtime (~44 MB) and bundled Unicode 16.0 datasets, everything opens fast and runs locally on **Windows, macOS, and Linux**.

---

## ✨ Four Core Modules in One Window

### 1. Unicode 16.0 Emoji Picker (**100% Offline**)
* **Massive Coverage**: Browse **1,906** base emojis (**3,781** total with skin-tone variants) organized across 9 Unicode 16.0 categories, plus `Recent` and `All` views.
* **Instant Search**: Filter emojis immediately by descriptive name or Unicode codepoint (e.g. `U+XXXX`).
* **Smart Font Setup**: Automatically detects installed emoji fonts and helps install **Noto Color Emoji** per-user, via system package manager (`pkexec`), or from local `.ttf` / `.otf` / `.ttc` files.

### 2. Offline Phonetic Hindi Typing & Akshar Board (**100% Offline**)

<p align="center">
  <img src="../../assets/img/apps/eg-lipi-hindi-typing.png" alt="EG Lipi Offline Phonetic Hindi Typing and Akshar Board" />
</p>

* **Natural Phonetic Transliteration**: Type in everyday Roman script and convert seamlessly to Devanagari (for example, `namaste` → `नमस्ते`).
* **Ranked Word Suggestions**: Choose from ranked word candidates using number keys (`1..N`) or direct click overrides.
* **Interactive Hindi Akshar Board**: Click vowels, consonants, and matras directly when fine-tuning spelling or learning Devanagari characters.

### 3. Math & Special Characters (**100% Offline**)

<p align="center">
  <img src="../../assets/img/apps/eg-lipi-math-symbols.png" alt="EG Lipi Math and Special Characters Palette" />
</p>

* **929 Curated Non-Alphabet Symbols**: Organized across dedicated categories including `Math & Logic`, `Arrows`, `Currency & Units`, `Punctuation`, `Shapes & UI`, and `Box & Blocks`.
* **1-Click Copy & History**: Click any symbol to copy it straight to your clipboard without hunting for Alt-codes or LaTeX workarounds.

### 4. Offline Neural Translator
* **Lightweight Engine**: Uses on-demand Argos `.argosmodel` language packs powered by `ctranslate2` and `sentencepiece` (~44 MB runtime vs ~3–5 GB full PyTorch stacks).
* **Direct & Pivot Translation**: Supports both direct language pairs and 2-hop English pivot translation.
* **Download Once, Translate Offline**: Internet access is only needed to fetch optional language packs; all translation inference runs **100% offline** on your machine.

---

## ⚙️ Everyday Ergonomics & Portability

* **Dark Slate Theme & Font Scaling**: Clean dark UI with bounded font scaling (`10–28px`) for comfortable viewing on any display.
* **Optional System Tray Mode**: Keep EG Lipi tucked in your system tray (stays running on window close until explicitly exited via right-click) for instant access anytime.
* **Local Rotating Copy History**: 1–50 MB FIFO rotating copy history stored locally in `settings.json` and `history.jsonl`.
* **Three Storage Modes**:
  1. **Portable Folder Mode** (`--portable`, `EG_LIPI_PORTABLE=1`, or a `.portable` marker beside the executable) — stores recent history and downloaded language packs inside `./data/`.
  2. **Custom Directory** (`EG_LIPI_DATA_DIR=/path/to/dir`) — stores writable data in any folder you specify.
  3. **Standard OS Mode** — uses your operating system's native application data directory when running normally.

---

## 📦 Editions & Cross-Platform Distribution

EG Lipi is cross-platform (**Windows, macOS, and Linux**) and ships in two bundle editions so you only download what you need:

* **Standard Edition**: Includes the offline neural translation runtime (`ctranslate2` + `sentencepiece`).
* **Lite Edition**: Smaller footprint without the translation runtime, ideal if you primarily need emojis, math symbols, and offline Hindi typing.

Both editions are available as **Native Setups** (Windows `.exe` installer, Debian/Ubuntu `.deb`, macOS `.dmg`) and **Zero-Install Portable Archives** (`.zip` / `.tar.gz` pre-configured with `.portable` for USB drives).

---

## 🔒 100% Open-Source & Local-First Privacy

* **Zero Telemetry**: Core emoji, symbol, and Hindi typing modules operate completely offline with zero network calls.
* **Transparent Storage**: All settings, copy history, and downloaded `.argosmodel` packs stay strictly on your local disk or portable drive.
* **Apache License 2.0**: Every line of source code is open-source, auditable, and covered by automated unit, security, and UI tests.

---

## 🚀 Get Started with EG Lipi

Download native installers or zero-install portable builds, browse the architecture docs, or run EG Lipi directly from source on GitHub:

👉 **[Download EG Lipi Releases on GitHub](https://github.com/EG1DOTIN/eg-lipi/releases)**  
👉 **[Explore Source Code & Documentation](https://github.com/EG1DOTIN/eg-lipi)**  
👉 **[Read the Security, Privacy & Portability Guide](https://github.com/EG1DOTIN/eg-lipi/blob/main/docs/security-and-privacy.md)**
