<p align="center">
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.md">English</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh.md">中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ko.md">한국어</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh-HK.md">繁體中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.es.md">Español</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.fr.md">Français</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <b>Português</b> ·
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
  <b>Seus agentes de codificação, suas máquinas, sua rede privada — acessíveis de qualquer lugar.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — controlados a partir do seu celular, navegador ou desktop.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Baixar</a> ·
  <a href="https://pandanpc.com/docs">Documentação</a> ·
  <a href="https://pandanpc.com/leaderboard">Rankings</a>
</p>

---

Seu agente de codificação continua rodando na sua própria máquina — seus arquivos, seu checkout git, seu ambiente. O PandaNpc executa uma pequena ponte ao lado dele e oferece uma conexão ao vivo de qualquer lugar, para que você possa enviar um prompt, aprovar uma chamada de ferramenta ou ler o diff sem estar naquela mesa.

Em torno disso está o restante do aplicativo: uma rede privada de dispositivos, chat multimodelo, notas, um terminal, execuções agendadas de agentes, e-mail que seu agente pode ler e rankings de modelos ao vivo.

## Controle remotamente o agente que você já executa

| Engine | O que você obtém |
| :-- | :-- |
| **Claude Code** | Conduza uma sessão ao vivo pelo celular: envie prompts, responda a solicitações de permissão, acompanhe subagentes, leia o diff. Seu terminal mantém a mesma conversa, então você pode fazer a transferência no meio da tarefa em qualquer direção. |
| **Codex CLI** | A mesma sessão remota, aprovações e histórico para o OpenAI Codex CLI rodando na sua própria máquina. |
| **DeepSeek harness (CLI)** | Conecte da mesma forma, sem configuração adicional no lado do celular. |
| **Pi agent** | Também suportado, pela mesma conexão. |

### Funciona quando o controle remoto oficial não funciona

O controle remoto da própria Anthropic exige que sua sessão fale diretamente com `api.anthropic.com` em um plano Pro, Max, Team ou Enterprise. Sua documentação lista o que o desativa: autenticação por chave de API, Amazon Bedrock, Agent Platform do Google Cloud, Microsoft Foundry e qualquer `ANTHROPIC_BASE_URL` personalizada apontando para um gateway ou proxy de LLM — mesmo se você estiver conectado com claude.ai.

O PandaNpc fala com a CLI da sua máquina, não com um provedor de modelos. Seja qual for o endpoint, gateway ou modelo que você configurou, a conexão funciona da mesma forma — **e seu código nunca sai da sua máquina.**

## Seus dispositivos em uma rede privada

Cada máquina em que você faz login — desktops, servidores e seu **celular** — entra em uma única malha criptografada. Os dispositivos se encontram e conversam **diretamente**, sem **IP público e sem redirecionamento de porta**. Agentes implantados em máquinas diferentes se descobrem nessa mesma rede.

- Instalação em uma linha no macOS / Linux / Windows: instala o cliente, faz login e conecta o dispositivo à sua malha — nada mais para configurar.
- Lista de dispositivos com estado online, renomear e revogar.
- Chaves de autenticação (descartáveis ou reutilizáveis, com validade) para entrar em um servidor headless sem navegador.
- Novos dispositivos devem ser aprovados por você antes de entrarem.

## Mais no aplicativo

| | |
| :-- | :-- |
| **Compartilhar uma sessão ao vivo** | Passe uma conexão ativa para um colega ou familiar — eles controlam seu agente sem a sua senha. Revogável, com validade que você escolhe. |
| **Terminal e SSH** | Alcance servidores remotos sem sair do aplicativo: gerenciamento de chaves SSH, transferências SFTP, trechos de comando, gravação de sessão. |
| **Chat de IA multimodelo** | ChatGPT, Claude, Gemini, DeepSeek, Grok e outros em uma única interface, com respostas em streaming e imagens arrastar e soltar. Nenhuma chave de API necessária — ou use seu próprio provedor e endpoint. |
| **Notas e base de conhecimento** | Um editor WYSIWYG com blocos de código, imagens, pesquisa de texto completo e tags. Salve qualquer coisa de uma conversa na sua própria base de conhecimento com um clique. |
| **Execuções agendadas de agentes** | Dê a um agente um prompt e um agendamento — cron, ou linguagem simples como "dias úteis às 18h" — e ele roda na máquina que você escolher, enquanto você está fora. |
| **E-mail que seu agente pode ler** | Conecte uma caixa de correio via IMAP, incluindo histórico, para que seu agente possa pesquisar e responder perguntas sobre ela. |
| **Rankings de modelos** | Dezesseis rankings — chat, codificação, imagem, vídeo, TTS, ASR, agentes e mais — do arena.ai, OpenRouter e Artificial Analysis. |
| **Captura de tela e OCR** | Capture, anote, fixe na tela, extraia texto e traduza-o, com marca d'água. |
| **Servidor MCP** | Controle o PandaNpc a partir de qualquer cliente compatível com MCP. |

## Onde roda

**Windows · macOS · Linux · iOS · qualquer navegador** — com 29 idiomas de interface e um design Liquid Glass estilo Apple em claro e escuro.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
