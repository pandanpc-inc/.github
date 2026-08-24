<p align="center">
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.md">English</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh.md">中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ko.md">한국어</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh-HK.md">繁體中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.es.md">Español</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.fr.md">Français</a> ·
  <b>Deutsch</b> ·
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
  <b>Deine Coding-Agenten, deine Maschinen, dein privates Netzwerk — von überall erreichbar.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — gesteuert von deinem Telefon, Browser oder Desktop.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Download</a> ·
  <a href="https://pandanpc.com/docs">Dokumentation</a> ·
  <a href="https://pandanpc.com/leaderboard">Ranglisten</a>
</p>

---

Dein Coding-Agent läuft weiterhin auf deiner eigenen Maschine — deine Dateien, dein Git-Checkout, deine Umgebung. PandaNpc betreibt daneben eine kleine Brücke und gibt dir eine Live-Verbindung von überall, sodass du einen Prompt senden, einen Tool-Aufruf genehmigen oder den Diff lesen kannst, ohne an diesem Schreibtisch zu sein.

Rundherum befindet sich der Rest der App: ein privates Gerätenetzwerk, Multi-Modell-Chat, Notizen, ein Terminal, geplante Agenten-Ausführungen, E-Mails, die dein Agent lesen kann, und Live-Modell-Ranglisten.

## Fernsteuerung für den Agenten, den du bereits betreibst

| Engine | Was du bekommst |
| :-- | :-- |
| **Claude Code** | Steuere eine Live-Sitzung von deinem Telefon aus: Sende Prompts, beantworte Berechtigungsabfragen, beobachte Subagenten, lies den Diff. Dein Terminal führt dasselbe Gespräch weiter, sodass du mitten in der Aufgabe in beide Richtungen übergeben kannst. |
| **Codex CLI** | Dieselbe Remote-Sitzung, Genehmigungen und Verlauf für die auf deiner eigenen Maschine laufende OpenAI Codex CLI. |
| **DeepSeek harness (CLI)** | Verbinde dich auf dieselbe Weise, ohne separate Einrichtung auf der Telefonseite. |
| **Pi agent** | Ebenfalls über dieselbe Verbindung unterstützt. |

### Funktioniert, wo die offizielle Fernsteuerung nicht funktioniert

Anthropics eigene Remote Control setzt voraus, dass deine Sitzung direkt mit `api.anthropic.com` spricht, und zwar in einem Pro-, Max-, Team- oder Enterprise-Plan. In der Dokumentation wird aufgelistet, was sie deaktiviert: API-Key-Authentifizierung, Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry und jede benutzerdefinierte `ANTHROPIC_BASE_URL`, die auf ein LLM-Gateway oder einen Proxy zeigt — selbst wenn du bei claude.ai angemeldet bist.

PandaNpc spricht mit der CLI auf deiner Maschine, nicht mit einem Modellanbieter. Welchen Endpoint, welches Gateway oder welches Modell du auch konfiguriert hast, die Verbindung funktioniert immer gleich — **und dein Code verlässt niemals deine Maschine.**

## Deine Geräte in einem privaten Netzwerk

Jede Maschine, bei der du dich anmeldest — Desktops, Server und dein **Telefon** — tritt einem einzigen verschlüsselten Mesh bei. Geräte finden sich gegenseitig und kommunizieren **direkt** — ohne **öffentliche IP und ohne Portweiterleitung**. Auf verschiedenen Maschinen bereitgestellte Agenten entdecken sich über dasselbe Netzwerk.

- Einzeilige Installation auf macOS / Linux / Windows: Sie installiert den Client, meldet sich an und fügt das Gerät zu deinem Mesh hinzu — nichts weiter zu konfigurieren.
- Geräteliste mit Online-Status, Umbenennen und Widerrufen.
- Auth-Keys (einmalig oder wiederverwendbar, mit Ablaufdatum), um ohne Browser einem Headless-Server beizutreten.
- Neue Geräte müssen von dir genehmigt werden, bevor sie beitreten können.

## Mehr in der App

| | |
| :-- | :-- |
| **Eine Live-Sitzung teilen** | Gib eine laufende Verbindung an ein Teammitglied oder ein Familienmitglied weiter — sie steuern deinen Agenten ohne dein Passwort. Widerrufbar, mit einem von dir gewählten Ablaufdatum. |
| **Terminal & SSH** | Erreiche entfernte Server, ohne die App zu verlassen: SSH-Schlüsselverwaltung, SFTP-Übertragungen, Befehls-Snippets, Sitzungsaufzeichnung. |
| **Multi-Modell-AI-Chat** | ChatGPT, Claude, Gemini, DeepSeek, Grok und mehr in einer Oberfläche, mit Streaming-Antworten und Drag-and-Drop-Bildern. Kein API-Key erforderlich — oder bring deinen eigenen Anbieter und Endpoint mit. |
| **Notizen & Wissensdatenbank** | Ein WYSIWYG-Editor mit Codeblöcken, Bildern, Volltextsuche und Tags. Speichere mit einem Klick alles aus einem Gespräch in deine eigene Wissensdatenbank. |
| **Geplante Agenten-Ausführungen** | Gib einem Agenten einen Prompt und einen Zeitplan — cron oder in einfacher Sprache wie „werktags um 18 Uhr“ — und er läuft auf der von dir gewählten Maschine, während du nicht da bist. |
| **E-Mails, die dein Agent lesen kann** | Verbinde ein Postfach über IMAP, einschließlich Verlauf, damit dein Agent darin suchen und Fragen dazu beantworten kann. |
| **Modell-Ranglisten** | Sechzehn Ranglisten — Chat, Coding, Bild, Video, TTS, ASR, Agenten und mehr — von arena.ai, OpenRouter und Artificial Analysis. |
| **Screenshot & OCR** | Aufnehmen, annotieren, am Bildschirm anheften, Text extrahieren und übersetzen, mit Wasserzeichen. |
| **MCP-Server** | Steuere PandaNpc aus jedem MCP-fähigen Client. |

## Wo es läuft

**Windows · macOS · Linux · iOS · jedem Browser** — mit 29 Oberflächensprachen und einem Apple-ähnlichen Liquid-Glass-Design in Hell und Dunkel.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
