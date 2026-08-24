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
  <b>Norsk</b> ·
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
  <b>Kodeagentene dine, maskinene dine, det private nettverket ditt — tilgjengelig fra hvor som helst.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — styrt fra telefonen, nettleseren eller datamaskinen din.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Last ned</a> ·
  <a href="https://pandanpc.com/docs">Dokumentasjon</a> ·
  <a href="https://pandanpc.com/leaderboard">Ledertavler</a>
</p>

---

Kodeagenten din fortsetter å kjøre på din egen maskin — filene dine, git-checkouten din, miljøet ditt. PandaNpc kjører en liten bro ved siden av den og gir deg en live-tilkobling fra hvor som helst, slik at du kan sende en prompt, godkjenne et verktøykall eller lese diffen uten å være ved den pulten.

Rundt det ligger resten av appen: et privat enhetsnettverk, flermodell-chat, notater, en terminal, planlagte agentkjøringer, e-post agenten din kan lese, og live-modell-ledertavler.

## Fjernstyr agenten du allerede kjører

| Motor | Hva du får |
| :-- | :-- |
| **Claude Code** | Styr en live-økt fra telefonen din: send prompter, svar på tillatelsesforespørsler, se subagenter, les diffen. Terminalen din beholder den samme samtalen, så du kan overlevere midt i oppgaven i begge retninger. |
| **Codex CLI** | Den samme eksterne økten, godkjenningene og historikken for OpenAI Codex CLI som kjører på din egen maskin. |
| **DeepSeek harness (CLI)** | Koble til på samme måte, uten eget oppsett på telefonsiden. |
| **Pi agent** | Støttes også, over den samme tilkoblingen. |

### Fungerer når offisiell fjernkontroll ikke gjør det

Anthropics egen fjernkontroll krever at økten din snakker direkte med `api.anthropic.com` på en Pro-, Max-, Team- eller Enterprise-plan. Dokumentasjonen lister opp hva som slår den av: API-nøkkel-autentisering, Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, og enhver tilpasset `ANTHROPIC_BASE_URL` som peker til en LLM-gateway eller proxy — selv om du er logget inn med claude.ai.

PandaNpc snakker med CLI-en på maskinen din, ikke med en modellleverandør. Uansett hvilket endepunkt, hvilken gateway eller hvilken modell du har konfigurert, fungerer tilkoblingen på samme måte — **og koden din forlater aldri maskinen din.**

## Enhetene dine på ett privat nettverk

Hver maskin du logger på — stasjonære datamaskiner, servere og **telefonen** din — blir med i et enkelt kryptert mesh. Enheter finner hverandre og snakker **direkte**, uten **offentlig IP og uten portvideresending**. Agenter som kjører på forskjellige maskiner, oppdager hverandre over det samme nettverket.

- Én-linjes installasjon på macOS / Linux / Windows: den installerer klienten, logger inn og kobler enheten til mesh-nettverket ditt — ingenting annet å konfigurere.
- Enhetsliste med online-status, omdøping og tilbakekalling.
- Autentiseringsnøkler (engangs eller gjenbrukbare, med utløp) for å koble en server uten skjerm til nettverket uten en nettleser.
- Nye enheter må godkjennes av deg før de kan bli med.

## Mer i appen

| | |
| :-- | :-- |
| **Del en live-økt** | Gi en pågående tilkobling til en lagkamerat eller et familiemedlem — de styrer agenten din uten passordet ditt. Kan tilbakekalles, med en utløpstid du velger. |
| **Terminal og SSH** | Nå eksterne servere uten å forlate appen: SSH-nøkkelhåndtering, SFTP-overføringer, kommandosnutter, øktopptak. |
| **Flermodell AI-chat** | ChatGPT, Claude, Gemini, DeepSeek, Grok og flere i ett grensesnitt, med strømmende svar og dra-og-slipp-bilder. Ingen API-nøkkel kreves — eller ta med din egen leverandør og ditt eget endepunkt. |
| **Notater og kunnskapsbase** | En WYSIWYG-editor med kodeblokker, bilder, fulltekstsøk og tagger. Lagre hva som helst fra en samtale i din egen kunnskapsbase med ett klikk. |
| **Planlagte agentkjøringer** | Gi en agent en prompt og en tidsplan — cron, eller vanlig språk som «hverdager kl. 18:00» — og den kjører på maskinen du velger, mens du er borte. |
| **E-post agenten din kan lese** | Koble til en postkasse over IMAP, inkludert historikk, slik at agenten din kan søke i den og svare på spørsmål om den. |
| **Modell-ledertavler** | Seksten tavler — chat, koding, bilde, video, TTS, ASR, agenter og mer — fra arena.ai, OpenRouter og Artificial Analysis. |
| **Skjermbilde og OCR** | Fang, annotér, fest til skjermen, trekk ut tekst og oversett den, med vannmerking. |
| **MCP-server** | Styr PandaNpc fra hvilken som helst MCP-kompatibel klient. |

## Hvor den kjører

**Windows · macOS · Linux · iOS · enhver nettleser** — med 29 grensesnittspråk og et Apple-stil Liquid Glass-design i lyst og mørkt.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
