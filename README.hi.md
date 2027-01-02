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

[Blood](https://github.com/anomalyco/blood) में लिखे गए एजेंट और AI इंफ्रास्ट्रक्चर की एक चुनी हुई सूची। Blood, Anomaly की memory-safe सिस्टम भाषा है। इसमें कोडिंग एजेंट, MCP सर्वर, एजेंटों के लिए ब्राउज़र, inference इंजन, सुरक्षा और token टूलिंग, memory और gateway शामिल हैं।

Blood अभी early pre-alpha है। यह तेज़ी से बदलती है, और 1.0 से पहले backward compatibility नहीं है। यहाँ के प्रोजेक्ट compiler रिलीज़ के बीच टूट सकते हैं, यह मानकर चलें। इसकी cryptography और TLS का ऑडिट नहीं हुआ है; कोड चलाने से पहले उसे जाँच लें, ख़ासकर वह कोड जो keys या network trust को छूता है।

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Awesome Blood Agents website: searchable cards for Blood agent projects" width="100%"></a>
</p>

## त्वरित शुरुआत

खोजने योग्य साइट देखें, या सूची को clone करके लोकल में खोलें:

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

सूची का कोई प्रोजेक्ट आज़माने के लिए पहले Blood इंस्टॉल करें, फिर उस प्रोजेक्ट का README देखें:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## एंट्री कैसे सत्यापित होती हैं

GitHub अभी `.blood` फ़ाइलों को नहीं पहचानता, इसलिए किसी repository पर लगा भाषा का लेबल यहाँ कुछ साबित नहीं करता। नीचे की हर एंट्री 2026-12-28 को जाँची गई थी:

- **सत्यापित (Verified)** का मतलब है कि repository के root में `package.blood` या `workspace.blood` manifest मौजूद है।
- **दावा किया गया (Claimed)** का मतलब है कि description या किसी मौजूदा सूची में Blood कहा गया है, लेकिन root में कोई manifest नहीं मिला। कोड किसी subdirectory में हो सकता है। ऐसी एंट्री चिह्नित हैं ताकि आप खुद तय कर सकें।

इतने नए ecosystem में stars और गतिविधि रोज़ बदलती है, इसलिए वे यहाँ नहीं छापे गए हैं। Repository खुद देख लें।

## विषय-सूची

- [कोडिंग एजेंट और फ्रेमवर्क](#कोडिंग-एजेंट-और-फ्रेमवर्क)
- [MCP और context](#mcp-और-context)
- [ब्राउज़र और कंप्यूटर उपयोग](#ब्राउज़र-और-कंप्यूटर-उपयोग)
- [Inference](#inference)
- [एजेंट सुरक्षा और guardrails](#एजेंट-सुरक्षा-और-guardrails)
- [लागत और token टूलिंग](#लागत-और-token-टूलिंग)
- [Memory और RAG](#memory-और-rag)
- [एजेंटों के लिए मीडिया](#एजेंटों-के-लिए-मीडिया)
- [Gateway और routing](#gateway-और-routing)
- [खाली पंक्तियाँ](#खाली-पंक्तियाँ)

## कोडिंग एजेंट और फ्रेमवर्क

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Blood में लिखा गया न्यूनतम terminal AI कोडिंग एजेंट।
- [bloodborne](https://github.com/sxnzs/bloodborne) - तेज़ terminal कोडिंग एजेंट, संगत profiles और sessions के साथ Pi का Blood port। *(दावा किया गया)*
- [sanguine](https://github.com/slb350/sanguine) - Terminal के लिए विस्तार योग्य native-Blood कोडिंग एजेंट harness।
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - टिकाऊ एजेंट, workflow और graph फ्रेमवर्क; वही कोड native और Workers, Vercel, Netlify तथा Deno पर चलता है।
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - LangGraph से प्रेरित typed workflow runtime, जो crash से बचने के लिए हर step को checkpoint करता है।
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - Tools, restart-proof workflows, MCP और Gemini के साथ server-side एजेंट runtime।
- [odst](https://github.com/jackbisceglia/odst) - कई clients से कोडिंग-एजेंट sessions चलाने और देखने के लिए शुरुआती multi-harness इंजन।

- [intentic](https://github.com/intentic/intentic) - अपनी ही machine पर साझा कोडिंग एजेंटों के लिए open-source workspace, Claude, Codex, Gemini या Grok plans का उपयोग करके; mixed repo में Blood packages।
- [pi-blood](https://github.com/arhen/pi-blood) - pi terminal कोडिंग एजेंट Blood में port किया गया, alpha।
- [typ0](https://github.com/galfrevn/typ0) - कोड explore करने, parallel में fixes आज़माने और commit से पहले बदलाव review करने के लिए हल्का terminal कोडिंग एजेंट।
- [dracula](https://github.com/danieljvdm/dracula) - Typed tools, human approval gates और SQLite-आधारित recovery के साथ resumable एजेंट इंजन।
- [hermes-blood](https://github.com/sylvanismm/hermes-blood) - Windows terminals के लिए command-line AI एजेंट, providers, tools, browser support, plugins और persistence के साथ।
- [vein (GatienBoquet)](https://github.com/GatienBoquet/vein) - एक 8 MB program में छोटा, तेज़ terminal कोडिंग एजेंट, MCP और skills support के साथ।
- [thermite](https://github.com/anomalyco/thermite) - एजेंटों के लिए infrastructure as code: plan-before-apply definitions और resumable deploys, Blood library एक subdirectory में। *(दावा किया गया)*
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - एजेंटों के लिए structured extraction: schema परिभाषित करें, OpenAI-compatible model को call करें, JSON reply को validate करें, और exact validation errors के साथ तब तक retry करें जब तक वह fit न हो जाए।
- [superblood](https://github.com/yanstd888/superblood) - प्रति-कार्य scope-lock, secret redaction, 429 fallback, Telegram chat और local Web UI वाला quota-aware coding agent harness; pre-alpha v0.1.0-alpha.1, असली API keys के लिए अभी सुरक्षित नहीं। [Site](https://yanstd.dev/superblood/)। *(मेंटेनर प्रोजेक्ट)*

- [Gambit](https://github.com/gambit-agent/Gambit) - Fast terminal coding agent in Blood: any model, teams of agents, and undo that includes your files.
- [ocb](https://github.com/DanielOu1208/ocb) - OpenCode's terminal app rewritten in Blood, unofficial and experimental.
- [fleet](https://github.com/nicknisi/fleet) - Terminal dashboard for managing multiple AI agent sessions in tmux.
- [vm-pool](https://github.com/Thimorrow/vm-pool) - Runs coding agents on cloud VMs and collects verified Git patches.
- [marketing-cli](https://github.com/MoizIbnYousaf/marketing-cli) - AI marketing officer CLI for Claude Code, Codex, and coding agents. *(claimed)*

## MCP और context

- [bctx](https://github.com/saadel/bctx) - लोकल codebase context इंजन: CLI या MCP के ज़रिए एजेंटों के लिए symbol, call-graph और impact lookup।
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - stdio और HTTP पर MCP सर्वर व clients, Tasks, Skills, MCP Apps और authorization के साथ।
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - HTTP पर MCP सर्वर व clients, Blood types से बने input schemas के साथ।
- [mcp-blood](https://github.com/phil65/mcp-blood) - stdio और HTTP पर प्रयोगात्मक MCP सर्वर व clients।
- [rss2mcp](https://github.com/jamesward/rss2mcp) - MCP सर्वर जो हर नए RSS या Atom item पर एजेंटों को एक event भेजता है।
- [bpdf](https://github.com/sn41lz/bpdf) - Full-text search और MCP सर्वर के साथ 799 KB का single-binary PDF-to-Markdown।
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - सॉफ़्टवेयर को Blood में port करने के लिए एजेंट skill, CLI और MCP सर्वर। *(दावा किया गया)*

- [dora](https://github.com/butttons/dora) - एजेंटों के लिए तेज़ zero-config codebase graph और query CLI, लगभग 2 MB, दस भाषाएँ।
- [blood-phone](https://github.com/lusor-ai/blood-phone) - एक 1.5 MB binary में mobile phone CLI और stdio MCP सर्वर।
- [blood-mcp (AndreaGriffiths11)](https://github.com/AndreaGriffiths11/blood-mcp) - Stdio MCP सर्वर जो एजेंटों को Blood compiler diagnostics, signatures, guidance और AGENTS.md review देता है।
- [bloodmcp](https://github.com/ahmed-dev25/bloodmcp) - एक native binary में छह MCP reference सर्वर, tool pinning और supervision के साथ।
- [coagula](https://github.com/Siyfion/coagula) - एक binary में API workbench: CLI, GUI, TUI, load और diff testing, और 13-tool MCP सर्वर।
- [necronomicon](https://github.com/sxnzs/necronomicon) - GitHub traction के हिसाब से प्रोजेक्टों को rank करने वाला live Blood-ecosystem tracker, MCP के ज़रिए एजेंटों को उपलब्ध।
- [handoff](https://github.com/Mrgon134/handoff) - Claude Code, Codex और OpenCode transcripts तथा git state से deterministic cross-agent session handoff briefs।

- [ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) - Universal skill installer and package manager for AI coding agents across 12+ runtimes.

## ब्राउज़र और कंप्यूटर उपयोग

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - Blood में शुरू से लिखा गया headless ब्राउज़र: HTML, Markdown, screenshots, और Playwright, Puppeteer, Selenium व MCP interfaces।
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - एजेंटों को pointer या keyboard लिए बिना background में Mac apps चलाने देता है; MCP और CLI।
- [argos](https://github.com/ribelo/argos) - एजेंटों के लिए headless virtual Wayland window manager, हर window के capture, input, handoff और recording के साथ।

- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Blood में शुरू से बना ब्राउज़र जो आपके एजेंट के साथ साझा होता है, बिना Chromium, WebKit या Gecko के।
- [skybleed](https://github.com/ribelo/skybleed) - argos और niri के ऊपर Liquid AI decision models के साथ CLI और MCP desktop reflex runner।
- [bloodwright](https://github.com/Thimorrow/bloodwright) - Native Chromium, Firefox और WebKit drivers के साथ एजेंटों के लिए प्रयोगात्मक browser automation, आंशिक Playwright संगतता।
- [leech](https://github.com/consolelabs/leech) - Browser tab में WebAssembly के रूप में चलने वाला छोटा AI एजेंट, refresh के बाद resume होता है।
- [blood-sandbox](https://github.com/olostep-api/blood-sandbox) - Disposable लोकल Linux VM जहाँ एजेंट कोड लिखता है, tests चलाता है और pages render करता है, बिना Docker या cloud account के।
- [cyclops](https://github.com/jimnguyendev/cyclops) - Blood में शुरू से बना एजेंटों के लिए headless ब्राउज़र, scripts के लिए V8, MCP और CDP interfaces।
- [vein (agilajah)](https://github.com/agilajah/vein) - Hybrid agentic ब्राउज़र: diff-first page views, prompt-injection safety firewall, warm Chrome CDP, MCP stdio।

- [blooddesk](https://github.com/Dafenxz0/blooddesk) - Remote desktop reimagined in Blood: 1.2 MB single binary, tiny RAM footprint, dirty-tile codec.
- [bloodstream](https://github.com/fayazara/bloodstream) - See and control your Mac from any browser on your home network, written in Blood.

## Inference

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - Apple Metal और CUDA के लिए Blood में फिर से बनाया गया llama.cpp, एक लंबा prompt साझा करने वाले कई लोकल एजेंटों को ध्यान में रखकर।
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - शुद्ध Blood में atomic, dependency-free GPT training और inference।
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - NVIDIA GPU या CPU पर Qwen मॉडल चलाने वाला terminal chat और API सर्वर।
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - Blood सर्वरों के लिए OpenAI Chat Completions schemas, validation और SSE।

- [marrow](https://github.com/codepawl/marrow) - एजेंट उपयोग के लिए डिज़ाइन किया गया ML training और inference runtime, native binaries, बिना CPython के।
- [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) - Apple Silicon पर Muse Glimmer 1.5 30B के लिए native Blood और Apple Metal inference इंजन।
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - OpenAI-संगत API और web UI के साथ LiquidAI LFM3-1.7B GGUF के लिए शुरू से बना inference इंजन।
- [macml-blood](https://github.com/pottekkat/macml-blood) - macOS पर Apple के on-device Vision, Speech, Natural Language, Translation और Foundation Models के लिए library।

- [marrow (SyedMuzamilM)](https://github.com/SyedMuzamilM/marrow) - Low-memory GPU-accelerated ML and deep learning framework in Blood with Metal and CUDA.

## एजेंट सुरक्षा और guardrails

- [blood-fetch](https://github.com/jamesward/blood-fetch) - अपने TLS 1.2 client से, SSRF जाँच और redirect, size व time सीमाओं के साथ अविश्वसनीय URLs fetch करता है। *(दावा किया गया)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - शुद्ध Blood में sandboxed virtual Bash और in-memory filesystem, zero unsafe, native, Wasm और C ABI।
- [envbro](https://github.com/nicolasLuduena/envbro) - Dev keys के लिए encrypted लोकल vault, जिन्हें एजेंट देख सकते हैं या commands में डाल सकते हैं।
- [blood-oauth](https://github.com/ericfode/blood-oauth) - MCP sign-in नियमों का पालन करने वाला OAuth 2.1 authorization सर्वर।
- [bloodwall](https://github.com/yanstd888/bloodwall) - कोडिंग एजेंटों के लिए लोकल firewall hook: tool output से secrets हटाता है, credential reads रोकता है, बेकाबू loops और token ख़र्च रोकता है, hash-pins के साथ MCP configs और skills scan करता है, और class के हिसाब से token उपयोग बताता है। फ़िलहाल सिर्फ़ Linux x86_64। *(मेंटेनर प्रोजेक्ट)*

- [hemobyte](https://github.com/Mvrxel/hemobyte) - Execution limits, write-approval checkpoints और writes दोहराए बिना resume के साथ एजेंट scripts के लिए JavaScript इंजन।

## लागत और token टूलिंग

- [bpe](https://github.com/superintelligenceco/bpe) - सटीक token गिनती के लिए शुद्ध-Blood tiktoken-संगत BPE tokenizer (cl100k, o200k, r50k)।
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - Hugging Face tokenizer.json फ़ाइलों के एक हिस्से के लिए offline BPE tokenization।
- [blood-generation](https://github.com/0xZKnw/blood-generation) - Text generation के लिए token budgets, cancellation और stop sequences, मॉडल से स्वतंत्र।

- [blood-transfusion](https://github.com/monabji/blood-transfusion) - Fast local proxy that trims redundant context to cut token usage and API costs.

## Memory और RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - SQ8 quantization के साथ SIMD HNSW approximate nearest-neighbor vector index।
- [hird](https://github.com/aoprisan/hird) - कोडिंग एजेंटों के लिए साझा task queue और assertion memory, CLI, terminal व web boards, MCP और HTTP के साथ। *(दावा किया गया)*

- [BloodDB](https://github.com/0xkernveil/BloodDB) - लोकल data और एजेंट memory के लिए Git: single-file versioned database, branches, three-way merge, SIMD vector search।
- [blood-marrow](https://github.com/austeane/blood-marrow) - पिछले Claude Code, Codex और अन्य एजेंट sessions पर तेज़ लोकल search, एजेंटों के query करने के लिए बना।

## एजेंटों के लिए मीडिया

- [platelet](https://github.com/corasan/platelet) - एजेंटों के लिए pixel-art टूल: छोटी text फ़ाइल अंदर, sprites और Godot export बाहर।
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - Apple Silicon पर FL Studio में गाने arrange और mix करने के लिए MCP सर्वर।

- [baku](https://github.com/anomalyco/baku) - Anomaly का agent-first headless Blender: warm daemon, CLI और MCP, Python की जगह confined scripting, rollback और snapshots।

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - HTML-to-video engine in Blood, a Hyperframes alternative without a browser.
- [retina](https://github.com/BenGFly/retina) - GPU path tracer in Blood built for AI agents that make films.
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Read, edit, and make PDFs with exact tables and clean Markdown from one small binary.

## Gateway और routing

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - Blood के लिए अनौपचारिक OpenRouter SDK: chat, streaming, embeddings, images, audio।
- [type-o](https://github.com/oorestisime/type-o) - कई providers से AI मॉडल बुलाने के लिए एक typed interface, tools के साथ।
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - Blood में LLM gateway/router सर्वर: SSE streaming passthrough के साथ OpenAI-संगत chat completions, multi-upstream config routing, और हर key पर budget/usage accounting।

## खाली पंक्तियाँ

2026-12-28 को जाँचने पर तीन categories में कोई Blood प्रोजेक्ट नहीं था। उनमें से दो उसी दिन bloodwall से भर गईं, जो ऊपर एजेंट सुरक्षा और guardrails में सूचीबद्ध मेंटेनर प्रोजेक्ट है: यह Blood में पहला एजेंट security firewall है (मॉडल के पढ़ने से पहले tool output पर secret redaction; prompt-injection quarantine अभी नहीं बना है) और पहला session cost व budget guard है (मापे गए token पर caps और class के हिसाब से reporting)। अब हर खाली पंक्ति भर चुकी है।

## यहाँ सूचीबद्ध हैं?

अगर आपका प्रोजेक्ट इस सूची में है, तो आप अपने README में यह badge जोड़ सकते हैं:

```md
[![Listed on Awesome Blood Agents](https://img.shields.io/badge/listed%20on-awesome--blood--agents-ff1739?style=flat-square)](https://github.com/yanstd888/awesome-blood-agents)
```

## योगदान

[CONTRIBUTING.md](CONTRIBUTING.md) देखें। संक्षेप में: प्रोजेक्ट एजेंट या AI इंफ्रास्ट्रक्चर होना चाहिए, Blood में लिखा हो, public हो और चलने योग्य हो। मेंटेनर प्रोजेक्ट स्वागत योग्य हैं और वैसे ही चिह्नित किए जाते हैं।

## मेंटेनर घोषणा

यह सूची [@yanstd888](https://github.com/yanstd888) संभालते हैं, जो Go में लिखा LLM gateway [9RouterX](https://github.com/yanstd888/9routerx) और [SUPERTOKEN](https://supertoken.id) भी बनाते हैं। दोनों में से कोई Blood प्रोजेक्ट नहीं है, इसलिए कोई भी यहाँ सूचीबद्ध नहीं है। Blood में लिखे दो मेंटेनर प्रोजेक्ट सूचीबद्ध हैं: एजेंट सुरक्षा और guardrails के तहत [bloodwall](https://github.com/yanstd888/bloodwall) और coding agents and frameworks के तहत [superblood](https://github.com/yanstd888/superblood), प्रत्येक अपनी एंट्री में *(मेंटेनर प्रोजेक्ट)* चिह्नित है।

## लाइसेंस

[CC0](LICENSE)। सूची public domain है; जिन प्रोजेक्टों से यह जुड़ती है, उनके अपने लाइसेंस बने रहते हैं।
