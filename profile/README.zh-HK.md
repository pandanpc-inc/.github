<p align="center">
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.md">English</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh.md">中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ko.md">한국어</a> ·
  <b>繁體中文</b> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.es.md">Español</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.fr.md">Français</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.pt.md">Português</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ru.md">Русский</a> ·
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
  <b>你的程式代理、你的機器、你的私有網路 — 隨處皆可存取。</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — 可從手機、瀏覽器或桌面端驅動。
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">下載</a> ·
  <a href="https://pandanpc.com/docs">文件</a> ·
  <a href="https://pandanpc.com/leaderboard">排行榜</a>
</p>

---

你的程式代理會在你自己的機器上持續執行 — 你的檔案、你的 git checkout、你的環境。PandaNpc 會在它旁邊執行一個小型橋接器，並提供你從任何地方的即時連線，讓你可以傳送提示、核准工具呼叫，或閱讀 diff，而不必坐在辦公桌前。

除此之外，應用程式還包含：私有裝置網路、多模型聊天、筆記、終端機、排定的代理執行、你的代理可讀取的郵件，以及即時模型排行榜。

## 遠端控制你已在執行的代理

| 引擎 | 你會獲得 |
| :-- | :-- |
| **Claude Code** | 從手機驅動即時工作階段：傳送提示、回應權限提示、觀看子代理、閱讀 diff。你的終端機會保留相同的對話，因此你可以在任務中途進行雙向交接。 |
| **Codex CLI** | 針對在你自己的機器上執行的 OpenAI Codex CLI，提供相同的遠端工作階段、核准與歷史記錄。 |
| **DeepSeek harness (CLI)** | 以相同方式連線，手機端無需額外設定。 |
| **Pi agent** | 同樣支援，可透過相同的連線使用。 |

### 當官方遠端控制失效時仍能運作

Anthropic 自家的遠端控制功能要求你的工作階段必須直接與 `api.anthropic.com` 通訊，且需使用 Pro、Max、Team 或 Enterprise 方案。其文件列出了會讓它失效的項目：API-key 驗證、Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry，以及任何指向 LLM 閘道或代理伺服器的自訂 `ANTHROPIC_BASE_URL` — 即使你已使用 claude.ai 登入也一樣。

PandaNpc 與你機器上的 CLI 通訊，而不是與模型供應商通訊。無論你設定的是哪種端點、閘道或模型，連線的運作方式都相同 — **而且你的程式碼永遠不會離開你的機器。**

## 你的裝置都在同一個私有網路上

你登入的每台機器 — 桌上型電腦、伺服器，以及你的**手機** — 都會加入一個加密的網狀網路。裝置會互相尋找並**直接**通訊，**不需公開 IP，也不需連接埠轉發**。部署在不同機器上的代理會透過同一個網路互相探索。

- 在 macOS / Linux / Windows 上單行安裝：它會安裝用戶端、登入，並將裝置加入你的網狀網路 — 無需設定其他項目。
- 裝置清單，包含線上狀態、重新命名與撤銷。
- 驗證金鑰（一次性或可重複使用，並可設定到期時間），用以在沒有瀏覽器的情況下加入無頭伺服器。
- 新裝置必須先經過你的核准，才能加入。

## 應用程式內的更多功能

| | |
| :-- | :-- |
| **分享即時工作階段** | 將執行中的連線交給隊友或家人 — 他們無需你的密碼即可驅動你的代理。可撤銷，並可自訂到期時間。 |
| **終端機與 SSH** | 無需離開應用程式即可連線至遠端伺服器：SSH 金鑰管理、SFTP 傳輸、指令片段、工作階段錄製。 |
| **多模型 AI 聊天** | 在單一介面中使用 ChatGPT、Claude、Gemini、DeepSeek、Grok 等更多模型，支援串流回覆與拖放圖片。無需 API 金鑰 — 或自備供應商與端點。 |
| **筆記與知識庫** | 所見即所得編輯器，支援程式碼區塊、圖片、全文搜尋與標籤。一鍵即可將對話中的任何內容儲存到自己的知識庫。 |
| **排定的代理執行** | 為代理提供提示與排程 — cron，或「平日下午 6 點」這類自然語言 — 它會在你選擇的機器上執行，即使你不在場。 |
| **你的代理可讀取的郵件** | 透過 IMAP 連接郵件信箱，包含歷史郵件，讓你的代理可以搜尋並回答相關問題。 |
| **模型排行榜** | 十六個排行榜 — 聊天、程式碼、影像、影片、TTS、ASR、代理等 — 來自 arena.ai、OpenRouter 與 Artificial Analysis。 |
| **截圖與 OCR** | 擷取、標註、釘選至螢幕、擷取文字並翻譯，並支援浮水印。 |
| **MCP 伺服器** | 從任何支援 MCP 的用戶端驅動 PandaNpc。 |

## 支援的執行環境

**Windows · macOS · Linux · iOS · 任何瀏覽器** — 提供 29 種介面語言，以及 Apple 風格的 Liquid Glass 設計，支援淺色與深色模式。

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
