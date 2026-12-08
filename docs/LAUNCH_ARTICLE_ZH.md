# 我们实在憋不住了：把一套能持续「自主进化」的 Agent 框架塞进类微信桌面端，硬刚 Claude Code、Codex 与 Antigravity！

> **先说结论——我们今天真的超级兴奋！**
> 过去几个月，我们闷头打磨了一套**能够持续自主进化的多模型 Agent 引擎**。在完全隔离的 72 题零重叠硬核工程评测集里，它把**同一颗 `GPT-6.2-Sol Ultra`** 的实战通过率从官方 **ChatGPT Codex CLI** 的 `77.8%` 直接拉爆到 **`94.4%`（34/36）**，甩开 **Claude Code** 整整 **`+27.8%`**，正面追平甚至在同底座架构增幅上全面刷新认知，直接与 **Antigravity** 并列第一梯队！
>
> 更疯狂的是：我们没有把它关在极客才看得懂的命令行黑框里，而是把它做成了一款**像微信一样顺手、打开就能加 AI 好友和拉群干活的桌面软件——Cosmic Bots v0.1.215**。今天，**macOS / Windows / Linux 三大桌面端安装包 + 全部 72 题原始跑分 JSON + 一键复现验证脚本**，一次性全部推上 GitHub！

---

## 一、为什么说这是一次「彻底掀桌子」的超大更新？

今天市面上所有的 AI 工具，几乎都在让你做一道很憋屈的选择题：
- 选极客向 CLI（像 Claude Code / Codex CLI）：确实能写代码，但一打开全是冰冷终端，普通朋友根本用不明白，而且每开一个新窗口，它照样把你昨天交代过的项目习惯忘得一干二净；
- 选消费级聊天框：界面看着友好，可一到真刀真枪写复杂工程、算几十张表格、或者拉几个不同角色协作干活，立刻露馅、失忆、胡言乱语。

**我们当时就拍了桌子：凭什么最强悍的 Agent 内核，不能长得像微信一样自然、像老朋友一样越用越懂你？**

于是有了今天的 **Cosmic Bots v0.1.215**：
- **像加微信好友一样养 AI 团队**：全栈架构师、深度调研官、增长内容官、语音随行助手……各自独立人设、独立模型、独立技能；
- **多 Agent 群聊真协作**：拉进一个群就能一起推进项目，不再自己当传话筒在五个网页间复制粘贴；
- **底层是会「自主进化」的硬核工程大脑**：不是写死一段长提示词，而是真的会从每次踩坑里提炼因果经验、越用越强；
- **个人知识库 × 主动长期记忆原生融合**：文件拖进来自动长成记忆，聊满一周它真的比你还记得自己的偏好和决定；
- **毫秒级实时语音通话 + 106 款真可执行插件 + 原生 1M–2M 绝不截断满血上下文**。

![Cosmic Bots v0.1.215 桌面实机主界面](../assets/ui-chat-desktop.png)

---

## 二、别听我们吹，直接看 72 题零重叠公开硬刚实测！

敢把话放出来，就得敢把最透明的证据摆在台面上。我们搭了完全隔离的评测沙箱，选了两组严格**零重叠**（`36 ∩ 36 = 0`，共 **72 道真实硬核工程题**）的跨语言基准集——覆盖 **BigCodeBench-Hard（真实多库 Python 工程）**、**Aider Polyglot（JavaScript / Python / Rust 多语言严格编译）** 和 **HumanEval+（极端边界隐藏单测）**。

每一道题都在干净临时目录里跑官方隐藏单测，严格 `PASS / FAIL`，**全量 17 份原始 `results.json` 今天直接开源在仓库里，任何人一行命令就能现场验算。**

![Cosmic Bots v0.1.215 多语言代码基准与毫秒级语音竞技场实测](../assets/cosmic-v215-benchmark-and-voice.png)

### 1. 主力零重叠硬刚赛道（`heldout_final_v4` · 36 题）

| 系统 | 底座模型与思考档位 | 总通过率 | BigCodeBench-Hard | Polyglot-JS | Polyglot-Rust | HumanEval+ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Cosmic Bots v0.1.215** | **`GPT-6.2-Sol（Ultra）`** | **`34/36`（`94.44%`）** | **10/12** | **6/6** | **6/6** | **12/12** |
| Antigravity | `Gemini 4 Neon` | `34/36`（`94.44%`） | 10/12 | 6/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-5.4` | `29/36`（`80.56%`） | 6/12 | 5/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-6.2-Sol（Ultra）` *（同一颗模型！）* | `28/36`（`77.78%`） | 5/12 | 5/6 | 6/6 | 12/12 |
| **Cosmic Bots v0.1.215** | `Claude Opus 5.5（Max）` | `27/36`（`75.00%`） | 8/12 | 5/6 | 4/6 | 10/12 |
| Claude Code | `Claude Opus 5.5` *（同一颗模型！）* | `24/36`（`66.67%`） | 7/12 | 4/6 | 2/6 | 11/12 |
| Cosmic Bots v0.1.205 | 进化前旧版基线 | `22/36`（`61.11%`） | 5/12 | 5/6 | 3/6 | 9/12 |

