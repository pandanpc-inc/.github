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
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.cs.md">Čeština</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.el.md">Ελληνικά</a> ·
  <b>Magyar</b> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ro.md">Română</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.uk.md">Українська</a>
</p>

<p align="center">
  <img src="https://pandanpc.com/logo.png" width="112" alt="PandaNpc" />
</p>

<h1 align="center">PandaNpc</h1>

<p align="center">
  <b>A kódoló ügynökeid, a gépeid, a privát hálózatod — bárhonnan elérhető.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — vezérelve a telefonodról, böngésződből vagy asztali gépedről.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Letöltés</a> ·
  <a href="https://pandanpc.com/docs">Dokumentáció</a> ·
  <a href="https://pandanpc.com/leaderboard">Ranglisták</a>
</p>

---

A kódoló ügynököd továbbra is a saját gépeden fut — a fájljaid, a git checkoutod, a környezeted. A PandaNpc egy kis hidat futtat mellette, és élő kapcsolatot ad bárhonnan, így küldhetsz promptot, jóváhagyhatsz egy eszközhívást, vagy elolvashatod a diffet anélkül, hogy az íróasztalnál ülnél.

E köré épül az alkalmazás többi része: privát eszközhálózat, többmodelles chat, jegyzetek, terminál, ütemezett ügynökfuttatások, e-mail, amelyet az ügynököd el tud olvasni, és élő modell-ranglisták.

## A már futó ügynököd távvezérlése

| Motor | Mit kapsz |
| :-- | :-- |
| **Claude Code** | Vezess élő munkamenetet a telefonodról: küldj promptokat, válaszolj engedélykérésekre, figyeld az alügynököket, olvasd el a diffet. A terminálod megtartja ugyanazt a beszélgetést, így a feladat közben bármelyik irányban átadhatod a folyamatot. |
| **Codex CLI** | Ugyanaz a távoli munkamenet, jóváhagyások és előzmények a saját gépeden futó OpenAI Codex CLI-hez. |
| **DeepSeek harness (CLI)** | Csatlakozz ugyanúgy, külön beállítás nélkül a telefon oldalán. |
| **Pi agent** | Szintén támogatott, ugyanazon a kapcsolaton keresztül. |

### Akkor működik, amikor a hivatalos távirányítás nem

Az Anthropic saját távirányítása megköveteli, hogy a munkameneted közvetlenül az `api.anthropic.com` címmel beszéljen Pro, Max, Team vagy Enterprise csomagon. A dokumentációja felsorolja, mi kapcsolja ki: API-kulcsos hitelesítés, Amazon Bedrock, Google Cloud Agent Platform, Microsoft Foundry, és bármilyen egyedi `ANTHROPIC_BASE_URL`, amely egy LLM-átjáróra vagy proxyra mutat — még akkor is, ha claude.ai-val vagy bejelentkezve.

A PandaNpc a gépeden futó CLI-vel beszél, nem egy modellszolgáltatóval. Bármilyen végpontot, átjárót vagy modellt is konfiguráltál, a kapcsolat ugyanúgy működik — **és a kódod soha nem hagyja el a gépedet.**

## Az eszközeid egy privát hálózaton

Minden gép, amelyre bejelentkezel — asztali számítógépek, szerverek és a **telefonod** — egyetlen titkosított hálóhoz csatlakozik. Az eszközök megtalálják egymást, és **közvetlenül** kommunikálnak, **nyilvános IP és porttovábbítás nélkül**. A különböző gépeken futó ügynökök ugyanezen a hálózaton fedezik fel egymást.

- Egysoros telepítés macOS / Linux / Windows rendszeren: telepíti a klienst, bejelentkezik, és csatlakoztatja az eszközt a hálódhoz — semmi mást nem kell beállítani.
- Eszközlista online állapottal, átnevezési és visszavonási lehetőséggel.
- Hitelesítési kulcsok (egyszeri vagy újra felhasználható, lejárati idővel) egy böngésző nélküli headless szerver csatlakoztatásához.
- Az új eszközöket jóvá kell hagynod, mielőtt csatlakozhatnának.

## Még több az alkalmazásban

| | |
| :-- | :-- |
| **Élő munkamenet megosztása** | Adj át egy futó kapcsolatot egy csapattársnak vagy családtagnak — ők vezetik az ügynöködet a jelszavad nélkül. Visszavonható, általad választott lejárati idővel. |
| **Terminál és SSH** | Érd el a távoli szervereket az alkalmazás elhagyása nélkül: SSH-kulcskezelés, SFTP-átvitel, parancsrészletek, munkamenet-rögzítés. |
| **Többmodelles AI-chat** | ChatGPT, Claude, Gemini, DeepSeek, Grok és még több egyetlen felületen, streaming válaszokkal és fogd-és-vidd képekkel. Nem szükséges API-kulcs — vagy hozd a saját szolgáltatódat és végpontodat. |
| **Jegyzetek és tudásbázis** | WYSIWYG-szerkesztő kódblokkokkal, képekkel, teljes szöveges kereséssel és címkékkel. Ments el bármit egy beszélgetésből a saját tudásbázisodba egyetlen kattintással. |
| **Ütemezett ügynökfuttatások** | Adj az ügynöknek egy promptot és egy ütemezést — cron, vagy egyszerű nyelv, például "hétköznap 18:00-kor" — és azon a gépen fut, amelyet kiválasztasz, amíg távol vagy. |
| **E-mail, amelyet az ügynököd el tud olvasni** | Csatlakoztass egy postafiókot IMAP-en keresztül, beleértve az előzményeket is, így az ügynököd kereshet benne, és válaszolhat a vele kapcsolatos kérdésekre. |
| **Modell-ranglisták** | Tizenhat ranglista — chat, kódolás, kép, videó, TTS, ASR, ügynökök és még több — az arena.ai, OpenRouter és Artificial Analysis oldaláról. |
| **Képernyőkép és OCR** | Készíts, annotálj, rögzíts a képernyőre, nyerj ki szöveget és fordítsd le, vízjelezéssel. |
| **MCP szerver** | Vezéreld a PandaNpc-t bármely MCP-képes kliensből. |

## Hol fut

**Windows · macOS · Linux · iOS · bármely böngésző** — 29 felületi nyelvvel és Apple-stílusú Liquid Glass dizájnnal, világos és sötét módban.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
