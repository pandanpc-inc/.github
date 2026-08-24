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
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ru.md">Русский</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ar.md">العربية</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.hi.md">हिन्दी</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.id.md">Bahasa Indonesia</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.it.md">Italiano</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.tr.md">Türkçe</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.pl.md">Polski</a> ·
  <b>Nederlands</b> ·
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
  <b>Jouw codeagent, jouw machines, jouw privénetwerk — overal bereikbaar.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — bestuurd vanaf je telefoon, browser of desktop.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Downloaden</a> ·
  <a href="https://pandanpc.com/docs">Documentatie</a> ·
  <a href="https://pandanpc.com/leaderboard">Ranglijsten</a>
</p>

---

Je codeagent blijft draaien op je eigen machine — je bestanden, je git-checkout, je omgeving. PandaNpc draait er een kleine brug naast en geeft je een live verbinding vanaf elke locatie, zodat je een prompt kunt sturen, een tool-aanroep kunt goedkeuren of de diff kunt lezen zonder achter dat bureau te zitten.

Daaromheen zit de rest van de app: een privéapparaatnetwerk, multi-modelchat, notities, een terminal, geplande agentruns, e-mail die je agent kan lezen, en live modelranglijsten.

## Bestuur de agent die je al draait op afstand

| Engine | Wat je krijgt |
| :-- | :-- |
| **Claude Code** | Bestuur een live sessie vanaf je telefoon: stuur prompts, beantwoord toestemmingsvragen, bekijk subagents, lees de diff. Je terminal behoudt hetzelfde gesprek, zodat je de taak in beide richtingen kunt overdragen. |
| **Codex CLI** | Dezelfde sessie op afstand, goedkeuringen en geschiedenis voor OpenAI Codex CLI die op je eigen machine draait. |
| **DeepSeek harness (CLI)** | Verbind op dezelfde manier, zonder aparte installatie aan de telefoonkant. |
| **Pi agent** | Ook ondersteund, via dezelfde verbinding. |

### Werkt waar officiële bediening op afstand faalt

Anthropic's eigen bediening op afstand vereist dat je sessie rechtstreeks met `api.anthropic.com` praat op een Pro-, Max-, Team- of Enterprise-abonnement. De documentatie vermeldt wat dit uitschakelt: API-sleutelauthenticatie, Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry en elke aangepaste `ANTHROPIC_BASE_URL` die naar een LLM-gateway of proxy wijst — zelfs als je bent ingelogd met claude.ai.

PandaNpc praat met de CLI op je machine, niet met een modelprovider. Welk endpoint, gateway of model je ook hebt geconfigureerd, de verbinding werkt hetzelfde — **en je code verlaat je machine nooit.**

## Je apparaten op één privénetwerk

Elke machine waarop je inlogt — desktops, servers en je **telefoon** — maakt deel uit van één versleutelde mesh. Apparaten vinden elkaar en praten **rechtstreeks**, met **geen publiek IP en geen port forwarding**. Agents die op verschillende machines zijn geïmplementeerd, ontdekken elkaar via datzelfde netwerk.

- Installatie in één regel op macOS / Linux / Windows: het installeert de client, logt in en voegt het apparaat toe aan je mesh — verder niets te configureren.
- Apparaatlijst met online-status, hernoemen en intrekken.
- Auth-sleutels (eenmalig of herbruikbaar, met vervaldatum) om zonder browser een headless server aan te sluiten.
- Nieuwe apparaten moeten door jou worden goedgekeurd voordat ze kunnen deelnemen.

## Meer in de app

| | |
| :-- | :-- |
| **Deel een live sessie** | Geef een lopende verbinding door aan een collega of familielid — zij besturen je agent zonder je wachtwoord. Intrekbaar, met een door jou gekozen vervaldatum. |
| **Terminal & SSH** | Bereik externe servers zonder de app te verlaten: SSH-sleutelbeheer, SFTP-overdrachten, commandofragmenten, sessie-opname. |
| **Multi-model AI-chat** | ChatGPT, Claude, Gemini, DeepSeek, Grok en meer in één interface, met streaming antwoorden en drag-and-drop-afbeeldingen. Geen API-sleutel nodig — of gebruik je eigen provider en endpoint. |
| **Notities & kennisbank** | Een WYSIWYG-editor met codeblokken, afbeeldingen, zoeken in volledige tekst en tags. Sla met één klik alles uit een gesprek op in je eigen kennisbank. |
| **Geplande agentruns** | Geef een agent een prompt en een schema — cron, of in gewone taal zoals "doordeweeks om 18:00" — en hij draait op de machine die jij kiest, terwijl jij er niet bent. |
| **E-mail die je agent kan lezen** | Verbind een mailbox via IMAP, inclusief geschiedenis, zodat je agent erin kan zoeken en vragen erover kan beantwoorden. |
| **Modelranglijsten** | Zestien lijsten — chat, coderen, afbeelding, video, TTS, ASR, agents en meer — van arena.ai, OpenRouter en Artificial Analysis. |
| **Screenshot & OCR** | Vastleggen, annoteren, op het scherm vastpinnen, tekst extraheren en vertalen, met watermerken. |
| **MCP-server** | Bestuur PandaNpc vanuit elke MCP-compatibele client. |

## Waar het draait

**Windows · macOS · Linux · iOS · elke browser** — met 29 interface-talen en een Liquid Glass-design in Apple-stijl, in licht en donker.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
