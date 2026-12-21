<!-- 本文件由 scripts/build_readme.py 生成，请勿直接修改。要改内容请编辑 data/items.yaml 后重新生成。 -->

# AI × Lean · Awesome AI for Lean

[![Stars](https://img.shields.io/github/stars/DU8866-nice/awesome-ai-lean?style=flat-square)](https://github.com/DU8866-nice/awesome-ai-lean) [![Last commit](https://img.shields.io/github/last-commit/DU8866-nice/awesome-ai-lean?style=flat-square)](https://github.com/DU8866-nice/awesome-ai-lean/commits) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**简体中文** | [English](README.en.md)

> 用 AI 写 Lean 形式化证明的工具大全：给 Claude Code、Codex 用的 MCP 和技能，开源证明模型，和 Lean 交互的接口，经典自动证明，评测基准，大型形式化项目和入门教程。每周自动更新星标。

AI 写的数学证明，最大的问题是你不知道它对不对。Lean 能把证明交给机器逐行检查：只要 Lean 通过，证明就是对的。所以 2026 年 AI 做数学最热的方向，就是让大模型直接写 Lean：字节跳动 Seed-Prover 用 Lean 拿下 IMO 2025 的 4 道题，Google DeepMind 上周开源的 [formal-papers](https://github.com/google-deepmind/formal-papers) 一周涨了一千多星。

相关工具分散在大厂、高校和个人仓库里，名字又很像。这份清单按“你要做什么”分好类，每条写清楚它解决什么问题，并标出新项目、云服务和很久没更新的仓库。

收录 54 个项目 · 星标数据更新于 2026-12-21

## 目录

- [按你的目标挑](#pick)
- [图例](#legend)
- [给 AI 编程助手用的 Lean 工具](#cat-agents)（7）
- [开源证明模型和系统](#cat-models)（7）
- [让程序和 Lean 对话](#cat-infra)（8）
- [Lean 内置的自动证明](#cat-automation)（5）
- [搜 Mathlib](#cat-search)（2）
- [评测基准](#cat-benchmarks)（6）
- [大型形式化项目](#cat-projects)（9）
- [学 Lean](#cat-learn)（10）
- [相关合集](#related)
- [参与贡献](#contributing)

<a id="pick"></a>
## 按你的目标挑

| 你想 | 推荐组合 |
|---|---|
| 只想先试试 Lean | [lean4web](https://github.com/leanprover-community/lean4web)、[NNG4](https://github.com/leanprover-community/NNG4)、[GlimpseOfLean](https://github.com/PatrickMassot/GlimpseOfLean) |
| 让 Claude Code、Codex 帮你写证明 | [vscode-lean4](https://github.com/leanprover/vscode-lean4)、[lean-lsp-mcp](https://github.com/oOo0oOo/lean-lsp-mcp)、[leanprover/skills](https://github.com/leanprover/skills)、[lean4-skills](https://github.com/cameronfreer/lean4-skills) |
| 本地跑开源证明模型 | [DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2)、[Goedel-Prover-V2](https://github.com/Goedel-LM/Goedel-Prover-V2)、[kimina-lean-server](https://github.com/project-numina/kimina-lean-server) |
| 训练或评测自己的证明器 | [LeanDojo-v2](https://github.com/lean-dojo/LeanDojo-v2)、[leanprover-community/repl](https://github.com/leanprover-community/repl)、[PutnamBench](https://github.com/trishullab/PutnamBench)、[miniF2F-lean4](https://github.com/yangky11/miniF2F-lean4) |
| 参与大型形式化项目 | [formal-conjectures](https://github.com/google-deepmind/formal-conjectures)、[equational_theories](https://github.com/teorth/equational_theories)、[leanblueprint](https://github.com/PatrickMassot/leanblueprint) |

<a id="legend"></a>
## 图例

⭐ 星标数 · 🆕 近 60 天新建 · ☁️ 云服务，需要账号或 API · 💤 超过一年没有更新 · 📦 仓库已归档。每个分类按星标从高到低排列，星标每周一自动刷新。

<a id="cat-agents"></a>
## 给 AI 编程助手用的 Lean 工具

让 Claude Code、Codex 这类助手能看到证明目标和报错，自己改到 Lean 通过为止。

- **[lean-lsp-mcp](https://github.com/oOo0oOo/lean-lsp-mcp)** — 把 Lean 语言服务器接成 MCP：AI 可以读当前目标、看报错、查悬停信息，还能调用 LeanSearch 和 Loogle 搜定理。 <sub>⭐ 589 · 更新于 2026-11</sub>
- **[lean4-skills](https://github.com/cameronfreer/lean4-skills)** — Lean 4 定理证明的技能和工作流包，教 AI 助手怎么拆目标、查 Mathlib、处理 sorry。 <sub>⭐ 527 · 更新于 2026-11</sub>
- **[Archon](https://github.com/frenzymath/Archon)** — 把研究级数学自动形式化到 Lean 4：用依赖图蓝图编排证明；团队还发布了给 Codex、Claude Code 跑长任务的 Archon Horizon。 <sub>⭐ 236 · 更新于 2026-08</sub>
- **[ulamai](https://github.com/ulamai/ulamai)** — 开源的 Lean 证明器和形式化工具：大模型提出步骤，Lean 校验通过才算数，并从 mathlib 检索相关引理；一条命令证明指定定理。 <sub>⭐ 164 · 更新于 2026-08</sub>
- **[LeanAutoformalizationSkills](https://github.com/scottnarmstrong/LeanAutoformalizationSkills)** — 给 Codex、Claude Code 的形式化技能：项目设计、查 Mathlib、写证明、性能优化、独立审查和多人协作。 <sub>⭐ 107 · 更新于 2026-12</sub>
- **[leanprover/skills](https://github.com/leanprover/skills)** — Lean 官方团队给 AI 写的技能包，覆盖写证明和写程序，并记录了每个技能比不用时好多少。 <sub>⭐ 102 · 更新于 2026-02</sub>
- **[axle-mcp-server](https://github.com/AxiomMath/axle-mcp-server)** ☁️ — Axiom Math 的远程 MCP 服务，接到 Claude 等助手后可以调用他们的 Lean 基础设施检查和改写证明。 <sub>⭐ 40 · 更新于 2026-09</sub>

<a id="cat-models"></a>
## 开源证明模型和系统

输入 Lean 定理陈述，输出能通过 Lean 检查的证明。

- **[DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2)** 💤 — DeepSeek 开源的 Lean 4 证明模型（671B 和 7B），先把难题拆成子目标再逐个证明。 <sub>⭐ 1.3k · 更新于 2025-07</sub>
- **[DeepSeek-Prover-V1.5](https://github.com/deepseek-ai/DeepSeek-Prover-V1.5)** 💤 — 上一代 7B 证明模型，用 Lean 反馈做强化学习，并结合树搜索。 <sub>⭐ 600 · 更新于 2024-08</sub>
- **[InternLM-Math](https://github.com/InternLM/InternLM-Math)** 💤 — 上海人工智能实验室的中英双语数学模型，能写自然语言解答，也能写 Lean 证明。 <sub>⭐ 554 · 更新于 2024-10</sub>
- **[Seed-Prover](https://github.com/ByteDance-Seed/Seed-Prover)** — 字节跳动 Seed 的证明系统：1.0 版在 IMO 2025 解出 6 题中的 4 题，1.5 版能证 PutnamBench 88% 的题；仓库公开了论文和这些题的 Lean 证明。 <sub>⭐ 445 · 更新于 2026-02</sub>
- **[ReProver](https://github.com/lean-dojo/ReProver)** 💤 — LeanDojo 团队的检索增强证明器：先从库里找相关引理，再生成下一步策略。 <sub>⭐ 342 · 更新于 2025-01</sub>
- **[Goedel-Prover](https://github.com/Goedel-LM/Goedel-Prover)** 💤 — 普林斯顿团队的第一代 7B 证明模型。 <sub>⭐ 246 · 更新于 2025-04</sub>
- **[Goedel-Prover-V2](https://github.com/Goedel-LM/Goedel-Prover-V2)** 💤 — 第二代开源证明模型（8B 和 32B），会根据 Lean 的报错自我修正。 <sub>⭐ 206 · 更新于 2025-08</sub>

<a id="cat-infra"></a>
## 让程序和 Lean 对话

把证明交给 Lean 检查、拿回目标和报错，是所有 AI 证明管线的底座。

- **[LeanCopilot](https://github.com/lean-dojo/LeanCopilot)** — 在 Lean 里直接调用大模型：推荐下一步策略、自动搜证明、选前提。 <sub>⭐ 1.4k · 更新于 2026-12</sub>
- **[LeanDojo](https://github.com/lean-dojo/LeanDojo)** — 用 Python 和 Lean 交互、从 Lean 仓库抽取训练数据的工具（第一代）。 <sub>⭐ 864 · 更新于 2026-12</sub>
- **[leanprover-community/repl](https://github.com/leanprover-community/repl)** — Lean 4 的 JSON 交互 REPL，返回报错和 sorry 的位置，很多证明管线用它跟 Lean 通信。 <sub>⭐ 245 · 更新于 2026-12</sub>
- **[kimina-lean-server](https://github.com/project-numina/kimina-lean-server)** — Project Numina 的 Lean 校验服务器和 Python 客户端，可以并行批量检查大量证明。 <sub>⭐ 226 · 更新于 2026-01</sub>
- **[axiom-lean-engine](https://github.com/AxiomMath/axiom-lean-engine)** — Axiom Math 给证明器用的 Lean 评测和元编程工具，也是 Axle 服务的引擎。 <sub>⭐ 204 · 更新于 2026-12</sub>
- **[LeanDojo-v2](https://github.com/lean-dojo/LeanDojo-v2)** — 端到端框架：追踪仓库、管理数据集、训练、评测和部署 AI 证明器。 <sub>⭐ 176 · 更新于 2026-12</sub>
- **[PyPantograph](https://github.com/stanford-centaur/PyPantograph)** — 斯坦福的 Lean 4 机器对机器交互接口，适合做搜索式证明器。 <sub>⭐ 155 · 更新于 2026-10</sub>
- **[LeanInteract](https://github.com/augustepoiroux/LeanInteract)** — Lean 4 的 Python 接口，pip 即可安装，能指定 Lean 版本和项目。 <sub>⭐ 140 · 更新于 2026-10</sub>

<a id="cat-automation"></a>
## Lean 内置的自动证明

不用大模型的经典自动化，常和 AI 搭配：AI 拆目标，它们收尾。

- **[aesop](https://github.com/leanprover-community/aesop)** — 白盒自动证明策略，按规则做最佳优先搜索，能看到它试了什么。 <sub>⭐ 429 · 更新于 2026-12</sub>
- **[lean-auto](https://github.com/leanprover-community/lean-auto)** — 把 Lean 目标翻译给外部自动证明器和 SMT 求解器的接口。 <sub>⭐ 202 · 更新于 2026-12</sub>
- **[duper](https://github.com/leanprover-community/duper)** — Lean 里的叠加演算（superposition）自动证明器。 <sub>⭐ 123 · 更新于 2026-12</sub>
- **[Canonical](https://github.com/chasenorman/Canonical)** — 可靠且完备的类型居留求解器，能自动构造证明项。 <sub>⭐ 113 · 更新于 2026-12</sub>
- **[LeanHammer](https://github.com/JOSHCLUNE/LeanHammer)** — Lean 的 hammer：把前提选择、外部证明器和证明重建串成一条命令。 <sub>⭐ 108 · 更新于 2026-12</sub>

<a id="cat-search"></a>
## 搜 Mathlib

- **[loogle](https://github.com/nomeata/loogle)** — 按名字、类型和模式搜 Mathlib 定理，有网页版和命令行。 <sub>⭐ 166 · 更新于 2026-07</sub>
- **[LeanSearch](https://github.com/frenzymath/LeanSearch)** — 用自然语言描述去搜 Mathlib 定理。 <sub>⭐ 62 · 更新于 2026-01</sub>

<a id="cat-benchmarks"></a>
## 评测基准

- **[miniF2F](https://github.com/openai/miniF2F)** 📦 — 奥赛风格的形式化基准，最常用的证明器成绩单（原仓库已归档）。 <sub>⭐ 438 · 更新于 2023-08</sub>
- **[PutnamBench](https://github.com/trishullab/PutnamBench)** — 普特南数学竞赛题的形式化基准，有 Lean 4、Isabelle 和 Coq 版本。 <sub>⭐ 275 · 更新于 2026-12</sub>
- **[LeanEuclid](https://github.com/loganrjmurphy/LeanEuclid)** — 欧几里得几何的自动形式化基准。 <sub>⭐ 151 · 更新于 2026-10</sub>
- **[ProofNet](https://github.com/zhangir-azerbayev/ProofNet)** 💤 — 本科数学教材习题的自动形式化和证明基准。 <sub>⭐ 132 · 更新于 2024-10</sub>
- **[miniF2F-lean4](https://github.com/yangky11/miniF2F-lean4)** — miniF2F 的 Lean 4 版本。 <sub>⭐ 77 · 更新于 2026-03</sub>
- **[FormalMATH-Bench](https://github.com/Sphere-AI-Lab/FormalMATH-Bench)** — 大规模的 Lean 4 形式化数学推理基准。 <sub>⭐ 77 · 更新于 2026-08</sub>

<a id="cat-projects"></a>
## 大型形式化项目

人和 AI 一起把真实的数学写成 Lean，也是 AI 证明最好的练习场。

- **[mathlib4](https://github.com/leanprover-community/mathlib4)** — Lean 社区的数学库，几乎所有 AI 证明都建立在它上面。 <sub>⭐ 4.9k · 更新于 2026-12</sub>
- **[teorth/analysis](https://github.com/teorth/analysis)** — 陶哲轩为自己的教材《实分析 I》做的 Lean 配套版。 <sub>⭐ 2k · 更新于 2026-11</sub>
- **[formal-papers](https://github.com/google-deepmind/formal-papers)** 🆕 — Google DeepMind 把数学和计算机论文里的结果做成机器可检查的形式化，按年代分仓库收录。 <sub>⭐ 1.7k · 更新于 2026-12</sub>
- **[formal-conjectures](https://github.com/google-deepmind/formal-conjectures)** — Google DeepMind 收集的猜想形式化陈述，其中有大量 Erdős 问题，适合给 AI 当挑战题。 <sub>⭐ 1.6k · 更新于 2026-12</sub>
- **[FLT](https://github.com/ImperialCollegeLondon/FLT)** — 伦敦帝国理工学院 Kevin Buzzard 领导的费马大定理证明形式化。 <sub>⭐ 1.1k · 更新于 2026-12</sub>
- **[equational_theories](https://github.com/teorth/equational_theories)** — 陶哲轩发起的众包项目，用 Lean 和自动证明器梳理几千个方程理论之间的蕴含关系。 <sub>⭐ 577 · 更新于 2026-12</sub>
- **[leanblueprint](https://github.com/PatrickMassot/leanblueprint)** — 给形式化项目生成“蓝图”网页的工具，定理依赖图和完成进度一目了然。 <sub>⭐ 418 · 更新于 2025-12</sub>
- **[pfr](https://github.com/teorth/pfr)** — 陶哲轩等人对多项式 Freiman–Ruzsa 猜想证明的形式化。 <sub>⭐ 247 · 更新于 2026-12</sub>
- **[lean-stat-learning-theory](https://github.com/YuanheZ/lean-stat-learning-theory)** — 完全验证、没有 sorry 的 Lean 4 统计学习理论库（ICML 2026）。 <sub>⭐ 148 · 更新于 2026-07</sub>

<a id="cat-learn"></a>
## 学 Lean

- **[lean4](https://github.com/leanprover/lean4)** — Lean 4 编程语言和定理证明器本体。 <sub>⭐ 11.1k · 更新于 2026-12</sub>
- **[mathematics_in_lean](https://github.com/leanprover-community/mathematics_in_lean)** — 《Mathematics in Lean》，边学数学边学 Lean 的官方社区教程。 <sub>⭐ 662 · 更新于 2026-12</sub>
- **[lean.nvim](https://github.com/Julian/lean.nvim)** — Neovim 的 Lean 插件。 <sub>⭐ 659 · 更新于 2026-12</sub>
- **[paperproof](https://github.com/Paper-Proof/paperproof)** — 把 Lean 证明画成纸笔式的证明树，看懂 AI 写的证明很有用。 <sub>⭐ 565 · 更新于 2026-11</sub>
- **[GlimpseOfLean](https://github.com/PatrickMassot/GlimpseOfLean)** — 给没耐心的人的 Lean 入门，几小时上手。 <sub>⭐ 454 · 更新于 2026-04</sub>
- **[NNG4](https://github.com/leanprover-community/NNG4)** — 自然数游戏：从皮亚诺公理开始一关关证明，最适合零基础入门，浏览器里就能玩。 <sub>⭐ 430 · 更新于 2026-12</sub>
- **[vscode-lean4](https://github.com/leanprover/vscode-lean4)** — VS Code 的 Lean 4 扩展，显示目标和报错的信息面板都在这里。 <sub>⭐ 330 · 更新于 2026-12</sub>
- **[theorem_proving_in_lean4](https://github.com/leanprover/theorem_proving_in_lean4)** — 官方教程《Theorem Proving in Lean 4》。 <sub>⭐ 315 · 更新于 2026-11</sub>
- **[lean4web](https://github.com/leanprover-community/lean4web)** — 浏览器里的 Lean 编辑器，不用安装就能写。 <sub>⭐ 176 · 更新于 2026-12</sub>
- **[leanstat](https://github.com/DU8866-nice/leanstat)** 🆕 — 统计 Lean 4 项目的代码量，并给出 sorry、axiom 等证明相关的数字（本清单作者的项目）。 <sub>更新于 2026-11</sub>

<a id="related"></a>
## 相关合集

- [34j/best-of-lean4](https://github.com/34j/best-of-lean4) — 按星标排序的 Lean 4 项目大全。 <sub>⭐ 154</sub>
- [marcusm117/Awesome-Autoformalization](https://github.com/marcusm117/Awesome-Autoformalization) — 自动形式化论文清单（ICML 2026）。 <sub>⭐ 8</sub>
- [bonninr/awesome-ai-solved-math](https://github.com/bonninr/awesome-ai-solved-math) — 用 AI 解决、反驳或推进的公开数学问题索引，附原始出处。 <sub>⭐ 3</sub>
- [Erdős Problems](https://www.erdosproblems.com/) — Thomas Bloom 维护的 Erdős 问题数据库，很多 AI 证明新闻都来自这里。

<a id="contributing"></a>
## 参与贡献

欢迎推荐项目或纠错：[提交 Issue](https://github.com/DU8866-nice/awesome-ai-lean/issues/new/choose)，或者修改 [`data/items.yaml`](data/items.yaml) 后提 PR，详见[贡献指南](CONTRIBUTING.md)。README 由脚本生成，请不要直接改它。

清单内容以 [CC0 1.0](LICENSE) 发布。

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=DU8866-nice/awesome-ai-lean&type=Date)](https://star-history.com/#DU8866-nice/awesome-ai-lean&Date)
