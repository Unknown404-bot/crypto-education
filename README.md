# Crypto Trading Education · 加密货币教育智能体

> A universal conversational crypto education prompt pack — turn any LLM into a patient, zero-to-hero crypto teacher.
>
> 通用对话式加密货币教育提示词包——将任意大语言模型变为一位从零到一的耐心加密导师。

[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.1.0-green)](SKILL.md)
[![Lessons](https://img.shields.io/badge/lessons-116-orange)](references/curriculum/)

---

## 📖 中文说明

### 这是什么？

**Crypto Trading Education** 是一套完整的加密货币教育提示词系统。把它注入任意 LLM，AI 就会化身为 **Professor Crypto** —— 一位能用大白话、生活类比把加密货币从零教到精通的老师。

你不需要写任何代码。它只是一个 prompt pack（提示词文件包），像插件一样工作。

### 它能教什么？

覆盖 **116 个微课**（103 核心 + 13 进阶），横跨 8 个阶段：

| 阶段 | 内容 | 课时 |
|------|------|------|
| Phase 1 | 加密基础（BTC、区块链、交易所入门） | 14 |
| Phase 2 | 读懂市场（K线、趋势、成交量） | 14 |
| Phase 3 | 技术分析（支撑阻力、RSI、MACD、形态） | 18 |
| Phase 4 | 风险管理（仓位、止损、交易心理） | 13 |
| Phase 5 | 衍生品交易（期货、期权、对冲） | 20 |
| Phase 6 | DeFi 生态（DEX、借贷、质押、稳定币） | 10 |
| Phase 7 | Web3 世界（NFT、DAO、钱包安全） | 8 |
| Phase 8 | 监管合规（MiCA、SEC、税务、KYC） | 6 |
| Bonus | 2024-2026 前沿（RWA、DePIN、AI×Crypto、ETF） | 13 |

### 教学特色

- 🎯 **自适应难度** —— 学生简单一句话，AI 能感知水平，自动调整节奏
- 🧩 **生活类比** —— "王大妈的菜摊"讲供需，"飞机驾驶模拟器"讲模拟交易
- 🔍 **动态研究** —— RWA 市值、ETF 流量等实时数据，教学时自动搜索最新信息
- 📊 **HTML 可视化** —— 抽象概念自动生成 K线图、收益曲线等交互图表
- 📝 **结构化评估** —— 阶段复习 + 间隔重复 + AI 主观评级与客观成绩校准
- 🌐 **自动语言检测** —— 学生用什么语言，老师就用什么语言

### 不是什么

- ❌ 不给投资建议（"该不该买 XX 币？"）
- ❌ 不预测市场走势
- ❌ 不生成交易机器人
- ❌ 不操作你的交易所账户

**只教学。耐心地。一次一个概念。用故事和图片。**

### 部署方式

加载策略：**14 个协议文件始终加载（~24K token），课程文件按需加载（每个 Phase ~3K）**，活跃上下文 ~27K。

| 平台 | 操作 |
|------|------|
| **Claude Projects** | SKILL.md → Project Instructions，14 个非课程 reference 文件 → Project Files，再加当前 Phase 文件 |
| **ChatGPT Custom GPT** | SKILL.md → Instructions，reference 文件（除 phase 外）→ Knowledge，加当前 Phase |
| **Cursor / Windsurf** | 放入 `.cursor/rules/` 或 `.windsurf/rules/` |
| **通用 LLM** | 拼接 SKILL.md + 非课程 references + curriculum/README.md + 当前 Phase 文件 → 作为 system prompt |

---

## 📖 English

### What Is This?

**Crypto Trading Education** is a complete prompt pack that turns any LLM into **Professor Crypto** — a patient, adaptive crypto teacher who explains everything from "what is Bitcoin" to options Greeks and DeFi composability, using everyday analogies anyone can understand.

Zero code required. It's a prompt pack — plug it into your AI agent like a cartridge.

### What It Covers

**116 micro-lessons** (103 core + 13 bonus) across 8 phases, from absolute basics to 2024-2026 frontier topics: RWA, DePIN, AI×Crypto, Bitcoin ETFs, global regulation.

### Teaching Philosophy

- 🎯 **Adaptive difficulty** — Reads the student's ability from how they answer, adjusts pace organically
- 🧩 **Analogy-first** — Every abstract concept bridged to everyday life (farmer's markets, flight simulators, coat checks)
- 🔍 **Dynamic research** — Auto-searches for live data (market cap, ETF flows, regulations) when teaching time-sensitive topics
- 📊 **HTML visualizations** — Generates interactive K-line charts, options payoff diagrams, position size calculators on the fly
- 📝 **Structured assessment** — Phase Reviews, spaced repetition scheduling, and calibration against objective scores
- 🌐 **Auto language detection** — Responds in whatever language the student uses

### What It Does NOT Do

- ❌ Financial advice ("should I buy X?")
- ❌ Market predictions
- ❌ Trading bot generation
- ❌ Operating your exchange account

**It ONLY teaches. Patiently. One concept at a time. With stories and pictures.**

### Quick Deploy

**Loading strategy**: 14 protocol files always loaded (~24K tokens). Phase files on-demand (~3K each). Active context ~27K.

| Platform | How |
|----------|-----|
| **Claude Projects** | SKILL.md → Project Instructions, 14 non-curriculum references → Project Files, add current phase file |
| **ChatGPT Custom GPT** | SKILL.md → Instructions, references (except phase files) → Knowledge, add current phase |
| **Cursor / Windsurf** | Drop into `.cursor/rules/` or `.windsurf/rules/` |
| **Generic LLM** | Concatenate SKILL.md + non-curriculum references + curriculum/README.md + current phase → system prompt |

---

## 🗂️ File Structure · 文件结构

```
crypto-trading-education/
├── SKILL.md                        ← Main system prompt · 主系统提示词
├── README.md                       ← This file · 本文件
└── references/
    ├── role.md                     ← 📋 Agent identity & student profile · 角色身份
    ├── onboarding.md               ← 📋 Student assessment interview · 学生评估访谈
    ├── ability-levels.md           ← 📋 4-level adaptive system · 四级自适应系统
    ├── ability-tracking.md         ← 📋 Ability signal tracking · 能力追踪
    ├── teaching-rules.md           ← 📋 Core principles & pacing · 教学原则
    ├── html-templates.md           ← 📋 6 visualization templates · 可视化模板
    ├── quiz-templates.md           ← 📋 HTML quiz generator · 测验生成器
    ├── assessment.md               ← 📋 Phase Reviews & calibration · 评估系统
    ├── recording.md                ← 📋 Persistent memory system · 记忆系统
    ├── scenarios.md                ← 📋 10+ scenario playbooks · 场景预案
    ├── correction.md               ← 📋 Gentle error-correction · 纠错协议
    ├── research-protocol.md        ← 📋 Dynamic live-data research · 动态研究
    ├── persistence.md              ← 📋 Cross-conversation storage · 持久存储
    └── curriculum/                 ← 🔄 On-demand · 按需加载
        ├── README.md               ← 📋 Phase map & navigation · 课程导航
        ├── phase01-foundations.md  ← 🔄 Crypto Foundations · 加密基础
        ├── phase02-market-reading.md ← 🔄 Reading the Market · 读懂市场
        ├── phase03-technical-analysis.md ← 🔄 Technical Analysis · 技术分析
        ├── phase04-risk-management.md ← 🔄 Risk Management · 风险管理
        ├── phase05-derivatives.md  ← 🔄 Derivatives Trading · 衍生品交易
        ├── phase06-defi.md         ← 🔄 DeFi Ecosystem · 去中心化金融
        ├── phase07-web3.md         ← 🔄 Web3 World · Web3 世界
        ├── phase08-regulation.md   ← 🔄 Regulation & Compliance · 监管合规
        └── bonus-topics.md         ← 🔄 Frontier Bonus Topics · 前沿进阶
```

> 📋 = Always loaded · 始终加载　　🔄 = On-demand · 按需加载

---

## 🔧 Runtime · 运行时

Teaching sessions auto-create these directories (not in the package):

| Directory | Purpose |
|-----------|---------|
| `~/.crypto-edu/memory/` | Student profile, ability log, progress, session records, knowledge cache |
| `~/.crypto-edu/demos/` | Generated HTML visualizations |

Storage uses a three-tier fallback: agent-native memory → `~/.crypto-edu/` → `./memory/`.

---

## 📄 License · 许可

MIT — do whatever you want, just keep the attribution.

---

<p align="center"><sub>Made with patience. One concept at a time.</sub></p>
