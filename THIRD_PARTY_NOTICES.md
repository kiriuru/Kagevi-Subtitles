# Third-party notices

Kagevi Subtitles (the application). Copyright © 2027 Kiriuru. All rights reserved. See [LICENSE](./LICENSE).

This document lists redistributed or lazy-downloaded third-party components that require attribution or have their own license terms. Optional TinyASR language packs are downloaded into `user-data/modules/local-asr/` when the user installs them in the Local ASR module; the Global Captions module reuses the same installed language-pack folders with its own on-demand native inference session.

---

## Telegram TinyASR native language packs (Apache-2.0)

Local ASR and Global Captions use **Telegram TinyASR** native TZF language packs via the vendored pure-Rust `tinyasr` engine (no ONNX Runtime, no CUDA).

- Upstream native runtime: [`dkaraush/tinyasr`](https://github.com/dkaraush/tinyasr), pure-Rust crate **Apache-2.0**, vendored under `third_party/tinyasr` at commit `82df8aaa266baacd80f54f80459028dd24e55b31`
- Native language packs and helper graphs: [`TelegramMessenger/TinyASR`](https://huggingface.co/TelegramMessenger/TinyASR) - **Apache-2.0** (`models/*.tzf.gz`, `silero_vad.onnx.gz` and optional helper files)
- **License:** Apache-2.0

The TinyASR weights are not bundled with Kagevi Subtitles; they are downloaded on demand by the user in the Local ASR module. Review the applicable license (Apache-2.0) before redistributing the weights.

---

## Silero VAD (MIT)

Voice-activity detection graph (`silero_vad.onnx.gz`) shipped inside each TinyASR native language pack and parsed by the vendored `tinyasr` crate.

- Project: https://github.com/snakers4/silero-vad
- **License:** MIT © 2020-present Silero Team

---

## Sonic / libsonic (Apache-2.0)

Pitch-preserving tempo for TTS playback (`crates/voicesub-audio/sonic/`, based on Bill Cox's Sonic library).

- Upstream: https://github.com/waywardgeek/sonic
- **License:** Apache License 2.0

---

## rosc (MIT)

OSC encode/decode for the VRChat Chatbox module (`voicesub-vrchat`).

- Crate: https://crates.io/crates/rosc
- Repository: https://github.com/klingt/rosc
- **License:** MIT

---

## Platform & UI stack (summary)

These are linked or bundled as part of the desktop app; full crate/npm notices are available from their upstream repositories:

| Component | Role | Typical license |
| --- | --- | --- |
| [Tauri](https://tauri.app/) | Desktop shell / WebView2 host | Apache-2.0 OR MIT |
| [Svelte](https://svelte.dev/) | Dashboard, worker, TTS, Twitch, Local ASR, Global Captions, VRChat, SteamVR HUD UI | MIT |
| [cpal](https://github.com/RustAudio/cpal) / [rodio](https://github.com/RustAudio/rodio) | Audio capture & playback | Apache-2.0 / MIT OR Apache-2.0 |
| Google Chrome | System dependency for Web Speech worker only (not redistributed) | Google Chrome Terms of Service |
| Microsoft Edge WebView2 | Runtime for the Tauri UI | Microsoft software license terms |

Translation providers (DeepL, Google, Azure, Baidu, Youdao, Tencent, Caiyun, LibreTranslate, OpenAI-compatible endpoints, experimental web translators, etc.) are remote services. Their use is subject to each provider's terms and any API keys you configure locally; Kagevi Subtitles does not redistribute those services.

---

## How notices appear in the product

- This file in the GitHub repository (and release sources)
- About / Credits dialog → third-party summary + link
- Presentation site -> Licenses section

For the Kagevi Subtitles license, see [LICENSE](./LICENSE).
