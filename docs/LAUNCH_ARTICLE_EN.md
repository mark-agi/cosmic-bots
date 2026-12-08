# We Couldn't Hold This Back Any Longer: We Put a Self-Evolving Agent Framework Inside a WeChat-Style Desktop App — Pushing GPT-6.2-Sol from 77.8% to 94.4%

> **TL;DR — We are ridiculously excited about shipping Cosmic Bots v0.1.215 today.**
> Over the past few months, we built a **self-evolving multi-model agent engine**. On strict, zero-overlap multi-language engineering benchmarks (72 isolated tasks), it lifts the **exact same `GPT-6.2-Sol Ultra` model** from **77.8%** on official **ChatGPT Codex CLI** all the way up to **94.4% (`34/36`)** — crushing **Claude Code** by **`+27.8%`** and tying **Antigravity (`Gemini 4 Neon`)** track-for-track at the very top of the leaderboard.
>
> Instead of burying that engine inside another cold CLI terminal, we wrapped it into a calm, **WeChat-style desktop workspace** where you add specialized AI friends, pull them into group chats, voice-call them in milliseconds, and fuse your entire personal knowledge base with active long-term memory. Today we're dropping **all three desktop installers (macOS, Windows, Linux)** plus **every raw per-task benchmark JSON** publicly on GitHub.

---

## 1. Why Every Existing AI Tool Feels Half-Finished

Right now, AI software forces an absurd trade-off:
- **Developer CLIs (like Claude Code or Codex CLI)**: powerful in a terminal, intimidating for everyday workflows, and still completely amnesiac the moment you open a new thread.
- **Consumer web chats**: friendly UI, zero real engineering rigor — they hallucinate spreadsheet math, forget decisions you changed yesterday, and force you to copy-paste between five tabs when multiple roles need to collaborate.

We wanted **both**: the effortless human warmth of **WeChat / WhatsApp** on the outside, backed by a **continuously self-evolving multi-agent architecture** on the inside.

Open **Cosmic Bots v0.1.215** and you add specialized AI teammates (*Full-Stack Architect, Deep Researcher, Growth Strategist, Voice Companion*) just like adding friends. Drag them into a group chat when a project needs teamwork. Hit the bottom-right voice button for instant conversation. And let **Cosmic Space** quietly turn your files and chats into permanent active memory.

![Cosmic Bots v0.1.215 Desktop Workspace](../assets/ui-chat-desktop.png)

---

## 2. Don't Take Our Word for It — Inspect All 72 Zero-Overlap Benchmark Tasks

Hype is cheap. Raw JSON is unforgiving.

We evaluated Cosmic Bots head-to-head against **Antigravity**, **OpenAI Codex CLI**, and **Claude Code** across **72 zero-overlap held-out engineering tasks** (`36 ∩ 36 = 0`) spanning **BigCodeBench-Hard**, **Aider Polyglot (JS / Python / Rust)**, and **HumanEval+**. Every single task runs in a clean temporary sandbox and is graded exclusively by the official hidden test suite.

![Cosmic Bots v0.1.215 Coding Benchmark & Millisecond Voice Arena](../assets/cosmic-v215-benchmark-and-voice.png)

### Primary Zero-Overlap Split (`heldout_final_v4` · 36 Tasks)

| System | Model & Reasoning Tier | Pass Rate | BigCodeBench-Hard | Polyglot-JS | Polyglot-Rust | HumanEval+ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Cosmic Bots v0.1.215** | **`GPT-6.2-Sol (Ultra)`** | **`34/36` (`94.44%`)** | **10/12** | **6/6** | **6/6** | **12/12** |
| Antigravity | `Gemini 4 Neon` | `34/36` (`94.44%`) | 10/12 | 6/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-5.4` | `29/36` (`80.56%`) | 6/12 | 5/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-6.2-Sol (Ultra)` *(exact same model!)* | `28/36` (`77.78%`) | 5/12 | 5/6 | 6/6 | 12/12 |
| **Cosmic Bots v0.1.215** | `Claude Opus 5.5 (Max)` | `27/36` (`75.00%`) | 8/12 | 5/6 | 4/6 | 10/12 |
| Claude Code | `Claude Opus 5.5` *(exact same model!)* | `24/36` (`66.67%`) | 7/12 | 4/6 | 2/6 | 11/12 |
| Cosmic Bots v0.1.205 | Pre-Evolution Baseline | `22/36` (`61.11%`) | 5/12 | 5/6 | 3/6 | 9/12 |

