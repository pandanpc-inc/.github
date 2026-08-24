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
  <b>Polski</b> ·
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
  <b>Twoi agenci kodowania, Twoje maszyny, Twoja prywatna sieć — dostępne z dowolnego miejsca.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — sterowane z telefonu, przeglądarki lub komputera.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Pobierz</a> ·
  <a href="https://pandanpc.com/docs">Dokumentacja</a> ·
  <a href="https://pandanpc.com/leaderboard">Rankingi</a>
</p>

---

Twój agent kodowania działa dalej na Twojej własnej maszynie — Twoje pliki, Twój checkout git, Twoje środowisko. PandaNpc uruchamia obok niego mały most i zapewnia Ci połączenie na żywo z dowolnego miejsca, dzięki czemu możesz wysłać prompt, zatwierdzić wywołanie narzędzia lub przeczytać diff, nie siedząc przy tym biurku.

Wokół tego znajduje się reszta aplikacji: prywatna sieć urządzeń, czat wielomodelowy, notatki, terminal, zaplanowane uruchomienia agentów, poczta, którą Twój agent może czytać, oraz rankingi modeli na żywo.

## Zdalnie steruj agentem, którego już uruchamiasz

| Silnik | Co otrzymujesz |
| :-- | :-- |
| **Claude Code** | Prowadź aktywną sesję z telefonu: wysyłaj prompty, odpowiadaj na prośby o pozwolenia, obserwuj subagentów, czytaj diff. Twój terminal zachowuje tę samą rozmowę, więc możesz przekazać zadanie w trakcie w dowolną stronę. |
| **Codex CLI** | Ta sama zdalna sesja, zatwierdzenia i historia dla OpenAI Codex CLI działającego na Twojej własnej maszynie. |
| **DeepSeek harness (CLI)** | Połączysz się w ten sam sposób, bez osobnej konfiguracji po stronie telefonu. |
| **Pi agent** | Również obsługiwany, przez to samo połączenie. |

### Działa tam, gdzie oficjalne zdalne sterowanie zawodzi

Zdalne sterowanie firmy Anthropic wymaga, aby Twoja sesja komunikowała się bezpośrednio z `api.anthropic.com` w planie Pro, Max, Team lub Enterprise. Jego dokumentacja wymienia, co je wyłącza: uwierzytelnianie za pomocą klucza API, Amazon Bedrock, Agent Platform Google Cloud, Microsoft Foundry oraz dowolny niestandardowy `ANTHROPIC_BASE_URL` wskazujący na bramę LLM lub proxy — nawet jeśli jesteś zalogowany na claude.ai.

PandaNpc komunikuje się z CLI na Twojej maszynie, a nie z dostawcą modelu. Niezależnie od tego, jaki endpoint, bramę lub model skonfigurujesz, połączenie działa tak samo — **a Twój kod nigdy nie opuszcza Twojej maszyny.**

## Twoje urządzenia w jednej prywatnej sieci

Każda maszyna, na której się logujesz — komputery stacjonarne, serwery i Twój **telefon** — dołącza do jednej szyfrowanej sieci mesh. Urządzenia odnajdują się nawzajem i komunikują się **bezpośrednio**, **bez publicznego IP i bez przekierowywania portów**. Agenci wdrożeni na różnych maszynach odnajdują się w tej samej sieci.

- Instalacja jednym poleceniem na macOS / Linux / Windows: instaluje klienta, loguje się i dołącza urządzenie do Twojej sieci mesh — nic więcej nie trzeba konfigurować.
- Lista urządzeń ze statusem online, zmianą nazwy i odwołaniem dostępu.
- Klucze uwierzytelniające (jednorazowe lub wielokrotnego użytku, z datą wygaśnięcia) umożliwiające dołączenie do bezgłowego serwera bez użycia przeglądarki.
- Nowe urządzenia muszą zostać przez Ciebie zatwierdzone, zanim będą mogły dołączyć.

## Więcej w aplikacji

| | |
| :-- | :-- |
| **Udostępnianie aktywnej sesji** | Przekaż działające połączenie współpracownikowi lub członkowi rodziny — oni sterują Twoim agentem bez Twojego hasła. Można je cofnąć, a termin wygaśnięcia wybierasz sam. |
| **Terminal i SSH** | Uzyskuj dostęp do zdalnych serwerów bez wychodzenia z aplikacji: zarządzanie kluczami SSH, transfery SFTP, fragmenty poleceń, nagrywanie sesji. |
| **Czat AI z wieloma modelami** | ChatGPT, Claude, Gemini, DeepSeek, Grok i inne w jednym interfejsie, z odpowiedziami strumieniowanymi i obrazami metodą przeciągnij i upuść. Klucz API nie jest wymagany — albo podaj własnego dostawcę i endpoint. |
| **Notatki i baza wiedzy** | Edytor WYSIWYG z blokami kodu, obrazami, pełnotekstowym wyszukiwaniem i tagami. Zapisuj wszystko z rozmowy do swojej bazy wiedzy jednym kliknięciem. |
| **Zaplanowane uruchomienia agentów** | Daj agentowi prompt i harmonogram — cron albo zwykły język, np. "w dni powszednie o 18:00" — a on uruchomi się na wybranej maszynie, gdy Cię nie ma. |
| **Poczta, którą Twój agent może czytać** | Podłącz skrzynkę przez IMAP, łącznie z historią, aby Twój agent mógł w niej wyszukiwać i odpowiadać na pytania na jej temat. |
| **Rankingi modeli** | Szesnaście rankingów — czat, kodowanie, obraz, wideo, TTS, ASR, agenci i więcej — z arena.ai, OpenRouter i Artificial Analysis. |
| **Zrzut ekranu i OCR** | Przechwytywanie, adnotacje, przypinanie do ekranu, wyodrębnianie tekstu i tłumaczenie, z dodawaniem znaku wodnego. |
| **Serwer MCP** | Steruj PandaNpc z dowolnego klienta obsługującego MCP. |

## Gdzie to działa

**Windows · macOS · Linux · iOS · dowolna przeglądarka** — z 29 językami interfejsu oraz utrzymanym w stylu Apple designem Liquid Glass, w wersji jasnej i ciemnej.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
