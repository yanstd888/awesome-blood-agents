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

Uma lista curada de infraestrutura para agentes e IA escrita em [Blood](https://github.com/anomalyco/blood), a linguagem de sistemas com segurança de memória da Anomaly. Agentes de programação, servidores MCP, navegadores para agentes, motores de inferência, ferramentas de segurança e de tokens, memória, gateways.

Blood está em pré-alfa inicial. Muda rápido, sem compatibilidade retroativa antes da versão 1.0. Espere que os projetos aqui quebrem entre lançamentos do compilador. Sua criptografia e seu TLS não foram auditados; revise o código antes de executá-lo, especialmente qualquer coisa que toque chaves ou confiança de rede.

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Site Awesome Blood Agents: cartões pesquisáveis de projetos de agentes em Blood" width="100%"></a>
</p>

## Início rápido

Navegue pelo site pesquisável, ou clone a lista e abra localmente:

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

Para experimentar um projeto da lista, instale Blood primeiro e depois siga o README desse projeto:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Como as entradas são verificadas

O GitHub ainda não reconhece arquivos `.blood`, então o rótulo de linguagem em um repositório não prova nada aqui. Todas as entradas abaixo foram verificadas em 2026-12-28:

- **Verificado** significa que um manifesto `package.blood` ou `workspace.blood` está na raiz do repositório.
- **Declarado** significa que a descrição ou uma lista existente diz Blood, mas nenhum manifesto na raiz foi encontrado. O código pode estar em um subdiretório. Essas entradas são marcadas para que você julgue por si mesmo.

Estrelas e atividade mudam todos os dias em um ecossistema tão jovem, por isso não são impressas aqui. Verifique o repositório.

## Conteúdo

- [Agentes de programação e frameworks](#agentes-de-programação-e-frameworks)
- [MCP e contexto](#mcp-e-contexto)
- [Navegador e uso do computador](#navegador-e-uso-do-computador)
- [Inferência](#inferência)
- [Segurança de agentes e proteções](#segurança-de-agentes-e-proteções)
- [Ferramentas de custo e tokens](#ferramentas-de-custo-e-tokens)
- [Memória e RAG](#memória-e-rag)
- [Mídia para agentes](#mídia-para-agentes)
- [Gateways e roteamento](#gateways-e-roteamento)
- [Linhas vazias](#linhas-vazias)

## Agentes de programação e frameworks

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Agente de programação de IA mínimo para terminal, escrito em Blood.
- [bloodborne](https://github.com/sxnzs/bloodborne) - Agente de programação rápido para terminal, um port do Pi para Blood com perfis e sessões compatíveis. *(declarado)*
- [sanguine](https://github.com/slb350/sanguine) - Harness extensível de agente de programação nativo em Blood para o terminal.
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - Framework durável de agentes, workflows e grafos; o mesmo código roda nativamente e em Workers, Vercel, Netlify e Deno.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - Runtime de workflows tipados inspirado no LangGraph, que faz checkpoint de cada passo para sobreviver a crashes.
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - Runtime de agentes no servidor, com ferramentas, workflows à prova de reinicialização, MCP e Gemini.
- [odst](https://github.com/jackbisceglia/odst) - Motor inicial multi-harness para executar e acompanhar sessões de agentes de programação a partir de vários clientes.

- [intentic](https://github.com/intentic/intentic) - Workspace de código aberto para agentes de programação compartilhados na sua própria máquina, usando planos Claude, Codex, Gemini ou Grok; pacotes Blood em um repositório misto.
- [pi-blood](https://github.com/arhen/pi-blood) - Agente de programação para terminal pi portado para Blood, alfa.
- [typ0](https://github.com/galfrevn/typ0) - Agente leve de programação para terminal para explorar código, testar correções em paralelo e revisar mudanças antes do commit.
- [dracula](https://github.com/danieljvdm/dracula) - Motor de agentes retomável com ferramentas tipadas, portões de aprovação humana e recuperação baseada em SQLite.
- [hermes-blood](https://github.com/sylvanismm/hermes-blood) - Agente de IA de linha de comando para terminais Windows, com provedores, ferramentas, suporte a navegador, plugins e persistência.
- [vein (GatienBoquet)](https://github.com/GatienBoquet/vein) - Agente de programação pequeno e rápido para terminal em um único programa de 8 MB, com suporte a MCP e skills.
- [thermite](https://github.com/anomalyco/thermite) - Infraestrutura como código para agentes: definições com plano antes da aplicação e deploys retomáveis, com a biblioteca Blood em um subdiretório. *(declarado)*
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - Extração estruturada para agentes: defina um schema, chame um modelo compatível com OpenAI, valide a resposta JSON e tente novamente com os erros exatos de validação até ela se encaixar.
- [superblood](https://github.com/yanstd888/superblood) - Harness de agente de código consciente de cota, com scope-lock por tarefa, redação de segredos, fallback 429, chat no Telegram e Web UI local; pre-alpha v0.1.0-alpha.1, ainda não é seguro para chaves de API reais. [Site](https://yanstd.dev/superblood/). *(projeto do mantenedor)*

- [Gambit](https://github.com/gambit-agent/Gambit) - Fast terminal coding agent in Blood: any model, teams of agents, and undo that includes your files.
- [ocb](https://github.com/DanielOu1208/ocb) - OpenCode's terminal app rewritten in Blood, unofficial and experimental.
- [fleet](https://github.com/nicknisi/fleet) - Terminal dashboard for managing multiple AI agent sessions in tmux.
- [vm-pool](https://github.com/Thimorrow/vm-pool) - Runs coding agents on cloud VMs and collects verified Git patches.
- [marketing-cli](https://github.com/MoizIbnYousaf/marketing-cli) - AI marketing officer CLI for Claude Code, Codex, and coding agents. *(claimed)*

## MCP e contexto

- [bctx](https://github.com/saadel/bctx) - Motor local de contexto de codebase: consulta de símbolos, grafo de chamadas e impacto para agentes via CLI ou MCP.
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - Servidores e clientes MCP sobre stdio e HTTP, com Tasks, Skills, MCP Apps e autorização.
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - Servidores e clientes MCP sobre HTTP, com esquemas de entrada derivados de tipos Blood.
- [mcp-blood](https://github.com/phil65/mcp-blood) - Servidores e clientes MCP experimentais sobre stdio e HTTP.
- [rss2mcp](https://github.com/jamesward/rss2mcp) - Servidor MCP que envia um evento aos agentes para cada novo item RSS ou Atom.
- [bpdf](https://github.com/sn41lz/bpdf) - PDF para Markdown em um único binário de 799 KB, com busca de texto completo e um servidor MCP.
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - Skill de agente, CLI e servidor MCP para portar software para Blood. *(declarado)*

- [dora](https://github.com/butttons/dora) - Grafo e CLI de consulta de codebase rápido e sem configuração para agentes, cerca de 2 MB, dez linguagens.
- [blood-phone](https://github.com/lusor-ai/blood-phone) - CLI de telefone móvel e servidor MCP stdio em um único binário de 1,5 MB.
- [blood-mcp (AndreaGriffiths11)](https://github.com/AndreaGriffiths11/blood-mcp) - Servidor MCP stdio que fornece a agentes diagnósticos do compilador Blood, assinaturas, orientação e revisão de AGENTS.md.
- [bloodmcp](https://github.com/ahmed-dev25/bloodmcp) - Seis servidores MCP de referência em um único binário nativo, com pinning e supervisão de ferramentas.
- [coagula](https://github.com/Siyfion/coagula) - Bancada de trabalho de API em um único binário: CLI, GUI, TUI, testes de carga e diff, e um servidor MCP de 13 ferramentas.
- [necronomicon](https://github.com/sxnzs/necronomicon) - Rastreador ao vivo do ecossistema Blood que classifica projetos pela tração no GitHub, servido a agentes via MCP.
- [handoff](https://github.com/Mrgon134/handoff) - Briefings determinísticos de handoff de sessão entre agentes a partir de transcrições do Claude Code, Codex e OpenCode, mais o estado do git.

- [ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) - Universal skill installer and package manager for AI coding agents across 12+ runtimes.

## Navegador e uso do computador

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - Navegador headless escrito do zero em Blood: HTML, Markdown, capturas de tela e interfaces Playwright, Puppeteer, Selenium e MCP.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Permite que agentes controlem aplicativos do Mac em segundo plano sem tomar o ponteiro ou o teclado; MCP e CLI.
- [argos](https://github.com/ribelo/argos) - Gerenciador de janelas Wayland virtual headless para agentes, com captura, entrada, handoff e gravação por janela.

- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Navegador do zero em Blood compartilhado com seu agente, sem Chromium, WebKit ou Gecko.
- [skybleed](https://github.com/ribelo/skybleed) - Executor de reflexos de desktop via CLI e MCP sobre argos e niri, com modelos de decisão Liquid AI.
- [bloodwright](https://github.com/Thimorrow/bloodwright) - Automação experimental de navegador para agentes com drivers nativos Chromium, Firefox e WebKit, compatibilidade parcial com Playwright.
- [leech](https://github.com/consolelabs/leech) - Pequeno agente de IA executando como WebAssembly em uma aba do navegador, retomando após atualizar a página.
- [blood-sandbox](https://github.com/olostep-api/blood-sandbox) - VM Linux local descartável onde um agente escreve código, executa testes e renderiza páginas, sem Docker ou conta na nuvem.
- [cyclops](https://github.com/jimnguyendev/cyclops) - Navegador headless para agentes do zero em Blood, V8 para scripts, interfaces MCP e CDP.
- [vein (agilajah)](https://github.com/agilajah/vein) - Navegador agêntico híbrido: visualizações de página com diff primeiro, firewall de segurança contra injeção de prompt, Chrome CDP aquecido, MCP stdio.

- [blooddesk](https://github.com/Dafenxz0/blooddesk) - Remote desktop reimagined in Blood: 1.2 MB single binary, tiny RAM footprint, dirty-tile codec.
- [bloodstream](https://github.com/fayazara/bloodstream) - See and control your Mac from any browser on your home network, written in Blood.

## Inferência

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - llama.cpp reconstruído em Blood para Apple Metal e CUDA, voltado a muitos agentes locais compartilhando um prompt longo.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Treinamento e inferência de GPT atômicos, sem dependências, em Blood puro.
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - Chat no terminal e servidor de API executando modelos Qwen em GPU NVIDIA ou CPU.
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - Esquemas, validação e SSE do OpenAI Chat Completions para servidores Blood.

- [marrow](https://github.com/codepawl/marrow) - Runtime de treinamento e inferência de ML projetado para uso por agentes, binários nativos, sem CPython.
- [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) - Motor de inferência nativo em Blood e Apple Metal para o Muse Glimmer 1.5 30B em Apple Silicon.
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - Motor de inferência do zero para LiquidAI LFM3-1.7B GGUF com API compatível com OpenAI e interface web.
- [macml-blood](https://github.com/pottekkat/macml-blood) - Biblioteca para Vision, Speech, Natural Language, Translation e Foundation Models no dispositivo da Apple em macOS.

- [marrow (SyedMuzamilM)](https://github.com/SyedMuzamilM/marrow) - Low-memory GPU-accelerated ML and deep learning framework in Blood with Metal and CUDA.

## Segurança de agentes e proteções

- [blood-fetch](https://github.com/jamesward/blood-fetch) - Busca URLs não confiáveis com verificações de SSRF e limites de redirecionamento, tamanho e tempo, usando seu próprio cliente TLS 1.2. *(declarado)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - Bash virtual em sandbox e sistema de arquivos em memória em Blood puro, zero unsafe, nativo, Wasm e C ABI.
- [envbro](https://github.com/nicolasLuduena/envbro) - Cofre local criptografado para chaves de desenvolvimento que agentes podem consultar ou injetar em comandos.
- [blood-oauth](https://github.com/ericfode/blood-oauth) - Servidor de autorização OAuth 2.1 seguindo as regras de login do MCP.
- [bloodwall](https://github.com/yanstd888/bloodwall) - Hook de firewall local para agentes de programação: oculta segredos da saída de ferramentas, bloqueia leituras de credenciais, interrompe loops descontrolados e gasto de tokens, escaneia configurações MCP e skills com hash-pins e relata o uso de tokens por classe. *(projeto do mantenedor)*

- [hemobyte](https://github.com/Mvrxel/hemobyte) - Motor JavaScript para scripts de agentes com limites de execução, checkpoints de aprovação de escrita e retomada sem repetir escritas.

## Ferramentas de custo e tokens

- [bpe](https://github.com/superintelligenceco/bpe) - Tokenizador BPE em Blood puro compatível com tiktoken (cl100k, o200k, r50k) para contagem exata de tokens.
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - Tokenização BPE offline para um subconjunto de arquivos tokenizer.json do Hugging Face.
- [blood-generation](https://github.com/0xZKnw/blood-generation) - Orçamentos de tokens, cancelamento e sequências de parada para geração de texto, agnóstico de modelo.

- [blood-transfusion](https://github.com/monabji/blood-transfusion) - Fast local proxy that trims redundant context to cut token usage and API costs.

## Memória e RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - Índice vetorial SIMD HNSW de vizinhos mais próximos aproximados, com quantização SQ8.
- [hird](https://github.com/aoprisan/hird) - Fila de tarefas compartilhada e memória de asserções para agentes de programação, com CLI, quadros no terminal e na web, MCP e HTTP. *(declarado)*

- [BloodDB](https://github.com/0xkernveil/BloodDB) - Git para dados locais e memória de agentes: banco de dados versionado em arquivo único, branches, merge de três vias, busca vetorial SIMD.
- [blood-marrow](https://github.com/austeane/blood-marrow) - Busca local rápida em sessões passadas do Claude Code, Codex e outros agentes, feita para agentes consultarem.

## Mídia para agentes

- [platelet](https://github.com/corasan/platelet) - Ferramenta de pixel art para agentes: entra um pequeno arquivo de texto, saem sprites e exportação para Godot.
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - Servidor MCP para arranjar e mixar músicas no FL Studio em Apple Silicon.

- [baku](https://github.com/anomalyco/baku) - Blender headless voltado a agentes, da Anomaly: daemon aquecido, CLI e MCP, scripting confinado em vez de Python, rollback e snapshots.

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - HTML-to-video engine in Blood, a Hyperframes alternative without a browser.
- [retina](https://github.com/BenGFly/retina) - GPU path tracer in Blood built for AI agents that make films.
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Read, edit, and make PDFs with exact tables and clean Markdown from one small binary.

## Gateways e roteamento

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - SDK não oficial do OpenRouter para Blood: chat, streaming, embeddings, imagens, áudio.
- [type-o](https://github.com/oorestisime/type-o) - Uma interface tipada para chamar modelos de IA de vários provedores, com ferramentas.
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - Servidor gateway/roteador de LLM em Blood: chat completions compatíveis com OpenAI, com passthrough de streaming SSE, roteamento de configuração multi-upstream e contabilidade de orçamento/uso por chave.

## Linhas vazias

Verificado em 2026-12-28, três categorias não tinham nenhum projeto em Blood. Duas delas foram preenchidas no mesmo dia pelo bloodwall, o projeto do mantenedor listado em Segurança de agentes e proteções acima: é o primeiro firewall de segurança de agentes em Blood (ocultação de segredos na saída de ferramentas antes que um modelo a leia; a quarentena de injeção de prompt ainda não foi construída) e o primeiro guardião de custo e orçamento de sessão (limites de tokens medidos e relatórios por classe). Todas as linhas vazias agora estão preenchidas.

## Está listado aqui?

Se o seu projeto está nesta lista, você pode adicionar este badge ao seu README:

```md
[![Listed on Awesome Blood Agents](https://img.shields.io/badge/listed%20on-awesome--blood--agents-ff1739?style=flat-square)](https://github.com/yanstd888/awesome-blood-agents)
```

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Versão curta: o projeto deve ser infraestrutura para agentes ou IA, escrito em Blood, público e executável. Projetos de mantenedores são bem-vindos e marcados como tal.

## Divulgação do mantenedor

Esta lista é mantida por [@yanstd888](https://github.com/yanstd888), que também constrói o [9RouterX](https://github.com/yanstd888/9routerx), um gateway de LLM escrito em Go, e o [SUPERTOKEN](https://supertoken.id). Nenhum dos dois é um projeto em Blood, por isso nenhum está listado aqui. Dois projetos do mantenedor escritos em Blood estão listados: [bloodwall](https://github.com/yanstd888/bloodwall) em Segurança de agentes e proteções e [superblood](https://github.com/yanstd888/superblood) em Agentes de código e frameworks, cada um marcado como *(projeto do mantenedor)* em sua entrada.

## Licença

[CC0](LICENSE). A lista é de domínio público; os projetos aos quais ela vincula mantêm suas próprias licenças.
