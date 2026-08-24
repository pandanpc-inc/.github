<p align="center">
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.md">English</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh.md">中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ko.md">한국어</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh-HK.md">繁體中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.es.md">Español</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.fr.md">Français</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.pt.md">Português</a> ·
  <b>Русский</b> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ar.md">العربية</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.hi.md">हिन्दी</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.id.md">Bahasa Indonesia</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.it.md">Italiano</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.tr.md">Türkçe</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.pl.md">Polski</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.nl.md">Nederlands</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.th.md">ไทย</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.vi.md">Tiếng Việt</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.sv.md">Svenska</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.nb.md">Norsk</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.da.md">Dansk</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.fi.md">Suomi</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.he.md">עברית</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.cs.md">Čeština</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.el.md">Ελληνικά</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.hu.md">Magyar</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ro.md">Română</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.uk.md">Українська</a>
</p>

<p align="center">
  <img src="https://pandanpc.com/logo.png" width="112" alt="PandaNpc" />
</p>

<h1 align="center">PandaNpc</h1>

<p align="center">
  <b>Ваши агенты разработки, ваши машины, ваша частная сеть — доступны откуда угодно.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — управляются с телефона, браузера или компьютера.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Скачать</a> ·
  <a href="https://pandanpc.com/docs">Документация</a> ·
  <a href="https://pandanpc.com/leaderboard">Рейтинги</a>
</p>

---

Ваш агент программирования продолжает работать на вашей собственной машине — ваши файлы, ваш git checkout, ваше окружение. PandaNpc запускает рядом с ним небольшой мост и даёт вам живое соединение из любого места, так что вы можете отправлять промпт, одобрять вызов инструмента или читать дифф, не находясь за этим столом.

Вокруг этого собрано остальное приложение: приватная сеть устройств, мультимодельный чат, заметки, терминал, запланированные запуски агентов, почта, которую может читать агент, и рейтинги моделей в реальном времени.

## Удалённое управление уже работающим агентом

| Движок | Что вы получаете |
| :-- | :-- |
| **Claude Code** | Управляйте живой сессией с телефона: отправляйте промпты, отвечайте на запросы разрешений, следите за субагентами, читайте дифф. Ваш терминал сохраняет тот же разговор, так что вы можете передавать управление на середине задачи в любую сторону. |
| **Codex CLI** | Та же удалённая сессия, одобрения и история для OpenAI Codex CLI, работающего на вашей машине. |
| **DeepSeek harness (CLI)** | Подключайтесь так же, без отдельной настройки на стороне телефона. |
| **Pi agent** | Также поддерживается, через то же соединение. |

### Работает там, где не работает официальное удалённое управление

Собственное удалённое управление Anthropic требует, чтобы ваша сессия напрямую обращалась к `api.anthropic.com` на тарифном плане Pro, Max, Team или Enterprise. В его документации перечислено, что это отключает: аутентификация по API-ключу, Amazon Bedrock, Google Cloud Agent Platform, Microsoft Foundry и любой пользовательский `ANTHROPIC_BASE_URL`, указывающий на LLM-шлюз или прокси, — даже если вы вошли с помощью claude.ai.

PandaNpc общается с CLI на вашей машине, а не с провайдером модели. Какой бы endpoint, шлюз или модель вы ни настроили, соединение работает одинаково — **и ваш код никогда не покидает вашу машину.**

## Ваши устройства в одной частной сети

Каждая машина, на которой вы входите, — рабочие станции, серверы и ваш **телефон** — присоединяется к единой зашифрованной mesh-сети. Устройства находят друг друга и общаются **напрямую**, без **публичного IP и без проброса портов**. Агенты, развёрнутые на разных машинах, обнаруживают друг друга через ту же сеть.

- Установка в одну строку на macOS / Linux / Windows: клиент устанавливается, выполняет вход и подключает устройство к вашей mesh-сети — больше ничего настраивать не нужно.
- Список устройств с состоянием онлайн, переименованием и отзывом доступа.
- Ключи аутентификации (одноразовые или многоразовые, со сроком действия) для подключения headless-сервера без браузера.
- Новые устройства должны быть одобрены вами, прежде чем они смогут подключиться.

## Больше возможностей в приложении

| | |
| :-- | :-- |
| **Поделиться живой сессией** | Передайте активное соединение коллеге или члену семьи — они будут управлять вашим агентом без вашего пароля. Отзываемое, с выбранным вами сроком действия. |
| **Терминал и SSH** | Подключайтесь к удалённым серверам, не выходя из приложения: управление SSH-ключами, передача файлов по SFTP, фрагменты команд, запись сессий. |
| **Мультимодельный AI-чат** | ChatGPT, Claude, Gemini, DeepSeek, Grok и другие в одном интерфейсе, с потоковыми ответами и перетаскиванием изображений. API-ключ не требуется — или укажите собственного провайдера и endpoint. |
| **Заметки и база знаний** | WYSIWYG-редактор с блоками кода, изображениями, полнотекстовым поиском и тегами. Сохраняйте что угодно из разговора в свою базу знаний в один клик. |
| **Запланированные запуски агентов** | Дайте агенту промпт и расписание — cron или обычный язык, например «по будням в 18:00», — и он выполнится на выбранной вами машине, пока вас нет. |
| **Почта, которую может читать ваш агент** | Подключите почтовый ящик по IMAP, включая историю, чтобы агент мог искать по ней и отвечать на вопросы о ней. |
| **Рейтинги моделей** | Шестнадцать таблиц — чат, код, изображения, видео, TTS, ASR, агенты и другое — из arena.ai, OpenRouter и Artificial Analysis. |
| **Скриншоты и OCR** | Захват, аннотирование, закрепление на экране, извлечение текста и его перевод, с водяными знаками. |
| **MCP-сервер** | Управляйте PandaNpc из любого клиента, поддерживающего MCP. |

## Где это работает

**Windows · macOS · Linux · iOS · любой браузер** — с 29 языками интерфейса и дизайном Liquid Glass в стиле Apple в светлой и тёмной темах.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
