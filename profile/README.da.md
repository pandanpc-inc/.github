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
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.nl.md">Nederlands</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.th.md">ไทย</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.vi.md">Tiếng Việt</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.sv.md">Svenska</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.nb.md">Norsk</a> ·
  <b>Dansk</b> ·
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
  <b>Dine kodeagenter, dine maskiner, dit private netværk — tilgængelige fra hvor som helst.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — styret fra din telefon, browser eller computer.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Download</a> ·
  <a href="https://pandanpc.com/docs">Dokumentation</a> ·
  <a href="https://pandanpc.com/leaderboard">Ranglister</a>
</p>

---

Din kodeagent bliver ved med at køre på din egen maskine — dine filer, dit git-checkout, dit miljø. PandaNpc kører en lille bro ved siden af den og giver dig en live forbindelse fra hvor som helst, så du kan sende en prompt, godkende et værktøjskald eller læse diff'en uden at sidde ved skrivebordet.

Omkring det ligger resten af appen: et privat enhedsnetværk, multi-model chat, noter, en terminal, planlagte agentkørsler, mail din agent kan læse, og live modelranglister.

## Fjernstyr den agent, du allerede kører

| Motor | Hvad du får |
| :-- | :-- |
| **Claude Code** | Kør en live session fra din telefon: send prompter, svar på tilladelsesprompter, overvåg underagenter, læs diff'en. Din terminal beholder den samme samtale, så du kan overdrage midt i en opgave i begge retninger. |
| **Codex CLI** | Den samme fjernsession, godkendelser og historik for OpenAI Codex CLI, der kører på din egen maskine. |
| **DeepSeek harness (CLI)** | Forbind på samme måde, uden separat opsætning på telefonsiden. |
| **Pi agent** | Understøttes også over den samme forbindelse. |

### Fungerer, når den officielle fjernstyring ikke gør

Anthropic's egen fjernstyring kræver, at din session kommunikerer direkte med `api.anthropic.com` på en Pro-, Max-, Team- eller Enterprise-plan. Dokumentationen lister, hvad der slår det fra: API-nøgleautentificering, Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry og enhver brugerdefineret `ANTHROPIC_BASE_URL`, der peger på en LLM-gateway eller proxy — selv hvis du er logget ind med claude.ai.

PandaNpc taler med CLI'en på din maskine, ikke med en modeludbyder. Uanset hvilket endpoint, gateway eller model du har konfigureret, fungerer forbindelsen på samme måde — **og din kode forlader aldrig din maskine.**

## Dine enheder på ét privat netværk

Hver maskine, du logger ind på — desktops, servere og din **telefon** — slutter sig til et enkelt krypteret mesh. Enheder finder hinanden og taler **direkte**, uden **offentlig IP-adresse og uden portvideresendelse**. Agenter, der er udrullet på forskellige maskiner, opdager hinanden over det samme netværk.

- Installation på én linje på macOS / Linux / Windows: den installerer klienten, logger ind og tilslutter enheden til dit mesh — intet andet skal konfigureres.
- Enhedsliste med online-status, omdøbning og tilbagekaldelse.
- Auth-nøgler (engangs- eller genanvendelige, med udløb) til at tilslutte en headless server uden browser.
- Nye enheder skal godkendes af dig, før de kan tilslutte sig.

## Mere i appen

| | |
| :-- | :-- |
| **Del en live session** | Overdrag en aktiv forbindelse til en kollega eller et familiemedlem — de styrer din agent uden din adgangskode. Kan tilbagekaldes, med et udløb, du vælger. |
| **Terminal & SSH** | Få adgang til eksterne servere uden at forlade appen: SSH-nøgleadministration, SFTP-overførsler, kommandouddrag, sessionsoptagelse. |
| **Multi-model AI-chat** | ChatGPT, Claude, Gemini, DeepSeek, Grok og flere i én grænseflade, med streaming-svar og træk-og-slip-billeder. Ingen API-nøgle nødvendig — eller medbring din egen udbyder og dit eget endpoint. |
| **Noter & vidensbase** | En WYSIWYG-editor med kodeblokke, billeder, fuldtekstsøgning og tags. Gem alt fra en samtale i din egen vidensbase med ét klik. |
| **Planlagte agentkørsler** | Giv en agent en prompt og en tidsplan — cron eller almindeligt sprog som "hverdage kl. 18:00" — og den kører på den maskine, du vælger, mens du er væk. |
| **Mail, din agent kan læse** | Tilslut en postkasse via IMAP, inklusive historik, så din agent kan søge i den og svare på spørgsmål om den. |
| **Modelranglister** | Seksten ranglister — chat, kodning, billede, video, TTS, ASR, agenter og mere — fra arena.ai, OpenRouter og Artificial Analysis. |
| **Skærmbillede & OCR** | Tag, annotér, fastgør til skærmen, uddrag tekst og oversæt den, med vandmærkning. |
| **MCP-server** | Styr PandaNpc fra enhver MCP-kompatibel klient. |

## Hvor det kører

**Windows · macOS · Linux · iOS · enhver browser** — med 29 grænsefladesprog og et Apple-inspireret Liquid Glass-design i lyst og mørkt.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
