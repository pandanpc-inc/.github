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
  <b>Italiano</b> ·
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
  <b>I tuoi agenti di coding, le tue macchine, la tua rete privata — raggiungibili da qualsiasi luogo.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — controllati dal tuo telefono, browser o desktop.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Scarica</a> ·
  <a href="https://pandanpc.com/docs">Documentazione</a> ·
  <a href="https://pandanpc.com/leaderboard">Classifiche</a>
</p>

---

Il tuo agente di coding continua a girare sulla tua macchina — i tuoi file, il tuo checkout git, il tuo ambiente. PandaNpc esegue un piccolo bridge accanto ad esso e ti offre una connessione live da qualsiasi luogo, così puoi inviare un prompt, approvare una chiamata di uno strumento o leggere il diff senza essere davanti a quella scrivania.

Attorno a questo c'è il resto dell'app: una rete privata di dispositivi, chat multi-modello, note, un terminale, esecuzioni programmate degli agenti, email che il tuo agente può leggere e classifiche dei modelli live.

## Controlla da remoto l'agente che già esegui

| Motore | Cosa ottieni |
| :-- | :-- |
| **Claude Code** | Guida una sessione live dal tuo telefono: invia prompt, rispondi alle richieste di permessi, osserva i subagent, leggi il diff. Il tuo terminale mantiene la stessa conversazione, così puoi passare il controllo a metà attività in entrambe le direzioni. |
| **Codex CLI** | La stessa sessione remota, approvazioni e cronologia per OpenAI Codex CLI in esecuzione sulla tua macchina. |
| **DeepSeek harness (CLI)** | Connettiti allo stesso modo, senza configurazione separata sul lato telefono. |
| **Pi agent** | Supportato anche sulla stessa connessione. |

### Funziona quando il controllo remoto ufficiale non funziona

Il controllo remoto di Anthropic richiede che la tua sessione parli direttamente con `api.anthropic.com` su un piano Pro, Max, Team o Enterprise. La sua documentazione elenca ciò che lo disattiva: autenticazione con chiave API, Amazon Bedrock, Agent Platform di Google Cloud, Microsoft Foundry e qualsiasi `ANTHROPIC_BASE_URL` personalizzato che punta a un gateway o proxy LLM — anche se hai effettuato l'accesso con claude.ai.

PandaNpc parla con la CLI sulla tua macchina, non con un provider di modelli. Qualunque endpoint, gateway o modello tu abbia configurato, la connessione funziona allo stesso modo — **e il tuo codice non lascia mai la tua macchina.**

## I tuoi dispositivi su un'unica rete privata

Ogni macchina su cui accedi — desktop, server e il tuo **telefono** — entra a far parte di una singola mesh crittografata. I dispositivi si trovano e comunicano **direttamente**, **senza IP pubblico e senza port forwarding**. Gli agenti distribuiti su macchine diverse si scoprono reciprocamente attraverso quella stessa rete.

- Installazione con una riga su macOS / Linux / Windows: installa il client, accede e unisce il dispositivo alla tua mesh — nient'altro da configurare.
- Elenco dispositivi con stato online, rinomina e revoca.
- Chiavi di autenticazione (monouso o riutilizzabili, con scadenza) per unire un server headless senza browser.
- I nuovi dispositivi devono essere approvati da te prima di potersi unire.

## Altre funzionalità nell'app

| | |
| :-- | :-- |
| **Condividi una sessione live** | Passa una connessione attiva a un collega o a un familiare — possono controllare il tuo agente senza la tua password. Revocabile, con una scadenza che scegli tu. |
| **Terminale e SSH** | Raggiungi server remoti senza uscire dall'app: gestione delle chiavi SSH, trasferimenti SFTP, frammenti di comandi, registrazione delle sessioni. |
| **Chat AI multi-modello** | ChatGPT, Claude, Gemini, DeepSeek, Grok e altri in un'unica interfaccia, con risposte in streaming e immagini trascinabili. Nessuna chiave API richiesta — oppure porta il tuo provider e endpoint. |
| **Note e knowledge base** | Un editor WYSIWYG con blocchi di codice, immagini, ricerca full-text e tag. Salva qualsiasi cosa da una conversazione nella tua knowledge base con un clic. |
| **Esecuzioni programmate degli agenti** | Dai a un agente un prompt e una pianificazione — cron, o linguaggio naturale come "giorni feriali alle 18:00" — e verrà eseguito sulla macchina che scegli, mentre sei via. |
| **Email che il tuo agente può leggere** | Collega una casella di posta tramite IMAP, inclusa la cronologia, così il tuo agente può cercare e rispondere a domande al riguardo. |
| **Classifiche dei modelli** | Sedici classifiche — chat, coding, immagine, video, TTS, ASR, agenti e altro — da arena.ai, OpenRouter e Artificial Analysis. |
| **Screenshot e OCR** | Cattura, annota, fissa sullo schermo, estrai il testo e tradiscilo, con filigrana. |
| **Server MCP** | Controlla PandaNpc da qualsiasi client compatibile con MCP. |

## Dove funziona

**Windows · macOS · Linux · iOS · qualsiasi browser** — con 29 lingue dell'interfaccia e un design Liquid Glass in stile Apple in chiaro e scuro.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
