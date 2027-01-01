# Журнал изменений

Все заметные изменения этого проекта документируются в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
проект следует [Semantic Versioning](https://semver.org/lang/ru/).

[English](./CHANGELOG.en.md) • [Русский](./CHANGELOG.md)

Файл охватывает desktop-линию: **Kagevi Subtitles** (ранее VoiceSub, с `0.5.0`).

## [0.8.0](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.7.4...v0.8.0) - 2027-01-01

### Добавлено

- **Модуль System Audio** (`/system-audio`, `/system-audio-hud`, крейт `voicesub-system-audio`): распознавание речи из WASAPI loopback (устройство вывода по умолчанию или конкретное, дерево процессов приложения либо устройство ввода) со своим плавающим HUD. Работает независимо от Live Start и никогда не пишет core `config.toml` (читает настройки перевода, стиля субтитров и UI только на чтение); не отправляет данные в OBS, пайплайн субтитров, TTS, Twitch или VRChat.
  - Своя копия движка Local ASR: может запускать вторую установленную модель (например, GigaAM/TinyASR) рядом с Live Local ASR; модель, язык и провайдер могут наследоваться из Local ASR; idle-выгрузка освобождает только его сессию; используются чистые дефолты предобработки (не наследуются микрофонные input gain/preemphasis/noise gate из конфига Local ASR), поэтому тихий loopback-звук не срезается гейтом.
  - Опциональный перевод: до 2 линий модуля (пусто = наследовать первые две включённые линии core); ключи/настройки провайдеров, лимиты, конкурентность, таймауты и политика кэша наследуются из core `[translation]`; свой кэш перевода; realtime-перевод partial по тем же gate/таймингам, что и основной pipeline.
  - Плавающий HUD: прозрачное окно без рамки поверх всех окон только с текстом (без бейджей и тегов источника/фазы/языка), видимая пустая заглушка до первой фразы, авто-высота, очистка по TTL, подсветка ошибок, перетаскивание и быстрые настройки, синхронизация ширины/видимости/click-through/always-on-top, пресеты стиля субтитров core; позиция/размер запоминаются через общее хранилище геометрии окон (`user-data/window-state.json`) вместе с окном настроек.
  - Настройки на общем дизайне модулей: шапка в одну строку с **Открыть HUD / Закрыть HUD**, строка статуса (фаза, источник, модель, готовность, уровень входа, **Start** / **Stop**), четыре вкладки (Источник, Распознавание, Перевод, HUD). В «Источнике» — список устройств/приложений с путями, probe и fallback; в «Распознавании» — выпадающий список установленных моделей + «наследовать», всегда видимый выбор языка (языки модели либо отключённый «Авто» для моделей с автоопределением), провайдер inherit/CPU/CUDA, потоки, idle-выгрузка, пресет задержки, VAD и макс. сегмент; в «Переводе» — включение, live partial, карточки линий, выбор провайдера, режим текста HUD и только финалы; в «HUD» — видимость, размеры и выбор пресета стиля core.
  - Захват: поддержка реального mix-формата WASAPI (f32/i16/i24/i32, N каналов), сведение в mono, ресемплинг в 16 кГц, RMS, silence watchdog, откат на устройство по умолчанию и повтор через 2 с при потере источника, защита воркеров от паник. Запуск только по явному **Start** (автозапуска нет; сохранённый `enabled` носит информационный характер). Смена модели или языка распознавания при запущенной сессии сразу перезапускает её; в остановленном состоянии прогретая сессия выгружается, чтобы следующий Start загрузил новый выбор. Зависший поток WASAPI loopback (нет пакетов 2 с) тихо переоткрывается, а не остаётся «глухим».
  - Интеграции: защищённые токеном `/api/system-audio/*` и NDJSON-поток HUD; экспорт диагностики включает `runtime_status.system_audio`; профили и **Сброс к заводским** включают конфиг System Audio; карточка в «Модулях» показывает статус с кнопками **Открыть** / **Плавающий HUD**; окна/ACL Tauri `system-audio` и `system-audio-hud`; сохранение геометрии обоих окон в общем `window-state.json`; работа без открытого окна.
- **Ореол наведения SteamVR HUD**: когда контроллер направлен на окно субтитров или чата, host перезагружает это окно с мягким прозрачным premultiplied-свечением по краю панели; при уходе луча ореол исчезает. Ввод в игру не блокируется.
- **Перетаскивание окон SteamVR HUD грипом**: наведите контроллер на окно субтитров или чата, зажмите Grip и перемещайте контроллер — слой двигается в VR; при отпускании Grip мировая позиция (`origin = absolute`, для чата `twitch_chat.origin = absolute`) сохраняется в конфиг модуля. Grip по фронту, ввод в игру не блокируется, переключатель `drag_enabled` в UI модуля.
- **Переключатель источника субтитров SteamVR HUD + интеграция с System Audio**: `subtitle_source = live | system_audio` (конфиг `vr-overlay` v5) выбирает, что показывать в оверлее субтитров — основное распознавание Live или текст HUD модуля «Речь из системы» (исходник + до 2 линий перевода) без необходимости запускать Live; runtime передаёт кадры `SystemAudioHud` в существующий оверлей субтитров OpenVR, игнорирует payload'ы Live при выбранном System Audio и подхватывает последний кадр при переключении конфига. UI модуля SteamVR пересобран: бейджи статуса, двухколоночная сетка панелей и встроенные подсказки.
- **Local ASR: семейства моделей GigaAM и TinyASR**: GigaAM v4 (RU/EN; E2E CTC и RNN-T, int8/fp16), GigaAM Multilingual v2 (RNN-T, int8/fp16, до 21 языка) и Telegram TinyASR (en/ru/uk int4/int8/fp16, en/es/it/pt int4, fr/de int4) в одном каталоге, скачивании, готовности и pipeline с Parakeet. Извлечение признаков и декодеры на чистом Rust; пресеты задержки и макс. сегмент по моделям; ограниченное скользящее окно partial со стабильным слиянием префикса, монотонные partial GigaAM, скрытие завершающей пунктуации до Final, отбрасывание коротких шумовых распознаваний и soft-commit склейка фраз: последовательные VAD-сегменты сливаются в один растущий блок субтитров до ~1.8 с тишины или 450 символов; при смене семейства моделей сохранённый язык согласуется с новой моделью. Устаревшие поля `recheck_interval_ms` / `left_context_ms` оставлены только для совместимости.
- **Выбор языка распознавания Local ASR**: поля статуса `supported_languages` / `language_selectable` / `active_language` / `effective_language`, выпадающий список языка по модели в Local ASR и на Эфире (подпапки TinyASR и GigaAM Multilingual v2), `POST /api/asr/local/language` (канонизация кодов вроде `en-US` → `en`, `kz` → `kk`, отклонение неподдерживаемых языков) и передача выбранного/эффективного языка как `source_lang` сегмента; при переключении на модель с другим списком языков несовместимый сохранённый язык сбрасывается в Auto, смена языка выгружает прогретую сессию Local ASR, а idle-превью субтитров использует эффективный язык Local ASR.
- **Обновление UI модуля Local ASR**: выбор семейства моделей с подсказками по вариантам; бейджи активной модели/семейства/провайдера/времени загрузки/VAD; баннер обновления ONNX Runtime; флаги **Хранить модель загруженной** / **CUDA fallback** с подсказками; выбор **Окна partial** (`Auto` / `Fast` / `Balanced` / `Wide` для GigaAM/TinyASR; Parakeet всегда полный сегмент); переключатель **Предпочитать VAD модели** + бейдж встроенного VAD; встроенные подсказки `?`; двухколоночная сетка панелей; окно setup с выбором семейства, подсказками по вариантам и версией/устаревшим бейджем ORT + **Обновить сейчас**. Изменения статуса Local ASR (модель/язык/готовность ORT) сразу обновляют Эфир и «Модули».
- **ONNX Runtime 1.32.0** для зависимостей Local ASR: маркер `ort-version.txt`; существующие ORT DLL без маркера (например, 1.24.2) отмечаются как **Устаревшие** и могут быть перекачаны из Setup, баннера Local ASR или карточки в «Модулях»; извлечение ORT идёт в staging и подменяется безопасно; скачивание/удаление ORT или CUDA сначала выгружает движок System Audio. Глобальный уровень логов ORT после init — `Warning`, а deep diagnostics добавляет `ort=warn`, поэтому INFO-шум о графах/аренах больше не забивает `core.log`.
### Изменено

- **Обновления:** проверка переключается в **Настройки → Обновления** с ручной проверкой/статусом; загрузка установщика в приложении показывает прогресс/скорость и **Отменить загрузку**; фоновые проверки обновляют метаданные, prerelease-канал закрепляет свой манифест; runtime-owned метаданные обновлений сохраняются при сохранении настроек, Start и применении профиля.
- **Ссылка поддержки** теперь ведёт на Boosty (`https://boosty.to/kiriuru`, вместо DonationAlerts) в Credits/About dashboard, README, support-документах и на сайте; allowlist внешних URL обновлён.
- **Полное диагностическое логирование** теперь применяется на лету без перезапуска (перезагружаемый фильтр `core.log`) и включает debug-таргеты Local ASR; deep-фильтр добавляет `ort=warn`.
- **Дашборд модулей**: новая карточка System Audio показывает статус (Выкл / Готов / Запуск / Распознавание / Источник потерян / Ошибка) с кнопками **Открыть** / **Плавающий HUD**; карточка Local ASR показывает предупреждение об устаревшем ONNX Runtime.
- **Лицензия приложения и сторонние уведомления** обновлены для 2027 года (лицензия v1.1); GigaChat GigaAM (MIT) и ONNX-экспорты Telegram TinyASR (GPL-3.0-or-later; веса скачиваются по требованию) задокументированы рядом с NVIDIA Parakeet (CC-BY-4.0).

### Исправлено

- Local ASR: короткие повторяющиеся слова (`да да`, `very very`) больше не схлопываются в одно; серии из 3+ одинаковых подряд слов сжимаются в одно; ведущие английские филлеры (`Yeah.` / `Yes.` / `Oh.`) снимаются, если дальше идёт реальная речь; `yes` / `oh` добавлены в список одиночных коротких галлюцинаций.
- Local ASR: idle-превью субтитров использует выбранный/эффективный язык распознавания модуля вместо постоянного английского/auto-примера (остаточный язык браузера по-прежнему игнорируется).
- Проверка обновлений/dashboard: стартовая проверка больше не возвращает устаревший кэшированный `last_checked_utc`, а устаревший снимок dashboard не затирает свежие метаданные обновления; неуспешные ответы GitHub API теперь показывают HTTP-детали вместо общей ошибки.

### Безопасность

- Загрузка обновлений принимает только endpoint `latest.json` GitHub Releases продуктового репозитория по HTTPS (без credentials, query и fragment; опциональный манифест prerelease, закреплённый за версией); отмена/ошибка восстанавливает переменные окружения и удаляет частичный staging.
- Окна модулей: bootstrap nonce больше не пишется в логи; каталоги данных WebView2 единообразно создаются в `user-data/modules/<label>/webview2`.
- System Audio использует минимальные capabilities Tauri (`system-audio`, `system-audio-hud`) без разрешения updater и с запретом emit событий из frontend; его конфиг и кэш перевода изолированы в `user-data/modules/system-audio/`.

## [0.7.4](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.7.3...v0.7.4) - 2026-12-19

### Added

- Геометрия окон запоминается между запусками: dashboard (вместе с последним макетом), полный и компактный Web Speech worker, TTS, Twitch, Local ASR, VRChat и SteamVR HUD сохраняют позицию и размер; Tauri-окна также сохраняют maximized-состояние. Недоступные (off-screen) позиции центрируются; повреждённое состояние сбрасывается к дефолтам.

## [0.7.3](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.7.2...v0.7.3) - 2026-12-19

### Added

- Шапка и палитра команд: отдельные кнопки переключения макета (**компактный** / **стандартный**) и темы (**светлая** / **тёмная**) рядом с поиском в обоих макетах; иконки показывают целевой режим, у каждой кнопки — подсказка при наведении.
- Настройки → Расширенные настройки Web Speech: переключатель **Пословное выравнивание** (`asr.browser.overlap_word_alignment`, по умолчанию **выключен**, применяется при следующем старте worker) — при включении вычитает уже закоммиченный текст из следующего overlap-partial; при выключении worker показывает ровно то, что вернул Chrome.
- **Диагностика Browser ASR:** счётчики `final_shorter_than_partial_count`, `final_tail_restored_chars`, `onend_with_partial_count`, `abort_with_partial_count`, `late_final_after_forced_count` в payload статуса worker и в `BrowserAsrDiagnostics`.

### Changed

- Переключение макета (**компактный** / **стандартный**) и темы (**светлая** / **тёмная**) сразу сохраняется в `user-data/config.toml`; нажимать **Сохранить** больше не нужно.
- Палитра команд (`Ctrl+K`): пункт переключения макета называется по целевому режиму — «Компактный режим» в стандартном макете и «Стандартный режим» в компактном.
- Выбор языка интерфейса: названия языков всегда показаны на своих языках (`English`, `Deutsch`, `Русский`, `日本語`, `한국어`, `中文`) во всех UI-локалях; переводится только подпись поля.
- Поиск в шапке: глиф заменён на иконку Lucide `Search`; заголовок компактной шапки обрезается многоточием, чтобы длинные названия не ломали строку с кнопками.
- Модуль **Twitch**: **Замена ников** вынесена из спойлера «Фильтры чата» в отдельный спойлер — так же, как «Переназначение голосов по языкам». Форма добавления — в одну строку `[Откуда] [Куда] [Добавить пару]`, строки списка оформлены как в «Переназначении голосов» (`откуда → куда` и `×` для удаления), блок занимает всю ширину.
- Модуль **Twitch**: **Язык по умолчанию** теперь выпадающий список поддерживаемых языков (с сохранением неизвестного legacy-кода); код языка нормализуется (`trim`/lowercase) при загрузке конфига. Если для выбранного языка включено переназначение на другой язык (например `ru → ja`), под полем появляется предупреждение с кнопкой **Убрать переназначение**.
- Модули **TTS** и **Twitch**: пункт **Нативное (Rust)** скрыт из выпадающего списка **Воспроизведение** (в списке остаётся Sonic; сохранённые конфиги с `native` продолжают работать).
- Модули **TTS** и **Twitch**: диапазон громкости расширен до **200%** (было 150%).
- **Компактный режим:** статус-бар runtime теперь однострочный — точка и подпись фазы, иконка **Подробнее** и кнопки **Старт** / **Стоп** там, где нет FAB Эфира. Полные статусы ASR / WebSocket / Worker / OBS CC остаются в окне **Подробнее**; стандартный макет не изменён.

### Fixed

- **TTS / Twitch TTS:** громкость выше 100% теперь действительно громче — при значении >100% весь сигнал получает линейное усиление, а ограничиваются только пики (soft-limit выше −0.9 dBFS), без нормализации результата обратно к 0 dBFS. Раньше цепочка «компрессия → усиление → нормализация пика к 1.0» гасила буст на full-scale TTS/MP3, и 125% звучали почти как 150%. На речи 150% даёт ≈ +3.2 dB RMS, 200% — ≈ +4.9 dB.
- **Переназначение голосов по языкам** (TTS и Twitch): добавленные строки больше не заливаются чёрным на светлой теме — фон и рамка строки берутся из темы.
- **Статус runtime:** чипы подключений снова показывают точки статуса; в компактном режиме точка фазы отражает ожидание, запуск, активную работу и ошибку.
- **Диагностика Browser ASR:** `final_shorter_than_partial_count`, `final_tail_restored_chars`, `onend_with_partial_count`, `abort_with_partial_count` и `late_final_after_forced_count` собираются и возвращаются только при включённом **полном диагностическом логировании** или **подробных runtime-метриках**; если оба выключены, они отсутствуют в payload статуса worker и в `BrowserAsrDiagnostics`.
- **Установщик Windows:** установка/обновление теперь чистит `bin/twitch`; выдача ACL на `user-data` и `logs` идёт через `nsExec::ExecToLog`, поэтому окно консоли при установке не мигает.
- **Browser ASR:** если Chrome возвращает финал короче уже показанного interim, хвостовые слова больше не обрезаются — worker восстанавливает хвост из последнего interim (только пословный префикс, ≤ 8 слов / ≤ 80 символов) перед коммитом фразы.
- **Browser ASR:** `onend` теперь коммитит orphan interim и в обычном (не-overlap) режиме, поэтому последние слова не теряются, когда сессия завершается без `isFinal` (15 с тишины, network-ошибка, `stop()` с пустым финалом).
- **Browser ASR:** короткий финал, который Chrome присылает сразу после длинной фразы (3-4 символа вроде «за гар»), больше не затирает завершённый блок — он склеивается с предыдущим блоком (≤60 символов, ≤ половины предыдущего, в пределах 3 с). Финалы по-прежнему публикуются сразу, поэтому перевод стартует без задержки.
- **Browser ASR:** поздний финал Chrome больше не дописывается к forced-финалу (принудительный коммит), поэтому дублирование фразы после forced final невозможно; точный повтор длинного финала подавляется.
- **Browser ASR (overlap):** кап 450 символов на interim-пути применяется **только при включённом пословном выравнивании** (его чистое разрезание опирается на вычитание закоммиченного текста). Без выравнивания фраза коммитится на естественной границе ~1.8 с тишины: её больше не режет посреди предложения, а пересланный Chrome блок больше не публикует новый финал на каждом interim — финалы 513→530 за 0.2 с (они перезаписывали завершённый блок и ломали перевод) исчезли.
- **Сборка:** Rust-workspace снова чистый под `cargo clippy --workspace --all-targets -- -D warnings` (включая pedantic-линты) и `cargo fmt --all -- --check`; в Twitch-пайплайне чата убраны лишний `clone` и предупреждение о числе аргументов — без изменения поведения.

### Безопасность

- **Зависимости (runtime):** `zip` 2.4 (запись архива диагностики, распаковка ONNX/CUDA для Local ASR) заменён на **9.1** — закрыты advisories zip-cloaking / symlink-target / AES-HMAC; `rustls` **0.23.46** и `cookie` **0.18.3** содержат свои security-фиксы.
- **Апдейтер:** плагин Tauri-апдейтера теперь собирается без экстрактора `zip`-payload. `latest.json` отдаёт NSIS `.exe`, который апдейтер ставит через exe-путь, поэтому поведение обновления не меняется — фичу стоит включать только если когда-нибудь появится `.zip`-payload.
- **Dev-тулинг:** `vite` 6.4.6, `vitest`/`@vitest/mocker` 4.1.12, `happy-dom` 21.0.4, `ws` 8.23.1, `fast-uri` 3.1.9 — `npm audit` показывает 0 уязвимостей.

## [0.7.2](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.7.1...v0.7.2) - 2026-10-07

### Changed

- Модуль **TTS** (`/tts`): UI как у Twitch TTS — hero со статусом и кнопкой вкл/выкл, сетка аудио/движок/playback/голос, тест-фраза в той же секции, переназначение голосов и активность отдельными блоками; окно **960×675**.
- Модуль **Twitch** (`/twitch`): окно **960×675** (как главное −25%), горизонтальная вёрстка. Включение модуля кнопкой как у VR; **Озвучивать чат** и **SteamVR HUD** — галочки. Убран длинный подзаголовок и подсказки OAuth/каналов под полями. Аудиовыход над движком TTS; язык и мин. длина — в колонке озвучки. Фильтры и «Дополнительно» — спойлер на всю ширину в две колонки.
- Twitch TTS: фильтр озвучки чата — **все сообщения** или **только выделенные** (награда Channel Points «Highlight My Message», IRC `msg-id=highlighted-message`; достаточно `chat:read` у токена, читающего чат).
- TTS / Twitch: движки **gTTS (браузер)**, **gTTS (Python)** и **WinRT** с выбором голоса; **переназначение по языкам** (`lang_voices`) — отдельный спойлер на всю ширину (язык | движок | голос | ×), не внутри «Фильтры».

### Added

- UI-локаль **немецкий (de)** для dashboard, worker, overlay, TTS, Twitch, Local ASR / VR-модулей и NSIS-установщика (автовыбор при Windows de-DE).
- `GET /api/tts/voices?provider=` — каталог голосов/языков для выбранного движка TTS.

### Fixed

- OBS overlay: при закрытии/убийстве приложения субтитры очищаются без обновления Browser Source (`/live` + idle seed при старте); после рестарта приложения текст снова появляется по WebSocket без ручного refresh источника.
- Фильтр мата: единый словарь целых слов и вариантов EN/RU/JA/KO/ZH (`source_text_builtin_pairs.json`), сверка только по ним — без побуквенных/stem-корней внутри слов (в т.ч. CJK-композиты).
- Фильтр мата (все языки): маска по длине — **4+** букв → первая и последняя (`fuck`→`f**k`); короче 4 → только первая (`бля`→`б**`, `くそ`→`く*`).
- Twitch: тестовая фраза озвучивается при выключенной галочке «Озвучивать сообщения чата» и больше не копит очередь до её включения.
- Модули (дашборд): бейджи TTS / Twitch / VRChat / SteamVR HUD обновляются в realtime при включении/выключении и смене состояния (живой `runtime_update` больше не перекрывался устаревшим `/status`; в коалесцинг статуса добавлены поля модулей).
- Навигация: длинные подписи (в т.ч. DE **Übersetzung**) переносятся на две строки вместо обрезки «…».
- TTS: строки перевода в «Что озвучивать» — локализованные названия языков и слотов вместо сырого `translation_N · tl=xx`.

## [0.7.1](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.7.0...v0.7.1) - 2026-09-09

### Fixed

- VRChat Chatbox: длинные фразы (>144 символов / >9 строк) больше не обрезаются — текст режется на несколько OSC-пакетов и уходит последовательно с `min_interval_ms` (чтобы не ловить временный бан VRChat).

### Added

- Twitch EventSub: активации **Channel Points** (кастомные и автоматические награды) — как системные алерты (фоллоу / саб / …), в т.ч. в SteamVR HUD при `forward_to_vr_overlay`. Нужен scope `channel:read:redemptions` (перевыпустите Broadcaster-токен).

## [0.7.0](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.6.5...v0.7.0) - 2026-09-02

### Added

- Модуль **VRChat Chatbox OSC** (`/vrchat`) — финалы пайплайна в Chatbox. Настроил → **Включить вывод** → окно можно закрыть. **KAT нет.** OSC `127.0.0.1:9000` / `9001`; лимит **144** символа / **9** строк; что отправлять — как OBS CC; пауза по MuteSelf / AFK; автоочистка Chatbox (по умолчанию **5 с**). **Тест соединения** / **Отправить тест**. Config: `user-data/modules/vrchat/config.toml`.
- Модуль **SteamVR OpenVR HUD** (`/vr-overlay`) — субтитры только для носителя, отдельно от Chatbox VRChat. Привязка к HMD, контроллеру (запястье ~12 см / ладонь / сверху) или миру; поза запоминается по origin; скругление панели (по умолчанию **16**). Что показывать — исходник и включённые линии перевода. Опциональная панель **Twitch chat** (портрет **480×900**, по умолчанию левый контроллер): бейджи, цвет ников, `display (login)`; саб / рейд / чир только у Broadcaster. **Запустить/Остановить SteamVR** из модуля. Включил → окно можно закрыть. Только PCVR. Config: `user-data/modules/vr-overlay/config.toml`.
- Модуль **Twitch** (`/twitch`) выделен из TTS: IRC, EventSub (фоллоу / саб / гифт / рейд / чир), OAuth стримера, фильтры, chat и event TTS независимо от озвучки субтитров. Хватает Broadcaster-токена; доп. каналы и токен бота необязательны (на доп. каналах — только чат). Пересылка сырого чата в SteamVR HUD — `forward_to_vr_overlay` (нужны оба тумблера). Включил → окно можно закрыть; автоподключение при старте. Config: `user-data/modules/twitch/config.toml`. HTTP `/api/twitch/*`.
- Субтитры: скорость прокрутки overflow (`overlay.scroll_speed_px_per_sec`, по умолчанию **48**, **12–120**). После обновления перезагрузите Browser Source.
- Настройки: **Сбросить к заводским** — профиль `default` и конфиги TTS / Twitch / Local ASR / VRChat / SteamVR HUD. Профили сохраняют тот же полный снимок; загрузка применяется сразу.
- Модули: компактные квадратные карточки (иконка / статус / Открыть) + «?»; логотипы NVIDIA (Local ASR / Parakeet), VRChat и SteamVR.

### Changed

- Замена слов: маска `fuck`→`f**k`, `whore`→`w***e` (первая и последняя буква); формы с `*` не переписываются.
- С **0.7.0** лицензия приложения: Copyright © 2026 Kiriuru. Все права защищены. См. [LICENSE](../LICENSE).
- Статус-бар Эфира закреплён на **всех** вкладках: полный KPI на Эфире, сжатая полоска на остальных.
- «Вписывать субтитры в окно OBS» → **«Прокручивание субтитров»**.
- Тема UI: галерея пресетов (применение **только по клику**), пресет **GTA 6**. Длинные подсказки — за кнопкой **?**.
- Google Web (`google_web`): шлюз `translate-pa.googleapis.com/v1/translateHtml` вместо gtx (`429`/`sorry`). Burst 429 смягчён интервалом по провайдеру; общий **Максимум параллельных задач** — главный лимит.
- Модуль **TTS** (`/tts`) — только озвучка субтитров (нужны Live **Старт** и Enable). Закрытие окна не глушит речь. Twitch OAuth redirect по-прежнему `/tts`.

### Fixed

- Главное окно сразу открывается с bootstrap на `/live`. Leftover `running` после kill — **info**, не WARN, если PID уже мёртв.
- Закрытие окна модуля уничтожает WebView2; сервис без окна живёт только пока модуль **включён**.
- Установщик не копирует dev-остатки из `bin/` (скрипты TTS, распакованные Google Fonts, zip-метаданные). Upgrade сначала чистит `bin/modules` и `bin/fonts`.

## [0.6.5](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.6.4...v0.6.5) - 2026-08-20

### Added

- OBS overlay: субтитры сидят на **верхней** границе Browser Source и растут **вниз**. Каждая линия (исходник + до 4 переводов) остаётся **крупной** и **прокручивается отдельно**, если не влезает. Галочка **«Вписывать субтитры в окно OBS»** на вкладке Субтитры (`overlay.fit_to_box`, по умолчанию вкл.). После обновления **перезагрузите** Browser Source (cache-bust `?v=20260820f`).

### Removed

- Провайдер перевода `microsoft_edge` (Microsoft Edge Translate без ключа). Анонимный Edge-путь Microsoft окончательно мёртв (HTTP 404). Существующие конфиги миграционно переводятся на `bing_translator` (тоже без ключа) при load/save; `public_libretranslate_mirror` теперь тоже мапится на Bing.

### Fixed

- Local ASR: прогрев на чистой установке больше не падает после скачивания ORT/CUDA в той же сессии. ONNX Runtime теперь инициализируется при warm-load (не сразу после zip ORT), повторно пробует неудачный первый `init` и регистрирует извлечённые папки CUDA/ORT в DLL search path до загрузки.
- Browser Web Speech: после длинной паузы stall/hot-mic rearm больше не делает `stop()` на первых словах следующей фразы (и continuous, и overlap). Таймер stall — **текущий** mic-hot streak, а не время с последнего ASR-результата.

## [0.6.4](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.6.3...v0.6.4) - 2026-08-08

### Added

- Компактный Browser Speech worker: чекбокс на Эфире `asr.browser.compact_worker_ui` открывает `/google-asr-compact` в Chrome `--app=` (без адресной строки) с урезанным UI (статус, Старт/Стоп/Сохранить, язык, advanced-чекбоксы, только Live Partial Text).

### Fixed

- OBS CC: realtime partials (`source_live` / translation live drafts) больше не отправляют весь накопленный текст — trailing window `timing.max_partial_caption_chars` (default **80**, `0` = без лимита) сдвигает **целыми словами**; final после live-partials тоже через то же окно (не дублирует полный текст); final без предшествующих partials — без обрезки. Pending `clear_after` / `final_replace_delay` больше не блокируют воркер: следующая фраза/partial отменяет sleep сразу.
- Browser Web Speech continuous: убраны многосекундные дыры при живом микрофоне — stall/rearm **9 с** (cold-start **4.5 с**); `mic_silent` больше не маскирует `web_speech_stalled`; recovery через `stop()` (не abort), чтобы не рвать фразы на мелкие куски.
- Browser Web Speech overlap: silence rearm **8 с** (было 2.5 с) + `stop()`, при горячем mic — **3 с**; forced-final floor **8 с**; orphan interim на active `onend`; stale soft-join partial не блокирует rearm.
- Browser Web Speech overlap: soft-join фразы через handoff (один `client_segment_id` до ~**1.8 с** тишины ASR или **450** символов); buddy shadow flush на handoff; soft-final не blank’ает UI; удержание display при ужимании той же interim-hypothesis.
- Worker settings (`continuous` / interim / force-finalization): Start/Save из dashboard больше не затирают эти поля устаревшим snapshot — deep-merge `asr` + omit worker-only keys. Язык распознавания по-прежнему сохраняется из main UI.

## [0.6.3](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.6.2...v0.6.3) - 2026-08-05

### Added

- In-app автообновление через официальный `tauri-plugin-updater` (бесплатная minisign-подпись, без платного Authenticode): баннер **Установить обновление** → скачивание/установка NSIS → relaunch; `latest.json` на GitHub Releases; ключи в `secrets/` (gitignored).
- Единый релизный контур updater: `npm run version:bump` → `npm run release` (`build-release.ps1` + `release:github`); GitHub-safe имена артефактов; `scripts/updater-release-lib.mjs`.
- Провайдер перевода `**bing_translator**` (Bing Translator, без API key) — `bing.com/translator` → `ttranslatev3`.
- Стиль → выбор шрифта: кастомный `FontFamilyPicker` — каждая строка списка рендерится в своём шрифте; названия на английском, метки алфавитов в родных письменностях (`Latin`, `Кириллица`, `日本語`, `中文`, `한국어`).

### Changed

- Browser worker: idle watchdog rearm при видимом окне — **15 с** без transcript (было 30 с), быстрее восстановление после «тихого» stall Web Speech.
- Стиль → выбор шрифта: метки алфавитов больше не переводятся через UI-локаль — всегда в соответствующем скрипте, чтобы было видно покрытие CJK/latin-only шрифтов.
- Desktop updater: NSIS-установщик кладётся в корень install/project (не в `%TEMP%`); хвосты удаляются при следующем запуске после успешного обновления (или сразу при неудачной попытке).
- NSIS upgrade: перед копированием ресурсов сносятся shipped-деревья `$INSTDIR\bin\{dashboard,worker,tts,local-asr,vrchat,vr-overlay,overlay,fonts,modules}` (и то же под `resources\bin`), чтобы сиротские Vite content-hash файлы и прочий мусор прошлых сборок не копились при обновлении; `user-data/` и `logs/` не трогаются.
- TTS sidecar: `build_runtime.py` собирает Nuitka во work-tree и в runtime кладёт только `google_tts_fetch.exe`; `npm run scrub:shipped-bin` (в `build-release.ps1`) не даёт упаковать `*.build` / `runtime/build`.
- Docs / UI: `microsoft_edge` помечен как ненадёжный — анонимный Edge-путь Microsoft может отвечать **HTTP 404**; при сбое предпочтительны Bing / Google Web.

### Fixed

- OBS overlay: entrance-эффекты снова читаются — старт opacity снижен с ≥0.85; первый (длинный) ASR-partial больше не теряет `fade`/`blur_in`/`glow` из‑за лимита 12 символов (лимит только на mid-phrase burst); glow усилен + `text-shadow` fallback для CEF; cache-bust `?v=20260805c`.
- OBS overlay: финальный перевод после live-draft больше не переигрывает entrance (в т.ч. при смене текста draft→final / дубле final) — иначе fade/glow с opacity 0 «ломали» уже нарисованный шрифт; cache-bust `?v=20260805d`.
- Loopback API: session token больше не вшивается в HTML `/`, `/tts`, `/local-asr`, `/vrchat`, `/vr-overlay`, `/google-asr`, `/google-asr-compact` (раньше любой локальный браузер мог управлять `/api/*`). Сам HTML теперь тоже требует bootstrap/cookie (иначе 401); без сессии `/tts` отдаёт только минимальный Twitch OAuth shell. Launch URL Tauri/Chrome несут одноразовый `bootstrap`; Twitch `oauth-complete` требует CSRF `state`. Не-loopback WebSocket нужны с `loopback_token` (localhost OBS/worker без изменений).
- TTS: настройки применяются надёжнее — flush debounce при `pagehide`/blur, Twitch rate/volume debounce на `oninput`, очистка очереди+prefetch при смене provider/playback mode; в UI — `speech.max_queue_items` и `speak_chat`.
- Twitch emotes: IRC `emotes` индексы применяются до trim; lexical strip снимает эмоуты с пунктуацией (`Kappa!`, `(OMEGALUL)`); добавлен источник **FFZ** (FrankerFaceZ); Clear queue останавливает playback и сбрасывает prefetch.
- Twitch OAuth: при отмене авторизации в браузере (`?error=access_denied`) показывается минимальная страница, ошибка уходит в TTS-модуль приложения через bridge — полный UI `/tts` в браузере не монтируется.
- OBS CC (`send_translation_partials`): финальный перевод больше не теряется в `CompletedWithPartial` (раньше live-draft следующей фразы перехватывал payload); pending `clear_after` отменяется при появлении следующего draft, чтобы не стирать растущий текст.
- OBS CC: режимы `translation_1…4` выбирают слот по `slot_id`, а не N-ю видимую линию — иначе при `translation_1`+`translation_3` и output `translation_3` финалы не уходили (особенно с выключенными live-partials).
- OBS CC: dedupe финалов по `completed_sequence` (не по sequence активного partial) — иначе sticky completed при keep_completed засорял очередь и дропал фразы; sticky republish того же текста после `clear_after` не обходит `avoid_duplicate_text`; payload-очередь коалесцирует только sticky/draft-кадры и сохраняет разные completed finals (важно при realtime-переводе с выключенным OBS live-partial).
- Установщик / релизный пакет: промежуточная папка Nuitka `google_tts_fetch.build` (~13 MB) больше не попадает рядом с sidecar и не остаётся после апдейта; сиротские hashed-ассеты worker/dashboard/tts/local-asr вычищаются при upgrade.
- OBS overlay: мерцание линий live-partial перевода — `is_live_draft` прокидывается в renderer, draft MT идёт по transient/fast-path (как source); смена completed-текста патчится in-place без remount; entrance-эффекты стартуют с opacity ≥0.85; preview дашборда использует ту же OBS paint-policy (`obsPaintPolicy`); coalesce ~40 ms при видимых drafts; glow без `color-mix` для старого OBS CEF.
- UI-локаль: подписи слотов стиля («Translation 1 · Russian») и опции OBS Output mode обновляются сразу при смене языка интерфейса, без перезагрузки страницы; то же для бейджей Modules и лейблов полей провайдера в Translation.
- Проверка обновлений: dashboard больше не дублирует force-опрос GitHub при старте (использует результат runtime startup check).
- Стиль → выбор шрифта: выпадающий список с непрозрачным фоном (glass-токены просвечивали поля под списком).
- Стиль (базовый и оверрайд слота): все поля (шрифт, цвета, выравнивание, эффект, метрики) снова обновляются в UI сразу после изменения — без перезагрузки dashboard (Svelte 5 + реактивный `resolveStyleFields`).

## [0.6.2](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.6.1...v0.6.2) - 2026-08-02

### Added

- Neon-стиль (OFL) в `bin/fonts/`: **Tilt Neon**, **Audiowide**, **Monoton**, **Neonderthaw** (латиница). **Neon Tubes** (FontStruct) — non-commercial, в продукт не кладём; трубчатый аналог — Tilt Neon. Для кириллицы/CJK neon-стеки уже закрывают **Unbounded** / **Exo 2**, **Reggae One** / **Mochiy Pop One** / **Yusei Magic**, **ZCOOL KuaiLe**, **Gugi**.
- Почищен каталог `bin/fonts/`: убрано ~49 почти-дубликатов (~41 MB) — старые workhorse-близнецы (Roboto, JetBrains Mono, Source Code Pro, Bebas Neue, …) и creative-клоны (horror twins, Londrina/Bungee outline, огромные Stylish/QingKe, …); оставлен различимый creative/texture pack.
- Восемь креативных built-in пресетов из нового пака: **Titan Gothic**, **Dirt Grunge**, **Spray Street**, **Glitch Neon**, **Pixel Arcade**, **Brush Ink**, **Military Stencil**, **Metal Horror**. Каталог пресетов теперь из `crates/voicesub-config/data/builtin_style_presets.json` через `include_str!`.
- Креативные шрифты субтитров в `bin/fonts/`: латиница (**Press Start 2P**, **Silkscreen**, **Lobster**, **Pacifico**, **Righteous**, **Bungee**, **Fredoka**); латиница+кириллица (**Russo One**, **Caveat**, **Philosopher**, **Neucha**, **Yeseva One**, **Marck Script**, **Bad Script**, **Poetsen One**, **Rubik**, **Nunito**, **Manrope**, **Onest**, **Unbounded**); японский (**DotGothic16**, **Yusei Magic**, **Hachi Maru Pop**, **Stick**); китайский (**ZCOOL KuaiLe**, **Ma Shan Zheng**); корейский (**Do Hyeon**, **Gaegu**, **Single Day**, **Poor Story**).
- Драматичные / anime-title шрифты (энергия «Атаки титанов»): JP+кириллица **Dela Gothic One**, **Rampart One**, **Reggae One**, **Train One**, **Zen Old Mincho Black**; JP **New Tegomin**, **Potta One**, **Chokokutai**; латиница horror/military **Metal Mania**, **Creepster**, **Nosifer**, **Eater**, **Butcherman**, **Pirata One**, **Black Ops One**, **Germania One**, **Cinzel Decorative**, **Keania One**, **Limelight**, **Unifraktur Cook**; кириллица display **Stalinist One**, **Kelly Slab**, **Poiret One**, **Ruslan Display**; KR **Gugi**, **Stylish**, **Yeon Sung**, **Dokdo**, **Song Myung**; CN кисть/display **Liu Jian Mao Cao**, **Zhi Mang Xing**, **Long Cang**, **ZCOOL QingKe HuangYou**.
- Текстурные / distressed / stencil шрифты: латиница+кириллица **Rubik Dirt / Distressed / Burned / Glitch / Wet Paint / Spray Paint / Marker Hatch / Moonrocks / Beastly / Broken Fax / Vinyl / Iso / Puddles**; латиница outline/stencil **Londrina Sketch/Outline/Shadow**, **Bungee Shade/Inline/Outline**, **Stardos Stencil**, **Wallpoet**, **Big Shoulders Stencil**, **Rock Salt**, **Permanent Marker**; JP кисть **Yomogi**, **Zen Kurenaido**; KR кисть/текстура **Nanum Brush/Pen Script**, **East Sea Dokdo**, **Bagel Fat One**.
- OBS CC: optional `timing.send_translation_partials` — live-partial переводы в режимах `translation_1…4` (throttle как у source); finals остаются fallback для LLM / провайдеров без partials.
- OBS панель: хинт о языках Twitch native CC (CEA-608/708 — надёжна латиница; кириллица/CJK → browser overlay).
- Шрифты CJK в `bin/fonts/`: **Zen Maru Gothic** (JP), **RocknRoll One** (JP display), **ZCOOL XiaoWei** (CN), **Black Han Sans** / **Jua** (KR); в списках шрифтов подписи алфавитов через `·` (`Oswald Bold · Latin`, `Noto Sans Regular · Latin · Cyrillic`, …).
- Пресеты со стеком под кириллицу получили CJK-фолбеки (soft: Zen Maru / ZCOOL / Jua; bold/HUD: RocknRoll / ZCOOL / Black Han Sans; anime: ZCOOL / Jua поверх Mochiy).

### Changed

- Idle-превью субтитров: вместо тегов `RU`/`JA`/… на линиях перевода показываются короткие фразы на всех поддерживаемых языках перевода — чтобы было видно, как шрифты ложатся на кириллицу, CJK и остальные скрипты.
- Стиль → оверрайды слотов: вкладки только для `source` и реально включённых линий перевода (как режимы `translation_*` в OBS), с языком в подписи.
- OBS панель: режимы `translation_*` показывают только активные линии Translation (с языком в подписи); неактивный выбранный слот помечается и при normalize сбрасывается в `disabled`.
- OBS overlay renderer разбит на ESM-модули: `bin/overlay/shared/js/subtitle-style/` (entry `index.js`) вместо монолита `subtitle-style.js`. Публичный API `window.SubtitleStyleRenderer` и fast/slow path без изменений поведения.
- Слоты стиля субтитров выровнены с лимитом **4** линии перевода: убран мёртвый `translation_5` из JS/Rust `LINE_SLOT_NAMES` и built-in presets; clamp `inferStyleSlot` → 1…4.
- Overlay i18n: `npm run i18n:bundle` пишет минимальный CEF-бандл (только `document.title.overlay`) вместо полного каталога dashboard (~193 KB → ~0.5 KB).

### Fixed

- Overlay stacked: фон/рамка строки снова обтягивает текст (как в `single` / `dual-line`), а не растягивается на всю ширину сцены.
- Idle-превью субтитров: смена выравнивания текста (и line gap) применяется сразу — fast-path обновляет CSS-переменные stage/row, а не только surface (без полной перезагрузки страницы).
- Idle-превью субтитров: исходная строка берёт образец в письме языка распознавания (`asr.browser.recognition_language` / `source_lang`), а не UI-локали — при Japanese + русском UI больше не показывается «Предпросмотр исходной строки».
- Browser Web Speech: убрано уведомление Chrome «Восстановить страницы?» / «Работа Chrome была завершена некорректно» на каждый перезапуск воркера — флаг `--hide-crash-restore-bubble` и сброс `exit_type`/`exited_cleanly` в изолированном профиле перед spawn (остановка воркера идёт через `taskkill /F`).
- Browser Web Speech: усилен launch Chrome под актуальный Stable (133+) — отключены `AllowAggressiveThrottlingWithWebSocket` + `BatterySaverModeAvailable`, добавлены `--disable-field-trial-config`, `--disable-hang-monitor`, `--audio-process-high-priority`.
- Browser Web Speech: задержка restart при `network` / `audio_capture` фиксированная (`network_reconnect_initial_ms`, по умолчанию 500 ms) — без экспоненциального роста до `network_reconnect_max_ms`.
- Runtime Diagnostics (Tools): снова показывает метрики перевода (`jobs started`, latency, provider) — summarized `translation_diagnostics` больше не затирает ключи `translation_*` в `metrics`; для Local ASR — live decode/partial/final counters, capture/EP вместо ложного `worker: Disconnected`.
- Runtime Diagnostics: опция `logging.runtime_metrics_enabled` (Tools, по умолчанию выкл.) — подробные метрики перевода/Local ASR и high-churn `diagnostics_update` только по запросу, чтобы не нагружать runtime при активном распознавании.
- Local ASR: снова работает перевод на русский (и другие языки) — ingest больше не помечает текст Parakeet языком `asr.browser.recognition_language` (например `ru-RU`), из‑за чего EN→RU выглядел как копия английской строки. При `source_lang=auto` Local ASR оставляет `auto` для MT; TTS по-прежнему мапит `auto`→`en`.
- Local ASR CUDA: при `int8` / `int8_smoothquant` decode остаётся на CPU (нет CUDA-ядер для integer-quant ops) — предупреждение в UI/логах; для GPU — **fp16** (~1.2 GB) или **fp32** (~2.5 GB). ORT `1.24.2` cuda13 при этом регистрируется нормально; обновление до 1.28 само по себе int8 на GPU не переносит.
- Local ASR: в каталог добавлен вариант **fp16** (`grikdotnet/parakeet-tdt-0.6b-fp16`) — лёгкий floating-point аналог int8 для CUDA.
- Local ASR: статус готовности модуля на главном дашборде (Modules badge + селектор на Эфире) обновляется сразу после setup / focus, без смены вкладки (`runtime_update` + refresh при фокусе).
- OBS Closed Captions: чип Live больше не краснеет при `stream_not_running` (OBS подключён, стрим ещё не начат); статус учитывает `connection_state`.
- OBS CC: сбой debug mirror (`SetInputSettings`) больше не блокирует native `SendStreamCaption`.
- OBS CC: `enabled` — master-gate для debug mirror (без него WS не открывается); hot path не ставит в очередь события при выключенном OBS.
- OBS CC: очередь не теряет `DelayedClear` при overflow; enqueue без гонки `try_lock`; быстрее опрос stream status (3 с), пока стрим неактивен.
- OBS панель: `connection_state` через i18n; partial-throttle UI в `source_live` и `translation_*`.
- Browser Web Speech continuous: при stall с orphan partial — commit без полного restart; grace stall 12 с; long-segment flush ≥450 символов; быстрее `watchdog_stall` / flush restart.

## [0.6.1](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.6.0...v0.6.1) - 2026-07-30

### Added

- Local ASR VAD: `speech_pad_ms` теперь реально применяется (удлиняет finalize + trailing pad); **text-aware silence hold** (`text_hold_enabled` / `text_hold_extra_ms`) не рвёт реплику на короткой паузе, если draft выглядит незавершённым (EN/RU/JA).
- Local ASR: опциональный backend **Silero VAD** (`vad.backend = silero`, порог `silero_threshold`); модель ~2 MB качается через `deps/download` `silero_vad`. Без модели — fallback на WebRTC.
- Опциональный **live-partial** перевод для классических MT (Google/DeepL/Azure и т.п.): перевод растущих ASR-partials без ожидания финала. LLM-линии всегда на final. По умолчанию выкл. (`translation.live_partial`).
- Провайдер перевода `**microsoft_edge**` (Microsoft Edge Translate) — без API key. Берёт анонимный JWT из `edge.microsoft.com/translate/auth` (кэш 7 мин в процессе, один refresh на `401`/`403`) и обращается к `api-edge.cognitive.microsofttranslator.com`, поэтому качество — настоящий Azure Translator.

### Changed

- Репозиторий на GitHub переименован в `[kiriuru/Kagevi-Subtitles](https://github.com/kiriuru/Kagevi-Subtitles)`. Проверка обновлений и ссылки на релизы используют новый slug (`DEFAULT_GITHUB_REPO`); конфиги с `kiriuru/VoiceSub` мигрируют при загрузке.
- `free_web_translate` переведён на `clients5.google.com/translate_a/t?client=dict-chrome-ex`. Раньше он был копией `google_web` с тем же URL `translate.googleapis.com`, то есть делил одну квоту и не мог служить fallback при throttle со стороны Google. Теперь три провайдера без ключа живут на трёх независимых хостах.
- Схема строк overlay: пункт «Компактный стек» убран из селекта пресетов (это был алиас → `stacked` + флаг compact, из‑за нормализации селект сразу откатывался). Компактность — отдельный чекбокс.
- Порядок строк субтитров: стрелки ↑/↓ у каждой строки вместо общей панели «Выше/Ниже».
- Число видимых строк перевода задаётся включёнными линиями в модуле Перевод; отдельная настройка «Максимум строк перевода на экране» убрана (`subtitle_output.max_translation_languages` выводится при normalize).
- Линии перевода ограничены **4** (`translation_1`…`translation_4`).
- Product rebrand to **Kagevi Subtitles** (Kagevi = main brand, Subtitles = sub-brand): UI, installer/`productName`, bundle id `com.kagevi.subtitles`, npm `kagevi-subtitles`, cargo bin `kagevi-subtitles`, loopback header `x-kagevi-subtitles-token` (previous `x-kagevi-voice-token` and legacy `x-voicesub-token` still accepted). Internal crates remain `voicesub-`*.
- Clippy: в workspace включён `clippy::pedantic = warn` (точечные allow на шумный docs/API/cast/style, чтобы CI `-D warnings` оставался зелёным); deny для async hygiene + `redundant_clone` сохранён.
- Единый источник версии: `voicesub-types::PROJECT_VERSION`; `scripts/sync-version.mjs` синхронизирует Cargo / package.json / tauri.conf.json / `src/lib/project-version.ts` (`npm run version:sync` / `version:check`).

### Fixed

- Overlay layout: пресеты `single` / `dual-line` снова кладут несколько элементов в один физический ряд (горизонтально). CSS раньше всегда ставил `flex-direction: column`, поэтому «одна строка», «две строки» и «стек» выглядели одинаково. Смена пресета больше не застревает в fast-path без перестройки DOM.
- TTS: исходный текст снова озвучивается в режиме Local ASR — ingest больше не оставляет `source_lang=auto` (Google TTS `tl=auto` молчал); берётся `asr.browser.recognition_language` или `en`. Web Speech не затрагивался (worker уже слал конкретный язык).

### Removed

- Провайдер перевода `public_libretranslate_mirror`. Все публичные инстансы LibreTranslate без ключа сейчас офлайн или отклоняют API-трафик — поставляемый по умолчанию `translate.fedilab.app` отвечает `403 Request forbidden by administrative rules` на уровне edge, независимо от заголовков. Существующие конфиги миграционно переводятся на `microsoft_edge` (тоже без ключа, поэтому API key внезапно не требуется) и при save, и при legacy import.

## [0.6.0](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.5.5...v0.6.0) - 2026-07-18

### Added

- Шрифты в `bin/fonts/`: **IBM Plex Mono**, **IBM Plex Serif**, **Source Code Pro** — для dual-script пресетов и кириллицы.
- Эффекты субтитров `pulse` и `reveal`.
- Тема UI: выбор шрифта интерфейса (`ui.font_family`) — применяется к dashboard, Web ASR, TTS и Local ASR через `ui_config_sync`.
- Диалог «О VoiceSub» (credits) из аватара в nav rail.
- Встроенная **Помощь**: quick-start чеклист и тематические карточки (распознавание, перевод, субтитры, стиль, OBS, инструменты) вместо сплошного prose.
- Модуль **Local ASR** (`/local-asr`) — офлайн Parakeet TDT через ONNX Runtime (CPU / опционально CUDA), wizard установки, карточка Modules с badge ready / CPU / CUDA.
- Режим Live `local_parakeet` при `ready` модуля (in-process mic + VAD + decode; без Chrome Web Speech worker).
- Protected HTTP API `/api/asr/local/*` — status, config, deps, загрузка модели, EP probe, список mic, test bench.
- Настройки модуля в `user-data/modules/local-asr/`; `asr.mode` проекта — в `user-data/config.toml`.
- Crate `voicesub-partial-emit` (политика partial `word_growth`) в существующий путь subtitle / translation / overlay.
- Пресеты latency `low` / `balanced` / `quality`, hallucination filter, emit telemetry, checklist setup (deps → model → mic test → final).
- Китайские провайдеры перевода с бесплатными квотами: `baidu_translate`, `youdao_translate`, `tencent_tmt` и `caiyun_translator` (zh/en/ja); всего **17** провайдеров, группа **China / Free-tier** в dashboard (i18n hints/status).
- Кнопка «Открыть сайт провайдера / API-ключи» у облачных провайдеров (Google, Azure, DeepL, OpenAI, OpenRouter, LibreTranslate, Baidu, Youdao, Tencent, Caiyun и др.; локальные LLM без ссылки).
- LLM: галочка **Override default subtitle prompt** (скрываемый custom prompt) для OpenAI / OpenRouter / LM Studio / Ollama.
- OpenAI: кнопка **Show models** — живой список через `POST /api/openai/models` (официальный `/v1/models`, фильтр chat-моделей); curated list обновлён по каталогу OpenAI 2026 (`gpt-5.6-`*, `gpt-5.4-*`, …); галочка **Show all chat models**.
- LM Studio: кнопка **Test connection** — проверка `base_url` и загрузка списка моделей.
- Installer `VoiceSub_0.6.0_x64-setup.exe`.

### Fixed

- Окно TTS (и Local ASR): снова `async` Tauri-команды для `WebviewWindowBuilder::build` — sync IPC вешал всё приложение на Windows (WebView2).
- Local ASR: `max_segment_ms` снова **5500** (как в UI / SST). Значение **120000** из пресетов/дефолта не давало force-final — партиклы росли минутами без Final при «липком» WebRTC VAD; при загрузке конфига ровно `120000` лечится обратно в `5500`.
- Local ASR / runtime idle CPU: heartbeat больше не гоняет полный `env_check` (скан CUDA/DLL) на каждом тике — `diagnostics()` и `GET /api/asr/local/status` используют кэш статуса; поиск DLL индексирует каталог один раз; перечисление микрофонов в `spawn_blocking`; окно Local ASR откладывает mic list до первой отрисовки; dialog open/close без re-entrancy spin.
- Local ASR: утечка памяти/CPU WebView2 при открытии модуля — `setLocale` стал идемпотентным (иначе `sst:locale-changed` + BroadcastChannel зацикливались); модуль больше не подключается к `/ws/events` для UI sync (хватит Tauri IPC).
- TTS: то же — отключён `/ws/events` для UI sync (IPC уже шлёт `ui_config_sync`); locale sync идёт через `applyDashboardLocale` / идемпотентный `setLocale` (утечки как у Local ASR не было за счёт guard, но WS зря принимал overlay/runtime).
- Main dashboard: той же утечки нет (publisher UI sync, без subscribe/`sst:locale-changed` loop; `ui_config_sync` в store игнорируется); `applyUiFromConfig` пропускает повторное применение theme/locale/sync, если presentation signature не менялась.
- Старт/выход: `env_check` больше не блокирует создание Local ASR service (CUDA Toolkit bin scan); DLL lookup снова сначала проверяет прямой путь; dashboard применяет settings/theme до ожидания runtime status; last-known theme из localStorage до HTTP.
- Инструменты и данные: корректный сброс success/error; подтверждение load/overwrite профилей; запрет удаления `default`; валидация имён; предупреждение при импорте redacted config; disable import при busy; статус Local ASR; убран дубль stale-dropped; полное логирование применяется live после Save (без ложного «нужен перезапуск»); save/delete не показывают success, если не удалось обновить список профилей; `diagnostics_update` сохраняет `local_module` / `active_mode`; модальное окно success/error объясняет, куда сохранился файл (Downloads / `user-data/exports` / `user-data/profiles`).
- Профили: seed/upgrade sparse `default.json` из полных factory defaults; отклонение зарезервированных имён Windows.
- Экспорт diagnostics: уникальные имена `diagnostics-{secs}_{ms}.zip`; хранение последних 12 ZIP (prune best-effort, экспорт не падает из‑за очистки); понятные HTTP-ошибки delete/export.
- Docs: профили — `{name}.json` (не `.toml`); retention diagnostics ZIP задокументирован.
- Dashboard: смена чекбоксов/селектов больше не сбрасывает размер и позицию окна (resize+center только при смене `ui.layout`).
- Смена языка UI сохраняет текущий in-memory конфиг (не затирает импорт/профиль через `lastSavedConfig`).
- Web Speech advanced settings больше не форсят `asr.mode = browser_google`.
- OBS overlay: stale-guard активируется после загрузки module-скрипта; таймеры runtime-gone не копятся.
- Browser worker: autostart timer и lifecycle listeners очищаются в `destroy()`.
- Scroll-spy секций использует scroll-контейнер shell; вкладка Subtitles сразу открывает панель с верхними вкладками Субтитры/Стиль (без промежуточного hub).
- Иконки основных вкладок (nav rail / bottom nav) увеличены ~15%.
- Скролл TTS / Local ASR / Web Speech worker: `overflow: hidden` только у dashboard standard shell (не глобально на `html/body`).
- Local ASR: кнопки «Закрыть» (setup) и «Проверить снова» в стиле остального UI.
- Диалоги на тёмной теме: читаемый контраст (runtime «Подробнее», credits, Local ASR status/alert/setup) — `color-scheme` + явный цвет текста вместо UA `CanvasText`.
- Тема UI в Local ASR и TTS применяется сразу без «Сохранить» (IPC + WS fallback); i18n для `style.ui_theme.font` / `font.default`.
- Browser Google ASR lifecycle:
  - ошибка launch Chrome сбрасывает `runtime_running` и останавливает browser speech ingest (как у Local ASR);
  - PID tracking / `browser-worker.pid` очищаются только если Chrome реально мёртв; живой процесс после failed `taskkill` сохраняется для orphan reap;
  - IPC `launch_browser_worker` пишет PID в общий оркестратор и убивает предыдущий worker (без второго orphan Chrome);
  - старт Local ASR сначала reap leftover Chrome;
  - `generationId` бампается на каждом controlled start; отмена pending restart — через `stopEpoch` (user/control stop);
  - при замене WS-транспорта outbound предыдущего соединения дропается **без** `stop` (не убивает recognition на reconnect).
- **Замена слов (до перевода):** кэш Aho-Corasick/regex; CJK при дефолтном whole-words; корни; маска вида `fuck`→`f*ck` (не `***`); `f*ck` не разворачивается обратно. Субтитры/lifecycle без изменений.
- IPC ACL: `get_loopback_api_token` снова allowlisted (fallback без HTML injection).
- `runtime-event`: `listen` → buffer → snapshot → drain (live не затирается stale snapshot); dashboard snapshot предпочитает `overlay_update`; TTS snapshot только `runtime_update` + `twitch_connection_update`.
- `tts-speech-activity` / `playback-finished` — только `emit_to(tts)` (не global emit в main/local-asr).
- Twitch chat → `RuntimeEventBus` only (не флудит OBS `/ws/events`); connection updates по-прежнему в hub для replay.
- Lag-resync: pending-очередь (последний sync не дропается); coalesced overlay discard на `Lagged`, чтобы таймер не откатил UI после snapshot.
- Имя `Jet Brains Mono` выровнено с каталогом шрифтов; алиас `JetBrains Mono` при нормализации.
- OBS overlay сохраняет `style_slot` / `slot_id`; dashboard preview вызывает `disposeRenderContainer` при `render().empty`.
- Рендерер: `colorToRgba` (named/`rgb()`/`#rrggbbaa`); emoji по code-point; whitespace-only отфильтрованы; `inferStyleSlot` + `slot_id`; fast path не трогает disconnected surface.
- LM Studio / Ollama: JIT-загрузка модели больше не обрывается дефолтными 10s (`Engine protocol startup was aborted` / `Model is unloaded`); для local providers floor таймаута **≥120s**, в запрос LM Studio добавлен `ttl`.
- Кнопки setup-ссылок открывают системный браузер (allowlist `open_external_https_url` расширен хостами консолей провайдеров).
- Baidu Translate: POST form-urlencoded вместо GET; маппинг `sv` → `swe`; Youdao корректно читает числовой `errorCode`.
- Persistent-кэш перевода больше не затирается при каждом старте runtime; при неизменённых настройках переживает рестарт.
- Диспетчер перевода не утекает по `active_jobs` при повторном submit того же sequence; overflow очереди не держит dispatcher lock через relevance-проверки.
- Live apply настроек перевода ждёт engine lock (API keys / lines не пропускаются молча) и обновляет лимиты concurrency провайдеров.
- HTTP-таймауты перевода уважают `timeout_ms` (per-request timeout проведён через все провайдеры).
- Readiness-проба local LLM принимает hostname вроде `localhost` (DNS), а не только IP.
- Preview supersession устойчив к edge-case со счётчиками generation; short-circuit empty/identical-lang больше не помечается ложным cache hit.

### Changed

- Rust: workspace lints + `clippy.toml` (MSRV 1.85) — deny `unused_async` / `await_holding_lock` / `await_holding_refcell_ref` / `redundant_clone` (pedantic-light); CI `clippy -D warnings` снова зелёный.
- Async hot paths: start/stop runtime — Chrome kill/launch и Local ASR start/stop через `spawn_blocking`; ошибка save config отпускает write-lock до status/broadcast; translation final отпускает mutex контроллера до enqueue; Local ASR unload/init ORT и zip extract — вне Tokio worker.
- Панель стилей: компактная сетка числовых полей; выравнивание и эффект в одной строке.
- Каталог built-in стилей пересобран (**20** пресетов): тематические dual-script стеки (Film Noir, Retro Terminal, Fallout, Anime Stream и др.); однотипные тёмные плашки сведены к **4 материалам** — Max Contrast, Podcast Subtle (пергамент), Glass Frost (молочный лёд ~44%), Twitch Lower-Third (`#9146FF` + Oswald). Удалены `sakura_soft`, `minimal_mono`, `editorial_news` (миграция → `meeting_soft` / `glass_frost` / `dark_cinema`).
- **Retro Terminal**: кириллица через **IBM Plex Serif Regular**.
- Latin-only лица в `/project-fonts.css` объявляют `unicode-range`, чтобы кириллица шла в следующий face стека (Plex / Ubuntu / Noto / Comfortaa…).
- Толщина обводки: шкала **ASS/Aegisub 0–4 px** (шаг 0.1).
- Эффекты: `fade` только opacity; `glow` из цвета заливки; на OBS partials тяжёлые `blur_in`/`glow` упрощаются до `fade`; учёт `prefers-reduced-motion`.
- Tauri IPC capabilities разделены по окнам: **main** (полный shell), **tts** (playback/Twitch/snapshot), **local-asr** (token + allowlisted URLs).
- TTS: HTTP poll `/api/runtime/status` только при мёртвом `runtime-event`; speech-context poll реже при живом IPC (focus по-прежнему обновляет сразу).
- Browser Speech worker — **только Google Chrome** (`/google-asr`): удалён маршрут `/google-asr-edge`; import `browser_google_edge` → `browser_google`; orphan reap только для `chrome.exe`.
- CPU affinity browser worker — **opt-in** (`VOICESUB_BROWSER_AFFINITY` / `VOICESUB_BROWSER_AFFINITY_MASK`), по умолчанию выкл.
- `runtime-event` routing: окно **local-asr** получает `ui_config_sync` (живая тема/локаль/шрифт); `/ws/events` реплеит последний `ui_config_sync` при подключении.
- Тексты Помощи обновлены под Local ASR / Modules / замену слов; i18n HelpPanel реактивен к смене локали.
- Документация и wiki: Local ASR отмечен как shipped; Technical Architecture §18 описывает модуль.
- Импорт SST JSON сохраняет `local_parakeet`; legacy `local` / experimental по-прежнему → `browser_google`.
- Потолок `timeout_ms` / HTTP client для перевода: **300s** (было 60s); UI Settings и config normalize синхронизированы.
- Путь persistent-кэша перевода — `user-data/translation-cache/` (legacy `user-data/cache/translation_cache.json` копируется один раз при апгрейде).
- Ключи кэша хешируют исходный текст; flush кэша при drop engine; `used_default_prompt` / `override_prompt` для LLM-провайдеров.
- DeepL мапит UI-коды языков (`en`/`zh-cn`/`pt`, …) в API targets и выбирает Free vs Pro URL по ключу (`:fx` → free).
- Google Cloud Translation v3 раскрывает короткие model id в full resource names; добавлены i18n-лейблы настроек Google v3.
- Azure / LibreTranslate мапят китайские UI-коды (`zh-Hans`/`zh-Hant`, `zh`/`zt`); readiness показывает soft-warnings для пустого Azure region и публичного LibreTranslate.

### Security

- Tauri IPC ACL least-privilege: `main` — только shell (token, snapshot, layout, open module windows, URL openers); TTS-команды только у окна `tts`; убраны мёртвые `launch_browser_worker` / `voicesub_version` / `tts_play_audio` / `tts_stop_channel`; deny frontend `emit`/`emit-to`; без `create-webview-window` на dashboard.

## [0.5.5](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.5.4...v0.5.5) - 2026-06-26

### Added

- Отдельный Tauri IPC pump с trailing-edge коалесингом dashboard `overlay_update` (по умолчанию 90 ms; `VOICESUB_OVERLAY_IPC_MIN_INTERVAL_MS`; `0` — выкл.). OBS `/ws/events` по-прежнему получает каждый кадр.
- Метрики bus lag и overlay IPC coalescing в `/api/runtime/status`.

### Changed

- Lifecycle субтитров выполняется до WS/IPC fanout; broadcast partial `transcript_update` — async, ingest не блокируется.
- Lock-free WS `global_sequence`; более безопасный debounced snapshot resync после bus lag.
- Dashboard пропускает частый HTTP poll runtime при активном Tauri IPC (остаётся safety-net 30 s).

### Fixed

- Ошибки Web Speech `audio-capture` — автоповтор с экспоненциальным backoff вместо полной остановки распознавания.

## [0.5.4](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.5.3...v0.5.4) - 2026-06-21

### Added

- Per-window маршрутизация Tauri `runtime-event` (dashboard vs окно TTS).
- Leading-edge коалесинг partial `transcript_update` (по умолчанию 90 ms; `VOICESUB_TRANSCRIPT_PARTIAL_MIN_INTERVAL_MS`).
- Browser worker: reap осиротевшего PID при старте; flush длинных сегментов после монологов; hardening overlap ASR handoff.
- Расширенные настройки Web Speech в dashboard; диагностика ingest latency при полном логировании.

### Changed

- Live subtitle WebSocket fanout — только `overlay_update`; ASR — только `transcript_update`.
- `subtitle_payload_update` — только Tauri IPC snapshot/replay (не публикуется на `/ws/events`).
- Приоритет процесса browser worker — `ABOVE_NORMAL_PRIORITY_CLASS`.
- Диагностические timestamps — строки RFC 3339 вместо epoch seconds.
- Громкость TTS до 150%; фильтры Twitch-чата (mentions, digits, links) и hardening IRC reconnect.
- Очистка deprecated ключей timing lifecycle субтитров в config.

### Removed

- Дублирующие live broadcast: `transcript_segment_event` и `subtitle_payload_update` на `/ws/events`.
- JS queue pump TTS-модуля и deprecated TTS IPC.

### Fixed

- Корректность HTTP/WS fanout; лог Twitch-чата в модуле TTS.
- Надёжность TTS pipeline (prefetch, config I/O, порядок audio-chunks).

## [0.5.3](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.5.2...v0.5.3) - 2026-06-17

### Added

- Завершение loopback API auth для protected `/api/*` (`x-voicesub-token`).
- Проверка обновлений через GitHub Releases (`POST /api/updates/check`) и баннер в dashboard.
- Навигация Material 3 на dashboard.
- Диагностика background-tasks на HTTP status.

### Changed

- UI Browser Speech worker; loopback/стили TTS-модуля; автопереподключение Twitch IRC.
- Toolchain edition **Rust 2024**; CI и commit-convention docs.
- Миграция: для protected HTTP helpers dashboard нужен loopback token (trusted pages инжектят `window.__VOICESUB_API_TOKEN__`).

### Fixed

- Hardening логирования OBS overlay (follow-up).
- Чистка мёртвого кода и неиспользуемых i18n-ключей.

## [0.5.2](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.5.1...v0.5.2) - 2026-06-14

### Added

- Loopback API auth + проверки overlay liveness.
- Rust TTS speech pipeline на hot path; улучшения RuntimeEventBus snapshot.
- Стабильность запуска browser worker и telemetry overlap / browser-trace.

### Changed

- Алгоритм отправки OBS Closed Captions.

### Fixed

- TTS / Twitch поверх 0.5.1; polish UI dashboard.

## [0.5.1](https://github.com/kiriuru/Kagevi-Subtitles/compare/v0.5.0...v0.5.1) - 2026-06-13

### Added

- Native dual-sink TTS (speech + Twitch) через Rust/cpal; режим **Sonic** (tempo без смены pitch).
- Twitch multi-channel (до 5 IRC JOIN на одно OAuth) с hot-apply фильтрами чата.
- Resource telemetry bar; политика power/memory WebView2; ротация логов по размеру.
- Списки top-20 языков для перевода / Web Speech; стабильные error codes OBS CC с i18n в UI.

### Changed

- TTS `playback_mode: "browser"` мигрирует в `sonic` при загрузке; путь HTMLAudio удалён.
- Twitch legacy `channel` → `channels[0]`; сохранение цифр в chat TTS.
- По умолчанию compact client logging (TTS UI traces — только при full logging).

### Fixed

- TTS enqueue IPC при пустом `dropped_ids`; детект языка Twitch на link-only строках.
- Утечки mic monitor и более чистый abort Web Speech при stop worker.

### Removed

- Путь TTS через browser `HTMLAudio` / `setSinkId`.

## [0.5.0](https://github.com/kiriuru/Kagevi-Subtitles/releases/tag/v0.5.0) - 2026-06-10

Первый релиз VoiceSub (преемник SST Desktop `0.4.4`). Стек и поставка новые; смысл subtitle/translation сохранён.

### Added

- Desktop-приложение Rust + Tauri 2 (`VoiceSub.exe`, NSIS `VoiceSub_{version}_x64-setup.exe`).
- Svelte 5 dashboard, vanilla OBS overlay, Svelte Web Speech worker (`/google-asr`).
- TTS-модуль (`/tts`) с Twitch chat TTS; OBS Closed Captions (`voicesub-obs`).
- TOML config (`config_version` 8), импорт SST `config.json`, профили, diagnostics ZIP.
- Локали UI: en, ru, ja, ko, zh; проверка обновлений через GitHub Releases.

### Changed

- Продукт переименован в **VoiceSub**; bind по умолчанию `127.0.0.1:8765`.
- Production ASR в core: `browser_google` (Chrome/Edge worker).

### Removed

- FastAPI / pywebview / PyInstaller SST desktop stack из активного core.
- Legacy local ASR, remote controller/worker, experimental browser routes (архив в `legacy/`).
- Splash-профили запуска.

## [0.4.4](https://github.com/kiriuru/stream_sub_translator/compare/v0.4.3...v0.4.4) - 2026-05-31

> Замороженная линия SST Desktop. Активная разработка продолжается как VoiceSub.

### Security

- SSRF-политика для OpenAI helper model routes при LAN bind.

### Added

- Общий stale-guard overlay WebSocket; bridge desktop context в store.
- Локали ja / ko / zh для dashboard, worker и overlay.

### Changed

- Launcher desktop разделён на модули; reconnect overlay сохраняет последний кадр.

### Fixed

- Баннер ошибок bootstrap в dashboard; тесты безопасности bind/profile paths.

## [0.4.3](https://github.com/kiriuru/stream_sub_translator/compare/v0.4.2...v0.4.3) - 2026-05-27

### Added

- Desktop profile lock и hardening launcher (SST).

### Fixed

- Follow-up стабильности overlay и runtime на линии 0.4.2.

## [0.4.2](https://github.com/kiriuru/stream_sub_translator/compare/v0.4.1...v0.4.2) - 2026-05-25

### Added

- Дальнейший polish SST desktop к замороженной линии 0.4.x.

### Fixed

- Крайние случаи reconnect browser worker и overlay.

## [0.4.1](https://github.com/kiriuru/stream_sub_translator/compare/v0.4.0...v0.4.1) - 2026-05-20

### Added

- Инкрементальные возможности SST Desktop и миграции config поверх 0.4.0.

### Fixed

- Патчи надёжности dashboard и worker.

## [0.4.0](https://github.com/kiriuru/stream_sub_translator/compare/v0.3.2...v0.4.0) - 2026-05-16

### Added

- Feature set SST Desktop 0.4.0 (линия config_version к 7).

### Changed

- Шаги архитектуры и упаковки к baseline 0.4.4.

## [0.3.2](https://github.com/kiriuru/stream_sub_translator/compare/v0.3.1...v0.3.2) - 2026-05-14

### Fixed

- Патчи стабильности SST Desktop после 0.3.1.

## [0.3.1](https://github.com/kiriuru/stream_sub_translator/compare/v0.3.0...v0.3.1) - 2026-05-12

### Fixed

- Follow-up фиксы SST Desktop после модульного релиза 0.3.0.

## [0.3.0](https://github.com/kiriuru/stream_sub_translator/compare/v0.2.9.2...v0.3.0) - 2026-05-08

### Added

- Модульные FastAPI backend services и frontend module stack (SST).
- Supervisor FSM сессии Browser Speech; миграции config / export schema.

### Changed

- Более тонкие API routes; общие utilities paths, logging, redaction.

### Fixed

- Cleanup disconnect WebSocket; coalescing runtime events; best-effort client log.

### Removed

- Неподдерживаемые backend ASR experiments с активной поверхности продукта.

## [0.2.9.2](https://github.com/kiriuru/stream_sub_translator/releases/tag/v0.2.9.2) - 2026-04-30

Более ранняя история `0.2.9.*` SST Desktop остаётся в архивных GitHub release notes и здесь не развёрнута.
