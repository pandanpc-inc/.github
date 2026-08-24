<p align="center">
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.md">English</a> ·
  <b>中文</b> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ko.md">한국어</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh-HK.md">繁體中文</a> ·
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
  <b>你的编码代理、你的机器、你的私有网络 — 可从任何地方访问。</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — 从你的手机、浏览器或桌面端驱动。
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">下载</a> ·
  <a href="https://pandanpc.com/docs">文档</a> ·
  <a href="https://pandanpc.com/leaderboard">排行榜</a>
</p>

---

你的编码代理继续在你自己的机器上运行 — 你的文件、你的 git 检出、你的环境。PandaNpc 在它旁边运行一个小型桥接程序，让你可以从任何地方获得实时连接，这样你就可以发送提示、批准工具调用或读取 diff，而无需坐在那台桌前。

应用的其他部分围绕于此：私有设备网络、多模型聊天、笔记、终端、定时代理任务、你的代理可以阅读的邮件，以及实时模型排行榜。

## 远程控制你已在运行的代理

| 引擎 | 你能获得什么 |
| :-- | :-- |
| **Claude Code** | 从手机驱动实时会话：发送提示、应答权限提示、观察子代理、读取 diff。你的终端保持同一对话，因此你可以在任务中途向任一方向交接。 |
| **Codex CLI** | 针对在你机器上运行的 OpenAI Codex CLI，提供相同的远程会话、审批和历史记录。 |
| **DeepSeek harness (CLI)** | 以相同方式连接，手机端无需单独设置。 |
| **Pi agent** | 也支持，通过同一连接。 |

### 在官方远程控制无法工作时有效

Anthropic 自家的远程控制要求你的会话在 Pro、Max、Team 或 Enterprise 套餐上直接与 `api.anthropic.com` 通信。其文档列出了会使其失效的情况：API 密钥认证、Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry，以及任何指向 LLM 网关或代理的自定义 `ANTHROPIC_BASE_URL` — 即使你已使用 claude.ai 登录。

PandaNpc 与你机器上的 CLI 通信，而不是与模型提供商通信。无论你配置了哪个端点、网关或模型，连接都以同样的方式工作 — **而且你的代码永远不会离开你的机器。**

## 你的设备在一个私有网络上

你登录的每台机器 — 桌面机、服务器和你的**手机** — 都会加入一个单一的加密网状网络。设备相互发现并**直接**通信，**无需公网 IP，也无需端口转发**。部署在不同机器上的代理通过同一网络相互发现。

- 在 macOS / Linux / Windows 上一行安装：它会安装客户端、登录，并将设备加入你的网状网络 — 无需其他配置。
- 设备列表，显示在线状态，可重命名和撤销。
- 认证密钥（一次性或可重复使用，带有效期），无需浏览器即可加入无头服务器。
- 新设备必须经过你的批准才能加入。

## 应用中的更多功能

| | |
| :-- | :-- |
| **分享实时会话** | 将正在运行的连接交给队友或家人 — 他们无需你的密码即可驱动你的代理。可撤销，并带有你选择的有效期。 |
| **终端与 SSH** | 无需离开应用即可访问远程服务器：SSH 密钥管理、SFTP 传输、命令片段、会话录制。 |
| **多模型 AI 聊天** | 在统一界面中使用 ChatGPT、Claude、Gemini、DeepSeek、Grok 等，支持流式回复和拖放图片。无需 API 密钥 — 或者使用你自己的提供商和端点。 |
| **笔记与知识库** | 所见即所得编辑器，支持代码块、图片、全文搜索和标签。一键将对话中的任何内容保存到你的知识库。 |
| **定时代理任务** | 为代理提供提示和计划 — cron，或自然语言如"工作日下午 6 点" — 它会在你离开时在你选择的机器上运行。 |
| **代理可阅读的邮件** | 通过 IMAP 连接邮箱，包括历史记录，让你的代理可以搜索并回答相关问题。 |
| **模型排行榜** | 十六个榜单 — 聊天、编码、图像、视频、TTS、ASR、代理等 — 数据来自 arena.ai、OpenRouter 和 Artificial Analysis。 |
| **截图与 OCR** | 捕获、标注、固定到屏幕、提取文本并翻译，支持水印。 |
| **MCP 服务器** | 从任何支持 MCP 的客户端驱动 PandaNpc。 |

## 运行平台

**Windows · macOS · Linux · iOS · 任何浏览器** — 支持 29 种界面语言，并提供深色和浅色模式的 Apple 风格 Liquid Glass 设计。

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
