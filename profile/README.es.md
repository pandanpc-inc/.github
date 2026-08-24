<p align="center">
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.md">English</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh.md">中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ko.md">한국어</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh-HK.md">繁體中文</a> ·
  <b>Español</b> ·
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
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.hu.md">Magyar</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ro.md">Română</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.uk.md">Українська</a>
</p>

<p align="center">
  <img src="https://pandanpc.com/logo.png" width="112" alt="PandaNpc" />
</p>

<h1 align="center">PandaNpc</h1>

<p align="center">
  <b>Tus agentes de codificación, tus máquinas, tu red privada — accesibles desde cualquier lugar.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — controlados desde tu teléfono, navegador o escritorio.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Descargar</a> ·
  <a href="https://pandanpc.com/docs">Documentación</a> ·
  <a href="https://pandanpc.com/leaderboard">Clasificaciones</a>
</p>

---

Tu agente de codificación sigue ejecutándose en tu propia máquina — tus archivos, tu git checkout, tu entorno. PandaNpc ejecuta un pequeño puente junto a él y te ofrece una conexión en vivo desde cualquier lugar, para que puedas enviar un prompt, aprobar una llamada de herramienta o leer el diff sin estar frente a ese escritorio.

Alrededor de eso se encuentra el resto de la aplicación: una red privada de dispositivos, chat multimodelo, notas, un terminal, ejecuciones programadas de agentes, correo que tu agente puede leer y tablas de clasificación de modelos en vivo.

## Controla a distancia el agente que ya ejecutas

| Motor | Qué obtienes |
| :-- | :-- |
| **Claude Code** | Controla una sesión en vivo desde tu teléfono: envía prompts, responde a solicitudes de permiso, observa subagentes, lee el diff. Tu terminal mantiene la misma conversación, así que puedes transferir la tarea a mitad de camino en cualquier dirección. |
| **Codex CLI** | La misma sesión remota, aprobaciones e historial para OpenAI Codex CLI ejecutándose en tu propia máquina. |
| **DeepSeek harness (CLI)** | Conéctate de la misma manera, sin configuración adicional en el lado del teléfono. |
| **Agente Pi** | También es compatible, a través de la misma conexión. |

### Funciona cuando el control remoto oficial no

El control remoto propio de Anthropic requiere que tu sesión hable directamente con `api.anthropic.com` en un plan Pro, Max, Team o Enterprise. Su documentación enumera qué lo desactiva: autenticación con clave de API, Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, y cualquier `ANTHROPIC_BASE_URL` personalizada que apunte a un gateway o proxy de LLM — incluso si has iniciado sesión con claude.ai.

PandaNpc habla con el CLI en tu máquina, no con un proveedor de modelos. Cualquiera que sea el endpoint, gateway o modelo que hayas configurado, la conexión funciona igual — **y tu código nunca sale de tu máquina.**

## Tus dispositivos en una red privada

Cada máquina en la que inicies sesión — ordenadores de escritorio, servidores y tu **teléfono** — se une a una única malla cifrada. Los dispositivos se encuentran y hablan **directamente**, sin **IP pública y sin reenvío de puertos**. Los agentes desplegados en diferentes máquinas se descubren entre sí a través de esa misma red.

- Instalación en una línea en macOS / Linux / Windows: instala el cliente, inicia sesión y une el dispositivo a tu malla — nada más que configurar.
- Lista de dispositivos con estado en línea, renombrado y revocación.
- Claves de autenticación (de un solo uso o reutilizables, con caducidad) para unir un servidor headless sin navegador.
- Los nuevos dispositivos deben ser aprobados por ti antes de poder unirse.

## Más en la aplicación

| | |
| :-- | :-- |
| **Comparte una sesión en vivo** | Pasa una conexión activa a un compañero de equipo o a un familiar — ellos controlan tu agente sin tu contraseña. Revocable, con una caducidad que tú elijas. |
| **Terminal y SSH** | Accede a servidores remotos sin salir de la aplicación: gestión de claves SSH, transferencias SFTP, fragmentos de comandos, grabación de sesiones. |
| **Chat de IA multimodelo** | ChatGPT, Claude, Gemini, DeepSeek, Grok y más en una única interfaz, con respuestas en streaming e imágenes de arrastrar y soltar. No se requiere clave de API — o trae tu propio proveedor y endpoint. |
| **Notas y base de conocimiento** | Un editor WYSIWYG con bloques de código, imágenes, búsqueda de texto completo y etiquetas. Guarda cualquier cosa de una conversación en tu propia base de conocimiento con un clic. |
| **Ejecuciones programadas de agentes** | Dale a un agente un prompt y un horario — cron, o lenguaje natural como "los días de semana a las 6pm" — y se ejecuta en la máquina que elijas, mientras estás fuera. |
| **Correo que tu agente puede leer** | Conecta un buzón de correo a través de IMAP, incluido el historial, para que tu agente pueda buscar en él y responder preguntas al respecto. |
| **Tablas de clasificación de modelos** | Dieciséis tablas — chat, codificación, imagen, video, TTS, ASR, agentes y más — de arena.ai, OpenRouter y Artificial Analysis. |
| **Captura de pantalla y OCR** | Captura, anota, fija en pantalla, extrae texto y tradúcelo, con marca de agua. |
| **Servidor MCP** | Controla PandaNpc desde cualquier cliente compatible con MCP. |

## Dónde se ejecuta

**Windows · macOS · Linux · iOS · cualquier navegador** — con 29 idiomas de interfaz y un diseño Liquid Glass estilo Apple en claro y oscuro.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
