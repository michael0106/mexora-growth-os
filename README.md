# MEXORA

**The AI-native financial customer growth OS.**
Turn one business goal into a growth plan that can be approved, executed, measured and rolled back.

![HTML](https://img.shields.io/badge/HTML-single--file-e34f26?logo=html5&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![PRs](https://img.shields.io/badge/PRs-welcome-ff69b4)

![MEXORA product site — English](docs/preview-en.png)

**[Live site](https://michael0106.github.io/mexora-growth-os/)** · [Architecture](#architecture) · [Modules](#functional-modules) · [Roadmap](#roadmap) · [中文](#中文)

---

## Why MEXORA

Financial growth teams do not lack channels. They lack a system that can decide what to do next, prove it worked, and stay inside regulatory boundaries.

- **Campaign tools optimize opens, not revenue.** Reports show clicks, but nobody can tell whether the campaign caused the deposit or simply reached people who would have converted anyway.
- **Customer truth is split across systems.** CRM, trading platform, KYC vendor, IB tree, subscription list and call center each hold a different version of the same person.
- **AI is either a copywriter or a liability.** Teams can generate text, but cannot let a model touch budgets, KYC cases or outbound calls without a defensible audit trail.

MEXORA works the other way round: **goal and constraints in, governable plan out.**

## Product runtime · v0.10.4

This repository is the public product narrative. The working product is the separate **[mexora-core](https://github.com/michael0106/mexora-core)** runtime: NestJS + PostgreSQL + a zero-build SPA, currently at **v0.10.4** (2026-12-10).

v0.10.4 separates growth plans from journeys. A plan is an editable blueprint for audience, actions, message copy, template and send window; it never sends and is not approved on its own. A journey is the versioned execution generated from a plan, and only an approved version can run. Recommendations are deduplicated by stage, detail pages now show live audience, message copy, send rules and version history, and the poster page has a visible back-to-acquisition button. The site section **[Product runtime](#runtime)** shows real screens, not mockups.

![MEXORA v0.10.4 growth plan detail: blueprint, audience and message timeline](docs/v0.10.4-runtime-en.png)

## How it works

```
Goal + constraints + permissions
              │
              ▼
   Goal compiler ──► segments · actions · channels · sales tasks
                     budget · experiments · monitoring
              │
              ▼
   Simulation & approval ──► audience · conflicts · compliance
                             cost · expected path · rollback
              │
              ▼
   Execution ──► deterministic · idempotent · reversible
              │
              ▼
   Incremental measurement ──► learn ──► next plan
```

Every proposed action is explainable, bounded by policy, and reproducible after the fact.

## Core capabilities

| # | Capability | What it changes |
|---|---|---|
| 01 | **Goal-driven growth agent** | A stated objective becomes segments, actions, channels, sales tasks, experiments and budget — not just copy. |
| 02 | **Customer state graph** | One customer across accounts, subscriptions, IB relationships, policies, household, devices, consent and history. |
| 03 | **Unified NBA / NBC** | Marketing, sales and service arbitrate one next-best-action — including "do not contact". |
| 04 | **Journey compiler & simulation** | See audience, conflicts, channel preview, compliance issues, cost and rollback before launch. |
| 05 | **Incrementality & budget optimization** | Optimize incremental FTD, renewal, net revenue or profit, not open rate. |
| 06 | **Evidence-bound Newsroom** | Every subscriber gets different stories, each fact traceable to its source. |
| 07 | **Global messaging & voice control plane** | One conversation across email, push, in-app, SMS, WhatsApp and human or AI calls. |
| 08 | **Financial-grade autonomy & evidence** | Managers define what is automatic, what needs approval, what is forbidden — and replay the reasoning. |
| 09 | **Open action ecosystem** | Keep your CRM, KYC, trading platform, attribution and messaging vendors; add governed actions. |

## Architecture

```
Experience         AI command center · SaaS UI · sales & compliance workbenches
Agent control      Planner · Agent registry · Orchestrator · Human approval
Decisioning        Rules · ML scoring · LLM · Uplift · Bandit · Constraint optimizer
State & knowledge  Event stream · Identity resolution · Customer state graph
                   Consent · Feature store · Evidence store
Business execution Journeys · CRM · Sales tasks · Budget · Subscriptions · Experiments
Connectors         Email / Push / SMS / WhatsApp / Voice · MT4 / MT5 / cTrader
                   KYC / PSP · Attribution · Core banking & policy systems
Trust & ops        RBAC / ABAC · Data residency · Audit trail · Model gateway
                   Observability · Cost control · Rollback
```

Autonomy is graded, not binary:

| Level | Behaviour |
|---|---|
| **L0** | Read-only answers and analysis |
| **L1** | Drafts and recommendations, human decides |
| **L2** | Executes after approval |
| **L3** | Autonomous inside a pre-approved boundary |
| **L4** | Closed-loop autonomy in validated scenarios, with stop conditions |

## Functional modules

| Module | Scope |
|---|---|
| **CRM & marketing suite** | Unified customer records, enterprise data, sales and service collaboration, real-time next best action, permissions and governance. |
| **Engagement & cross-channel** | Real-time events, per-person channel, timing and content decisions, journey orchestration, conversational engagement. |
| **Email & newsletter** | Low-barrier automation, subscriber growth and monetization, content selected by individual interest. |
| **FX / CFD CRM** | MT4 / MT5 / cTrader connectivity, Trader's Room, KYC and payments, multi-tier IB rebates, sales calling, multi-brand operations. |
| **Banking & insurance** | Industry object models, service flows, controlled execution, cooperation with core systems. |
| **Measurement & contact center** | Cross-platform attribution and deep links, global messaging and voice APIs, inbound and outbound calling, AI voice. |

## Who it is for

**Industries** — FX and CFD brokers · insurers · banks and wealth managers · fintech growth teams.

**Roles** — growth and marketing leads · CRM and lifecycle managers · sales operations · compliance and risk · product and platform engineering.

## How it differs

| Dimension | Typical stack | MEXORA |
|---|---|---|
| Entry point | Build a campaign in a UI | State a goal, get a compiled plan |
| Customer model | Contact record plus events | Time-aware state graph with consent and relationships |
| Optimization target | Opens, clicks, conversions | Incremental revenue under constraints |
| AI boundary | Generate content | Act inside policy, with evidence and rollback |
| Vendor posture | Replace your stack | Connect what you already run |

## What is in this repository

This repository is the **public product site**, not the platform runtime.

- One self-contained `index.html`: markup, styles and interactions in a single file.
- Interactive prototypes: goal compiler, capability filters, customer state graph, industry and architecture explorers, autonomy levels, FAQ, demo-request flow.
- No backend, no tracking, no customer data. The demo form only builds a summary in your browser.

```
.
├── index.html    # the whole site
├── README.md
├── LICENSE
└── docs/
    ├── preview-en.png         # English product preview
    ├── preview-zh.png         # 中文产品预览
    ├── v0.10.4-runtime-en.png # v0.10.4 runtime, English
    └── v0.10.4-runtime-zh.png # v0.10.4 runtime, 中文
```

## Quick start

```bash
git clone https://github.com/michael0106/mexora-growth-os.git
cd mexora-growth-os
open index.html          # or: python3 -m http.server 8080
```

No install, no build, no dependencies. Opens on any modern browser, desktop or mobile.

## Roadmap

| Horizon | Focus |
|---|---|
| **Now** | Product site, design system, interaction prototypes, and the v0.9 runtime (12 locales, acquisition tools, owner cockpit, onboarding) |
| **Next** | Publish the customer state graph schema and journey compiler spec; MCP tool manifests so agents such as Claude, Codex, Doubao, Qwen and Cherry Studio can call governed actions |
| **Later** | Reference connectors for trading platforms, KYC and messaging; policy-as-code examples; simulation fixtures |

## Contributing

Feedback, corrections and pull requests are welcome — copy, design, accessibility and translation especially.

- Open an issue for a factual correction or a capability you think is missing.
- Keep claims verifiable; no invented benchmarks, customers or partnerships.
- For larger changes, open an issue first so we can agree on direction.

## License

MIT. See [LICENSE](LICENSE).

MEXORA is a registered trademark.

---

## 中文

**AI 原生的金融客户增长操作系统。**
把一句业务目标，编译成可审批、可执行、可监测、可回滚的增长计划。

**[在线网站](https://michael0106.github.io/mexora-growth-os/)** · [技术架构](#技术架构) · [功能板块](#功能板块) · [路线图](#路线图)

![MEXORA 官网首屏](docs/preview-zh.png)

### 为什么需要 MEXORA

金融增长团队不缺渠道，缺的是一个能判断下一步做什么、能证明动作有效、又不越过监管边界的系统。

- **营销工具优化的是打开率，不是收入。** 报表能看到点击，却说不清这笔入金是活动带来的，还是本来就会转化的人。
- **客户事实散落在各个系统。** CRM、交易平台、KYC 供应商、IB 层级、订阅列表、呼叫中心，各自保存着同一个人的不同版本。
- **AI 要么只能写文案，要么不敢放权。** 团队能生成内容，却无法让模型在缺乏可辩护审计链的情况下触碰预算、KYC 补件或外呼。

MEXORA 反过来做：**输入目标与约束，输出可治理的计划。**

### 产品运行版 · v0.10.4

本仓库是公开的产品叙事站点，实际运行的产品在独立的 **[mexora-core](https://github.com/michael0106/mexora-core)**：NestJS + PostgreSQL + 零构建 SPA，当前版本 **v0.10.4**（2026-12-10）。

v0.10.4 把增长计划与旅程彻底分开：计划是可编辑蓝图，定义受众、动作、消息、模板与发送窗口，不发送、不单独审批；旅程是从计划生成的版本化执行，只有审批通过的版本才能运行。推荐草案按阶段去重，详情页补齐实时受众、消息正文、发送规则与版本历史，营销海报页也换上了明显的返回获客按钮。官网的 **[产品实机](#runtime)** 区块展示真实界面，不是效果图。

![MEXORA v0.10.4 增长计划详情：蓝图、受众与消息时间线](docs/v0.10.4-runtime-zh.png)

### 工作方式

```
目标 + 约束 + 权限
        │
        ▼
   目标编译器 ──► 分群 · 动作 · 渠道 · 销售任务 · 预算 · 实验 · 监测
        │
        ▼
   仿真与审批 ──► 受众 · 冲突 · 合规 · 成本 · 预期路径 · 回滚方案
        │
        ▼
   执行 ──► 确定性 · 幂等 · 可回滚
        │
        ▼
   增量测量 ──► 学习 ──► 下一个计划
```

系统提出的每个动作都可解释、受策略约束，并且在事后可以完整重现。

### 核心能力

| # | 能力 | 改变了什么 |
|---|---|---|
| 01 | **目标驱动增长智能体** | 一句目标变成分群、动作、渠道、销售任务、实验与预算，而不只是一段文案。 |
| 02 | **客户状态图谱** | 同一客户跨账户、订阅、IB 关系、保单、家庭、设备、同意与历史，而非一张联系人表。 |
| 03 | **统一 NBA / NBC** | 营销、销售、服务共同仲裁同一个下一最佳行动，包括明确“不打扰”。 |
| 04 | **旅程编译器与仿真** | 上线前就能看到受众、冲突、渠道预览、合规问题、成本与回滚方案。 |
| 05 | **增量与预算优化** | 优化增量 FTD、续保、净收入或利润，而不是打开率。 |
| 06 | **证据绑定的个性化 Newsroom** | 每位订阅者收到不同内容，每个事实都能回到原始来源。 |
| 07 | **全球消息与语音控制面** | 同一段对话在邮件、Push、应用内、短信、WhatsApp 与人工/AI 电话之间延续。 |
| 08 | **金融级自治与证据治理** | 管理者规定哪些自动、哪些审批、哪些禁止，并可随时重现 AI 当时的依据。 |
| 09 | **开放的动作生态** | 保留现有 CRM、KYC、交易平台、归因与通信商，在其之上增加受控动作。 |

### 技术架构

```
体验层        AI 指挥中心 · 标准 SaaS · 销售与合规工作台
智能体控制层   规划器 · 智能体注册表 · 编排器 · 人工审批
决策层        规则 · 机器学习评分 · 大模型 · 增量模型 · 约束优化
状态与知识层   事件流 · 身份解析 · 客户状态图谱 · 同意 · 特征库 · 证据库
业务执行层     旅程 · CRM · 销售任务 · 预算 · 订阅 · 实验
连接器层      邮件 / Push / 短信 / WhatsApp / 语音 · MT4 / MT5 / cTrader
              KYC / 支付 · 归因 · 核心银行与保单系统
信任与运维层   权限 · 数据驻留 · 审计 · 模型网关 · 可观测性 · 成本 · 回滚
```

自治能力分级，而不是开关：

| 等级 | 行为 |
|---|---|
| **L0** | 只读查询与解释 |
| **L1** | 建议与草拟，由人决定 |
| **L2** | 审批后执行 |
| **L3** | 在预设边界内自动执行 |
| **L4** | 已验证场景下的闭环自治，保留停止条件 |

### 功能板块

| 板块 | 覆盖范围 |
|---|---|
| **企业级 CRM 与营销套件** | 统一客户档案、企业数据、销售与服务协同、实时下一最佳行动、权限与治理。 |
| **客户互动与跨渠道** | 实时事件、个体级渠道/时机/内容决策、旅程编排、对话式互动与持续学习。 |
| **邮件与 Newsletter** | 低门槛邮件自动化、订阅增长与变现、按个人兴趣动态选文。 |
| **外汇 / CFD CRM** | MT4 / MT5 / cTrader 连接、Trader's Room、KYC 与支付、多层级 IB 返佣、销售呼叫、多品牌运营。 |
| **银行与保险** | 行业对象模型、服务流程、受控执行、与核心系统协同。 |
| **测量与联络中心** | 跨平台归因与深链、全球消息与语音 API、呼入呼出、AI 语音。 |

### 面向人群

**行业** —— 外汇与 CFD 经纪商 · 保险公司 · 银行与财富管理机构 · 金融科技增长团队。

**角色** —— 增长与市场负责人 · CRM 与生命周期运营 · 销售运营 · 合规与风控 · 产品与平台工程。

### 与传统方案的区别

| 维度 | 典型方案 | MEXORA |
|---|---|---|
| 入口 | 在界面里搭一个活动 | 说出目标，得到编译后的计划 |
| 客户模型 | 联系人表加事件 | 带时间、同意与关系的状态图谱 |
| 优化目标 | 打开、点击、转化 | 约束条件下的增量收入 |
| AI 边界 | 生成内容 | 在策略内行动，带证据与回滚 |
| 供应商姿态 | 替换你现有的系统 | 连接你已经在用的系统 |

### 仓库内容

本仓库是**产品官网**，不是平台运行时。

- 单个自包含 `index.html`：结构、样式与交互都在一个文件里。
- 可交互原型：目标编译、能力筛选、客户状态图谱、行业与架构浏览、自治等级、FAQ、预约演示流程。
- 无后端、无埋点、无客户数据。演示表单只在浏览器本地生成摘要。

### 本地运行

```bash
git clone https://github.com/michael0106/mexora-growth-os.git
cd mexora-growth-os
open index.html          # 或：python3 -m http.server 8080
```

无需安装、无需构建、无依赖，桌面与移动端浏览器直接打开。

### 路线图

| 阶段 | 重点 |
|---|---|
| **现在** | 产品官网、设计系统、交互原型 |
| **下一步** | 公开客户状态图谱 schema 与旅程编译器规格；提供 MCP 工具清单，让 Claude、Codex、豆包、千问、Cherry Studio 等可调用受控动作 |
| **之后** | 交易平台、KYC、消息渠道的参考连接器；策略即代码示例；仿真测试样例 |

### 参与贡献

欢迎反馈、纠错与 Pull Request，尤其欢迎文案、设计、无障碍与翻译方面的贡献。

- 事实性错误或缺失能力，请开 Issue 说明。
- 保持可验证：不编造数据、客户与合作伙伴。
- 较大改动请先开 Issue 对齐方向。

### 许可证

MIT，详见 [LICENSE](LICENSE)。

MEXORA 为已注册商标。