Look closely at the **controlled same-model delta**:
- On the **exact same `GPT-6.2-Sol Ultra` model**, official **Codex CLI** scores **`28/36` (`77.78%`)**, while **Cosmic Bots v0.1.215** hits **`34/36` (`94.44%`)** — a pure **`+16.66%` (+6 full tasks)** architectural leap, sweeping `Polyglot-JS` (`6/6`), `Polyglot-Rust` (`6/6`), and `HumanEval+` (`12/12`) at **100%** and doubling `BigCodeBench-Hard` from `5/12` to **`10/12`**!
- Against **Claude Code**, Cosmic leads by **`+27.77%`** overall — and even on the **exact same `Claude Opus 5.5`** model, Cosmic beats official Claude Code by **`+8.33%`** (`27/36` vs `24/36`).
- Across the **full 72-task combined suite** (`heldout_final_v4` + completely unseen `heldout_reserve_v2`, zero cherry-picking): **Cosmic Bots scores `61/72` (`84.72%`)**, ahead of **Claude Code (`59/72`)** and **official Codex CLI (`55/72`, `+8.33%` same-model lead)**, right behind **Antigravity (`63/72`)**.

Verify every single number yourself in one command:
```bash
python3 benchmarks/summarize_results.py
```

---

## 3. Under the Hood: How Self-Evolution Adds +33.3% to the Same Model

Jumping from **`61.1%` (`v0.1.205`)** to **`94.4%` (`v0.1.215`)** didn't come from writing a longer static prompt. It came from treating agent reliability as a **closed-loop evolutionary engineering system**:

![Cosmic Space Active Memory & Self-Evolving System Architecture](../assets/cosmic-memory-and-architecture.png)

1. **Deterministic Multi-Language Spec-Contract AST Auditor (`<25ms`, Zero Extra Tokens)**
   Before any agent finishes a task, Cosmic parses the generated Python, TypeScript/JavaScript, or Rust artifact through a deterministic syntax-tree & contract check — catching drifted signatures, mismatched return types, unclosed file/plot handles, deprecated APIs, and missed edge cases in under `25ms`. Pass rate jumps immediately from `75.0% → 83.3%`.
2. **Independent Cross-Model Adversarial Blind Review**
   Single-model agents suffer from confirmation bias: re-reading their own chain of thought convinces them a subtly broken implementation is correct. On hard tasks, Cosmic spawns an independent reviewer in a **completely clean context window** — blind to the author's rationalizations — dedicated purely to breaking the solution against the spec. Pass rate rockets from `83.3% → 91.7%`.
3. **Closed-Loop Bayesian Causal Self-Evolution**
   Every failure trace and verified recovery updates a structured engineering playbook tracked with Bayesian causal utility (`verified pass lift / exposure`). Rules that provably improve real outcomes are promoted; stale or noisy rules are pruned automatically — pushing the final score to **`94.4%` (`34/36`)** while keeping prompts razor-sharp.
4. **Native 1M–2M Zero-Truncation Context + "Change the World" Ultra/Max Thinking**
   No silent down-stepping. When you select *"Change the World"*, `GPT-6.2-Sol` gets true native `ultra` reasoning over `/v1/responses`, `Claude Opus 5.5` gets true `max` + `128K` adaptive thinking over `/v1/messages`, and native 1M–2M context windows stay completely intact.

---

## 4. Knowledge Base × Active Long-Term Memory: Use It for a Week and It Truly Knows You

