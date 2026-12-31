<div align="center">

<img src="./assets/cosmic-logo.svg" alt="Cosmic Bots" width="76" height="76" />

# 奇点 · Cosmic Bots

在一个桌面工作台里管理对话、编程任务、文件和多智能体协作。可连接云端模型或使用奇点工厂运行本地模型。

[**English**](./README.md) · **简体中文** · [**英文首发长文**](./docs/LAUNCH_ARTICLE_EN.md) · [**中文首发长文**](./docs/LAUNCH_ARTICLE_ZH.md) · [**可复现基准仓库**](./benchmarks/README.md) · [**官网下载**](https://cosmicagi.cn/software)

</div>

## 桌面下载

[Cosmic Bots 0.2.24 发行说明](./RELEASE_NOTES_v0.2.24.md) · [官网下载](https://cosmicagi.cn/software)

- macOS (Apple Silicon) · [Cosmic-Bots-0.2.24-arm64.dmg](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-arm64.dmg) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-arm64.dmg.sha256)
- macOS (Intel) · [Cosmic-Bots-0.2.24-x64.dmg](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-x64.dmg) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-x64.dmg.sha256)
- Windows x64 (NSIS) · [Cosmic-Bots-0.2.24-setup.exe](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-setup.exe) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-setup.exe.sha256)
- Linux AppImage (x86_64) · [Cosmic-Bots-0.2.24-x86_64.AppImage](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-x86_64.AppImage) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-x86_64.AppImage.sha256)
- Linux Debian / Ubuntu (amd64) · [Cosmic-Bots-0.2.24-amd64.deb](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-amd64.deb) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-amd64.deb.sha256)

此次发行覆盖全部 5 个桌面平台：macOS（Apple Silicon / Intel）、Windows x64 以及 Linux x86_64（AppImage / DEB）。C Dive 仅面向 Apple 芯片 Mac。

## 历史测试与界面记录

下文归档了 v0.1.215 的任务集、功能说明与截图。结果适用于当时的模型和任务。更换模型、工具权限和上下文长度会改变表现。长期执行和跨会话记忆需要另行验证。

不剪精选视频、不挑简单题。每一项跑分都对应 [`benchmarks/results/`](./benchmarks/results/) 中的原始逐题 JSON，克隆仓库后一行命令即可全量验算：

```bash
python3 benchmarks/summarize_results.py
```

<p align="center">
  <img src="./assets/cosmic-v215-capability-benchmark.png" alt="Cosmic Bots v0.1.215 综合 Agent 能力实测榜单" width="100%" />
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

## 实时双模型语音通话引擎

- **20 轮多语种语音实测满分**：多语种路由 **`20/20（100%）`**、纯口语净化 **`20/20（不朗读 Markdown 符号）`**、口头逻辑推理 **`3/3（100%）`**。
- **双轨协同与高可用容灾**：端侧瞬时开口配合前沿大模型后台工具执行，国内/海外双节点自动切换实测 **`100% HTTP 200`**。

---

## 106 款真实可执行插件与本地算力引擎

内置 **106 款真实可执行插件**、完整 **MCP**、**Skill 技能市场**，并原生协同 **奇点工厂** 本地 GPU / Apple Silicon 推理引擎：

<p align="center">
  <img src="./assets/ui-plugins-106.png" alt="Cosmic Bots 更多生态：插件、MCP 与 Skill 技能市场" width="100%" />
</p>

<p align="center">
  <img src="./assets/ui-cosmic-vllm.png" alt="奇点工厂 本地大模型引擎工作台" width="100%" />
  <br />
  <em>原生协同 奇点工厂 — 全自动 MoE 显存/内存分层与 Apple Silicon MLX，离线驱动对话与 204ms 语音快嘴模型。</em>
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
