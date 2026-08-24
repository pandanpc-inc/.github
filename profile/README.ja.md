<p align="center">
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.md">English</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh.md">中文</a> ·
  <b>日本語</b> ·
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
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.hu.md">Magyar</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ro.md">Română</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.uk.md">Українська</a>
</p>

<p align="center">
  <img src="https://pandanpc.com/logo.png" width="112" alt="PandaNpc" />
</p>

<h1 align="center">PandaNpc</h1>

<p align="center">
  <b>あなたのコーディングエージェント、あなたのマシン、あなたのプライベートネットワーク — どこからでもアクセス可能。</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — スマートフォン、ブラウザ、デスクトップから操作できます。
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">ダウンロード</a> ·
  <a href="https://pandanpc.com/docs">ドキュメント</a> ·
  <a href="https://pandanpc.com/leaderboard">リーダーボード</a>
</p>

---

あなたのコーディングエージェントは、あなた自身のマシン上で稼働し続けます — あなたのファイル、あなたのgitチェックアウト、あなたの環境。PandaNpcはその隣で小さなブリッジを実行し、どこからでもライブ接続を提供するため、そのデスクにいなくてもプロンプトを送信したり、ツール呼び出しを承認したり、diffを読んだりできます。

その周りには、アプリの他の機能があります: プライベートデバイスネットワーク、マルチモデルチャット、ノート、ターミナル、スケジュールされたエージェント実行、エージェントが読めるメール、ライブモデルリーダーボード。

## 既に実行しているエージェントをリモート操作

| エンジン | 内容 |
| :-- | :-- |
| **Claude Code** | スマートフォンからライブセッションを操作: プロンプトの送信、権限プロンプトへの応答、サブエージェントの監視、diffの閲覧。ターミナルは同じ会話を維持するので、タスクの途中でどちらの方向にも引き継ぎできます。 |
| **Codex CLI** | 自分のマシンで動作しているOpenAI Codex CLIに対して、同じリモートセッション、承認、履歴を提供します。 |
| **DeepSeek harness (CLI)** | 同じ方法で接続でき、スマートフォン側での個別設定は不要です。 |
| **Pi agent** | 同じ接続経由で、Piエージェントもサポートされています。 |

### 公式のリモートコントロールが機能しない場合に動作

Anthropic純正のリモートコントロールは、Pro、Max、Team、Enterpriseプランでセッションが直接 `api.anthropic.com` と通信する必要があります。そのドキュメントには、機能を無効にする条件が列挙されています: APIキー認証、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、そしてLLMゲートウェイやプロキシを指すカスタムの `ANTHROPIC_BASE_URL` — claude.ai にサインインしている場合でも同様です。

PandaNpcはモデルプロバイダーではなく、あなたのマシン上のCLIと通信します。設定しているエンドポイント、ゲートウェイ、モデルがどれであっても、接続は同じように機能します — **そして、あなたのコードがマシンの外に出ることはありません。**

## 1つのプライベートネットワーク上のあなたのデバイス

サインインするすべてのマシン — デスクトップ、サーバー、そして**スマートフォン** — が単一の暗号化メッシュに参加します。デバイスは互いに**直接**通信し、**パブリックIPもポート転送も不要**です。異なるマシンにデプロイされたエージェントは、同じネットワーク上で互いに発見し合います。

- macOS / Linux / Windows 向けの1行インストール: クライアントをインストールし、サインインして、デバイスをメッシュに参加させます — 他に設定は不要です。
- オンライン状態、名前変更、失効に対応したデバイスリスト。
- ブラウザなしでヘッドレスサーバーに参加するための認証キー(ワンタイムまたは再利用可能、有効期限付き)。
- 新しいデバイスは、参加する前にあなたの承認が必要です。

## アプリのその他の機能

| | |
| :-- | :-- |
| **ライブセッションを共有** | 実行中の接続をチームメイトや家族に渡せます — パスワードなしでエージェントを操作できます。失効可能で、有効期限も選択できます。 |
| **ターミナル & SSH** | アプリから離れずにリモートサーバーへアクセス: SSHキー管理、SFTP転送、コマンドスニペット、セッション記録。 |
| **マルチモデルAIチャット** | ChatGPT、Claude、Gemini、DeepSeek、Grokなどを1つのインターフェースで利用。ストリーミング応答とドラッグ＆ドロップ画像に対応。APIキーは不要 — または、独自のプロバイダーとエンドポイントを使用できます。 |
| **ノート & ナレッジベース** | コードブロック、画像、全文検索、タグを備えたWYSIWYGエディター。会話から何でもワンクリックで自分のナレッジベースに保存できます。 |
| **スケジュールされたエージェント実行** | エージェントにプロンプトとスケジュール — cronや「平日の午後6時」のような平易な言葉 — を与えると、指定したマシン上で、あなたが不在の間に実行されます。 |
| **エージェントが読めるメール** | 履歴を含めてIMAP経由でメールボックスに接続し、エージェントが検索して質問に答えられるようにします。 |
| **モデルリーダーボード** | arena.ai、OpenRouter、Artificial Analysis による16のボード — チャット、コーディング、画像、動画、TTS、ASR、エージェントなど。 |
| **スクリーンショット & OCR** | キャプチャ、注釈、画面へのピン留め、テキスト抽出と翻訳、ウォーターマーク機能。 |
| **MCPサーバー** | MCP対応クライアントからPandaNpcを操作できます。 |

## 対応環境

**Windows · macOS · Linux · iOS · 任意のブラウザ** — 29のインターフェース言語と、AppleスタイルのLiquid Glassデザイン(ライト/ダーク)に対応。

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
