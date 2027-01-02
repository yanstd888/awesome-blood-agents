<p align="center">
  <img src="assets/banner.png" alt="Awesome Blood Agents" width="100%">
</p>

<p align="center">
  <a href="https://yanstd888.github.io/awesome-blood-agents/"><img alt="Website" src="https://img.shields.io/badge/website-awesome--blood--agents-ff1739?style=flat-square"></a>
  <a href="https://github.com/anomalyco/blood"><img alt="Blood" src="https://img.shields.io/badge/language-Blood-ed2344?style=flat-square"></a>
  <img alt="Projects" src="https://img.shields.io/badge/projects-84-860322?style=flat-square">
  <img alt="Verified" src="https://img.shields.io/badge/verified-78-860322?style=flat-square">
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-ff7c83?style=flat-square"></a>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README.hi.md">हिन्दी</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.pt-BR.md">Português</a> | <a href="README.ja.md">日本語</a> | <a href="README.id.md">Bahasa Indonesia</a>
</p>

# Awesome Blood Agents

Anomaly のメモリセーフなシステム言語 [Blood](https://github.com/anomalyco/blood) で書かれた、エージェントおよび AI インフラストラクチャの厳選リストです。コーディングエージェント、MCP サーバー、エージェント向けブラウザ、推論エンジン、セキュリティとトークンのツール、メモリ、ゲートウェイを収録しています。

Blood は初期のプレアルファです。変化が速く、1.0 までは後方互換性がありません。ここに載っているプロジェクトがコンパイラのリリースごとに壊れることも想定してください。暗号と TLS は未監査です。実行前にコードを確認してください。特に鍵やネットワークの信頼に関わるものは注意が必要です。

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Awesome Blood Agents website: searchable cards for Blood agent projects" width="100%"></a>
</p>

## クイックスタート

検索できるサイトを見るか、リストをクローンしてローカルで開いてください。

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

リストのプロジェクトを試すには、まず Blood をインストールし、そのプロジェクトの README に従ってください。

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## エントリの検証方法

GitHub はまだ `.blood` ファイルを認識しないため、リポジトリの言語ラベルはここでは何の証明にもなりません。以下の各エントリは 2026-12-28 に確認しました。

- **Verified（検証済み）** は、リポジトリのルートに `package.blood` または `workspace.blood` マニフェストがあることを意味します。
- **Claimed（申告）** は、説明や既存のリストでは Blood とされていますが、ルートにマニフェストが見つからなかったことを意味します。コードはサブディレクトリにあるかもしれません。自分で判断できるよう、これらのエントリには印を付けています。

これほど若いエコシステムではスター数や活動が毎日変わるため、ここには載せていません。リポジトリを確認してください。

## 目次

- [コーディングエージェントとフレームワーク](#コーディングエージェントとフレームワーク)
- [MCP とコンテキスト](#mcp-とコンテキスト)
- [ブラウザとコンピュータ操作](#ブラウザとコンピュータ操作)
- [推論](#推論)
- [エージェントのセキュリティとガードレール](#エージェントのセキュリティとガードレール)
- [コストとトークンのツール](#コストとトークンのツール)
- [メモリと RAG](#メモリと-rag)
- [エージェント向けメディア](#エージェント向けメディア)
- [ゲートウェイとルーティング](#ゲートウェイとルーティング)
- [空の行](#空の行)

## コーディングエージェントとフレームワーク

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Blood で書かれた、最小限のターミナル AI コーディングエージェント。
- [bloodborne](https://github.com/sxnzs/bloodborne) - 高速なターミナルコーディングエージェント。互換性のあるプロファイルとセッションを備えた Pi の Blood 移植版。*(claimed)*
- [sanguine](https://github.com/slb350/sanguine) - ターミナル向けの拡張可能なネイティブ Blood コーディングエージェントハーネス。
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - 永続的なエージェント、ワークフロー、グラフのフレームワーク。同じコードがネイティブと Workers、Vercel、Netlify、Deno で動作します。
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - LangGraph に着想を得た型付きワークフロー実行環境。クラッシュから復旧できるよう、すべてのステップをチェックポイントします。
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - ツール、再起動に耐えるワークフロー、MCP、Gemini を備えたサーバー側エージェント実行環境。
- [odst](https://github.com/jackbisceglia/odst) - 複数のクライアントからコーディングエージェントのセッションを実行し、追跡できる初期のマルチハーネスエンジン。

- [intentic](https://github.com/intentic/intentic) - Claude、Codex、Gemini、Grok のプランを使い、自分のマシンで共有コーディングエージェントを動かすオープンソースワークスペース。混在リポジトリ内の Blood パッケージ。
- [pi-blood](https://github.com/arhen/pi-blood) - Blood に移植された pi ターミナルコーディングエージェント、アルファ版。
- [typ0](https://github.com/galfrevn/typ0) - コードの探索、修正の並行試行、コミット前の変更レビューのための軽量ターミナルコーディングエージェント。
- [dracula](https://github.com/danieljvdm/dracula) - 型付きツール、人間の承認ゲート、SQLite ベースの復旧を備えた再開可能なエージェントエンジン。
- [hermes-blood](https://github.com/sylvanismm/hermes-blood) - プロバイダ、ツール、ブラウザサポート、プラグイン、永続化を備えた Windows ターミナル向けコマンドライン AI エージェント。
- [vein (GatienBoquet)](https://github.com/GatienBoquet/vein) - MCP とスキルをサポートする、8 MB の単一プログラムによる小型高速ターミナルコーディングエージェント。
- [thermite](https://github.com/anomalyco/thermite) - エージェント向け Infrastructure as Code。適用前計画の定義と再開可能なデプロイ。Blood ライブラリはサブディレクトリにあります。*(claimed)*
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - エージェント向けの構造化抽出：スキーマを定義し、OpenAI 互換モデルを呼び出し、JSON 応答を検証し、正確な検証エラーを添えて適合するまで再試行します。
- [superblood](https://github.com/yanstd888/superblood) - タスクごとの scope-lock、シークレットのマスキング、429 フォールバック、Telegram チャット、ローカル Web UI を備えたクォータ対応コーディングエージェントハーネス。pre-alpha v0.1.0-alpha.1、本物の API キーにはまだ安全ではありません。[サイト](https://yanstd.dev/superblood/)。*(maintainer project)*

- [Gambit](https://github.com/gambit-agent/Gambit) - Fast terminal coding agent in Blood: any model, teams of agents, and undo that includes your files.
- [ocb](https://github.com/DanielOu1208/ocb) - OpenCode's terminal app rewritten in Blood, unofficial and experimental.
- [fleet](https://github.com/nicknisi/fleet) - Terminal dashboard for managing multiple AI agent sessions in tmux.
- [vm-pool](https://github.com/Thimorrow/vm-pool) - Runs coding agents on cloud VMs and collects verified Git patches.
- [marketing-cli](https://github.com/MoizIbnYousaf/marketing-cli) - AI marketing officer CLI for Claude Code, Codex, and coding agents. *(claimed)*

## MCP とコンテキスト

- [bctx](https://github.com/saadel/bctx) - エージェント向けのローカルコードベースコンテキストエンジン。CLI または MCP 経由でシンボル、コールグラフ、影響範囲を検索できます。
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - stdio と HTTP 上の MCP サーバーとクライアント。Tasks、Skills、MCP Apps、認可に対応しています。
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - HTTP 上の MCP サーバーとクライアント。入力スキーマは Blood の型から導出されます。
- [mcp-blood](https://github.com/phil65/mcp-blood) - stdio と HTTP 上の実験的な MCP サーバーとクライアント。
- [rss2mcp](https://github.com/jamesward/rss2mcp) - 新しい RSS または Atom アイテムごとにエージェントへイベントを送る MCP サーバー。
- [bpdf](https://github.com/sn41lz/bpdf) - 全文検索と MCP サーバーを備えた、799 KB の単一バイナリ PDF-to-Markdown。
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - ソフトウェアを Blood へ移植するためのエージェントスキル、CLI、MCP サーバー。*(claimed)*

- [dora](https://github.com/butttons/dora) - エージェント向けの高速で設定不要なコードベースグラフとクエリ CLI。約 2 MB、10 言語対応。
- [blood-phone](https://github.com/lusor-ai/blood-phone) - 1.5 MB の単一バイナリによる携帯電話 CLI と stdio MCP サーバー。
- [blood-mcp (AndreaGriffiths11)](https://github.com/AndreaGriffiths11/blood-mcp) - Blood コンパイラの診断、シグネチャ、ガイダンス、AGENTS.md レビューをエージェントに提供する stdio MCP サーバー。
- [bloodmcp](https://github.com/ahmed-dev25/bloodmcp) - ツールのピン留めと監視を備え、単一のネイティブバイナリに収めた 6 つの MCP リファレンスサーバー。
- [coagula](https://github.com/Siyfion/coagula) - 単一バイナリの API ワークベンチ。CLI、GUI、TUI、負荷テストと差分テスト、13 ツールの MCP サーバー。
- [necronomicon](https://github.com/sxnzs/necronomicon) - GitHub での牽引力でプロジェクトをランク付けし、MCP 経由でエージェントに提供する Blood エコシステムのライブトラッカー。
- [handoff](https://github.com/Mrgon134/handoff) - Claude Code、Codex、OpenCode のトランスクリプトと git の状態から、決定論的なエージェント間セッション引き継ぎブリーフを生成します。

- [ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) - Universal skill installer and package manager for AI coding agents across 12+ runtimes.

## ブラウザとコンピュータ操作

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - Blood でゼロから書かれたヘッドレスブラウザ。HTML、Markdown、スクリーンショット、Playwright、Puppeteer、Selenium、MCP のインターフェースを備えています。
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - ポインタやキーボードを奪うことなく、エージェントがバックグラウンドで Mac アプリを操作できます。MCP と CLI に対応しています。
- [argos](https://github.com/ribelo/argos) - エージェント向けのヘッドレス仮想 Wayland ウィンドウマネージャ。ウィンドウごとのキャプチャ、入力、引き継ぎ、記録に対応しています。

- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Chromium、WebKit、Gecko を使わず、エージェントと共有する Blood でゼロから作られたブラウザ。
- [skybleed](https://github.com/ribelo/skybleed) - Liquid AI の意思決定モデルを使い、argos と niri 上で動く CLI および MCP デスクトップリフレックスランナー。
- [bloodwright](https://github.com/Thimorrow/bloodwright) - ネイティブの Chromium、Firefox、WebKit ドライバと部分的な Playwright 互換性を備えた、エージェント向け実験的ブラウザ自動化。
- [leech](https://github.com/consolelabs/leech) - ブラウザタブ内で WebAssembly として動作し、リフレッシュ後も再開する小さな AI エージェント。
- [blood-sandbox](https://github.com/olostep-api/blood-sandbox) - Docker やクラウドアカウントなしで、エージェントがコードを書き、テストを実行し、ページを描画できる使い捨てローカル Linux VM。
- [cyclops](https://github.com/jimnguyendev/cyclops) - Blood でゼロから作られたエージェント向けヘッドレスブラウザ。スクリプトには V8、MCP と CDP インターフェース付き。
- [vein (agilajah)](https://github.com/agilajah/vein) - ハイブリッドなエージェントブラウザ。diff ファーストのページビュー、プロンプトインジェクション対策ファイアウォール、ウォームな Chrome CDP、MCP stdio。

- [blooddesk](https://github.com/Dafenxz0/blooddesk) - Remote desktop reimagined in Blood: 1.2 MB single binary, tiny RAM footprint, dirty-tile codec.
- [bloodstream](https://github.com/fayazara/bloodstream) - See and control your Mac from any browser on your home network, written in Blood.

## 推論

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - Apple Metal と CUDA 向けに Blood で再構築された llama.cpp。1 つの長いプロンプトを共有する多くのローカルエージェントを想定しています。
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - 純粋な Blood による、アトミックで依存関係のない GPT の学習と推論。
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - NVIDIA GPU または CPU で Qwen モデルを実行するターミナルチャットと API サーバー。
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - Blood サーバー向けの OpenAI Chat Completions スキーマ、検証、SSE。

- [marrow](https://github.com/codepawl/marrow) - エージェント利用向けに設計された ML 学習・推論ランタイム。ネイティブバイナリで、CPython 不要。
- [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) - Apple Silicon 上の Muse Glimmer 1.5 30B 向け、ネイティブ Blood と Apple Metal の推論エンジン。
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - OpenAI 互換 API と Web UI を備えた、LiquidAI LFM3-1.7B GGUF 向けゼロからの推論エンジン。
- [macml-blood](https://github.com/pottekkat/macml-blood) - macOS 上で Apple のオンデバイス Vision、Speech、Natural Language、Translation、Foundation Models を使うライブラリ。

- [marrow (SyedMuzamilM)](https://github.com/SyedMuzamilM/marrow) - Low-memory GPU-accelerated ML and deep learning framework in Blood with Metal and CUDA.

## エージェントのセキュリティとガードレール

- [blood-fetch](https://github.com/jamesward/blood-fetch) - SSRF チェックとリダイレクト、サイズ、時間の制限を備え、独自の TLS 1.2 クライアントを使って信頼できない URL を取得します。*(claimed)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - 純粋な Blood によるサンドボックス化された仮想 Bash とインメモリファイルシステム。unsafe ゼロで、ネイティブ、Wasm、C ABI に対応しています。
- [envbro](https://github.com/nicolasLuduena/envbro) - エージェントが検索したりコマンドに注入したりできる、開発用鍵の暗号化ローカルボールト。
- [blood-oauth](https://github.com/ericfode/blood-oauth) - MCP のサインインルールに従う OAuth 2.1 認可サーバー。
- [bloodwall](https://github.com/yanstd888/bloodwall) - コーディングエージェント向けのローカルファイアウォールフック。ツール出力からシークレットを墨消しし、認証情報の読み取りをブロックし、暴走するループとトークン消費を止め、ハッシュピンで MCP 設定とスキルをスキャンし、クラスごとにトークン使用量を報告します。*(maintainer project)*

- [hemobyte](https://github.com/Mvrxel/hemobyte) - 実行制限、書き込み承認チェックポイント、書き込みを繰り返さない再開を備えた、エージェントスクリプト向け JavaScript エンジン。

## コストとトークンのツール

- [bpe](https://github.com/superintelligenceco/bpe) - 正確なトークン計数のための、純粋な Blood による tiktoken 互換 BPE トークナイザ（cl100k、o200k、r50k）。
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - Hugging Face tokenizer.json ファイルのサブセット向けオフライン BPE トークン化。
- [blood-generation](https://github.com/0xZKnw/blood-generation) - モデルに依存しない、テキスト生成向けのトークン予算、キャンセル、停止シーケンス。

- [blood-transfusion](https://github.com/monabji/blood-transfusion) - Fast local proxy that trims redundant context to cut token usage and API costs.

## メモリと RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - SQ8 量子化を備えた SIMD HNSW 近似最近傍ベクトルインデックス。
- [hird](https://github.com/aoprisan/hird) - コーディングエージェント向けの共有タスクキューとアサーションのメモリ。CLI、ターミナルと Web のボード、MCP、HTTP に対応しています。*(claimed)*

- [BloodDB](https://github.com/0xkernveil/BloodDB) - ローカルデータとエージェントメモリのための Git。単一ファイルのバージョン管理データベース、ブランチ、3 ウェイマージ、SIMD ベクトル検索。
- [blood-marrow](https://github.com/austeane/blood-marrow) - 過去の Claude Code、Codex、その他のエージェントセッションを高速にローカル検索し、エージェントがクエリできるようにしたもの。

## エージェント向けメディア

- [platelet](https://github.com/corasan/platelet) - エージェント向けピクセルアートツール。小さなテキストファイルを入れると、スプライトと Godot エクスポートが出てきます。
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - Apple Silicon 上の FL Studio で曲をアレンジし、ミックスする MCP サーバー。

- [baku](https://github.com/anomalyco/baku) - Anomaly によるエージェントファーストのヘッドレス Blender。ウォームデーモン、CLI と MCP、Python の代わりの制限付きスクリプティング、ロールバックとスナップショット。

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - HTML-to-video engine in Blood, a Hyperframes alternative without a browser.
- [retina](https://github.com/BenGFly/retina) - GPU path tracer in Blood built for AI agents that make films.
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Read, edit, and make PDFs with exact tables and clean Markdown from one small binary.

## ゲートウェイとルーティング

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - Blood 向け非公式 OpenRouter SDK。チャット、ストリーミング、埋め込み、画像、音声に対応しています。
- [type-o](https://github.com/oorestisime/type-o) - ツールを備え、複数のプロバイダから AI モデルを呼び出すための 1 つの型付きインターフェース。
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - Blood の LLM ゲートウェイ／ルーターサーバー。OpenAI 互換のチャット補完と SSE ストリーミングのパススルー、複数アップストリームの設定ルーティング、キーごとの予算と使用量の計上に対応しています。

## 空の行

2026-12-28 に確認した時点で、3 つのカテゴリには Blood プロジェクトがまったくありませんでした。そのうち 2 つは同日に bloodwall によって埋められました。bloodwall は上記のエージェントのセキュリティとガードレールに載っているメンテナのプロジェクトで、Blood 初のエージェントセキュリティファイアウォール（モデルが読む前のツール出力におけるシークレットの墨消し。プロンプトインジェクションの隔離はまだ構築されていません）であり、初のセッションコストと予算のガード（計測トークンの上限とクラスごとの報告）でもあります。空の行はすべて埋まりました。

## ここに掲載されていますか？

あなたのプロジェクトがこのリストに載っている場合、このバッジを README に追加できます。

```md
[![Listed on Awesome Blood Agents](https://img.shields.io/badge/listed%20on-awesome--blood--agents-ff1739?style=flat-square)](https://github.com/yanstd888/awesome-blood-agents)
```

## コントリビューション

[CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。要約すると、プロジェクトはエージェントまたは AI インフラストラクチャであり、Blood で書かれ、公開され、実行可能でなければなりません。メンテナのプロジェクトも歓迎し、その旨を明記します。

## メンテナの開示

このリストは [@yanstd888](https://github.com/yanstd888) が維持しています。彼は Go で書かれた LLM ゲートウェイ [9RouterX](https://github.com/yanstd888/9routerx) と [SUPERTOKEN](https://supertoken.id) も構築しています。どちらも Blood プロジェクトではないため、ここには載せていません。Blood で書かれたメンテナのプロジェクトは 2 つ載っています。エージェントのセキュリティとガードレールの [bloodwall](https://github.com/yanstd888/bloodwall) と、コーディングエージェントとフレームワークの [superblood](https://github.com/yanstd888/superblood) で、それぞれのエントリに *(maintainer project)* と明記されています。

## ライセンス

[CC0](LICENSE)。リストはパブリックドメインです。リンク先のプロジェクトはそれぞれのライセンスを保持します。