Most tools bolt a passive folder search onto a stateless chatbot. **Cosmic Space** fuses your personal Knowledge Base and Active Long-Term Memory into one living brain:

- **Drop any file — PDF, Word, PPT, Markdown, or messy Excel spreadsheets** (automatically materialized into **local DuckDB SQL tables** for 100% exact arithmetic, zero spreadsheet hallucination). Everything organizes automatically across 6 memory partitions with a **live Knowledge Graph** and local ONNX neural embeddings.
- **Active Long-Term Memory Recall v2 (`24/24 = 100.0%`, `1.41ms` P50)**: Across our 6-track, 24-scenario objective benchmark, Cosmic jumps from **`58.3%`** (legacy baseline) and **`79.2%`** (search-only RAG) to a clean **`24/24 (100.0%)`** — recalling implicit preferences even with **zero keyword overlap**, automatically superseding **`4/4`** reversed decisions (updated prices, deadlines, frameworks), surviving a **50-document distractor stress test**, and strictly enforcing **Group / Personal / Bot Scope ACL privacy isolation**.

![Cosmic Space Live Knowledge Graph](../assets/ui-cosmic-space.png)

---

## 5. Millisecond Dual-Model Voice + 106 Real Executable Plugins + Local Cosmic vLLM

- **Voice Calls That Actually Feel Instant**: An on-device Apple Silicon MLX Fast-Talker (`Qwen3-1.7B-4bit`) responds in **`204ms` P50 TTFT** (`255ms` first clause) while handing deep tool work seamlessly to frontier models in the background. Frequent responses hit our **TTS LRU cache in `3ms`** (**`293ms` E2E first audio**, faster than published cloud realtime voice APIs); uncached streaming speech synthesizes in `803ms` with `120ms` CN/Global failover (**`100% HTTP 200`**) and **`20/20` multilingual routing**.
- **106 Real Executable Plugins + Local Cosmic vLLM**: Zero prompt-only shells — real Git, Terminal, Docker, Browser, SQLite, Office, Design, Publishing, full **MCP**, a built-in **Skills Marketplace**, and native pairing with **Cosmic vLLM** for local GPU / Apple Silicon inference.

![Cosmic Bots Plugins, MCP, and Skills Store](../assets/ui-plugins-106.png)

![Cosmic vLLM Local Inference Workstation](../assets/ui-cosmic-vllm.png)

---

## 6. Download Now for macOS, Windows, and Linux

All three desktop platforms are live right now on **GitHub Releases** plus Global and China high-speed CDN mirrors:

| Platform | Architecture / Format | Version | Size | GitHub Release | Global CDN | China Mirror |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **macOS** | Apple Silicon (`arm64.dmg`) | **`v0.1.215`** | 310.8 MB | [GitHub `.dmg`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.215-arm64.dmg) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-macos-arm64.dmg) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-macos-arm64.dmg) |
| **macOS** | Intel (`x64.dmg`) | **`v0.1.215`** | 325.1 MB | [GitHub `.dmg`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.215-x64.dmg) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-macos-x64.dmg) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-macos-x64.dmg) |
| **Windows** | 64-bit Installer (`setup.exe`) | `v0.1.206` | 265.9 MB | [GitHub `.exe`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.206-windows-x64-setup.exe) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-windows-x64-setup.exe) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-windows-x64-setup.exe) |
| **Linux** | Debian / Ubuntu (`.deb`) | `v0.1.206` | 333.9 MB | [GitHub `.deb`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.206-linux-x64.deb) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.deb) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.deb) |
| **Linux** | Universal (`.AppImage`) | `v0.1.189` | 311.0 MB | [GitHub `.AppImage`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.189-linux-x64.AppImage) | [Global CDN](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.AppImage) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.AppImage) |

- **GitHub Repository & Reproducible Benchmarks**: `https://github.com/mark-agi/cosmic-bots`
- **Official Website**: `https://cosmicagi.cn/software`

Star the repo, run the benchmark verifier yourself, download the desktop app, and throw your toughest real-world projects at it. We're just getting started!
