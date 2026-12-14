---
title: 生成式 UI 落地到哪一步了：产品、证据和业界做法
seo_description: Generative UI（Agent 在回答中直接给出界面）调研报告：从「界面结构由谁决定」和「组件与渲染归谁」两个维度梳理做法，整理国内外产品的上线情况、用户研究的结论与局限，三类主要问题（位置记忆、外观与安全、延迟与成本）及业界应对，以及选型建议。
tags:
  - AI Agent
  - Generative UI
  - A2UI
  - LLM
categories:
  - AI Agent
excerpt: >-
  Generative UI 调研报告：按「界面结构由谁决定」和「组件与渲染归谁」两个维度梳理国内外做法。已上线产品以预制界面为主，模型现场写代码只出现在厂商自家产品中；用户偏好研究的结论随对照条件变化很大；外观与安全问题可由宿主定义界面缓解，位置记忆问题仍需固定布局，反复使用的效果尚无研究。
date: 2026-12-09 00:00:00
toc: true
---

<div style="color: #666; font-style: italic; font-size: 0.9em; margin-bottom: 1em;">
本文内容由 AI 协助生成，资料截至 2026-12-09，出处见文中编号和文末参考文献。文中数据均取自原文，本报告未做复现。标为「本报告的归纳」的内容是综合判断，原始材料中没有相应表述。
</div>

## 摘要

生成式 UI（Generative UI）指 Agent 在回答中直接给出可交互的界面，而不只是文字。这个词覆盖的做法差别很大：

- 界面事先做好（如卡片模板），模型只决定展示哪个、填什么数据。
- 模型从组件库中挑选组件、现场组装。
- 模型现场写出整页代码。

本报告从两个维度梳理这些做法，核对国内外产品的上线情况和用户研究，归纳主要问题与业界应对。

<span style="color: #d93025; font-weight: 700;">核心发现：</span>

