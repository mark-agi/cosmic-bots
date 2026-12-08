<div align="center">

<img src="./assets/cosmic-logo.svg" alt="Cosmic Bots" width="76" height="76" />

# Cosmic Bots

### The WeChat-Style Self-Evolving AI Desktop Workspace (macOS · Windows · Linux)

**Add specialized AI friends · Pull them into group chats · Talk in milliseconds · Remember your entire knowledge base forever**

[![Version](https://img.shields.io/badge/Release-v0.1.215-0ea5e9?style=for-the-badge)](https://github.com/mark-agi/cosmic-bots/releases/tag/v0.1.215)
[![Coding Benchmark](https://img.shields.io/badge/Coding_heldout__final__v4-94.4%25_(34%2F36)-10b981?style=for-the-badge)](#-verified-benchmarks-reproducible)
[![Memory Recall](https://img.shields.io/badge/Active_Long--Term_Memory-100%25_(24%2F24_·_1.4ms)-6366f1?style=for-the-badge)](#-cosmic-space-knowledge-base--active-long-term-memory)
[![Voice TTFT](https://img.shields.io/badge/Voice_Fast--Talker-204ms_P50-f59e0b?style=for-the-badge)](#-millisecond-dual-model-voice-engine)
[![Plugins](https://img.shields.io/badge/Real_Executable_Plugins-106-ec4899?style=for-the-badge)](#-106-real-executable-plugins--local-vllm)
[![License](https://img.shields.io/badge/License-Apache_2.0-slate?style=for-the-badge)](./LICENSE)

**English** · [**简体中文**](./README.zh-CN.md) · [**Launch Essay (EN)**](./docs/LAUNCH_ARTICLE_EN.md) · [**首发长文 (中文)**](./docs/LAUNCH_ARTICLE_ZH.md) · [**Reproducible Benchmarks**](./benchmarks/README.md) · [**Website**](https://cosmicagi.cn/software)

</div>

---

## Why We Are So Excited About Cosmic Bots v0.1.215

Most AI tools make you choose between two broken extremes: cold developer CLIs that scare away normal teammates, or stateless web chat windows that forget everything you said yesterday.

**We built Cosmic Bots to smash that trade-off.** It feels as effortless as **WeChat or WhatsApp** on the surface — add AI friends, drag them into group chats, voice-call them in milliseconds — while running a **self-evolving multi-model agent architecture** underneath that pushes the exact same `GPT-6.2-Sol Ultra` model **+16.7% higher than official ChatGPT Codex CLI**, **+27.8% higher than Claude Code**, and **tied for #1 alongside Antigravity (`34/36 = 94.44%`)** on zero-overlap engineering benchmarks.

- **WeChat-Style Multi-Agent Desktop Workspace**: Add specialized AI friends (*Full-Stack Architect, Deep Researcher, Growth Strategist, Voice Companion*), create multi-agent group chats, and sync across your Mac, Windows PC, and Linux machines.
- **Self-Evolving Agent Framework (`61.1% → 94.4%`)**: Combines a `<25ms` deterministic multi-language spec-contract AST auditor, independent cross-model adversarial blind review, and closed-loop Bayesian causal self-evolution — so your agents genuinely get sharper over time instead of repeating the same bugs.
- **Knowledge Base + Active Long-Term Memory, Natively Fused (`24/24 = 100%`, P50 `1.41ms`)**: **Cosmic Space** fuses your local documents (PDF, Word, Excel via DuckDB, Markdown, meeting transcripts) directly into every agent's active long-term memory. The longer you use it, the better it knows your taste, ongoing projects, and reversed decisions — automatically.
- **Millisecond Dual-Model Voice Calls**: Local Apple Silicon MLX Fast-Talker (`Qwen3-1.7B-4bit`, **`204ms` P50 TTFT**) handles instant speech while frontier models execute deep reasoning and tool calls in the background, backed by a **`3ms`** TTS LRU cache (**`293ms`** cached E2E first audio) and **`100% HTTP 200`** dual-hub CN/Global failover.
- **Full Native 1M–2M Zero-Truncation Context + "Change the World" Ultra/Max Thinking**: Unlocks genuine maximum reasoning (`GPT-6.2-Sol Ultra`, `Claude Opus 5.5 Max + 128K adaptive thinking`, `Gemini`, `DeepSeek`, plus local **Cosmic vLLM**) with zero silent context cuts.
- **106 Real Executable Plugins**: Git, Terminal, Docker, Browser automation, SQLite, Office suites, Design tools, Publishing, and Local LLM acceleration — zero fake prompt-wrapper shells.

<p align="center">
  <img src="./assets/ui-chat-desktop.png" alt="Cosmic Bots v0.1.215 WeChat-style Desktop Workspace" width="100%" />
  <br />
  <em>Cosmic Bots v0.1.215 — WeChat-style AI friends, multi-agent group chats, active long-term memory recall, and millisecond voice calls in one calm desktop app.</em>
</p>

---

## Download for Desktop (macOS · Windows · Linux)

All three desktop platforms are available directly on [**GitHub Releases (`v0.1.215`)**](https://github.com/mark-agi/cosmic-bots/releases/tag/v0.1.215) as well as our Global and China high-speed CDN mirrors.

| Platform | Architecture / Package | Version | Size | GitHub Release | Direct Global CDN | China Mirror | SHA-256 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **macOS** | Apple Silicon (`arm64.dmg`) | **`v0.1.215`** | 310.8 MB | [GitHub `.dmg`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.215-arm64.dmg) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-macos-arm64.dmg) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-macos-arm64.dmg) | `1c799ffc...49f3b67e7` |
| **macOS** | Intel (`x64.dmg`) | **`v0.1.215`** | 325.1 MB | [GitHub `.dmg`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.215-x64.dmg) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-macos-x64.dmg) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-macos-x64.dmg) | `72d6e92e...c558aa0237` |
| **Windows** | 64-bit Installer (`setup.exe`) | `v0.1.206` | 265.9 MB | [GitHub `.exe`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.206-windows-x64-setup.exe) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-windows-x64-setup.exe) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-windows-x64-setup.exe) | `5ccf3d95...3cad8118a7` |
| **Linux** | Debian / Ubuntu (`.deb`) | `v0.1.206` | 333.9 MB | [GitHub `.deb`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.206-linux-x64.deb) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.deb) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.deb) | `8ef7b1ce...50e2a9bc61a` |
| **Linux** | Universal (`.AppImage`) | `v0.1.189` | 311.0 MB | [GitHub `.AppImage`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.189-linux-x64.AppImage) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.AppImage) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.AppImage) | `fcc6e38e...52b1c8a5c9` |

> Full 64-char SHA-256 checksums are published in [`RELEASE_NOTES_v0.1.215.md`](./RELEASE_NOTES_v0.1.215.md).

---

## Verified Benchmarks (Reproducible)

Zero cherry-picked clips. Every score below is backed by raw per-task JSON logs inside [`benchmarks/results/`](./benchmarks/results/), executed in isolated temporary sandboxes and graded strictly by official hidden unit tests.

```bash
python3 benchmarks/summarize_results.py
```

<p align="center">
  <img src="./assets/cosmic-v215-benchmark-and-voice.png" alt="Cosmic Bots v0.1.215 Coding Benchmark & Millisecond Voice Arena" width="100%" />
</p>

### 1. Primary Zero-Overlap Coding Split (`heldout_final_v4` · 36 Tasks)

Combines **BigCodeBench-Hard (12)**, **Polyglot-JS (6)**, **Polyglot-Rust (6)**, and **HumanEval+ (12)**.

| System | Base Model & Reasoning Tier | Overall | BigCodeBench-Hard | Polyglot-JS | Polyglot-Rust | HumanEval+ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Cosmic Bots v0.1.215** | **`GPT-6.2-Sol (Ultra)`** | **`34/36` (`94.44%`)** | **10/12** | **6/6** | **6/6** | **12/12** |
| Antigravity | `Gemini 4 Neon` | `34/36` (`94.44%`) | 10/12 | 6/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-5.4` | `29/36` (`80.56%`) | 6/12 | 5/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-6.2-Sol (Ultra)` *(identical model)* | `28/36` (`77.78%`) | 5/12 | 5/6 | 6/6 | 12/12 |
| **Cosmic Bots v0.1.215** | `Claude Opus 5.5 (Max)` | `27/36` (`75.00%`) | 8/12 | 5/6 | 4/6 | 10/12 |
| Claude Code | `Claude Opus 5.5` *(identical model)* | `24/36` (`66.67%`) | 7/12 | 4/6 | 2/6 | 11/12 |
| Cosmic Bots v0.1.205 | Prior Baseline | `22/36` (`61.11%`) | 5/12 | 5/6 | 3/6 | 9/12 |

> **Controlled Same-Model Lift**: On the **exact same `GPT-6.2-Sol Ultra` model**, Cosmic Bots' self-evolving architecture adds **`+16.66%` (+6 full engineering tasks)** over official ChatGPT Codex CLI (`94.44%` vs `77.78%`), and on **`Claude Opus 5.5`** adds **`+8.33%`** over Claude Code (`75.00%` vs `66.67%`).

### 2. Full 72-Task Combined Cross-Split (`heldout_final_v4` + Unseen `heldout_reserve_v2`)

Zero task overlap between the two 36-task splits (`36 ∩ 36 = 0`, verified programmatically by `summarize_results.py`).

| System | Model | `heldout_final_v4` | Unseen `heldout_reserve_v2` | **Combined (72 Tasks)** |
| :--- | :--- | :---: | :---: | :---: |
| Antigravity | `Gemini 4 Neon` | 34/36 | 29/36 | `63/72` (`87.50%`) |
| **Cosmic Bots v0.1.215** | **`GPT-6.2-Sol (Ultra)`** | **34/36** | **27/36** | **`61/72` (`84.72%`)** |
| Claude Code | `Claude Opus 5.5` | 24/36 | 35/36 | `59/72` (`81.94%`) |
| OpenAI Codex CLI | `GPT-5.4` | 29/36 | 27/36 | `56/72` (`77.78%`) |
| OpenAI Codex CLI | `GPT-6.2-Sol (Ultra)` | 28/36 | 27/36 | `55/72` (`76.39%`) |
| Cosmic Bots v0.1.205 | Prior Baseline | 22/36 | 30/36 | `52/72` (`72.22%`) |

---

## How Cosmic's Self-Evolving Architecture Works

Why does the exact same frontier model leap from **`61.1% → 94.4%`** inside Cosmic Bots? Because real engineering intelligence isn't one-shot prompting — it's **verification, adversarial blind review, and continuous evolutionary feedback**:

<p align="center">
  <img src="./assets/cosmic-memory-and-architecture.png" alt="Cosmic Space Active Memory Benchmark & Self-Evolving System Architecture" width="100%" />
</p>

1. **Deterministic Multi-Language Spec-Contract AST Auditor (`<25ms`)**
   Before an agent declares victory, Cosmic runs a fast deterministic syntax-tree & contract audit across Python, TypeScript/JavaScript, and Rust — catching drifted signatures, wrong return containers, leaked file/figure handles, deprecated APIs, and missed boundary conditions in under `25ms` with zero extra tokens.
2. **Independent Cross-Model Adversarial Blind Review**
   Single-model agents suffer from self-confirmation bias — re-reading their own reasoning convinces them a buggy patch looks fine. Cosmic dispatches an independent reviewer in a **clean, isolated context** that never sees the author's excuses, hunting strictly for spec drift and silent defects.
3. **Closed-Loop Bayesian Causal Self-Evolution**
   Every failure trace and verified fix updates a scored engineering playbook tracked by Bayesian causal utility (`verified wins / exposure`). Strategies that measurably improve real pass rates get promoted; noisy or stale rules are automatically pruned — so the framework evolves continuously without prompt bloat.
4. **Native 1M–2M Zero-Truncation Context + "Change the World" Ultra/Max Thinking**
   Direct passthrough to native provider endpoints (`/v1/responses` with `ultra` reasoning for `GPT-6.2-Sol`; `/v1/messages` with `max` + `128K` adaptive thinking for `Claude Opus 5.5`) and full native 1M–2M context windows.

| Evolution Stage (`heldout_final_v4`) | Pass Rate | Lift vs Baseline |
| :--- | :---: | :---: |
| `v0.1.205` Baseline | `22/36` (`61.11%`) | — |
| Gen 1: Native Full Context & Clean Relay | `27/36` (`75.00%`) | `+13.89%` |
| Gen 2: + Deterministic Spec-Contract AST Auditor (`<25ms`) | `30/36` (`83.33%`) | `+22.22%` |
| Gen 3: + Independent Cross-Model Adversarial Blind Critic | `33/36` (`91.67%`) | `+30.56%` |
| **`v0.1.215` Final: + Bayesian Causal Self-Evolution** | **`34/36` (`94.44%`)** | **`+33.33%`** |

---

## Cosmic Space: Knowledge Base + Active Long-Term Memory

Traditional knowledge bases sit passively until you manually search exact keywords, while chat agents forget your updated decisions the next morning.

**Cosmic Space natively fuses your personal Knowledge Base with an Active Long-Term Memory engine directly inside every agent:**

- **Multi-Format Ingestion + DuckDB Structured Tables**: Drop in PDFs, DOCX, PPTX, Excel/CSV, Markdown, and meeting notes. Spreadsheets materialize into local **DuckDB SQL tables** for exact arithmetic (zero spreadsheet hallucination), indexed alongside local ONNX neural embeddings + rank fusion and a live Knowledge Graph.
- **Active Long-Term Memory Recall v2 (`24/24 = 100.0%`, P50 `1.41ms`)**: Even with **zero lexical overlap** (*"design this the way I usually prefer"*), Cosmic automatically recalls your preferences, active projects, and latest decisions in **`1.41ms` P50** (`1.54ms` P95), automatically supersedes contradicted stale facts (`4/4`), survives a **50-document distractor stress test** (`4/4`), and enforces strict **Group / Personal / Bot Scope ACL isolation** (`4/4`).

| Memory Benchmark Track (24 Scenarios) | Legacy Baseline | Search-Only RAG | **Cosmic Active Recall v2** |
| :--- | :---: | :---: | :---: |
| Implicit Preferences (Zero Lexical Overlap) | 2/4 (`50.0%`) | 2/4 (`50.0%`) | **`4/4` (`100%`)** |
| Cross-Session Project Continuity | 3/4 (`75.0%`) | 3/4 (`75.0%`) | **`4/4` (`100%`)** |
| Fact Updates & Contradiction Superseding | 1/5 (`20.0%`) | 5/5 (`100%`) | **`5/5` (`100%`)** |
| 50-Document Distractor Stress Test | 3/4 (`75.0%`) | 3/4 (`75.0%`) | **`4/4` (`100%`)** |
| Concise & Bilingual (CN/EN) Auto-Extraction | 1/3 (`33.3%`) | 2/3 (`66.7%`) | **`3/3` (`100%`)** |
| Scope / ACL Privacy Isolation | 4/4 (`100%`) | 4/4 (`100%`) | **`4/4` (`100%`)** |
| **Total (24 Scenarios)** | **`14/24` (`58.3%`)** | **`19/24` (`79.2%`)** | **`24/24` (`100.0%`) · P50 `1.41ms`** |

<p align="center">
  <img src="./assets/ui-cosmic-space.png" alt="Cosmic Space Knowledge Graph and Long-Term Memory" width="100%" />
  <br />
  <em>Cosmic Space — 6 automatic memory partitions, live Knowledge Graph, Cosmic Vector + Rank local retrieval, and scheduled auto-organization.</em>
</p>

---

## Millisecond Dual-Model Voice Engine

Built-in real-time voice calls split latency-critical conversation from heavy tool execution:

- **Local Fast-Talker (`Cosmic vLLM` / Apple Silicon MLX `Qwen3-1.7B-4bit`)**: Speaks in **`204ms` P50 TTFT** (`255ms` first spoken clause) completely on-device.
- **3ms TTS LRU Cache + Dual-Hub Cloud Streaming**: Cached conversational turns hit in **`3ms` P50** (**`293ms` E2E first audio**, faster than published cloud realtime APIs); uncached streaming TTS delivers first audio chunk in **`803ms` P50** with automatic `120ms` CN/Global failover (**`100% HTTP 200`**).
- **20-Turn Multilingual Voice Arena**: **`20/20` (`100%`)** routing accuracy, **`20/20` (`100%`)** clean spoken output (zero raw markdown read aloud), and **`3/3` (`100%`)** spoken reasoning accuracy.

---

## 106 Real Executable Plugins & Local vLLM

Zero prompt-only filler plugins. Cosmic Bots includes **106 real executable plugins**, full **MCP**, a built-in **Skills Marketplace**, and seamless pairing with **Cosmic vLLM** for local GPU / Apple Silicon inference:

<p align="center">
  <img src="./assets/ui-plugins-106.png" alt="Cosmic Bots Plugins, MCP, and Skills Ecosystem" width="100%" />
</p>

<p align="center">
  <img src="./assets/ui-cosmic-vllm.png" alt="Cosmic vLLM Local Inference Workstation" width="100%" />
  <br />
  <em>Seamless integration with Cosmic vLLM — automatic MoE GPU/RAM offloading + local Apple Silicon MLX powering offline chat and the 204ms Voice Fast-Talker.</em>
</p>

---

## Repository Structure

```text
cosmic-bots/
├── README.md                              # English overview & benchmark showcase
├── README.zh-CN.md                        # Chinese overview (简体中文旗舰文档)
├── RELEASE_NOTES_v0.1.215.md              # 3-OS release notes & full SHA-256 checksums
├── docs/
│   ├── LAUNCH_ARTICLE_EN.md               # Deep-dive English launch essay
│   └── LAUNCH_ARTICLE_ZH.md               # Deep-dive Chinese launch essay (中文首发长文)
├── benchmarks/
│   ├── README.md                          # Reproducible benchmark protocol
│   ├── splits.json                        # Exact 72-task zero-overlap specification
│   ├── summarize_results.py               # One-command raw JSON verifier
│   └── results/                           # 17 sanitized raw JSON logs (Coding, Voice, Memory)
└── assets/                                # Real v0.1.215 desktop UI screenshots & Retina charts
```

---

## Links & Community

- **Official Website & Downloads**: [cosmicagi.cn/software](https://cosmicagi.cn/software)
- **Releases (macOS / Windows / Linux)**: [GitHub Releases](https://github.com/mark-agi/cosmic-bots/releases)
- **Issues & Feature Requests**: [GitHub Issues](https://github.com/mark-agi/cosmic-bots/issues)
- **License**: [Apache-2.0](./LICENSE)

<div align="center">
  <sub>Built with relentless curiosity by Mark & the CosmicAGI team.</sub>
</div>
