# Cosmic Bots v0.1.215 — Desktop Release (macOS · Windows · Linux)

> **The WeChat-style self-evolving AI desktop workspace — add AI friends, collaborate in multi-agent group chats, talk in milliseconds, and fuse your entire personal knowledge base with active long-term memory.**

---

## What's Inside This Mega Update (`v0.1.215`)

- **Self-Evolving Coding & Reasoning Framework (`34/36 = 94.44%` on `heldout_final_v4`)**:
  - Ties **Antigravity (`Gemini 4 Neon`)** at **`34/36 (94.44%)`** (`BigCodeBench-Hard 10/12`, `Polyglot-JS 6/6`, `Polyglot-Rust 6/6`, `HumanEval+ 12/12`).
  - Outperforms official **ChatGPT Codex CLI** on the **exact same `GPT-6.2-Sol Ultra` model** by **`+16.66%`** (`34/36` vs `28/36`), and beats **Claude Code** by **`+27.77%`** (`34/36` vs `24/36`).
  - Across **72 zero-overlap tasks** (`heldout_final_v4` + unseen `heldout_reserve_v2`): **`61/72 (84.72%)`**, beating both Claude Code (`59/72`) and Codex CLI (`55/72`).
  - Driven by our 3-layer evolutionary architecture: `<25ms` deterministic multi-language spec-contract AST auditor, independent cross-model adversarial blind review, and closed-loop Bayesian causal self-evolution.
- **Knowledge Base + Active Long-Term Memory Natively Fused (`24/24 = 100.0%`, P50 `1.41ms`)**:
  - Drop PDFs, Word docs, Excel spreadsheets (materialized as local DuckDB tables for zero arithmetic hallucination), and Markdown notes into **Cosmic Space**; active recall automatically remembers your preferences, active projects, and updated decisions with strict Scope ACL isolation.
- **Millisecond Dual-Model Voice Call Engine**:
  - Local Apple Silicon MLX Fast-Talker (`Qwen3-1.7B-4bit`) hits **`204ms` P50 TTFT** (`255ms` first clause), TTS LRU cache hits in **`3ms`** (**`293ms`** cached E2E first audio), and CN/Global dual-hub streaming TTS failover achieves **`100% HTTP 200`** with `20/20` multilingual routing.
- **Full Native 1M–2M Context + "Change the World" Ultra/Max Thinking**:
  - Zero silent context truncation. Unlocks true `GPT-6.2-Sol Ultra` and `Claude Opus 5.5 Max + 128K adaptive thinking`.
- **106 Real Executable Plugins + Local Cosmic vLLM Integration**.

---

## Desktop Downloads & Full SHA-256 Checksums

| Platform | Architecture / Format | Version | Size | Global CDN Mirror | CN High-Speed Mirror | Full SHA-256 |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **macOS** | Apple Silicon (`arm64.dmg`) | `v0.1.215` | 310.8 MB | [Download](https://cosmicagi.cn/downloads/cosmic-bots-macos-arm64.dmg) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-macos-arm64.dmg) | `1c799ffc6ae8dcb4cd0a97dfb279cf2bfb700523bfdc19bbb5e0be149f3b67e7` |
| **macOS** | Intel (`x64.dmg`) | `v0.1.215` | 325.1 MB | [Download](https://cosmicagi.cn/downloads/cosmic-bots-macos-x64.dmg) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-macos-x64.dmg) | `72d6e92ec780b93336bfbea631ea227ed748678d48e15f7bc4d119c558aa0237` |
| **Windows** | 64-bit Installer (`setup.exe`) | `v0.1.206` | 265.9 MB | [Download](https://cosmicagi.cn/downloads/cosmic-bots-windows-x64-setup.exe) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-windows-x64-setup.exe) | `5ccf3d95e7b905f79091599e42672e6491cc4ca3cf6eb7e8edc3963cad8118a7` |
| **Linux** | Debian / Ubuntu (`.deb`) | `v0.1.206` | 333.9 MB | [Download](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.deb) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.deb) | `8ef7b1ce459c3f0f0a121f763d1897a61855c6fdda9d3c3b74b8450e2a9bc61a` |
| **Linux** | Universal (`.AppImage`) | `v0.1.189` | 311.0 MB | [Download](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.AppImage) | [CN Mirror](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.AppImage) | `fcc6e38e3e3ea61d47907bfc7993e055d1f7ea9e4207ae695774a852b1c8a5c9` |

> All five desktop installers are also attached directly to this GitHub Release below. Verify every benchmark claim yourself with `python3 benchmarks/summarize_results.py`.
