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

一份精选的、用 [Blood](https://github.com/anomalyco/blood)（Anomaly 的内存安全系统语言）编写的 Agent 与 AI 基础设施清单。包括编码 Agent、MCP 服务器、面向 Agent 的浏览器、推理引擎、安全与 Token 工具、记忆系统和网关。

Blood 仍处于早期 pre-alpha 阶段，变化很快，1.0 之前不保证向后兼容。这里的项目可能会随编译器版本更新而失效。它的密码学和 TLS 实现尚未经过审计；运行前请审查代码，尤其是涉及密钥或网络信任的部分。

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Awesome Blood Agents website: searchable cards for Blood agent projects" width="100%"></a>
</p>

## 快速开始

浏览可搜索的站点，或者克隆这份清单并在本地打开：

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

要试用清单中的项目，先安装 Blood，再按照该项目的 README 操作：

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## 条目如何验证

GitHub 目前还不识别 `.blood` 文件，所以仓库的语言标签在这里说明不了什么。以下每个条目都在 2026-12-28 检查过：

- **Verified（已验证）** 表示仓库根目录有 `package.blood` 或 `workspace.blood` 清单文件。
- **Claimed（自称）** 表示项目描述或已有清单称它使用 Blood，但根目录没有清单文件。代码可能位于子目录中。这类条目会标出，方便你自行判断。

在这么年轻的生态里，star 和活跃度每天都在变，所以这里不列出这些数字。请直接查看仓库。

## 目录

- [编码 Agent 与框架](#编码-agent-与框架)
- [MCP 与上下文](#mcp-与上下文)
- [浏览器与计算机操作](#浏览器与计算机操作)
- [推理](#推理)
- [Agent 安全与防护栏](#agent-安全与防护栏)
- [成本与 Token 工具](#成本与-token-工具)
- [记忆与 RAG](#记忆与-rag)
- [面向 Agent 的媒体](#面向-agent-的媒体)
- [网关与路由](#网关与路由)
- [空缺类别](#空缺类别)

## 编码 Agent 与框架

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - 用 Blood 编写的极简终端 AI 编码 Agent。
- [bloodborne](https://github.com/sxnzs/bloodborne) - 快速的终端编码 Agent，Pi 的 Blood 移植版，profile 与会话兼容。*(claimed)*
- [sanguine](https://github.com/slb350/sanguine) - 可扩展的原生 Blood 终端编码 Agent harness。
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - 持久化的 Agent、工作流与图框架；同一份代码可原生运行，也可跑在 Workers、Vercel、Netlify 和 Deno 上。
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - 受 LangGraph 启发的类型化工作流运行时，每一步都做 checkpoint，崩溃后可恢复。
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - 服务端 Agent 运行时，带工具、重启不丢失的工作流、MCP 和 Gemini。
- [odst](https://github.com/jackbisceglia/odst) - 早期的多 harness 引擎，可从多个客户端运行和跟进编码 Agent 会话。

- [intentic](https://github.com/intentic/intentic) - 开源工作区，可在自己的机器上共享编码 Agent，使用 Claude、Codex、Gemini 或 Grok 套餐；混合仓库中包含 Blood 包。
- [pi-blood](https://github.com/arhen/pi-blood) - 移植到 Blood 的 pi 终端编码 Agent，alpha 阶段。
- [typ0](https://github.com/galfrevn/typ0) - 轻量级终端编码 Agent，可探索代码、并行尝试修复，并在提交前审查变更。
- [dracula](https://github.com/danieljvdm/dracula) - 可恢复的 Agent 引擎，带类型化工具、人工审批关卡和基于 SQLite 的恢复机制。
- [hermes-blood](https://github.com/sylvanismm/hermes-blood) - 面向 Windows 终端的命令行 AI Agent，带 provider、工具、浏览器支持、插件和持久化。
- [vein (GatienBoquet)](https://github.com/GatienBoquet/vein) - 小巧快速的终端编码 Agent，单个 8 MB 程序，支持 MCP 和 skill。
- [thermite](https://github.com/anomalyco/thermite) - 面向 Agent 的基础设施即代码：先计划后应用的定义与可恢复部署，Blood 库位于子目录中。*(claimed)*
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - 面向智能体的结构化提取：定义 schema，调用 OpenAI 兼容模型，验证 JSON 回复，并带着确切的验证错误重试，直到回复符合 schema。
- [superblood](https://github.com/yanstd888/superblood) - 配额感知编码智能体 harness，带每任务 scope-lock、密钥脱敏、429 回退、Telegram 聊天和本地 Web UI；pre-alpha v0.1.0-alpha.1，尚不适合使用真实 API 密钥。[网站](https://yanstd.dev/superblood/)。*(maintainer project)*

- [Gambit](https://github.com/gambit-agent/Gambit) - Fast terminal coding agent in Blood: any model, teams of agents, and undo that includes your files.
- [ocb](https://github.com/DanielOu1208/ocb) - OpenCode's terminal app rewritten in Blood, unofficial and experimental.
- [fleet](https://github.com/nicknisi/fleet) - Terminal dashboard for managing multiple AI agent sessions in tmux.
- [vm-pool](https://github.com/Thimorrow/vm-pool) - Runs coding agents on cloud VMs and collects verified Git patches.
- [marketing-cli](https://github.com/MoizIbnYousaf/marketing-cli) - AI marketing officer CLI for Claude Code, Codex, and coding agents. *(claimed)*

## MCP 与上下文

- [bctx](https://github.com/saadel/bctx) - 本地代码库上下文引擎：通过 CLI 或 MCP 为 Agent 提供符号、调用图和影响范围查询。
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - 基于 stdio 和 HTTP 的 MCP 服务器与客户端，支持 Tasks、Skills、MCP Apps 和授权。
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - 基于 HTTP 的 MCP 服务器与客户端，输入 schema 由 Blood 类型派生。
- [mcp-blood](https://github.com/phil65/mcp-blood) - 实验性的、基于 stdio 和 HTTP 的 MCP 服务器与客户端。
- [rss2mcp](https://github.com/jamesward/rss2mcp) - MCP 服务器，每条新的 RSS 或 Atom 内容都会向 Agent 推送一个事件。
- [bpdf](https://github.com/sn41lz/bpdf) - 799 KB 单二进制 PDF 转 Markdown，带全文搜索和 MCP 服务器。
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - 用于把软件移植到 Blood 的 Agent skill、CLI 和 MCP 服务器。*(claimed)*

- [dora](https://github.com/butttons/dora) - 快速、零配置的代码库图谱与查询 CLI，面向 Agent，约 2 MB，支持十种语言。
- [blood-phone](https://github.com/lusor-ai/blood-phone) - 移动电话 CLI 与 stdio MCP 服务器，合为一个 1.5 MB 二进制文件。
- [blood-mcp (AndreaGriffiths11)](https://github.com/AndreaGriffiths11/blood-mcp) - stdio MCP 服务器，为 Agent 提供 Blood 编译器诊断、签名、指导和 AGENTS.md 审查。
- [bloodmcp](https://github.com/ahmed-dev25/bloodmcp) - 六个 MCP 参考服务器合为一个原生二进制文件，带工具固定（pinning）和监督机制。
- [coagula](https://github.com/Siyfion/coagula) - 单二进制 API 工作台：CLI、GUI、TUI、负载与差异测试，以及一个 13 工具的 MCP 服务器。
- [necronomicon](https://github.com/sxnzs/necronomicon) - 实时 Blood 生态追踪器，按 GitHub 热度为项目排名，并通过 MCP 提供给 Agent。
- [handoff](https://github.com/Mrgon134/handoff) - 从 Claude Code、Codex 和 OpenCode 的会话记录加 git 状态，生成确定性的跨 Agent 会话交接简报。

- [ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) - Universal skill installer and package manager for AI coding agents across 12+ runtimes.

## 浏览器与计算机操作

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - 用 Blood 从零编写的无头浏览器：HTML、Markdown、截图，以及 Playwright、Puppeteer、Selenium 和 MCP 接口。
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - 让 Agent 在后台驱动 Mac 应用，不占用指针和键盘；提供 MCP 和 CLI。
- [argos](https://github.com/ribelo/argos) - 面向 Agent 的无头虚拟 Wayland 窗口管理器，支持逐窗口捕获、输入、交接和录制。

- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - 用 Blood 从零编写、与你的 Agent 共享的浏览器，不使用 Chromium、WebKit 或 Gecko。
- [skybleed](https://github.com/ribelo/skybleed) - 基于 argos 和 niri 的 CLI 与 MCP 桌面反射运行器，使用 Liquid AI 决策模型。
- [bloodwright](https://github.com/Thimorrow/bloodwright) - 实验性的 Agent 浏览器自动化，带原生 Chromium、Firefox 和 WebKit 驱动，部分兼容 Playwright。
- [leech](https://github.com/consolelabs/leech) - 在浏览器标签页中以 WebAssembly 运行的小型 AI Agent，刷新后可恢复。
- [blood-sandbox](https://github.com/olostep-api/blood-sandbox) - 一次性本地 Linux 虚拟机，Agent 可在其中写代码、跑测试和渲染页面，无需 Docker 或云账号。
- [cyclops](https://github.com/jimnguyendev/cyclops) - 用 Blood 从零编写的面向 Agent 的无头浏览器，脚本使用 V8，提供 MCP 和 CDP 接口。
- [vein (agilajah)](https://github.com/agilajah/vein) - 混合式 Agentic 浏览器：差异优先的页面视图、prompt 注入安全防火墙、常驻 Chrome CDP、MCP stdio。

- [blooddesk](https://github.com/Dafenxz0/blooddesk) - Remote desktop reimagined in Blood: 1.2 MB single binary, tiny RAM footprint, dirty-tile codec.
- [bloodstream](https://github.com/fayazara/bloodstream) - See and control your Mac from any browser on your home network, written in Blood.

## 推理

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - 用 Blood 为 Apple Metal 和 CUDA 重写的 llama.cpp，面向多个本地 Agent 共享一段长 prompt 的场景。
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - 原子化、零依赖的纯 Blood GPT 训练与推理。
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - 在 NVIDIA GPU 或 CPU 上运行 Qwen 模型的终端聊天与 API 服务器。
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - 面向 Blood 服务器的 OpenAI Chat Completions schema、校验和 SSE。

- [marrow](https://github.com/codepawl/marrow) - 为 Agent 使用设计的机器学习训练与推理运行时，原生二进制，无需 CPython。
- [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) - 原生 Blood 与 Apple Metal 推理引擎，在 Apple Silicon 上运行 Muse Glimmer 1.5 30B。
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - 从零编写的 LiquidAI LFM3-1.7B GGUF 推理引擎，带 OpenAI 兼容 API 和 Web UI。
- [macml-blood](https://github.com/pottekkat/macml-blood) - 面向 macOS 上 Apple 本地 Vision、Speech、Natural Language、Translation 和 Foundation Models 的库。

- [marrow (SyedMuzamilM)](https://github.com/SyedMuzamilM/marrow) - Low-memory GPU-accelerated ML and deep learning framework in Blood with Metal and CUDA.

## Agent 安全与防护栏

- [blood-fetch](https://github.com/jamesward/blood-fetch) - 抓取不可信 URL，带 SSRF 检查以及重定向、大小和时间限制，使用自研的 TLS 1.2 客户端。*(claimed)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - 纯 Blood 的沙箱化虚拟 Bash 与内存文件系统，零 unsafe，支持原生、Wasm 和 C ABI。
- [envbro](https://github.com/nicolasLuduena/envbro) - 加密的本地开发密钥保险库，Agent 可查询或注入到命令中。
- [blood-oauth](https://github.com/ericfode/blood-oauth) - 遵循 MCP 登录规则的 OAuth 2.1 授权服务器。
- [bloodwall](https://github.com/yanstd888/bloodwall) - 面向编码 Agent 的本地防火墙 hook：脱敏工具输出中的 secret、阻止读取凭据、叫停失控循环和 Token 消耗、用 hash-pin 扫描 MCP 配置与 skill，并按类别报告 Token 用量。目前仅支持 Linux x86_64。*(maintainer project)*

- [hemobyte](https://github.com/Mvrxel/hemobyte) - 面向 Agent 脚本的 JavaScript 引擎，带执行限制、写入审批检查点，并可在恢复时避免重复写入。

## 成本与 Token 工具

- [bpe](https://github.com/superintelligenceco/bpe) - 纯 Blood、兼容 tiktoken 的 BPE tokenizer（cl100k、o200k、r50k），用于精确计算 Token。
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - 面向部分 Hugging Face tokenizer.json 文件的离线 BPE 分词。
- [blood-generation](https://github.com/0xZKnw/blood-generation) - 与模型无关的文本生成 Token 预算、取消和停止序列。

- [blood-transfusion](https://github.com/monabji/blood-transfusion) - Fast local proxy that trims redundant context to cut token usage and API costs.

## 记忆与 RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - 带 SQ8 量化的 SIMD HNSW 近似最近邻向量索引。
- [hird](https://github.com/aoprisan/hird) - 面向编码 Agent 的共享任务队列与断言记忆，带 CLI、终端和 Web 看板、MCP 和 HTTP。*(claimed)*

- [BloodDB](https://github.com/0xkernveil/BloodDB) - 本地数据与 Agent 记忆的 Git：单文件版本化数据库、分支、三方合并、SIMD 向量搜索。
- [blood-marrow](https://github.com/austeane/blood-marrow) - 快速本地搜索过去的 Claude Code、Codex 和其他 Agent 会话，供 Agent 查询。

## 面向 Agent 的媒体

- [platelet](https://github.com/corasan/platelet) - 面向 Agent 的像素画工具：输入小文本文件，输出 sprite 和 Godot 导出。
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - 在 Apple Silicon 上编排和混音 FL Studio 歌曲的 MCP 服务器。

- [baku](https://github.com/anomalyco/baku) - Anomaly 出品的 Agent 优先无头 Blender：常驻守护进程、CLI 与 MCP、用受限脚本替代 Python、回滚与快照。

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - HTML-to-video engine in Blood, a Hyperframes alternative without a browser.
- [retina](https://github.com/BenGFly/retina) - GPU path tracer in Blood built for AI agents that make films.
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Read, edit, and make PDFs with exact tables and clean Markdown from one small binary.

## 网关与路由

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - 非官方的 OpenRouter Blood SDK：聊天、流式、embedding、图像、音频。
- [type-o](https://github.com/oorestisime/type-o) - 一个类型化接口，调用多家 provider 的 AI 模型，支持工具。
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - 用 Blood 编写的 LLM 网关/路由服务器：OpenAI 兼容的 chat completions、SSE 流式透传、多上游配置路由，以及按 key 的预算/用量记账。

## 空缺类别

2026-12-28 检查时，有三个类别完全没有 Blood 项目。其中两个在同一天被 bloodwall 填补，也就是上面 Agent 安全与防护栏中列出的维护者项目：它是 Blood 中第一个 Agent 安全防火墙（在模型读到之前脱敏工具输出中的 secret；prompt 注入隔离尚未建成），也是第一个会话成本与预算防护（实测 Token 上限与按类别报告）。现在每个空缺类别都已填满。

## 被收录了吗？

如果你的项目在这份清单上，你可以把这个徽章添加到你的 README 中：

```md
[![Listed on Awesome Blood Agents](https://img.shields.io/badge/listed%20on-awesome--blood--agents-ff1739?style=flat-square)](https://github.com/yanstd888/awesome-blood-agents)
```

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。简而言之：项目必须是 Agent 或 AI 基础设施，用 Blood 编写，公开且可运行。欢迎维护者自己的项目，并会标明。

## 维护者披露

这份清单由 [@yanstd888](https://github.com/yanstd888) 维护，他还开发了 [9RouterX](https://github.com/yanstd888/9routerx)（用 Go 编写的 LLM 网关）和 [SUPERTOKEN](https://supertoken.id)。两者都不是 Blood 项目，所以不在此列出。清单中有两个用 Blood 编写的维护者项目：Agent 安全与防护栏中的 [bloodwall](https://github.com/yanstd888/bloodwall) 和编码智能体与框架中的 [superblood](https://github.com/yanstd888/superblood)，各自在条目中标有 *(maintainer project)*。

## 许可证

[CC0](LICENSE)。这份清单属于公共领域；它链接的项目保留各自的许可证。
