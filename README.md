# Awesome Blood 🩸

> A curated list of projects, rewrites, tools and discussions around [Blood](https://blood-lang.org), the pre-alpha systems programming language from [Anomaly](https://github.com/anomalyco).

Blood compiles to native code and WebAssembly, checks ownership at compile time, and has no garbage collector. Since its compiler source went public, a wave of "I rewrote X in Blood" projects has followed. This list collects the notable ones, with benchmark claims credited to whoever made them.

Blood is early pre-alpha and changes often, with no backward compatibility before 1.0. Check which Blood version a project needs before you build it.

## Contents

- [Official](#official)
- [Learning & Docs](#learning--docs)
- [Tools & Editor Support](#tools--editor-support)
- [Projects](#projects)
  - [AI / ML](#ai--ml)
  - [CLI Tools](#cli-tools)
  - [Databases](#databases)
  - [Networking](#networking)
  - [Web / WASM](#web--wasm)
  - [Developer Tools](#developer-tools)
  - [Desktop & Apps](#desktop--apps)
  - [Games, Graphics & Media](#games-graphics--media)
  - [Libraries](#libraries)
  - [Rewrites of Famous Tools](#rewrites-of-famous-tools)
- [Benchmarks](#benchmarks)
- [Articles & Discussions](#articles--discussions)
- [Community](#community)
- [Contributing](#contributing)

## Official

- [Blood](https://github.com/anomalyco/blood) - The compiler, standard library, first-party packages and CLI apps. MIT licensed.
- [Website](https://blood-lang.org) - Official site, with an interactive tour of the language.
- [llms.txt](https://blood-lang.org/llms.txt) - Short official summary for coding agents, with checked examples.
- [Releases](https://github.com/anomalyco/blood/releases) - Prebuilt toolchains. v0.0.22 was published on Dec 24, 2026.
- [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) - Anomaly's reproducible benchmarks against Rust, C, C++, Go, Zig and Rattle, including the losses.
- [bpack](https://github.com/anomalyco/bpack) - Builds Linux OCI images from Dockerfiles in Blood, without Docker, BuildKit or a daemon.
- [thorn](https://github.com/anomalyco/thorn) - Package manager and build system with JavaScript recipes, written in Blood.
- [casket](https://github.com/anomalyco/casket) - Native build isolation for Linux and macOS, written in Blood.
- [First-party apps](https://github.com/anomalyco/blood/tree/HEAD/apps) - CLI tools written in Blood, including `bgrep` (ripgrep-style search), `bfd` (fd-style finder), `bjq` (jq-style JSON filter), `bdu`, `bsed` and `btoml`.

## Learning & Docs

- [Guide](https://github.com/anomalyco/blood/tree/HEAD/docs/guide) - Official reference cards for language, ownership, effects, concurrency, testing, FFI, performance and common traps. Also available offline with `blood guide <topic>`.
- [Examples](https://github.com/anomalyco/blood/tree/HEAD/examples) - Starter programs, smallest first, plus C library, structured concurrency and LLM gateway examples.
- [Skill for coding agents](https://github.com/anomalyco/blood/tree/HEAD/skills/blood) - Condensed instructions for writing Blood with an AI agent.
- [Security notes](https://github.com/anomalyco/blood/blob/HEAD/.github/SECURITY.md) - What Blood's ownership checker does and doesn't protect yet.
- [The Blood Book](https://blood-lang-book.netlify.app/) - Community book from the first line to model checking, with a guide to every package. Examples run in the browser.
- [Blood by Example](https://github.com/Auhely/blood-by-example) - Runnable lessons with tests and exercises, in English and Spanish.
- [bloodbath](https://github.com/akshat-OwO/bloodbath) - Rustlings-style interactive exercises.
- [Bloodlings](https://github.com/mcncl/bloodlings) - A guide for learning Blood.
- [blood-samples](https://github.com/closetheloop-dev/blood-samples) - Small programs written side by side in Blood, TypeScript and Rust.
- [blood-in-the-browser](https://github.com/blood-school/blood-in-the-browser) - Unofficial build of Blood's checker and test runner compiled to WebAssembly, so you can check Blood in a web page.

## Tools & Editor Support

- [Editor support](https://github.com/anomalyco/blood/tree/HEAD/editors) - Official grammars and setup for VS Code (TextMate), Zed, Neovim and Sublime Text.
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Generated Tree-sitter parser mirror used by Zed and Neovim.
- [blood-zed](https://github.com/WillCraig/blood-zed) - Community Zed extension with the language server, tasks and runnable tests.
- [blood-mode](https://github.com/0xhenrique/blood-mode) - Emacs major mode.
- [blood-ts-mode](https://github.com/GodJeam/blood-ts-mode) - Emacs Tree-sitter major mode with Eglot support.
- [blud](https://github.com/2na3k/blud) - Standalone Blood language server written in Blood, with VS Code, Zed and Neovim integrations.
- [blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates and a hermetic builder for Blood.
- [blood-anything](https://github.com/vincentkoc/blood-anything) - Port one function at a time to Blood: record the original, compile the port, and catch behavior changes before switching.
- [paint2blood](https://github.com/haalp/paint2blood) - Agent skill that ports Python, Go, TypeScript and Rust to Blood, checked and benchmarked against the original.
- [bandage](https://github.com/anveld-dev/bandage) - Finds dead code, unused dependencies, import cycles and repeated code in Blood workspaces.
- [BloodKit](https://github.com/z99wE/BloodKit) - Packages Blood WebAssembly libraries as npm modules with JS/TS bindings and ABI checks.

## Projects

### AI / ML

- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Karpathy's microGPT implemented from scratch in pure, dependency-free Blood. The author reports about 10M tokens/s decoding on one Apple M5 Pro thread.
- [llama.blood](https://github.com/Traves-Theberge/llama.blood) - `bllama`, LLM inference for GGUF models on CPU and NVIDIA GPUs, also buildable to WebAssembly.
- [Dracula](https://github.com/danieljvdm/dracula) - Resumable agent engine with typed tools, approval gates and SQLite recovery.
- [typ0](https://github.com/galfrevn/typ0) - A terminal coding agent aiming to be the smallest and fastest.
- [bloodborne](https://github.com/sxnzs/bloodborne) - A fork of the Pi coding agent, written in Blood.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Lets AI agents use apps on a Mac in the background. MCP server, CLI, C library and Blood package.
- [blood-mcp](https://github.com/AndreaGriffiths11/blood-mcp) - MCP server for agents writing Blood, which also reviews a project's AGENTS.md.
- [macml-blood](https://github.com/pottekkat/macml-blood) - Bindings to Apple's on-device Vision, Speech, Natural Language, Translation and Foundation Models frameworks.
- [chat-title](https://github.com/letstri/chat-title) - A tiny model that names a chat from its first message, running on CPU with no dependencies.
- [type-o](https://github.com/oorestisime/type-o) - The AI SDK, in Blood.
- [Murmur](https://github.com/mattmartinez/Murmur) - Local, background push-to-talk dictation for Hyprland and other Wayland desktops.

### CLI Tools

- [uq](https://github.com/kaumnen/uq) - Query, edit and convert YAML, JSON, XML, TOML and more, in one 2 MB binary.
- [uv-blood](https://github.com/wired-layer-co-labs/uv-blood) - From-scratch rewrite of uv, the Python package and project manager, in pure Blood. [Live benchmarks](https://uv-blood.wired.rs/).
- [bpip](https://github.com/tryalan-ai/bpip) - Drop-in pip implementation written in Blood.
- [bh](https://github.com/maria-rcks/bh) - gh, but it starts instantly.
- [bit](https://github.com/maria-rcks/bit) - git, but faster.
- [burl](https://github.com/maria-rcks/burl) - curl, but faster for everyday downloads.
- [bloodtop](https://github.com/sauryagur/bloodtop) - Minimal Linux terminal system monitor.
- [bgron](https://github.com/vzkn/bgron) - gron rewritten in Blood, making JSON greppable.
- [gyrase](https://github.com/zaydiscold/gyrase) - Search, align and clean up DNA and protein files.
- [ccsync](https://github.com/aoprisan/ccsync/tree/main/blood) - Sync and back up Claude Code state across machines, with git sync, encrypted archives, profiles and a TUI.

### Databases

- [BloodDB](https://github.com/0xkernveil/BloodDB) - Single-file embedded database with Git-style branches, diffs, 3-way merge and exact SIMD vector search, built for AI agent memory. Also runs as WASM.
- [Pulse](https://github.com/SnaetWarre/pulse) - Redis-compatible in-memory store.
- [spatter](https://github.com/rvcas/spatter) - Drizzle-like type-safe SQL query builder.
- [iceblood](https://github.com/nicosuave/iceblood) - Iceberg-native analytics engine.
- [slaughterhouse](https://github.com/oorestisime/slaughterhouse) - Native ClickHouse client, no HTTP and no C.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) - MongoDB client.
- [linq](https://github.com/dzmitrys-dev/linq-blood-lang) - Pre-alpha query library for Blood with C# LINQ-style operators over lists and streams, and a typed SQL builder for SQLite and PostgreSQL.

### Networking

- [btorrent](https://github.com/nexxeln/btorrent) - BitTorrent library, a rewrite of libtorrent.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - Send files between two computers with a short code. End-to-end encrypted, no accounts.
- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) - Web framework where one API definition gives you the server, OpenAPI, an MCP server, auth and typed clients.
- [blood-aws](https://github.com/guizmaii-opensource/blood-aws) - Unofficial AWS SDK generated from AWS's Smithy models.
- [vessel](https://github.com/cabrinha/vessel) - Native Kubernetes client.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) - Discord bot library with slash commands, components and sharding.
- [blood-dav](https://github.com/blood-labs/blood-dav) - Experimental standalone WebDAV server for macOS and Linux, written in Blood and distributed as a single native binary.

### Web / WASM

- [artery](https://github.com/matthewp/artery) - Cloudflare Workers in Blood.
- [blade](https://github.com/ryuzcorp/blade) - Durable Objects-style actor runtime written in Blood.
- [bleedability](https://github.com/v2nt/bleedability) - Extracts the main article from an HTML page as Markdown, text, HTML or JSON, ported from Mozilla Readability.
- [blood-pdf](https://github.com/luisfelipeluis49/blood-pdf) - HTML and CSS to PDF without a browser, in one WebAssembly file of about a third of a megabyte. [Try it online](https://luis-silva.me/blood-pdf/).
- [first-blood](https://github.com/southpolesteve/first-blood) - Blood compiled to WebAssembly and running on Cloudflare Workers, with a [live demo](https://first-blood.southpolesteve.workers.dev).
- [blood-react-compiler](https://github.com/saadel/blood-react-compiler) - A TSX/JSX React compiler written in Blood.
- [bsoup](https://github.com/dallas-ng/bsoup) - Beautiful Soup for Blood: parse, search and edit HTML, even broken HTML.
- [Blood Browser](https://github.com/context-dot-dev/blood-browser) - Headless browser written from scratch in Blood, with its own JavaScript engine and no Chromium, for scraping and automation with Playwright, Puppeteer and Selenium. [Website](https://bloodbrowser.context.dev/).
- [Kardio](https://github.com/dzmitrys-dev/kardio) - Pre-alpha web framework for Blood with an HTTP server, app scaffolding, code generators and contract checks that suggest patches.
- [Bloodstat](https://github.com/ogentoai/bloodstat) - Product analytics in one program that takes events from PostHog's own SDKs, with funnels, session replays, feature flags, surveys and error tracking.
- [Blood SEO](https://github.com/ogentoai/bloodseo) - OpenSEO rebuilt in Blood: keyword research, rank tracking, backlinks, site audits and AI visibility for people and for agents over MCP, with paid data from treg.to.

### Developer Tools

- [BloodC](https://github.com/jnibarger01/bloodc) - A C compiler written in Blood targeting x86-64 Linux through LLVM, capable of compiling unmodified SQLite and CPython.
- [bloody-tsc](https://github.com/smolcars/bloody-tsc) - Experimental port of the TypeScript 7 compiler.
- [tsb](https://github.com/mjackson/tsb) - A small, fast TypeScript compiler written in Blood.
- [gush](https://github.com/Grandbusta/gush) - Drop-in npm replacement that installs from a shared store.
- [slice](https://github.com/Artemis-Development-Group/slice) - Reimplementation of Android's Soong build system.
- [bliggity](https://github.com/Den1zzDev/bliggity) - Unofficial Blood rewrite of ziggity, a Git TUI.
- [bleet](https://github.com/maria-rcks/bleet) - Run jobs on whichever machine has room, and see them all on one page.
- [blood-load](https://github.com/yuseferi/blood-load) - HTTP load tester that reports requests per second, latency percentiles and errors.
- [blood-hadolint](https://github.com/yuseferi/blood-hadolint) - Finds common mistakes in Dockerfiles, using hadolint's rule codes.
- [blood-lychee](https://github.com/yuseferi/blood-lychee) - Finds broken links between files and headings in Markdown, without using the network.
- [blood-watchexec](https://github.com/yuseferi/blood-watchexec) - Runs a command again whenever files change, and restarts servers.
- [blood-actionlint](https://github.com/yuseferi/blood-actionlint) - Checks GitHub Actions workflow files, with actionlint's messages.
- [blood-repocheck](https://github.com/yuseferi/blood-repocheck) - Checks workflows, Dockerfiles and Markdown links of a repository in one run.
- [vitals](https://github.com/cabrinha/vitals) - OpenTelemetry traces, metrics and logs over OTLP/HTTP.
- [bcloc](https://github.com/caspiano/blood-cloc) - Counts code, comments and blank lines by language.
- [Bloodcept](https://github.com/codeceptjs/bloodcept) - JavaScript test runner with Blood Browser included.

### Desktop & Apps

- [leech](https://github.com/cyriltovena/leech) - Native macOS disk explorer built with Blood and Metal.
- [native-kit](https://github.com/danielwh2/native-kit) - Native macOS background browser-use, embedded WebKit and Apple Silicon media SDK.
- [blood-native](https://github.com/erkamyaman/blood-native) - Write iOS and Android apps in Blood with real native views, run with Expo.
- [clots](https://github.com/devagrawal09/clots) - Reactive native UI library.
- [hemopty](https://github.com/nathbns/hemopty) - Fast terminal emulator for macOS and Linux.
- [blood-launcher](https://github.com/davidpdrsn/blood-launcher) - Keyboard launcher for macOS.
- [clottr](https://github.com/maria-rcks/clottr) - Small screenshot tool for the Mac.
- [bloodwork](https://github.com/needle-tools/bloodwork) - Native Mac app that shows your projects as living cells, drawn with WebGPU.
- [vial](https://github.com/bentsignal/vial) - Small, native app to clip and record games.
- [claret](https://github.com/TylerJNewman/claret) - Keyboard launcher for macOS that opens and switches between apps, finds files without Spotlight and tiles windows, written in Blood with an AppKit layer in Objective-C.
- [Traylit](https://github.com/PranshuBasak/Traylit) - Windows tray app with sixty small image, video, audio, text and file tools, rewritten from QUANT.

### Games, Graphics & Media

- [batatui](https://github.com/orhun/batatui) - Terminal UI library, a rewrite of Ratatui.
- [retina](https://github.com/BenGFly/retina) - GPU path tracer built for AI agents that make films.
- [bgpu](https://github.com/Joseluk/bgpu) - Cross-platform, safe, pure-Blood graphics API.
- [bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) - AI-native game engine, native and WebGPU from one source.
- [marrow](https://github.com/MarrowMC/marrow) - Standalone Minecraft mod loader with fast startup and live reload.
- [bloom](https://github.com/R44VC0RP/bloom) - DOOM's shareware episode rewritten in Blood, as a 34 KB WebAssembly engine.
- [bcsx2](https://github.com/maria-rcks/bcsx2) - PlayStation 2 emulator for Mac and Linux.
- [blood-borne](https://github.com/bentsignal/blood-borne) - The PC Bloodborne port rewritten in Blood.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Videos from code, a rewrite of fframes for Windows and NVIDIA cards.
- [bloodmpeg](https://github.com/HarjjotSinghh/bloodmpeg) - `bmpeg`, a media converter with FFmpeg-style commands that runs without FFmpeg installed (prototype, subset of workflows).
- [remux.blood](https://github.com/8bury/remux.blood) - Read, write and remux MKV, WebM, MP4 and MOV in pure Blood.
- [Bloodopolis](https://github.com/SuarezPM/bloodopolis) - Port of the Micropolis city simulation that runs 1,000 cities at once in a browser tab.

### Libraries

- [blu](https://github.com/cortesi/blu) - Embeddable Luau runtime with a type checker, bytecode compiler, VM and WebAssembly playground.
- [php-blood](https://github.com/artisan-build/php-blood) - Experiment in reproducing PHP 8.5 behavior in Blood.
- [bloody-mrkdwn](https://github.com/Mvrxel/bloody-mrkdwn) - CommonMark to HTML renderer.
- [blood-contrib](https://github.com/yuseferi/blood-contrib) - Community packages for Blood in one repository that takes pull requests.
- [graphql-blood](https://github.com/bl42/graphql-blood) - Experimental GraphQL server library with typed resolvers, DataLoader batching and HTTP routing.
- [blood-mail](https://github.com/simciudev/blood-mail) - Experimental email library with SMTP, 11 provider APIs and an in-memory outbox for tests.

### Rewrites of Famous Tools

Projects that rebuild a well-known tool in Blood. Each one lives in its category above too.

| Rewrite | Original | Category |
|---|---|---|
| [bgrep and the first-party apps](https://github.com/anomalyco/blood/tree/HEAD/apps) | ripgrep, fd, jq, sed, bat and more | Official |
| [uv-blood](https://github.com/wired-layer-co-labs/uv-blood) | uv | CLI Tools |
| [bpip](https://github.com/tryalan-ai/bpip) | pip | CLI Tools |
| [bgron](https://github.com/vzkn/bgron) | gron | CLI Tools |
| [bh](https://github.com/maria-rcks/bh), [bit](https://github.com/maria-rcks/bit), [burl](https://github.com/maria-rcks/burl) | gh, git, curl | CLI Tools |
| [btorrent](https://github.com/nexxeln/btorrent) | libtorrent | Networking |
| [bpack](https://github.com/anomalyco/bpack) | docker build | Official |
| [bloody-tsc](https://github.com/smolcars/bloody-tsc) | TypeScript compiler | Developer Tools |
| [gush](https://github.com/Grandbusta/gush) | npm | Developer Tools |
| [slice](https://github.com/Artemis-Development-Group/slice) | Android Soong | Developer Tools |
| [blood-hadolint](https://github.com/yuseferi/blood-hadolint) | hadolint (partial) | Developer Tools |
| [blood-lychee](https://github.com/yuseferi/blood-lychee) | lychee (partial) | Developer Tools |
| [blood-actionlint](https://github.com/yuseferi/blood-actionlint) | actionlint (partial) | Developer Tools |
| [blood-watchexec](https://github.com/yuseferi/blood-watchexec) | watchexec (partial) | Developer Tools |
| [batatui](https://github.com/orhun/batatui) | Ratatui | Games, Graphics & Media |
| [bloom](https://github.com/R44VC0RP/bloom) | DOOM | Games, Graphics & Media |
| [bloodmpeg](https://github.com/HarjjotSinghh/bloodmpeg) | FFmpeg (subset) | Games, Graphics & Media |
| [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) | fframes | Games, Graphics & Media |
| [blood-pdf](https://github.com/luisfelipeluis49/blood-pdf) | Puppeteer PDF / lambda-pdf | Web / WASM |
| [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) | microGPT | AI / ML |
| [llama.blood](https://github.com/Traves-Theberge/llama.blood) | llama.cpp | AI / ML |
| [bsoup](https://github.com/dallas-ng/bsoup) | Beautiful Soup | Web / WASM |
| [Pulse](https://github.com/SnaetWarre/pulse) | Redis | Databases |
| [Bloodstat](https://github.com/ogentoai/bloodstat) | PostHog (subset) | Web / WASM |
| [Blood SEO](https://github.com/ogentoai/bloodseo) | OpenSEO | Web / WASM |

## Benchmarks

Every number below is **claimed by the project's author** and has not been independently reproduced here. Hardware, compiler versions and flags differ between rows, so don't compare rows with each other. Read the source before quoting a number.

| Project | Compared to | Claimed result | Source |
|---|---|---|---|
| [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) | none (absolute) | About 10M tokens/s decoding on one Apple M5 Pro thread | [README](https://github.com/vixhal-baraiya/microgpt-blood), [post by @TheVixhal](https://x.com/TheVixhal/status/2136125415760744689) |
| [btorrent](https://github.com/nexxeln/btorrent) | libtorrent, in the author's movie app | Peak memory on a big download 362 MB → 30 MB; app size 34 MB → 12.5 MB | [Post by @nexxeln](https://x.com/nexxeln/status/2136012481235755095) |
| [btorrent](https://github.com/nexxeln/btorrent) | libtorrent 2.1.2 | About half the memory, and faster data handling in the author's tests | [README](https://github.com/nexxeln/btorrent) |
| [blood-pdf](https://github.com/luisfelipeluis49/blood-pdf) | Puppeteer; the author's Rust + Skia package | 800x lighter than Puppeteer, up to 50x faster than the Rust + Skia package | [Post by @liep49](https://x.com/liep49/status/2136085056481345856) |
| [blood-pdf](https://github.com/luisfelipeluis49/blood-pdf) | lambda-pdf 0.8.10 | Installed package 46x smaller; rendering 6x to 55x faster depending on document | [README](https://github.com/luisfelipeluis49/blood-pdf) |
| [uv-blood](https://github.com/wired-layer-co-labs/uv-blood) | uv 0.13.6 | e.g. `uv cache size` 10.85x faster, `uv pip list` 4.83x faster; binary 6.22x smaller | [README](https://github.com/wired-layer-co-labs/uv-blood) |
| [bpip](https://github.com/tryalan-ai/bpip) | pip 26.1.2, uv 0.14.0 | Faster than uv and pip on all 8 warm-cache benchmarks in its table | [README](https://github.com/tryalan-ai/bpip) |
| [uq](https://github.com/kaumnen/uq) | jaq, yq, gojq, dasel | 2 MB binary; faster on the README's 11 MB YAML timings (M1 Pro) | [README](https://github.com/kaumnen/uq) |
| [bloody-tsc](https://github.com/smolcars/bloody-tsc) | tsc, tsc-rs | More than twice as fast as tsc, but 1.7x slower than tsc-rs | [README](https://github.com/smolcars/bloody-tsc) |
| LLM inference engine (no public repo found) | llama.cpp on Apple M5 CPU | 716 vs 485 tok/s on 6 threads, 30% less RAM, 2.4x faster cold start | [Post by @anxuanng](https://x.com/anxuanng/status/2135780572958241138) |
| [Blood WASM benchmark](https://github.com/anomalyco/blood/tree/HEAD/bench/wasm) | Rust WASM | Benchmark module 25% to 27% smaller than the Rust version after gzip | [Blood README](https://github.com/anomalyco/blood) |
| land (Rust project) | Its own Rust build, after a Blood port | Ported ~67,000 lines to Blood, went back to Rust, and tuned Rust: rebuild after a one-line change 28 s → under 5 s | [Post by @rs545837](https://x.com/rs545837/status/2135626832636743782) |

## Articles & Discussions

- [The Blood programming language](https://news.ycombinator.com/item?id=51013015) - Hacker News discussion of the open-source release.
- [A Language For Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/) - Armin Ronacher on languages built with and for coding agents.
- [Does Your Coding Agent Need Its Own Programming Language?](https://ziverge.com/blog/does-your-coding-agent-need-its-own-programming-language/) - Ziverge on whether agents make the language choice matter less.
- [Blood 0.0.19: what it does, and the limits](https://techmeasured.com/repos/anomaly-blood-language-0-0-19-compiler-source-pre-alpha-what-it-does-limits) - TechMeasured overview noting that most speed claims are Anomaly's own and the ownership checker still has gaps.
- [Blood language ships its first program, bgrep](https://news.sulat.com/2026/12/11/blood-language/) - Sulat hands-on comparison of bgrep and ripgrep.
- [Blood (bgrep) vs Kizu](https://zenn.dev/soyukke/articles/blood-lang-bgrep-vs-kizu-kgrep) - Japanese comparison of design and measured performance.
- [Ratcast with Kit Langton](https://ratcast.fm/episodes/kit-langton) - Interview on why AI makes new languages possible again.
- [Is Blood faster than Rust?](https://x.com/GrokInsider/status/2135838787682947193) - Critical take by @GrokInsider: reruns of "10x" comparisons point to compiler flags, hash map choices and redesigns rather than the language.
- [Ported to Blood, went back to Rust](https://x.com/rs545837/status/2135626832636743782) - @rs545837 on porting ~67,000 lines of Rust and finding faster Rust settings.
- [Roundup of early Blood builds](https://x.com/prasad_pilla/status/2135804702155759880) - @prasad_pilla lists rewrites from the first day after release.

## Community

- [Blood Discord](https://discord.gg/blood-lang) - Official Discord, linked from blood-lang.org.
- [Issues](https://github.com/anomalyco/blood/issues) - Bug reports and ideas. The project isn't taking outside pull requests.
- [Anomaly on GitHub](https://github.com/anomalyco) - The team behind Blood and OpenCode.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Each entry needs a link and a one-line description, and any benchmark number needs a source.

## License

[CC0 1.0 Universal](LICENSE)
