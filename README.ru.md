# <img src="./Images/Kagevi_icon.png" alt="" width="72" height="72" valign="middle"> Kagevi Subtitles

**Живые переводимые субтитры для стримеров — local-hosted (local-first), privacy-first, готово для OBS.**

[![Version](https://img.shields.io/badge/version-0.8.0-blue.svg)](https://kiriuru.github.io/Kagevi-Subtitles/changelog.html)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-lightgrey.svg)](#системные-требования)
[![License](https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey.svg)](./LICENSE)
[![Changelog](https://img.shields.io/badge/changelog-Keep%20a%20Changelog-E05735.svg)](https://kiriuru.github.io/Kagevi-Subtitles/changelog.html)
[![Поддержать](https://img.shields.io/badge/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C-Boosty-ff6b35.svg)](https://boosty.to/kiriuru)

<p align="center">
  <a href="https://kiriuru.github.io/Kagevi-Subtitles/">Сайт</a> ·
  <a href="./README.md">English</a> ·
  <a href="./README.de.md">Deutsch</a> ·
  <a href="./README.ru.md">Русский</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.zh.md">中文</a> ·
  <a href="https://kiriuru.github.io/Kagevi-Subtitles/wiki.html">Wiki</a> ·
  <a href="https://kiriuru.github.io/Kagevi-Subtitles/changelog.html">Список изменений</a>
</p>

Kagevi Subtitles — Windows desktop-приложение, которое превращает речь в субтитры в реальном времени с опциональным переводом. Распознавание — через **Google Chrome Web Speech**, опциональный офлайн **Local ASR** (нативные языковые паки TinyASR, pure Rust) или модуль **Global Captions** для системного вывода, приложений и устройств ввода. Рантайм приложения, встроенный HTTP-сервер и данные остаются на вашем ПК — bind по умолчанию `127.0.0.1:8765`, без облачного backend Kagevi, аккаунтов и сервиса телеметрии. Это **local-hosted (local-first)**, а не «только офлайн» по умолчанию: см. [Local-hosted и offline-capable](#local-hosted-и-offline-capable).

Первый релиз Kagevi Subtitles: **`0.5.0`**. Текущая линия: **`0.8.0`**.

<p align="center">
  <img src="./Images/kagevi_live.png" alt="Вкладка Live в Kagevi Subtitles" width="860">
  <br>
  <em>Live — Start/Stop, статус распознавания, транскрипт и превью субтитров</em>
</p>

## Содержание

- [Возможности](#возможности)
- [Local-hosted и offline-capable](#local-hosted-и-offline-capable)
- [Скриншоты](#скриншоты)
- [Системные требования](#системные-требования)
- [Быстрый старт](#быстрый-старт)
- [Пути данных](#пути-данных)
- [Устранение неполадок](#устранение-неполадок)
- [Документация](#документация)
- [Участие в разработке](#участие-в-разработке)
- [Лицензия](#лицензия)

## Возможности

| Область | Что даёт |
| --- | --- |
| **Речь** | Google Chrome Web Speech worker или офлайн Local ASR (нативные языковые паки TinyASR, pure Rust) |
| **Формат текста** | В этой сборке скрыт / выключен (пайплайн не активен) |
| **Перевод** | 17 провайдеров (в т.ч. Baidu / Youdao / Tencent / Caiyun), до **4** линий перевода (исходник отдельно). Опциональный **realtime**-перевод для классического MT (по умолчанию выкл.). Три работают **без API key**: Google Web, Free Web Translate и Bing Translator |
| **OBS** | Browser Source overlay (**Прокручивание субтитров** + скорость) + опциональные Closed Captions через OBS WebSocket (в основном для Twitch) |
| **Стиль** | Анимированные пресеты субтитров, стили по слотам; галерея темы UI с предпросмотром |
| **TTS** | Воспроизведение Sonic с сохранением высоты тона; озвучка субтитров (без окна; нужен Эфир); сохранённые конфиги `native` работают, но скрыты в списке |
| **Twitch** | IRC (Broadcaster сам подключается к чату стримера; доп. каналы необязательны, только чат, до 5 JOIN), EventSub-алерты на канале стримера (фоллоу / саб / рейд / чир / channel-point rewards), фильтры, опциональная озвучка чата и событий независимо от TTS субтитров |
| **Local ASR** | Нативные языковые паки TinyASR на `/local-asr` (38 паков, 94 языковых тега, pure Rust, без ONNX Runtime/CUDA); быстрый выбор пака по языку с учётом загруженности и скачиванием по клику; live-стриминг/full-context `Session` со встроенными Silero VAD/EOU и фильтром стабильности слов; нативные пресеты задержки; режим `native_tinyasr` на Эфире при установленном выбранном паке |
| **VRChat** | Chatbox OSC (`/vrchat`) — финалы в социальный Chatbox VRChat (144 символа) |
| **SteamVR HUD** | OpenVR overlay (/vr-overlay) — субтитры только для носителя в PCVR; отдельно от OBS и VRChat |
| **Global Captions** | Распознавание речи из системного вывода / приложения / устройства ввода (`/system-audio`) со своим плавающим HUD (обрезка только для отображения, по умолчанию 450 символов) и своей копией локальной модели; та же soft-commit склейка фраз, что и в Local ASR; опциональный перевод до 2 линий с наследованием настроек провайдеров из основного приложения |
| **Ops** | Diagnostics ZIP; сброс к заводским и профили (dashboard + TTS / Twitch / Local ASR / Global Captions / VRChat / SteamVR HUD); локали UI en / de / ru / ja / ko / zh |

Компактный макет — «телефонное» окно для узкого экрана или второго монитора. Его закреплённый статус-бар — однострочная сводка фазы; **Подробнее** открывает полные статусы ASR / WebSocket / Worker / OBS CC.

Позиция и размер запоминаются для каждого окна — dashboard, Web Speech worker (полный и компактный отдельно), TTS, Twitch, Local ASR, Global Captions (настройки и HUD), VRChat и SteamVR HUD. Tauri-окна также сохраняют maximized-состояние. Переместите окно один раз; следующий запуск восстановит его (или отцентрирует, если старый монитор больше недоступен).

## Local-hosted и offline-capable

- **Local-hosted (local-first):** рантайм приложения, встроенный HTTP-сервер, хранение данных и управление остаются на вашем ПК; bind по умолчанию `127.0.0.1:8765`; нет облачного backend Kagevi, аккаунтов и сервиса телеметрии.
- **Offline-capable:** только функции, которые реально работают без интернета. Полностью офлайн работают опциональный модуль **Local ASR** (нативные языковые паки TinyASR после однократного скачивания пака) и системные голоса WinRT (`tts_provider = winrt`). **Browser ASR** по умолчанию использует Chrome Web Speech (обычно с сетью), большинство провайдеров перевода и gTTS обращаются к внешним HTTP API, а локальные OpenAI-совместимые endpoint'ы (Ollama / LM Studio) полностью локальны только если вы сами их запускаете.
- Коротко: Kagevi **local-hosted из коробки**, но **не offline-capable по умолчанию для всех ключевых функций**.

## Скриншоты

<details>
<summary><strong>Показать скриншоты</strong></summary>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./Images/kagevi_translation.png" alt="Вкладка Translation" width="420"><br>
      <strong>Перевод</strong><br>
      <sub>Провайдеры, кэш и до 4 линий перевода</sub>
    </td>
    <td align="center" width="50%">
      <img src="./Images/kagevi_subtitles.png" alt="Вкладка Subtitles" width="420"><br>
      <strong>Субтитры</strong><br>
      <sub>Пресет overlay, видимость, порядок и TTL</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_style_1.png" alt="Вкладка Subtitle Style" width="420"><br>
      <strong>Стиль субтитров</strong><br>
      <sub>Шрифты, цвета, эффекты и стили по слотам</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_obs_1.png" alt="Вкладка OBS" width="420"><br>
      <strong>OBS</strong><br>
      <sub>URL overlay и Closed Captions (Twitch)</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_modules_main.png" alt="Вкладка Modules" width="420"><br>
      <strong>Модули</strong><br>
      <sub>Открытие sidecar-окон TTS, Twitch, Local ASR, Global Captions, VRChat и SteamVR HUD</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_settings.png" alt="Settings" width="420"><br>
      <strong>Настройки</strong><br>
      <sub>Layout, dispatcher, шрифты, Advanced Web Speech</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_localASR_1.png" alt="Модуль Local ASR" width="420"><br>
      <strong>Local ASR</strong><br>
      <sub>Офлайн нативные языковые паки TinyASR (pure Rust)</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tts_1.png" alt="Модуль TTS" width="420"><br>
      <strong>TTS</strong><br>
      <sub>Озвучка субтитров и playback</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_UI_theme.png" alt="Вкладка UI Theme" width="420"><br>
      <strong>Тема UI</strong><br>
      <sub>Галерея пресетов с предпросмотром при наведении; тёмная/светлая тема и accent</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_compact_UI.png" alt="Компактный layout" width="420"><br>
      <strong>Компактный layout</strong><br>
      <sub>Узкое окно под второй монитор</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_1.png" alt="Модуль Twitch" width="420"><br>
      <strong>Twitch</strong><br>
      <sub>Лог IRC-чата, подключение и опциональный chat TTS</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_2.png" alt="Фильтры Twitch" width="420"><br>
      <strong>Фильтры Twitch</strong><br>
      <sub>Эмоуты, язык, шаблон озвучки, замена ников</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_tts_twitch_voice_remaps.png" alt="Ремапы голоса Twitch" width="420"><br>
      <strong>Ремапы голоса Twitch</strong><br>
      <sub>Движок и голос по языку для озвучки чата</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_localASR_setup.png" alt="Языковые паки Local ASR" width="420"><br>
      <strong>Языковые паки Local ASR</strong><br>
      <sub>Быстрый выбор языка, установленные паки TinyASR и загрузки</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_system_audio_1.png" alt="Модуль Global Captions" width="420"><br>
      <strong>Global Captions</strong><br>
      <sub>Распознавание системного вывода, приложения и устройства ввода со своим плавающим HUD</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_system_audio_2.png" alt="Настройки HUD Global Captions" width="420"><br>
      <strong>HUD Global Captions</strong><br>
      <sub>Плавающий текстовый HUD: видимость, ширина, обрезка отображения, прозрачность, стиль</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_vrchat_1.png" alt="Модуль VRChat" width="420"><br>
      <strong>VRChat</strong><br>
      <sub>OSC Chatbox — социальные субтитры в VR</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_vrchat_2.png" alt="VRChat — что отправлять" width="420"><br>
      <strong>Шаблоны VRChat</strong><br>
      <sub>Шаблон контента, пауза Mute/AFK, лимиты Chatbox</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_steamVR_1.png" alt="Модуль SteamVR HUD" width="420"><br>
      <strong>SteamVR HUD</strong><br>
      <sub>OpenVR overlay только для носителя в PCVR</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_steamVR_2.png" alt="Позиция SteamVR HUD" width="420"><br>
      <strong>Позиция SteamVR</strong><br>
      <sub>Калибровка, оффсеты и что показывать</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_steamVR_3.png" alt="Display SteamVR HUD" width="420"><br>
      <strong>Display SteamVR</strong><br>
      <sub>Пресеты canvas, шрифты, интервал submit</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_steamVR_4.png" alt="Панель Twitch в SteamVR" width="420"><br>
      <strong>Панель Twitch SteamVR</strong><br>
      <sub>Опциональный чат-overlay в OpenVR</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_word_replace.png" alt="Вкладка Word Replace" width="420"><br>
      <strong>Замена слов</strong><br>
      <sub>Правка ошибок ASR до перевода и overlay</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_tools_data.png" alt="Вкладка Tools & Data" width="420"><br>
      <strong>Инструменты и данные</strong><br>
      <sub>Профили, diagnostics ZIP, статус runtime</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./Images/kagevi_help.png" alt="Вкладка Help" width="420"><br>
      <strong>Справка</strong><br>
      <sub>Встроенный гайд и чеклист быстрого старта</sub>
    </td>
    <td align="center">
      <img src="./Images/kagevi_webWorker_compact.png" alt="Компактный Web Speech worker" width="420"><br>
      <strong>Компактный worker</strong><br>
      <sub>Окно Chrome <code>/google-asr-compact</code> --app</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="./Images/kagevi_webWorker.png" alt="Web Speech worker" width="640"><br>
      <strong>Web Speech worker</strong><br>
      <sub>Окно Chrome <code>/google-asr</code> — держите видимым во время распознавания</sub>
    </td>
  </tr>
</table>

</details>

Оверрайды слотов, доп. Closed Captions, API-ключи провайдеров, языковые паки/пресеты Local ASR, размещение SteamVR HUD и фильтры Twitch-чата: [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html).

## Системные требования

- Windows 10 или 11 (x64)
- **Microsoft Edge WebView2 Runtime** (на Windows 11 обычно уже есть; NSIS-установщик может запустить bootstrapper на Windows 10)
- **Google Chrome** — только для Web Speech worker (не нужен, если используется только Local ASR)
- Доступ к микрофону
- Интернет — нужен для распознавания Web Speech по умолчанию (Chrome), большинства провайдеров перевода, gTTS и однократной загрузки языкового пака Local ASR; офлайн-пути — Local ASR (после загрузки пака) и системный WinRT TTS (`tts_provider = winrt`)

Python, Node.js, ONNX Runtime и CUDA **не нужны** для Local ASR: скачивается только выбранный нативный пак TinyASR (~31–40 МБ).

## Быстрый старт

1. Установите из `Kagevi Subtitles_0.8.0_x64-setup.exe` (или последней сборки в папке релиза).
2. Запустите **Kagevi Subtitles.exe** — dashboard откроется на `http://127.0.0.1:8765/`.
3. В OBS добавьте **Browser Source** → `http://127.0.0.1:8765/overlay`.
4. При необходимости настройте перевод и стиль субтитров, нажмите **Start**.
5. Выберите распознавание:
   - **Web Speech** — не сворачивайте окно Chrome worker (можно перекрывать другими окнами; разрешение микрофона выдаётся там). Опционально компактный worker: `/google-asr-compact`.
   - **Local ASR** — **Модули → Local ASR**, выберите язык (пак скачается по клику, если его нет), выберите Local ASR на Эфире, затем Start.
6. Опционально **VRChat Chatbox** — **Модули → VRChat** → OSC в VRChat → **Проверить соединение** / **Отправить тест** → **Включить вывод** → **Start** на Эфире → закройте окно.
7. Опционально **PCVR HUD** — **Модули → SteamVR HUD** → **Запустить SteamVR** (верхняя карточка) → настройте размещение и **Что показывать** → **Включить оверлей субтитров** и/или **Включить чат-оверлей** → **Start** на Эфире (для субтитров) → закройте окно модуля. Quest standalone этот HUD не показывает.
8. Опционально **Twitch** — **Модули → Twitch** → **Токен стримера** (redirect через `/tts`) → **Подключить** (чат стримера подключается сам). Доп. каналы и бот необязательны. **Озвучивать сообщения чата** / **Озвучивать события канала**, если нужна озвучка (независимо от TTS субтитров; для IRC **Start** на Эфире не нужен). Если старый токен без `chat:read` — снова **Токен стримера**.
9. Опционально **Global Captions** — установите/выберите пак TinyASR в **Модули → Local ASR**, откройте **Модули → Global Captions**, выберите источник, пак/язык (только установленные паки или наследование Local ASR) и при желании перевод (до 2 линий), затем **Start** в модуле. Плавающий HUD показывает только текст; после закрытия окна модуль продолжает работать.

Статус-бар (ASR / WebSocket / Worker / OBS CC + Старт / Стоп) закреплён на всех вкладках. В стандартном макете он полный на Эфире и сжатый на остальных; в компактном всегда используется однострочная сводка, а полные статусы подключений доступны в **Подробнее**.

Пошаговый гайд: [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html)

## Пути данных

| Путь | Содержимое |
| --- | --- |
| `user-data/config.toml` | Основные настройки (`config_version = 9`; секреты хранятся ссылками `secret-ref:v1:<id>`) |
| `user-data/secrets.vault`, `user-data/profiles/secrets.vault`, `user-data/modules/twitch/secrets.vault` | DPAPI-зашифрованные vault-файлы секретов (API-ключи, пароль OBS, секреты профилей, OAuth-токены Twitch) |
| `user-data/profiles/` | Именованные профили |
| `user-data/modules/tts/` | Настройки TTS |
| `user-data/modules/twitch/` | Настройки Twitch IRC / chat TTS |
| `user-data/modules/local-asr/` | Config Local ASR и нативные языковые паки TinyASR |
| `user-data/modules/vrchat/` | Настройки VRChat Chatbox OSC |
| `user-data/modules/vr-overlay/` | Настройки SteamVR HUD overlay |
| `user-data/modules/system-audio/` | Настройки Global Captions и свой кэш перевода |
| `user-data/window-state.json` | Запомненные позиция/размер окон (dashboard, окна модулей, настройки и HUD Global Captions) |
| `user-data/translation-cache/` | Кэш перевода |
| `logs/` | `core.log`, `runtime-events.log`, `session-latest.jsonl` |
| `bin/fonts/` | Шрифты субтитров |

## Устранение неполадок

| Симптом | Что проверить |
| --- | --- |
| Нет субтитров | Нажат **Start**; Chrome worker не свёрнут (Web Speech) **или** Local ASR ready + выбран mic |
| Есть исходник, нет перевода | Перевод включён; активна хотя бы одна линия; credentials провайдера |
| Пустой OBS | URL должен быть `/overlay`; приложение запущено + **Start** на Эфире. Если OBS был открыт *до* приложения, один раз **ПКМ по Browser Source → Refresh** (OBS сам не перезагружает упавшую страницу). После этого Start/Stop/перезапуск переподключаются автоматически |
| Текст обрезается в OBS | Вкладка Субтитры: **«Прокручивание субтитров»** (по умолчанию вкл.) и **скорость прокрутки**; после *обновлений приложения*, меняющих overlay JS/CSS, перезагрузите Browser Source |
| Google Web / keyless MT 429 | Подождите, меньше линий перевода или измените интервал в Настройках; Free Web Translate и Bing — отдельные корзины |
| Текст застрял после закрытия приложения | Overlay очищается через `/live` probe + idle replay при reconnect; обновите сборку, если старый Browser Source всё ещё держит последний кадр |
| Порт занят | Освободите `8765` или смените bind (dev-сборки) |
| Нет Local ASR на Эфире | Модули → Local ASR: установите/выберите языковой пак до `ready` |
| Нет счётчиков диагностики Browser ASR | Включите **Инструменты и данные → Включить полное диагностическое логирование** или **Включить подробные runtime-метрики** и нажмите Save; пока оба выключены, расширенные счётчики не собираются |
| HUD SteamVR не виден | Только PCVR; нажмите **Запустить SteamVR** в верхней карточке модуля; **Включить оверлей субтитров** и/или **Включить чат-оверлей** + **Start** на Эфире (субтитры); SteamVR запущен |
| SteamVR перезапускается после ручного выхода | Обновите сборку — HUD не должен вызывать `VR_Init`, пока вы снова не запустите SteamVR из модуля |
| Global Captions без текста / HUD не виден | Local ASR `ready` + установлен языковой пак TinyASR; выберите источник и нажмите **Probe**; нажмите **Start** в модуле; на вкладке HUD включите **Видимость** / **Поверх окон**, выключите **Click-through**; пустая заглушка до первой фразы — нормально |

Полный гайд: [Wiki → Устранение неполадок](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html).

## Документация

- [Wiki](https://kiriuru.github.io/Kagevi-Subtitles/wiki.html) — пользовательский гайд (EN/RU на сайте)
- [Список изменений](https://kiriuru.github.io/Kagevi-Subtitles/changelog.html) — релизы (EN/RU на сайте)
- Исходники в репозитории: [`docs/WIKI.*.md`](./docs/WIKI.ru.md), [`docs/CHANGELOG*.md`](./docs/CHANGELOG.md)

## Участие в разработке

PR приветствуются. Для крупных изменений — сначала issue.

**Гайд для контрибьюторов:** [CONTRIBUTING.md](./CONTRIBUTING.md) — чеклисты PR для нового провайдера перевода или шрифта, i18n и тесты (на английском).

Также: [Code of Conduct](./CODE_OF_CONDUCT.md) · [Security policy](./SECURITY.md) · [Support](./SUPPORT.md)

```powershell
cargo test --workspace
npm run build
npm run test:frontend
```

<details>
<summary><strong>Разработчикам — стек и сборка</strong></summary>

### Стек

| Слой | Технологии |
| --- | --- |
| Core | Rust workspace (`crates/voicesub-*`) + Axum HTTP/WS |
| Shell | Tauri 2 → `Kagevi Subtitles.exe` (NSIS) |
| Dashboard | Svelte 5 + Vite → `bin/dashboard/` |
| Worker | Svelte 5 → `bin/worker/` |
| Overlay | Vanilla HTML/JS → `bin/overlay/` |
| TTS | Svelte + Rust service + встроенный runtime `google_tts_fetch.exe` |
| Twitch | Svelte + `voicesub-twitch` (опциональный chat TTS через общий sidecar) |
| Local ASR | Svelte + `voicesub-asr-local` + завендоренный pure-Rust `tinyasr` (lazy языковые паки) |
| VRChat / SteamVR HUD | Svelte UI модулей + Rust output crates (`voicesub-vrchat`, `voicesub-vr-overlay`) |
| Global Captions | Svelte UI модуля + `voicesub-system-audio` (WASAPI loopback, свой движок ASR/перевода, плавающий HUD) |

Node.js — **только на этапе сборки**, не в установщике.

### Сборка из исходников

```powershell
npm install
npm run build          # dashboard + worker + TTS + Twitch + Local ASR + Global Captions + VRChat + SteamVR HUD
npm run i18n:export    # scripts/i18n-source → locale JSON
npm run i18n:bundle    # overlay locales bundle
cargo test --workspace
build-release-msi.bat  # → NSIS setup.exe в release_root
```

Tauri `beforeBuildCommand`: `npm run build && npm run scrub:shipped-bin`. В bundle: `bin/dashboard`, `overlay`, `worker`, `tts`, `twitch`, `local-asr`, `vrchat`, `vr-overlay`, `system-audio`, плюс allowlist-копии `bin/.bundle-fonts/` → `bin/fonts` (шрифты верхнего уровня + лицензии) и `bin/.bundle-modules/` → `bin/modules` (`module.toml` и платформенные бинарники — без Python/build-скриптов TTS и распакованных семейств шрифтов).

### Ключевые crates

`voicesub-runtime` · `voicesub-subtitle` · `voicesub-translation` · `voicesub-browser` · `voicesub-ws` · `voicesub-tts` · `voicesub-twitch` · `voicesub-asr-local` · `voicesub-system-audio` · `voicesub-vrchat` · `voicesub-vr-overlay` · `voicesub-partial-emit` · `voicesub-obs`

`src-tauri/` — тонкая IPC-оболочка, без domain logic.

Источник версии: `voicesub-types::PROJECT_VERSION` в `crates/voicesub-types/src/version.rs` — bump только там, затем `npm run version:sync` (также из `npm run build`).


</details>

## Лицензия

Copyright © 2027 Kiriuru. Все права защищены. Условия использования — в **[лицензии Kagevi Subtitles](./LICENSE)**.

Программой можно **бесплатно пользоваться** как инструментом, в том числе на стриме или канале с монетизацией (реклама, подписки, донаты). **Продавать приложение, распространять его или иначе коммерциализировать само ПО** (платные сборки, платные функции, SaaS, платные бандлы и т.п.) нельзя.

**Товарные знаки / бренд:** «Kagevi», «Kagevi Subtitles» и логотипы/иконки проекта — обозначения Kiriuru. Лицензия покрывает авторские права на ПО и **не** даёт права на эти имена и брендинг. См. раздел Trademarks в [LICENSE](./LICENSE).

Сторонние модели и рантаймы (нативные паки Telegram TinyASR — **Apache-2.0**, Silero VAD — **MIT**, Sonic/libsonic — **Apache-2.0** и др.) остаются под своими лицензиями — см. [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
