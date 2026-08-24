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
  <b>Suomi</b> ·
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
  <b>Koodausagenttisi, koneesi, yksityinen verkkosi — tavoitettavissa mistä tahansa.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — ohjattavissa puhelimesta, selaimesta tai työpöydältä.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Lataa</a> ·
  <a href="https://pandanpc.com/docs">Dokumentaatio</a> ·
  <a href="https://pandanpc.com/leaderboard">Tulostaulukot</a>
</p>

---

Koodausagenttisi jatkaa toimintaansa omalla koneellasi — tiedostosi, git-checkoutisi, ympäristösi. PandaNpc ajaa pienen sillan sen rinnalla ja antaa sinulle reaaliaikaisen yhteyden mistä tahansa, joten voit lähettää kehotteen, hyväksyä työkalukutsun tai lukea diffin olematta sen koneen ääressä.

Sen ympärille rakentuu loput sovelluksesta: yksityinen laiteverkko, monimalli-chat, muistiinpanot, pääte, ajastetut agenttiajot, posti jonka agenttisi voi lukea, ja reaaliaikaiset mallien tulostaulukot.

## Etäohjaa jo suorittamaasi agenttia

| Moottori | Mitä saat |
| :-- | :-- |
| **Claude Code** | Aja reaaliaikaista istuntoa puhelimestasi: lähetä kehotteita, vastaa lupakehotteisiin, seuraa ala-agentteja, lue diff. Päätesi säilyttää saman keskustelun, joten voit luovuttaa tehtävän kesken kaiken kumpaan suuntaan tahansa. |
| **Codex CLI** | Sama etäistunto, hyväksynnät ja historia OpenAI Codex CLI:lle, joka toimii omalla koneellasi. |
| **DeepSeek harness (CLI)** | Yhdistä samalla tavalla, ilman erillistä määritystä puhelimen puolella. |
| **Pi agent** | Myös tuettu saman yhteyden kautta. |

### Toimii, kun virallinen etäohjaus ei toimi

Anthropicin oma Remote Control edellyttää, että istuntosi keskustelee suoraan `api.anthropic.com` -osoitteen kanssa Pro-, Max-, Team- tai Enterprise-tilillä. Sen dokumentaatio luettelee, mikä sen kytkee pois päältä: API-avaimen tunnistautuminen, Amazon Bedrock, Google Cloudin Agent Platform, Microsoft Foundry ja mikä tahansa mukautettu `ANTHROPIC_BASE_URL`, joka osoittaa LLM-yhdyskäytävään tai välityspalvelimeen — vaikka olisit kirjautunut sisään claude.ai:ssa.

PandaNpc keskustelee koneesi CLI:n kanssa, ei mallipalveluntarjoajan kanssa. Riippumatta siitä, minkä päätepisteen, yhdyskäytävän tai mallin olet määrittänyt, yhteys toimii samalla tavalla — **eikä koodisi koskaan poistu koneeltasi.**

## Laitteesi yhdessä yksityisessä verkossa

Jokainen kone, jolle kirjaudut — työpöydät, palvelimet ja **puhelimesi** — liittyy yhteen salattuun mesh-verkkoon. Laitteet löytävät toisensa ja keskustelevat **suoraan**, **ilman julkista IP-osoitetta ja ilman portin edelleenohjausta**. Eri koneille asennetut agentit löytävät toisensa samassa verkossa.

- Yhden rivin asennus macOS:ään / Linuxiin / Windowsiin: se asentaa asiakassovelluksen, kirjautuu sisään ja liittää laitteen mesh-verkkoosi — ei muuta määritettävää.
- Laiteluettelo verkkotilalla, nimeäminen ja peruuttaminen.
- Tunnistusavaimet (kertakäyttöisiä tai uudelleenkäytettäviä, vanhentuvia) headless-palvelimeen liittymistä varten ilman selainta.
- Uudet laitteet on hyväksyttävä sinun toimestasi, ennen kuin ne voivat liittyä.

## Lisää sovelluksessa

| | |
| :-- | :-- |
| **Jaa reaaliaikainen istunto** | Anna käynnissä oleva yhteys työtoverille tai perheenjäsenelle — he ohjaavat agenttiasi ilman salasanaasi. Peruutettavissa, valitsemallasi voimassaoloajalla. |
| **Pääte ja SSH** | Tavoita etäpalvelimet poistumatta sovelluksesta: SSH-avainten hallinta, SFTP-siirrot, komentopätkät, istunnon tallennus. |
| **Monimalli-AI-chat** | ChatGPT, Claude, Gemini, DeepSeek, Grok ja muut yhdessä käyttöliittymässä, suoratoistettavilla vastauksilla ja vedä ja pudota -kuvilla. API-avainta ei vaadita — tai tuo oma palveluntarjoaja ja päätepiste. |
| **Muistiinpanot ja tietopohja** | WYSIWYG-editori koodilohkoilla, kuvilla, koko tekstin haulla ja tunnisteilla. Tallenna mitä tahansa keskustelusta omaan tietopohjaasi yhdellä napsautuksella. |
| **Ajastetut agenttiajot** | Anna agentille kehote ja aikataulu — cron tai selkokieli kuten "arkipäivinä klo 18" — ja se suoritetaan valitsemallasi koneella, kun olet poissa. |
| **Sähköposti, jonka agenttisi voi lukea** | Yhdistä postilaatikko IMAP:n kautta, mukaan lukien historia, jotta agenttisi voi hakea siitä ja vastata siihen liittyviin kysymyksiin. |
| **Mallien tulostaulukot** | Kuusitoista taulukkoa — chat, koodaus, kuva, video, TTS, ASR, agentit ja muut — lähteistä arena.ai, OpenRouter ja Artificial Analysis. |
| **Kuvakaappaus ja OCR** | Kaappaa, merkitse, kiinnitä ruudulle, poimi teksti ja käännä se — vesileimauksella. |
| **MCP-palvelin** | Ohjaa PandaNpca mistä tahansa MCP-yhteensopivasta asiakassovelluksesta. |

## Missä se toimii

**Windows · macOS · Linux · iOS · mikä tahansa selain** — 29 käyttöliittymäkielellä ja Apple-tyylisellä Liquid Glass -muotoilulla vaaleassa ja tummassa tilassa.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