看到这组数字的时候，我们整个团队直接从椅子上跳起来了：
- **完全同一颗 `GPT-6.2-Sol Ultra`**：官方 **ChatGPT Codex CLI** 跑到 **`28/36`（`77.78%`）**，装进我们的自主进化框架后直接飙到 **`34/36`（`94.44%`）**——**纯靠框架进化能力硬生生拉出 `+16.66%`（多解 6 道高难工程题）**，Polyglot-JS、Polyglot-Rust、HumanEval+ 全部 **100% 满分通关**，BigCodeBench-Hard 直接从 `5/12` 翻倍到 **`10/12`**！
- **跨阵营正面对打**：甩开官方 **Claude Code**（`24/36`）整整 **`+27.77%`**，正面追平 **Antigravity**（`34/36`），四个分赛道一分不差！
- **就算换 `Claude Opus 5.5` 同底座对比**：Cosmic Bots（`27/36`）依然比官方 Claude Code（`24/36`）高出 **`+8.33%`**！

### 2. 不藏弱项：72 题全量跨集联合总分（`final_v4` + 全新未见 `reserve_v2`）

我们连另一套完全零重叠、从未见过的 36 题 `heldout_reserve_v2` 也一并公开，绝不挑分报喜：
- **Antigravity (`Gemini 4 Neon`)**：`63/72`（`87.50%`）
- **Cosmic Bots v0.1.215 (`GPT-6.2-Sol Ultra`)**：**`61/72`（`84.72%`）** —— 全量 72 题总榜稳压 **Claude Code（`59/72`）** 与官方 **Codex CLI（`55/72`，同模型高出 `+8.33%`）**！
- **Cosmic Bots v0.1.205（旧版）**：`52/72`（`72.22%`）

一行命令自己验真伪：
```bash
python3 benchmarks/summarize_results.py
```

---

## 三、核心黑科技拆解：「自主进化」到底是怎么让同一颗模型猛涨 +33.3% 的？

从旧版 `61.1%` 一路杀到 `94.4%`（整整 **`+33.3%`** 净增量），靠的不是堆几万字玄学 Prompt，而是我们把工程验证与持续进化做进了三层闭环：

![Cosmic Space 主动长期记忆实测与自主进化架构图](../assets/cosmic-memory-and-architecture.png)

### 1. `<25ms` 多语言确定性契约 AST 静态审计（零 Token 预拦杀）
模型每次写完代码想“交卷”之前，引擎先在 **25 毫秒内**用确定性语法树和契约规则扫描 Python / JS / TS / Rust：函数签名漂没漂？返回类型对不对？文件句柄和绘图资源关没关？过时 API 和极端空输入处理了没有？**不花一分额外 Token**，先把低级翻车拦在起跑线上——通过率直接从 `75.0%` 冲上 **`83.3%`**。

### 2. 独立跨模型隔离盲审（彻底消灭“自我催眠”）
单模型 Agent 最大的死穴叫“确认偏误”：自己刚写完一段带隐蔽 Bug 的逻辑，回头检查时顺着刚才的思维惯性读一遍，只会越看越觉得自己写得没毛病。Cosmic 在复杂工程任务交付前，会自动拉起一个**彻底隔离、上下文全空的独立评审模型**——它完全看不到作者的辩解过程，只看原始需求和最终代码专门挑刺，通过率一路轰到 **`91.7%`**。

### 3. 闭环贝叶斯因果自进化（真正越用越强）
每一次真实失败轨迹和成功修复，都会沉淀为结构化的工程策略条，并用**贝叶斯因果效用分**（命中后真正提升通过率的因果贡献 / 暴露次数）持续跟踪：
- 经实战证明能拉高成功率的规律，自动加权晋升；
- 失效、过时或制造干扰的规则，自动剪枝淘汰。

框架不再是上线那天就停止成长的静态代码，而是一套**会随实战不断自我进化的活体系统**——最终在主力基准集上把成绩推上 **`94.4%`（34/36）**！

### 4. 原生 1M–2M 绝不截断上下文 +「改变世界」真满血档位
我们把底层转发链路里所有偷偷降档、截断上下文的暗坑全清干净了：切到「改变世界」，`GPT-6.2-Sol` 就是真原生 `ultra`、`Claude Opus 5.5` 就是真原生 `max + 128K` 自适应思考，原生 1M–2M 上下文一字不裁。

---

## 四、知识库 × 主动长期记忆原生融合：用满一周，它比你还懂你

市面上绝大多数 AI 软件把“知识库”和“聊天”活生生拆成两回事：你丢进去的文档永远躺在角落吃灰，你聊过十遍的审美习惯和最新改过的方案，明天开个新窗口它又装不认识你。

