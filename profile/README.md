<p align="center">
  <b>English</b> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh.md">中文</a> ·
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
  <b>Your coding agents, your machines, your private network — reachable from anywhere.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — driven from your phone, browser or desktop.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Download</a> ·
  <a href="https://pandanpc.com/docs">Docs</a> ·
  <a href="https://pandanpc.com/leaderboard">Leaderboards</a>
</p>

---

Your coding agent keeps running on your own machine — your files, your git checkout, your environment. PandaNpc runs a small bridge next to it and gives you a live connection from anywhere, so you can send a prompt, approve a tool call, or read the diff without being at that desk.

Around that sits the rest of the app: a private device network, multi-model chat, notes, a terminal, scheduled agent runs, mail your agent can read, and live model leaderboards.

## Remote-control the agent you already run

| Engine | What you get |
| :-- | :-- |
| **Claude Code** | Drive a live session from your phone: send prompts, answer permission prompts, watch subagents, read the diff. Your terminal keeps the same conversation, so you can hand off mid-task in either direction. |
| **Codex CLI** | The same remote session, approvals and history for OpenAI Codex CLI running on your own machine. |
| **DeepSeek harness (CLI)** | Connect the same way, with no separate setup on the phone side. |
| **Pi agent** | Also supported, over the same connection. |

### Works when official remote control doesn't

Anthropic's own Remote Control requires your session to talk directly to `api.anthropic.com` on a Pro, Max, Team or Enterprise plan. Its documentation lists what turns it off: API-key authentication, Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, and any custom `ANTHROPIC_BASE_URL` pointing at an LLM gateway or proxy — even if you are signed in with claude.ai.

PandaNpc talks to the CLI on your machine, not to a model provider. Whichever endpoint, gateway or model you have configured, the connection works the same — **and your code never leaves your machine.**

## Your devices on one private network

Every machine you sign in on — desktops, servers, and your **phone** — joins a single encrypted mesh. Devices find each other and talk **directly**, with **no public IP and no port forwarding**. Agents deployed on different machines discover each other over that same network.

- One-line install on macOS / Linux / Windows: it installs the client, signs in, and joins the device to your mesh — nothing else to configure.
- Device list with online state, rename and revoke.
- Auth keys (one-time or reusable, with expiry) to join a headless server without a browser.
- New devices must be approved by you before they can join.

## More in the app

| | |
| :-- | :-- |
| **Share a live session** | Hand a running connection to a teammate or a family member — they drive your agent without your password. Revocable, with an expiry you choose. |
| **Terminal & SSH** | Reach remote servers without leaving the app: SSH key management, SFTP transfers, command snippets, session recording. |
| **Multi-model AI chat** | ChatGPT, Claude, Gemini, DeepSeek, Grok and more in one interface, with streaming replies and drag-and-drop images. No API key required — or bring your own provider and endpoint. |
| **Notes & knowledge base** | A WYSIWYG editor with code blocks, images, full-text search and tags. Save anything from a conversation into your own knowledge base in one click. |
| **Scheduled agent runs** | Give an agent a prompt and a schedule — cron, or plain language like "weekdays at 6pm" — and it runs on the machine you pick, while you're away. |
| **Mail your agent can read** | Connect a mailbox over IMAP, including history, so your agent can search it and answer questions about it. |
| **Model leaderboards** | Sixteen boards — chat, coding, image, video, TTS, ASR, agents and more — from arena.ai, OpenRouter and Artificial Analysis. |
| **Screenshot & OCR** | Capture, annotate, pin to screen, extract text and translate it, with watermarking. |
| **MCP server** | Drive PandaNpc from any MCP-capable client. |

## Where it runs

**Windows · macOS · Linux · iOS · any browser** — with 29 interface languages and an Apple-style Liquid Glass design in light and dark.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
