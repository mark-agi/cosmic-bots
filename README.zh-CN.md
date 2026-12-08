<div align="center">

<img src="./assets/cosmic-logo.svg" alt="Cosmic Bots" width="76" height="76" />

# Cosmic Bots

### 像微信一样顺手的自主进化 AI 桌面工作空间（macOS · Windows · Linux）

**加 AI 好友 · 拉多 Agent 群聊 · 毫秒级实时语音 · 知识库与长期记忆原生融合**

[![版本](https://img.shields.io/badge/最新版本-v0.1.215-0ea5e9?style=for-the-badge)](https://github.com/mark-agi/cosmic-bots/releases/tag/v0.1.215)
[![代码基准](https://img.shields.io/badge/代码实测_final__v4-94.4%25_(34%2F36)-10b981?style=for-the-badge)](#-全量可复现实测数据)
[![主动长期记忆](https://img.shields.io/badge/主动长期记忆-100%25_(24%2F24_·_1.4ms)-6366f1?style=for-the-badge)](#-cosmic-space知识库与主动长期记忆原生融合)
[![语音首字延迟](https://img.shields.io/badge/本地语音首字-204ms_P50-f59e0b?style=for-the-badge)](#-毫秒级双模型语音通话引擎)
[![真实插件](https://img.shields.io/badge/真实可执行插件-106_款-ec4899?style=for-the-badge)](#-106-款真实可执行插件与本地算力引擎)
[![开源协议](https://img.shields.io/badge/License-Apache_2.0-slate?style=for-the-badge)](./LICENSE)

[**English**](./README.md) · **简体中文** · [**英文首发长文**](./docs/LAUNCH_ARTICLE_EN.md) · [**中文首发长文**](./docs/LAUNCH_ARTICLE_ZH.md) · [**可复现基准仓库**](./benchmarks/README.md) · [**官网下载**](https://cosmicagi.cn/software)

</div>

---

## 为什么我们对 Cosmic Bots v0.1.215 这么兴奋？

过去一年的 AI 工具几乎都卡在两个极端：要么是满屏黑框的极客命令行，普通人看一眼就劝退；要么是每次新开窗口就“彻底失忆”的网页对话框，聊完即焚。

**我们做了 Cosmic Bots，就是为了把这两件事彻底打通：**
表面上，它像**微信或 WhatsApp** 一样轻快自然——加专属 AI 好友、拉多 Agent 群聊、右下角一键毫秒级语音通话；但在引擎底层，我们打磨出一套**自主进化的多模型 Agent 架构**——在**完全同一颗 `GPT-6.2-Sol Ultra`** 上，把复杂工程通过率从官方 ChatGPT Codex CLI 的 `77.8%` 直接拉到 **`94.4%`（34/36）**，领先 Claude Code **`+27.8%`**，正面追平 Antigravity（`Gemini 4 Neon`）！

- **像微信一样养自己的 AI 团队**：把“全栈架构师”“深度调研官”“增长内容官”“语音随行助手”加为好友，随手拉进多 Agent 群聊协作，全面覆盖 **macOS / Windows / Linux** 三大桌面系统。
- **自主进化工程框架（`61.1% → 94.4%`）**：融合 `<25ms` 多语言确定性契约 AST 静态审计、独立跨模型隔离盲审对抗评审，以及闭环贝叶斯因果规则自进化——不是靠写死提示词，而是真的会随使用持续进化、越用越强。
- **知识库 × 主动长期记忆原生融合（`24/24 = 100.0%`，P50 `1.41ms`）**：**Cosmic Space 记忆空间**把个人文件知识库（PDF / Word / Excel 自动转本地 DuckDB 表格零算术幻觉 / Markdown / 会议纪要）与主动长期记忆融成同一套大脑——你用得越久，它越懂你的审美、项目进度与最新拍板结论。
- **毫秒级双模型语音通话**：本地 Apple Silicon MLX Fast-Talker（`Qwen3-1.7B-4bit`，**`204ms` P50 首字**）瞬时开口，前沿大模型在后台深度推理并调用工具；高频音频 LRU 缓存命中仅 **`3ms`**（端到端首音 **`293ms`**），国内/海外双节点流式 TTS 自动容灾 **`100% HTTP 200`**。
- **原生 1M–2M 绝不截断上下文 +「改变世界」满血档位**：彻底解锁 `GPT-6.2-Sol Ultra`、`Claude Opus 5.5 Max + 128K 自适应思考`、`Gemini`、`DeepSeek` 与本地 **Cosmic vLLM** 的原生最大上下文与满血推理强度。
- **106 款真实可执行插件**：全部真跑工具链（Git、终端、Docker、浏览器自动化、SQLite、Office 套件、设计、内容分发、本地算力引擎），零空壳提示词插件。

<p align="center">
  <img src="./assets/ui-chat-desktop.png" alt="Cosmic Bots v0.1.215 桌面端主界面" width="100%" />
  <br />
  <em>Cosmic Bots v0.1.215 桌面实机界面：左侧 AI 好友与多 Agent 群聊一目了然，对话自动召回长期记忆，右下角一键毫秒级语音通话。</em>
</p>

---

## 三大桌面系统安装包直接下载（macOS · Windows · Linux）

三大系统客户端已同步发布至 [**GitHub Releases（`v0.1.215`）**](https://github.com/mark-agi/cosmic-bots/releases/tag/v0.1.215) 与全球 / 国内双高速镜像：

| 平台 | 架构 / 格式 | 版本 | 体积 | GitHub Release 直下 | 官网全球直链 | 国内高速镜像 | SHA-256（前/后片段） |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **macOS** | Apple Silicon（`arm64.dmg`） | **`v0.1.215`** | 310.8 MB | [GitHub `.dmg`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.215-arm64.dmg) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-macos-arm64.dmg) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-macos-arm64.dmg) | `1c799ffc...49f3b67e7` |
| **macOS** | Intel（`x64.dmg`） | **`v0.1.215`** | 325.1 MB | [GitHub `.dmg`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.215-x64.dmg) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-macos-x64.dmg) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-macos-x64.dmg) | `72d6e92e...c558aa0237` |
| **Windows** | 64 位安装包（`setup.exe`） | `v0.1.206` | 265.9 MB | [GitHub `.exe`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.206-windows-x64-setup.exe) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-windows-x64-setup.exe) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-windows-x64-setup.exe) | `5ccf3d95...3cad8118a7` |
| **Linux** | Debian / Ubuntu（`.deb`） | `v0.1.206` | 333.9 MB | [GitHub `.deb`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.206-linux-x64.deb) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.deb) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.deb) | `8ef7b1ce...50e2a9bc61a` |
| **Linux** | 通用版（`.AppImage`） | `v0.1.189` | 311.0 MB | [GitHub `.AppImage`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.189-linux-x64.AppImage) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.AppImage) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.AppImage) | `fcc6e38e...52b1c8a5c9` |

> 完整 64 位 SHA-256 校验值见 [`RELEASE_NOTES_v0.1.215.md`](./RELEASE_NOTES_v0.1.215.md)。

---

## 全量可复现实测数据

不剪精选视频、不挑简单题。每一项跑分都对应 [`benchmarks/results/`](./benchmarks/results/) 中的原始逐题 JSON，克隆仓库后一行命令即可全量验算：

```bash
python3 benchmarks/summarize_results.py
```

<p align="center">
  <img src="./assets/cosmic-v215-benchmark-and-voice.png" alt="Cosmic Bots v0.1.215 代码基准与语音实测对比图" width="100%" />
</p>

### 1. 主力零重叠代码基准集（`heldout_final_v4` · 36 题）

覆盖 **BigCodeBench-Hard（12）**、**Polyglot-JS（6）**、**Polyglot-Rust（6）** 与 **HumanEval+（12）**：

| 评测对象 | 底座模型与思考档位 | 总通过率 | BigCodeBench-Hard | Polyglot-JS | Polyglot-Rust | HumanEval+ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Cosmic Bots v0.1.215** | **`GPT-6.2-Sol（Ultra）`** | **`34/36`（`94.44%`）** | **10/12** | **6/6** | **6/6** | **12/12** |
| Antigravity | `Gemini 4 Neon` | `34/36`（`94.44%`） | 10/12 | 6/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-5.4` | `29/36`（`80.56%`） | 6/12 | 5/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-6.2-Sol（Ultra）` *（完全同模型）* | `28/36`（`77.78%`） | 5/12 | 5/6 | 6/6 | 12/12 |
| **Cosmic Bots v0.1.215** | `Claude Opus 5.5（Max）` | `27/36`（`75.00%`） | 8/12 | 5/6 | 4/6 | 10/12 |
| Claude Code | `Claude Opus 5.5` *（完全同模型）* | `24/36`（`66.67%`） | 7/12 | 4/6 | 2/6 | 11/12 |
| Cosmic Bots v0.1.205 | 升级前旧版基线 | `22/36`（`61.11%`） | 5/12 | 5/6 | 3/6 | 9/12 |

> **控制变量同模型实测**：同一颗 **`GPT-6.2-Sol Ultra`**，装进 Cosmic 自进化架构后直接比官方 Codex CLI 高出 **`+16.66%`（多解 6 道高难工程题）**，正面追平 Antigravity，领先 Claude Code **`+27.77%`**；同一颗 **`Claude Opus 5.5`** 也领先官方 Claude Code **`+8.33%`**。

### 2. 全量 72 题零重叠跨集联合实测（`heldout_final_v4` + 全新未见 `heldout_reserve_v2`）

两组 36 题交集严格为 `0`（由 `summarize_results.py` 程序断言校验）：

| 评测对象 | 底座模型 | `heldout_final_v4` | 全新 `heldout_reserve_v2` | **72 题联合总分** |
| :--- | :--- | :---: | :---: | :---: |
| Antigravity | `Gemini 4 Neon` | 34/36 | 29/36 | `63/72`（`87.50%`） |
| **Cosmic Bots v0.1.215** | **`GPT-6.2-Sol（Ultra）`** | **34/36** | **27/36** | **`61/72`（`84.72%`）** |
| Claude Code | `Claude Opus 5.5` | 24/36 | 35/36 | `59/72`（`81.94%`） |
| OpenAI Codex CLI | `GPT-5.4` | 29/36 | 27/36 | `56/72`（`77.78%`） |
| OpenAI Codex CLI | `GPT-6.2-Sol（Ultra）` | 28/36 | 27/36 | `55/72`（`76.39%`） |
| Cosmic Bots v0.1.205 | 升级前旧版基线 | 22/36 | 30/36 | `52/72`（`72.22%`） |

---

## 技术深潜：自主进化引擎如何让同一颗模型跃升 +33.3%？

<p align="center">
  <img src="./assets/cosmic-memory-and-architecture.png" alt="Cosmic Space 主动长期记忆实测与自主进化系统架构图" width="100%" />
</p>

1. **多语言确定性契约 AST 静态审计（`<25ms`）**：交付前 25ms 内对 Python / JS / TS / Rust 做确定性语法树与接口契约校验，零额外 Token 拦下签名漂移、返回容器不符、未关闭句柄与边界漏判。
2. **独立跨模型隔离盲审（Adversarial Blind Critic）**：在干净隔离上下文里拉起独立评审模型专门找茬，彻底消灭单模型“自己夸自己写对了”的自我催眠盲区。
3. **闭环贝叶斯因果规则自进化**：每次踩坑与成功修复都以贝叶斯因果效用分（`success / exposure`）动态评估，真正拉高通过率的策略自动晋升、无效规则自动剪枝——越用越稳、越用越强。
4. **原生 1M–2M 绝不截断上下文 +「改变世界」Ultra/Max 档位**：打通原生 `/v1/responses` 与 `/v1/messages` 协议直通，彻底拒绝后台暗降思考档位和提前截断。

| 进化消融阶段（`heldout_final_v4`） | 通过率 | 较基线提升 |
| :--- | :---: | :---: |
| `v0.1.205` 旧架构基线 | `22/36`（`61.11%`） | — |
| Gen 1：原生满血上下文与协议直通 | `27/36`（`75.00%`） | `+13.89%` |
| Gen 2：+ 多语言确定性契约 AST 审计（`<25ms`） | `30/36`（`83.33%`） | `+22.22%` |
| Gen 3：+ 独立跨模型隔离盲审对抗评审 | `33/36`（`91.67%`） | `+30.56%` |
| **`v0.1.215` 正式版：+ 贝叶斯因果自进化闭环** | **`34/36`（`94.44%`）** | **`+33.33%`** |

---

## Cosmic Space：知识库与主动长期记忆原生融合

**Cosmic Space 记忆空间**把个人知识库（PDF / Word / PPT / Excel 自动物化为本地 DuckDB SQL 表格零算术幻觉 / Markdown / 会议纪要）与 Agent 主动长期记忆原生融成同一套大脑：

| 记忆评测赛道（24 个真实场景） | 旧版基线 | 纯搜索 RAG | **Cosmic 主动记忆 v2** |
| :--- | :---: | :---: | :---: |
| 零字面重叠隐式偏好召回 | 2/4（`50.0%`） | 2/4（`50.0%`） | **`4/4`（`100%`）** |
| 跨会话长期项目连续性 | 3/4（`75.0%`） | 3/4（`75.0%`） | **`4/4`（`100%`）** |
| 事实更新与旧结论自动覆盖 | 1/5（`20.0%`） | 5/5（`100%`） | **`5/5`（`100%`）** |
| 50 篇大文档干扰抗压测试 | 3/4（`75.0%`） | 3/4（`75.0%`） | **`4/4`（`100%`）** |
| 中英双语简洁自动提炼 | 1/3（`33.3%`） | 2/3（`66.7%`） | **`3/3`（`100%`）** |
| 群聊 / 个人空间 ACL 隐私隔离 | 4/4（`100%`） | 4/4（`100%`） | **`4/4`（`100%`）** |
| **综合表现（24 场景）** | **`14/24`（`58.3%`）** | **`19/24`（`79.2%`）** | **`24/24`（`100.0%`）· P50 `1.41ms`** |

<p align="center">
  <img src="./assets/ui-cosmic-space.png" alt="Cosmic Space 记忆空间实时知识图谱" width="100%" />
  <br />
  <em>Cosmic Space 记忆空间：6 大分区自动建库、实时知识图谱、Cosmic 向量 + Rank 本地检索引擎与自动定期整理。</em>
</p>

---

## 毫秒级双模型语音通话引擎

- **本地快嘴引擎（Apple Silicon MLX `Qwen3-1.7B-4bit`）**：端侧直出首字 **`204ms` P50 TTFT**（首句成句 **`255ms`**），复杂推理与工具调用无缝交给后台前沿模型。
- **3ms 音频 LRU 缓存 + 双节点流式容灾**：高频缓存命中仅 **`3ms` P50**（端到端首音 **`293ms`**，快于主流云端实时语音 API 公开区间）；冷启动云端豆包流式合成首包 **`803ms`**，国内/海外双节点 `120ms` 自动容灾 **`100% HTTP 200`**。
- **20 轮多语种语音竞技场实测**：多语种路由 **`20/20`**、纯口语净化 **`20/20`**（不朗读 Markdown 符号）、口头逻辑推理 **`3/3`**。

---

## 106 款真实可执行插件与本地算力引擎

内置 **106 款真实可执行插件**、完整 **MCP**、**Skill 技能市场**，并原生协同 **Cosmic vLLM** 本地 GPU / Apple Silicon 推理引擎：

<p align="center">
  <img src="./assets/ui-plugins-106.png" alt="Cosmic Bots 更多生态：插件、MCP 与 Skill 技能市场" width="100%" />
</p>

<p align="center">
  <img src="./assets/ui-cosmic-vllm.png" alt="Cosmic vLLM 本地大模型引擎工作台" width="100%" />
  <br />
  <em>原生协同 Cosmic vLLM — 全自动 MoE 显存/内存分层与 Apple Silicon MLX，离线驱动对话与 204ms 语音快嘴模型。</em>
</p>

---

## 官网与社区

- **官方网站与三端客户端下载**：[cosmicagi.cn/software](https://cosmicagi.cn/software)
- **GitHub Releases（macOS / Windows / Linux）**：[github.com/mark-agi/cosmic-bots/releases](https://github.com/mark-agi/cosmic-bots/releases)
- **问题反馈与需求建议**：[GitHub Issues](https://github.com/mark-agi/cosmic-bots/issues)
- **开源协议**：[Apache-2.0](./LICENSE)

<div align="center">
  <sub>由 Mark 与 CosmicAGI 团队用心打造。</sub>
</div>
