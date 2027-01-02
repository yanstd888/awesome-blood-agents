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

Daftar terkurasi infrastruktur agen dan AI yang ditulis dengan [Blood](https://github.com/anomalyco/blood), bahasa sistem memory-safe dari Anomaly. Agen coding, server MCP, browser untuk agen, mesin inferensi, tooling keamanan dan token, memori, gateway.

Blood masih early pre-alpha. Bahasanya berubah cepat, tanpa kompatibilitas mundur sebelum 1.0. Proyek di sini bisa rusak di antara rilis compiler. Kriptografi dan TLS-nya belum diaudit; periksa kodenya sebelum menjalankan, terutama yang menyentuh kunci atau kepercayaan jaringan.

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Situs Awesome Blood Agents: kartu yang bisa dicari untuk proyek agen Blood" width="100%"></a>
</p>

## Mulai cepat

Jelajahi situs yang bisa dicari, atau clone daftarnya dan buka secara lokal:

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

Untuk mencoba proyek dari daftar ini, install Blood dulu, lalu ikuti README proyek tersebut:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Cara entri diverifikasi

GitHub belum mengenali file `.blood`, jadi label bahasa di repository tidak membuktikan apa pun di sini. Setiap entri di bawah diperiksa pada 2026-12-28:

- **Terverifikasi** berarti manifest `package.blood` atau `workspace.blood` ada di root repository.
- **Diklaim** berarti deskripsi atau daftar yang sudah ada menyebut Blood, tetapi tidak ada manifest di root yang ditemukan. Kodenya mungkin berada di subdirektori. Entri seperti ini ditandai agar kamu bisa menilai sendiri.

Star dan aktivitas berubah setiap hari di ekosistem semuda ini, jadi tidak dicetak di sini. Periksa repository-nya.

## Daftar isi

- [Agen coding dan framework](#agen-coding-dan-framework)
- [MCP dan konteks](#mcp-dan-konteks)
- [Browser dan penggunaan komputer](#browser-dan-penggunaan-komputer)
- [Inferensi](#inferensi)
- [Keamanan agen dan guardrail](#keamanan-agen-dan-guardrail)
- [Tooling biaya dan token](#tooling-biaya-dan-token)
- [Memori dan RAG](#memori-dan-rag)
- [Media untuk agen](#media-untuk-agen)
- [Gateway dan routing](#gateway-dan-routing)
- [Baris kosong](#baris-kosong)

## Agen coding dan framework

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Agen coding AI terminal minimal yang ditulis dengan Blood.
- [bloodborne](https://github.com/sxnzs/bloodborne) - Agen coding terminal cepat, port Pi ke Blood dengan profil dan sesi yang kompatibel. *(diklaim)*
- [sanguine](https://github.com/slb350/sanguine) - Harness agen coding native-Blood yang bisa diperluas untuk terminal.
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - Framework agen, workflow, dan graph yang tahan lama; kode yang sama berjalan native dan di Workers, Vercel, Netlify, dan Deno.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - Runtime workflow typed terinspirasi LangGraph yang membuat checkpoint di setiap langkah agar selamat dari crash.
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - Runtime agen sisi server dengan tools, workflow tahan restart, MCP, dan Gemini.
- [odst](https://github.com/jackbisceglia/odst) - Mesin multi-harness awal untuk menjalankan dan mengikuti sesi agen coding dari beberapa client.


- [intentic](https://github.com/intentic/intentic) - Workspace open-source untuk agen coding bersama di mesin sendiri, memakai paket Claude, Codex, Gemini, atau Grok; paket Blood dalam repo campuran.
- [pi-blood](https://github.com/arhen/pi-blood) - Agen coding terminal pi yang di-porting ke Blood, alpha.
- [typ0](https://github.com/galfrevn/typ0) - Agen coding terminal ringan untuk menjelajahi kode, mencoba perbaikan secara paralel, dan meninjau perubahan sebelum commit.
- [dracula](https://github.com/danieljvdm/dracula) - Mesin agen yang bisa dilanjutkan dengan tools typed, gerbang persetujuan manusia, dan pemulihan berbasis SQLite.
- [hermes-blood](https://github.com/sylvanismm/hermes-blood) - Agen AI baris perintah untuk terminal Windows, dengan provider, tools, dukungan browser, plugin, dan persistensi.
- [vein (GatienBoquet)](https://github.com/GatienBoquet/vein) - Agen coding terminal kecil dan cepat dalam satu program 8 MB, dengan dukungan MCP dan skill.
- [thermite](https://github.com/anomalyco/thermite) - Infrastructure as code untuk agen: definisi plan-before-apply dan deploy yang bisa dilanjutkan, dengan library Blood di subdirektori. *(diklaim)*
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - Ekstraksi terstruktur untuk agen: tentukan schema, panggil model yang kompatibel dengan OpenAI, validasi balasan JSON, dan coba lagi dengan error validasi yang tepat sampai sesuai.
- [superblood](https://github.com/yanstd888/superblood) - Harness agen coding sadar kuota dengan scope-lock per tugas, redaksi secret, fallback 429, chat Telegram, dan Web UI lokal; pre-alpha v0.1.0-alpha.1, belum aman untuk API key asli. [Situs](https://yanstd.dev/superblood/). *(proyek maintainer)*

- [Gambit](https://github.com/gambit-agent/Gambit) - Fast terminal coding agent in Blood: any model, teams of agents, and undo that includes your files.
- [ocb](https://github.com/DanielOu1208/ocb) - OpenCode's terminal app rewritten in Blood, unofficial and experimental.
- [fleet](https://github.com/nicknisi/fleet) - Terminal dashboard for managing multiple AI agent sessions in tmux.
- [vm-pool](https://github.com/Thimorrow/vm-pool) - Runs coding agents on cloud VMs and collects verified Git patches.
- [marketing-cli](https://github.com/MoizIbnYousaf/marketing-cli) - AI marketing officer CLI for Claude Code, Codex, and coding agents. *(claimed)*

## MCP dan konteks

- [bctx](https://github.com/saadel/bctx) - Mesin konteks codebase lokal: pencarian simbol, call-graph, dan dampak untuk agen lewat CLI atau MCP.
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - Server dan client MCP lewat stdio dan HTTP, dengan Tasks, Skills, MCP Apps, dan otorisasi.
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - Server dan client MCP lewat HTTP, dengan skema input yang diturunkan dari tipe Blood.
- [mcp-blood](https://github.com/phil65/mcp-blood) - Server dan client MCP eksperimental lewat stdio dan HTTP.
- [rss2mcp](https://github.com/jamesward/rss2mcp) - Server MCP yang mengirim event ke agen untuk setiap item RSS atau Atom baru.
- [bpdf](https://github.com/sn41lz/bpdf) - PDF-ke-Markdown satu binary 799 KB dengan pencarian full-text dan server MCP.
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - Skill agen, CLI, dan server MCP untuk mem-porting software ke Blood. *(diklaim)*


- [dora](https://github.com/butttons/dora) - CLI graph dan query codebase cepat tanpa konfigurasi untuk agen, sekitar 2 MB, sepuluh bahasa.
- [blood-phone](https://github.com/lusor-ai/blood-phone) - CLI ponsel dan server MCP stdio dalam satu binary 1,5 MB.
- [blood-mcp (AndreaGriffiths11)](https://github.com/AndreaGriffiths11/blood-mcp) - Server MCP stdio yang memberi agen diagnostik compiler Blood, signature, panduan, dan tinjauan AGENTS.md.
- [bloodmcp](https://github.com/ahmed-dev25/bloodmcp) - Enam server referensi MCP dalam satu binary native, dengan pinning dan supervisi tool.
- [coagula](https://github.com/Siyfion/coagula) - Workbench API dalam satu binary: CLI, GUI, TUI, pengujian load dan diff, serta server MCP 13 tool.
- [necronomicon](https://github.com/sxnzs/necronomicon) - Pelacak ekosistem Blood langsung yang memeringkat proyek berdasarkan traksi GitHub, disajikan ke agen lewat MCP.
- [handoff](https://github.com/Mrgon134/handoff) - Brief handoff sesi antar-agen yang deterministik dari transkrip Claude Code, Codex, dan OpenCode ditambah status git.

- [ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) - Universal skill installer and package manager for AI coding agents across 12+ runtimes.

## Browser dan penggunaan komputer

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - Browser headless yang ditulis dari nol dengan Blood: HTML, Markdown, screenshot, dan antarmuka Playwright, Puppeteer, Selenium, serta MCP.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Membuat agen bisa mengendalikan aplikasi Mac di latar belakang tanpa mengambil alih pointer atau keyboard; MCP dan CLI.
- [argos](https://github.com/ribelo/argos) - Window manager Wayland virtual headless untuk agen, dengan capture per-window, input, handoff, dan perekaman.


- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Browser dari nol dengan Blood yang dibagikan dengan agenmu, tanpa Chromium, WebKit, atau Gecko.
- [skybleed](https://github.com/ribelo/skybleed) - Runner refleks desktop CLI dan MCP di atas argos dan niri dengan model keputusan Liquid AI.
- [bloodwright](https://github.com/Thimorrow/bloodwright) - Otomasi browser eksperimental untuk agen dengan driver native Chromium, Firefox, dan WebKit, kompatibilitas Playwright parsial.
- [leech](https://github.com/consolelabs/leech) - Agen AI kecil yang berjalan sebagai WebAssembly di tab browser, melanjutkan setelah refresh.
- [blood-sandbox](https://github.com/olostep-api/blood-sandbox) - VM Linux lokal sekali pakai tempat agen menulis kode, menjalankan tes, dan me-render halaman, tanpa Docker atau akun cloud.
- [cyclops](https://github.com/jimnguyendev/cyclops) - Browser headless untuk agen dari nol dengan Blood, V8 untuk skrip, antarmuka MCP dan CDP.
- [vein (agilajah)](https://github.com/agilajah/vein) - Browser agentik hibrida: tampilan halaman diff-first, firewall keamanan prompt-injection, Chrome CDP hangat, MCP stdio.

- [blooddesk](https://github.com/Dafenxz0/blooddesk) - Remote desktop reimagined in Blood: 1.2 MB single binary, tiny RAM footprint, dirty-tile codec.
- [bloodstream](https://github.com/fayazara/bloodstream) - See and control your Mac from any browser on your home network, written in Blood.

## Inferensi

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - llama.cpp yang dibangun ulang dengan Blood untuk Apple Metal dan CUDA, ditujukan untuk banyak agen lokal yang berbagi satu prompt panjang.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Training dan inferensi GPT atomik tanpa dependensi dengan Blood murni.
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - Chat terminal dan server API yang menjalankan model Qwen di GPU NVIDIA atau CPU.
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - Skema OpenAI Chat Completions, validasi, dan SSE untuk server Blood.


- [marrow](https://github.com/codepawl/marrow) - Runtime training dan inferensi ML yang dirancang untuk pemakaian agen, binary native, tanpa CPython.
- [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) - Mesin inferensi Blood dan Apple Metal native untuk Muse Glimmer 1.5 30B di Apple Silicon.
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - Mesin inferensi dari nol untuk LiquidAI LFM3-1.7B GGUF dengan API kompatibel OpenAI dan UI web.
- [macml-blood](https://github.com/pottekkat/macml-blood) - Library untuk Vision, Speech, Natural Language, Translation, dan Foundation Models on-device Apple di macOS.

- [marrow (SyedMuzamilM)](https://github.com/SyedMuzamilM/marrow) - Low-memory GPU-accelerated ML and deep learning framework in Blood with Metal and CUDA.

## Keamanan agen dan guardrail

- [blood-fetch](https://github.com/jamesward/blood-fetch) - Mengambil URL tak tepercaya dengan pemeriksaan SSRF dan batas redirect, ukuran, serta waktu, memakai client TLS 1.2 buatannya sendiri. *(diklaim)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - Bash virtual tersandbox dan filesystem in-memory dengan Blood murni, nol unsafe, native, Wasm, dan C ABI.
- [envbro](https://github.com/nicolasLuduena/envbro) - Vault lokal terenkripsi untuk kunci dev yang bisa dicari agen atau disuntikkan ke perintah.
- [blood-oauth](https://github.com/ericfode/blood-oauth) - Server otorisasi OAuth 2.1 yang mengikuti aturan sign-in MCP.
- [bloodwall](https://github.com/yanstd888/bloodwall) - Hook firewall lokal untuk agen coding: meredaksi secret dari output tool, memblokir pembacaan kredensial, menghentikan loop tak terkendali dan pengeluaran token, memindai konfigurasi MCP dan skill dengan hash-pin, serta melaporkan pemakaian token per kelas. *(proyek maintainer)*


- [hemobyte](https://github.com/Mvrxel/hemobyte) - Mesin JavaScript untuk skrip agen dengan batas eksekusi, checkpoint persetujuan penulisan, dan resume tanpa mengulang penulisan.

## Tooling biaya dan token

- [bpe](https://github.com/superintelligenceco/bpe) - Tokenizer BPE kompatibel tiktoken dengan Blood murni (cl100k, o200k, r50k) untuk penghitungan token yang persis.
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - Tokenisasi BPE offline untuk sebagian file tokenizer.json Hugging Face.
- [blood-generation](https://github.com/0xZKnw/blood-generation) - Anggaran token, pembatalan, dan stop sequence untuk generasi teks, agnostik terhadap model.

- [blood-transfusion](https://github.com/monabji/blood-transfusion) - Fast local proxy that trims redundant context to cut token usage and API costs.

## Memori dan RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - Indeks vektor approximate nearest-neighbor HNSW SIMD dengan kuantisasi SQ8.
- [hird](https://github.com/aoprisan/hird) - Antrean tugas bersama dan memori assertion untuk agen coding, dengan CLI, board terminal dan web, MCP, dan HTTP. *(diklaim)*


- [BloodDB](https://github.com/0xkernveil/BloodDB) - Git untuk data lokal dan memori agen: database berversi satu file, branch, merge tiga arah, pencarian vektor SIMD.
- [blood-marrow](https://github.com/austeane/blood-marrow) - Pencarian lokal cepat atas sesi Claude Code, Codex, dan agen lain sebelumnya, dibuat untuk di-query agen.

## Media untuk agen

- [platelet](https://github.com/corasan/platelet) - Tool pixel-art untuk agen: file teks kecil masuk, sprite dan ekspor Godot keluar.
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - Server MCP untuk menyusun dan mencampur lagu di FL Studio pada Apple Silicon.


- [baku](https://github.com/anomalyco/baku) - Blender headless agent-first dari Anomaly: daemon hangat, CLI dan MCP, scripting terbatas alih-alih Python, rollback dan snapshot.

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - HTML-to-video engine in Blood, a Hyperframes alternative without a browser.
- [retina](https://github.com/BenGFly/retina) - GPU path tracer in Blood built for AI agents that make films.
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Read, edit, and make PDFs with exact tables and clean Markdown from one small binary.

## Gateway dan routing

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - SDK OpenRouter tidak resmi untuk Blood: chat, streaming, embedding, gambar, audio.
- [type-o](https://github.com/oorestisime/type-o) - Satu antarmuka typed untuk memanggil model AI dari beberapa provider, dengan tools.
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - Server gateway/router LLM dengan Blood: chat completions kompatibel OpenAI dengan passthrough streaming SSE, routing konfigurasi multi-upstream, dan akuntansi anggaran/pemakaian per kunci.

## Baris kosong

Diperiksa pada 2026-12-28, tiga kategori tidak punya proyek Blood sama sekali. Dua di antaranya terisi pada hari yang sama oleh bloodwall, proyek maintainer yang terdaftar di Keamanan agen dan guardrail di atas: itu firewall keamanan agen pertama dengan Blood (redaksi secret pada output tool sebelum model membacanya; karantina prompt-injection belum dibangun) dan penjaga biaya serta anggaran sesi pertama (batas token terukur dan pelaporan per kelas). Setiap baris kosong sekarang sudah terisi.

## Terdaftar di sini?

Jika proyekmu ada di daftar ini, kamu bisa menambahkan badge ini ke README-mu:

```md
[![Listed on Awesome Blood Agents](https://img.shields.io/badge/listed%20on-awesome--blood--agents-ff1739?style=flat-square)](https://github.com/yanstd888/awesome-blood-agents)
```

## Berkontribusi

Lihat [CONTRIBUTING.md](CONTRIBUTING.md). Versi singkatnya: proyek harus berupa infrastruktur agen atau AI, ditulis dengan Blood, publik, dan bisa dijalankan. Proyek maintainer diterima dan ditandai sebagai proyek maintainer.

## Pengungkapan maintainer

Daftar ini dikelola oleh [@yanstd888](https://github.com/yanstd888), yang juga membangun [9RouterX](https://github.com/yanstd888/9routerx), gateway LLM yang ditulis dengan Go, dan [SUPERTOKEN](https://supertoken.id). Keduanya bukan proyek Blood, jadi tidak terdaftar di sini. Dua proyek maintainer yang ditulis dengan Blood terdaftar: [bloodwall](https://github.com/yanstd888/bloodwall) di Keamanan agen dan guardrail dan [superblood](https://github.com/yanstd888/superblood) di Agen coding dan framework, masing-masing ditandai *(proyek maintainer)* pada entrinya.

## Lisensi

[CC0](LICENSE). Daftar ini domain publik; proyek yang ditautkannya tetap memakai lisensi masing-masing.
