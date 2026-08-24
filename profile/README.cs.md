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
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.da.md">Dansk</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.fi.md">Suomi</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.he.md">עברית</a> ·
  <b>Čeština</b> ·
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
  <b>Vaši programovací agenti, vaše stroje, vaše soukromá síť — dostupné odkudkoli.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — ovládané z telefonu, prohlížeče nebo počítače.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Stáhnout</a> ·
  <a href="https://pandanpc.com/docs">Dokumentace</a> ·
  <a href="https://pandanpc.com/leaderboard">Žebříčky</a>
</p>

---

Váš programovací agent běží dál na vašem vlastním stroji — vaše soubory, váš git checkout, vaše prostředí. PandaNpc vedle něj spouští malý most a poskytuje vám živé připojení odkudkoli, takže můžete poslat prompt, schválit volání nástroje nebo si přečíst diff, aniž byste seděli u daného stolu.

Kolem toho je zbytek aplikace: soukromá síť zařízení, multi-modelový chat, poznámky, terminál, plánovaná spuštění agentů, pošta, kterou si váš agent může číst, a živé žebříčky modelů.

## Dálkově ovládejte agenta, kterého už provozujete

| Nástroj | Co získáte |
| :-- | :-- |
| **Claude Code** | Řiďte živou relaci z telefonu: posílejte prompty, odpovídejte na výzvy k oprávnění, sledujte subagenty, čtěte diff. Váš terminál si zachovává stejnou konverzaci, takže si můžete předat úkol uprostřed práce v obou směrech. |
| **Codex CLI** | Stejná vzdálená relace, schválení a historie pro OpenAI Codex CLI spuštěný na vašem vlastním stroji. |
| **DeepSeek harness (CLI)** | Připojíte se stejným způsobem, bez zvláštního nastavení na straně telefonu. |
| **Pi agent** | Také podporováno, přes stejné připojení. |

### Funguje tam, kde oficiální vzdálené ovládání nefunguje

Vlastní Remote Control od Anthropicu vyžaduje, aby vaše relace mluvila přímo s `api.anthropic.com` v rámci tarifu Pro, Max, Team nebo Enterprise. Jeho dokumentace uvádí, co ho vypíná: autentizace pomocí API klíče, Amazon Bedrock, Google Cloud Agent Platform, Microsoft Foundry a jakékoli vlastní `ANTHROPIC_BASE_URL` ukazující na LLM bránu nebo proxy — i když jste přihlášeni přes claude.ai.

PandaNpc komunikuje s CLI na vašem stroji, ne s poskytovatelem modelu. Ať už máte nakonfigurován jakýkoli endpoint, bránu nebo model, připojení funguje stejně — **a váš kód nikdy neopustí váš stroj.**

## Vaše zařízení v jedné soukromé síti

Každý stroj, do kterého se přihlásíte — stolní počítače, servery i váš **telefon** — se připojí do jediné šifrované sítě (mesh). Zařízení se navzájem najdou a komunikují **přímo**, bez **veřejné IP adresy a bez přesměrování portů**. Agenti spuštění na různých strojích se navzájem objeví v rámci stejné sítě.

- Instalace jedním řádkem na macOS / Linux / Windows: nainstaluje klienta, přihlásí se a připojí zařízení do vaší mesh sítě — není třeba nic dalšího nastavovat.
- Seznam zařízení se stavem online, přejmenováním a odebráním.
- Auth klíče (jednorázové nebo opakovaně použitelné, s dobou platnosti) pro připojení k bezhlavému serveru bez prohlížeče.
- Nová zařízení musíte před připojením schválit.

## Více v aplikaci

| | |
| :-- | :-- |
| **Sdílení živé relace** | Předejte běžící připojení kolegovi nebo rodinnému příslušníkovi — oni ovládají vašeho agenta bez vašeho hesla. Odvolatelné, s platností, kterou si zvolíte. |
| **Terminál a SSH** | Připojte se ke vzdáleným serverům, aniž byste opustili aplikaci: správa SSH klíčů, SFTP přenosy, úryvky příkazů, nahrávání relací. |
| **Multi-model AI chat** | ChatGPT, Claude, Gemini, DeepSeek, Grok a další v jednom rozhraní, se streamovanými odpověďmi a obrázky metodou drag-and-drop. Není vyžadován API klíč — nebo si přineste vlastního poskytovatele a endpoint. |
| **Poznámky a znalostní báze** | WYSIWYG editor s bloky kódu, obrázky, fulltextovým vyhledáváním a štítky. Jedním kliknutím uložíte cokoli z konverzace do své vlastní znalostní báze. |
| **Plánovaná spuštění agentů** | Dejte agentovi prompt a rozvrh — cron, nebo prostý jazyk jako „ve všední dny v 18:00“ — a on poběží na vámi zvoleném stroji, zatímco jste pryč. |
| **Pošta, kterou si váš agent může číst** | Připojte e-mailovou schránku přes IMAP, včetně historie, aby v ní váš agent mohl vyhledávat a odpovídat na otázky. |
| **Žebříčky modelů** | Šestnáct žebříčků — chat, kódování, obrázky, video, TTS, ASR, agenti a další — z arena.ai, OpenRouter a Artificial Analysis. |
| **Screenshot a OCR** | Zachyťte, anotujte, připněte na obrazovku, extrahujte text a přeložte jej, s vodoznakem. |
| **MCP server** | Ovládejte PandaNpc z libovolného klienta podporujícího MCP. |

## Kde to běží

**Windows · macOS · Linux · iOS · jakýkoli prohlížeč** — s 29 jazyky rozhraní a designem Liquid Glass ve stylu Apple pro světlý i tmavý režim.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
