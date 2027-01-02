# <img src="./Images/Kagevi_icon.png" alt="" width="72" height="72" valign="middle"> Kagevi Subtitles

**Live translated subtitles for streamers - local-hosted (local-first), privacy-first, OBS-ready.**

[![Version](https://img.shields.io/badge/version-0.8.0-blue.svg)](https://kiriuru.github.io/Kagevi-Subtitles/changelog.html)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-lightgrey.svg)](#system-requirements)
[![License](https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey.svg)](./LICENSE)
[![Changelog](https://img.shields.io/badge/changelog-Keep%20a%20Changelog-E05735.svg)](https://kiriuru.github.io/Kagevi-Subtitles/changelog.html)
[![Support](https://img.shields.io/badge/Support-Boosty-ff6b35.svg)](https://boosty.to/kiriuru)

<p align="center">
  <a href="https://kiriuru.github.io/Kagevi-Subtitles/">Website</a> ·
  <a href="./README.md">English</a> ·
  <a href="./README.de.md">Deutsch</a> ·
  <a href="./README.ru.md">Русский</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.zh.md">中文</a> ·
  <a href="https://kiriuru.github.io/Kagevi-Subtitles/wiki.html">Wiki</a> ·
  <a href="https://kiriuru.github.io/Kagevi-Subtitles/changelog.html">Changelog</a>
</p>

Kagevi Subtitles is a Windows desktop app that turns speech into real-time subtitles with optional translation. Recognition runs through **Google Chrome Web Speech**, optional offline **Local ASR** (native TinyASR language packs, pure Rust), or the **Global Captions** module for system output, application and input-device audio. The app runtime, embedded HTTP server and data stay on your PC — default bind `127.0.0.1:8765`, no Kagevi cloud backend, no accounts, no telemetry service. That makes it **local-hosted (local-first)**, not offline-only by default: see [Local-hosted vs offline-capable](#local-hosted-vs-offline-capable).

First Kagevi Subtitles release: **`0.5.0`**. Current line: **`0.8.0`**.

<p align="center">
  <img src="./Images/kagevi_live.png" alt="Kagevi Subtitles Live tab" width="860">
  <br>
  <em>Live — Start/Stop, recognition status, transcript, and subtitle preview</em>
</p>

## Table of contents

- [Features](#features)
- [Local-hosted vs offline-capable](#local-hosted-vs-offline-capable)
- [Screenshots](#screenshots)
- [System requirements](#system-requirements)
- [Quick start](#quick-start)
- [Data paths](#data-paths)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## Features

| Area | What you get |
| --- | --- |
| **Speech** | Google Chrome Web Speech worker, or offline Local ASR (native TinyASR language packs, pure Rust) |
| **Text format** | Hidden / disabled in this build (pipeline kept off) |
| **Translation** | 17 providers (incl. Baidu / Youdao / Tencent / Caiyun), up to **4** translation lines (source is separate). Optional **realtime** translation for classic MT (off by default). Three need **no API key**: Google Web, Free Web Translate, and Bing Translator |
| **OBS** | Browser Source overlay (**Subtitle scrolling** + speed) + optional Closed Captions via OBS WebSocket (mainly for Twitch) |
| **Style** | Animated subtitle presets, per-slot styling; UI theme gallery with hover preview |
| **TTS** | Sonic tempo-preserving playback; subtitle speech (enable-without-window; needs Live Start); saved `native` configs keep working but are hidden in the picker |
| **Twitch** | IRC (Broadcaster auto-joins streamer chat; extra channels optional, chat-only, up to 5 JOIN), EventSub alerts on the streamer channel (follow / sub / raid / cheer / channel-point rewards), filters, optional chat + event TTS independent of subtitle TTS |
| **Local ASR** | Native TinyASR language packs at `/local-asr` (38 packs, 94 language tags, pure Rust, no ONNX Runtime/CUDA); searchable model-card pack picker with explicit Install buttons, installed markers and a collapsible installed-pack list (Select/Delete); live streaming/full-context `Session` with built-in Silero VAD/EOU and word-stability filtering; native latency presets; Live mode `native_tinyasr` when the selected pack is installed |
| **VRChat** | Chatbox OSC output (`/vrchat`) — finals to VRChat social chatbox (144 chars) |
| **SteamVR HUD** | OpenVR overlay (/vr-overlay) — wearer-only subtitles in PCVR; separate from OBS and VRChat |
| **Global Captions** | Speech recognition from system output / app / input device (`/system-audio`) with its own floating HUD (display-only subtitle trim, default 450 chars) and its own local model copy; same soft-commit phrase glue as Local ASR; optional translation up to 2 lines with provider settings inherited from the main app |
| **Ops** | Diagnostics ZIP; factory reset and profiles (dashboard + TTS / Twitch / Local ASR / Global Captions / VRChat / SteamVR HUD); UI locales en / de / ru / ja / ko / zh |

Compact is a phone-style layout for a narrow window or a secondary monitor. Its pinned runtime bar is a one-line phase summary — **Details** opens the full ASR / WebSocket / Worker / OBS CC status.

Window position and size are remembered per window - dashboard, Web Speech worker (full and compact separately), TTS, Twitch, Local ASR, Global Captions (settings and HUD), VRChat, and SteamVR HUD. Tauri windows also keep their maximized state. Move a window once; the next launch restores it (or centers it if the old monitor is gone).

## Local-hosted vs offline-capable

- **Local-hosted (local-first):** the app runtime, embedded HTTP server, data storage and control stay on your PC; default bind `127.0.0.1:8765`; there is no Kagevi cloud backend, account, or telemetry service.
- **Offline-capable:** only functions that actually run without internet. The optional **Local ASR** module (native TinyASR language packs, after the one-time pack download) and WinRT system TTS voices (`tts_provider = winrt`) run fully offline. Default **Browser ASR** uses Chrome Web Speech (typically network-backed), most translation providers and gTTS call external HTTP APIs, and local OpenAI-compatible endpoints (Ollama / LM Studio) are fully local only if you run them.
- In short: Kagevi is **local-hosted out of the box**, but **not offline-capable by default for every core function**.

## Screenshots

<details>
<summary><strong>Show screenshots</strong></summary>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./Images/kagevi_translation.png" alt="Translation tab" width="420"><br>
      <strong>Translation</strong><br>
      <sub>Providers, cache, and up to 4 translation lines</sub>
    </td>
    <td align="center" width="50%">
      <img src="./Images/kagevi_subtitles.png" alt="Subtitles tab" width="420"><br>
      <strong>Subtitles</strong><br>
      <sub>Overlay preset, visibility, order, and TTL</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_style_1.png" alt="Subtitle Style tab" width="420"><br>
      <strong>Subtitle Style</strong><br>
      <sub>Fonts, colors, effects, and per-slot styles</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_obs_1.png" alt="OBS tab" width="420"><br>
      <strong>OBS</strong><br>
      <sub>Overlay URL and Closed Captions (Twitch)</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_modules_main.png" alt="Modules tab" width="420"><br>
      <strong>Modules</strong><br>
      <sub>Open sidecar TTS, Twitch, Local ASR, Global Captions, VRChat, and SteamVR HUD windows</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_settings.png" alt="Settings" width="420"><br>
      <strong>Settings</strong><br>
      <sub>Layout, dispatcher, fonts, Advanced Web Speech</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_localASR_1.png" alt="Local ASR module" width="420"><br>
      <strong>Local ASR</strong><br>
      <sub>Offline native TinyASR language packs (pure Rust)</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tts_1.png" alt="TTS module" width="420"><br>
      <strong>TTS</strong><br>
      <sub>Subtitle speech and playback</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_UI_theme.png" alt="UI Theme tab" width="420"><br>
      <strong>UI Theme</strong><br>
      <sub>Preset gallery with hover preview; dark/light and accent palette</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_compact_UI.png" alt="Compact layout" width="420"><br>
      <strong>Compact layout</strong><br>
      <sub>Phone-style window for a second monitor</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_1.png" alt="Twitch module" width="420"><br>
      <strong>Twitch</strong><br>
      <sub>IRC chat log, connection, and optional chat TTS</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_2.png" alt="Twitch filters" width="420"><br>
      <strong>Twitch filters</strong><br>
      <sub>Emotes, language, speak template, nick replacements</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_voice_remaps.png" alt="Twitch voice remaps" width="420"><br>
      <strong>Twitch voice remaps</strong><br>
      <sub>Per-language engine and voice for chat TTS</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_localASR_setup.png" alt="Local ASR packs" width="420"><br>
      <strong>Local ASR packs</strong><br>
      <sub>Searchable model cards, installed TinyASR packs and downloads</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_system_audio_1.png" alt="Global Captions module" width="420"><br>
      <strong>Global Captions</strong><br>
      <sub>System output, app, and input-device recognition with its own floating HUD</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_system_audio_2.png" alt="Global Captions HUD settings" width="420"><br>
      <strong>Global Captions HUD</strong><br>
      <sub>Floating text HUD: visibility, width, display trim, opacity, style preset</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_vrchat_1.png" alt="VRChat module" width="420"><br>
      <strong>VRChat</strong><br>
      <sub>OSC Chatbox output for social captions in VR</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_vrchat_2.png" alt="VRChat what to send" width="420"><br>
      <strong>VRChat templates</strong><br>
      <sub>Content template, mute/AFK pause, Chatbox limits</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_steamVR_1.png" alt="SteamVR HUD module" width="420"><br>
      <strong>SteamVR HUD</strong><br>
      <sub>Wearer-only OpenVR overlay in PCVR</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_steamVR_2.png" alt="SteamVR HUD placement" width="420"><br>
      <strong>SteamVR placement</strong><br>
      <sub>Calibration, offsets, and what to show</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_steamVR_3.png" alt="SteamVR HUD display" width="420"><br>
      <strong>SteamVR display</strong><br>
      <sub>Canvas presets, fonts, submit interval</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_steamVR_4.png" alt="SteamVR Twitch panel" width="420"><br>
      <strong>SteamVR Twitch panel</strong><br>
      <sub>Optional chat overlay in OpenVR</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_word_replace.png" alt="Word Replace tab" width="420"><br>
      <strong>Word Replace</strong><br>
      <sub>Fix ASR mistakes before translation and overlay</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tools_data.png" alt="Tools and Data tab" width="420"><br>
      <strong>Tools &amp; Data</strong><br>
      <sub>Profiles, diagnostics ZIP, runtime status</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_help.png" alt="Help tab" width="420"><br>
      <strong>Help</strong><br>
      <sub>In-app guide and quick-start checklist</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_webWorker_compact.png" alt="Compact Web Speech worker" width="420"><br>
      <strong>Compact worker</strong><br>
      <sub>Chrome <code>/google-asr-compact</code> --app window</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="./Images/kagevi_webWorker.png" alt="Web Speech worker" width="640"><br>
      <strong>Web Speech worker</strong><br>
      <sub>Chrome <code>/google-asr</code> window — keep visible while listening</sub>
    </td>
  </tr>
</table>

</details>

Slot overrides, OBS Closed Captions extras, provider API keys, Local ASR language packs/presets, SteamVR HUD placement, and Twitch chat filters: [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html).

## System requirements

- Windows 10 or 11 (x64)
- **Microsoft Edge WebView2 Runtime** (usually preinstalled on Windows 11; the NSIS installer can bootstrap it on Windows 10)
- **Google Chrome** — only for the Web Speech worker (not needed for Local ASR alone)
- Microphone access
- Internet - needed for default Web Speech recognition (Chrome), most translation providers, gTTS, and the one-time Local ASR pack download; Local ASR (after its pack is downloaded) and WinRT system TTS (`tts_provider = winrt`) are the offline-capable paths

No Python, Node.js, ONNX Runtime, or CUDA is needed for Local ASR: only the selected native TinyASR language pack is downloaded (~31–40 MB).

## Quick start

1. Install from `Kagevi Subtitles_0.8.0_x64-setup.exe` (or the latest build in your release folder).
2. Launch **Kagevi Subtitles.exe** — the dashboard opens at `http://127.0.0.1:8765/`.
3. In OBS, add a **Browser Source** → `http://127.0.0.1:8765/overlay`.
4. Configure translation and subtitle style if needed, then click **Start**.
5. Choose recognition:
   - **Web Speech** — don't minimize the Chrome worker (it can sit behind other apps; mic permission is granted there). Optional compact worker: `/google-asr-compact`.
   - **Local ASR** — **Modules → Local ASR**, pick your language (the pack downloads on click if missing), select Local ASR on Live, then Start.
6. Optional **VRChat Chatbox** — **Modules → VRChat** → OSC on in VRChat → **Test connection** / **Send test** → **Enable output** → **Start** on Live → close the window.
7. Optional **PCVR HUD** — **Modules → SteamVR HUD** → **Start SteamVR** (hero card) → configure placement and **What to show** → **Enable subtitle overlay** and/or **Enable chat overlay** → **Start** on Live (captions only) → close the module window. Quest standalone cannot show this HUD.
8. Optional **Twitch chat** — **Modules → Twitch** → **Get broadcaster token** (redirect via `/tts`) → **Connect** (auto-joins the streamer's chat). Extra channels and a bot account are optional. Enable **Speak chat** / **Speak channel events** if you want TTS (independent of subtitle TTS; no Live **Start** required for IRC). Click **Get broadcaster token** again if an older token lacks `chat:read`.
9. Optional **Global Captions** — install/select a TinyASR pack in **Modules → Local ASR**, open **Modules → Global Captions**, pick source, pack/language (installed packs only, or inherit Local ASR) and optional translation (up to 2 lines), then **Start** in the module. The floating HUD shows text only; closing the window keeps it running.

A status bar (ASR / WebSocket / Worker / OBS CC + Start/Stop) stays pinned on every tab. The standard layout shows the full version on Live and a compact strip elsewhere; compact layout always uses the one-line summary, with full connection statuses in **Details**.

Step-by-step UI guide: [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html)

## Data paths

| Path | Contents |
| --- | --- |
| `user-data/config.toml` | Main settings (`config_version = 9`; secrets stored as `secret-ref:v1:<id>` references) |
| `user-data/secrets.vault`, `user-data/profiles/secrets.vault`, `user-data/modules/twitch/secrets.vault` | DPAPI-encrypted secret vaults (API keys, OBS password, profile secrets, Twitch OAuth tokens) |
| `user-data/profiles/` | Named profiles |
| `user-data/modules/tts/` | TTS settings |
| `user-data/modules/twitch/` | Twitch IRC / chat TTS settings |
| `user-data/modules/local-asr/` | Local ASR config and native TinyASR language packs |
| `user-data/modules/vrchat/` | VRChat Chatbox OSC settings |
| `user-data/modules/vr-overlay/` | SteamVR HUD overlay settings |
| `user-data/modules/system-audio/` | Global Captions settings and own translation cache |
| `user-data/window-state.json` | Remembered window position/size (dashboard, module windows, Global Captions settings and HUD) |
| `user-data/translation-cache/` | Translation cache |
| `logs/` | `core.log`, `runtime-events.log`, `session-latest.jsonl` |
| `bin/fonts/` | Subtitle fonts |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No subtitles | **Start** pressed; Chrome worker not minimized (Web Speech) **or** Local ASR ready + mic selected |
| Source text, no translation | Translation on; at least one line active; provider credentials |
| Empty OBS | URL must be `/overlay`; app running + **Start** on Live. If OBS was open *before* the app, **right-click Browser Source → Refresh** once (OBS does not reload a failed page by itself). After that, Start/Stop/restart auto-reconnect |
| Text clipped in OBS | Subtitles tab: **Subtitle scrolling** (on by default) plus **Scroll speed**; reload the Browser Source after *app updates* that change overlay JS/CSS |
| Google Web / keyless MT 429 | Wait, fewer translation lines, or change the interval in Settings; Free Web Translate and Bing are separate buckets |
| Text stuck after app close | Overlay clears via `/live` probe + idle replay on reconnect; update build if an old Browser Source still keeps the last frame |
| Port in use | Free `8765` or change bind (dev builds) |
| Local ASR missing on Live | Modules → Local ASR: install/select the language pack until `ready` |
| Browser ASR diagnostic counters missing | Enable **Tools & Data → Enable full diagnostic logging** or **Enable detailed runtime metrics**, then Save; the extended counters are omitted while both are off |
| SteamVR HUD not visible | PCVR only; press **Start SteamVR** in the module hero card; **Enable subtitle overlay** and/or **Enable chat overlay** + **Start** on Live (captions); SteamVR running |
| SteamVR restarts after manual exit | Update build — HUD must not call `VR_Init` until you start SteamVR again from the module |
| Global Captions no text / HUD not visible | Local ASR `ready` + a TinyASR pack installed; pick a source and run **Probe**; press **Start** in the module; in HUD tab enable **Visible** / **Always on top** and turn off **Click-through**; an empty placeholder before the first phrase is normal |

Full guide: [Wiki → Troubleshooting](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html).

## Documentation

- [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html) — user guide (EN/RU on the site)
- [Changelog](https://kiriuru.github.io/Kagevi-Subtitles/changelog.html) — release notes (EN/RU on the site)
- Source markdown in-repo: [`docs/WIKI.*.md`](./docs/WIKI.en.md), [`docs/CHANGELOG*.md`](./docs/CHANGELOG.en.md)

## Contributing

Pull requests are welcome. For larger changes, open an issue first.

**Contributor guide:** [CONTRIBUTING.md](./CONTRIBUTING.md) — step-by-step PR checklists for adding a translation provider or subtitle font, i18n workflow, and tests.

Also: [Code of Conduct](./CODE_OF_CONDUCT.md) · [Security policy](./SECURITY.md) · [Support](./SUPPORT.md)

```powershell
cargo test --workspace
npm run build
npm run test:frontend
```

<details>
<summary><strong>Developers — stack and build</strong></summary>

### Stack

| Layer | Tech |
| --- | --- |
| Core | Rust workspace (`crates/voicesub-*`) + Axum HTTP/WS |
| Shell | Tauri 2 → `Kagevi Subtitles.exe` (NSIS) |
| Dashboard | Svelte 5 + Vite → `bin/dashboard/` |
| Worker | Svelte 5 → `bin/worker/` |
| Overlay | Vanilla HTML/JS → `bin/overlay/` |
| TTS | Svelte + Rust service + embedded `google_tts_fetch.exe` runtime |
| Twitch | Svelte + `voicesub-twitch` (optional chat TTS via shared sidecar) |
| Local ASR | Svelte + `voicesub-asr-local` + vendored pure-Rust `tinyasr` (lazy language packs) |
| VRChat / SteamVR HUD | Svelte module UIs + Rust output crates (`voicesub-vrchat`, `voicesub-vr-overlay`) |
| Global Captions | Svelte module UI + `voicesub-system-audio` (WASAPI loopback, own ASR/translation engine, floating HUD) |

Node.js is **build-time only** — not shipped in the installer.

### Build from source

```powershell
npm install
npm run build          # dashboard + worker + TTS + Twitch + Local ASR + Global Captions + VRChat + SteamVR HUD
npm run i18n:export    # scripts/i18n-source → locale JSON
npm run i18n:bundle    # overlay locales bundle
cargo test --workspace
build-release-msi.bat  # → NSIS setup.exe in release_root
```

Tauri `beforeBuildCommand`: `npm run build && npm run scrub:shipped-bin`. Bundled resources: `bin/dashboard`, `overlay`, `worker`, `tts`, `twitch`, `local-asr`, `vrchat`, `vr-overlay`, `system-audio`, plus allowlisted copies `bin/.bundle-fonts/` → `bin/fonts` (top-level faces + licenses) and `bin/.bundle-modules/` → `bin/modules` (`module.toml` + platform binaries — not TTS Python/build scripts or unpacked font family trees).

### Key crates

`voicesub-runtime` · `voicesub-subtitle` · `voicesub-translation` · `voicesub-browser` · `voicesub-ws` · `voicesub-tts` · `voicesub-twitch` · `voicesub-asr-local` · `voicesub-system-audio` · `voicesub-vrchat` · `voicesub-vr-overlay` · `voicesub-partial-emit` · `voicesub-obs`

`src-tauri/` is a thin IPC shell — no domain logic.

Version source: `voicesub-types::PROJECT_VERSION` in `crates/voicesub-types/src/version.rs` — bump there, then `npm run version:sync` (also from `npm run build`).


</details>

## License

Copyright © 2027 Kiriuru. All rights reserved. See the **[Kagevi Subtitles License](./LICENSE)** for terms of use.

You may use the app **free of charge** as an end-user tool, including on a stream or channel that is monetized (ads, subscriptions, donations). **Selling the app, redistributing it, or otherwise commercializing the software** (paid builds, paid features, SaaS, bundled paid products, and similar) is not allowed.

**Trademarks:** “Kagevi”, “Kagevi Subtitles”, and the project logos/icons are marks of Kiriuru. This license covers copyright in the software — it does **not** grant rights to those names or branding. See the Trademarks section in [LICENSE](./LICENSE).

Third-party model weights and runtimes (Telegram TinyASR native packs — **Apache-2.0**, Silero VAD — **MIT**, Sonic/libsonic — **Apache-2.0**, and others) keep their own licenses — see [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