**Cosmic Space 记忆空间，把个人知识库和 Agent 主动长期记忆原生做成了一套大脑：**
- **全格式文档丢进来自动建库 + DuckDB 零算术幻觉**：PDF、Word、PPT、Markdown、会议纪要，甚至复杂 Excel 表格（自动物化成 **DuckDB SQL 表格**，算账汇总 100% 精确不瞎编），自动按 6 大分区建库、自动长出**实时知识图谱**与本地向量索引，还能定时自动整理。
- **聊天时自动精准想起你正在干什么、喜欢什么**：在覆盖 6 大维度的 24 场景客观记忆评测中——
  - 旧版基线：`14/24`（`58.3%`）
  - 普通搜索型 RAG：`19/24`（`79.2%`）
  - **Cosmic 主动长期记忆 v2**：**`24/24`（`100.0%`）**！检索延迟中位数仅 **`1.41 ms`**（P95 `1.54 ms`）：哪怕你只说一句“按我平时习惯来”（**零关键词重叠**）也能 100% 想起；你把旧报价、旧框架、旧截止时间推翻修改后，**4/4 旧事实自动作废覆盖**；塞进 **50 篇大文档干扰压测** 照样不掉线；群聊与个人隐私严格按 **Scope ACL** 物理隔离。

![Cosmic Space 记忆空间与实时知识图谱](../assets/ui-cosmic-space.png)

---

## 五、毫秒级双模型语音通话 + 106 款真可执行插件 + 本地 Cosmic vLLM

- **终于像真人打电话一样的内置语音**：端侧常驻 Apple Silicon MLX 快嘴模型（`Qwen3-1.7B-4bit`），**`204 ms` P50 首字开口**（`255 ms` 首句成句），复杂任务后台无缝交接给前沿大模型；高频播报命中 **TTS LRU 缓存仅 `3 ms`**，端到端首音低至 **`293 ms`**（快于主流云端实时语音 API 公开区间）；云端流式合成首包 `803 ms`，国内/海外双节点 `120 ms` 自动容灾 **`100% HTTP 200`**，20 轮多语种语音实测路由 **`20/20`**、纯口语净化 **`20/20`**、口头逻辑 **`3/3`**。
- **106 款真实可执行插件**：全部真跑工具链（Git、终端、Docker、Playwright 浏览器、SQLite、Office、设计、内容分发等），叠加完整 **MCP**、**Skill 技能市场** 与本地 **Cosmic vLLM** 算力工作台，拒绝空壳提示词插件。

![Cosmic Bots 更多生态：插件、MCP 与 Skill 技能市场](../assets/ui-plugins-106.png)

![Cosmic vLLM 本地大模型推理工作台](../assets/ui-cosmic-vllm.png)

---

## 六、三大桌面系统安装包直接下（macOS · Windows · Linux）

今天首发**桌面端全三平台**，GitHub Release 附件与官网全球 / 国内双高速镜像全部就绪，装上就能直接体验：

| 平台 | 架构 / 格式 | 版本 | 体积 | GitHub Release 直下 | 官网全球直链 | 国内高速镜像 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **macOS** | Apple Silicon（`arm64.dmg`） | **`v0.1.215`** | 310.8 MB | [GitHub `.dmg`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.215-arm64.dmg) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-macos-arm64.dmg) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-macos-arm64.dmg) |
| **macOS** | Intel（`x64.dmg`） | **`v0.1.215`** | 325.1 MB | [GitHub `.dmg`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.215-x64.dmg) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-macos-x64.dmg) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-macos-x64.dmg) |
| **Windows** | 64 位安装包（`setup.exe`） | `v0.1.206` | 265.9 MB | [GitHub `.exe`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.206-windows-x64-setup.exe) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-windows-x64-setup.exe) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-windows-x64-setup.exe) |
| **Linux** | Debian / Ubuntu（`.deb`） | `v0.1.206` | 333.9 MB | [GitHub `.deb`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.206-linux-x64.deb) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.deb) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.deb) |
| **Linux** | 通用版（`.AppImage`） | `v0.1.189` | 311.0 MB | [GitHub `.AppImage`](https://github.com/mark-agi/cosmic-bots/releases/download/v0.1.215/Cosmic-Bots-0.1.189-linux-x64.AppImage) | [全球直链](https://cosmicagi.cn/downloads/cosmic-bots-linux-x64.AppImage) | [国内镜像](https://cosmicapi.cn/downloads/cosmic-bots-linux-x64.AppImage) |

- **GitHub 仓库（含 72 题全部原始 JSON 与复现脚本）**：`https://github.com/mark-agi/cosmic-bots`
- **官网下载页**：`https://cosmicagi.cn/software`

我们真的迫不及待想看到大家上手后的反馈！如果你也受够了用一次忘一次的塑料 AI、受够了写复杂工程时模型自己骗自己——**去 GitHub 点颗 Star，把安装包拉下来亲自试一遍**，有任何狠建议直接砸进 Issues，我们的进化引擎天天都在迭代！
