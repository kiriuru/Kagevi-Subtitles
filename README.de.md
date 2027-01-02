# <img src="./Images/Kagevi_icon.png" alt="" width="72" height="72" valign="middle"> Kagevi Subtitles

**Live übersetzte Untertitel für Streamer — local-hosted (local-first), privacy-first, OBS-bereit.**

[![Version](https://img.shields.io/badge/version-0.8.0-blue.svg)](https://kiriuru.github.io/Kagevi-Subtitles/changelog.html)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-lightgrey.svg)](#systemanforderungen)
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

Kagevi Subtitles ist eine Windows-Desktop-App, die Sprache in Echtzeit-Untertitel mit optionaler Übersetzung umwandelt. Die Erkennung läuft über **Google Chrome Web Speech**, optionales Offline-**Local ASR** (native TinyASR-Sprachpakete, pure Rust) oder das **Global Captions**-Modul für Systemausgabe, Apps und Eingabegeräte. App-Laufzeit, eingebetteter HTTP-Server und Daten bleiben auf Ihrem PC — Standard-Bind `127.0.0.1:8765`, kein Kagevi-Cloud-Backend, keine Konten, kein Telemetrie-Dienst. Das macht Kagevi **local-hosted (local-first)**, aber standardmäßig nicht nur offline: siehe [Local-hosted vs. offline-capable](#local-hosted-vs-offline-capable).

Erste Kagevi-Subtitles-Version: **`0.5.0`**. Aktuelle Linie: **`0.8.0`**.

<p align="center">
  <img src="./Images/kagevi_live.png" alt="Kagevi Subtitles Live-Tab" width="860">
  <br>
  <em>Live — Start/Stop, Erkennungsstatus, Transkript und Untertitel-Vorschau</em>
</p>

## Inhaltsverzeichnis

- [Funktionen](#funktionen)
- [Local-hosted vs. offline-capable](#local-hosted-vs-offline-capable)
- [Screenshots](#screenshots)
- [Systemanforderungen](#systemanforderungen)
- [Schnellstart](#schnellstart)
- [Datenpfade](#datenpfade)
- [Fehlerbehebung](#fehlerbehebung)
- [Dokumentation](#dokumentation)
- [Mitwirken](#mitwirken)
- [Lizenz](#lizenz)

## Funktionen

| Bereich | Was Sie bekommen |
| --- | --- |
| **Sprache** | Google Chrome Web Speech Worker oder Offline Local ASR (native TinyASR-Sprachpakete, pure Rust) |
| **Textformat** | In diesem Build ausgeblendet / deaktiviert (Pipeline bleibt aus) |
| **Übersetzung** | 17 Anbieter (inkl. Baidu / Youdao / Tencent / Caiyun), bis zu **4** Übersetzungszeilen (Quelle separat). Optionale **Realtime**-Übersetzung für klassisches MT (standardmäßig aus). Drei ohne **API-Key**: Google Web, Free Web Translate und Bing Translator |
| **OBS** | Browser-Source-Overlay (**Untertitel-Scrollen** + Geschwindigkeit) + optionale Closed Captions über OBS WebSocket (vor allem für Twitch) |
| **Stil** | Animierte Untertitel-Presets, Stile pro Slot; UI-Themen-Galerie mit Hover-Vorschau |
| **TTS** | Tonhöhenerhaltende Sonic-Wiedergabe; Untertitel-Sprache (ohne Fenster aktivierbar; braucht Live Start); gespeicherte `native`-Konfigs funktionieren weiter, sind aber in der Auswahl ausgeblendet |
| **Twitch** | IRC (Broadcaster tritt dem Streamer-Chat automatisch bei; Extra-Kanäle optional, nur Chat, bis 5 JOIN), EventSub-Alerts auf dem Streamer-Kanal (Follow / Sub / Raid / Cheer / Channel-Point-Rewards), Filter, optionales Chat- + Event-TTS unabhängig vom Untertitel-TTS |
| **Local ASR** | Native TinyASR-Sprachpakete unter `/local-asr` (38 Pakete, 94 Sprach-Tags, pure Rust, kein ONNX Runtime/CUDA); schneller sprachbasierter Paket-Wähler mit Installationsstatus und Download per Klick; Live-Streaming-/Full-Context-`Session` mit eingebautem Silero VAD/EOU und Word-Stability-Filter; native Latenz-Presets; Live-Modus `native_tinyasr`, wenn das gewählte Paket installiert ist |
| **VRChat** | Chatbox-OSC-Ausgabe (`/vrchat`) — Finals in die VRChat Social Chatbox (144 Zeichen) |
| **SteamVR HUD** | OpenVR-Overlay (/vr-overlay) — Untertitel nur für den Träger in PCVR; getrennt von OBS und VRChat |
| **Global Captions** | Spracherkennung aus Systemausgabe / App / Eingabegerät (`/system-audio`) mit eigenem schwebendem HUD (reine Anzeige-Kürzung, Standard 450 Zeichen) und eigener lokaler Modellkopie; dieselbe Soft-Commit-Phrasenklebung wie Local ASR; optionale Übersetzung (bis zu 2 Zeilen, Provider-Einstellungen aus der Haupt-App) |
| **Ops** | Diagnostics-ZIP; Werksreset und Profile (Dashboard + TTS / Twitch / Local ASR / Global Captions / VRChat / SteamVR HUD); UI-Locales en / de / ru / ja / ko / zh |

Kompaktes Telefon-Layout für ein schmales Fenster oder einen Zweitmonitor. Die angepinnte Statusleiste ist dort eine einzeilige Phasenzusammenfassung; **Details** öffnet die vollständigen Statuswerte für ASR / WebSocket / Worker / OBS CC.

Position und Größe werden pro Fenster gemerkt — Dashboard, Web-Speech-Worker (voll und kompakt getrennt), TTS, Twitch, Local ASR, Global Captions (Einstellungen und HUD), VRChat und SteamVR HUD. Tauri-Fenster merken sich zusätzlich den maximierten Zustand. Fenster einmal verschieben; beim nächsten Start wird es wiederhergestellt (oder zentriert, wenn der alte Monitor fehlt).

## Local-hosted vs. offline-capable

- **Local-hosted (local-first):** App-Laufzeit, eingebetteter HTTP-Server, Datenspeicherung und Steuerung bleiben auf Ihrem PC; Standard-Bind `127.0.0.1:8765`; kein Kagevi-Cloud-Backend, keine Konten und kein Telemetrie-Dienst.
- **Offline-capable:** nur Funktionen, die tatsächlich ohne Internet laufen. Das optionale **Local ASR**-Modul (native TinyASR-Sprachpakete, nach dem einmaligen Paket-Download) und WinRT-System-TTS-Stimmen (`tts_provider = winrt`) laufen vollständig offline. **Browser ASR** (Standard) nutzt Chrome Web Speech (typischerweise netzwerkbasiert), die meisten Übersetzungsanbieter und gTTS rufen externe HTTP-APIs auf, und lokale OpenAI-kompatible Endpunkte (Ollama / LM Studio) sind nur dann vollständig lokal, wenn Sie sie selbst betreiben.
- Kurz: Kagevi ist **ab Werk local-hosted**, aber **standardmäßig nicht für jede Kernfunktion offline-capable**.

## Screenshots

<details>
<summary><strong>Screenshots anzeigen</strong></summary>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./Images/kagevi_translation.png" alt="Translation-Tab" width="420"><br>
      <strong>Übersetzung</strong><br>
      <sub>Anbieter, Cache und bis zu 4 Übersetzungszeilen</sub>
    </td>
    <td align="center" width="50%">
      <img src="./Images/kagevi_subtitles.png" alt="Subtitles-Tab" width="420"><br>
      <strong>Untertitel</strong><br>
      <sub>Overlay-Preset, Sichtbarkeit, Reihenfolge und TTL</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_style_1.png" alt="Subtitle Style-Tab" width="420"><br>
      <strong>Untertitel-Stil</strong><br>
      <sub>Schriftarten, Farben, Effekte und Slot-Stile</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_obs_1.png" alt="OBS-Tab" width="420"><br>
      <strong>OBS</strong><br>
      <sub>Overlay-URL und Closed Captions (Twitch)</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_modules_main.png" alt="Modules-Tab" width="420"><br>
      <strong>Module</strong><br>
      <sub>Sidecar-Fenster TTS, Twitch, Local ASR, Global Captions, VRChat und SteamVR HUD öffnen</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_settings.png" alt="Settings" width="420"><br>
      <strong>Einstellungen</strong><br>
      <sub>Layout, Dispatcher, Schriftarten, Advanced Web Speech</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_localASR_1.png" alt="Local ASR-Modul" width="420"><br>
      <strong>Local ASR</strong><br>
      <sub>Offline native TinyASR-Sprachpakete (pure Rust)</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tts_1.png" alt="TTS-Modul" width="420"><br>
      <strong>TTS</strong><br>
      <sub>Untertitel-Sprache und Wiedergabe</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_UI_theme.png" alt="UI Theme-Tab" width="420"><br>
      <strong>UI-Thema</strong><br>
      <sub>Preset-Galerie mit Hover-Vorschau; Dunkel/Hell und Akzentpalette</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_compact_UI.png" alt="Kompaktes Layout" width="420"><br>
      <strong>Kompaktes Layout</strong><br>
      <sub>Telefon-Fenster für einen Zweitmonitor</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_1.png" alt="Twitch-Modul" width="420"><br>
      <strong>Twitch</strong><br>
      <sub>IRC-Chat-Log, Verbindung und optionales Chat-TTS</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_2.png" alt="Twitch-Filter" width="420"><br>
      <strong>Twitch-Filter</strong><br>
      <sub>Emotes, Sprache, Speak-Vorlage, Nick-Ersetzungen</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_voice_remaps.png" alt="Twitch-Stimm-Remaps" width="420"><br>
      <strong>Twitch-Stimm-Remaps</strong><br>
      <sub>Engine und Stimme pro Sprache für Chat-TTS</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_localASR_setup.png" alt="Local ASR-Pakete" width="420"><br>
      <strong>Local ASR-Pakete</strong><br>
      <sub>Schneller Sprachwähler, installierte TinyASR-Pakete und Downloads</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_system_audio_1.png" alt="Global Captions-Modul" width="420"><br>
      <strong>Global Captions</strong><br>
      <sub>Erkennung von Systemausgabe, Apps und Eingabegeräten mit eigenem schwebenden HUD</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_system_audio_2.png" alt="Global Captions HUD-Einstellungen" width="420"><br>
      <strong>Global Captions HUD</strong><br>
      <sub>Schwebendes Text-HUD: Sichtbarkeit, Breite, Anzeige-Trimmung, Deckkraft, Stil-Preset</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_vrchat_1.png" alt="VRChat-Modul" width="420"><br>
      <strong>VRChat</strong><br>
      <sub>OSC-Chatbox-Ausgabe für soziale Untertitel in VR</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_vrchat_2.png" alt="VRChat-Vorlagen" width="420"><br>
      <strong>VRChat-Vorlagen</strong><br>
      <sub>Inhaltstemplate, Mute/AFK-Pause, Chatbox-Limits</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_steamVR_1.png" alt="SteamVR HUD-Modul" width="420"><br>
      <strong>SteamVR HUD</strong><br>
      <sub>OpenVR-Overlay nur für den Träger in PCVR</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_steamVR_2.png" alt="SteamVR-Platzierung" width="420"><br>
      <strong>SteamVR-Platzierung</strong><br>
      <sub>Kalibrierung, Offsets und Anzeigeinhalt</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_steamVR_3.png" alt="SteamVR-Display" width="420"><br>
      <strong>SteamVR-Display</strong><br>
      <sub>Canvas-Presets, Schriften, Submit-Intervall</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_steamVR_4.png" alt="SteamVR-Twitch-Panel" width="420"><br>
      <strong>SteamVR-Twitch-Panel</strong><br>
      <sub>Optionales Chat-Overlay in OpenVR</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_word_replace.png" alt="Word Replace-Tab" width="420"><br>
      <strong>Wortersetzung</strong><br>
      <sub>ASR-Fehler vor Übersetzung und Overlay korrigieren</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tools_data.png" alt="Tools and Data-Tab" width="420"><br>
      <strong>Tools &amp; Daten</strong><br>
      <sub>Profile, Diagnostics-ZIP, Runtime-Status</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_help.png" alt="Help-Tab" width="420"><br>
      <strong>Hilfe</strong><br>
      <sub>In-App-Guide und Schnellstart-Checkliste</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_webWorker_compact.png" alt="Kompakter Web Speech Worker" width="420"><br>
      <strong>Kompakter Worker</strong><br>
      <sub>Chrome <code>/google-asr-compact</code> --app-Fenster</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="./Images/kagevi_webWorker.png" alt="Web Speech Worker" width="640"><br>
      <strong>Web Speech Worker</strong><br>
      <sub>Chrome <code>/google-asr</code>-Fenster — während des Hörens sichtbar lassen</sub>
    </td>
  </tr>
</table>

</details>

Slot-Overrides, OBS Closed Captions Extras, Anbieter-API-Keys, Local-ASR-Sprachpakete und -Presets, SteamVR-HUD-Platzierung und Twitch-Chat-Filter: [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html).

## Systemanforderungen

- Windows 10 oder 11 (x64)
- **Microsoft Edge WebView2 Runtime** (unter Windows 11 meist vorinstalliert; der NSIS-Installer kann es unter Windows 10 bootstrappen)
- **Google Chrome** — nur für den Web Speech Worker (nicht nötig bei nur Local ASR)
- Mikrofonzugriff
- Internet — erforderlich für die Standard-Web-Speech-Erkennung (Chrome), die meisten Übersetzungsanbieter, gTTS und den einmaligen Local-ASR-Paket-Download; offline-capable sind Local ASR (nach Paket-Download) und WinRT-System-TTS (`tts_provider = winrt`)

Kein Python, Node.js, ONNX Runtime oder CUDA ist für Local ASR nötig: nur das gewählte native TinyASR-Sprachpaket wird heruntergeladen (~31–40 MB).

## Schnellstart

1. Installieren aus `Kagevi Subtitles_0.8.0_x64-setup.exe` (oder dem neuesten Build in Ihrem Release-Ordner).
2. **Kagevi Subtitles.exe** starten — das Dashboard öffnet sich unter `http://127.0.0.1:8765/`.
3. In OBS eine **Browser Source** hinzufügen → `http://127.0.0.1:8765/overlay`.
4. Bei Bedarf Übersetzung und Untertitel-Stil konfigurieren, dann **Start**.
5. Erkennung wählen:
   - **Web Speech** — Chrome-Worker nicht minimieren (darf hinter anderen Apps liegen; Mikrofonberechtigung dort). Optional kompakter Worker: `/google-asr-compact`.
   - **Local ASR** — **Module → Local ASR**, Sprache wählen (das Paket wird bei Bedarf per Klick heruntergeladen), Local ASR auf Live wählen, dann Start.
6. Optional **VRChat Chatbox** — **Module → VRChat** → OSC in VRChat an → **Verbindung testen** / **Test senden** → **Ausgabe aktivieren** → **Start** auf Live → Fenster schließen.
7. Optional **PCVR HUD** — **Module → SteamVR HUD** → **SteamVR starten** (Hero-Karte) → Platzierung und **Was anzeigen** konfigurieren → **Untertitel-Overlay aktivieren** und/oder **Chat-Overlay aktivieren** → **Start** in Live (nur für Untertitel) → Modul-Fenster schließen. Quest standalone kann diesen HUD nicht anzeigen.
8. Optional **Twitch-Chat** — **Module → Twitch** → **Broadcaster-Token holen** (Redirect über `/tts`) → **Verbinden** (tritt dem Streamer-Chat automatisch bei). Extra-Kanäle und Bot-Konto optional. **Chat sprechen** / **Kanalereignisse sprechen** für TTS (unabhängig vom Untertitel-TTS; für IRC kein Live-**Start** nötig). Bei altem Token ohne `chat:read` erneut **Broadcaster-Token holen**.
9. Optional **Global Captions** — in **Module → Local ASR** ein TinyASR-Paket installieren/auswählen, **Module → Global Captions** öffnen, Quelle, Paket/Sprache (nur installierte Pakete oder Local ASR erben) und optionale Übersetzung (bis 2 Zeilen) wählen, dann **Start** im Modul. Das schwebende HUD zeigt nur Text; das Schließen des Fensters stoppt die Erkennung nicht.

Eine Statusleiste (ASR / WebSocket / Worker / OBS CC + Start/Stop) bleibt auf jedem Tab angepinnt. Im Standard-Layout ist sie auf Live vollständig und auf den übrigen Tabs kompakt; im kompakten Layout wird immer die einzeilige Zusammenfassung verwendet, vollständige Verbindungsstatus stehen unter **Details** zur Verfügung.

Schritt-für-Schritt-UI-Guide: [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html)

## Datenpfade

| Pfad | Inhalt |
| --- | --- |
| `user-data/config.toml` | Haupteinstellungen (`config_version = 9`; Geheimnisse als `secret-ref:v1:<id>`-Referenzen) |
| `user-data/secrets.vault`, `user-data/profiles/secrets.vault`, `user-data/modules/twitch/secrets.vault` | DPAPI-verschlüsselte Secret-Vaults (API-Keys, OBS-Passwort, Profil-Geheimnisse, Twitch-OAuth-Tokens) |
| `user-data/profiles/` | Benannte Profile |
| `user-data/modules/tts/` | TTS-Einstellungen |
| `user-data/modules/twitch/` | Twitch IRC / Chat-TTS-Einstellungen |
| `user-data/modules/local-asr/` | Local ASR-Konfiguration und native TinyASR-Sprachpakete |
| `user-data/modules/vrchat/` | VRChat Chatbox OSC-Einstellungen |
| `user-data/modules/vr-overlay/` | SteamVR HUD Overlay-Einstellungen |
| `user-data/modules/system-audio/` | System-Audio-Einstellungen und eigener Übersetzungs-Cache |
| `user-data/window-state.json` | Gemerkte Fensterposition/-größe (Dashboard, Modulfenster, System-Audio-Einstellungen und HUD) |
| `user-data/translation-cache/` | Übersetzungs-Cache |
| `logs/` | `core.log`, `runtime-events.log`, `session-latest.jsonl` |
| `bin/fonts/` | Untertitel-Schriftarten |

## Fehlerbehebung

| Symptom | Was prüfen |
| --- | --- |
| Keine Untertitel | **Start** gedrückt; Chrome-Worker nicht minimiert (Web Speech) **oder** Local ASR ready + Mikrofon gewählt |
| Quelltext, keine Übersetzung | Übersetzung an; mindestens eine Zeile aktiv; Anbieter-Credentials |
| Leeres OBS | URL muss `/overlay` sein; App läuft + **Start** auf Live. Wenn OBS *vor* der App offen war, einmal **Rechtsklick Browser Source → Refresh** (OBS lädt eine fehlgeschlagene Seite nicht selbst neu). Danach reconnecten Start/Stop/Neustart automatisch |
| Text in OBS abgeschnitten | Untertitel-Tab: **Untertitel-Scrollen** (standardmäßig an) plus **Scrollgeschwindigkeit**; Browser Source nach *App-Updates* neu laden, die Overlay-JS/CSS ändern |
| Google Web / keyless MT 429 | Warten, weniger Übersetzungszeilen oder Intervall in Einstellungen ändern; Free Web Translate und Bing sind getrennte Buckets |
| Text bleibt nach App-Schließung | Overlay löscht über `/live`-Probe + Idle-Replay beim Reconnect; Build aktualisieren, wenn eine alte Browser Source den letzten Frame behält |
| Port belegt | `8765` freigeben oder Bind ändern (Dev-Builds) |
| Local ASR fehlt auf Live | Module → Local ASR: Sprachpaket installieren/auswählen bis `ready` |
| Browser-ASR-Diagnosezähler fehlen | Aktivieren Sie unter **Tools & Daten** die vollständige Diagnoseprotokollierung oder detaillierte Laufzeitmetriken und speichern Sie; solange beide Optionen aus sind, werden die erweiterten Zähler nicht erfasst |
| SteamVR HUD nicht sichtbar | Nur PCVR; **SteamVR starten** in der Hero-Karte; **Untertitel-Overlay aktivieren** und/oder **Chat-Overlay aktivieren** + **Start** auf Live (Untertitel); SteamVR läuft |
| SteamVR startet nach manuellem Beenden neu | Build aktualisieren — HUD darf `VR_Init` erst wieder aufrufen, wenn Sie SteamVR erneut aus dem Modul starten |
| Global Captions ohne Text / HUD nicht sichtbar | Local ASR `ready` + TinyASR-Paket installiert; Quelle wählen und **Probe** ausführen; **Start** im Modul; im HUD-Tab **Sichtbar** / **Immer im Vordergrund** aktivieren und **Click-through** ausschalten; leerer Platzhalter vor der ersten Phrase ist normal |

Vollständiger Guide: [Wiki → Troubleshooting](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html).

## Dokumentation

- [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html) — Benutzerhandbuch (EN/RU auf der Site)
- [Changelog](https://kiriuru.github.io/Kagevi-Subtitles/changelog.html) — Release Notes (EN/RU auf der Site)
- Quell-Markdown im Repo: [`docs/WIKI.*.md`](./docs/WIKI.en.md), [`docs/CHANGELOG*.md`](./docs/CHANGELOG.en.md)

## Mitwirken

Pull Requests sind willkommen. Bei größeren Änderungen zuerst ein Issue öffnen.

**Contributor-Guide:** [CONTRIBUTING.md](./CONTRIBUTING.md) — PR-Checklisten für Übersetzungsanbieter oder Untertitel-Schriftart, i18n-Workflow und Tests (Englisch).

Auch: [Code of Conduct](./CODE_OF_CONDUCT.md) · [Security policy](./SECURITY.md) · [Support](./SUPPORT.md)

```powershell
cargo test --workspace
npm run build
npm run test:frontend
```

<details>
<summary><strong>Entwickler — Stack und Build</strong></summary>

### Stack

| Schicht | Technik |
| --- | --- |
| Core | Rust-Workspace (`crates/voicesub-*`) + Axum HTTP/WS |
| Shell | Tauri 2 → `Kagevi Subtitles.exe` (NSIS) |
| Dashboard | Svelte 5 + Vite → `bin/dashboard/` |
| Worker | Svelte 5 → `bin/worker/` |
| Overlay | Vanilla HTML/JS → `bin/overlay/` |
| TTS | Svelte + Rust-Service + eingebettetes `google_tts_fetch.exe`-Runtime |
| Twitch | Svelte + `voicesub-twitch` (optionales Chat-TTS über gemeinsamen Sidecar) |
| Local ASR | Svelte + `voicesub-asr-local` + vendored pure-Rust `tinyasr` (Lazy-Sprachpakete) |
| VRChat / SteamVR HUD | Svelte-Modul-UIs + Rust-Output-Crates (`voicesub-vrchat`, `voicesub-vr-overlay`) |
| Global Captions | Svelte-Modul-UI + `voicesub-system-audio` (WASAPI-Loopback, eigener ASR-/Übersetzungs-Engine, schwebendes HUD) |

Node.js ist **nur Build-Zeit** — nicht im Installer.

### Aus dem Quellcode bauen

```powershell
npm install
npm run build          # dashboard + worker + TTS + Twitch + Local ASR + Global Captions + VRChat + SteamVR HUD
npm run i18n:export    # scripts/i18n-source → locale JSON
npm run i18n:bundle    # overlay locales bundle
cargo test --workspace
build-release-msi.bat  # → NSIS setup.exe in release_root
```

Tauri `beforeBuildCommand`: `npm run build && npm run scrub:shipped-bin`. Bundled Resources: `bin/dashboard`, `overlay`, `worker`, `tts`, `twitch`, `local-asr`, `system-audio`, `vrchat`, `vr-overlay`, plus Allowlist-Kopien `bin/.bundle-fonts/` → `bin/fonts` (Top-Level-Faces + Lizenzen) und `bin/.bundle-modules/` → `bin/modules` (`module.toml` + Plattform-Binaries — keine TTS-Python/Build-Skripte oder entpackte Font-Familienbäume).

### Wichtige Crates

`voicesub-runtime` · `voicesub-subtitle` · `voicesub-translation` · `voicesub-browser` · `voicesub-ws` · `voicesub-tts` · `voicesub-twitch` · `voicesub-asr-local` · `voicesub-system-audio` · `voicesub-vrchat` · `voicesub-vr-overlay` · `voicesub-partial-emit` · `voicesub-obs`

`src-tauri/` ist eine dünne IPC-Shell — keine Domain-Logik.

Versionsquelle: `voicesub-types::PROJECT_VERSION` in `crates/voicesub-types/src/version.rs` — dort bumpen, dann `npm run version:sync` (auch aus `npm run build`).


</details>

## Lizenz

Copyright © 2027 Kiriuru. Alle Rechte vorbehalten. Nutzungsbedingungen siehe **[Kagevi Subtitles License](./LICENSE)**.

Sie dürfen die App **kostenlos** als Endnutzer-Tool verwenden, auch auf einem Stream oder Kanal mit Monetarisierung (Werbung, Abos, Spenden). **Verkauf, Weitergabe oder sonstige Kommerzialisierung der Software** (bezahlte Builds, bezahlte Features, SaaS, gebündelte bezahlte Produkte u. Ä.) ist nicht erlaubt.

**Marken:** „Kagevi“, „Kagevi Subtitles“ und die Projektlogos/Icons sind Kennzeichen von Kiriuru. Diese Lizenz deckt das Urheberrecht an der Software ab — sie gewährt **keine** Rechte an diesen Namen oder dem Branding. Siehe Abschnitt Trademarks in [LICENSE](./LICENSE).

Drittanbieter-Modellgewichte und Runtimes (Telegram TinyASR native Pakete — **Apache-2.0**, Silero VAD — **MIT**, Sonic/libsonic — **Apache-2.0** und andere) behalten ihre eigenen Lizenzen — siehe [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
