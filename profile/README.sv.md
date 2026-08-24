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
  <b>Svenska</b> ·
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
  <b>Dina kodagenter, dina maskiner, ditt privata nätverk — nåbart var du än är.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — styrda från din telefon, webbläsare eller dator.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Ladda ner</a> ·
  <a href="https://pandanpc.com/docs">Dokumentation</a> ·
  <a href="https://pandanpc.com/leaderboard">Topplistor</a>
</p>

---

Din kodagent fortsätter att köra på din egen maskin — dina filer, din git-utcheckning, din miljö. PandaNpc kör en liten brygga bredvid den och ger dig en live-anslutning var du än är, så att du kan skicka en prompt, godkänna ett verktygsanrop eller läsa diffen utan att sitta vid det skrivbordet.

Runt det finns resten av appen: ett privat enhetsnätverk, multimodellchatt, anteckningar, en terminal, schemalagda agentkörningar, e-post som din agent kan läsa, och live-topplistor för modeller.

## Fjärrstyr agenten du redan kör

| Motor | Vad du får |
| :-- | :-- |
| **Claude Code** | Kör en live-session från din telefon: skicka prompts, svara på behörighetsförfrågningar, följ subagenter, läs diffen. Din terminal behåller samma konversation, så du kan lämna över mitt i uppgiften åt båda håll. |
| **Codex CLI** | Samma fjärrsession, godkännanden och historik för OpenAI Codex CLI som körs på din egen maskin. |
| **DeepSeek harness (CLI)** | Anslut på samma sätt, utan separat konfiguration på telefonsidan. |
| **Pi agent** | Stöds också, över samma anslutning. |

### Fungerar när officiell fjärrstyrning inte gör det

Anthropics egen Remote Control kräver att din session pratar direkt med `api.anthropic.com` på en Pro-, Max-, Team- eller Enterprise-plan. Dess dokumentation listar vad som stänger av det: API-nyckelautentisering, Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, och alla anpassade `ANTHROPIC_BASE_URL` som pekar på en LLM-gateway eller proxy — även om du är inloggad med claude.ai.

PandaNpc pratar med CLI:n på din maskin, inte med en modellleverantör. Oavsett vilken endpoint, gateway eller modell du har konfigurerat fungerar anslutningen på samma sätt — **och din kod lämnar aldrig din maskin.**

## Dina enheter i ett privat nätverk

Varje maskin du loggar in på — stationära datorer, servrar och din **telefon** — ansluter till ett enda krypterat mesh-nätverk. Enheter hittar varandra och pratar **direkt**, utan **publik IP och utan portvidarebefordran**. Agenter som distribueras på olika maskiner upptäcker varandra över samma nätverk.

- Installation på en rad på macOS / Linux / Windows: den installerar klienten, loggar in och ansluter enheten till ditt mesh — inget mer att konfigurera.
- Enhetslista med onlinestatus, byt namn och återkalla.
- Auth-nycklar (engångs- eller återanvändbara, med utgångstid) för att ansluta en huvudlös server utan webbläsare.
- Nya enheter måste godkännas av dig innan de kan ansluta.

## Mer i appen

| | |
| :-- | :-- |
| **Dela en live-session** | Lämna över en pågående anslutning till en kollega eller familjemedlem — de kör din agent utan ditt lösenord. Kan återkallas, med en utgångstid du väljer. |
| **Terminal och SSH** | Nå fjärrservrar utan att lämna appen: SSH-nyckelhantering, SFTP-överföringar, kommandosnuttar, sessionsinspelning. |
| **AI-chatt med flera modeller** | ChatGPT, Claude, Gemini, DeepSeek, Grok och fler i ett gränssnitt, med strömmande svar och dra-och-släpp-bilder. Ingen API-nyckel krävs — eller ta med din egen leverantör och endpoint. |
| **Anteckningar och kunskapsbas** | En WYSIWYG-redigerare med kodblock, bilder, fulltextsökning och taggar. Spara vad som helst från en konversation i din egen kunskapsbas med ett klick. |
| **Schemalagda agentkörningar** | Ge en agent en prompt och ett schema — cron, eller vanligt språk som "vardagar kl. 18" — och den kör på den maskin du väljer, medan du är borta. |
| **E-post som din agent kan läsa** | Anslut en brevlåda via IMAP, inklusive historik, så att din agent kan söka i den och svara på frågor om den. |
| **Modelltopplistor** | Sexton listor — chatt, kodning, bild, video, TTS, ASR, agenter och mer — från arena.ai, OpenRouter och Artificial Analysis. |
| **Skärmdump och OCR** | Fånga, annotera, fäst på skärmen, extrahera text och översätt den, med vattenmärkning. |
| **MCP-server** | Styr PandaNpc från valfri MCP-kompatibel klient. |

## Där den körs

**Windows · macOS · Linux · iOS · valfri webbläsare** — med 29 gränssnittsspråk och en Apple-inspirerad Liquid Glass-design i ljust och mörkt.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