1. **分析框架：** 区分各种做法要看两个维度。一是界面结构由谁决定：事先做好（预制）、模型从组件中组装、模型现场写代码<sup>[[1]](#ref-1)[[2]](#ref-2)</sup>。二是组件和渲染归谁：用宿主应用（最终显示界面的客户端）自己的组件渲染，还是由服务方自带界面、在沙箱中运行，下文分别称为「宿主定义」和「服务方定义」。第二个维度决定外观是否统一<sup>[[3]](#ref-3)</sup>；界面来自第三方时，也决定安全边界在哪里。
2. **产业现状：** 已上线的产品以预制界面为主，两种分工都有：飞书、钉钉、企业微信、扣子等平台的卡片用宿主的组件渲染<sup>[[4]](#ref-4)[[5]](#ref-5)[[6]](#ref-6)[[7]](#ref-7)</sup>；ChatGPT Apps、Claude 中的 MCP Apps 由服务方把事先声明的界面放进沙箱<sup>[[8]](#ref-8)[[9]](#ref-9)</sup>。「模型从组件中组装」这一类，宿主侧已经支持：钉钉的 JSON 构建卡片（客户端 8.5.10 起）<sup>[[10]](#ref-10)</sup>和 Gemini Enterprise<sup>[[11]](#ref-11)[[12]](#ref-12)</sup> 都能渲染第三方临时给出的组件树，但公开材料没有写明哪个产品在用户提问时才让模型组装。Alation（beta）也由 Agent 组装报告，不过在展示之前就组装好了<sup>[[13]](#ref-13)[[14]](#ref-14)</sup>。模型现场写代码已经上线，但只出现在宿主和服务方同属一家的产品中，例如 Google 搜索 AI Mode<sup>[[15]](#ref-15)[[16]](#ref-16)</sup>、Claude Artifacts（推出时为 preview）<sup>[[17]](#ref-17)</sup>、Vercel v0（推出时为 Beta）<sup>[[18]](#ref-18)</sup>。
3. **用户体验：** 用户是否偏好生成的界面，取决于拿什么比较、怎样测：
   - 与纯文字回答比较，且评审看的是已生成好的结果时，多数人选生成的界面。Stanford 主实验中，84% 的比较判生成的界面更好，12% 判文字更好<sup>[[19]](#ref-19)</sup>；Google 的研究中为 82.8% 对 13.9%<sup>[[20]](#ref-20)</sup>。
   - 改由用户自己提问、自己评判，并换用另一个模型后，差距缩小到 50.8% 对 41.1%<sup>[[19]](#ref-19)</sup>。
   - 与预先设计好的固定布局比较，两者的偏好得分接近（48.73 对 51.27）<sup>[[21]](#ref-21)</sup>。
   - 计入生成时间的研究只有一项：要回答 5 个澄清问题时，生成的界面总体上省时间；只有 2 个问题时不省<sup>[[22]](#ref-22)</sup>。
   - 现有研究都在一次实验内完成，没有测过用户长期反复使用的效果（见 4.3 节）。
4. **问题与应对：** 主要问题有三类：
   - 外观不统一和安全问题，出在第三方自带界面或代码的做法上。A2UI 把组件、样式和权限交给宿主来应对<sup>[[3]](#ref-3)[[23]](#ref-23)</sup>。
   - 位置记忆和布局不一致问题，宿主定义组件不能单独解决，还需要固定布局区域<sup>[[21]](#ref-21)[[24]](#ref-24)</sup>。
   - 延迟和成本问题，应对方式有声明式描述<sup>[[1]](#ref-1)</sup>、离线生成和缓存<sup>[[25]](#ref-25)</sup>。
5. **延伸方向：** 如果宿主是用户自己的 Agent，界面规范由用户决定，各个服务都按用户的布局呈现，位置记忆可以跨服务保留（Nielsen 称之为「Bring Your Own Interface」，下称 BYOI<sup>[[24]](#ref-24)</sup>）。Gemini Enterprise 用自己的组件渲染各家第三方 Agent<sup>[[11]](#ref-11)</sup>，是这种分工在平台一级的实例，但规范属于平台而非个人；归个人的做法目前既没有产品，也没有长期跟踪研究。这一设想的证据有正有反：早期实验中多数人会定制界面，但总有一部分人不定制<sup>[[26]](#ref-26)[[27]](#ref-27)[[28]](#ref-28)</sup>；Maru 研究在多次生成之间保留偏好，偏好主要从交互中学到，而且难以跨任务沿用<sup>[[29]](#ref-29)</sup>。

---

## 一、研究背景与范围

### 1.1 研究问题

对话产品正在从只回文字转向直接给出卡片、表单和小工具，Google、OpenAI、Anthropic 以及飞书、钉钉都已有相应能力。做 Agent 的团队要回答的是：哪些场景值得让模型决定界面，界面应当由哪一方定义，现有证据能支持到什么程度。本报告围绕五个问题展开：

1. Agent 产出界面有哪些做法，用什么维度区分？
2. 各类做法在国内外产品中落地到哪一步？
3. 用户研究对「生成的界面是否比文字更好」给出了什么结论，适用条件是什么？
4. 主要问题有哪些，业界如何应对？
5. 业界做法在哪些点上一致，如何选型？

### 1.2 资料与方法

资料来源有四类：

- 厂商的产品文档、发布帖和开发者文档。
- 协议规范，主要是 MCP Apps 和 A2UI。
- 学术论文，来自 arXiv 和 ACM。
- 行业报告、从业者文章和社区讨论。

产品状态按来源原文陈述，并标明出处：

- 厂商文档或可信报道写明用户已能在产品中使用的，记为「上线」；公开实验、beta、preview 注明阶段。
- 只有开发库或 SDK、没有说明用在哪个产品中的，记为开发库。
- 第三方材料对某家产品的说法（如 A2UI 案例页对 Jira 的描述），引用原话并注明出处，不据此推断上线状态。

### 1.3 局限

- 资料均来自公开渠道，产品状态以所引厂商文档和报道为准，未经实测。
- 各家对话产品自身回答中的卡片如何生成，多数厂商没有公开说明。

## 二、分析框架

### 2.1 维度一：界面结构由谁决定

第一个维度看界面结构由谁决定，分三类。英文名取自 OpenUI 报告<sup>[[1]](#ref-1)</sup>（Thesys 团队发布），中文简称参照 A2UI 首页，下文称为预制、组装、代码生成。第一类在 AG-UI 生态中也叫 tool-based，在 CopilotKit 的示例仓库<sup>[[30]](#ref-30)</sup>中叫 Controlled（受控）。这一维度只看结构是事先定好还是由模型决定；界面由宿主还是服务方编写，由第二个维度区分。

| 类别 | 结构从哪来 | 模型做什么 | 代表 |
|---|---|---|---|
| Static（预制） | 事先写好（组件或整块界面） | 决定是否展示、填什么数据 | Vercel AI SDK 的生成式 UI<sup>[[31]](#ref-31)</sup>（工具调用的结果接到预写的 React 组件上）、CopilotKit 的 `useFrontendTool`、MCP Apps |
| Declarative（组装） | 模型用事先提供的组件库组合 | 从组件库中挑选组件、排成组件树，输出 JSON 描述，由客户端用本地组件渲染 | A2UI、json-render |
| Open-ended（代码生成） | 模型现场写 | 现场写 HTML/JS，在沙箱中运行 | Google 搜索 AI Mode、Gemini 应用的 dynamic view |

从第一类到第三类，模型决定的范围越来越大，界面更贴合具体问题，但越来越难测试，可能出错的地方也越来越多。

各方对三类做法的适用场景有一些判断，但都没有使用量数据。OpenUI 报告<sup>[[1]](#ref-1)</sup>认为，预制（Static）适合边界清楚的产品界面，代码生成（Open-ended）适合一次性、探索或创作类的输出，组装（Declarative）是「多数生产场景的默认做法」。Google 开发者博客上有一篇 Google A2UI 团队和 CopilotKit CEO 合写的文章<sup>[[32]](#ref-32)</sup>，称在 A2UI 的几种用法中，「Agent 组装预先声明的组件和函数」最受欢迎（「the most popular」）。需要注意，这两份材料都出自声明式方案的提供方。

用了 A2UI 这类声明式协议，结构也不一定是在用户提问时才组装的。Alation 的工程博客介绍了他们的数据报告功能 Intelligent Feeds（下称 feed）<sup>[[14]](#ref-14)</sup>：Alation 用自家设计语言定义一套组件，「feed-builder Agent 从这套固定组件中组装出每份报告」并保存；用户打开时，服务端「用普通代码」把保存的 feed 转成 A2UI 消息，「同一个 feed 每次得到同一张指标卡」。结构由 Agent 组装，但组装发生在展示之前，展示时不再变化。

### 2.2 维度二：组件和渲染归谁

第二个维度看界面用谁的组件、由谁渲染。本报告中，**服务方**指提供能力的一方，如 MCP 服务器、第三方应用、远程 Agent；**宿主应用**（简称宿主）指最终显示界面的客户端，如对话产品、企业自己的 App、车机。A2UI 发布博客写道，生成界面的可能是「a remote A2A agent」，也可能是用户直接对话的编排 Agent；因此，对远程 Agent 来说，它面对的「用户」是调用它的宿主，本报告按这个意思使用「宿主」。

| 分工 | 组件和渲染归谁 | 外观跟谁走 | 例子 |
|---|---|---|---|
| 宿主定义 | 宿主提供组件目录并用自己的原生组件渲染，服务方只发送「用哪些组件、填什么数据」 | 宿主 | 飞书、钉钉的卡片，A2UI 原生渲染（如 AGenUI），Vercel AI SDK（应用自己的组件） |
| 服务方定义 | 服务方自带界面代码（打包好的 HTML），在宿主提供的沙箱中运行 | 服务方 | MCP Apps、ChatGPT Apps |

A2UI 的使用说明页<sup>[[3]](#ref-3)</sup>用对比表写明了这一区别：在「是否符合你的设计系统」一项，A2UI 是「Exactly, through your catalog」，MCP Apps 是「No, the server owns the look」，Vercel AI SDK 是「Yes, in your own components」。同一页写道，MCP Apps 是在 iframe 或 webview 中嵌入「an essentially arbitrary third-party web app」。

模型现场写的代码也放在沙箱里运行，外观同样不跟宿主的设计系统走。区别在于，已上线的这类产品里，写代码的模型就属于宿主自己（见 3.2 节），不涉及第三方。

服务方定义时，宿主也能施加一些影响。MCP Apps 规范的 `HostContext` 允许宿主向界面传递 `theme`（浅色或深色）、`styles.variables`（主题 CSS 变量）、`locale`、`platform` 等信息，但用不用由服务方的界面代码决定。OpenAI 的界面规范<sup>[[33]](#ref-33)</sup>要求第三方界面有一致的外观，「feel like a natural part of the ChatGPT platform」，同时为品牌表达留出空间。

这个维度决定三件事：外观能否与宿主一致，宿主是否要运行第三方代码，以及第三方能否接入别人的宿主。宿主和服务方同属一家时（如 Google 搜索 AI Mode 自己写代码），「运行第三方代码」和「接入别人的宿主」这两件事都不存在，这一维度只影响外观，以及界面能否和应用的其他部分打通。A2UI 的设计就是围绕这个维度展开的。Google 的 A2UI 发布博客<sup>[[34]](#ref-34)</sup>给出的理由是要渲染不可信来源的界面：在多 Agent 协作中，执行任务的 Agent 往往是远程的，可能属于另一家组织，它碰不到你的界面，只能发消息（「It cannot touch your UI directly; it must send messages」）。过去渲染远程、不可信来源的界面，只能发送 HTML 或 JavaScript 放进 iframe，这种方式笨重（heavy），视觉上割裂、很少和应用原生样式一致（visually disjointed），安全边界也复杂。A2UI 改为由客户端用自己的原生组件渲染，样式和安全都由客户端掌控（「the client retains full control over styling and security」）。协议设计与这一理由一致：

- **组件目录归客户端。** v0.8 规范称之为「Client-Defined widget catalog」；渲染器声明支持哪些目录，Agent 从中选择。
- **权限归宿主应用。** README<sup>[[23]](#ref-23)</sup> 写道「The app developer controls what the agent can and cannot do in the app」，Agent 不能发送可执行代码。
- **样式归宿主。** 发布博客写道「A2UI gives the client more control over styling at the expense of the agent」。v1.0 删除了 `createSurface` 中的 `theme` 字段，样式完全交给宿主框架的主题。

决定外观的是谁拥有渲染器，与是否使用 A2UI 无关。Alation 的 feed 使用 A2UI，但在 Claude 中通过 MCP Apps 交付，渲染器是 Alation 自己的 `ui://alation/feed_viewer.html`，组件按「Alation's design language」定义。这种情况下界面仍由服务方定义，A2UI 只统一了描述格式。

[![界面由谁定义：服务方定义时外观跟服务方走，宿主只提供沙箱；宿主定义时服务方只发送组件和数据，界面用宿主自己的组件渲染，外观统一，但布局还要宿主另外固定；宿主是用户自己的 Agent 时，就是 Nielsen 设想的 Bring Your Own Interface，目前只有平台一级的实例](/images/generative-ui-practice/who-defines.svg)](/images/generative-ui-practice/who-defines.svg)

### 2.3 两个维度的关系

两个维度大体可以分开看，只有一处是绑定的：模型现场写代码时，只能在沙箱中运行。A2UI 首页把同一个请求的三种实现放在一条轴上，从完全由宿主控制排到与宿主隔离<sup>[[2]](#ref-2)</sup>：

- **预制组件：** 「100% host-controlled」，继承宿主的样式、组件和安全模型；代价是只能用预先做好的视图，未预料的流程只能退回纯文字。
- **组件组装：** Agent 用宿主批准的组件（「widgets you approve」）现场组装多步流程，「Adapts to every prompt」。
- **代码生成：** 模型写 HTML 和 JS 在沙箱中运行，视觉不受限，但「Isolated from your design system」，样式、状态和无障碍支持都用不上宿主的那一套。

界面预制或由模型组装时，既可以用宿主的组件渲染，也可以放进服务方自己的沙箱；模型现场写代码时，只能放进沙箱，用不上宿主的设计系统。

MCP Apps 的归类分歧可以用两个维度解释。CopilotKit 仓库写的是「Open-ended Generative UI (low control, high freedom) → MCP Apps / Custom UIs」，没有给出理由；OpenUI 报告<sup>[[1]](#ref-1)</sup>认为它「更接近 Static」，理由是界面资源要事先声明。本报告的理解是，CopilotKit 看的是界面在沙箱中运行、外观由服务方决定（第二个维度），OpenUI 看的是结构是否事先确定（第一个维度）。MCP Apps 的发布帖<sup>[[35]](#ref-35)</sup>写明，界面是服务端通过 `ui://` 地址提供的打包好的 HTML，对话产品在渲染前可以审查。本报告在第一个维度上把它归为 Static，在第二个维度上归为服务方定义。

## 三、产业现状

### 3.1 海外：第三方接入别人的对话产品

| 产品 | 做法 | 归类（结构；渲染） | 状态（厂商原文） |
|---|---|---|---|
| ChatGPT Apps | 第三方应用用 Apps SDK 写界面组件，组件在 ChatGPT 的 iframe 中运行，通过 MCP Apps 的接口与 ChatGPT 通信（Apps SDK 文档<sup>[[36]](#ref-36)</sup>） | 预制；服务方定义 | 2025-10-06 发布<sup>[[8]](#ref-8)</sup>，欧洲经济区、瑞士、英国以外的 Free、Go、Plus、Pro 登录用户可用；2025-11-13 起以 preview 形式向 Business、Enterprise、Edu 开放 |
| Claude 中的 MCP Apps | Asana、Slack、Figma 等应用的界面在对话中打开，可直接操作 | 预制；服务方定义 | 2026-01-26 上线时，MCP 博客<sup>[[35]](#ref-35)</sup>写的是网页和桌面端可用；Anthropic 的介绍页<sup>[[9]](#ref-9)</sup>现在写网页、桌面、移动端均可用 |
| Alation 的 feed | 在 Claude 中显示指标卡、图表和表格，每张图可查看背后的 SQL | Agent 事先从固定组件中组装并保存；服务方定义（A2UI 放在自己的 MCP App 中） | Alation 博客<sup>[[13]](#ref-13)</sup>写明 Intelligent Feeds 处于 beta |
| Gemini Enterprise | 企业注册自己的 A2UI Agent，Gemini Enterprise 用自己的组件库渲染其回复 | 第三方 Agent 用 A2UI 回复，是否现场组装未说明（A2UI 也支持把描述当模板填值）；宿主定义 | 版本：A2UI 案例页<sup>[[37]](#ref-37)</sup>写支持 0.9.1，Google Cloud 注册文档写支持 v0.9 和 v0.8。<br>可用性：A2UI 1.0 发布博客<sup>[[11]](#ref-11)</sup>写道「Agents in Gemini Enterprise can already use A2UI」；集成指南<sup>[[12]](#ref-12)</sup>称目前渲染的是组件树与数据合在一起的 inline 写法。<br>阶段：未写明 Preview 还是正式 |

A2UI 案例页还列出了 Jira：Agent 处理工作项时缺少信息，就在工作项中用交互卡片向团队追问。页面原文是「Atlassian is bringing A2UI to Jira」。Atlassian 的官方材料没有提到 A2UI，上线状态不明，因此未列入上表。

### 3.2 海外：厂商自家产品

| 产品 | 做法 | 归类（结构；渲染） | 状态（厂商原文） |
|---|---|---|---|
| Google 搜索 AI Mode | 模型判断交互工具有助于理解时，「现场写代码，生成定制的模拟或工具」，插入回答（发布帖<sup>[[15]](#ref-15)</sup>） | 模型写代码；宿主与服务方同属 Google | 2025-11-18 随 Gemini 3 上线，首批为美国 Pro 和 Ultra 订阅用户；2026-08-19 宣布<sup>[[16]](#ref-16)</sup>已在 AI Mode 全球英文版上线，并开始向 AI Overviews 推送 |
| Gemini 应用的 dynamic view | 「Gemini 现场设计并编写一个定制界面，贴合你的提示」（发布帖<sup>[[38]](#ref-38)</sup>） | 模型写代码；同上 | 2025-11-18 以实验功能推出，同时推出另一种生成界面 visual layout，部分用户起初只能看到其中一种 |
| Gemini Notebook | 生成幻灯片前先弹出一张选择卡片（讲稿版还是详细版、侧重哪些主题），再给出可编辑的审阅卡片，两张都是 A2UI 卡片（A2UI 案例页<sup>[[37]](#ref-37)</sup>） | 卡片结构是固定的还是模型组装的，案例页未说明；宿主定义 | 2026-10-19 宣布<sup>[[39]](#ref-39)</sup>幻灯片和视频共创功能（含审阅流程）向所有用户推送。该博客未提 A2UI，卡片使用 A2UI 出自 A2UI 案例页 |

据 Google Research 的介绍，他们关于生成式 UI 的论文（用户研究见 4.1 节）已应用到 Gemini 应用和 AI Mode<sup>[[40]](#ref-40)</sup>，其中 dynamic view 直接基于论文的实现：Gemini 3 Pro 加上工具调用（图片生成、网页搜索）、详细的系统指令和输出后处理，「为每个提示设计并编写一个完全定制的交互式回答」。

另一类产品生成的是独立的网页或应用，而不是回答中的界面：Vercel 的 v0<sup>[[18]](#ref-18)</sup>（2023 年 10 月进入 Beta）、Claude 的 Artifacts<sup>[[17]](#ref-17)</sup>（2024 年 6 月以 preview 功能推出）、Perplexity Labs<sup>[[41]](#ref-41)</sup>（2025 年 5 月，面向 Pro 用户）。它们同样由模型现场写代码，也都在厂商自家产品中。

厂商自家产品也不一定让模型写代码，Gemini Notebook 同样是 Google 自己的页面，使用的是 A2UI 卡片。

### 3.3 国内

| 做法 | 产品或项目 | 说明 |
|---|---|---|
| 第三方开发者用平台的搭建工具做好卡片模板，模型填数据（预制，宿主定义，已上线） | 飞书卡片<sup>[[4]](#ref-4)</sup>、aily<sup>[[42]](#ref-42)</sup>、钉钉互动卡片<sup>[[5]](#ref-5)</sup>、扣子<sup>[[7]](#ref-7)</sup>、企业微信智能机器人<sup>[[6]](#ref-6)</sup> | 卡片用搭建工具做成模板，或按平台规定的卡片结构编写，运行时为变量赋值。飞书文档写明卡片可「嵌入至聊天消息、群置顶消息、链接预览等飞书协作场景中」，aily 可把卡片「向终端用户发送」，扣子的卡片「目前仅在豆包客户端、飞书客户端内生效」。飞书文档只涉及模板和开发者自己写的 JSON，未提及由模型生成卡片结构 |
| 钉钉提供组件，模型组装结构（组装，宿主定义，客户端已支持） | 钉钉 JSON 构建卡片<sup>[[10]](#ref-10)</sup> | 文档原文：「不需要在卡片平台预先搭建、发布卡片模板，卡片结构可以在运行时才确定。业务代码可以直接生成 JSON，不要求使用 Agent 或 Skill；也可以由 Agent 借助 Skill 生成」。基于 A2UI，由钉钉客户端直接渲染，提供 47 个组件和 40 个函数（见表下注），iOS、Android、HarmonyOS、Windows、macOS 和 Web 六端客户端 8.5.10 起支持。发送前需先用 Skill 自带的脚本在本地校验一遍 |
| 同上，开发库 | Ant Design X 的 x-card<sup>[[43]](#ref-43)</sup>、TDesign Chat<sup>[[44]](#ref-44)</sup>、Kuikly A2UI<sup>[[45]](#ref-45)</sup>、Lynx A2UI 渲染器<sup>[[46]](#ref-46)</sup>、千问 qw-ui<sup>[[47]](#ref-47)</sup>、AGenUI<sup>[[48]](#ref-48)</sup> | 均为面向开发者的库。qw-ui 在服务端按组件和属性白名单逐条校验，不合格的退回模型重写。AGenUI 由高德和千问团队开源，机制见表下说明 |
| 线上流式输出组件描述，加离线生成和缓存 | 支付宝（InfoQ 整理的 QCon 分享<sup>[[25]](#ref-25)</sup>，讲者为蚂蚁的工程师） | 分享介绍了两种方法：<br>① Agent 在对话中直接输出 Markdown，组件描述嵌在其中，边输出边渲染，省去一次单独的生成调用。讲者称同样的方法适用于 HTML、React、小程序，按顺序输出 JS、DOM 和 script。<br>② 用存量数据提前生成一批界面入库。线上请求先做三级匹配：完全一致的直接返回，相似的修改后返回，都不匹配时返回兜底界面并触发离线生成。<br>分享前半部分讨论 UI 代码的生成质量，未说明用于哪个产品 |

注：钉钉的 40 个函数包括 14 个核心函数、18 个表达式函数、7 个钉钉宿主动作和系统函数 `@index`，中文文档写 39 个，不含 `@index`。

AGenUI 是宿主定义的一个典型实现。接入 SDK 的移动应用就是宿主，组件和样式都由它提供：组件包括 22 个内置组件（18 个 A2UI 协议组件和 4 个扩展组件），以及应用通过自定义组件 API 注册的原生组件；样式取自应用的 Design Token 和主题，图片加载也复用应用自己的缓存和裁剪策略。应用把组件目录（`agenui_catalog.json`）作为 `catalogId` 写入 A2UI 的 `supportedCatalogIds`，Agent 按这份目录生成组件描述和数据，由 iOS、Android、HarmonyOS 的原生组件渲染<sup>[[48]](#ref-48)</sup>。Agent 决定选用哪些组件、如何排布，但不提供组件，也不决定外观。据量子位报道，高德和千问团队「已完成了生成式 UI 链路的 Demo 验证」，下一步将推动其在真实应用场景中落地上线<sup>[[49]](#ref-49)</sup>。

钉钉的构建方式文档对比了两种卡片<sup>[[50]](#ref-50)</sup>：模板适合「结构固定、样式统一、需要运营配置」，JSON 构建适合「结构在运行时确定，由业务代码或 Agent 生成」。第三方接入元宝、豆包时使用的也是卡片模板：元宝开放平台<sup>[[51]](#ref-51)</sup>写的是「按场景关联卡片模板」，扣子的卡片「目前仅在豆包客户端、飞书客户端内生效」。这几家平台自身回答中的卡片如何生成，厂商没有公开说明。

### 3.4 小结

[![产品在两个维度上的分布：已上线的集中在预制一行；组装一行宿主侧已支持，尚无产品写明提问时组装；代码生成只出现在厂商自家产品中](/images/generative-ui-practice/tiers.svg)](/images/generative-ui-practice/tiers.svg)

<span style="color: #d93025; font-weight: 700;">本报告的归纳：</span>

- **已上线的产品集中在「预制」一类，两种分工都有。** 飞书、钉钉模板、企业微信、扣子、元宝的卡片用宿主组件渲染；ChatGPT Apps、Claude 中的 MCP Apps 由服务方自带界面。
- **宿主侧已能渲染临时组装的结构，但没有产品写明在用户提问时才组装。** 钉钉 JSON 构建卡片<sup>[[10]](#ref-10)</sup> 8.5.10 起在六端客户端支持，Gemini Enterprise<sup>[[11]](#ref-11)</sup> 中的 Agent 已能用 A2UI 回复，但两份材料都没有说明哪些 Agent 会在用户提问时让模型组装、效果如何。Alation（beta）由 Agent 组装，但组装在展示之前完成。
- **已知的第三方接入案例，界面都在提问之前确定。** 要么用宿主的卡片模板，要么把事先声明的界面放进沙箱（Alation 的报告也是事先组装）。MCP Apps 的界面需要事先声明，渲染前可以审查，OpenUI 报告<sup>[[1]](#ref-1)</sup>也指出这些 HTML「通常事先写好，不是模型按请求现场输出」。协议和宿主并不排除现场组装：A2UI 首页写道，同一个 A2UI 界面也能在支持 MCP Apps 的宿主中运行；钉钉和 Gemini Enterprise 也允许第三方临时给出结构<sup>[[11]](#ref-11)</sup>。
- **模型现场写代码的产品，宿主和服务方都是同一家。** Google 搜索和 Gemini 用于讲解、探索类回答；v0、Artifacts、Perplexity Labs 用于生成可以单独保存、继续修改的网页和应用。支付宝<sup>[[25]](#ref-25)</sup>的分享涉及业务界面的代码生成，但未说明用于哪个产品。
- **由模型组装结构的方案，都在输出前做校验或兜底：**
  - qw-ui<sup>[[47]](#ref-47)</sup> 在服务端按白名单校验。
  - 钉钉要求 Agent 发送前用脚本校验。
  - 支付宝<sup>[[25]](#ref-25)</sup>匹配不上时先返回兜底界面。

## 四、用户体验：偏好、效率与位置记忆

产品上线并不说明生成的界面对用户更好。各方主张的收益主要有两项：对比、规划、数据解读类内容，结构化界面比大段文字好读；追问、确认、录入类操作，用卡片比让用户打字更直接，Gemini Notebook 生成幻灯片前的选择卡片即属此类。这两项收益能否成立，要看三个问题：

1. 用户是否偏好生成的界面？
2. 计入等待时间后，是否仍然划算？
3. 界面每次变化，会不会妨碍熟练使用？

### 4.1 偏好：优势取决于和什么比较

比较用户偏好的研究如下，按对照对象从宽到严排列：

| 研究 | 对照对象 | 样本与任务 | 主要结果 | 局限 |
|---|---|---|---|---|
| Google Research<sup>[[20]](#ref-20)</sup> | 生成的界面对比 Markdown 文字回答 | 从 LMArena（公开的大模型对比平台）抽取 100 条用户提示，剔除 8 条；每对结果由 2 人比较 | 82.8% 选生成的界面，13.9% 选 Markdown。Elo 评分（越高越受偏好）：生成的界面 1736.2，人类专家制作的网页 1800.3，Markdown 1437.7 | 被测系统是 Google 自己的；评审看预先缓存的结果，「生成时间不计入评估」，而生成「常要一到两分钟」 |
| Thesys 报告<sup>[[52]](#ref-52)</sup> | 生成的界面对比文字回答 | 145 人：30 人一对一访谈，115 人问卷和 A/B 测试 | A/B 测试中 83% 选生成的界面（示例提问为推荐类似《黑暗骑士》的电影）；89% 认为更好理解；77% 认为能省时间 | 厂商报告，各数据页的脚注注明研究由 Thesys 自己完成，Thesys 销售此类产品 |
| Stanford 和 Georgia Tech（ACL 2026 Findings）<sup>[[19]](#ref-19)</sup>，主实验 | 生成的界面对比纯文字回答 | 研究者用 Claude 3.7 生成 100 条提问，简短、详细各半；428 名标注者，每对 3 人评判 | 84% 判生成的界面更好，4% 打平，12% 判 Claude 3.7 的文字回答更好（论文摘要称偏好「最高提升 72%」）；对 GPT-4o 为 69% 对 30%。按任务分，交互型任务中 80% 偏好生成的界面，简短提问 73%，详细提问 80% | 只测偏好，「任务效率」为评审主观感受；迭代优化的延迟「最长达几分钟」 |
| Stanford 补充研究 | 生成的界面对比纯文字回答 | 76 人各写 5 条日常提问，共 380 条，由提问者本人评判；两种回答均改用 Gemini-2.5-flash 生成 | 50.8% 判生成的界面更好，8.2% 打平，41.1% 判文字更好 | 与主实验相比，提问来源、生成模型、评判者同时改变，无法确定优势缩小的原因 |
| Mercedes-Benz 座舱研究（Auto-UI 2026）<sup>[[21]](#ref-21)</sup> | 模型组装的界面对比预设布局 | 30 人模拟驾驶；模型从验证过的组件库中选组件、排布局，对照组按意图调出预设布局 | 易用性和驾驶员心理负荷无显著差异；每人把 100 分分给两种方案表示偏好，平均为模型组装 48.73 分、预设布局 51.27 分；14 人偏向模型组装的界面，15 人偏向预设布局，1 人中立 | 作者观察到不同会话之间布局不一致，呼吁长期研究 |

[![几项研究里生成界面的偏好优势差别很大：Google 和 Stanford 主实验里优势明显，Stanford 补充研究里优势缩小，座舱研究里基本打平；几项研究的设计不同，说不清差别来自哪一项](/images/generative-ui-practice/evidence.svg)](/images/generative-ui-practice/evidence.svg)

偏好优势随对照条件变化很大。对照对象是纯文字或 Markdown、提问由研究者准备或取自公开数据集时，生成的界面优势明显（Google 研究 82.8%，Stanford 主实验 84%）。换成用户自己的提问、另一个生成模型和提问者本人评判后，结果为 50.8% 对 41.1%；三个条件同时改变，无法判断优势缩小主要来自哪一项。对照对象换成预设布局后，两者基本打平（48.73 分对 51.27 分）。另外要注意，Google 研究测的是 Google 自己的系统，Thesys 报告出自销售此类产品的厂商，两项结果都与研究方的利益相关。

已上线产品最常见的「预制界面、模型填数据」与「模型现场写整页」之间，还没有直接对比实验；最接近的座舱研究比较的是「模型从固定组件中组装」与「预设布局」。

### 4.2 效率：计入等待时间之后

偏好研究大多不计等待时间，Google 研究明确写明「生成时间不计入评估」，而生成一次「常要一到两分钟」<sup>[[20]](#ref-20)</sup>。计入时间的研究只有两项：

| 研究 | 对照对象 | 样本与任务 | 主要结果 | 局限 |
|---|---|---|---|---|
| GenerativeGUI（CHI 2025 扩展摘要）<sup>[[22]](#ref-22)</sup> | 生成的界面对比纯文字追问，计入时间 | 94 人；Agent 先向用户提多个澄清问题 | 偏好：七成以上的人认为生成的界面在有效性、满意度，以及时间压力、表现两项负担上更好，差异显著。<br>时间：5 个澄清问题时，生成多花 6.0 秒，作答快 22.7 秒；2 个问题时，生成需 3.5 秒，作答没有变快。<br>另一项比较中，有澄清问题比没有更有效，但脑力和体力负担、所需努力和完成时间都增加 | 扩展摘要（9 页），只研究澄清问题一种场景 |
| DynaVis（Harvard、Microsoft）<sup>[[53]](#ref-53)</sup> | 自然语言加现场生成的控件，对比只用自然语言 | 24 人编辑图表 | 平均完成时间 6 分 36 秒对 7 分 22 秒，差异不显著；每个任务的自然语言指令从 8.4 条降到 2.67 条；NASA-TLX 量表上脑力负担无显著差异，事后直接比较时 80% 的人认为脑力负担更低 | 单次会话 |

计入时间后是否划算，目前只有 GenerativeGUI 给出了答案：澄清问题较多（5 个）时，作答节省的 22.7 秒超过生成多花的 6.0 秒；只有 2 个时没有节省。DynaVis 中完成时间的差异也不显著。

### 4.3 位置记忆：界面每次变化的代价

Jakob Nielsen 在 2026 年 1 月的预测<sup>[[54]](#ref-54)</sup>中看好 Generative UI，同时指出代价：界面随上下文变化，用户就无法依靠位置记忆操作，即「拿可学习性换即时性」。

在年中回顾<sup>[[24]](#ref-24)</sup>中，他给这条预测打了 47%，评语是「在拖后腿」。按他的计分规则，分数表示已实现的比例，年中接近 50% 本属正常进度；他说拖后腿，是因为这条预测违背 Jakob 定律：熟练用户依赖空间稳定和肌肉记忆，完全一次性的界面会破坏这种稳定。他的判断包括三点：

- 开发者生态明显在向这个方向发展。
- 成功的是受限场景：面向消费者的新手引导、数据可视化仪表盘、自适应搜索组件。
- 静态软件没有消亡。企业应用、复杂表格、专业工具仍依赖固定布局。Generative UI 目前主要停留在框架、Agent 产品和原型中，设计系统、无障碍、可预测性、测试和用户信任都会拖慢大规模落地。

Eleken 的文章<sup>[[55]](#ref-55)</sup>转述了 Reddit 上一位 UX 从业者的观点：同一提示不一定得到同一界面，用户需要反复重新学习。座舱研究<sup>[[21]](#ref-21)</sup>提供了直接的观察：模型只能从设计师验证过的组件库中选组件，即宿主定义组件的情形，但重复情境下生成的界面仍「varied quite broadly」，同一信息组件的重点和层级在不同会话中发生变化。可见宿主定义组件解决的是「用什么组件、长什么样」，解决不了「排在哪里」。

生成界面领域还没有研究直接测量位置记忆，可参考的是早期的自适应界面研究。这些研究的对象是菜单和工具栏，区分 adaptive（系统自动调整）和 adaptable（用户自己定制）两种方式：

- Findlater 和 McGrenere（CHI 2004）<sup>[[26]](#ref-26)</sup>让 27 人比较固定、用户定制、自动调整三种菜单。固定菜单明显快于自动调整的菜单；用户定制的菜单熟悉后速度与固定菜单无显著差异，最受欢迎（15 人）。实验专门留出了定制时间，仍有 3 人完全没有定制、2 人没有理解定制方法，被试平均花在定制上的时间为 142 秒（共三个菜单）。
- McGrenere 等人（ToCHI 2007）<sup>[[27]](#ref-27)</sup>为期 6 周的现场研究中，20 人里 13 人（65%）最喜欢自己挑选功能的个人界面，优于 Word 2000 自带的自适应菜单。
- Gajos 等人（CHI 2008）<sup>[[56]](#ref-56)</sup>发现，自动调整的工具栏预测准确时能提速，调整规则可预测时用户满意度更高。
- Banovic 等人（CHI 2012）<sup>[[28]](#ref-28)</sup>的 64 人中 18 人没有定制；对照组中 8 名高级用户有 6 人定制，8 名非高级用户只有 2 人定制。

生成式界面领域，Maru<sup>[[29]](#ref-29)</sup>（UIST 2026，12 人）测了跨多次生成保留偏好的效果。系统把用户在交互和提问中表现出的信息组织方式（分组、层级、顺序、用词）保存为规则，在后续生成中沿用：

- 每次生成后，用户判断界面是否符合需要，选择接受或拒绝。不保留规则的对照组，接受率从前半段的 71% 降到后半段的 33%；Maru<sup>[[29]](#ref-29)</sup> 从 74% 降到 61%，下降不显著。
- 838 条用户相关规则中，76% 来自界面交互，20% 从提问中抽取，只有 3% 来自用户手动编辑。
- 规则积累越多，同一用户经历的布局类型越多：规则少于 20 条时平均 1.5 种，50 条以上时 3.0 种。作者的解读是：积累下来的偏好规则决定了系统会给出哪些布局；没有这些规则的对照组，布局逐渐趋同为一种。
- 作者写明了两项不利结果。一是规则太多后，生成结果与用户需要的贴合度（原文 alignment）反而下降：生效的规则从研究前四分之一阶段的平均 15.2 条，增加到最后四分之一阶段的 101.6 条，贴合度随之变差。二是规则难以跨任务沿用，「the rules as we designed them were difficult to carry across tasks」，能抽象出来的只是用户在意什么的大致印象。
- 三段任务在同一次约 120 分钟的实验中完成。

这些研究的结论比较一致：

- **自动调整的菜单比固定菜单慢。** Findlater<sup>[[26]](#ref-26)</sup> 研究中，固定菜单明显快于自动调整的菜单；用户定制的菜单熟悉后与固定菜单速度相当，只在部分条件下快于自动调整的菜单；但先用定制菜单的那组被试，定制菜单明显慢于固定菜单。定制的菜单定制后不再变化，这可能是它熟悉后不慢的原因（本报告的理解）。
- **调整规则可预测时，用户满意度更高。** 这是 Gajos<sup>[[56]](#ref-56)</sup> 研究的结论。
- **多数人会定制，但总有一部分人不定制。** 实验中定制的人占多数（Findlater<sup>[[26]](#ref-26)</sup> 27 人中 22 人，Banovic<sup>[[28]](#ref-28)</sup> 64 人中 46 人，McGrenere 写明<sup>[[27]](#ref-27)</sup>在提供「flexible, easy-to-use and easy-to-understand」的定制机制时，「the majority of users do effectively personalize」），不定制或不会定制的人也不少（Findlater 27 人中 5 人，Banovic 64 人中 18 人）。Nielsen 的经验判断是「most users never bother changing the default settings」，这是观点文章，不是实验结论。Maru<sup>[[29]](#ref-29)</sup> 中 97% 的规则来自正常交互和提问，偏好主要由系统学到。

生成界面的用户研究都在一次实验内完成。固定界面的主要优势（位置不变、用户熟练后可依靠位置记忆操作）要在反复使用中才体现，生成界面带来的重新学习成本，现有研究都没有测过；时间跨度最长的 McGrenere 2007<sup>[[27]](#ref-27)</sup> 是 6 周的现场研究，对象也不是生成的界面。

各方给出的应对方向一致，都是骨架固定、局部生成：

- **Nielsen 的「半一次性界面」（semi-disposable，一部分固定，一部分按需生成、用完即弃）：**<sup>[[24]](#ref-24)</sup> 导航、身份、撤销、安全和关键工作流位置固定；局部面板、解释、可视化和特定任务的控件按需生成。划分标准是高频操作保持稳定，偶发、与上下文相关的任务可以使用临时控件。这一方案是他的经验判断，没有统计数据支持。
- **座舱研究的建议：** 保持稳定的空间布局规则（「Preserve a stable spatial grammar」）<sup>[[21]](#ref-21)</sup>，为关键信息、主要控件和次要内容划定固定区域，只在预先划定的区域内生成，并开展关注可复现性的长期跟踪研究。
- **Eleken<sup>[[55]](#ref-55)</sup> 的建议：** 采用固定部分与生成部分结合的「混合 UI」。
- **A2UI 的预制组件：** 「100% host-controlled」，适合不希望布局变化的高频任务。

[![Nielsen 的半一次性界面：导航、身份、撤销、安全和关键工作流位置固定；局部面板、解释、可视化和特定任务的控件按需生成](/images/generative-ui-practice/semi-disposable.svg)](/images/generative-ui-practice/semi-disposable.svg)

Nielsen 讨论的是整个软件界面，而不是对话中弹出的卡片。本报告的理解是，对话卡片本身就是临时控件，属于他所说的「按需生成」一侧，因此这一批评不能直接用来否定对话卡片。

### 4.4 延伸：位置记忆能否跨服务保留

上述应对都由宿主固定布局，但每个宿主的布局不同，用户在不同产品之间仍要重新适应。Nielsen 在年中回顾<sup>[[24]](#ref-24)</sup>中提出了另一个方向「Bring Your Own Interface」：「the stable design system can belong to the user: your agent learns your personal conventions」。用户的 Agent 学习他期望导航在哪里、喜欢怎样呈现表格、撤销意味着什么，再把每个服务都呈现成这个布局，肌肉记忆得以保留，「not because vendors stop moving buttons, but because your interface travels with you」。他写明这「is a few years into the future」。

这一设想与 A2UI「宿主定义、服务方只发组件和数据」的分工方向相同，只是把宿主推到了用户一侧，界面规范由用户决定。4.3 节的研究对这一方向有正有反：

- **支持：** 用户更喜欢自己定制的界面（Findlater 2004<sup>[[26]](#ref-26)</sup>、McGrenere 2007<sup>[[27]](#ref-27)</sup>）；跨多次生成保留学到的偏好能提高接受率（Maru<sup>[[29]](#ref-29)</sup>）。
- **反对：** 一部分用户不会主动设定偏好。Nielsen 在 2024 年的《Individualizing UX》<sup>[[57]](#ref-57)</sup>中写道「most users never bother changing the default settings」，并指出「users are not designers」；BYOI 设想由 Agent 自己学习习惯，不靠用户手动设定，与这一观察并不冲突。Maru<sup>[[29]](#ref-29)</sup> 显示学到的偏好难以跨任务沿用，规则过多时贴合度下降；而 BYOI 要求偏好跨服务沿用，因此本报告认为这是目前最直接的反证。

最接近的现有实例是 Gemini Enterprise<sup>[[11]](#ref-11)</sup>：平台用自己的组件库渲染各家第三方 Agent 的 A2UI 回复，是「宿主定义、各服务只发组件和数据」在平台一级的做法，区别在于规范归平台而不归个人。目前没有产品让用户自己的 Agent 按用户的布局渲染各个服务。ChatGPT 已上线的个性化只涉及文字风格：自 2025-12-19 起可以调整暖度、热情、标题和列表的多少、emoji 的多少（发布说明<sup>[[58]](#ref-58)</sup>）。

<span style="color: #d93025; font-weight: 700;">本报告的归纳：</span>

- 与纯文字回答比较、且不计等待时间时，多数人偏好生成的界面。
- 由用户自己提问和评判，或与固定布局比较时，这一优势大幅缩小，甚至没有差别。
- 计入等待时间后，是否划算取决于澄清问题的个数（仅一项研究）。
- 长期反复使用的效果尚无研究。
- 位置记忆问题出在结构每次变化上，宿主定义组件不能单独解决，需要固定骨架、只在局部生成。
- 宿主是用户自己的 Agent 时，位置记忆可以跨服务保留，但这目前只是设想。A2UI 确实是按「宿主定义界面」设计的，但这条路走不走得通还没有验证：
  - 产品上，宿主侧已经支持，但没有公开材料说明哪些产品在提问时组装、效果如何。
  - 证据上，学到的偏好难以跨任务沿用，也没有长期跟踪研究。

## 五、工程问题：外观、安全、延迟与成本

除用户体验外，生成的界面还带来两类工程问题：

| 问题 | 成因 | 已有应对 | 仍未解决 |
|---|---|---|---|
| 外观与安全 | 第三方自带界面或代码 | 宿主定义组件、不传代码、输出前校验 | 组件里填的内容仍可能是幻觉 |
| 延迟、成本与可靠性 | 模型每次生成整页，多轮修改容易出错 | 声明式描述、离线生成和缓存 | 生成时间仍以秒到分钟计；多轮修改的通过率低 |

### 5.1 外观与安全

外观和安全问题集中在第三方自带界面或代码的做法上；宿主和服务方同属一家时，安全边界问题不突出，外观和集成的问题仍在。OpenUI 报告<sup>[[1]](#ref-1)</sup>列出了现场写代码（Open-ended）的代价：

- 生成的 HTML 用不上应用的设计 token（design tokens，即统一定义的颜色、字号、间距等）。
- 沙箱在保证安全的同时，限制了它与应用其他部分的集成。
- 同一提示每次输出不同。
- 延迟高于声明式。

在 Hacker News 关于 a2ui.org 的讨论<sup>[[59]](#ref-59)</sup>中，与安全相关的意见有两条：

- 商业智能图表是合适的用例，但存在幻觉和提示注入的风险，尤其是无人监督时自动生成「确认购买」按钮。
- 模型输出的界面缺乏可信依据，存在安全漏洞、界面仿冒和可用性差的风险。InfoQ 的报道<sup>[[60]](#ref-60)</sup>也引用了这条评论。

应对方式是把定义权交给宿主，并在输出前校验：

- **宿主定义组件：** A2UI 只允许使用宿主登记过的组件，不传可执行代码，样式由宿主决定（见 2.2 节）。
- **输出前校验：** qw-ui<sup>[[47]](#ref-47)</sup> 在服务端按白名单校验，钉钉<sup>[[10]](#ref-10)</sup>要求 Agent 发送前用脚本校验。
- **写操作走固定界面：** metacto 的生产指南<sup>[[61]](#ref-61)</sup>要求转账、发邮件、写入业务系统等操作使用经过设计和测试、带明确确认步骤的界面，原文是「Agent 可以把操作准备好，执行要交给表单」。

这些措施能防止执行不可信代码和界面仿冒，但组件里填的内容仍可能是幻觉。

### 5.2 延迟、成本与可靠性

- **生成时间：** Google 研究<sup>[[20]](#ref-20)</sup>的界面生成「常要一到两分钟」，Stanford 研究<sup>[[19]](#ref-19)</sup>中迭代优化的延迟「最长达几分钟」。HN 讨论<sup>[[59]](#ref-59)</sup>中也有人指出，如果每次点击都要等待服务端模型更新界面，延迟会很差。
- **token 成本：** OpenUI 报告<sup>[[1]](#ref-1)</sup>估计，现场写代码每次输出整页 HTML/CSS/JS，token 消耗是同等内容声明式描述的 5 到 10 倍。这一数字是估算，不在其公开的基准测试中，该基准只比较了几种声明式格式。报告署名 Thesys Engineering Team，与第四章的 Thesys 报告<sup>[[52]](#ref-52)</sup>出自同一厂商。
- **多轮修改的可靠性：** EvoGenUI-Bench<sup>[[62]](#ref-62)</sup> 用 150 个任务、每个连续修改 5 轮测试模型，最强模型单轮通过率为 74.9%，5 轮全部通过只有 37.3%。

已有的应对有三种：

- **改用声明式描述：** 只传组件和数据，不传整页代码。
- **只传元数据：** 一篇 React Native 实践文章<sup>[[63]](#ref-63)</sup>记录了作者自家应用的经验：让模型把大数据集写进界面描述时，token 和延迟都大幅增加；作者改为让模型只返回元数据，数据由客户端自己获取。
- **离线生成和缓存：** 支付宝<sup>[[25]](#ref-25)</sup>提前生成界面入库，线上请求先做三级匹配，匹配不上时先返回兜底界面（见 3.3 节）。

Vercel 的方案调整也指向同一方向。AI SDK RSC 是 Vercel 早期的方案，服务端通过 React Server Components 把 React 组件流式推送到客户端。Vercel 现在把它标为实验性功能，「不建议用于稳定的生产环境」，并「强烈建议」迁移到 AI SDK UI，即服务端只流式传输工具调用的数据，客户端用自己的组件渲染。官方迁移文档<sup>[[64]](#ref-64)</sup>列出了 RSC 的限制：

- 不能用 server action 中止流。
- `createStreamableUI` 和 `streamUI` 在 `.done()` 时组件会重新挂载，导致界面闪烁。
- suspense 边界较多时会崩溃。
- `createStreamableUI` 的数据传输量随长度平方增长。
- RSC 流关闭后，更新会出现问题。

本报告的归纳：这一变化意味着 Vercel 从「服务端推组件」回到了「服务端推数据，客户端用固定组件渲染」。迁移文档列出的理由都是工程问题，没有涉及外观或信任。

### 5.3 不适用的场景

metacto<sup>[[61]](#ref-61)</sup> 的生产指南列出了传统界面更合适的五种情况：

- **结构已知：** 输入有限且可预知时，表单的状态可见，校验可测试。
- **有副作用：** 需要经过设计和测试、带明确确认步骤的界面。
- **合规要求：** 审计需要记录「用户看到界面 X、点了 Y」，界面临时生成时「界面 X」无法定义，审计无法通过。
- **重复的工作流：** 每周执行十次的任务，用户需要的是肌肉记忆。
- **性能敏感：** 生成通常会增加延迟，要求亚秒级响应的场景应使用传统界面。

<span style="color: #d93025; font-weight: 700;">本报告的归纳：</span>

- 外观不一致和安全问题主要出在第三方自带界面或代码的做法上，宿主定义组件、不传代码、输出前校验可以应对。
- 延迟和成本问题的应对是声明式描述、离线生成和缓存；Vercel 也从服务端推组件改为服务端推数据。

## 六、实践共识与选型建议

### 6.1 业界做法的共同点

- **组件事先写好并经过测试，模型至多决定选用哪些组件、如何排布。** 已上线产品大多只让模型填数据。metacto 的原则是把模型当作「在已知组件目录上工作的布局引擎」（「a layout engine over a known component catalog」）<sup>[[61]](#ref-61)</sup>：组件行为固定并经过测试，模型不自行编写点击事件的处理逻辑。按其说法，越接近「模型在运行时生成任意代码」，越难测试，出错后也越难恢复。
- **模型组装结构时，需要校验和兜底。** 做法见 3.4 节。metacto<sup>[[61]](#ref-61)</sup> 给出的适用条件是：
  - 用户意图多到无法逐一设计界面。
  - 以读为主，写操作少且固定。
  - 模型只能从固定组件中选择。
  - 有兜底方案。
  - 用户可以关闭后重新提问。
- **同时返回文字。** mcp.directory 的 MCP Apps 设计建议<sup>[[65]](#ref-65)</sup>是工具返回界面时始终附带文字结果，理由有三条：
  - 对话产品不一定支持界面。
  - 工具可能在聊天以外的场景中调用。
  - 有文字更便于测试。

  文章引用规范的说法，界面不可用时「只返回文字结果」；无人参与的自动运行不渲染界面。
- **现场写代码不作为默认方案。** OpenUI 报告<sup>[[1]](#ref-1)</sup>建议把现场写代码做成组件库中的一个沙箱组件，只在组件库无法覆盖的一次性布局中使用，把代价限制在局部。Google 搜索 AI Mode 只在模型判断有用时才生成交互工具并插入回答。但 AI Mode 整个回答的布局同样按问题现场生成，发布帖未说明这部分采用代码还是声明式描述。Gemini 应用的 dynamic view 整个回答都现场生成，目前仍是实验功能。

### 6.2 选型建议

[![什么时候让模型决定界面结构（本报告的归纳）：先看用户会不会反复做，再看意图能不能事先穷举，最后看内容是不是一次性的讲解、探索或创作，页面是不是自家的](/images/generative-ui-practice/when-to-compose.svg)](/images/generative-ui-practice/when-to-compose.svg)

<span style="color: #d93025; font-weight: 700;">本报告的归纳：是否让模型决定界面结构，可以依次判断三个问题。</span>

1. **用户是否会反复执行这项任务？** 是，则使用固定界面，保留位置记忆。
2. **能否事先为每种意图设计界面？** 能，则使用固定组件，模型只填数据。
3. **内容是否为一次性的讲解、探索或创作，且页面属于自家产品？** 否，则由模型从组件中组装，输出前校验；是，才考虑由模型现场写代码，在沙箱中运行。

第三个问题中的「页面属于自家产品」对应第二个维度：接入别人的宿主时，应使用宿主的组件或事先声明的界面。这三个问题及其顺序由本报告综合 metacto<sup>[[61]](#ref-61)</sup>、Nielsen 和 OpenUI 的观点整理而成，三份材料本身都没有给出这一顺序。图中「后两条路的前提」原是 metacto 针对组件组装给出的条件，本报告将其推广到了现场写代码；metacto 本身对运行时生成任意代码的态度更保守。适用边界：

- 任务重复、用户依赖位置记忆时，即使意图很多，固定界面也更合适。
- 涉及写操作时，执行环节应使用经过设计、带明确确认步骤的界面。
- 延迟要求高、请求量大时，即使是自家页面、允许模型现场写代码，也可以像支付宝那样提前生成，线上直接调用<sup>[[25]](#ref-25)</sup>。

## 七、开放问题与判断

### 7.1 反复使用后，生成界面的优势可能缩小乃至反转

现有关于生成界面的用户研究都是单次实验，而对生成界面最主要的质疑是它破坏位置记忆，这个问题只在反复使用中才会暴露。生成界面在首次使用时的优势，会随用户熟练程度提高而缩小；在高频任务中，它的效率可能低于固定界面。

自适应菜单研究中，固定菜单明显快于自动调整的菜单，用户定制的菜单也是在定制完成、不再变化之后，速度才与固定菜单相当（4.3 节）。座舱研究中，组件全部来自经过验证的组件库，重复情境下生成的布局仍然差异很大（「varied quite broadly」，4.3 节）。

可见，由宿主统一提供组件，只能保证外观一致，不能保证位置稳定。Maru 的结果进一步表明，保留用户偏好也不会使布局趋于稳定：规则越多，同一用户经历的布局类型反而越多（4.3 节）。要保住位置记忆，目前可行的做法是 4.3 节所述的固定界面骨架，只让模型在划定区域内组装。

检验这一判断最直接的方法，是让同一批用户在多天内重复同一组任务，比较两种界面的完成时间随练习次数下降的曲线。若生成界面的下降幅度与固定界面相当，上述判断即不成立。

### 7.2 预制界面与现场写整页，不会有一方全面占优

「预制界面、模型填数据」与「模型现场写整页」之间还没有直接对比实验。两者对比的结果很可能随任务类型而变：意图可以穷举、需要反复操作的任务，预制界面更合适；一次性的讲解和探索，现场写整页更合适。Stanford 研究中，偏好生成界面的比例在交互型任务和详细提问中均为 80%，在简短提问中为 73%，可见任务类型会影响偏好（4.1 节）。metacto 和 Nielsen 也都把重复的工作流划给固定界面（4.3、5.3 节）。

若直接对比实验显示某一种做法在各类任务中都更好，这一判断需要修正。

### 7.3 模型组装尚未普及，主要受成本与收益制约

钉钉和 Gemini Enterprise 的客户端均已支持渲染第三方在运行时发来的组件树，但目前没有产品写明会在用户提问时由模型组装界面。原因主要在于成本与收益不对称。成本是确定的：钉钉文档写明，用 JSON 构建卡片「不要求使用 Agent 或 Skill」，而由 Agent 生成的卡片在发送前还要经过脚本校验，多出一道工序<sup>[[10]](#ref-10)</sup>。收益尚未得到证实：座舱研究中，模型组装的界面与预设布局在偏好上没有明显差别（4.1 节）。在收益得到证实之前，这类卡片预计仍以业务代码按规则生成 JSON 为主，由模型在提问时组装的只占少数。

国内对话产品自身回答中的卡片，很可能处于同一阶段。元宝和扣子向第三方开放的都是卡片模板（3.3 节）。千问推出了 qw-ui，在服务端按白名单校验组件，还与高德共同开源了 AGenUI，可见在为模型组装做准备；但两个项目都没有说明会用于千问 App，目前仍停留在技术储备阶段。

Gemini Notebook 的两张卡片（3.2 节）更可能是固定模板加模型填值。它们对应生成幻灯片前固定的两个步骤（先选择版本和侧重主题，再审阅），步骤和选项类型都事先确定，属于 6.2 节所说「能事先为每种意图设计界面」的情形，交给模型组装的必要性不大。

若钉钉或 Google 公布在用户提问时组装界面的 Agent 案例及效果数据，上述判断需要修正。

### 7.4 界面规范先由平台掌握，个人掌握尚远

Nielsen 提出「Bring Your Own Interface」，设想由用户自己的 Agent 掌握界面规范。目前界面规范已开始由平台掌握：Gemini Enterprise 用自己的组件库渲染第三方 Agent 的回复，是「由平台制定界面规范」的现成实例。

协议层面，A2UI 已支持由宿主定义组件。从平台规范走向个人规范，主要障碍是用户偏好能否跨服务沿用。Maru 学到的偏好，换一个任务就已难以沿用（4.4 节），换一个服务只会更难。Nielsen 本人也估计，这一设想还要数年才能实现（「a few years into the future」<sup>[[24]](#ref-24)</sup>）。

如果有研究表明偏好可以跨服务沿用，或者有产品允许用户带着自己的界面规范使用不同服务，界面规范由个人掌握的时间会早于 Nielsen 的估计。

### 7.5 模型现场写界面代码，Google 仍在继续投入

Google Research 写明，第四章所引 Google 研究的成果已用于 Gemini 应用和 AI Mode，其中 dynamic view 直接基于论文的实现；AI Mode 的生成界面已于 2026-08-19 在全球英文版上线（3.2 节）。dynamic view 是否作为独立入口保留，现有材料不足以判断，但同一能力已进入 Google 搜索。这一路线的界面规范由厂商自己掌握，宿主与服务方是同一家，因此不受 7.4 节所述跨服务问题的制约。

## 参考文献

按正文首次引用的顺序编号；日期为原文标注的发布日期，未标注的省略。
- <a id="ref-1"></a>[1] OpenUI（Thesys 团队）. State of Generative UI 2026: A2UI, AG-UI, MCP Apps compared. 2026-06-10. [www.openui.com](https://www.openui.com/blog/state-of-generative-ui-report)
- <a id="ref-2"></a>[2] A2UI 项目. A2UI 首页. a2ui.org. [a2ui.org](https://a2ui.org/)
- <a id="ref-3"></a>[3] A2UI 项目. When to Use A2UI. a2ui.org. [a2ui.org](https://a2ui.org/when-to-use-a2ui/)
- <a id="ref-4"></a>[4] 飞书开放平台. 飞书卡片概述. 开发指南. [open.feishu.cn](https://open.feishu.cn/document/feishu-cards/feishu-card-overview)
- <a id="ref-5"></a>[5] 钉钉开放平台. AI 卡片模板. 开发文档. [open.dingtalk.com](https://open.dingtalk.com/document/development/ai-card-template)
- <a id="ref-6"></a>[6] 企业微信开发者中心. 智能机器人长连接. 开发文档. [developer.work.weixin.qq.com](https://developer.work.weixin.qq.com/document/path/101463)
- <a id="ref-7"></a>[7] 扣子. 卡片. 帮助文档. [docs.coze.cn](https://docs.coze.cn/guides_message_card)
- <a id="ref-8"></a>[8] OpenAI. Introducing apps in ChatGPT and the new Apps SDK. 2025-10-06. [openai.com](https://openai.com/index/introducing-apps-in-chatgpt/)
- <a id="ref-9"></a>[9] Anthropic. Interactive connectors and MCP Apps. 2026-01-26. [claude.com](https://claude.com/resources/articles/interactive-tools-in-claude)
- <a id="ref-10"></a>[10] 钉钉开放平台. JSON 构建卡片. 开发文档. [open.dingtalk.com](https://open.dingtalk.com/document/development/json-build-card)
- <a id="ref-11"></a>[11] Google. A2UI 1.0: Build delightful, fast, reliable, agentic experiences. Google Developers Blog, 2026-11-11. [developers.googleblog.com](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/)
- <a id="ref-12"></a>[12] Google Cloud. Guide to Gemini Enterprise and A2UI integration. Google Cloud Blog, 2026-05-29. [cloud.google.com](https://cloud.google.com/blog/topics/developers-practitioners/guide-to-gemini-enterprise-and-a2ui-integration)
- <a id="ref-13"></a>[13] Alation. A2UI 1.0: Traceable AI Answers in Claude. Alation Blog, 2026-11-13. [www.alation.com](https://www.alation.com/blog/a2ui-traceable-ai-answers/)
- <a id="ref-14"></a>[14] Alation. A2UI + MCP Apps: Build a Component Catalog. Alation Blog, 2026-11-25. [www.alation.com](https://www.alation.com/blog/a2ui-mcp-apps-component-catalog/)
- <a id="ref-15"></a>[15] Google. Google brings Gemini 3 AI model to Search and AI Mode. The Keyword, 2025-11-18. [blog.google](https://blog.google/products-and-platforms/products/search/gemini-3-search-ai-mode/)
- <a id="ref-16"></a>[16] Google. How Google Search, Lens, AI Mode can help you study. The Keyword, 2026-08-19. [blog.google](https://blog.google/products-and-platforms/products/search/back-to-school-study-tools/)
- <a id="ref-17"></a>[17] Anthropic. Introducing Claude 3.5 Sonnet. 2024-06-21. [www.anthropic.com](https://www.anthropic.com/news/claude-3-5-sonnet)
- <a id="ref-18"></a>[18] Vercel. Announcing v0: Generative UI. Vercel Blog, 2023-10-11. [vercel.com](https://vercel.com/blog/announcing-v0-generative-ui)
- <a id="ref-19"></a>[19] Chen J, Zhang Y, Zhang Y, 等. Generative Interfaces for Language Models. Findings of ACL 2026; arXiv:2508.19227. [arxiv.org](https://arxiv.org/abs/2508.19227)
- <a id="ref-20"></a>[20] Leviathan Y, Valevski D, Kalman M, 等. Generative UI: LLMs are Effective UI Generators. arXiv:2604.09577, 2026. [arxiv.org](https://arxiv.org/abs/2604.09577)
- <a id="ref-21"></a>[21] Shah A, Zepf S, Riener A. Constrained Generative UI for the Cockpit: A Comparison of LLM-Assembled and Pre-Defined Interfaces. AutomotiveUI 2026. [dl.acm.org](https://dl.acm.org/doi/10.1145/3828157.3828780)
- <a id="ref-22"></a>[22] Hojo N, Shinoda K, Yamazaki Y, 等. GenerativeGUI: Dynamic GUI Generation Leveraging LLMs for Enhanced User Interaction on Chat Interfaces. CHI EA 2025. [dl.acm.org](https://dl.acm.org/doi/10.1145/3706599.3719743)
- <a id="ref-23"></a>[23] A2UI 项目. a2ui README. GitHub 仓库. [github.com](https://github.com/a2ui-project/a2ui)
- <a id="ref-24"></a>[24] Nielsen J. 2026 AI and UX Predictions: A Mid-Year Reality Check. Jakob Nielsen on UX, 2026-07-02. [jakobnielsenphd.substack.com](https://jakobnielsenphd.substack.com/p/2026-predictions-halfway)
- <a id="ref-25"></a>[25] InfoQ. 把 UI 生成接进流水线：基于半监督评测体系的 UI 自动化生产实践（QCon 分享整理）. [www.infoq.cn](https://www.infoq.cn/article/ybKCXkQgfxf4J9GCUuJl)
- <a id="ref-26"></a>[26] Findlater L, McGrenere J. A Comparison of Static, Adaptive, and Adaptable Menus. CHI 2004. [dl.acm.org](https://dl.acm.org/doi/10.1145/985692.985704)
- <a id="ref-27"></a>[27] McGrenere J, Baecker R M, Booth K S. A Field Evaluation of an Adaptable Two-Interface Design for Feature-Rich Software. ACM TOCHI, 2007. [www.cs.ubc.ca](https://www.cs.ubc.ca/~joanna/papers/ToCHI2007_McGrenere_notFinalFormatting.pdf)
- <a id="ref-28"></a>[28] Banovic N, Chevalier F, Grossman T, Fitzmaurice G. Triggering Triggers and Burying Barriers to Customizing Software. CHI 2012. [www.research.autodesk.com](https://www.research.autodesk.com/app/uploads/2023/03/triggering-triggers-and-burying.pdf_recQmDHm7lgNUZAhp.pdf)
- <a id="ref-29"></a>[29] Kim E, Choi D, Min B, 等. Maru: Information Architecture as a Shared Language for Generating Aligned and Persistent User Interfaces. UIST 2026; arXiv:2608.25565. [arxiv.org](https://arxiv.org/abs/2608.25565)
- <a id="ref-30"></a>[30] CopilotKit. generative-ui: Generative UI examples for AG-UI, A2UI/Open-JSON-UI, and MCP Apps. GitHub 仓库. [github.com](https://github.com/CopilotKit/generative-ui)
- <a id="ref-31"></a>[31] Vercel. Generative User Interfaces. AI SDK 文档. [ai-sdk.dev](https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces)
- <a id="ref-32"></a>[32] Google、CopilotKit. Build Generative UI Apps with A2UI & CopilotKit Agents. Google Developers Blog, 2026-10-29. [developers.googleblog.com](https://developers.googleblog.com/build-generative-ui-apps-with-a2ui-copilotkit-agents/)
- <a id="ref-33"></a>[33] OpenAI. UI guidelines. OpenAI Developers 文档. [developers.openai.com](https://developers.openai.com/plugins/concepts/ui-guidelines)
- <a id="ref-34"></a>[34] Google. Introducing A2UI: An open project for agent-driven interfaces. Google Developers Blog, 2025-12-15. [developers.googleblog.com](https://developers.googleblog.com/introducing-a2ui-an-open-project-for-agent-driven-interfaces/)
- <a id="ref-35"></a>[35] Model Context Protocol. MCP Apps: Bringing UI Capabilities To MCP Clients. MCP Blog, 2026-01-26. [blog.modelcontextprotocol.io](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)
- <a id="ref-36"></a>[36] OpenAI. Add UI to your MCP server. OpenAI Developers 文档. [developers.openai.com](https://developers.openai.com/plugins/build/chatgpt-ui)
- <a id="ref-37"></a>[37] A2UI 项目. Built with A2UI. a2ui.org. [a2ui.org](https://a2ui.org/built-with-a2ui/)
- <a id="ref-38"></a>[38] Google. See new Gemini app updates with the Gemini 3 AI model. The Keyword, 2025-11-18. [blog.google](https://blog.google/products-and-platforms/products/gemini/gemini-3-gemini-app/)
- <a id="ref-39"></a>[39] Google. How to shape your slides and videos with Gemini Notebook. The Keyword, 2026-10-19. [blog.google](https://blog.google/innovation-and-ai/products/gemini-notebook/co-create-slides-videos/)
- <a id="ref-40"></a>[40] Google Research. Generative UI: A rich, custom, visual interactive user experience for any prompt. Google Research Blog, 2025-11-18. [research.google](https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/)
- <a id="ref-41"></a>[41] Perplexity. Introducing Perplexity Labs. 2025-05-29. [www.perplexity.ai](https://www.perplexity.ai/hub/blog/introducing-perplexity-labs)
- <a id="ref-42"></a>[42] 飞书 aily. 发送飞书卡片. 帮助中心. [aily.feishu.cn](https://aily.feishu.cn/hc/1u7kleqg_mau5za6y)
- <a id="ref-43"></a>[43] Ant Design. Ant Design X. GitHub 仓库. [github.com](https://github.com/ant-design/x)
- <a id="ref-44"></a>[44] 腾讯 TDesign. TDesign Chat for React：GenUI. 组件文档. [tdesign.tencent.com](https://tdesign.tencent.com/react-chat/genui)
- <a id="ref-45"></a>[45] 腾讯 Kuikly. KuiklyUI-A2UI. GitHub 仓库. [github.com](https://github.com/Tencent-TDS/KuiklyUI-A2UI)
- <a id="ref-46"></a>[46] Lynx. Generative UI on Lynx with A2UI. Lynx Blog. [lynxjs.org](https://lynxjs.org/next/blog/lynx-a2ui)
- <a id="ref-47"></a>[47] 千问. A2UI Studio · qw-ui. 组件文档. [qw-ui.qianwen.com](https://qw-ui.qianwen.com/zh-cn/a2ui)
- <a id="ref-48"></a>[48] AGenUI. AGenUI: Native A2UI Renderer for iOS/Android/HarmonyOS. GitHub 仓库. [github.com](https://github.com/AGenUI/AGenUI)
- <a id="ref-49"></a>[49] 量子位. 高德与千问 C 端应用团队开源 AGenUI：首个覆盖 iOS、安卓、鸿蒙三端的原生 A2UI 框架. 2026-05. [www.qbitai.com](https://www.qbitai.com/2026/05/416864.html)
- <a id="ref-50"></a>[50] 钉钉开放平台. 构建方式. 开发文档. [open.dingtalk.com](https://open.dingtalk.com/document/development/card-building-methods)
- <a id="ref-51"></a>[51] 腾讯元宝. 元宝开放平台. 官网. [open.yuanbao.tencent.com](https://open.yuanbao.tencent.com/)
- <a id="ref-52"></a>[52] Thesys. Generative UI Report 2025（厂商报告）. [www.thesys.dev](https://www.thesys.dev/report/gen-ui-2025/gen-ui-2025-report.pdf)
- <a id="ref-53"></a>[53] Vaithilingam P, Glassman E L, Inala J P, 等. DynaVis: Dynamically Synthesized UI Widgets for Visualization Editing. arXiv:2401.10880, 2024. [arxiv.org](https://arxiv.org/abs/2401.10880)
- <a id="ref-54"></a>[54] Nielsen J. 18 Predictions for 2026. Jakob Nielsen on UX, 2026-01-13. [jakobnielsenphd.substack.com](https://jakobnielsenphd.substack.com/p/2026-predictions)
- <a id="ref-55"></a>[55] Eleken. Inside Generative UI in 2026: Examples, Use Cases, and Future Trends. 2026-07-20. [www.eleken.co](https://www.eleken.co/blog-posts/generative-ui)
- <a id="ref-56"></a>[56] Gajos K Z, Everitt K, Tan D S, 等. Predictability and Accuracy in Adaptive User Interfaces. CHI 2008. [www.microsoft.com](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/chi2008-predictability.pdf)
- <a id="ref-57"></a>[57] Nielsen J. Individualizing UX: Ever Narrower User Targeting. Jakob Nielsen on UX, 2024-02-08. [jakobnielsenphd.substack.com](https://jakobnielsenphd.substack.com/p/individualizing-ux)
- <a id="ref-58"></a>[58] OpenAI. ChatGPT release notes（2025-12-19 条目）. OpenAI Help Center. [help.openai.com](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- <a id="ref-59"></a>[59] Hacker News. A2UI: A Protocol for Agent-Driven Interfaces（讨论帖）. [news.ycombinator.com](https://news.ycombinator.com/item?id=46286407)
- <a id="ref-60"></a>[60] InfoQ. Google Releases A2UI v0.9: Portable, Framework-Agnostic Generative UI. 2026-07-03. [www.infoq.com](https://www.infoq.com/news/2026/07/google-a2ui-genui)
- <a id="ref-61"></a>[61] Metacto. Generative UI in Production: When to Use It. 2026-06-13. [www.metacto.com](https://www.metacto.com/blogs/generative-ui-production-guide)
- <a id="ref-62"></a>[62] Peng Y, Xia L, Wang Z, 等. EvoGenUI-Bench: Evaluating LLMs as Multi-Turn Generative UI Assistants. arXiv:2608.29387, 2026. [arxiv.org](https://arxiv.org/abs/2608.29387)
- <a id="ref-63"></a>[63] Colakel S. Building a Cost-Efficient Generative UI Architecture in React Native. DEV Community, 2026-03-15. [dev.to](https://dev.to/serifcolakel/building-a-cost-efficient-generative-ui-architecture-in-react-native-2d58)
- <a id="ref-64"></a>[64] Vercel. Migrating from RSC to UI. AI SDK 文档. [ai-sdk.dev](https://ai-sdk.dev/docs/ai-sdk-rsc/migrating-to-ui)
- <a id="ref-65"></a>[65] MCP.Directory. MCP Apps Spec 2026: Server-Rendered UI. 2026-05-04. [mcp.directory](https://mcp.directory/blog/mcp-apps-spec-2026-when-should-your-server-render-ui)
